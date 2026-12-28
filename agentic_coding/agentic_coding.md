对于一个全新的 Software Project，使用 **Claude Code CLI** 进行 Vibe Coding / Agentic Coding，与在 VS Code 中选择 Claude Sonnet 4.5 等模型，最大的区别并不是 AI 模型的智商，而是：

**Agent 的运行框架（Agent Harness）、工具访问能力、上下文管理、自主执行能力，以及你与 AI 的协作方式。**

不过，这里必须区分 VS Code 中的三种使用方式：

- GitHub Copilot Chat — Ask Mode
- GitHub Copilot — Agent Mode，并选择 Claude 模型
- Claude Code 官方 VS Code Extension

如果你使用的是 Agent Mode，那么它和 Claude Code CLI 的差距其实没有想象中那么大。如果使用的是 Claude Code 官方扩展，那么两者更接近，只是交互界面和部分工作流程有所不同。

## **1. Model 和 Agent Harness 的区别**

这是理解整个 Agentic Coding 架构最重要的概念。

**Claude Code CLI**

Terminal Interface

**VS Code Copilot**

IDE Interface

**Claude Code Harness**

Anthropic 的 Agent 框架

Tools · Memory · Hooks · Subagents

**Copilot Harness**

GitHub 的 Agent 框架

Tools · Instructions · Agents · IDE

**Claude Sonnet 4.5**

Same underlying AI model — 相同的底层模型

**Software Project**

Source Code · Database · Tests · Git · CI/CD

你可以把 Model 理解成大脑，把 Agent Harness 理解成围绕大脑构建的操作系统和工具箱。

即使使用相同的 Claude Sonnet 4.5，两个 Harness 也可能产生不同的开发结果，因为它们提供的 System Prompt、Tools、Context Management、Permissions 和 Agentic Loop 不完全相同。

微软的官方文档现在也明确区分 Model Selection 和 Agent Harness Selection。

