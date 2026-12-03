# Election Management and Voting System

English / [简体中文](docs/README_CN.md)

This is a **COMP 3500SEF** group project. It provides a React + TypeScript frontend and a FastAPI backend for managing elections, voter rolls, ballots, and published results.

## Try the project

Use the [local evaluation deployment guide](DEPLOYMENT.md) to prepare an isolated demo database, start both applications, sign in with the demo accounts, and follow the instructor review path. The guide is available in [English](DEPLOYMENT.md) and [简体中文](DEPLOYMENT_CN.md).

The local demo is for coursework review. This repository does not provide a container/Compose deployment or production hosting configuration; read the deployment guide's production boundary before exposing the service to a network.

## Project documentation

| Topic | English | 简体中文 |
| --- | --- | --- |
| Documentation index | [docs/](docs/README.md) | [文档目录](docs/README_CN.md) |
| Requirements | [REQUIREMENTS.md](REQUIREMENTS.md) | [需求文档](docs/requirements/REQUIREMENTS_CN.md) |
| Architecture and deployment design | [ARCHITECTURE.md](ARCHITECTURE.md) | [架构设计](docs/architecture/ARCHITECTURE_CN.md) |
| API contract | [API.md](API.md) | [API 接口规范](docs/api/API_CN.md) |
| Future work and exclusions | [FUTURE.md](FUTURE.md) | [未来工作](docs/future/FUTURE_CN.md) |
| Development rules | [RULES.md](RULES.md) | [开发规范](docs/RULES_CN.md) |
| Frontend setup and status | [frontend/README.md](frontend/README.md) | [前端说明](frontend/README_CN.md) |
| Backend setup and status | [backend/README.md](backend/README.md) | [后端说明](backend/README_CN.md) |
| Database bootstrap tests | [backend/tests/README.md](backend/tests/README.md) | [数据库引导测试](backend/tests/README_CN.md) |

## Development workflow

Read [RULES.md](RULES.md) before changing the project. Work on a task branch and submit a pull request; do not modify the protected `master` or `release` branches directly. Keep local `.env` files, credentials, and tokens out of commits.

The instructor-facing review path and startup commands are in [DEPLOYMENT.md](DEPLOYMENT.md). The application and local seed data must only be used with a disposable development database.
