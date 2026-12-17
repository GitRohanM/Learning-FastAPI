# 06 — Database-Backed CRUD API & `response_model`

**Video Timestamps:** `06:27:15 – 07:44:10` (~1h 17m)

## Chapters Checklist

- [ ] `06:27:15` — Database Endpoints: Fetching Single Student
- [ ] `06:45:00` — Formatting Responses with `response_model`
- [ ] `06:56:00` — Database Endpoints: Creating New Student
- [ ] `07:06:30` — Database Endpoints: Updating Existing Student
- [ ] `07:18:35` — Database Endpoints: Deleting a Student
- [ ] `07:22:20` — Database Endpoints: Fetch All, Filters, Sorting & Pagination

## Run Local Server

```bash
uv run uvicorn main:app --reload --app-dir 06_Database_CRUD_API
```

## My Notes

### 1. Database Endpoints: Fetching Single Student
- **Primary-key lookup (`db.get()`):** SQLAlchemy 2.0's `db.get(Student, student_id)` fetches a row by its primary key (checking the session's identity map first before running `SELECT ... WHERE id = :id`). Returns the `Student` ORM object or `None`.
- **Lookup by non-PK column (`select().where()`):** Use `db.scalar(select(Student).where(Student.email == email))` to fetch a single row matching any filter expression (returns the ORM object or `None`).
- **Endpoint example (`GET /students/{student_id}`):**
  ```python
  from fastapi import HTTPException, Path
  from models import Student
  from schemas import StudentResponse


  @app.get("/students/{student_id}", response_model=StudentResponse)
  def get_student(
      db: DBSession,
      student_id: int = Path(..., ge=1, description="Student primary key ID"),
  ):
      student = db.get(Student, student_id)
      if not student:
          raise HTTPException(status_code=404, detail="Student not found")
      return student
  ```
- **Gotchas:**
  - Always check `if not student:` and raise `404 Not Found` — returning `None` when `response_model=StudentResponse` triggers a `500 Internal Server Error` (`ResponseValidationError`).
  - Prefer SQLAlchemy 2.0 `db.get()` and `db.scalar(select(...))` over legacy 1.x `db.query(Student).filter(...).first()`.

### 2. Formatting Responses with `response_model`
- **What `response_model` does:** Passed to the **route decorator** (`@app.get(..., response_model=StudentResponse)`), it tells FastAPI to:
  1. **Serialize** SQLAlchemy ORM instances into JSON (using `model_config = ConfigDict(from_attributes=True)` from Module `05`).
  2. **Filter** output fields — automatically omits any internal DB attributes not declared on the response schema.
  3. **Validate** outgoing payloads and include `@computed_field` values (e.g., `grade`).
  4. **Document** the exact response shape in Swagger UI (`/docs`) and OpenAPI.
- **Single vs. collection responses:**
  ```python
  @app.get("/students/{student_id}", response_model=StudentResponse)
  def get_student(student_id: int, db: DBSession): ...


  @app.get("/students", response_model=list[StudentResponse])
  def list_students(db: DBSession): ...
  ```
- **Gotchas:**
  - `response_model` is a parameter of the **decorator** (`@app.post(..., response_model=...)`), not the route function.
  - Forgetting `ConfigDict(from_attributes=True)` on `StudentResponse` causes FastAPI to fail when serializing returned ORM objects.
  - Output validation failures return `500 Internal Server Error` (contract bug on the server), whereas invalid client request data returns `422 Unprocessable Entity`.

### 3. Database Endpoints: Creating New Student
- **Insert lifecycle (`add` → `commit` → `refresh`):**
  1. Convert the validated Pydantic body into an ORM instance: `new_student = Student(**student.model_dump())`.
  2. Stage it with `db.add(new_student)` and persist it to PostgreSQL with `db.commit()`.
  3. Reload DB-generated fields (such as auto-increment `id`) onto the Python object with `db.refresh(new_student)` before returning it.
