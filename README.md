# SMC Agentic RPA

**面向企业多业务系统的统一 RPA 执行、AI Flow 开发与自主运维平台。**

本项目不是 AutoTask 专用自动化工具。平台向 AutoTask、OA、CRM、SRM、ERP、Octop 及其他业务系统提供统一自动化执行服务；同时提供类似 Cursor 的 Agent，帮助开发、实施、运维和授权用户理解故障、定位原因，并在受控环境中修复和验证 Flow。

## 两个最高级产品目标

1. **故障自主诊断与修复**：任务失败后自动采集日志、截图、DOM、Playwright Trace、运行环境和 Flow 版本等证据。用户或实施人员可以与诊断 Agent 对话，理解失败原因；Agent 可在隔离开发环境复现、修改、测试并提交修复候选版本。
2. **统一、可扩展的执行平台**：任何业务系统都通过同一套 API / SDK / MCP 和任务协议调用 Flow。接入新系统、增加业务流程或增加 Flow，不应要求修改平台核心代码。

## 核心架构原则

- Agent 开发和维护 Flow，Runtime 执行已验证、已发布的不可变 Flow 版本。
- 诊断与修复不是只读问答：Agent 要能读取授权证据、复现问题、修改代码、执行测试、生成候选版本。
- 生产与开发隔离：Agent 默认在开发/测试沙箱工作；生产 Worker 只执行发布版本。自动修复不等于自动发布。
- 平台核心与业务逻辑解耦：业务差异放在独立 Flow 包、Schema、配置和连接器中。
- 调用方无关：AutoTask 是首个接入方，不是平台内置特例，也不是平台运行依赖。
- 标准化契约优先：统一输入输出 Schema、任务状态、错误模型、幂等、回调和 Artifact 引用。

## 系统边界

- **SMC Agentic RPA**：Agent Center、Flow Center、Execution Center、Integration Center。
- **AutoTask Workspace**：改造为业务 Web 应用，通过标准 API 发起任务和展示结果，不再承担平台级 Worker/Runtime 职责。
- **其他业务系统**：通过标准接口接入，不需要理解 Playwright、DOM、浏览器会话或 Worker。

## 文档

- [总体方案设计](docs/01-总体方案设计.md)
- [产品需求规格说明书](docs/02-产品需求规格说明书.md)
- [技术架构与关键决策](docs/03-技术架构与关键决策.md)
- [AutoTask 迁移评估](docs/04-AutoTask迁移评估.md)
- [统一接入契约与故障自愈设计](docs/05-统一接入契约与故障自愈设计.md)

## 第一阶段验证目标

以 SRM 测试环境为首个 Flow 开发场景，同时验证平台不绑定 SRM/AutoTask：Agent 探索测试网站、编写 Python + Playwright Flow、运行并采集失败证据、诊断修复、回归测试、生成候选包；再通过统一 Task API 执行指定版本，并用独立模拟调用方验证通用性。

项目处于方案和技术验证阶段。具体技术框架和代码复用范围以源码审查、威胁建模和 MVP 验证为准。
