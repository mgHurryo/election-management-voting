# 前端

[English](README.md) / 简体中文

本前端使用 React、TypeScript 和 Vite 实现。

## 当前范围

应用包括登录、选举列表与详情、创建选举和编辑草稿、候选人管理、选民名册管理、选票选择与确认，以及结果查看和发布。正常页面使用后端接口，不包含硬编码的演示账号或假数据。数据库、演示账号和教师验收路径见根目录的[本地评审部署指南](../DEPLOYMENT_CN.md)。

页面已连接当前 API。API 参考文档仍是 v0.1 设计草案，具体路由状态请看[后端说明](../backend/README_CN.md)，请求与响应结构请看[API 契约](../API.md)。当前文档没有提供生产环境部署配置。

## 本地启动前端

需要 Node.js 22.12+ 和 npm。先启动后端并准备隔离的演示数据库（见[部署指南](../DEPLOYMENT_CN.md)），然后从仓库根目录执行：

```powershell
cd frontend
npm ci
if (-not (Test-Path .env.local)) { Copy-Item .env.example .env.local }
npm run dev
```

打开 Vite 输出的网址，通常是 `http://localhost:5173`。开发代理将 `/api` 请求转发给 `http://127.0.0.1:8000`。`API_PROXY_TARGET` 用于修改代理目标；`VITE_API_BASE_URL` 用于修改公开 API 根路径。修改 `.env.local` 后请重启 Vite。

不要把 Secret 放进 `VITE_*` 变量：Vite 会把这些值暴露给浏览器代码。`.env.local` 和所有凭据都不应进入 Git。

## 路由

| 路由                                    | 权限             | 用途                                   |
| --------------------------------------- | ---------------- | -------------------------------------- |
| `/login`                                | 公开             | 使用后端账号登录                       |
| `/elections`                            | 已认证           | 浏览当前账号可见的选举                 |
| `/elections/:id`                        | 已认证           | 查看详情、候选人或本人合资格的选票     |
| `/elections/new`、`/elections/:id/edit` | ADMIN            | 创建选举或编辑草稿                     |
| `/elections/:id/candidates`             | ADMIN            | 管理草稿候选人                         |
| `/elections/:id/voters`                 | ADMIN            | 管理草稿名册或查看已锁定的名册         |
| `/elections/:id/vote`                   | 已认证（旧路由） | 跳转至选举详情页，由合资格选民查看选票 |
| `/elections/:id/results`                | 已认证           | 管理员预览/发布，选民查看已发布结果    |
| `/forbidden`                            | 公开             | 说明访问被拒                           |

路由保护只改善页面导航，不负责授予权限。身份、角色、资格、选举状态、一人一票和结果发布权限均以服务端校验为准。

## 实现边界

- 包含 BIGINT 的 ID 始终保留为十进制字符串，不要转换为 JavaScript `Number`。
- 访问 Token 按当前 ADR 存在浏览器 `localStorage` 中。前端不保存或记录密码与投票选择。
- 请求有 15 秒超时并支持 `AbortSignal`。客户端不会自动重试写入；投票提交结果不确定时，应先刷新参与状态，再决定下一步。
- 前端校验响应外层 Envelope；TypeScript 类型属于编译期检查，不是完整的运行时 DTO 校验。
- Vite 服务仅用于本地开发。托管静态构建需要 HTTPS、将客户端路由回退到 `index.html`，并为 `/api/v1` 配置同源反向代理。本项目没有实现应用级登录限流。

## 项目结构

```text
src/
  routes/       路由树、身份与角色保护
  pages/        登录、选举、候选人、名册、投票与结果页面
  components/   共用布局、异步状态和错误边界
  hooks/        基于 API 的页面工作流
  store/        身份上下文与 Token 存储
  api/          Fetch 客户端和类型化接口封装
  shared/       公开配置、ID 和错误处理工具
  test/         共用测试设置
e2e/            Playwright 浏览器工作流
```

前端设计决策见[中文规范](../docs/frontend/FRONTEND_CONSTRAINTS_CN.md)（[English](../docs/frontend/FRONTEND_CONSTRAINTS.md)）。整体启动和演示流程见[部署指南](../DEPLOYMENT_CN.md)。

## 前端检查

修改前端后，在 `frontend/` 目录运行：

```powershell
npx playwright install chromium
npm run typecheck
npm run lint
npm test
npm run test:e2e
npm run test:design-reference
npm run build
```

`npm run test:e2e` 使用 Playwright。工作流测试可以拦截 API 响应，因此测试通过本身不能证明实时数据库/API 联调成功。`npm run test:design-reference` 在多种视口宽度下检查独立的设计参考页，不是运行中应用的端到端测试。
