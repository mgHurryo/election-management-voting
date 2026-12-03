# 后端实现状态

[English](README.md) / 简体中文

后端已实现架构 v0.2 / SRS v0.1 中的身份认证、选民名册、选举/候选人、选票/参与/投票以及计票/结果发布流程。API v0.1 草案中的所有操作均已注册，另有供创建选举使用的合资格选民查询接口。

完整的教师本地演示步骤见[部署指南](../DEPLOYMENT_CN.md)（[English](../DEPLOYMENT.md)）。

## 已完成

- FastAPI 应用工厂、生命周期、`/api/v1` 路由和开发环境 OpenAPI。
- API → Service → Repository 分层；统一装配依赖，Service 控制事务，Repository 不提交事务。
- 环境配置校验、独立 MySQL 应用账号、连接池、UTC 会话与连接释放。
- 复用原有八张表，运行时和初始化脚本共用一份 ORM 模型，不修改数据库结构、不在启动时建表。
- 统一成功 / 错误响应、脱敏校验错误、404 / 405 / 500、请求字段白名单、精确 CORS 来源和禁止缓存。
- bcrypt cost 12、默认 60 分钟 JWT、每次请求重新检查账号状态和角色。

| 接口 | 权限 | 状态 |
| --- | --- | --- |
| `POST /api/v1/auth/login` | 公开，JSON 用户名与密码 | 已实现 |
| `GET /api/v1/auth/me` | Bearer 令牌，账号必须保持 ACTIVE | 已实现 |
| `GET /health/live` | 运维探针，不访问数据库 | 已实现 |
| `GET /health/ready` | 运维探针，执行数据库 SELECT 1 | 已实现 |
| `GET /api/v1/elections`、`GET /api/v1/elections/{id}` | 已认证；按可见范围过滤 | 已实现 |
| `POST /api/v1/elections` | ADMIN；原子创建 DRAFT 与初始名册 | 已实现 |
| `PATCH /api/v1/elections/{id}` | ADMIN；仅 DRAFT | 已实现 |
| `POST /api/v1/elections/{id}/open`、`/close` | ADMIN；时间窗与生命周期校验 | 已实现 |
| `GET /api/v1/elections/{id}/candidates` | ADMIN 或开放时间窗内的合资格 USER | 已实现 |
| `POST/PATCH/DELETE /api/v1/elections/{id}/candidates` | ADMIN；仅 DRAFT；保护已被选票引用的候选人 | 已实现 |
| `GET /api/v1/elections/{id}/voters` | ADMIN | 已实现 |
| `POST /api/v1/elections/{id}/voters` | ADMIN；DRAFT、ACTIVE USER、额度 1 | 已实现 |
| `DELETE /api/v1/elections/{id}/voters/{user_id}` | ADMIN；DRAFT、没有参与记录 | 已实现 |
| `GET /api/v1/elections/{id}/ballot` | 合资格 USER；OPEN 且处于时间窗 | 已实现 |
| `GET /api/v1/elections/{id}/participation` | USER；任意状态下查询本人资格 | 已实现 |
| `POST /api/v1/elections/{id}/votes` | 合资格 USER；单张匿名选票（ADR-007） | 已实现 |
| `GET /api/v1/elections/{id}/results` | ADMIN 预览；USER 需已发布 | 已实现 |
| `POST /api/v1/elections/{id}/results/publish` | ADMIN；仅 CLOSED，服务端复算 | 已实现 |

健康检查是 `/api/v1` 之外的运维扩展。ready 只验证数据库连接，不能证明表结构、迁移或投票可用。
数据库不可用时返回脱敏的 `503 SERVICE_UNAVAILABLE`。

## 本地运行

需要 Python 3.12+、uv，以及准备好的 MySQL/InnoDB 数据库。在本目录运行：

```powershell
uv sync --locked
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
uv run python -c "import secrets; print(secrets.token_urlsafe(48))"
```

编辑 `.env`：填写应用数据库密码、至少 32 字节的随机 JWT Secret 和一个精确的
`FRONTEND_ORIGIN`（不要末尾斜杠）。程序会拒绝占位密码、空密码和 `DB_USER=root`。
`.env` 路径固定相对于后端目录，系统环境变量优先；运行时不要求、也不使用管理员凭据。
不要提交 `.env`，不要把真实凭据写入测试。

