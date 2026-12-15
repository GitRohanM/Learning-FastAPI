# 04 — Full CRUD Operations & Frontend Testing (CORS)

**Video Timestamps:** `03:44:15 – 05:12:30` (~1h 28m)

## Chapters Checklist

- [ ] `03:44:15` — Building CRUD: Request Body & `POST` Route (`/create-student`)
- [ ] `04:21:15` — Building CRUD: `PUT` Route (`/update-student` with Partial Updates)
- [ ] `04:40:45` — Building CRUD: `DELETE` Route (`/delete-student`)
- [ ] `04:53:30` — Testing Frontends (Streamlit & HTML/CSS/JS UI with `CORSMiddleware`)

## Optional Frontend Demo Package

If you want to run the optional Streamlit demo alongside FastAPI:

```bash
uv run --with streamlit --with requests streamlit run 04_CRUD_and_Frontend/app.py
```

## My Notes

### 1. Request Body & `POST` Route (`/create-student`)
- **Request Body vs. Path/Query params:** `POST` sends structured JSON data in the HTTP **request body** instead of the URL. Typing an endpoint parameter with a Pydantic `BaseModel` makes FastAPI parse, coerce, and validate the body automatically (`422` on invalid input).
- **Persisting JSON (`save_data()` helper):** Pair `load_data()` with a `save_data(data)` helper so mutations are written back to `students.json`.
- Check for duplicate IDs before inserting (raise `400 Bad Request` if the ID already exists), store the dumped dict, save, and return `201 Created`:
  ```python
  import json
  from fastapi import FastAPI, HTTPException

  app = FastAPI()


  def save_data(data: dict):
      with open("students.json", "w") as f:
          json.dump(data, f, indent=4)


  @app.post("/create-student", status_code=201)
  def create_student(student: Student):
      data = load_data()
      if student.id in data:
          raise HTTPException(status_code=400, detail="Student ID already exists")

      data[student.id] = student.model_dump(exclude={"id"})
      save_data(data)
      return {"message": "Student created successfully", "id": student.id, "data": data[student.id]}
  ```
- **Gotchas:**
  - Set `status_code=201` (`Created`) on `POST` creation routes instead of keeping the default `200 OK`.
  - Use `.model_dump(exclude={"id"})` when storing under `data[student.id]` so the ID isn't duplicated inside the nested student object.
  - JSON object keys are always strings (e.g., `"S001"`), so keep key lookups consistent.

### 2. `PUT` Route (`/update-student/{student_id}` with Partial Updates)
- **Why a separate `StudentUpdate` model:** Creation requires all mandatory fields, whereas partial updates let the client send only the fields they want to change. Declare every field as optional (`... | None = None`) while keeping the same `Field()` validation rules.
- **Merging partial updates (`exclude_unset=True`):** Dump only fields explicitly provided in the request, merge them into the existing record, and re-validate through the full `Student` model so validators and `@computed_field` values (e.g., `grade`) recalculate:
  ```python
  from pydantic import BaseModel, EmailStr, Field


  class StudentUpdate(BaseModel):
      name: str | None = Field(default=None, min_length=2, max_length=50)
      age: int | None = Field(default=None, gt=0, lt=100)
      marks: float | None = Field(default=None, ge=0, le=100)
      course: str | None = Field(default=None, max_length=50)
      email: EmailStr | None = None


  @app.put("/update-student/{student_id}")
  def update_student(student_id: str, student_update: StudentUpdate):
      data = load_data()
      if student_id not in data:
          raise HTTPException(status_code=404, detail="Student not found")

      existing = data[student_id]
      updates = student_update.model_dump(exclude_unset=True)
      existing.update(updates)

      # Re-validate with Student so validators & computed fields (e.g. grade) stay in sync
      validated = Student(id=student_id, **existing)
      data[student_id] = validated.model_dump(exclude={"id"})
      save_data(data)
      return {"message": "Student updated successfully", "data": data[student_id]}
  ```
- **Gotchas:**
  - Always pass `exclude_unset=True` to `.model_dump()` on partial updates — otherwise omitted fields dump as `None` and overwrite existing data.
  - Re-validating through `Student(...)` prevents stale computed fields (e.g., `grade` not updating when `marks` changes).
  - By REST convention, `PUT` replaces a full resource and `PATCH` applies partial updates, though partial updates are often wired on `PUT` with an optional schema.

### 3. `DELETE` Route (`/delete-student/{student_id}`)
- Validate that the target `student_id` exists (raise `404 Not Found` if missing), remove it from the dictionary with `.pop()` or `del`, write the updated JSON back to disk, and return confirmation:
  ```python
  @app.delete("/delete-student/{student_id}")
  def delete_student(student_id: str):
      data = load_data()
      if student_id not in data:
          raise HTTPException(status_code=404, detail="Student not found")

      deleted = data.pop(student_id)
      save_data(data)
      return {"message": f"Student {student_id} deleted successfully", "deleted": deleted}
  ```
- **Gotchas:**
  - Always check `if student_id not in data:` before deleting to return `404` instead of crashing with `KeyError` (`500`).
  - Returning `200 OK` with a JSON confirmation works well for frontends; if you use `status_code=204` (`No Content`), return `None` (no response body).

### 4. Testing Frontends (Streamlit & HTML/CSS/JS UI with `CORSMiddleware`)
- **What is CORS (Cross-Origin Resource Sharing)?** Browsers enforce the **Same-Origin Policy**, blocking JavaScript (`fetch()`) on one origin (protocol + host + port, e.g., `http://127.0.0.1:5500`) from reading responses from an API on another origin (`http://127.0.0.1:8000`) unless the backend allows it.
- **Enabling `CORSMiddleware` in FastAPI:**
  ```python
  from fastapi import FastAPI
  from fastapi.middleware.cors import CORSMiddleware

  app = FastAPI()

  app.add_middleware(
      CORSMiddleware,
      allow_origins=["*"],  # In production, list exact frontend URLs e.g. ["http://localhost:5500"]
      allow_credentials=False,
      allow_methods=["*"],
      allow_headers=["*"],
  )
  ```
- **HTML/CSS/JS UI (`fetch`):** Runs in the browser and calls FastAPI endpoints directly (`fetch("http://127.0.0.1:8000/create-student", { method: "POST", headers: { "Content-Type": "application/json" }, body: JSON.stringify(payload) })`). Requires `CORSMiddleware` on the backend.
- **Streamlit UI (`requests`):** Runs Python on the server side in a second terminal alongside Uvicorn, sending HTTP calls via `requests.get()` / `.post(..., json=payload)` / `.put()` / `.delete()` and rendering interactive forms and tables.
- **Gotchas:**
  - **CORS is browser-enforced only:** Tools like Swagger UI (same origin), Postman, `curl`, and Python `requests` (Streamlit) bypass CORS — only browser JS triggers it.
  - **Preflight `OPTIONS` requests:** JSON `POST`, `PUT`, and `DELETE` requests trigger an automatic browser `OPTIONS` preflight check, which `CORSMiddleware` handles automatically.
  - Never combine `allow_origins=["*"]` with `allow_credentials=True` — browsers reject wildcard origins when credentials/cookies are enabled.
  - Always set `"Content-Type": "application/json"` in JS `fetch()` headers for `POST`/`PUT`, or FastAPI will reject the body with `422`.
