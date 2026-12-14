# Tasks: Shared Rules

Technology stack (decided): Python with FastAPI for the backend and React for the frontend. Choices made on top of that and open to change before work starts: PostgreSQL (psycopg driver) with SQLAlchemy and Alembic for storage, TypeScript with Vite and TanStack Query for the frontend, pytest for backend tests, Vitest with React Testing Library for frontend tests. These details live only in the `tasks.md` files; `spec.md` files stay free of technical content.

## T-00-1 Persist all application data
- Covers: REQ-010
- Depends on: T-00-5
- Description: Store transactions, categories (user-created) and budgets so they survive closing and reopening the application. Load stored data at start. Save on every add, edit, delete, rename and budget change, so a change is never lost if the application is closed right after it. A failed save must not leave partially changed data visible.
- Implementation:
  - Backend: PostgreSQL database (connection string from the `DATABASE_URL` setting, no default credentials committed) accessed through SQLAlchemy 2.x with the `psycopg` driver. Schema is created and changed only through Alembic migrations, run with `alembic upgrade head`. Foreign keys are enforced by PostgreSQL.
  - Backend: one database transaction per request (commit on success, roll back on any error) so a failed save leaves no partial change.
  - Tables: `categories`, `transactions`, `budget_versions` (defined in T-01-1, T-02-1 and T-05-3).
  - Tests: pytest creates data, reopens the application against the same database, and checks the data is present. Tests run against a real PostgreSQL test database (not an in-memory substitute) so SQL behaviour matches production; each test runs in a rolled-back transaction or a freshly migrated schema.
- Done when: data created in one session is fully present in the next session (all acceptance criteria of REQ-010).

## T-00-2 Single user without login
- Covers: REQ-011
- Depends on: T-00-5
- Description: No sign-in, account or user-selection step exists. All data belongs to the one user and every feature is reachable on first open.
- Implementation:
  - Backend: no authentication or session middleware. The server binds to `127.0.0.1` by default. CORS allows only the local frontend development origin.
  - Frontend: no login or user-selection screen. The app loads straight into the transactions view.
  - Tests: every endpoint answers without any credentials header.
- Done when: every feature can be used from a fresh start with no credentials.

## T-00-3 Shared money handling
- Covers: REQ-005 (supports REQ-004, REQ-042)
- Depends on: T-00-5
- Description: Provide one shared way to read, validate, add, compare and display monetary amounts, used by transactions, totals, budgets and summaries. Amounts are exact to 2 decimal places and sums must not produce rounding drift (for example 0.1 + 0.2 equals 0.30). There is no currency choice and no conversion.
- Implementation:
  - Backend: `app/money.py` is the only place that converts amounts. `parse_amount(text)` accepts a decimal string matching `^\d+(\.\d{1,2})?$` and returns an integer number of minor units (cents); it rejects values that are zero, negative, empty or have more than 2 decimals. `format_amount(cents)` returns a string with exactly 2 decimals (`"10.50"`). All sums and comparisons use integer cents. Floats are never used for money.
  - API: amounts are sent and received as decimal strings (`"10.55"`), not JSON numbers, so no precision is lost.
  - Frontend: `src/lib/money.ts` only formats and validates strings. It does not do arithmetic on amounts. All totals and sums come from the backend. No currency symbol or selector is shown (the symbol to display is not defined by the specs).
  - Tests: unit tests for `0.1 + 0.2` as cents, `10.999` rejected, `0`, `-1`, `0.01`, `10`, `10.5`, `10.55`.
- Done when: sums and comparisons of amounts with 2 decimal places are exact, and no currency selection exists anywhere.

## T-00-4 Shared calendar-month rules
- Covers: supports REQ-036, REQ-044, REQ-052, REQ-054
- Depends on: T-00-5
- Description: Define once what "a month" is (calendar month from the first to the last day) and how a transaction date maps to a month, including future dates. Totals, budgets and the summary must all use this same definition and the same "current month".
- Implementation:
  - Backend: `app/months.py` provides `month_of(date)` returning `YYYY-MM`, `month_bounds(ym)` returning the first day and the first day of the next month, and `current_month()` based on the server's local date. Dates are stored in PostgreSQL `DATE` columns (no time zone) and exchanged as ISO `YYYY-MM-DD` strings, so the date entered is the date stored.
  - API: months are passed as `month=YYYY-MM` query parameters.
  - Tests: 2026-01-31 and 2026-02-01 fall in different months, including a leap-year February and a December-to-January boundary.
- Done when: a transaction dated on the last day or first day of a month is assigned to the correct month in every module.

## T-00-5 Project setup and structure
- Covers: supports all requirements (no REQ of its own)
- Depends on: none
- Description: Create the two applications and make them run together locally.
- Implementation:
  - Layout: `backend/` (FastAPI) and `frontend/` (React) at the repository root.
  - Backend: Python 3.12, FastAPI, Uvicorn, SQLAlchemy 2.x, psycopg 3, Alembic, Pydantic v2, pytest. Code split into `app/routers/` (one router per module: categories, transactions, totals, budgets, summary), `app/models.py`, `app/schemas.py`, `app/money.py`, `app/months.py`. Dependencies pinned in `backend/requirements.txt`.
  - Frontend: React with TypeScript, built with Vite, TanStack Query for server data, Vitest and React Testing Library. Vite dev server proxies `/api` to the backend.
  - API: all routes under `/api`. Automatic OpenAPI documentation stays enabled.
  - Database: uses a locally installed PostgreSQL (no Docker). Two databases are created by hand, one for development and one for tests, and their connection strings are set in the `DATABASE_URL` environment variable (development) and `TEST_DATABASE_URL` (tests). No credentials are committed.
  - Run: documented commands to create the two databases, run migrations (`alembic upgrade head`), start the backend, start the frontend, and run both test suites.
- Done when: both apps start, the frontend can call a health endpoint through the proxy, and both test suites run (even if with a single placeholder test).

## T-00-6 Common error handling
- Covers: supports REQ-002, REQ-004, REQ-014, REQ-020, REQ-042
- Depends on: T-00-5
- Description: Define one error format so every module reports problems the same way.
- Implementation:
  - Backend: validation errors return 422 with a list of `{field, message}`; conflicts such as duplicate category name or deleting a used category return 409 with `{message}`; missing records return 404 with `{message}`. Messages are written for end users.
  - Frontend: one helper maps these responses to field errors in forms and to a message for conflicts.
- Done when: each module's tests assert these status codes and message shapes.
