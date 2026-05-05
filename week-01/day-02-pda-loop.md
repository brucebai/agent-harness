# Day 2: Perceive-Decide-Act 循环

[← Previous: AI Agent 到底是什么？](./day-01-what-is-agent.md) | [Course Home](../README.md) | [Next: 工具调用 →](./day-03-tool-use.md)

---

## 🎯 Learning Objectives

By the end of today, you will be able to：

1. 详细解释 Perceive-Decide-Act（PDA）循环的三个阶段
2. 描述 Agent 如何将大任务分解为可执行的步骤序列
3. 理解"上下文窗口"（Context Window）在 PDA 循环中的作用
4. 分析一个真实 Agent 的执行日志，识别它在各阶段的行为

**Difficulty:** 🟢 Beginner  
**Estimated Time:** 1-1.5 hours

---

## 📚 Core Concepts

### PDA 循环：Agent 是怎么做事的？

PDA 循环是理解 Agent 行为的核心框架。每一次循环包含三个阶段：

**1. Perceive（感知）—— Agent 知道现在发生了什么**

感知阶段，Agent 从环境中收集信息。它会：
- 阅读用户给的任务指令
- 查看当前上下文窗口里有什么（之前对话的内容、已经获取的信息）
- 检查已有哪些工具可用
- 评估任务进度——还有多少没完成

类比一下：就像你进入一个新项目，你的第一反应是了解情况——任务目标是什么、现在做到哪了、有哪些资源可以用。

**2. Decide（决策）—— Agent 决定下一步做什么**

基于感知到的信息，Agent 决定下一步行动。它会：
- 分析任务目标，决定最合理的下一步
- 如果有多个选项，比较各选项的收益和风险
- 确定要使用的工具（搜索、计算、写文件等）
- 制定具体的行动计划

这个阶段是 Agent 智能的核心。好的决策意味着高效、低错误；差的决策可能导致 Agent 卡住、走了弯路、或者放弃了任务。

**3. Act（行动）—— Agent 执行决定**

Agent 调用工具执行计划。工具调用后会产生结果：
- 如果是搜索工具：返回搜索结果
- 如果是代码执行工具：返回计算结果或代码输出
- 如果是文件操作工具：返回操作确认

然后，结果会被放回上下文窗口，Agent 进入下一轮感知。

### 一个具体例子：Agent 写一份市场报告

我们用"写电动车市场报告"这个任务，展示完整的 PDA 循环：

**循环 1**
- Perceive：看到任务"写电动车市场报告"，检查上下文窗口——空空如也
- Decide：需要先收集数据。决定调用搜索工具，搜索"2025 年全球电动车市场份额"
- Act：调用搜索工具，获取结果

**循环 2**
- Perceive：看到市场份额数据，但还需要趋势分析和主要厂商信息
- Decide：搜索"2025 年电动车市场趋势分析"和"主要电动车厂商对比"
- Act：调用搜索工具，获取结果

**循环 3**
- Perceive：看到趋势和厂商数据，现在需要形成报告结构
- Decide：规划报告大纲——市场概况、份额分析、趋势预测、结论
- Act：整理已有信息，形成结构化大纲

**循环 4-6**（继续执行每个章节的写作，循环往复）

**循环 N**
- Perceive：检查报告各章节，发现数据充分、结构完整
- Decide：判断任务完成——输出完整报告
- Act：输出报告内容给用户

> **Key Insight:** 一个复杂任务会触发数十甚至数百次 PDA 循环。Agent 不是一次性完成所有决策，而是边做边想、边想边做。这就是为什么"context window"（上下文窗口）如此重要——它决定了 Agent 在"想"的时候能看到多少信息。

### 为什么 Agent 能做到人类做不到的事？

PDA 循环让 Agent 有几个独特优势：

**第一，大任务分解能力。** 人类遇到复杂任务会感到压力，但 Agent 可以把大任务拆成小步骤，每次只专注"下一步"是什么。写报告看起来很难，但"搜索市场份额"就简单多了。

**第二，不丢上下文。** 人类同时处理多个任务时会丢三落四，但 Agent 有上下文窗口，所有已收集的信息都在眼前，不会遗漏。

**第三，可以自我纠正。** 如果某一步的结果显示"走错了"（比如搜索结果不相关），Agent 可以感知到这个信号，在下一轮 Decide 中调整方向。

**第四，速度。** Agent 可以快速执行大量循环，人类需要几分钟做完的事，Agent 可能只需要几秒钟。

---

## 🔑 Key Terminology

| Term | Definition | Example |
|------|-----------|---------|
| **Perceive（感知）** | Agent 从环境收集信息的过程——任务指令、当前状态、已有数据 | "看到用户要求写报告，检查上下文窗口有哪些数据" |
| **Decide（决策）** | Agent 分析情况并决定下一步行动的阶段 | "决定先搜索市场份额数据，而不是直接开始写" |
| **Act（行动）** | Agent 调用工具执行决策，产生可观察的结果 | "调用搜索工具，获取市场数据" |
| **Context Window（上下文窗口）** | Agent 在"思考"时能看到的信息总量，通常以 token 数量计量 | GPT-4 的上下文窗口是 128K tokens，相当于约 30 万汉字 |
| **Task Decomposition（任务分解）** | 将大任务拆解为多个小步骤的过程 | "写报告" → "搜数据" → "整理" → "写各章节" |
| **Loop Iteration（循环迭代）** | PDA 循环执行一次称为一次迭代，复杂任务可能需要数十次迭代 | 一个 Agent 可能执行 90 次循环才完成一个任务 |
| **Context Overflow（上下文溢出）** | 当信息量超过上下文窗口容量时，Agent 会丢失早期信息 | 超长对话中 Agent 忘记早期说过的话 |

