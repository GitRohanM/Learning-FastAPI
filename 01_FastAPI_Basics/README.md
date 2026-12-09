# 01 — FastAPI Basics, HTTP & Path Parameters

**Video Timestamps:** `00:00:00 – 01:19:20` (~1h 19m)

## Chapters Checklist

- [ ] `00:00:00` — Course Overview & Introduction
- [ ] `00:02:40` — What is an API? (Client-Server Architecture)
- [ ] `00:08:00` — What is FastAPI & Why Developers Love It
- [ ] `00:11:30` — Virtual Environment Setup & Installation
- [ ] `00:15:00` — Writing Your First FastAPI Endpoint (`main.py` & Uvicorn)
- [ ] `00:17:45` — Exploring Interactive Swagger UI (`/docs`)
- [ ] `00:24:00` — HTTP Methods Overview (`GET`, `POST`, `PUT`, `DELETE`)
- [ ] `00:35:45` — Loading JSON Data via Helper Function (`students.json`)
- [ ] `00:43:00` — Understanding HTTP Status Codes
- [ ] `00:50:50` — Path Parameters & Error Handling (`HTTPException`)
- [ ] `01:13:00` — Customizing Path Parameters (`Path()` descriptions & validation)

## Run Local Server

```bash
uv run uvicorn main:app --reload --app-dir 01_FastAPI_Basics
```

Open Swagger UI: `http://127.0.0.1:8000/docs`

## My Notes

### 1. What is an API? (Client-Server Architecture)
- **API (Application Programming Interface):** A contract that lets a **client** (browser, mobile app, frontend) communicate with a **server** (backend + data) over HTTP.
- **Request → Response flow:** Client sends an HTTP request (method + URL + optional headers/body) → Server processes it → Server returns an HTTP response (status code + headers + JSON body).

### 2. What is FastAPI & Why Use It?
- High-performance Python web framework built on **Starlette** (ASGI web layer) and **Pydantic** (data validation).
- **Why developers like it:** Native Python type hints drive validation and serialization, supports `async`/`await`, requires minimal boilerplate, and auto-generates OpenAPI docs out of the box.

### 3. Virtual Environment & Running with Uvicorn
- Keep project dependencies isolated (`uv sync` creates `.venv` from `pyproject.toml`, or use `python -m venv .venv` + `pip install fastapi "uvicorn[standard]"`).
- **Uvicorn** is the ASGI server that runs the FastAPI app:
  ```bash
  uv run uvicorn main:app --reload --app-dir 01_FastAPI_Basics
  ```
  - `main` = module/file (`main.py`), `app` = `FastAPI()` instance.
  - `--reload` restarts automatically on code changes (**development only**).

### 4. First Endpoint & Interactive Docs
```python
from fastapi import FastAPI

app = FastAPI()


@app.get("/")
def home():
    return {"message": "Welcome to the Student Management API"}
```
- Returning a Python `dict` or `list` is automatically serialized to JSON.
- **Built-in interactive docs:**
  - `/docs` — **Swagger UI** (test endpoints live via *Try it out*).
  - `/redoc` — **ReDoc** (clean, read-only documentation).
  - `/openapi.json` — Raw OpenAPI schema powering both.

### 5. HTTP Methods (CRUD Mapping)
| Method | Purpose | Typical Use |
| :--- | :--- | :--- |
| `GET` | Read | Fetch all students or one student by ID |
| `POST` | Create | Add a new student (data sent in request body) |
| `PUT` | Update | Replace/update an existing student (`PATCH` for partial updates) |
| `DELETE` | Delete | Remove a student |

### 6. Loading JSON Data via Helper Function
- Before connecting a database, mock records live in `students.json` and are loaded via a small helper function so endpoints stay clean:
  ```python
  import json
  from pathlib import Path as FilePath

  DATA_FILE = FilePath(__file__).parent / "students.json"


  def load_data():
      with open(DATA_FILE, "r", encoding="utf-8") as f:
          return json.load(f)
  ```
- **Gotchas:**
  - Building the path with `FilePath(__file__).parent` prevents `FileNotFoundError` when launching Uvicorn from the repo root with `--app-dir`.
  - Alias `pathlib.Path` (e.g., `FilePath`) if you also import `Path` from `fastapi` in the same file so the names don't collide.

### 7. HTTP Status Codes
- **`2xx` Success:** `200 OK`, `201 Created`, `204 No Content`
- **`3xx` Redirection:** `301 Moved Permanently`, `307 Temporary Redirect`
- **`4xx` Client Error:** `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `422 Unprocessable Entity` (FastAPI's automatic validation error)
- **`5xx` Server Error:** `500 Internal Server Error`

### 8. Path Parameters, `HTTPException` & `Path()`
- Dynamic URL segments (`{student_id}`) are passed into the route function and automatically validated against their Python type hints.
- Use **`Path()`** to document parameters in Swagger UI (`title`, `description`, `examples`) and enforce validation rules (`ge`, `gt`, `le`, `lt`, `min_length`, `max_length`, `pattern`).
- Use **`HTTPException`** to return meaningful HTTP error responses when a resource is missing or invalid:
  ```python
  from typing import Annotated
  from fastapi import HTTPException, Path


  @app.get("/students/{student_id}")
  def get_student(
      student_id: Annotated[
          int,
          Path(description="Unique ID of the student", ge=1, examples=[1]),
      ],
  ):
      data = load_data()
      if str(student_id) not in data:
          raise HTTPException(status_code=404, detail="Student not found")
      return data[str(student_id)]
  ```
- **Gotchas:**
  - Always **`raise`** `HTTPException` (do not `return` it).
  - **Route order matters:** Place fixed routes (e.g., `/students/summary`) *above* dynamic routes (`/students/{student_id}`), or FastAPI will treat `"summary"` as `student_id`.
  - Invalid types or failed `Path()` constraints automatically trigger a `422` response before your endpoint body executes.

