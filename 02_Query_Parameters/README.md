# 02 — Query Parameters: Filtering, Sorting & Pagination

**Video Timestamps:** `01:19:20 – 02:29:30` (~1h 10m)

## Chapters Checklist

- [ ] `01:19:20` — Introduction to Query Parameters
- [ ] `01:25:15` — Filtering Data with Query Parameters
- [ ] `01:43:50` — Sorting Data (`sort_by` & `order` Logic)
- [ ] `02:06:40` — Implementing Pagination (`offset`, `limit` & Calculation)

## Run Local Server

```bash
uv run uvicorn main:app --reload --app-dir 02_Query_Parameters
```

## My Notes

### 1. Introduction to Query Parameters
- **What they are:** `key=value` pairs appended after `?` in a URL and separated by `&` (e.g., `/students?city=Delhi&limit=10`).
- **Path vs. Query parameters:**
  - **Path params** (`/students/{id}`) identify a *specific* resource.
  - **Query params** (`/students?city=Delhi&sort_by=marks`) *modify or narrow* a collection (filter, sort, paginate).
- **How FastAPI detects them:** Any endpoint parameter **not** declared in the route path is automatically treated as a query parameter.
  - Providing a default value (e.g., `city: str | None = None`) makes it **optional**; omitting a default makes it **required** (missing it returns `422`).
- Use **`Query()`** as the parameter default for Swagger metadata (`description`, `examples`) and validation constraints (`ge`, `le`, `min_length`, `max_length`).
- **Gotcha:** FastAPI auto-converts `bool` query params from `true`/`false`, `1`/`0`, `yes`/`no`, `on`/`off`.

### 2. Filtering Data with Query Parameters
- Apply optional filters sequentially so multiple query params combine naturally (AND logic):
  ```python
  from fastapi import Query


  @app.get("/students")
  def get_students(
      city: str | None = Query(None, description="Filter by city"),
      min_marks: float | None = Query(None, ge=0, le=100),
  ):
      students = load_data()
      if city is not None:
          students = [s for s in students if s["city"].lower() == city.lower()]
      if min_marks is not None:
          students = [s for s in students if s["marks"] >= min_marks]
      return students
  ```
- **Gotchas:**
  - Use `if min_marks is not None:` rather than `if min_marks:`, otherwise `min_marks=0` is treated as falsy and ignored.
  - Normalize text comparisons (`.strip().lower()`) for case-insensitive matching.
  - Returning `[]` with `200 OK` is standard when no records match a filter (not `404`).

### 3. Sorting Data (`sort_by` & `order` Logic)
- Let clients choose a field (`sort_by`) and direction (`order`: `"asc"` / `"desc"`).
- Validate allowed fields and sort directions against an allowlist and raise `HTTPException(status_code=400, ...)` on invalid input:
  ```python
  from fastapi import HTTPException, Query


  @app.get("/students/sorted")
  def sort_students(
      sort_by: str = Query("marks", description="Field to sort by: name, age, or marks"),
      order: str = Query("asc", description="Sort order: asc or desc"),
  ):
      valid_fields = ["name", "age", "marks"]
      if sort_by not in valid_fields:
          raise HTTPException(status_code=400, detail=f"Invalid field. Choose from {valid_fields}")
      if order not in ["asc", "desc"]:
          raise HTTPException(status_code=400, detail="Invalid order. Choose 'asc' or 'desc'")

      students = load_data()
      return sorted(
          students,
          key=lambda s: s[sort_by],
          reverse=(order == "desc"),
      )
  ```
- **Gotchas:**
  - Never index `s[sort_by]` without validating `sort_by` first — an unknown key raises `KeyError` (`500`).
  - Keep static paths like `/students/sorted` *above* dynamic paths like `/students/{student_id}`.

### 4. Implementing Pagination (`offset`, `limit` & Calculation)

