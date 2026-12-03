# 选举管理与投票系统

[English](../README.md) / 简体中文

本项目是 **COMP 3500SEF** 课程的小组项目。

## 开发前准备

### 必须

- 在对项目进行任何修改之前，阅读 [RULES.md](../RULES.md)。
- 个人文件和个人配置必须严格排除在仓库之外，例如 IDE 配置、本地环境文件以及个人 Agent 配置。
- 不得提交 Secret、凭据、API Key、Token、密码或其他敏感信息。
- 所有修改必须遵循 [RULES.md](../RULES.md) 中定义的分支、Commit 和 Pull Request 规范。

### 可选

- 阅读 [`docs/`](./) 目录中的项目文档，了解项目背景与设计。
- 修改代码前先了解现有项目结构和实现。
- 开发前确认项目能够在本地环境正常构建和运行。
- 开发前运行已有测试，确认当前基线状态正常。
- 根据个人习惯配置 IDE、开发工具和 Coding Agent。
- 如果使用 AI 编程工具或 Agent，应在提交前人工检查其生成的所有修改。

## 项目文档

- [需求规格](requirements/REQUIREMENTS_CN.md)
- [架构设计](architecture/ARCHITECTURE_CN.md)
- [API 接口规范（v0.1 草案，身份接口已实现）](api/API_CN.md)
- [未来工作与排除项](future/FUTURE_CN.md)

## 后端开发

参阅 [后端启动、测试与实现范围](../backend/README_CN.md)。

## 开发流程

基本开发流程如下：

```text
任务分支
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

## 前端框架

React + TypeScript 前端位于 [`frontend/`](../frontend/README.md)。登录、选举列表与详情、创建和草稿编辑、候选人管理、选民名册、投票交互以及结果查看 / 发布界面均已实现。FastAPI 后端已实现身份、选举、候选人、名册、投票和结果 API。前端通过共享 API 客户端访问后端；使用已准备账户执行完整认证浏览器流程的端到端联调仍需单独验证。

```bash
cd frontend
npm ci
npm run dev
```
