# 数据库引导回归测试

[English](README.md) / 简体中文

以下命令从仓库根目录运行，需要 Python 3.12 或 3.14：

```sh
python -m pip install -r backend/database/init/requirements-db.txt
python -m compileall -q backend/database/init backend/tests
python -B -m unittest discover -s backend/tests -p "test_*.py" -v
```

测试使用标准库 `unittest` 和现有 bootstrap 依赖，不需要额外测试依赖、Git 历史、凭据或 MySQL 服务。数据库 bootstrap 的 PR 工作流使用相同命令。

初始化脚本共用 `backend/database/init/env_config.py`。该模块会根据文件自身路径解析 `backend/.env`，而不是调用命令时所在的工作目录。项目中没有第二个加载器，也没有导入路径迁移。

测试覆盖单一加载器约定、默认/指定环境文件路径、进程环境变量优先级、配置校验、参数化 bootstrap SQL、引擎释放以及离线 MySQL DDL 编译。环境文件测试使用临时虚构内容；bootstrap 入口使用模拟引擎和设置，不会连接真实 MySQL，也不会读取开发者自己的 `.env`。

这些是单元与合约检查，**不是 MySQL 实例集成测试**。它们不验证真实服务器权限、服务器版本兼容性或数据库迁移。
