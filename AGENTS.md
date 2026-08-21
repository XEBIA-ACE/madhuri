# AGENTS.md — UserManagementService

> **AI Agent Scaffold Specification**
> Service: `UserManagementService` | Stack: Python · Flask · OAuth 2.0

---

## 1. Stack

| Technology / Library | Role |
|---|---|
| **Python 3.12** | Primary runtime |
| **Flask 3.x** | Web framework — routing, request/response lifecycle |
| **Flask-RESTful** | Resource-based REST endpoint organisation |
| **Authlib** | OAuth 2.0 client & server implementation |
| **Flask-Login** | Session and current-user management |
| **SQLAlchemy 2.x** | ORM for user/profile persistence |
| **Flask-Migrate (Alembic)** | Database schema migrations |
| **Flask-Bcrypt** | Password hashing |
| **Flask-Marshmallow / marshmallow** | Request validation and response serialisation |
| **PyJWT** | JWT access/refresh token encoding and decoding |
| **python-dotenv** | Environment variable loading from `.env` |
| **PostgreSQL** | Primary relational datastore |
| **Redis** | Token blocklist / refresh-token store |
| **pytest + pytest-flask** | Unit and integration test runner |
| **pytest-cov** | Coverage reporting |
| **factory_boy + Faker** | Test fixture factories |
| **Gunicorn** | WSGI production server |
| **Docker / docker-compose** | Containerisation and local orchestration |
| **GitHub Actions** | CI pipeline |

---

## 2. Project Structure

```
UserManagementService/
├── app/
│   ├── __init__.py                  # Application factory (create_app)
│   ├── extensions.py                # Flask extension instances (db, migrate, bcrypt, ma)
│   ├── config.py                    # Config classes: Base, Development, Testing, Production
│   │
│   ├── auth/                        # OAuth 2.0 & session auth domain
│   │   ├── __init__.py
│   │   ├── oauth.py                 # Authlib OAuth registry and provider setup
│   │   ├── routes.py                # /auth/* endpoints (login, logout, callback, refresh)
│   │   ├── schemas.py               # Marshmallow schemas for auth payloads
│   │   ├── services.py              # Token issuance, revocation, validation logic
│   │   └── decorators.py           # @require_token, @require_scope helpers
│   │
│   ├── users/                       # User registration & profile domain
│   │   ├── __init__.py
│   │   ├── models.py                # User, UserProfile SQLAlchemy models
│   │   ├── routes.py                # /users/* endpoints (register, me, profile CRUD)
│   │   ├── schemas.py               # Marshmallow schemas for user payloads
│   │   └── services.py             # Business logic: create_user, update_profile, etc.
│   │
│   ├── common/                      # Shared utilities
│   │   ├── __init__.py
│   │   ├── errors.py                # Custom exception classes & global error handlers
│   │   ├── pagination.py            # Reusable pagination helper
│   │   └── validators.py           # Cross-domain field validators
│   │
│   └── cli.py                       # Flask CLI commands (seed, create-admin, etc.)
│
├── migrations/                      # Alembic migration files (auto-generated)
│
├── tests/
│   ├── conftest.py                  # pytest fixtures: app, client, db session, factories
│   ├── factories.py                 # factory_boy model factories (UserFactory, etc.)
│   │
│   ├── unit/
│   │   ├── auth/
│   │   │   ├── test_services.py     # Token issuance/revocation logic
│   │   │   └── test_decorators.py  # Decorator behaviour under various token states
│   │   └── users/
│   │       ├── test_models.py       # Model constraints, property methods
│   │       └── test_services.py    # User creation, profile update business rules
│   │
│   └── integration/
│       ├── auth/
│       │   └── test_auth_routes.py  # Full HTTP flow: login, refresh, logout, OAuth callback
│       └── users/
│           └── test_user_routes.py  # Register, fetch profile, update, delete flows
│
├── .env.example                     # Template for required environment variables
├── .env                             # Local secrets — NEVER committed
├── .gitignore
├── .flake8                          # Linting configuration
├── pyproject.toml                   # Project metadata, tool config (black, isort, pytest)
├── requirements.txt                 # Pinned production dependencies
├── requirements-dev.txt             # Dev/test dependencies
├── Dockerfile
├── docker-compose.yml
├── docker-compose.override.yml      # Local dev overrides (volume mounts, debug mode)
├── .github/
│   └── workflows/
│       └── ci.yml                   # GitHub Actions CI pipeline
├── tasks.md                         # Agent-generated task tracker (see §3)
└── AGENTS.md                        # This file
```

