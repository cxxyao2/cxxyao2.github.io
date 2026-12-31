你说的土豆姐是 **Lauren Tan（@poteto）**，她开发了一套面向 AI Coding Agent 的开源技能体系，叫作 **pstack**，主要用于提高 AI 软件开发的质量、自治能力和工程可靠性。

官方 GitHub：[cursor/plugins/pstack](https://github.com/cursor/plugins/tree/main/pstack?utm_source=chatgpt.com)

它和 Matt Pocock 的 `grill-me`、`tdd` 等 Skills 有一些相似之处，但 pstack 更强调完整的工程工作流、自动验证，以及如何建立对 Agent 的信任。

公开资料显示，pstack 已经发展到约 60 个 Skills，包括功能型 Skills 和 24 条工程原则，以及多套工程实践 Playbooks。具体数量会随着版本更新而变化。

[image](https://www.google.com/s2/favicons?domain=https://github.com&sz=32)

GitHub+1

## **一、比较值得关注的 Skills**

以下按使用场景分类，包括 pstack 的公开技能及土豆姐公开分享的提示词方法。

### **1. 需求分析与 Prompt 优化**

| Skill                | 作用                                       |
| -------------------- | ------------------------------------------ |
| `/in-your-own-words` | 让 AI 用自己的话复述需求，确保理解一致     |
| `/reframe`           | 使用专业领域词汇重新定义问题               |
| `/sharpen`           | 深化需求，避免 AI 给出肤浅的解决方案       |
| `/be-delusional`     | 挑战常规思路，探索 10 倍、100 倍的改进空间 |

### **2. 软件架构与工程质量**

| Skill                       | 作用                                           |
| --------------------------- | ---------------------------------------------- |
| `/architect`                | 比较不同架构方案，分析设计取舍                 |
| `/correct`                  | 分析 AI 犯错的根本原因，防止重复犯错           |
| `/feedback-to-architecture` | 将重复出现的 Code Review 意见转化为架构改进    |
| `/statechart`               | 将隐含的状态机显式化，帮助发现状态转换中的 Bug |
| `/formal-verification`      | 使用形式化方法验证系统行为                     |

### **3. 自动化测试与验证**

| Skill                          | 作用                                                 |
| ------------------------------ | ---------------------------------------------------- |
| `/create-verification-skill`   | 为应用创建可重复执行的验证能力                       |
| `/maintain-verification-skill` | 维护验证工具，防止与实际应用脱节                     |
| `Control Glass`                | 通过 Chrome DevTools Protocol 操作应用、记录运行证据 |

其中部分命令也出现在社区移植版本中，不应全部视为当前官方 pstack 的原生命令。

[image](https://www.google.com/s2/favicons?domain=https://github.com&sz=32)

GitHub+2

### **4. Agent 工作流管理**

| Skill           | 作用                             |
| --------------- | -------------------------------- |
| `/setup-pstack` | 初始化 pstack，设置预算          |
| `/poteto-mode`  | 启用完整的工程工作纪律           |
| `/poteto-help`  | 根据当前任务推荐合适的 Skill     |
| `/bro`          | 获取项目进展和需要人工决策的事项 |
| `/ketchup`      | 用于项目进展同步的技能构想       |

[image](https://www.google.com/s2/favicons?domain=https://vintlin.com&sz=32)

Vint+1

## **二、结合你的 Angular + ASP.NET Core 项目，我推荐优先学习这 6 个**

### **01**

**/sharpen**

Feature Development

在开发之前深化业务需求，明确边界条件和验收标准。

### **02**

**/in-your-own-words**

Requirement Alignment

让 Agent 复述权限、过滤条件、数据库查询和业务逻辑。

### **03**

**/architect**

System Design

例如比较审计日志使用 single-table 还是 two-table approach。

### **04**

**/create-verification-skill**

QA & E2E Testing

结合 Playwright、Angular Component Harness 和 API 测试，让 Agent 自己验证功能。

### **05**

**/correct**

Continuous Improvement

将反复出现的错误转化为 ESLint Rules、Unit Tests 或 CI Checks。

### **06**

**/statechart**

State Management

分析 Angular Signal、NgRx、异步请求、Loading、Error、Retry 等状态。

## **三、土豆姐最核心的工程思想：信任倒金字塔**

她认为，不能仅仅依靠 `AGENTS.md` 或 Prompt 告诉 AI 不要犯错，而应该通过工程机制让错误更难发生。

越靠上，越值得投入工程建设资源；越靠下，越依赖指令遵循和人工检查。

例如，AI 在 Angular 项目中反复使用 `any`：

| 解决方案                                    | 可靠性 |
| ------------------------------------------- | ------ |
| 在 Prompt 中说不要使用 `any`                | 较低   |
| 在 AGENTS.md 中禁止使用 `any`               | 较低   |
| 创建 ESLint Rule 禁止 `any`                 | 高     |
| 在 CI 中强制执行 ESLint                     | 高     |
| 通过严格类型和良好架构减少使用 `any` 的需要 | 更根本 |

这也是 `/correct` 背后的重要思想。

[image](https://www.google.com/s2/favicons?domain=https://github.com&sz=32)

GitHub+1

## **四、相关 GitHub 资源**

[**官方 pstack**](https://github.com/cursor/plugins/tree/main/pstack?utm_source=chatgpt.com)

土豆姐原版工程技能体系，优先阅读。

[**poteto-skills**](https://github.com/DipsySu/poteto-skills?utm_source=chatgpt.com)

社区移植版，强调确定性脚本、Lint、测试和架构约束。

[**poteto-distilled**](https://github.com/DeaglePC/poteto-distilled?utm_source=chatgpt.com)

中文整理版，侧重提示词设计与 AI 协作方法。

[**potato-skills**](https://github.com/Chee-0806/potato-skills?utm_source=chatgpt.com)

社区整理的中文技能包，包含 13 个技能。

由于本次未能直接读取官方 GitHub 的完整 Skills 目录，上面是已查到的代表性技能，并非官方最新版的完整清单。

如果你正在研究 AI-driven Software Development，我建议把 **Matt Pocock 的 Skills 和土豆姐的 pstack 结合起来学习**：前者的需求采访和 TDD 方法，配合后者的架构约束、实证验收和持续纠错，非常适合企业级软件开发。
