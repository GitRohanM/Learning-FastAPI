# Daily Learning Log 📓

Tracking daily progress through the **FastAPI Full Course** (8h 38m).

## Progress Summary

| Day | Date | Module | Timestamps Covered | Status | Notes |
| :---: | :---: | :--- | :--- | :---: | :--- |
| Day 0 | 2026-12-08 | Repo & Environment Setup | — | ✅ | Created repo structure, roadmap, and Python 3.12 `uv` config |
| Day 1 | 2026-12-09 | [01_FastAPI_Basics](./01_FastAPI_Basics) | `00:00:00 – 01:19:20` | ✅ | API basics, Uvicorn, Swagger UI, HTTP methods & status codes, JSON helper, `Path()` & `HTTPException` |
| Day 2 | 2026-12-10 | [02_Query_Parameters](./02_Query_Parameters) | `01:19:20 – 02:29:30` | ✅ | Query parameters, `Query()`, filtering, sorting, and page-based pagination |
| Day 3 | 2026-12-11 | [03_Pydantic_Validation](./03_Pydantic_Validation) | `02:29:30 – 03:44:15` | ✅ | Pydantic v2 `BaseModel`, `Field()`, `EmailStr`, `@field_validator`, `@computed_field`, `.model_dump()` |
| Day 4 | — | [04_CRUD_and_Frontend](./04_CRUD_and_Frontend) | `03:44:15 – 05:12:30` | ⬜ | — |
| Day 5 | — | [05_PostgreSQL_and_SQLAlchemy](./05_PostgreSQL_and_SQLAlchemy) | `05:12:30 – 06:27:15` | ⬜ | — |
| Day 6 | — | [06_Database_CRUD_API](./06_Database_CRUD_API) | `06:27:15 – 07:44:10` | ⬜ | — |
| Day 7 | — | [07_Docker_and_Deploy](./07_Docker_and_Deploy) | `07:44:10 – 08:37:55` | ⬜ | — |

---

## Daily Entry Template

Copy this block each day under **Entries** below:

```markdown
### Day X — YYYY-MM-DD — <Module Name>
- **Timestamps watched:** `HH:MM:SS – HH:MM:SS`
- **Folder:** `<folder-name>/`
- **What I learned:**
  - 
- **What I built / endpoints tested:**
  - `GET /...` — 
- **Gotchas / Key takeaways:**
  - 
- **Next up:**
  - 
```

---

## Entries

### Day 0 — 2026-12-08 — Setup & Course Planning
- **Timestamps watched:** Course overview & curriculum planning
- **Folder:** Root setup (`README.md`, `DAILY_LOG.md`, `pyproject.toml`, `requirements.txt`)
- **What I did:**
  - Analyzed the 8h 38m FastAPI course syllabus and broke it into 7 focused modules.
  - Set up `Learning-FastAPI` with Python 3.12 pinned via `.python-version` and `uv` dependencies (`fastapi`, `uvicorn`, `pydantic[email]`, `sqlalchemy`, `psycopg[binary]`, `python-dotenv`).
- **Next up:**
  - Clone the repo locally, run `uv sync`, and start **Day 1 (`01_FastAPI_Basics`)**.

### Day 1 — 2026-12-09 — FastAPI Basics, HTTP & Path Parameters
- **Timestamps watched:** `00:00:00 – 01:19:20`
- **Folder:** `01_FastAPI_Basics/`
- **What I learned:**
  - Client-server API basics and how FastAPI uses Starlette, Pydantic, and Python type hints.
  - Running a local ASGI server with Uvicorn (`--reload`) and exploring interactive docs at `/docs` (Swagger UI) and `/redoc`.
  - HTTP methods (`GET`, `POST`, `PUT`, `DELETE`) and status code categories (`2xx`, `3xx`, `4xx` including `422`, `5xx`).
  - Loading mock student data from `students.json` via a reusable `load_data()` helper.
  - Dynamic path parameters, raising `HTTPException` (`404`), and adding metadata/constraints with `Path()`.
- **Gotchas / Key takeaways:**
  - Always `raise` `HTTPException` rather than returning it.
  - Define static routes (e.g., `/students/summary`) before dynamic routes (`/students/{student_id}`).
  - Run Uvicorn from inside `01_FastAPI_Basics/` when loading `"students.json"` via a relative path.
- **Next up:**
  - Start **Day 2 (`02_Query_Parameters`)** — query parameters, filtering, sorting, and pagination.

### Day 2 — 2026-12-10 — Query Parameters: Filtering & Sorting (In Progress)
- **Timestamps watched:** `01:19:20 – 02:06:40`
- **Folder:** `02_Query_Parameters/`
- **What I learned:**
  - Path parameters (identify a specific resource) vs. query parameters (filter, sort, or narrow a collection).
  - Optional vs. required query params, automatic `bool` parsing, and `Query()` defaults, metadata, and validation bounds.
  - Filtering student records sequentially with multiple optional query params and case-insensitive matching.
  - Dynamic sorting via `sort_by` and `order` (`asc`/`desc`), validating allowed values with an allowlist and `HTTPException(status_code=400)`.
- **Gotchas / Key takeaways:**
  - Check `if min_marks is not None:` instead of `if min_marks:` so `0` isn't skipped as falsy.
  - Return `[]` with `200 OK` when no records match a filter (not `404`).
  - Always validate `sort_by` before indexing `s[sort_by]` to prevent `KeyError` (`500`).
- **Next up:**
  - Complete **Pagination (`02:06:40 – 02:29:30`)** (`offset`, `limit`, and calculation) and finish Module 2 notes.

### Day 3 — 2026-12-11 — Page-Based Pagination & Pydantic v2 Validation
- **Timestamps watched:** `02:06:40 – 03:44:15`
- **Folder:** `02_Query_Parameters/` (completed) & `03_Pydantic_Validation/`
- **What I learned:**
  - Finished Module 2 with page-based pagination (`page` & `limit`), computing `offset = (page - 1) * limit`, slicing `students[offset : offset + limit]`, and returning `total_pages = math.ceil(total / limit)`.
  - Why Python type hints aren't enforced at runtime and how Pydantic v2 validates/coerces data (turning failures into `422 Unprocessable Entity` in FastAPI).
  - Creating `BaseModel` schemas with required vs. optional fields, `Field()` constraints (`gt`, `ge`, `lt`, `le`, `min_length`, `max_length`, `pattern`), and email validation via `EmailStr` (`pydantic[email]`).
  - Adding custom validation/normalization with `@field_validator` (`mode="after"` / `mode="before"`) and deriving read-only fields like `grade` via `@computed_field` + `@property`.
  - Serializing models with `.model_dump()` and `.model_dump_json()` using `include`, `exclude`, `exclude_unset`, and `exclude_none`.
- **Gotchas / Key takeaways:**
  - Enforce `ge=1` on `page` (preventing negative offsets) and `ge=1, le=100` on `limit`; always run **Filter → Sort → Paginate** and compute totals before slicing.
  - Always place `@computed_field` above `@property`, return the value from `@field_validator`, and raise `ValueError` on validation failure.
  - `EmailStr` requires `email-validator` (`pydantic[email]`), and Pydantic v2 replaces `.dict()`/`.json()` with `.model_dump()`/`.model_dump_json()`.
- **Next up:**
  - Start **Day 4 (`04_CRUD_and_Frontend`)** — `POST`, `PUT` (partial updates), `DELETE`, CORS, and frontend integration.
