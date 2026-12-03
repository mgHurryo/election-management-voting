# Local evaluation deployment

English / [简体中文](DEPLOYMENT_CN.md)

This guide runs the frontend and backend on one Windows computer for a coursework review. It uses a **new, disposable local MySQL database** and the repository's demo seed. Do not point these steps at a shared, existing, or production database. The repository does not include a container/Compose deployment or production hosting configuration.

## 1. Prerequisites

Install and make available in PowerShell:

- Python 3.12 or newer and [uv](https://docs.astral.sh/uv/)
- Node.js 22.12 or newer and npm
- MySQL with InnoDB support, plus a local MySQL administrator account for the one-time database bootstrap
- Git, if the repository has not already been checked out

The commands below use the repository root as the starting directory. Open two PowerShell windows for the backend and frontend.

## 2. Prepare a fresh demo database

In the backend PowerShell window:

```powershell
cd backend
uv sync --locked
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
```

Edit `backend/.env`. For a local demonstration, set at least:

```dotenv
DB_HOST=127.0.0.1
DB_PORT=3306
DB_ADMIN_USER=root
DB_ADMIN_PASSWORD=<your-local-MySQL-admin-password>
DB_NAME=election_demo
DB_USER=election_app
DB_PASSWORD=<a-new-local-application-password>
JWT_SECRET=<a-random-secret-of-at-least-32-bytes>
FRONTEND_ORIGIN=http://localhost:5173
APP_ENV=development
```

Generate a random JWT secret with:

```powershell
python -c "import secrets; print(secrets.token_urlsafe(48))"
```

Replace every placeholder before starting the application. `DB_ADMIN_*` is used only by the explicit bootstrap commands; the running API uses `DB_USER` and `DB_PASSWORD`, and rejects `DB_USER=root`. Keep `.env` private and never commit or share it.

Run the bootstrap commands **only for this new, disposable `election_demo` database**:

```powershell
uv run python database/init/00_init_database.py
uv run python database/init/01_init_schema.py
uv run python database/init/02_seed_demo.py --database election_demo
```

The seed command requires `APP_ENV=development` or `test`, and its confirmation name must match `DB_NAME` and end in `_demo`. It creates demo data once; a later run preserves existing data. `01_init_schema.py` creates the baseline schema and is not a migration tool for an existing database. For another evaluation run, use a different new empty database whose name ends in `_demo`; do not delete or repurpose a database containing data.

## 3. Start the backend

Keep the backend window open and run, from `backend/`:

```powershell
uv run uvicorn app.main:create_app --factory --host 127.0.0.1 --port 8000 --no-access-log
```

Check these local URLs:

- Liveness: <http://127.0.0.1:8000/health/live>
- Database readiness: <http://127.0.0.1:8000/health/ready>
- Development API explorer: <http://127.0.0.1:8000/docs>

Readiness should return HTTP 200 before you try to sign in. It checks database connectivity; it does not certify production readiness or schema migrations.

## 4. Start the frontend

In the second PowerShell window, from the repository root:

```powershell
cd frontend
npm ci
if (-not (Test-Path .env.local)) { Copy-Item .env.example .env.local }
npm run dev
```

Open the local URL printed by Vite, normally <http://localhost:5173>. The frontend sends `/api/v1` requests through Vite's local proxy to `http://127.0.0.1:8000`. If you change the frontend URL or proxy target, update `FRONTEND_ORIGIN` in `backend/.env` to the exact browser origin (scheme, host, and port), and set `API_PROXY_TARGET` in `frontend/.env.local` to the backend URL.

## 5. Sign in and review the workflows

The seed creates one administrator and 25 voter accounts. These fixed credentials are for this isolated demo only:

| Role | Username | Password |
| --- | --- | --- |
| Administrator | `demo_admin` | `Admin1234` |
| Voter | `demo_voter01` through `demo_voter25` | `Voter1234` |

Suggested instructor review:

1. Sign in as `demo_admin` and review the election list, a draft election, candidate management, and the voter roster.
2. Open the seeded **Faculty Representative 2026 (open)** election. Sign in as an eligible `demo_voter` account that has not already voted to review the ballot, selection, and confirmation flow. The backend enforces eligibility, election status, and the time window.
3. Review a closed, unpublished election as an administrator, then publish its results. Sign in as a voter to see that voter results become visible after publication.
4. Review the seeded published, tied, and zero-vote results to see the different result states.

The six seeded elections are prefixed with `[DEMO]`; the seed command prints each ID and its scenario:

| Seeded election | Initial state | Review point |
| --- | --- | --- |
| Student Council 2026 (draft) | DRAFT | Add and remove voters, and review draft-only admin actions. |
| Faculty Representative 2026 (open) | OPEN | Review an active ballot; six seeded votes are already recorded. |
| Budget Committee 2026 (closed, not published) | CLOSED | Admin can preview counts and publish; voters cannot read results before publication. |
| Staff Council 2026 (published) | CLOSED, published | Review a published result with one clear winner. |
| Neighborhood Association 2026 (tie) | CLOSED, published | Review a 5–5 tie; neither candidate is declared the winner. |
| Archive Committee 2026 (no votes) | CLOSED, published | Review a zero-vote result with no winner. |

To stop each local server, press `Ctrl+C` in its PowerShell window. Demo database contents remain on the local MySQL server.

## Troubleshooting

| Symptom | Checks and recovery |
| --- | --- |
| `uv` or `npm` is not recognized | Install the prerequisite, reopen PowerShell so `PATH` refreshes, then run `uv --version` or `npm --version`. |
| Backend settings validation fails | Confirm `backend/.env` exists, has no placeholder values, uses a non-root `DB_USER`, contains a JWT secret of at least 32 bytes, and has an exact `FRONTEND_ORIGIN` without a trailing slash. |
| MySQL connection refused / error 2003 | Start the local MySQL service and confirm `DB_HOST` and `DB_PORT`; use `127.0.0.1` for a local TCP connection. |
| MySQL access denied / error 1045 | Recheck `DB_ADMIN_USER` and `DB_ADMIN_PASSWORD` for bootstrap. For runtime, recheck `DB_USER` and `DB_PASSWORD`. The admin and application accounts serve different purposes. |
| Unknown database / error 1049 or readiness returns 503 | Confirm `DB_NAME=election_demo`, run the two bootstrap scripts against this new demo database, then restart the backend and retry `/health/ready`. Do not run bootstrap against an existing database to repair a migration. |
| Seed command refuses to run | Confirm `APP_ENV=development` (or `test`), `DB_NAME` exactly matches the `--database` argument, and both names end in `_demo`. Use a new empty demo database for a fresh seed. |
| Frontend cannot reach the API | Keep the backend running on port 8000; confirm `API_PROXY_TARGET` points to it and `VITE_API_BASE_URL=/api/v1`. Restart Vite after changing `.env.local`. |
| Browser reports a CORS/origin error | Open the exact origin configured by `FRONTEND_ORIGIN` (default `http://localhost:5173`). If using `127.0.0.1`, change the configured origin to match and restart the backend. |
| Login is rejected | Check `/health/ready`, use the demo username and password exactly, and confirm both servers use the `election_demo` configuration. Backend startup does not create accounts; the explicit demo seed does. |
| A route returns 401 or 403 | Sign in again. The account may not have the required role, voter eligibility, active status, election state, or publication access; these are deliberate server-side checks. |
| Port 8000 or 5173 is already in use | Stop the other local process or choose a free port. If you change the frontend port, update `FRONTEND_ORIGIN`; if you change the backend port, also update `API_PROXY_TARGET`. |

When reporting a failure, include the URL, HTTP status, and sanitized error message. Do not include `.env` contents, passwords, tokens, voter data, or full request logs.

## Deployment boundary

These commands start development servers bound to the local loopback interface. They are intended for an instructor review on the same computer, not for access over a network. The repository does not provide a production hosting configuration, database migration system, or application-level login rate limiting. A public deployment needs an approved migration and backup plan, HTTPS, secret management, login rate limiting, a hardened application server, and a same-origin reverse proxy for the static frontend and `/api/v1`. Do not expose Vite's development server, the local database, or the demo credentials to the public internet.
