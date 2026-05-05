# Day 3: 工具调用（Tool Use）—— Agent 的手脚

[← Previous: Perceive-Decide-Act 循环](./day-02-pda-loop.md) | [Course Home](../README.md) | [Next: 什么是 Harness？ →](./day-04-what-is-harness.md)

---

## 🎯 Learning Objectives

By the end of today, you will be able to：

1. 解释什么是 Tool Use，以及工具调用在 Agent 架构中的位置
2. 列举常见的工具类型（搜索、代码执行、API 调用、文件操作）
3. 理解"工具描述"（Tool Description）如何让 Agent 选择正确的工具
4. 评估一个 Agent 系统是否有足够的工具覆盖

**Difficulty:** 🟢 Beginner  
**Estimated Time:** 1-1.5 hours

---

## 📚 Core Concepts

### 没有工具的 Agent，就像有脑子没有手脚

我们已经知道 PDA 循环让 Agent 能够"边想边做"。但"做"是什么意思？Agent 怎么和世界互动？

答案是：**工具（Tools）**。

工具是 Agent 用来和外部世界交互的接口。常见的工具包括：

- **搜索引擎**：让 Agent 获取最新信息
- **代码执行器**：让 Agent 运行代码（计算、数据分析）
- **API 调用**：让 Agent 访问外部服务（发邮件、发消息、查数据库）
- **文件读写**：让 Agent 访问本地文件或云端文档

打个比方：如果 LLM（大语言模型）是 Agent 的"大脑"，那工具就是 Agent 的"手脚"。大脑再聪明，没有手脚也只能"空想"。

> **Key Insight:** 一个 Agent 能做什么事，本质上由它能调用什么工具决定。工具的丰富度直接决定了 Agent 的能力边界。

### Agent 怎么知道该用哪个工具？

这听起来是个技术问题，但理解它的逻辑对产品经理很重要。

每个工具在使用前，都需要提供一段**描述（Description）**，告诉 Agent 这个工具是做什么的。描述通常包含：

- **工具名称**：比如 `search`、`calculate`、`send_email`
- **功能说明**：这个工具能做什么
- **输入参数**：调用时需要提供什么信息
- **返回格式**：调用后会返回什么格式的数据

Agent 在 Decide 阶段，会对比任务需求和各个工具的描述，选择最合适的一个。

举个例子：

```
工具1: search
  描述："Search the web for current information. 
        Input: search query (string). 
        Output: search results with titles and snippets."

工具2: calculator
  描述："Perform mathematical calculations. 
        Input: math expression (string). 
        Output: calculation result (number)."

Agent 收到任务："上海人口有多少？"
→ Perceive：需要获取一个具体数据
→ Decide：搜索工具最适合这类信息查询
→ Act：调用 search("上海人口")
→ 返回结果
```

### 工具调用的质量决定了 Agent 的表现

工具调用的质量有几个维度：

**工具覆盖率**：Agent 的工具列表是否能覆盖任务所需的所有操作？缺少某个工具，Agent 就没法完成对应操作。

**工具描述的清晰度**：工具描述是否足够清晰，让 Agent 能准确判断何时使用？模糊的描述会导致 Agent 选错工具。

**工具的可靠性**：工具本身是否会出错？网络不稳定时会发生什么？Agent 是否有错误处理机制？

产品经理在评估一个 Agent 产品时，应该关注这些问题：

- 这个 Agent 声称能做 X，它有对应的工具吗？
- 它调用工具时，用户能看见吗？（可观测性）
- 工具出错了，Agent 会怎么处理？（错误恢复）

---

## 🔑 Key Terminology

| Term | Definition | Example |
|------|-----------|---------|
| **Tool（工具）** | Agent 用来和外部世界交互的接口，是 Agent 的"手脚" | 搜索工具、计算器、API 调用 |
| **Tool Use（工具调用）** | Agent 在 Act 阶段调用外部工具的行为 | Agent 调用 search 工具获取数据 |
| **Tool Description（工具描述）** | 给工具写的"说明书"，帮助 Agent 判断何时使用 | "Search the web for current information..." |
| **Tool Coverage（工具覆盖率）** | Agent 的工具列表能覆盖多少任务所需的操作 | 如果 Agent 没有邮件工具，就没法发邮件 |
| **Error Recovery（错误恢复）** | 工具调用失败时，Agent 如何处理 | 重试、换工具、或者告知用户 |
| **Function Call（函数调用）** | Tool Use 的一种实现方式，Agent 调用一个具体函数 | Agent 调用 search(query) 函数 |

---

## 💻 Code Examples

### 工具调用的基本流程（概念图解）

这个例子展示了 Agent 在处理"帮我查一下北京今天天气"这个请求时，如何调用工具：

