# 使用 AI Agent 从零开发 Spring Boot 项目：Agent 无关的文档管理体系

## 一、目标与核心原则

希望 AI Agent 从零开始开发 Spring Boot 项目，在需求不断变化、架构不断调整、技术决策持续积累的过程中，始终拥有准确的项目上下文；同时保证未来更换 AI Agent 时，不需要重新解释项目，也不会丢失历史决策。

建议从项目第一天就建立一套 **Agent 无关的工程文档体系**，而不是依赖某个 AI Agent 的记忆、对话历史或专属规则文件。

核心方案：

- Markdown 作为文档格式
- Git 作为版本管理和历史追踪
- 结构化目录作为项目知识库
- Spec 管理需求和验收标准
- ADR（Architecture Decision Records）记录架构决策
- Agent 专属配置只作为适配层，不承载核心项目知识

这套方案可以兼容 Claude Code、Codex、Cursor、Kiro 等不同 Agent，也能在未来更换 Agent 时继续复用。

## 二、文档体系：哪些内容应该成为项目长期资产？

建议将文档分成五个层次。

### 1. 项目总体说明 Project Context

记录项目是什么、目标是什么、技术栈是什么、当前开发到了哪一步。

它是新 Agent 理解项目的首要入口。

### 2. 需求与功能规格 Requirements / Specs

记录每个功能的业务目标、行为、接口、约束、异常情况和验收标准，并随着需求迭代持续更新。

### 3. 架构文档 Architecture

记录系统模块划分、依赖关系、数据流、部署结构、技术约束和架构演进。

### 4. 技术决策记录 ADR

记录为什么选择某种技术、讨论过哪些方案、为什么否决其他方案，以及决策的影响。

### 5. 开发进度与变更历史

记录已完成、待完成、当前任务、已知问题、需求变更和重要里程碑。

这五类文档的职责要区分清楚：

- 需求文档回答：系统应该做什么？
- 架构文档回答：系统由什么组成，如何实现？
- ADR 回答：为什么采用这种实现方式？
- 进度文档回答：目前开发到了什么阶段？
- 项目总体说明回答：Agent 应该如何快速理解整个项目？

**当前有效的设计和历史上的设计讨论，不应该混在同一个文档里。**

## 三、推荐的项目文档目录

假设从零开发一个 Spring Boot 微服务项目，可以在 Git 仓库根目录建立 `docs/`：

```text
springboot-project/
├── README.md
├── AGENTS.md
├── docs/
│   ├── index.md
│   ├── requirements/
│   │   ├── overview.md
│   │   └── features/
│   │       ├── user-registration.md
│   │       └── user-login.md
│   ├── architecture/
│   │   ├── overview.md
│   │   ├── module-design.md
│   │   ├── database-design.md
│   │   ├── api-design.md
│   │   └── security.md
│   ├── adr/
│   │   ├── 0001-use-spring-boot.md
│   │   ├── 0002-use-mybatis-flex.md
│   │   └── 0003-api-error-handling.md
│   ├── development/
│   │   ├── roadmap.md
│   │   ├── current-sprint.md
│   │   └── changelog.md
│   └── standards/
│       ├── coding-style.md
│       ├── testing.md
│       ├── database-migration.md
│       └── observability.md
├── src/
└── src/test/
```

各文件职责：

| 文档 | 用途 |
|---|---|
| `README.md` | 项目简介、快速启动、技术栈 |
| `AGENTS.md` | 通用 Agent 协作规则、文档维护规则、开发约束 |
| `docs/index.md` | 文档索引、项目当前状态、阅读入口 |
| `requirements/` | 产品需求和功能规格 |
| `architecture/` | 当前架构设计 |
| `adr/` | 架构和技术决策历史 |
| `development/` | 开发计划、任务进度、里程碑 |
| `standards/` | 开发规范和工程约束 |

不需要一开始就创建并填满所有文件。项目初期只建立 README、AGENTS、文档索引、需求总览、架构总览和开发路线图即可，其他文档在涉及对应功能或决策时再创建。

## 四、Spec：管理需求迭代

不要将所有功能都写在一个庞大的需求文档里。建议每个相对独立的功能拥有自己的规格文档，例如：

`docs/requirements/features/user-registration.md`

### 功能规格模板

