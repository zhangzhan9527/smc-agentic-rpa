# SMC Agentic RPA

面向企业业务系统的智能自动化开发与执行平台。

**核心定位：让 AI Agent 像开发人员一样创建、调试、测试和维护自动化 Flow；由独立 Runtime 稳定执行经过验证和发布的 Flow。**

## 项目边界

- **本项目（SMC Agentic RPA）**：提供 Flow Agent、Flow 开发环境、Flow 版本管理、自动化 Runtime、Worker、浏览器执行和统一 API/MCP。
- **现有 AutoTask Workspace**：改造为业务 Web 应用，保留业务页面和业务逻辑，通过本平台 API 发起自动化任务、查询状态并展示结果。
- **Octop / OA / CRM 等系统**：作为独立调用方，通过标准 API 或 MCP 使用自动化能力。

AutoTask 不再是本平台的执行引擎，也不是本平台运行的前置依赖。

## 核心原则

1. Agent 开发 Flow，Runtime 执行已发布 Flow。
2. 开发环境与生产执行环境隔离。
3. 生产任务绑定不可变的 Flow 版本。
4. 外部业务系统只传业务参数、接收结构化结果，不直接操作浏览器或 Worker。
5. 第一阶段以 Python + Playwright 为主，先验证真实的 Flow Agent 开发闭环。
6. 复用现有 AutoTask 中经过验证的执行能力，但不受其原有产品结构约束。

## 文档

- [总体方案设计](docs/01-总体方案设计.md)
- [产品需求规格说明书](docs/02-产品需求规格说明书.md)
- [技术架构与关键决策](docs/03-技术架构与关键决策.md)
- [现有 AutoTask 迁移评估](docs/04-AutoTask迁移评估.md)

## 第一阶段目标

以 SRM 自动录单为验证场景，实现：

需求描述 → Agent 探索网站 → 编写 Flow → 执行调试 → 分析失败并修复 → 回归测试 → 生成候选 Flow 包。

验收重点不是 Agent 能否生成代码，而是它能否在隔离环境中独立完成可重复验证的 Flow 开发工作。

## 当前状态

项目处于方案和技术验证阶段。具体框架、数据库、队列、沙箱方案及现有代码复用范围，需结合 AutoTask 源码盘点和 MVP 技术验证确定。
