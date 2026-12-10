# Learning FastAPI ⚡

Welcome to my FastAPI learning repository!

This repository documents my daily journey learning backend development with **FastAPI**—from core routing and Pydantic data validation to **PostgreSQL + SQLAlchemy**, **Docker**, and cloud deployment on **Render**—while building a complete **Student Management API**.

- **Course:** [FastAPI Full Course: Build & Deploy a Real API (Pydantic + PostgreSQL + Docker)](https://www.youtube.com/watch?v=pGQfWLN2tMY) — *Sheryians AI School* (Instructor: Tanishq Vyas)
- **Daily Journal:** [DAILY_LOG.md](./DAILY_LOG.md)

---

## Course Roadmap & Progress

| Status | Folder | Video Timestamps | Topics Covered |
| :---: | :--- | :--- | :--- |
| ✅ | [01_FastAPI_Basics](./01_FastAPI_Basics) | `00:00:00 – 01:19:20` | Client-server API basics, venv, Uvicorn, Swagger UI (`/docs`), HTTP methods & status codes, JSON helper, Path params & `HTTPException` |
| 🔄 | [02_Query_Parameters](./02_Query_Parameters) | `01:19:20 – 02:29:30` | Query parameters, filtering, dynamic sorting (`sort_by` / `order`), pagination (`offset` / `limit`) |
| ⬜ | [03_Pydantic_Validation](./03_Pydantic_Validation) | `02:29:30 – 03:44:15` | `BaseModel`, type hints, `Field` constraints, `EmailStr`, `@field_validator`, `@computed_field`, `.model_dump()` |
| ⬜ | [04_CRUD_and_Frontend](./04_CRUD_and_Frontend) | `03:44:15 – 05:12:30` | `POST`, `PUT` (partial updates), `DELETE`, CORS (`CORSMiddleware`), testing with Streamlit & HTML/CSS/JS UI |
| ⬜ | [05_PostgreSQL_and_SQLAlchemy](./05_PostgreSQL_and_SQLAlchemy) | `05:12:30 – 06:27:15` | PostgreSQL + SQLAlchemy 2.0, `DATABASE_URL` & `.env`, Engine, `DeclarativeBase` models, `get_db` DI, Pydantic I/O schemas |
| ⬜ | [06_Database_CRUD_API](./06_Database_CRUD_API) | `06:27:15 – 07:44:10` | `response_model`, DB single fetch, create, update, delete, SQL-backed filter/sort/pagination |
| ⬜ | [07_Docker_and_Deploy](./07_Docker_and_Deploy) | `07:44:10 – 08:37:55` | `Dockerfile` (`python:3.12-slim`), `docker-compose.yml` (`postgres:16` + API), live deployment on Render |

---

## Quick Setup (After Cloning)

This repository pins **Python 3.12** (matching the course's Docker image) and uses **`uv`** for fast, reproducible environment setup.

### Option 1: Using `uv` (Recommended)

```bash
git clone https://github.com/GitRohanM/Learning-FastAPI.git
cd Learning-FastAPI

# Creates a Python 3.12 .venv and installs all locked dependencies
uv sync
```

Run any FastAPI app from inside its module folder with `uv run`:

```bash
cd 01_FastAPI_Basics
uv run uvicorn main:app --reload
```

Then open interactive Swagger UI at `http://127.0.0.1:8000/docs`.

### Option 2: Standard `venv` + `pip`

```bash
python -m venv .venv
# Windows PowerShell:
.\.venv\Scripts\Activate.ps1
# macOS / Linux:
# source .venv/bin/activate

pip install -r requirements.txt
```

> **Database & Docker Note (Days 5–7):** Copy `.env.example` to `.env` when you start Module 5 (`.env` is gitignored so credentials are never committed). Installing **Docker Desktop** gives you both PostgreSQL 16 and Docker Compose locally.

---

## Daily Learning Workflow

1. **Watch & Code Along** inside the current module folder (e.g., `01_FastAPI_Basics/`).
2. **Write Short Notes** in that folder's `README.md` (concepts, gotchas, commands).
3. **Log Your Progress** in [DAILY_LOG.md](./DAILY_LOG.md) and flip `⬜` → `✅` in the roadmap table above.
4. **Commit & Push Daily:**

```bash
git status
git add .
git commit -m "day-01: FastAPI basics, Swagger UI, and path parameters"
git push
```

---

## References

- [FastAPI Official Documentation](https://fastapi.tiangolo.com/)
- [Pydantic v2 Documentation](https://docs.pydantic.dev/latest/)
- [SQLAlchemy 2.0 Documentation](https://docs.sqlalchemy.org/en/20/)
- Course Companion Code — [Part 1 (FastAPI)](https://github.com/tanishq-latent/FastAPI) · [Part 2 (FastAPI + Postgres)](https://github.com/tanishq-latent/FastAPI-and-Postgres)

---

**One endpoint at a time. Keep shipping!** 🚀