---

## 3. Required Workflow

The agent **must** follow these steps in order. Do not skip or reorder them.

```
Step 1 — READ SPECS
  • Read all story/feature specification documents provided.
  • Identify every endpoint, model field, OAuth provider, and business rule.
  • Note any acceptance criteria and edge cases explicitly.

Step 2 — CREATE tasks.md
  • Create tasks.md at the project root before writing any code.
  • Break work into atomic tasks grouped by: Models → Migrations → Services →
    Routes → Schemas → Auth/OAuth → Tests → Docker → CI.
  • Each task must have: ID, description, acceptance criterion, status (TODO).
  • Update task status to IN_PROGRESS / DONE as work proceeds.

Step 3 — SCAFFOLD
  • Generate the full directory tree from §2.
  • Populate config.py, extensions.py, and create_app() factory first.
  • Register blueprints inside create_app(); never import app at module level.

Step 4 — IMPLEMENT
  • Implement in this order:
      models → schemas → services → routes → auth/oauth → cli → error handlers
  • Each module must be complete and importable before moving to the next.
  • All secrets must be read from environment variables via config.py — never hardcoded.

Step 5 — TEST
  • Write tests alongside each module (not after all modules are done).
  • Run: pytest --cov=app --cov-report=term-missing
  • Coverage must reach ≥ 90% before proceeding.
  • Fix failures immediately; do not accumulate red tests.

Step 6 — VALIDATE
  • docker-compose up --build must succeed with zero errors.
  • All endpoints must return correct HTTP status codes against a local DB.
  • Run flask db upgrade inside the container and confirm schema matches models.
  • Re-run full test suite inside the container: docker-compose exec app pytest.
  • Mark all tasks.md items DONE only after validation passes.
```

---

## 4. Coding Conventions

### General Python
- **Style:** PEP 8, enforced by `black` (line length 88) and `isort` (profile = black).
- **Type hints:** Required on all function signatures; use `from __future__ import annotations`.
- **Docstrings:** Google-style on all public functions, classes, and modules.
- **No bare `except:`** — always catch specific exception types.
- **f-strings** over `.format()` or `%` formatting throughout.

### Flask Patterns
- **Application factory** pattern only — `create_app(config_name: str) -> Flask`.
- **Blueprints** for every domain (`auth_bp`, `users_bp`); registered in `create_app()`.
- **No global `app` object** outside the factory and entry point.
- Route handlers must be thin — delegate all logic to `services.py`.
- Use `Flask-RESTful` `Resource` classes for all endpoints; no bare `@app.route`.
- Return consistent JSON envelopes:
  ```json
  { "data": {}, "message": "string", "status": 200 }
  ```
  Errors:
  ```json
  { "error": "string", "detail": "string", "status": 4xx }
  ```

### Naming Conventions
| Artefact | Convention | Example |
|---|---|---|
| Files / modules | `snake_case` | `user_services.py` |
| Classes | `PascalCase` | `UserProfile` |
| Functions / variables | `snake_case` | `get_user_by_id` |
| Constants | `UPPER_SNAKE_CASE` | `MAX_LOGIN_ATTEMPTS` |
| URL paths | `kebab-case` | `/users/reset-password` |
| DB table names | `snake_case`, plural | `user_profiles` |
| Env variables | `UPPER_SNAKE_CASE` | `DATABASE_URL` |

### SQLAlchemy
- Use **declarative base** via `db.Model`.
- Every model must define `__tablename__` explicitly.
- Include `created_at` and `updated_at` timestamp columns on every table.
- Use `UUID` primary keys (`sqlalchemy.dialects.postgresql.UUID`).
- Relationships must declare `lazy="select"` or `lazy="joined"` explicitly.

### OAuth 2.0
- Use **Authlib's Flask OAuth registry** — do not hand-roll OAuth flows.
- Store provider tokens in Redis with TTL equal to the provider's `expires_in`.
- Issue internal short-lived JWT access tokens (15 min) and longer-lived refresh tokens (7 days).
- Refresh tokens must be stored in Redis and invalidated on logout (blocklist pattern).
- Scope validation must happen in `auth/decorators.py`, not inside route handlers.

---

