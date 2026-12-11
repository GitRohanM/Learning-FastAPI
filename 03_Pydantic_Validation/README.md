# 03 — Pydantic v2 Data Validation & Models

**Video Timestamps:** `02:29:30 – 03:44:15` (~1h 15m)

## Chapters Checklist

- [ ] `02:29:30` — Pydantic Fundamentals & The Need for Data Validation
- [ ] `02:37:00` — Creating Pydantic `BaseModel`s & Type Hints
- [ ] `02:45:15` — Adding `Field` Constraints (`gt`, `lt`, `min_length`)
- [ ] `02:54:00` — Email Validation with `EmailStr` (`pydantic[email]`)
- [ ] `03:00:00` — Custom Validation using `@field_validator`
- [ ] `03:15:10` — Dynamic Grade Calculation using `@computed_field`
- [ ] `03:21:20` — Converting Models to Dict using `.model_dump()`

## Run Practice Script

```bash
uv run python 03_Pydantic_Validation/pydantic_basics.py
```

## My Notes

### 1. Pydantic Fundamentals & The Need for Data Validation
- **Why Python type hints aren't enough:** Type hints (`age: int`) are only for editors/linters — Python does **not** enforce them at runtime.
- **What Pydantic does:** Validates incoming data against your schema at runtime, coerces compatible types (e.g., `"21"` → `21`), and raises a clear `ValidationError` when input is invalid.
- **How FastAPI uses it:** Automatically validates request bodies and serializes responses; failed validation immediately returns `422 Unprocessable Entity` with field-level error details.

### 2. Creating Pydantic `BaseModel`s & Type Hints
- Define a data schema by inheriting from `pydantic.BaseModel` and declaring typed attributes:
  ```python
  from pydantic import BaseModel


  class Student(BaseModel):
      name: str
      age: int
      marks: float
      city: str | None = None  # optional field with default
  ```
- Fields without defaults are **required**; fields with defaults are **optional**.
- **Gotcha:** Pydantic v2 coerces compatible inputs by default (e.g., `"85.5"` → `85.5`), so `"twenty"` fails while `"20"` succeeds for an `int`.

### 3. Adding `Field` Constraints (`gt`, `lt`, `min_length`)
- Use `Field()` to enforce value bounds, string lengths, regex patterns, and Swagger/OpenAPI metadata:
  ```python
  from pydantic import BaseModel, Field


  class Student(BaseModel):
      name: str = Field(..., min_length=2, max_length=50, description="Student full name")
      age: int = Field(..., gt=0, lt=100)
      marks: float = Field(..., ge=0, le=100)
      city: str | None = Field(default=None, max_length=50)
  ```
- **Common constraints:**
  - Numbers: `gt` (`>`), `ge` (`>=`), `lt` (`<`), `le` (`<=`).
  - Strings / lists: `min_length`, `max_length`, `pattern` (regex).
  - `...` marks a field as **required** when attaching `Field(...)` metadata/constraints.

### 4. Email Validation with `EmailStr` (`pydantic[email]`)
- Use `EmailStr` instead of `str` to automatically validate email structure (rejects missing `@`, spaces, or malformed domains):
  ```python
  from pydantic import BaseModel, EmailStr


  class Student(BaseModel):
      name: str
      email: EmailStr
  ```
- **Gotcha:** `EmailStr` requires the `email-validator` extra — install it with `pydantic[email]` (already listed in `pyproject.toml`), otherwise importing/defining the model raises an `ImportError`.

### 5. Custom Validation using `@field_validator`
- Add custom rules or transform/clean field values with `@field_validator("<field>")` + `@classmethod`:
  ```python
  from pydantic import BaseModel, EmailStr, field_validator


  class Student(BaseModel):
      name: str
      email: EmailStr

      @field_validator("name")
      @classmethod
      def clean_name(cls, value: str) -> str:
          cleaned = value.strip()
          if not cleaned:
              raise ValueError("Name cannot be blank")
          return cleaned.title()

      @field_validator("email")
      @classmethod
      def check_domain(cls, value: EmailStr) -> EmailStr:
          allowed = ("gmail.com", "college.edu")
          if value.split("@")[-1] not in allowed:
              raise ValueError(f"Email domain must be one of {allowed}")
          return value
  ```
- **Gotchas:**
  - Always **return** the validated/transformed `value`, and raise `ValueError` on invalid input so Pydantic turns it into a `ValidationError` (`422` in FastAPI).
  - `mode="after"` (default) runs *after* Pydantic's type parsing; use `mode="before"` to inspect raw input before coercion.

### 6. Dynamic Grade Calculation using `@computed_field`
- Compute derived, read-only fields on the fly from existing attributes without asking the client to send them:
  ```python
  from pydantic import BaseModel, computed_field


  class Student(BaseModel):
      name: str
      marks: float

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
- Computed fields are automatically included in `.model_dump()`, `.model_dump_json()`, and FastAPI JSON responses.
- **Gotcha:** Always place `@computed_field` **above** `@property`.

### 7. Converting Models to Dict using `.model_dump()`
- Serialize a model instance to a plain Python `dict` with `.model_dump()` (or directly to a JSON string with `.model_dump_json()`):
  ```python
  student = Student(name="Rohan", marks=88)

  student.model_dump()                           # {"name": "Rohan", "marks": 88.0, "grade": "B"}
  student.model_dump(include={"name", "grade"})  # keep only selected fields
  student.model_dump(exclude={"marks"})          # omit specific fields
  student.model_dump(exclude_unset=True)         # only fields explicitly passed in
  student.model_dump(exclude_none=True)          # drop fields whose value is None
  ```
- **Key use case:** `exclude_unset=True` is especially useful for partial updates (`PUT`/`PATCH`) so omitted fields don't overwrite existing data with defaults.
- **Gotcha:** In Pydantic v2, use `.model_dump()` and `.model_dump_json()` instead of the deprecated v1 `.dict()` and `.json()` methods.
