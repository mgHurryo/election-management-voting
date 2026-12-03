# Frontend

English / [简体中文](README_CN.md)

React, TypeScript, and Vite client for the election management and voting system.

## Current scope

The application includes login, election list and detail, election creation and draft editing, candidate management, voter-roll management, ballot selection and confirmation, and result review/publication. Normal routes use the backend; there are no hard-coded demo rows or accounts. Use the root [local evaluation deployment guide](../DEPLOYMENT.md) for database setup, demo accounts, and the instructor review path.

These screens are connected to the current API. The API reference remains a v0.1 design draft, so check the [backend guide](../backend/README.md) for route status and the [API contract](../API.md) for request and response shapes. The UI is not a production deployment configuration.

## Local frontend setup

Requires Node.js 22.12+ and npm. Start the backend and load its isolated demo database first; see [DEPLOYMENT.md](../DEPLOYMENT.md). Then, from the repository root:

```powershell
cd frontend
npm ci
if (-not (Test-Path .env.local)) { Copy-Item .env.example .env.local }
npm run dev
```

Open the URL printed by Vite, normally `http://localhost:5173`. The development proxy forwards `/api` to `http://127.0.0.1:8000`. `API_PROXY_TARGET` changes the proxy target; `VITE_API_BASE_URL` changes the public API base URL. Restart Vite after editing `.env.local`.

Never put a secret in a `VITE_*` variable: Vite exposes those values to browser code. Keep `.env.local` and all credentials out of Git.

## Routes

| Route                                   | Access                       | Purpose                                                                     |
| --------------------------------------- | ---------------------------- | --------------------------------------------------------------------------- |
| `/login`                                | Public                       | Sign in with a backend account                                              |
| `/elections`                            | Authenticated                | Browse visible elections                                                    |
| `/elections/:id`                        | Authenticated                | View details, candidates, or the eligible ballot                            |
| `/elections/new`, `/elections/:id/edit` | ADMIN                        | Create an election or edit a draft                                          |
| `/elections/:id/candidates`             | ADMIN                        | Manage draft candidates                                                     |
| `/elections/:id/voters`                 | ADMIN                        | Manage a draft voter roll or review its locked state                        |
| `/elections/:id/vote`                   | Authenticated (legacy route) | Redirects to election detail, where an eligible voter can review the ballot |
| `/elections/:id/results`                | Authenticated                | Admin preview/publication or published voter results                        |
| `/forbidden`                            | Public                       | Explain an access denial                                                    |

Route guards improve navigation but do not grant access. The backend remains authoritative for identity, role, eligibility, lifecycle state, one-person-one-vote, and result publication visibility.

## Implementation boundaries

- IDs remain decimal strings, including BIGINT values; do not coerce them to JavaScript `Number`.
- Access tokens are stored in browser `localStorage` under the current ADR. Passwords and ballot choices are not stored or logged.
- Requests have a 15-second timeout and support `AbortSignal`. The client does not automatically retry writes; after an uncertain vote submission, refresh participation state before deciding what to do.
- The frontend validates the outer response envelope, while TypeScript types are compile-time checks rather than full runtime DTO validation.
- The Vite server is for local development. A hosted static build needs HTTPS, SPA fallback to `index.html`, and a same-origin `/api/v1` reverse proxy. Application-level login rate limiting is not provided here.

## Project structure

```text
src/
  routes/       Route tree and authentication/role guards
  pages/        Login, election, candidate, voter-roll, ballot, and results screens
  components/   Shared layout, async states, and error boundary
  hooks/        API-backed page workflows
  store/        Authentication context and token storage
  api/          Fetch client and typed endpoint wrappers
  shared/       Public configuration, ID and error helpers
  test/         Shared test setup
e2e/            Playwright browser workflows
```

Frontend design decisions are recorded in [FRONTEND_CONSTRAINTS.md](../docs/frontend/FRONTEND_CONSTRAINTS.md). For overall setup and the seeded instructor review path, use [DEPLOYMENT.md](../DEPLOYMENT.md).

## Frontend checks

Run from `frontend/` when making frontend changes:

```powershell
npx playwright install chromium
npm run typecheck
npm run lint
npm test
npm run test:e2e
npm run test:design-reference
npm run build
```

`npm run test:e2e` uses Playwright. The workflow tests can intercept API responses, so their success does not by itself prove a live database/API integration. `npm run test:design-reference` checks the standalone design reference at several viewport widths; it is not an end-to-end test of the running application.