仅在**获授权的新数据库**上，填写管理员初始化配置后执行：

```powershell
uv run python database/init/00_init_database.py
uv run python database/init/01_init_schema.py
```

原有脚本路径保持不变。`create_all` 只能初始化基线，不能替代已有数据库的迁移。
账号由获授权的部署 / seed 流程准备，启动时不创建默认账号；seed 应调用
`app.core.security.hash_password`。ADR-009 要求至少 8 个字符、最多 72 个 UTF-8 字节、
至少一个字母和数字，不修剪密码。登录验证已有散列，不重新套用新账号复杂度规则。

```powershell
uv run uvicorn app.main:create_app --factory --host 127.0.0.1 --port 8000 --no-access-log
```

开发环境提供 `/docs` 和 `/openapi.json`，`APP_ENV=production` 时禁用。
没有可用 MySQL 时仍可启动并访问 live / 文档，但 ready 和身份接口需要数据库。
Ctrl+C 停止服务。不要启用 SQL echo、请求正文 / Token 日志或代理查询参数日志。
公开部署前还需要 TLS 和部署层登录限流；本次不实现限流和前端 Token 存储。

## 测试与构建

```powershell
uv run ruff check .
uv run ruff format --check .
uv run pytest --cov=app --cov-report=term-missing
uv build
```

快速身份模块集成测试仅在 SQLite 上创建 users 表；选举和名册 API 测试使用完整 SQLite schema。
MySQL 集成测试还覆盖投票与关闭状态协调、并发单票提交；这些测试**不代表生产规模性能验证，也不等于安全审计**。
DDL 快照核对八张 MySQL 表及索引与框架实施前 `1153335` 提交一致。

真实 MySQL 测试必须显式使用名称以 `_test` 结尾的**空的一次性数据库**；测试会创建并移除这八张表：

```powershell
$env:TEST_MYSQL_URL = 'mysql+pymysql://test_user:<URL编码后的密码>@127.0.0.1:3306/election_test?charset=utf8mb4'
$env:TEST_MYSQL_ADMIN_URL = 'mysql+pymysql://root:<URL编码后的密码>@127.0.0.1:3306/election_test?charset=utf8mb4'
uv run pytest -m mysql
```

未设置 `TEST_MYSQL_URL` 时 MySQL 测试会明确跳过，不算验证成功。通配主机 bootstrap 回归还需要设置
`TEST_MYSQL_ADMIN_URL`，并指向同一个 loopback `_test` 数据库。该用例只创建和删除一个随机测试账号，
核对账号主机和数据库授权，不修改数据库表。除身份、Schema 和外键验证外，测试还包括名册新增 / 删除
与开启状态写入的并发场景、候选人修改与开启的并发场景、投票与关闭竞态、并发投票及通配主机 bootstrap。CI 使用独立 MySQL 服务执行完整测试、
lint 和构建，不关闭原有检查。当前锁定 Starlette 的 TestClient 对 httpx 发出弃用警告，
保留该提示，不屏蔽或误报为测试失败。

## 目录结构与实现说明

```text
app/
  main.py                  应用工厂与生命周期
  api/                     路由、HTTP 依赖、序列化和错误处理
  schemas/                 Pydantic HTTP 契约和 ID / UTC 类型
  services/                业务操作、Repository 和 Unit of Work 协议
  repositories/            参数化 ORM 查询与领域快照
  models/                  八张表的共享 Schema 与领域值
  db/                      Engine、Session 和显式 Unit of Work
  core/                    设置、JWT / 密码工具与依赖装配
```

投票与结果路由分别位于 `app/api/voting.py` 和 `app/api/results.py`，并使用与其他模块相同的 service / repository / unit-of-work 分层。数据库事务负责参与状态、匿名选票和选票选择的写入；结果查看权限和发布状态由服务端校验。

已提交的 API 测试覆盖当前工作流；MySQL 标记测试重点验证数据库行锁和并发场景。SQLite 工作流测试不代表已验证 MySQL 生产行为，也不等于安全审计。v1 不应启用数据库结构保留但应用尚未采用的非强制匿名或多票额度模式。

ADR-009 已确定 bcrypt、Token 默认有效期和密码规则。`API.md` 仍是设计契约草案；接口实现状态以本文路由表和当前测试为准。数据库 bootstrap 仅创建基线 Schema，不提供迁移已有数据库的能力。