```markdown
# 用户注册功能

## 1. 基本信息

- Feature ID: F-001
- Status: Draft
- Version: 1.0
- Created: 2026-12-25

## 2. 业务目标

允许新用户通过手机号注册系统。

## 3. 功能需求

- 用户输入手机号和短信验证码
- 验证手机号是否已经注册
- 验证短信验证码的有效性
- 注册成功后生成用户 ID
- 用户密码采用安全哈希存储

## 4. 业务规则

- 手机号必须唯一
- 验证码有效期为 5 分钟
- 验证码最多尝试 5 次
- 注册接口必须防止重复提交

## 5. API 设计

POST /api/v1/users/register

请求：

{
  "phone": "13800000000",
  "smsCode": "123456",
  "password": "..."
}

## 6. 异常场景

- 手机号已注册
- 验证码过期
- 验证码错误
- 短信服务不可用
- 请求重复提交

## 7. 验收标准

- 正常情况下能够完成注册
- 已注册手机号无法重复注册
- 错误验证码无法注册
- 密码不能以明文存储
- 并发重复请求不会创建重复用户

## 8. 依赖与约束

- 依赖短信服务
- 使用 MySQL 存储用户信息
- 遵循统一 API 错误响应规范

## 9. 实现状态

- [ ] API 实现
- [ ] Service 实现
- [ ] Repository 实现
- [ ] 单元测试
- [ ] 集成测试

## 10. 变更记录

### 2026-12-25

- 初始版本
```

后续需求变更时，可以要求 Agent 先分析当前 Spec、架构和相关 ADR，识别冲突与影响范围，提出方案并更新规格；涉及架构变化时记录 ADR，确认后再开始编码。

这样可以避免代码已经改变，但需求文档仍停留在旧版本的情况。

## 五、ADR：管理技术决策和架构演进

ADR 的价值不仅是记录最终结论，更是记录当时为什么做出决定、讨论过哪些方案，以及决策在什么条件下成立。

例如：

`docs/adr/0005-use-resilience4j.md`

### ADR 模板

```markdown
# ADR-0005: 使用 Resilience4j 实现下游调用保护

## Status

Accepted

## Date

2026-12-25

## Context

系统需要调用多个下游微服务。

下游可能出现超时、服务不可用、网络抖动等问题。

如果没有保护机制，可能导致线程池耗尽、
请求堆积和故障级联。

## Decision

采用 Resilience4j 实现：

- Circuit Breaker
- Retry
- TimeLimiter
- Bulkhead

通过 Spring Cloud CircuitBreaker
集成 Resilience4j。

## Alternatives

### 方案一：自行实现熔断和重试

优点：
- 控制灵活

缺点：
- 需要维护复杂的状态机
- 缺乏成熟的监控和配置体系

### 方案二：Hystrix

不采用。

原因：
- 已停止活跃维护
- 不适合新项目选型

## Consequences

优点：
- 使用成熟组件
- 配置化
- 支持监控和故障隔离

缺点：
- 增加依赖
- 需要理解熔断和重试的组合行为
- 需要注意重试与幂等性的关系

## Related

- docs/architecture/overview.md
- docs/standards/resilience.md
```

ADR 的原则：

- 一次重大决策一个文件
- 决策生效后，不随意修改原始记录
- 后来改变方案时，创建新的 ADR
- 原 ADR 状态改为 `Superseded`，并链接新 ADR
- 记录重要决策，不记录所有日常开发细节

例如，原来决定使用 Resilience4j，后来改变方案，就创建新的 ADR，注明替代旧 ADR。这样可以追溯旧方案的背景、新方案的原因、迁移影响以及关联模块。

## 六、如何保证文档与 Agent 无关？

关键是 **把项目知识和 Agent 操作规则彻底分开**。

### 项目知识层：Agent 无关

放在 `docs/` 和 `README.md`：

- 需求
- 架构
- ADR
- 接口设计
- 开发进度
- 工程规范
- 业务规则

采用 Markdown、Git、相对路径和标准文档结构，让所有 Agent 都可以读取。

### Agent 适配层：Agent 相关

放在 `AGENTS.md`、`CLAUDE.md`、Cursor Rules、Kiro Steering 等配置中：

- 如何加载项目文档
- 如何执行任务
- 如何更新项目知识库
- 如何运行测试
- 工具特有的工作流和配置

适配层只存放操作规则，不复制业务知识。

### 通用 AGENTS.md 示例

```markdown
# AI Agent Project Instructions

## Project Context

Before starting any development task, read:

- README.md
- docs/index.md
- docs/architecture/overview.md
- docs/development/current-sprint.md

Read relevant requirements and ADRs
before implementing features.

## Documentation Rules

- Requirements must be maintained in docs/requirements/.
- Architecture must be maintained in docs/architecture/.
- Important technical decisions must be recorded in docs/adr/.
- Development progress must be maintained in docs/development/.
- Do not silently change accepted requirements.
- Do not silently introduce architectural changes.
- Update documentation when implementation
  changes affect documented behavior.

## Development Workflow

1. Understand the task.
2. Read relevant project documentation.
3. Analyze the impact.
4. Propose a plan.
5. Implement after approval when required.
6. Run relevant tests.
7. Update documentation.
8. Review code and documentation consistency.

## Engineering Constraints

- Use Java and Spring Boot.
- Follow the established architecture.
- Prefer existing project dependencies.
- Do not introduce new frameworks without
  evaluating the existing ADRs.
- Follow existing coding and testing standards.

## Final Report

Summarize:

- What changed
- Why it changed
- Files modified
- Tests executed and results
- Documentation updated
- Remaining risks
```

