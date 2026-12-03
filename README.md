# Election Management Voting System

English / [简体中文](docs/README_CN.md)

This is a group project developed for the **COMP 3500SEF** course.

## Before Development

### Must

- Read [RULES.md](RULES.md) before making any changes to the project.
- Personal files and configurations, such as IDE settings, local environment files, and personal agent configurations, must be strictly excluded from the repository.
- Do not commit secrets, credentials, API keys, tokens, passwords, or other sensitive information.
- Make sure your changes follow the branch, commit, and pull request rules defined in [RULES.md](RULES.md).

### Optional

- Read the documentation under [`docs/`](docs/) to understand the project background and design.
- Review the existing project structure and implementation before making changes.
- Verify that the project can build and run successfully in your local environment.
- Run the existing tests before starting development.
- Configure your preferred IDE, development tools, and coding agents locally.
- If you use AI coding tools or agents, review all generated changes before committing them.

## Project Documentation

- [Requirements](REQUIREMENTS.md)
- [Architecture](ARCHITECTURE.md)
- [API specification (v0.1 draft, identity implemented)](API.md)
- [Future work and exclusions](FUTURE.md)

## Frontend Framework

The React + TypeScript frontend is available under [`frontend/`](frontend/README.md). Login, election browsing and editing, candidate and voter management, ballot interaction, and result review/publication screens are implemented. The FastAPI backend in [`backend/`](backend/README.md) implements the v0.1 API operations for identity, elections, candidates, rosters, voting, and results. A complete authenticated browser journey against seeded live data remains a separate integration check.

```bash
cd frontend
npm ci
npm run dev
```

## Backend Development

See [Backend setup, tests and implementation status](backend/README.md) for MySQL setup, local startup, and the unit, MySQL integration, lint, and build checks.

## Development Workflow

The general development workflow is:

```text
Task Branch
    ↓
Pull Request
    ↓
master
    ↓
Pull Request
    ↓
release
    ↓
Tag
    ↓
GitHub Release
```

Current frontend implementation and integration status: [FE07 progress report](docs/frontend/FE07_PROGRESS.md). The earlier [Chinese teammate handoff](frontend/HANDOFF_CN.md) is retained as a historical milestone record.