- **Handling unique constraint violations (`IntegrityError`):** Catch `IntegrityError` (e.g., duplicate `email`), roll back the aborted transaction with `db.rollback()`, and return `409 Conflict` (or `400 Bad Request`):
  ```python
  from fastapi import HTTPException, status
  from sqlalchemy.exc import IntegrityError
  from models import Student
  from schemas import StudentCreate, StudentResponse


  @app.post("/students", response_model=StudentResponse, status_code=status.HTTP_201_CREATED)
  def create_student(student: StudentCreate, db: DBSession):
      new_student = Student(**student.model_dump())
      db.add(new_student)
      try:
          db.commit()
      except IntegrityError:
          db.rollback()
          raise HTTPException(status_code=409, detail="A student with this email already exists")

      db.refresh(new_student)
      return new_student
  ```
- **Gotchas:**
  - Without `db.commit()`, the `INSERT` is never persisted and gets rolled back when the session closes.
  - Always call `db.rollback()` after catching `IntegrityError` so the session doesn't remain in a broken transaction state.
  - Set `status_code=status.HTTP_201_CREATED` (`201`) on `POST` creation endpoints instead of the default `200 OK`.

### 4. Database Endpoints: Updating Existing Student
- **Partial update workflow (`exclude_unset=True` + `setattr`):**
  1. Look up the existing row with `db.get(Student, student_id)` and raise `404` if missing.
  2. Dump only fields explicitly provided in the request: `updates = student_update.model_dump(exclude_unset=True)`.
  3. Apply each changed field directly onto the ORM instance using `setattr(student, field, value)`.
  4. Commit changes (`db.commit()`, rolling back on `IntegrityError`) and refresh (`db.refresh(student)`).
- **Endpoint example (`PUT /students/{student_id}`):**
  ```python
  from fastapi import HTTPException
  from sqlalchemy.exc import IntegrityError
  from models import Student
  from schemas import StudentResponse, StudentUpdate


  @app.put("/students/{student_id}", response_model=StudentResponse)
  def update_student(student_id: int, student_update: StudentUpdate, db: DBSession):
      student = db.get(Student, student_id)
      if not student:
          raise HTTPException(status_code=404, detail="Student not found")

      updates = student_update.model_dump(exclude_unset=True)
      for field, value in updates.items():
          setattr(student, field, value)

      try:
          db.commit()
      except IntegrityError:
          db.rollback()
          raise HTTPException(status_code=409, detail="Email already in use by another student")

      db.refresh(student)
      return student
  ```
- **Gotchas:**
  - Always pass `exclude_unset=True` — otherwise omitted optional fields dump as `None` and overwrite existing column values (or fail `NOT NULL` constraints).
  - SQLAlchemy automatically tracks dirty attributes on an already-loaded ORM object, so you don't need to call `db.add(student)` again before `db.commit()`.

### 5. Database Endpoints: Deleting a Student
- **Delete workflow (`get` → `delete` → `commit`):**
  1. Verify the student exists via `db.get(Student, student_id)` (raise `404` if missing).
  2. Mark the instance for deletion with `db.delete(student)` and execute the SQL `DELETE` with `db.commit()`.
- **Endpoint example (`DELETE /students/{student_id}`):**
  ```python
  from fastapi import HTTPException, Response, status
  from models import Student


  @app.delete("/students/{student_id}", status_code=status.HTTP_204_NO_CONTENT)
  def delete_student(student_id: int, db: DBSession):
      student = db.get(Student, student_id)
      if not student:
          raise HTTPException(status_code=404, detail="Student not found")

      db.delete(student)
      db.commit()
      return Response(status_code=status.HTTP_204_NO_CONTENT)
  ```
- **Gotchas:**
  - When using `204 No Content`, return `Response(status_code=204)` (or `None`) — returning a JSON body with `204` violates the HTTP spec.
  - If your frontend expects a confirmation message (`{"message": "..."}`), keep `200 OK` instead of `204`.
  - Never call `db.refresh(student)` after deleting and committing — the row no longer exists in PostgreSQL.