---

## 💻 Code Examples

### 可视化：PDA 循环在实际 Agent 执行中的样子

下面是一个简化的 Agent 执行日志，展示 PDA 循环在实际运行时的样子（不需要你写代码，只需要理解概念）：

```
任务：帮用户查一下上海未来三天天气，然后发一封邮件告知

=== Loop 1 ===
Perceive: 任务目标是"查天气+发邮件"，当前上下文为空
Decide: 第一步应该是查天气，上海未来三天
Act: 调用 weather_tool(query="上海 未来三天天气")
Result: 晴, 28°C / 多云, 26°C / 雨, 24°C

=== Loop 2 ===
Perceive: 已获得天气数据，还需要发邮件告知用户
Decide: 调用邮件工具，填写收件人、主题、正文（包含天气信息）
Act: 调用 email_tool(recipient="user@email.com", body="...")
Result: 邮件发送成功

=== Loop 3 ===
Perceive: 天气已查、邮件已发，任务目标达成
Decide: 任务完成，向用户报告结果
Act: 输出"已完成：明天上海晴，28°C..."
```

**vs. 传统编程（如果用代码实现同样的功能）：**
```python
# 传统方式：写死每一个步骤
weather = get_weather("上海", "3天")
send_email("user@email.com", f"天气：{weather}")
```

传统编程需要把所有逻辑预先写好，而 Agent 可以根据上下文动态决定下一步。Agent 的灵活性远高于写死的代码。

---

## ✏️ Hands-On Exercises

### Exercise 1: 分析一个简单任务的 PDA 循环（⏱️ ~15 min）

**Goal:** 理解一个简单的"订机票"任务会触发多少次 PDA 循环

**Instructions:**
假设你要用 Agent 完成"帮我在下周二的下午从上海飞北京，订一张经济舱机票"，请回答以下问题：

1. 第一轮 Perceive：Agent 会看到什么信息？
2. 第一轮 Decide：Agent 会决定做什么？
3. 第一轮 Act：Agent 会调用什么工具？
4. 后续还有哪些循环？（列出来）
5. 一共需要多少轮循环？

**Expected Output:**
```
订机票任务的 PDA 循环分析：

Loop 1: Perceive → [信息] → Decide → [决定] → Act → [工具]

Loop 2: ...

总循环数：约 X 轮
```

---

### Exercise 2: 找出一个实际产品中的 PDA 循环（⏱️ ~20 min）

**Goal:** 找一个你现在使用的 AI 产品（可以是 ChatGPT、Claude、Notion AI、Copilot 等），给它一个需要多步骤的任务，观察它的行为模式。

**Instructions:**
1. 选择一个 AI 产品（需要有 Tool Use 能力的产品更合适，如 ChatGPT Plus、Claude with tools）
2. 给出任务："帮我分析一下苹果公司最近一个季度的财报，重点看营收、利润、和市场表现，给出一个总结"
3. 记录 AI 的每一步行为：
   - 它问了什么问题？（Perceive）
   - 它做了什么操作？（Act）
   - 它怎么判断任务完成？（Decide）
4. 数一数它执行了多少轮循环才完成

**Expected Output:**
```
观察记录：

AI 产品：
任务完成总轮数：
它每次循环做了什么（列出关键节点）：
它是否成功完成了任务？
和 Chatbot 的表现有什么不同？
```

---

## 📖 Curated Resources

### Must-Read

1. **[Anthropic: Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)** — 官方文档中的"Workflows and agents"部分，详细解释了什么时候用 Agent、什么时候用简单的 Prompt 链。
   - Why: 帮你理解 Agent 不是万能的，有些场景用简单的 workflow 反而更高效

2. **[Anthropic: Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)** — 上下文窗口管理的核心原则。
   - Why: 理解为什么 Context Window 是 Agent 的"记忆"，以及如何避免"失忆"

---

## 🤔 Reflection Questions

1. **Comprehension:** PDA 循环中，"Decide"阶段是 Agent 智能的核心。为什么这么说？如果没有 Decide 阶段，Agent 会变成什么样？
   - *Think about: Perceive 是"看"，Act 是"做"，但"想怎么做"才是关键*

2. **Application:** 在你的工作中，有没有需要重复执行的多步骤任务？如果用 Agent 来处理，你希望它分解成多少步？为什么不是越多越好？
   - *Think about: 步骤越多，Agent 需要管理的状态越多，上下文窗口的压力越大*

3. **Connection:** PDA 循环和人类的"系统一/系统二"思维（有意识 vs. 自动）有什么相似和不同？
   - *Think about: 人类有直觉和推理，Agent 有"感知"和"决策"——它们的决策质量由什么决定？*

4. **Critical Thinking:** Agent 的 PDA 循环如果陷入死循环（比如一直搜不到想要的数据），会发生什么？系统如何防止这种情况？
   - *Think about: 实际产品中有没有"循环上限"的设计？*

---

## ➡️ Next Steps

**Tomorrow:** 工具调用（Tool Use）—— 理解 Agent 是如何通过工具"做事情"的，搜索、计算、写代码、发邮件，都是通过工具调用实现的。明天你会明白：没有工具，Agent 就只能"说话"，不能"做事"。

**Before moving on, make sure you can:**
- [ ] 解释 PDA 循环的三个阶段及它们之间的逻辑关系
- [ ] 描述上下文窗口在 Agent 决策中的作用
- [ ] 预测一个简单任务会触发多少次 PDA 循环

[← Previous: AI Agent 到底是什么？](./day-01-what-is-agent.md) | [Course Home](../README.md) | [Next: 工具调用 →](./day-03-tool-use.md)