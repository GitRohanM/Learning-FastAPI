# 05 — PostgreSQL, SQLAlchemy 2.0 & Dependency Injection

**Video Timestamps:** `05:12:30 – 06:27:15` (~1h 15m)

## Chapters Checklist

- [ ] `05:12:30` — Connecting FastAPI to PostgreSQL via SQLAlchemy
- [ ] `05:17:30` — `DATABASE_URL`, `.env` Setup (`python-dotenv`) & Creating the Engine
- [ ] `05:44:40` — Defining SQLAlchemy Database Models (`DeclarativeBase`)
- [ ] `05:55:00` — Managing Database Sessions with `get_db` & Dependency Injection (`Depends`)
- [ ] `06:01:00` — Full API Rewrite: Pydantic Input/Output Schemas

## Prerequisites Reminder

- Copy root `.env.example` to `.env` and set your `DATABASE_URL`.
- Make sure PostgreSQL is running locally (native Postgres or a `postgres:16` Docker container).

## My Notes

### 1. Connecting FastAPI to PostgreSQL via SQLAlchemy
- **Why replace `students.json` with PostgreSQL:** Flat JSON files break under concurrent requests (race conditions / file corruption), lack real uniqueness and type constraints, and force reading/rewriting the entire file on every change. PostgreSQL provides ACID transactions, indexes, constraints, and safe multi-user concurrency.
- **SQLAlchemy + `psycopg` roles:**
  - **SQLAlchemy 2.0 (ORM):** Maps Python classes to database tables and translates Python objects/operations into SQL.
  - **`psycopg[binary]` (DBAPI driver):** Low-level PostgreSQL driver that SQLAlchemy uses under the hood to talk to the Postgres server.
- **Clean multi-file layout:** Split database and API responsibilities instead of keeping everything in one file:
  - `database.py` — `DATABASE_URL`, `engine`, `SessionLocal`, `Base`, and `get_db()`.
  - `models.py` — SQLAlchemy ORM models (database tables).
  - `schemas.py` — Pydantic v2 schemas (request validation & response serialization).
  - `main.py` — FastAPI app, table creation, and routes.

### 2. `DATABASE_URL`, `.env` Setup (`python-dotenv`) & Creating the Engine
- **Connection URL format:** `dialect+driver://user:password@host:port/dbname`
  - Example (from `.env.example`): `postgresql+psycopg://postgres:postgres@localhost:5432/studentdb`
  - Specify `+psycopg` for `psycopg` v3 (used in this repo); plain `postgresql://` defaults to `psycopg2`.
- **Keep credentials out of source code:** Put `DATABASE_URL` in a local `.env` file (gitignored) and load it at startup with `python-dotenv` (`load_dotenv()`).
- **Setting up `engine`, `SessionLocal`, and `Base` (`database.py`):**
  ```python
  import os
  from dotenv import load_dotenv
  from sqlalchemy import create_engine
  from sqlalchemy.orm import DeclarativeBase, sessionmaker

  load_dotenv()

  DATABASE_URL = os.getenv("DATABASE_URL")
  if not DATABASE_URL:
      raise ValueError("DATABASE_URL is not set in the environment")

  engine = create_engine(DATABASE_URL, pool_pre_ping=True)
  SessionLocal = sessionmaker(bind=engine, autoflush=False, expire_on_commit=False)


  class Base(DeclarativeBase):
      pass
  ```
- **Key concepts:**
  - `create_engine()` creates a lazy connection pool — no live DB connection is opened until a query or session actually executes.
  - `pool_pre_ping=True` tests pooled connections before use so dropped/restarted Postgres connections recover cleanly.
  - `SessionLocal` is a factory that spawns a fresh `Session` per request.
- **Gotchas:**
  - Never commit `.env` to Git — commit only `.env.example` with placeholder credentials.
  - URL-encode special characters in DB passwords (e.g., `@` → `%40`, `#` → `%23`) inside `DATABASE_URL`, or URL parsing fails.
  - In SQLAlchemy 2.0, `autocommit=False` was removed from `sessionmaker()` — commits are always explicit via `db.commit()`.

### 3. Defining SQLAlchemy Database Models (`DeclarativeBase`)
- **SQLAlchemy 2.0 typed declarative style:** Subclass `Base(DeclarativeBase)` and define columns with `Mapped[...]` + `mapped_column(...)` so both SQLAlchemy and type checkers know exact column types and nullability.
- **Student ORM model (`models.py`):**
  ```python
  from sqlalchemy import Float, Integer, String
  from sqlalchemy.orm import Mapped, mapped_column
  from database import Base


  class Student(Base):
      __tablename__ = "students"

      id: Mapped[int] = mapped_column(Integer, primary_key=True, index=True)
      name: Mapped[str] = mapped_column(String(50), nullable=False)
      age: Mapped[int] = mapped_column(Integer, nullable=False)
      marks: Mapped[float] = mapped_column(Float, nullable=False)
      course: Mapped[str] = mapped_column(String(50), nullable=False)
      email: Mapped[str] = mapped_column(String(120), unique=True, index=True, nullable=False)
      city: Mapped[str | None] = mapped_column(String(50), nullable=True)
  ```
