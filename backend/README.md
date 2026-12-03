# Backend foundation

English / [简体中文](README_CN.md)

This backend implements the identity, voter roster, election/candidate,
ballot/participation/voting, and result/counting/publication workflows described
in Architecture v0.2 and SRS v0.1. All operations in the API v0.1 draft are
registered, with an additional eligible-voter lookup used by election creation.
For a complete local instructor demo, see the [deployment guide](../DEPLOYMENT.md)
([简体中文](../DEPLOYMENT_CN.md)).

## Implemented scope

- FastAPI application factory, `/api/v1` routing, generated development OpenAPI.
- API → service → repository; a composition root wires dependencies. Services
  own unit-of-work transactions; repositories never commit or access HTTP types.
- Validated environment configuration, least-privilege MySQL runtime account,
  connection pooling, UTC MySQL sessions, deterministic connection disposal.
- All eight existing ORM tables in one shared metadata definition, imported by
  both runtime and bootstrap. No schema change or automatic startup DDL.
- JSON success/error envelopes, sanitized validation/404/405/500 handling,
  strict request fields, explicit CORS origin and `Cache-Control: no-store`.
- bcrypt cost 12, configurable JWT lifetime (default 60 minutes), per-request
  account/role checks. No registration, refresh tokens or hardcoded demo accounts.

| Route | Access | Status |
| --- | --- | --- |
| `POST /api/v1/auth/login` | Public JSON username/password | Implemented |
| `GET /api/v1/auth/me` | Bearer token; account must remain ACTIVE | Implemented |
| `GET /health/live` | Public operational probe, no database access | Implemented |
| `GET /health/ready` | Public operational probe, database `SELECT 1` | Implemented |
| `GET /api/v1/elections` and `GET /api/v1/elections/{id}` | Authenticated; visibility-filtered | Implemented |
| `POST /api/v1/elections` | ADMIN; atomic DRAFT and initial roster creation | Implemented |
| `PATCH /api/v1/elections/{id}` | ADMIN; DRAFT only | Implemented |
| `POST /api/v1/elections/{id}/open` and `/close` | ADMIN; time-window and lifecycle checks | Implemented |
| `GET /api/v1/elections/{id}/candidates` | ADMIN or eligible USER during the open window | Implemented |
| `POST/PATCH/DELETE /api/v1/elections/{id}/candidates` | ADMIN; DRAFT only; protects referenced candidates | Implemented |
| `GET /api/v1/elections/{id}/voters` | ADMIN | Implemented |
| `POST /api/v1/elections/{id}/voters` | ADMIN; DRAFT, ACTIVE USER, quota 1 | Implemented |
| `DELETE /api/v1/elections/{id}/voters/{user_id}` | ADMIN; DRAFT, no participation | Implemented |
| `GET /api/v1/elections/{id}/ballot` | Eligible USER; OPEN and in window | Implemented |
| `GET /api/v1/elections/{id}/participation` | USER; own eligibility for any state | Implemented |
| `POST /api/v1/elections/{id}/votes` | Eligible USER; one anonymous ballot (ADR-007) | Implemented |
| `GET /api/v1/elections/{id}/results` | ADMIN preview; USER after publication | Implemented |
| `POST /api/v1/elections/{id}/results/publish` | ADMIN; CLOSED only, server-computed | Implemented |

Health routes are operational additions **outside `/api/v1`**. Readiness reports
connectivity, not schema compatibility, migrations or voting readiness. An
unavailable database returns 503 `SERVICE_UNAVAILABLE` without connection details.

## Quick start

Prerequisites: Python 3.12+, uv and a prepared MySQL/InnoDB database. From this directory:

```powershell
uv sync --locked
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
```

Edit `.env` before running: set the application's database password, a random
`JWT_SECRET` of at least 32 bytes, and one exact `FRONTEND_ORIGIN` without a trailing
slash. Blank/placeholder secrets and `DB_USER=root` are rejected. Generate a key:

```powershell
uv run python -c "import secrets; print(secrets.token_urlsafe(48))"
```

The `.env` path is resolved relative to this backend directory, not the caller's
working directory. Environment variables override it. Runtime does not read or
require `DB_ADMIN_USER` / `DB_ADMIN_PASSWORD`; those belong only to explicit
bootstrap. Never commit `.env`, copy real credentials into tests, or use a
production database for tests.

For a **new, authorized database only**, set bootstrap admin credentials and run:

```powershell
uv run python database/init/00_init_database.py
uv run python database/init/01_init_schema.py
```

These scripts retain their previous command paths. `create_all` initializes a
baseline; it does not migrate an existing database. Prepare accounts through an
authorized deployment/seed workflow. No accounts are created by startup. That
workflow should call `app.core.security.hash_password`: ADR-009 requires 8+
characters, at most 72 UTF-8 bytes, at least one letter and one digit. Passwords
are never trimmed. Login verifies existing hashes without reapplying a new-user
complexity policy; over-72-byte input is rejected as invalid credentials.

