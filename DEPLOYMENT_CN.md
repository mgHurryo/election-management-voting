# 本地评审部署

[English](DEPLOYMENT.md) / 简体中文

本指南在一台 Windows 电脑上启动前后端，供课程评审使用。请使用**新建、可丢弃的本地 MySQL 数据库**和仓库提供的演示数据。不要把以下步骤用于共享库、现有业务库或生产库。本仓库没有容器/Compose 部署配置或生产托管配置。

## 1. 准备环境

请先安装并确保能在 PowerShell 中使用：

- Python 3.12 或更新版本，以及 [uv](https://docs.astral.sh/uv/)
- Node.js 22.12 或更新版本，以及 npm
- 支持 InnoDB 的 MySQL，以及用于一次性初始化数据库的本地 MySQL 管理员账号
- Git（尚未检出项目时）

以下命令从仓库根目录开始。请打开两个 PowerShell 窗口，分别运行后端和前端。

## 2. 准备全新的演示数据库

在后端 PowerShell 窗口中运行：

```powershell
cd backend
uv sync --locked
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
```

编辑 `backend/.env`。本地演示至少设置：

```dotenv
DB_HOST=127.0.0.1
DB_PORT=3306
DB_ADMIN_USER=root
DB_ADMIN_PASSWORD=<本机 MySQL 管理员密码>
DB_NAME=election_demo
DB_USER=election_app
DB_PASSWORD=<新建的本机应用账号密码>
JWT_SECRET=<至少 32 字节的随机密钥>
FRONTEND_ORIGIN=http://localhost:5173
APP_ENV=development
```

使用以下命令生成随机 JWT 密钥：

```powershell
python -c "import secrets; print(secrets.token_urlsafe(48))"
```

启动前请替换所有占位值。`DB_ADMIN_*` 只供显式执行的初始化命令使用；API 运行时使用 `DB_USER` 和 `DB_PASSWORD`，并拒绝使用 `DB_USER=root`。请妥善保管 `.env`，不要提交或分享。

以下命令**仅用于这个新建、可丢弃的 `election_demo` 数据库**：

```powershell
uv run python database/init/00_init_database.py
uv run python database/init/01_init_schema.py
uv run python database/init/02_seed_demo.py --database election_demo
```

seed 命令要求 `APP_ENV=development` 或 `test`，并且确认参数要与 `DB_NAME` 一致、以 `_demo` 结尾。它只初始化一次演示数据；再次运行会保留现有数据。`01_init_schema.py` 创建基线结构，不负责迁移已有数据库。如需重新开始一轮评审，请另建一个以 `_demo` 结尾的全新空库；不要删除或挪用含有数据的库。

## 3. 启动后端

保持后端窗口开启，在 `backend/` 目录运行：

```powershell
uv run uvicorn app.main:create_app --factory --host 127.0.0.1 --port 8000 --no-access-log
```

检查以下本机网址：

- 存活检查：<http://127.0.0.1:8000/health/live>
- 数据库就绪检查：<http://127.0.0.1:8000/health/ready>
- 开发 API 浏览器：<http://127.0.0.1:8000/docs>

开始登录前，数据库就绪检查应返回 HTTP 200。此检查只验证数据库连通性，不能证明生产环境已就绪，也不检查数据库迁移。

## 4. 启动前端

在第二个 PowerShell 窗口中，从仓库根目录运行：

```powershell
cd frontend
npm ci
if (-not (Test-Path .env.local)) { Copy-Item .env.example .env.local }
npm run dev
```

打开 Vite 输出的本机网址，通常为 <http://localhost:5173>。前端通过 Vite 本地代理把 `/api/v1` 请求发给 `http://127.0.0.1:8000`。如果改了前端网址或代理目标，请把 `backend/.env` 中的 `FRONTEND_ORIGIN` 改成与浏览器完全一致的源（协议、主机名和端口），并把 `frontend/.env.local` 中的 `API_PROXY_TARGET` 改成后端网址。

## 5. 登录并查看功能

seed 会创建一个管理员和 25 个选民账号。以下固定凭据**仅用于此隔离演示环境**：

| 角色 | 用户名 | 密码 |
| --- | --- | --- |
| 管理员 | `demo_admin` | `Admin1234` |
| 选民 | `demo_voter01` 至 `demo_voter25` | `Voter1234` |

建议教师评审路径：

1. 使用 `demo_admin` 登录，查看选举列表、草稿选举、候选人管理和选民名册。
2. 打开预置的 **Faculty Representative 2026 (open)** 选举。使用有资格且尚未参与投票的 `demo_voter` 账号查看选票、选择和确认流程。资格、选举状态和时间窗均由后端校验。
3. 管理员查看一场已结束但尚未发布结果的选举并发布结果；再用选民账号验证发布后才能查看结果。
4. 查看预置的已发布、平票和零票场景，比较不同的结果状态。

六场预置选举标题都以 `[DEMO]` 开头；seed 命令会打印每场选举的 ID 和场景：

| 演示选举 | 初始状态 | 验收内容 |
| --- | --- | --- |
| Student Council 2026 (draft) | DRAFT | 新增与移除选民，以及草稿期间的管理员操作。 |
| Faculty Representative 2026 (open) | OPEN | 查看开放选票；已有六张预置选票。 |
| Budget Committee 2026 (closed, not published) | CLOSED | ADMIN 可预览并发布；发布前选民不可见结果。 |
| Staff Council 2026 (published) | CLOSED，已发布 | 查看一个明确赢家的已发布结果。 |
| Neighborhood Association 2026 (tie) | CLOSED，已发布 | 查看 5:5 平票；两位候选人都不会被宣布当选。 |
| Archive Committee 2026 (no votes) | CLOSED，已发布 | 查看零票结果；无人当选。 |

停止服务时，在各 PowerShell 窗口按 `Ctrl+C`。演示数据库内容会继续保留在本机 MySQL 中。

## 故障处理

| 现象 | 检查与恢复方法 |
| --- | --- |
| PowerShell 无法识别 `uv` 或 `npm` | 安装对应依赖，重新打开 PowerShell 以刷新 `PATH`，再运行 `uv --version` 或 `npm --version`。 |
| 后端配置校验失败 | 确认 `backend/.env` 存在且没有占位值；`DB_USER` 不是 root；JWT 密钥至少 32 字节；`FRONTEND_ORIGIN` 精确且末尾没有斜杠。 |
| MySQL 拒绝连接 / 错误 2003 | 启动本机 MySQL 服务，检查 `DB_HOST` 和 `DB_PORT`；本机 TCP 连接使用 `127.0.0.1`。 |
| MySQL 拒绝账号 / 错误 1045 | 初始化时检查 `DB_ADMIN_USER`、`DB_ADMIN_PASSWORD`；运行时检查 `DB_USER`、`DB_PASSWORD`。管理员与应用账号用途不同。 |
| 数据库不存在 / 错误 1049，或就绪检查返回 503 | 确认 `DB_NAME=election_demo`，在这个全新演示库上运行两个初始化脚本，然后重启后端并重试 `/health/ready`。不要试图用 bootstrap 修复已有数据库迁移。 |
| seed 命令拒绝执行 | 确认 `APP_ENV=development`（或 `test`）、`DB_NAME` 与 `--database` 完全一致且都以 `_demo` 结尾。要重建演示数据时，请使用另一个全新空演示库。 |
| 前端无法连接 API | 保持后端在 8000 端口运行；确认 `API_PROXY_TARGET` 指向后端，且 `VITE_API_BASE_URL=/api/v1`。修改 `.env.local` 后重启 Vite。 |
| 浏览器报告 CORS / 源错误 | 使用与 `FRONTEND_ORIGIN` 完全一致的网址（默认 `http://localhost:5173`）。若使用 `127.0.0.1`，请同步修改配置并重启后端。 |
| 登录被拒绝 | 检查 `/health/ready`，逐字输入演示账号密码，并确认前后端都指向 `election_demo`。后端启动不会自动创建账号，账号由单独的演示 seed 创建。 |
| 页面返回 401 或 403 | 重新登录。账号可能不具备所需角色、选民资格、ACTIVE 状态、选举状态或结果查看权限；这些是预期的服务端校验。 |
| 8000 或 5173 端口被占用 | 停止占用端口的本机进程或改用空闲端口。修改前端端口时也更新 `FRONTEND_ORIGIN`；修改后端端口时也更新 `API_PROXY_TARGET`。 |

反馈故障时，请提供网址、HTTP 状态码和脱敏错误消息。不要提供 `.env` 内容、密码、Token、选民资料或完整请求日志。

## 部署边界

这些命令启动的开发服务器只监听本机回环地址，只适合教师在同一台电脑上评审。本仓库没有生产托管配置、数据库迁移系统或应用级登录限流。若要公开部署，需先准备经审核的迁移与备份方案、HTTPS、Secret 管理、登录限流、加固过的应用服务器，以及供静态前端和 `/api/v1` 共用的同源反向代理。不要将 Vite 开发服务器、本机数据库或演示账号暴露到公网。