[image](https://www.google.com/s2/favicons?domain=https://code.visualstudio.com&sz=32)

Visual Studio Code+1

## **2. Claude Code CLI vs. VS Code Copilot**

假设两者都使用相同的 Claude 模型。

| 功能                   | Claude Code CLI    | VS Code Copilot Agent Mode   |
| ---------------------- | ------------------ | ---------------------------- |
| 创建完整项目           | 支持               | 支持                         |
| 修改多个文件           | 支持               | 支持                         |
| 搜索整个 Codebase      | 支持               | 支持                         |
| 执行 Terminal Commands | 支持               | 支持                         |
| 自动安装 Dependencies  | 支持               | 支持                         |
| 自动运行 Build         | 支持               | 支持                         |
| 自动运行 Tests         | 支持               | 支持                         |
| 分析错误并重新修改     | 支持               | 支持                         |
| Git 操作               | 支持               | 支持                         |
| MCP Integration        | 支持               | 支持                         |
| Custom Agents          | 支持               | 支持                         |
| 项目级 Instructions    | `CLAUDE.md`        | `copilot-instructions.md` 等 |
| 生命周期自动化         | Claude Hooks       | Copilot 自定义机制           |
| 非交互式脚本执行       | CLI 非常方便       | 取决于所用 CLI 或 Agent      |
| CI/CD Integration      | 非常方便           | 也支持相关工作流             |
| 代码差异审查           | Terminal / IDE     | IDE 内非常方便               |
| Breakpoint / Debugging | 主要通过工具和命令 | IDE 原生体验更好             |
| 切换不同厂商的模型     | 相对有限           | 非常灵活                     |
| 交互方式               | Terminal-first     | IDE-first                    |

参考：[Claude Code 官方文档](https://code.claude.com/docs/en/overview?_rsc=1w3nc&utm_source=chatgpt.com)、[VS Code Agent 官方文档](https://code.visualstudio.com/docs/agents/overview?utm_source=chatgpt.com)。

因此，不能简单地说 Claude Code 是 Agent，而 VS Code Copilot 只是一个 Coding Assistant。现在两者都可以进行真正的 Agentic Coding。

## **3. 对于一个全新的 Software Project，实际区别是什么？**

假设你要从零开始开发一个熟悉的技术项目：

## **Transaction Audit Application**

Greenfield Project — 全新项目

**Frontend**

Angular + TypeScript

**Backend**

ASP.NET Core Web API

**Database**

SQL Server

**Security**

Authentication + RBAC

**Testing**

Unit Tests + Playwright E2E

**Infrastructure**

Docker + CI/CD

### **方式 A：使用 Claude Code CLI**

在一个空目录中启动 Claude：

```bash
mkdir transaction-audit
cd transaction-audit
git init
claude
```

然后给它一个高级别的需求：

**Prompt**

&#x20;Copy

Build a transaction audit application from scratch using Angular, ASP.NET Core Web API, and SQL Server.

Requirements:

- Clean Architecture
- Role-based access control
- Transaction search and filtering
- Audit logging
- Excel export
- Unit and integration tests
- Playwright end-to-end tests
- Docker support

First, propose the architecture and implementation plan. Wait for my approval before implementation.

Implement the project incrementally, run builds and tests after each phase, and fix failures before proceeding.

Do not deploy or push changes without my approval.

Claude Code 可以根据权限执行项目初始化、安装依赖、创建文件、运行编译和测试等操作。

它的工作方式大致如下：

Analyze business requirements

Design software architecture

Create project structure

Install dependencies

Implement backend and database

Implement Angular frontend

Run build and automated tests

这个循环就是 **Agentic Loop**。

### **方式 B：使用 VS Code Copilot Agent Mode + Claude Sonnet 4.5**

你可以打开一个空目录，选择：

```plaintext
Session Target: Copilot
Mode: Agent
Model: Claude Sonnet 4.5
```

然后输入完全相同的 Prompt。

Copilot Agent 同样可以创建项目、执行 Terminal Commands、修改代码、运行测试并修复错误。

[image](https://www.google.com/s2/favicons?domain=https://code.visualstudio.com&sz=32)

code.visualstudio.com+1

但是，你可以更方便地在开发过程中查看：

- File Explorer 中新增的文件。
- 每个文件的 Git Diff。
- TypeScript 和 C# 的编译错误。
- Problems Panel。
- Debugger 和 Breakpoints。
- AI 正在修改的代码。

对于有多年开发经验的工程师来说，这种可视化的开发体验很有价值。

## **4. Claude Code 真正有吸引力的地方：Agent Engineering**

我认为 Claude Code 最值得你学习的并不是 CLI 本身，而是如何构建一个可重复使用的 Agentic Development Environment。

例如，你可以为新项目设计以下结构：

&#x20;**transaction-audit/**

CLAUDE.md

项目总体开发规范

.claude/

Agent 配置

settings.json

Permissions、Hooks

rules/

分模块开发规范

agents/

自定义 Subagents

architect.md

架构设计 Agent

backend-developer.md

后端开发 Agent

frontend-developer.md

前端开发 Agent

qa-engineer.md

测试 Agent

security-reviewer.md

安全审查 Agent

skills/

可复用工作流程

frontend/

Angular

backend/

ASP.NET Core

database/

SQL Scripts

tests/

Automated Tests

docs/

Architecture & Requirements

这是一个示例项目结构，并非 Claude Code 强制要求的目录。

### **4.1 CLAUDE.md — 项目长期指令**

相当于给 AI 开发人员准备的 **Developer Handbook**。

```markdown
# Project Instructions

## Architecture

- Angular frontend
- ASP.NET Core Web API
- SQL Server
- Clean Architecture

## Coding Standards

- Use strict TypeScript.
- Use dependency injection.
- Use parameterized SQL queries.
- Never hardcode credentials.
- Keep business logic out of controllers.

## Testing

- All new features must include tests.
- Run dotnet test after backend changes.
- Run frontend tests after Angular changes.
- Run Playwright tests for critical workflows.

## Git

- Never commit directly to main.
- Never push without approval.
- Include the Jira task ID in commit messages.

## Definition of Done

- Build succeeds.
- All required tests pass.
- No critical security issues.
- Documentation is updated.
```

以后每次启动 Claude Code，它都可以读取这些项目规范，不需要你每次重新解释。

VS Code Copilot 也有类似的 Project Instructions，因此这不是 Claude Code 独有的能力。

### **4.2 Subagents — 建立一个虚拟开发团队**

**You — Tech Lead / Product Owner**

Requirements · Decisions · Approval

**Main Coding Agent**

Planning · Task Delegation · Integration

Architect

Backend

Frontend

QA

**Security Review Agent**

**Human Review & Approval**

你可以为不同的 Subagent 设置不同的职责、模型、上下文和工具权限。

例如，Security Reviewer 只允许读取代码并生成审查报告，不允许修改源代码。

Claude Code 官方支持 Subagents、Skills、Hooks 和 MCP 等扩展机制。

[image](https://www.google.com/s2/favicons?domain=https://code.claude.com&sz=32)

Claude Code Docs+1

### **4.3 Hooks — 从建议变成自动化机制**

这是非常值得关注的功能。

假设你在 `CLAUDE.md` 中写：

> Always run tests after modifying the code.

这是一个 Instruction，AI 有可能没有严格执行。

但是如果使用 Hook，你可以在指定生命周期事件发生时自动执行检查，例如：

| Trigger                | Action             |
| ---------------------- | ------------------ |
| 修改 TypeScript 文件后 | 运行 ESLint        |
| 修改 C# 文件后         | 运行格式检查       |
| 执行 Git Commit 前     | 检查 Jira Task ID  |
| Agent 准备结束任务时   | 执行必要的测试检查 |
| 尝试访问敏感文件时     | 阻止未授权访问     |

**Instructions tell the agent what to do. Hooks enforce what must happen.**

Instructions 告诉 Agent 应该做什么，而正确配置的 Hooks 可以强制执行必要的操作。

参考：[Extend Claude Code](https://code.claude.com/docs/en/features-overview?trk=public_post_comment-text&utm_source=chatgpt.com)。

## **5. Vibe Coding 和 Agentic Coding 的区别**

这两个概念也值得区分。

|                 | Vibe Coding            | Agentic Coding         |
| --------------- | ---------------------- | ---------------------- |
| 核心目标        | 快速实现想法           | 系统化完成开发任务     |
| 开发方式        | 自然语言描述、不断尝试 | 规划、执行、验证、迭代 |
| Architecture    | 可能临时决定           | 可以提前设计           |
| Code Review     | 可能很少               | 应当明确安排           |
| Testing         | 不一定完整             | 应当作为验收条件       |
| Human Oversight | 相对随意               | 明确权限与审批         |
| 适用场景        | Prototype、POC         | 企业项目、长期维护     |

Vibe Coding 和 Agentic Coding 并不互斥，但是对于企业级 Software Project，我更建议使用 **Structured Agentic Coding（结构化智能体开发）**。

尤其是涉及数据库、权限管理、审计日志和生产环境发布的项目，不应该仅凭 AI 说任务已经完成，就认为它真的满足了所有要求。

## **6. 如何使用之前学到的 Rubric？**

你刚才学习的 **rubric**，在 Agentic Coding 中就非常有用。

可以给 Coding Agent 定义一套 Evaluation Rubric：

可交互示例 · Agent Outcome Evaluation Rubric

# **76 / 100**

加权评估总分

需要改进

**Functional correctness**

功能正确性 · 权重 25%

### **4/5**

**Architecture**

架构合理性 · 权重 20%

### **4/5**

**Security**

安全性 · 权重 20%

### **4/5**

**Automated testing**

自动化测试 · 权重 15%

### **3/5**

**Maintainability**

可维护性 · 权重 10%

### **4/5**

**Performance**

性能 · 权重 5%

### **3/5**

**Documentation**

文档 · 权重 5%

### **4/5**

示例验收线：85 分。严重安全漏洞、关键测试失败等问题应直接阻止发布，不受总分影响。Reset scores

这样 AI 不仅有开发目标，还有明确的评价标准。

这也就是之前提到的：

**You can define a rubric for your agent outcomes.**

## **7. 我推荐你的实际开发方式**

考虑到你已经有 Angular、ASP.NET Core、数据库、自动化测试和企业软件开发经验，我不建议你完全放弃 IDE，转向纯 Terminal Coding。

我更推荐 **Hybrid Development Workflow（混合开发工作流）**。

| 开发阶段              | 推荐工具                    |
| --------------------- | --------------------------- |
| Business Requirements | Claude Code / VS Code Agent |
| Architecture Design   | Claude Code Plan Mode       |
| Project Scaffolding   | Claude Code CLI             |
| 大规模功能实现        | Claude Code / Copilot Agent |
| 精细业务逻辑修改      | VS Code                     |
| UI Development        | VS Code                     |
| Database Integration  | 两者均可                    |
| Debugging             | VS Code                     |
| 大规模 Refactoring    | Claude Code / Copilot Agent |
| Automated Testing     | Agent                       |
| Security Review       | 独立 Review Agent + 人工    |
| CI/CD Automation      | CLI                         |
| Final Code Review     | VS Code + 人工              |

实际上，你完全可以在 VS Code 的 Integrated Terminal 中运行：

```bash
claude
```

或者直接安装 [Claude Code 官方 VS Code Extension](https://code.claude.com/docs/zh-CN/vs-code-settings?utm_source=chatgpt.com)。

Claude Code CLI 和官方扩展可以共享会话历史及配置，因此你不必在 Terminal 和 IDE 之间二选一。

[image](https://www.google.com/s2/favicons?domain=https://code.claude.com&sz=32)

Claude Code Docs

## **8. 最终建议**

对于一个全新的 Software Project，我会优先学习以下概念，而不是仅仅研究哪个 Claude Model 更强。

## **01**

**Agent Harness**

理解模型之外的 Agent 运行框架

## **02**

**Context Engineering**

如何给 Agent 提供准确、有效的项目上下文

## **03**

**Plan Mode**

先进行需求分析和架构设计，再执行

## **04**

**CLAUDE.md / Project Instructions**

建立长期有效的项目开发规范

## **05**

**Skills & Subagents**

建立专业化、可复用的开发能力

## **06**

**Hooks & MCP**

自动化开发流程与外部工具集成

## **07**

**Evaluation Rubric**

建立可衡量的质量评价体系

## **08**

**Human-in-the-loop**

保留人工审批、架构决策和发布控制

需要说明的是，上面的比较基于官方文档和功能架构，并没有在同一个项目上进行实际 Benchmark，因此不能断言 Claude Code CLI 的代码质量一定比 Copilot Agent 更高。具体功能也取决于版本、订阅和公司权限设置。

**未来软件工程师的核心能力可能正在从编写每一行代码，转向设计、管理和验证整个 Agentic Software Development Workflow。**

对于你这样有经验的 Software Engineer，真正的优势是你已经知道什么是好的架构、什么是不安全的代码、什么是合理的测试，以及什么样的应用程序可以安全地发布到 Production。

AI 可以承担大量 Implementation，但 Architecture、Engineering Judgment 和 Accountability 仍然需要工程师负责。