For the optional demo fixtures, prepare a separate empty MySQL database such as
`election_demo` with those same bootstrap commands. Set `DB_NAME` to that database
and explicitly set `APP_ENV=development` or `APP_ENV=test`. Then run:

```powershell
uv run python database/init/02_seed_demo.py --database election_demo
```

The confirmed name must match `DB_NAME` and end in `_demo`. The script uses the
application's database credentials and initializes the fixture set once. Repeating
the command preserves all existing data. See the English [deployment guide](../DEPLOYMENT.md#5-sign-in-and-review-the-workflows)
for demo credentials and instructor review steps.

```powershell
uv run uvicorn app.main:create_app --factory --host 127.0.0.1 --port 8000 --no-access-log
```

Use `/docs` or `/openapi.json` in development. With `APP_ENV=production`, both are
disabled. Liveness and docs can start without connecting to MySQL; readiness,
identity, election, candidate and voter-roster APIs need the database. Stop the
process with Ctrl+C. Do not enable SQL echo, request-body/token logging or proxy
query logging for authentication/voting.
Use TLS and deployment-level login rate limiting before any public deployment;
rate limiting and browser token handling are not implemented by this backend slice.

## Tests, lint and build

```powershell
uv run ruff check .
uv run ruff format --check .
uv run pytest --cov=app --cov-report=term-missing
uv build
```

Fast identity integration tests use SQLite only for the `users` table; election
and roster API tests use SQLite with the full schema. MySQL integration tests also
exercise vote/close coordination and concurrent single-ballot submission. These
tests do **not** establish production-scale performance or provide a security audit.
A checked-in DDL snapshot verifies that the eight MySQL tables/indexes remain
identical to the original bootstrap schema at commit `1153335`.

For actual MySQL integration, explicitly supply an **empty, disposable** database
whose name ends in `_test`. The fixture creates and removes only its eight tables:

```powershell
$env:TEST_MYSQL_URL = 'mysql+pymysql://test_user:<URL-encoded-password>@127.0.0.1:3306/election_test?charset=utf8mb4'
$env:TEST_MYSQL_ADMIN_URL = 'mysql+pymysql://root:<URL-encoded-password>@127.0.0.1:3306/election_test?charset=utf8mb4'
uv run pytest -m mysql
```

Without `TEST_MYSQL_URL`, MySQL tests are skipped, not reported as verified. The
wildcard bootstrap regression also requires `TEST_MYSQL_ADMIN_URL` for the same
loopback `_test` database. It creates and removes only a uniquely named test
account, then verifies the account host and database grants; it does not change
the database tables.
The suite includes MySQL concurrency scenarios for roster add/remove and candidate
edits versus opening, a vote racing with election close, and concurrent vote submissions,
in addition to identity, schema, foreign-key, and wildcard bootstrap checks.
The backend CI provisions its own MySQL service and runs these tests in addition
to lint, build and the full suite. No existing repository checks are disabled.
The locked Starlette version currently emits an httpx TestClient deprecation
warning; it is visible rather than suppressed and does not fail the tests.

## Code map and implementation notes

```text
app/
  main.py                  application factory/lifecycle
  api/                     routing, HTTP dependencies, serializers/errors
  schemas/                 Pydantic HTTP contracts and shared ID/UTC types
  services/                business operations and repository/UoW protocols
  repositories/            parameterized ORM queries and domain snapshots
  models/                  shared eight-table schema + identity domain values
  db/                      engine, sessions and explicit unit of work
  core/                    settings, JWT/password helpers and composition root
```

Voting and results routes are implemented in `app/api/voting.py` and
`app/api/results.py`. They use the same service/repository/unit-of-work layering
as the other modules. The database transaction owns participation, anonymous
ballot, and ballot-choice writes; result visibility and publication are checked
server-side.

Election creation may use `GET /api/v1/users/eligible-voters` (ADMIN only) to select from
existing ACTIVE USER accounts. The response contains only each account's ID and display name,
is paginated, and does not expose participation or ballot data. The create request still
revalidates every selected ID and atomically creates the election and its voter roll.

The checked-in API tests cover the implemented workflows, while the MySQL-marked
tests focus on database-backed locking and concurrency scenarios. SQLite-backed
workflow tests do not establish MySQL production behavior or a security audit.
Do not enable reserved anonymity modes or multi-vote quotas from the database
schema in this v1 application.

ADR-009 resolves bcrypt, default token lifetime, and password policy. `API.md`
remains a design contract draft; consult the route table above and current tests
for implementation status. The bootstrap scripts create a baseline schema, not
a migration path for an existing database.