### 6. Database Endpoints: Fetch All, Filters, Sorting & Pagination
- **Push filtering, sorting, and pagination to SQL:** Unlike Module `02` (which loaded every record from JSON and filtered/sliced in Python), compose a SQLAlchemy `select(Student)` query so PostgreSQL executes `WHERE`, `ORDER BY`, `OFFSET`, and `LIMIT` directly.
- **Composable pipeline (Filter → Count → Sort → Paginate):**
  ```python
  import math
  from fastapi import HTTPException, Query
  from pydantic import BaseModel
  from sqlalchemy import asc, desc, func, select
  from models import Student
  from schemas import StudentResponse


  class PaginatedStudents(BaseModel):
      page: int
      limit: int
      total: int
      total_pages: int
      data: list[StudentResponse]


  SORTABLE_COLUMNS = {
      "id": Student.id,
      "name": Student.name,
      "age": Student.age,
      "marks": Student.marks,
  }


  @app.get("/students", response_model=PaginatedStudents)
  def get_students(
      db: DBSession,
      city: str | None = Query(None, description="Filter by city (case-insensitive)"),
      course: str | None = Query(None, description="Filter by course"),
      min_marks: float | None = Query(None, ge=0, le=100),
      sort_by: str = Query("id", description="Sort field: id, name, age, marks"),
      order: str = Query("asc", description="Sort order: asc or desc"),
      page: int = Query(1, ge=1),
      limit: int = Query(10, ge=1, le=100),
  ):
      if sort_by not in SORTABLE_COLUMNS:
          raise HTTPException(status_code=400, detail=f"Invalid sort_by. Choose from {list(SORTABLE_COLUMNS)}")
      if order not in ("asc", "desc"):
          raise HTTPException(status_code=400, detail="Invalid order. Choose 'asc' or 'desc'")

      stmt = select(Student)

      # 1. Dynamic WHERE filters
      if city is not None:
          stmt = stmt.where(Student.city.ilike(city.strip()))
      if course is not None:
          stmt = stmt.where(Student.course.ilike(course.strip()))
      if min_marks is not None:
          stmt = stmt.where(Student.marks >= min_marks)

      # 2. Total count AFTER filters, BEFORE offset/limit
      count_stmt = select(func.count()).select_from(stmt.subquery())
      total = db.scalar(count_stmt) or 0
      total_pages = math.ceil(total / limit) if total else 0

      # 3. Dynamic ORDER BY + OFFSET / LIMIT
      sort_col = SORTABLE_COLUMNS[sort_by]
      order_clause = desc(sort_col) if order == "desc" else asc(sort_col)
      offset = (page - 1) * limit

      students = db.scalars(stmt.order_by(order_clause).offset(offset).limit(limit)).all()

      return {
          "page": page,
          "limit": limit,
          "total": total,
          "total_pages": total_pages,
          "data": students,
      }
  ```
- **SQLAlchemy 2.0 query helpers:**
  - `db.scalars(stmt).all()` returns ORM `Student` objects directly (unlike `db.execute(stmt).all()`, which returns 1-element `Row` tuples `(Student,)`).
  - `.ilike(...)` maps to PostgreSQL's case-insensitive `ILIKE` operator (use `f"%{q}%"` for partial substring search).
  - `select(func.count()).select_from(stmt.subquery())` counts matching rows in SQL without loading all rows into Python memory.
- **Gotchas:**
  - **Map `sort_by` through an explicit allowlist dict (`SORTABLE_COLUMNS`)** instead of dynamic `getattr()` or raw strings — prevents `AttributeError` (`500`) and SQL injection.
  - Always include `ORDER BY` before `OFFSET` / `LIMIT` — without explicit ordering, PostgreSQL can return rows in inconsistent order across pages.
  - Compute `total` **after** `.where(...)` filters and **before** `.offset()` / `.limit()`, so pagination metadata reflects the full filtered result set.
  - Check `if min_marks is not None:` (not `if min_marks:`) so `min_marks=0` isn't skipped.