## 5. Testing

### Framework & Tools
```
pytest
pytest-flask
pytest-cov
factory_boy
Faker
responses          # mock external OAuth HTTP calls
freezegun          # freeze time for token expiry tests
```

### Configuration (`pyproject.toml`)
```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
python_files = "test_*.py"
python_classes = "Test*"
python_functions = "test_*"
addopts = "--strict-markers --tb=short"

[tool.coverage.run]
source = ["app"]
omit = ["app/cli.py", "migrations/*"]

[tool.coverage.report]
fail_under = 90
show_missing = true
```

### `tests/conftest.py` Requirements
```python
# Must provide these fixtures at minimum:
@pytest.fixture(scope="session")
def app():          # create_app("testing") with in-memory/test DB

@pytest.fixture(scope="function")
def client(app):    # app.test_client()

@pytest.fixture(scope="function")
def db_session(app): # scoped DB session, rolls back after each test

@pytest.fixture
def auth_headers(client): # returns {"Authorization": "Bearer <test_token>"}
```

### Test Requirements by Layer

**Unit tests** (`tests/unit/`) — no HTTP, no real DB:
- Test every service function with mocked DB session.
- Test token encoding/decoding edge cases (expired, malformed, wrong scope).
- Test model property methods and validators.
- Test password hashing and comparison logic.

**Integration tests** (`tests/integration/`) — real Flask test client, test DB:
- Test full registration → login → profile update → logout flow.
- Test OAuth callback with mocked provider response (`responses` library).
- Test token refresh and revocation.
- Test all 4xx/5xx error responses with correct JSON envelope.
- Test duplicate registration returns `409 Conflict`.
- Test accessing protected routes without/with expired tokens.

### Running Tests
```bash
# All tests with coverage
pytest --cov=app --cov-report=term-missing

# Unit only
pytest tests/unit/ -v

# Integration only
pytest tests/integration/ -v

# Single module
pytest tests/unit/users/test_services.py -v

# Inside Docker
docker-compose exec app pytest --cov=app
```

---

## 6. Docker & CI

### `Dockerfile`
```dockerfile
# ── Stage 1: builder ──────────────────────────────────────────
FROM python:3.12-slim AS builder
WORKDIR /build
COPY requirements.txt .
RUN pip install --upgrade pip \
    && pip install --no-cache-dir --prefix=/install -r requirements.txt

# ── Stage 2: runtime ─────────────────────────────────────────
FROM python:3.12-slim AS runtime
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    FLASK_ENV=production
WORKDIR /app
COPY --from=builder /install /usr/local
COPY app/ ./app/
COPY migrations/ ./migrations/
COPY pyproject.toml .
EXPOSE 8000
CMD ["gunicorn", "app:create_app()", \
     "--bind", "0.0.0.0:8000", \
     "--workers", "4", \
     "--timeout", "60", \
     "--access-logfile", "-"]
```

### `docker-compose.yml`
```yaml
version: "3.9"
services:
  app:
    build: .
    ports: ["8000:8000"]
    env_file: .env
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_healthy
    command: >
      sh -c "flask db upgrade && gunicorn 'app:create_app()' --bind 0.0.0.0:8000"

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes: ["pg_data:/var/lib/postgresql/data"]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER}"]
      interval: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      retries: 5

volumes:
  pg_data:
```

### `docker-compose.override.yml` (local dev only — not committed)
```yaml
services:
  app:
    build:
      target: builder
    volumes:
      - .:/app
    environment:
      FLASK_ENV: development
      FLASK_DEBUG: "1"
    command: flask run --host=0.0.0.0 --port=8000 --reload
```

### `.github/workflows/ci.yml`
```yaml
name: CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: "3.12" }
      - run: pip install black isort flake8
      - run: black --check app/ tests/
      - run: isort --check-only app/ tests/
      - run: flake8 app/ tests/

  test:
    runs-on: ubuntu-latest
    needs: lint
    services:
      postgres:
        image: postgres:16-alpine
        env:
          POSTGRES_DB: test_db
          POSTGRES_USER: test_user
          POSTGRES_PASSWORD: test_pass
        options: >-
          --health-cmd pg_isready
          --health-interval 5s
          --health-retries 5
      redis:
        image: redis:7-alpine
        options: >-
          --health-cmd "redis-cli ping"
          --health-interval 5s
          --health-retries 5
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: {