不同 Agent 的配置入口可能不同：

| Agent | 配置入口 |
|---|---|
| Codex | `AGENTS.md` |
| Claude Code | `CLAUDE.md` |
| Cursor | `.cursor/rules/` |
| Kiro | `.kiro/steering/` |

不能假设每个 Agent 都会自动读取 `AGENTS.md`。可以在各自的配置文件中添加简短指令，要求先读取仓库根目录的 `AGENTS.md`，再以 `docs/` 中的文档作为项目事实来源。

## 七、建立文档迭代工作流

文档目录只是基础。如果 Agent 每次只修改代码、不维护文档，体系最终仍会失效。

建议将开发过程分为五个阶段：

### 阶段 1：需求讨论

与 AI 讨论业务需求、功能边界和异常情况，输出 Feature Spec。

产物：`requirements/features/xxx.md`

### 阶段 2：技术方案设计

AI 分析现有架构、技术约束和依赖关系，给出设计方案及备选方案。

产物：架构文档修改、ADR

### 阶段 3：任务拆解

将功能规格拆解为可执行的开发任务，明确依赖、验收标准和测试要求。

产物：开发计划或任务文档

### 阶段 4：AI 编码实现

按照确认后的 Spec 和任务计划编写代码，遵循 ADR 和工程规范。

产物：源代码、测试、数据库迁移脚本

### 阶段 5：验收和文档同步

执行测试、检查代码与设计的一致性，更新功能状态、架构文档和开发进度。

产物：文档更新、任务完成记录、Git Commit

**需求和方案设计先于编码，编码完成后必须同步文档。**

## 八、借鉴 Spec-Driven Development

可以研究规格驱动开发（Spec-Driven Development，SDD）。其核心思想是：先通过规格明确系统行为和约束，再由 AI 根据规格生成实现，并通过测试和验收保证实现符合规格。

相关项目：

- [GitHub Spec Kit](https://github.com/github/spec-kit)：提供从 Constitution、Specify、Plan、Tasks 到实施的规格驱动流程。
- [OpenSpec](https://github.com/Fission-AI/OpenSpec)：侧重变更驱动开发，让需求变更、设计和实施保持同步。
- [MADR](https://adr.github.io/madr/)：用 Markdown 管理架构决策记录。

它们解决的问题有所区别：

| 方案 | 主要解决问题 |
|---|---|
| Spec Kit | 从需求到规划、任务、实现的规格驱动流程 |
| OpenSpec | 管理持续变化的需求和变更规格 |
| ADR / MADR | 架构决策的记录和追溯 |
| 自建 docs | 形成完整的项目知识库和 Agent 无关的文档体系 |

不要把 Spec Kit 或 OpenSpec 当作项目唯一的文档存储系统。它们可以作为开发工作流，但最终的需求、架构、ADR 和工程规范，仍应保存在自己的 Git 仓库中。

可以采用它们的流程和模板，但不要让项目知识依赖某个工具的内部数据库、对话记忆或特定状态格式。

## 九、从零开始的落地组合

| 领域 | 建议方案 |
|---|---|
| 编程语言 | Java |
| 后端框架 | Spring Boot |
| 文档格式 | Markdown |
| 文档版本管理 | Git |
| 需求管理 | Feature Spec |
| 架构决策 | ADR / MADR |
| 开发流程 | Spec-Driven Development |
| Agent 通用规则 | AGENTS.md |
| Agent 特有配置 | Adapter Rules |
| 代码质量 | 自动化测试 + CI |
| 项目知识入口 | docs/index.md |

制定一条重要规则：

> Agent 的对话历史不是项目事实的唯一来源。所有经过确认的重要需求、设计和决策，都必须沉淀到 Git 仓库中的文档里。

这样即使对话丢失、上下文超限或更换 Agent，项目也不会失去长期积累。

## 十、文档维护的边界

不要试图让所有开发过程都产生文档。

例如：

- 普通代码修复，不一定要新增 ADR
- 局部变量命名，不需要记录决策
- 已有架构内新增 CRUD，不一定要修改架构文档
- 改变接口契约、数据库结构、认证方式、模块边界时，才需要认真更新对应文档

否则文档维护成本会逐渐超过它带来的价值。

最终目标不是文档越多越好，而是项目在任何时刻都拥有准确的当前状态，以及可以追溯的重要历史决策。