- **Creating tables in Postgres:**
  ```python
  import models  # ensures Student is registered on Base.metadata
  from database import Base, engine

  Base.metadata.create_all(bind=engine)
  ```
- **Gotchas:**
  - **Import models before `create_all()`:** If `models.py` isn't imported first, `Base.metadata` has no tables registered and nothing gets created.
  - `Base.metadata.create_all()` only creates **missing** tables — it will **not** alter existing columns when you change a model (use **Alembic** migrations for schema changes in production).
  - `Mapped[str | None]` infers `nullable=True`; `Mapped[str]` infers `nullable=False`.

### 4. Managing Database Sessions with `get_db` & Dependency Injection (`Depends`)
- **Why use Dependency Injection (`Depends`)?** FastAPI automatically opens a fresh DB session for each request, injects it into the route, and closes it once the response finishes — even if an error is raised.
- **Yield dependency (`database.py`):**
  ```python
  from collections.abc import Generator
  from sqlalchemy.orm import Session


  def get_db() -> Generator[Session, None, None]:
      db = SessionLocal()
      try:
          yield db
      finally:
          db.close()
  ```
- **Injecting `db` into routes (`main.py`):**
  ```python
  from typing import Annotated
  from fastapi import Depends, FastAPI
  from sqlalchemy.orm import Session
  from database import get_db

  app = FastAPI()
  DBSession = Annotated[Session, Depends(get_db)]


  @app.get("/health")
  def health_check(db: DBSession):  # equivalent to: db: Session = Depends(get_db)
      return {"status": "ok"}
  ```
- **Execution lifecycle:** Code before `yield` runs before the endpoint → yielded `db` is passed into the route → code in `finally` runs after the response is sent, returning the connection to the pool.
- **Gotchas:**
  - Never share a single global `Session` across requests — SQLAlchemy sessions are not thread-safe and will mix transactions across concurrent users.
  - Always close the session in `finally:` (or `with SessionLocal() as db: yield db`) so failed requests never leak connections and exhaust the pool.
  - Use plain `def` (not `async def`) on routes using synchronous SQLAlchemy + `psycopg` so FastAPI runs them in its threadpool instead of blocking the event loop.

### 5. Full API Rewrite: Pydantic Input/Output Schemas
- **ORM Model vs. Pydantic Schema:**
  - **SQLAlchemy model (`models.py`)** represents the *database table* and storage constraints.
  - **Pydantic schemas (`schemas.py`)** represent the *API contract* — validating incoming payloads and shaping outgoing JSON responses.
- **Separate schemas per operation (`schemas.py`):**
  - `StudentBase` — shared validated fields across create/response schemas.
  - `StudentCreate(StudentBase)` — request body for `POST` (no `id`; Postgres generates it).
  - `StudentUpdate(BaseModel)` — request body for `PUT`/`PATCH` (every field optional `... | None = None`).
  - `StudentResponse(StudentBase)` — output schema for `response_model` (includes DB-generated `id`, computed fields like `grade`, and `from_attributes=True`).
  ```python
  from pydantic import BaseModel, ConfigDict, EmailStr, Field, computed_field


  class StudentBase(BaseModel):
      name: str = Field(..., min_length=2, max_length=50)
      age: int = Field(..., gt=0, lt=100)
      marks: float = Field(..., ge=0, le=100)
      course: str = Field(..., max_length=50)
      email: EmailStr
      city: str | None = Field(default=None, max_length=50)


  class StudentCreate(StudentBase):
      pass


  class StudentUpdate(BaseModel):
      name: str | None = Field(default=None, min_length=2, max_length=50)
      age: int | None = Field(default=None, gt=0, lt=100)
      marks: float | None = Field(default=None, ge=0, le=100)
      course: str | None = Field(default=None, max_length=50)
      email: EmailStr | None = None
      city: str | None = Field(default=None, max_length=50)


  class StudentResponse(StudentBase):
      model_config = ConfigDict(from_attributes=True)

      id: int

      @computed_field
      @property
      def grade(self) -> str:
          if self.marks >= 90:
              return "A"
          if self.marks >= 75:
              return "B"
          if self.marks >= 60:
              return "C"
          return "F"
  ```
- **Why `ConfigDict(from_attributes=True)` is required:** SQLAlchemy queries return ORM model instances (accessed via attributes like `student.name`), not Python `dict`s. Setting `from_attributes=True` allows Pydantic v2 to read attributes directly from ORM objects when FastAPI serializes them.
- **Gotchas:**
  - In Pydantic v2, use `model_config = ConfigDict(from_attributes=True)` instead of the deprecated v1 `class Config: orm_mode = True`.
  - Leave `id` out of `StudentCreate` so the database owns primary key generation instead of trusting client-provided IDs.
  - Separating input and output schemas prevents leaking internal columns (e.g., passwords or internal flags) and stops clients from overwriting server-managed fields.
