The code is not only functinal,
but also meet your long-term goals.

project level
|
feature level
the right level of detail

goals
mission
target audience
constraints

constitution
1, mission
2, tech stack
3, roadmap

roadmap examles
phase1, feedback form (now)
goal: 1, let visitors submit feedback about the clinic

- add feedback table to the database schema
- seed a few example feedback entries
- build 'feedbackForm' component（name, message..
- add POST route to handle form submission.

phase 2, customer review

feature 1
0, a good plan outline the approach
1, the sequence of work
2, how to validate success

这里的 **approach** 是名词，意思是 **解决问题的思路、实施方法、整体技术方案**。

英文解释：A way of dealing with a problem or accomplishing a task.

你的原句可以稍微修改一下语法：

> A good plan outlines:
>
> 1. The approach
> 2. The sequence of work
> 3. How to validate success

一个好的计划应该明确：

1. 采用什么方法或技术方案。
2. 按照什么顺序开展工作。
3. 如何验证任务是否成功完成。

注意：主语 `a good plan` 是单数，所以应该使用 `outlines`，而不是 `outline`。

## **1. Approach 在软件开发中的含义**

假设你要开发一个新的 **Audit Logging Feature（审计日志功能）**。

### **Approach — 打算怎么做？**

这是整体技术思路，例如：

- Use a single-table approach to store audit records.\
  采用单表方案存储审计记录。
- Capture audit information at the service layer.\
  在 Service Layer 捕获审计信息。
- Store query parameters in JSON format.\
  使用 JSON 格式存储查询参数。
- Record only successfully completed queries.\
  仅记录成功完成的查询。

这些都是 approach，因为它们描述的是**采用什么方案解决问题**，而不是具体的执行顺序。

### **Sequence of work — 按什么顺序做？**

| Step | Task                                       |
| ---- | ------------------------------------------ |
| 1    | Design the database schema                 |
| 2    | Create the audit table                     |
| 3    | Implement the audit service                |
| 4    | Integrate it into the existing application |
| 5    | Write unit tests                           |
| 6    | Perform integration testing                |
| 7    | Deploy to the QA environment               |

### **How to validate success — 如何验证成功？**

例如：

- Verify that completed queries are recorded.
- Verify that failed queries are not recorded.
- Verify that all required audit fields are populated.
- Verify that existing functionality is not affected.
- Ensure that all automated tests pass.

## **2. Approach、Plan、Implementation 的区别**

| 单词           | 中文           | 回答的问题                                 |
| -------------- | -------------- | ------------------------------------------ |
| Intent         | 意图           | Why are we doing this?                     |
| Goal           | 目标           | What do we want to achieve?                |
| Approach       | 解决思路、方案 | How are we going to solve it?              |
| Plan           | 计划           | What are we going to do and in what order? |
| Implementation | 具体实现       | How do we implement it in code?            |
| Validation     | 验证           | How do we know it works?                   |

**Intent**

为什么要做？

**Goal**

要实现什么目标？

**Approach**

采用什么技术方案？

**Plan**

具体安排哪些工作？

**Implementation**

编写代码，实现方案

**Validation**

如何证明实现是正确的？

## **3. Approach 在 IT 职场中的常见搭配**

| 英文表达                      | 中文含义       |
| ----------------------------- | -------------- |
| a proposed approach           | 提议的方案     |
| an alternative approach       | 备选方案       |
| a technical approach          | 技术方案       |
| a recommended approach        | 推荐方案       |
| a pragmatic approach          | 务实的解决方法 |
| a systematic approach         | 系统化的方法   |
| a single-table approach       | 单表方案       |
| a test-driven approach        | 测试驱动的方法 |
| take an approach              | 采取某种方法   |
| evaluate different approaches | 评估不同方案   |

## **4. 职场会议中的实用例句**

**What's your approach to solving this problem?**\
你打算采用什么方法解决这个问题？

**I'd like to propose an alternative approach.**\
我想提出一个备选方案。

**Before we jump into implementation, let's agree on the overall approach.**\
在开始具体实现之前，我们先就整体技术方案达成一致。

**I'm not sure this is the right approach.**\
我不确定这是不是合适的解决方案。

**What are the pros and cons of each approach?**\
每种方案各有什么优缺点？

**This approach meets our business requirements while keeping the implementation simple.**\
这个方案既满足业务需求，又保持了实现的简单性。

## **5. 在 Agentic Development 中的理解**

你提供的这句话实际上是在强调：不要让 AI Agent 一收到需求就直接编写代码。

可以这样要求 Agent：

> Before writing any code, outline your proposed approach, the sequence of work, and how you intend to validate success.

在编写任何代码之前，请概述你提出的技术方案、工作执行顺序，以及你打算如何验证任务是否成功完成。

这里还有两个值得记住的词：

- **outline**：概述、列出主要框架，不需要展开所有细节。
- **validate**：通过测试或其他证据验证结果是否符合预期。

简单来说：

**Approach = How are we going to solve the problem?**

**Sequence = In what order are we going to do the work?**

**Validation = How do we know we have solved the problem correctly?**

the change to the roadmap is small,
just check off a step in the roadmap

Check off 是一个 phrasal verb（短语动词），意思是：在清单上打勾，标记某项任务已经完成。

英文解释：To mark an item on a list as completed.

how should we validate the phase 2 is done and ready to merge?
1, vitest unit test
tests for DB seed data integrity, route response, and rendered HTML content
2, Manual smoke test checklist
a written list of steps to manually test the feature
start server,
hit each URL,
verify pages render with expected data
3, TypeScript compiles clean
tes --noEmit passes with no errors as a baseline check
4, Playwrith e2e test
Browser-level tests that navigate to each page
and assert key elements are visible.

do a deep review: spawn multiple subagents to go
through all the changes on the branch from three different perspectives
and check if anything could be improved.

Minimum Viable Product（最小可行产品）: mvp

based on the MVP,
did you find anything that needs clarification in the spec?

heuristic:启发式
use the same heuristic as file tagging to decide what to include in the MVP.