# 现有 AutoTask 迁移评估

- 文档版本：v0.1
- 状态：待源码审查
- 目的：指导将现有 AutoTask 的执行能力迁移到 SMC Agentic RPA，同时将原项目改造为业务 Web 应用。

## 1. 迁移原则

现有 AutoTask 不再承担自动化执行平台职责，改造后作为独立业务应用，通过新平台 API 发起任务和展示结果。

新平台可以复用 AutoTask 已验证的代码，但不继承其全部产品结构和历史耦合。

迁移必须以源码、测试、运行行为和部署验证为依据。README 或接口文档中的功能描述不能单独作为“已实现且可复用”的证据。

## 2. 两个方向

### AutoTask 业务应用改造

保留：
- 业务页面和业务交互。
- 业务流程配置。
- 业务输入参数和校验。
- 业务任务记录。
- 结果展示和历史查询。

改造：
- 任务发起改为调用新平台 Task API。
- 任务状态以新平台为执行状态来源，业务应用可维护自己的业务状态映射。
- 结果、截图和文件通过新平台授权接口或短期授权链接获取。

移除或停止承担：
- Worker 调度。
- Playwright 执行。
- Flow Runtime。
- 自动化执行队列。
- 浏览器生命周期管理。
- 底层执行日志和 Artifact 的权威存储。

### 新平台执行能力迁移

盘点并决定以下模块的处理方式：
- Flow Package。
- Flow Registry。
- Task Manager。
- Task Lease / Renew。
- Worker Pool。
- Flow Runtime。
- Browser Runtime。
- Artifact Storage。
- WAITING_HUMAN。
- API、认证和权限。
- 数据库模型和迁移脚本。
- 部署、监控和运维脚本。

## 3. 评估分类

每个模块只能在完成审查后标记为：

- **直接复用**：边界清晰，测试充分，符合新平台要求。
- **重构复用**：核心实现可用，但需解除业务耦合或补充安全能力。
- **仅参考**：可借鉴设计，代码不适合迁移。
- **重新开发**：缺失或不满足要求。

## 4. 源码审查表

| 模块 | 需要检查的内容 | 结论 |
|---|---|---|
| Flow Package | 格式、入口、依赖、参数、结果 | 待审查 |
| Registry | 上传、校验、存储、版本不可变性 | 待审查 |
| Task Manager | 状态机、幂等、取消、超时 | 待审查 |
| Queue / Scheduler | 排队、优先级、分配、恢复 | 待审查 |
| Lease / Renew | 租约、心跳、过期回收 | 待审查 |
| Worker | 生命周期、并发、异常退出 | 待审查 |
| Flow Runtime | 代码执行、进程隔离、依赖 | 待审查 |
| Browser Runtime | 浏览器会话、登录态、下载、Trace | 待审查 |
| Artifact | 文件上传、下载、授权、清理 | 待审查 |
| WAITING_HUMAN | 暂停、会话保留、恢复、超时 | 待审查 |
| API / Auth | 身份、调用方、权限、限流 | 待审查 |
| Persistence | 数据模型、迁移、备份恢复 | 待审查 |
| Deployment | 配置、Worker 部署、扩容、监控 | 待审查 |

## 5. 每项审查的证据要求

每个模块的结论至少记录：

1. 代码目录和关键文件。
2. 核心调用链。
3. 数据表或持久化结构。
4. 相关测试及测试结果。
5. 已知缺陷和限制。
6. 安全边界。
7. 复用结论及需要的改造。

## 6. 迁移顺序建议

1. 先确定 Flow Package 和执行契约。
2. 迁移最小 Flow Runtime 和 Browser Runtime。
3. 迁移 Task、Worker、租约和 Artifact。
4. 建立独立的新平台 API。
5. 使用现有 SRM Flow 做端到端验证。
6. AutoTask 改为调用新平台 API。
7. 再补齐完整 Flow Registry、人工介入和运维能力。

Agent Studio 的 MVP 可以与 Runtime 迁移并行推进，但必须共享同一套 Flow Package 和执行契约，避免 Agent 生成的 Flow 与生产 Runtime 不兼容。
undefined