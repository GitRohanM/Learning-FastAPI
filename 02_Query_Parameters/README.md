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
- **Why paginate:** Splits large datasets into smaller pages instead of returning every record at once, keeping responses fast and predictable.
- **Core parameters (page-based):**
  - `page` — 1-indexed page number to fetch (`ge=1`, default `1`).
  - `limit` — maximum number of records per page (`ge=1`, capped with `le=100`).
- **Offset & page calculations:**
  - `offset = (page - 1) * limit` — number of records to skip before the current page (e.g., `page=2, limit=10` → `offset=10`, items `10..19`).
  - `students[offset : offset + limit]` — slices out the records for the requested page.
  - `total_pages = math.ceil(total / limit)` — total available pages (`0` when `total == 0`).
- Return pagination metadata alongside the sliced data so clients know their current page and how many pages remain:
  ```python
  import math
  from fastapi import Query


  @app.get("/students/paginated")
  def paginate_students(
      page: int = Query(1, ge=1, description="Page number (starts at 1)"),
      limit: int = Query(10, ge=1, le=100, description="Records per page"),
  ):
      students = load_data()
      total = len(students)
      total_pages = math.ceil(total / limit)
      offset = (page - 1) * limit
      paginated = students[offset : offset + limit]
      return {
          "page": page,
          "limit": limit,
          "total": total,
          "total_pages": total_pages,
          "data": paginated,
      }
  ```
- **Combining Filter + Sort + Paginate:** Always run in order **Filter → Sort → Paginate**, and compute `total` and `total_pages` *after* filtering and *before* slicing.
- **Gotchas:**
  - Enforce `ge=1` on `page` (avoiding negative offsets like `page=0` → `offset = -limit`) and `ge=1, le=100` on `limit` via `Query()` so invalid inputs return `422` and clients cannot dump the entire dataset at once.
  - When `page > total_pages` (`offset >= total`), Python slicing safely returns `[]` with `200 OK` (no `IndexError`).
  - Keep static paths like `/students/paginated` *above* dynamic paths like `/students/{student_id}`.