```
用户输入："北京今天天气怎么样？"

Agent Perceive: 
  - 任务：查询天气
  - 需要信息：天气数据
  - 可用工具：search, calculator, send_email...

Agent Decide:
  - 分析：这是一个信息查询任务
  - 决策：使用 search 工具查询天气
  
Agent Act:
  → 调用 search(query="北京 今天 天气")
  → 等待结果
  → 获取结果："北京今天晴，28°C"

Agent Perceive（第二轮）:
  - 已获取天气数据
  - 判断：信息充分，可以回答用户

Agent Decide（第二轮）:
  - 决策：任务完成，输出结果

Agent Act（第二轮）:
  → 输出："北京今天晴，温度约28°C"
```

---

## ✏️ Hands-On Exercises

### Exercise 1: 工具清单设计（⏱️ ~20 min）

**Goal:** 理解为一个任务设计工具清单的思路

**Instructions:**
假设你要为"智能邮箱助手"设计工具集，这个 Agent 需要帮你：
- 阅读邮件
- 分类邮件（重要/不重要）
- 回复邮件
- 安排会议
- 生成摘要

请列出这个 Agent 至少需要哪些工具（至少 5 个），并说明每个工具的用途和输入/输出。

**Expected Output:**
```
智能邮箱助手工具清单：

1. read_email
   - 用途：读取邮件正文
   - 输入：邮件 ID 或邮件主题
   - 输出：邮件正文内容

2. classify_email
   - 用途：...
   - ...

...（至少 5 个）
```

---

### Exercise 2: 发现工具的局限性（⏱️ ~15 min）

**Goal:** 识别一个现有 AI 产品的工具局限性

**Instructions:**
选择一个你使用的 AI 产品（如 ChatGPT、Claude、Notion AI），尝试给它一个需要特定工具的任务，观察它是否能完成：

任务建议："帮我把我昨天发的邮件都标记为已读"（如果产品不支持邮件操作，可以换成"帮我查一下今天有什么会议"）

**Expected Output:**
```
产品名称：
任务：
产品是否能完成：
- 能完成（它用了什么工具？）
- 不能完成（缺少什么工具？）
你的判断：
```

---

## 📖 Curated Resources

### Must-Read

1. **[Anthropic: Writing effective tools for agents](https://www.anthropic.com/engineering/writing-tools-for-agents)** — 官方指南，讲解如何设计让 Agent 容易正确调用的工具描述。
   - Why: 产品经理理解"工具描述"的设计逻辑，才能更好地和工程师沟通需求

2. **[Anthropic: Code execution with MCP](https://www.anthropic.com/engineering/code-execution-with-mcp)** — 讲解如何通过 MCP（Model Context Protocol）给 Agent 提供代码执行能力。
   - Why: MCP 是当前工具调用的主流标准，理解它能帮你理解 Agent 的技术架构

---

## 🤔 Reflection Questions

1. **Comprehension:** 如果一个 Agent 只能调用一个工具，你最希望它有什么工具？为什么？
   - *Think about: 有了搜索能力，Agent 能做什么？有了代码执行能力，Agent 能做什么？*

2. **Application:** 在你的业务场景中，最常用的操作有哪些（搜索、查数据、发消息、审批等）？如果让 Agent 来做，你最需要开放哪些工具？
   - *Think about: 你的业务有没有 API？有没有数据库？这些能不能变成 Agent 的工具？*

3. **Connection:** 工具调用是 Agent "做事情"的方式。但有时候 Agent 会选错工具，或者工具本身返回了错误结果。这和人类使用工具有什么相似之处？有什么不同？
   - *Think about: 人类怎么判断工具是否用对了？怎么发现工具出错了？*

4. **Critical Thinking:** 如果 Agent 可以自己"写"新工具（让 LLM 生成代码），这意味着什么？这样的 Agent 有什么风险？
   - *Think about: 自己造工具的 Agent，行为边界在哪里？*

---

## ➡️ Next Steps

**Tomorrow:** 什么是 Harness？—— 你已经知道 Agent 有大脑（LLM）和手脚（工具）。但这只是开始。真正的挑战是：如何让 Agent 在生产环境中稳定、可靠、可控地运行？这就是 Harness 要解决的问题。

**Before moving on, make sure you can:**
- [ ] 解释工具调用在 Agent 系统中的角色
- [ ] 列举至少 4 种常见工具类型及其用途
- [ ] 理解"工具描述"如何帮助 Agent 做决策

[← Previous: Perceive-Decide-Act 循环](./day-02-pda-loop.md) | [Course Home](../README.md) | [Next: 什么是 Harness？ →](./day-04-what-is-harness.md)