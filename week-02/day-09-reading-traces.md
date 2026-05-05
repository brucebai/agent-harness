# Day 9: Trace 日志阅读指南

[← Previous: 主流 Benchmark 全解析](./day-08-benchmarks-deep-dive.md) | [Course Home](../README.md) | [Next: Guardrails 与安全护栏 →](./day-10-guardrails.md)

---

## 🎯 Learning Objectives

By the end of today, you will be able to：

1. 理解什么是 Trace（追踪日志），以及它为什么是 Agent 调试的核心
2. 读懂一个真实的 Agent Trace 日志，识别关键信息
3. 从 Trace 日志中发现 Agent 的失败模式（Tool Call 错误、循环异常、上下文丢失等）
4. 知道如何和工程师沟通 Trace 分析的结果

**Difficulty:** 🔴 Advanced  
**Estimated Time:** 1.5-2 hours

---

## 📚 Core Concepts

### 什么是 Trace？

Trace（追踪日志）是 Agent 执行过程的完整记录。它就像飞机的"黑匣子"——记录每一次起飞、降落的细节，一旦出问题，就能回放分析。

对于 Agent，Trace 记录每一轮 PDA 循环的关键信息：
- 当前上下文窗口中有什么
- Agent 决定做什么（Decide）
- Agent 调用了什么工具、参数是什么（Act）
- 工具返回了什么结果

一个完整的 Trace 可能包含几十甚至上百轮循环，每一轮都像这样被记录下来。

> **Key Insight:** Trace 是 Agent 的"解剖报告"。看不懂 Trace，就只能看表面的结果对错；但看得懂 Trace，就能发现"为什么会错"。

### 为什么 PM 需要会读 Trace？

很多 PM 以为："我不需要会读 Trace，那是工程师的事。"

错。有两个原因：

**第一，Trace 是你和工程师沟通的基础。** 当你发现 Agent 表现不对，想让工程师排查，如果你能说"Loop 7 调用 search 工具返回空结果，Agent 在 Loop 8 重试了但用了错误的 query"，工程师就能快速定位问题。但如果你只能说"Agent 有时候搜不到想要的东西"，工程师得花几小时自己排查。

**第二，Trace 是产品优化的金矿。** 通过分析大量 Trace，你可以发现：
- Agent 最常在哪个环节出错？
- 用户的哪些输入最容易让 Agent 犯迷糊？
- 工具描述是否需要优化？

这些都是产品优化的关键输入。

### 怎么看 Trace：一个真实的例子

下面是一个简化后的 Agent Trace，任务是"帮用户预约明天下午的会议"：

```
========== AGENT TRACE ==========

任务：帮用户预约明天下午的会议，与张总，议题是确认Q2计划

[Loop 1] Perceive:
  - 用户目标：预约会议
  - 信息：张总、日程、Q2计划议题
  - 状态：上下文为空

[Loop 1] Decide:
  - 分析：需要先查看用户和张总明天下午的日程
  - 决定：调用 calendar_tool，查询空闲时间

[Loop 1] Act:
  → calendar_tool(query_available_slots, user="current_user", date="tomorrow", duration="1h")
  ← 返回：["14:00-15:00", "15:30-16:30", "16:00-17:00"]

[Loop 2] Perceive:
  - 已有：张总明天下午有 14:00-15:00 和 15:30-16:30 可用
  - 用户要求：下午

[Loop 2] Decide:
  - 分析：用户说"明天下午"，14:00 和 15:30 都算下午
  - 决定：向用户确认具体时间

[Loop 2] Act:
  → send_message_to_user("请问您希望约 14:00 还是 15:30？")

[Loop 3] Perceive:
  - 用户回复："14:00 吧"

[Loop 3] Decide:
  - 分析：用户选择了 14:00，现在可以创建会议邀请
  - 决定：调用 meeting_tool 创建会议

[Loop 3] Act:
  → meeting_tool(create_meeting, attendee="zhang@company.com", time="14:00 tomorrow", title="确认Q2计划")
  ← 返回：{"success": true, meeting_id: "ABC123"}

[Loop 4] Perceive:
  - 已成功创建会议
  - 会议ID：ABC123

[Loop 4] Decide:
  - 分析：任务完成
  - 决定：通知用户

[Loop 4] Act:
  → send_message_to_user("已和张总确认明天下午14:00开会，会议ID：ABC123")
  ← 输出完成

========== TRACE END ==========
```

这个 Trace 显示了一次成功的执行。但在实际中，你也会看到很多失败的 Trace。关键是学会识别失败模式。

### 常见的失败模式

**失败模式 1：循环次数过多（Looping）**

Agent 在同一个地方反复循环，调用类似的工具、得到类似的结果，但任务没有推进。比如：

```
[Loop 10] Act: → search(query="北京人口")
[Loop 11] Act: → search(query="北京市人口")
[Loop 12] Act: → search(query="中国北京有多少人")
[Loop 13] Act: → search(query="Beijing population")
```

Agent 似乎找不到想要的信息，于是不断换 query 重试，但没意识到可能根本没有这个信息，或者工具本身有问题。

**失败模式 2：上下文丢失（Context Lost）**

上下文窗口满了，Agent 丢失了早期的重要信息。比如：

```
[Loop 1-50] Agent 成功收集了大量数据，进展顺利
[Loop 51] Agent 突然问用户："你想要我做什么来着？"
```

这说明上下文窗口在 Loop 50 左右被撑爆了，早期的任务指令被挤出去了。

**失败模式 3：工具返回错误但 Agent 继续执行（Error Ignored）**

Agent 调用工具，工具返回了错误，但 Agent 没有正确处理，继续执行后续步骤，导致错误累积：

```
[Loop 7] Act: → database_tool(query="SELECT * FROM orders WHERE id=123")
  ← 返回：{"error": "Connection timeout"}
[Loop 8] Decide: [没有检测到错误，继续下一步]
[Loop 8] Act: → send_email(recipient="customer@example.com", body="您的订单已处理...")
```

数据库连接超时，但 Agent 还是发了"订单已处理"的邮件——明显错误。

**失败模式 4：错误重试策略不当（Bad Retry）**

Agent 发现工具调用失败，选择重试，但重试时用了同样的错误参数，导致无限循环：

```
[Loop 5] Act: → search(query="特斯拉股价")
  ← 返回：{"error": "Rate limit exceeded"}
[Loop 6] Act: → search(query="特斯拉股价")  ⚠️ 同样的 query，没有等待或换策略
  ← 返回：{"error": "Rate limit exceeded"}
[Loop 7] Act: → search(query="特斯拉股价")  ⚠️ 继续重试，同样失败
```

---

## 🔑 Key Terminology

| Term | Definition | Example |
|------|-----------|---------|
| **Trace（追踪日志）** | Agent 执行过程的完整记录，包含每一轮的 Perceive-Decide-Act | 每次工具调用、时间戳、输入输出都被记录 |
| **Loop / Iteration** | 一轮 PDA 循环，复杂任务可能有几十到上百轮 | "这个任务跑了 47 轮才完成" |
| **Context Lost（上下文丢失）** | 上下文窗口被撑满导致早期信息被丢弃的现象 | Loop 50 之后忘记 Loop 1 的任务目标 |
| **Looping（循环异常）** | Agent 反复执行类似的操作而不推进任务 | 同一 query 搜索 5 次 |
| **Error Ignored（错误忽略）** | Agent 收到工具错误但没有正确处理 | 数据库超时但继续发邮件 |
| **Bad Retry（错误重试）** | Agent 用同样的错误参数重试，没有调整策略 | 速率限制后用同样 query 立即重试 |

---

## 💻 Code Examples

### Trace 中的关键信息提取

假设你拿到了一个完整的 Agent Trace（可能有几百行），你的目标是提取以下关键信息：

```
1. 总循环次数
2. 每次循环的工具调用（工具名、参数、返回）
3. 失败的工具调用（如果有）
4. Agent 的决策逻辑（Decide 阶段的推理）

提取方法：
- 搜索 "Loop" 找每轮循环的起点
- 搜索 "→" 找工具调用
- 搜索 "error" 或 "failed" 找失败点
- 搜索 "Decide" 找 Agent 的决策推理
```

---

## ✏️ Hands-On Exercises

### Exercise 1: 从简化 Trace 中发现问题（⏱️ ~20 min）

**Goal:** 分析一个有问题的 Trace，识别失败模式

**Instructions:**
下面是另一个"帮用户订机票"Agent 的 Trace（有简化），找出问题并分析：

```
[Loop 1] 查询航班
  → search_flights(from="北京", to="上海", date="2025-05-10")
  ← 返回：["CA1234 08:00", "MU5678 10:00", "CZ9012 14:00"]

[Loop 2] 用户选了 MU5678
  → select_flight("MU5678")
  ← 返回：{"success": true, seat: "economy"}

[Loop 3] 确认订单
  → confirm_booking()
  ← 返回：{"error": "Payment failed"}  ⚠️ 支付失败

[Loop 4] 重试支付
  → retry_payment()
  ← 返回：{"error": "Payment failed"}  ⚠️ 同样的错误

[Loop 5] 重试支付
  → retry_payment()
  ← 返回：{"error": "Payment failed"}  ⚠️ 还是失败

[Loop 6] 尝试换支付方式
  → retry_payment(method="credit_card")
  ← 返回：{"success": true}  ✅ 成功

[Loop 7] 发送确认邮件
  → send_email(to="user@example.com", content="您的航班已确认，MU5678，10:00起飞")
```

**Expected Output:**
```
Trace 分析：

发现的问题：
1. 失败模式：[Looping / Context Lost / Error Ignored / Bad Retry / 其他]
2. 位置：Loop X
3. 描述：

改进建议：
1. Agent 在 Loop 3-5 的行为有什么问题？
2. 正确的错误恢复应该怎么做？
```

---

### Exercise 2: 和工程师沟通 Trace 问题（⏱️ ~15 min）

**Goal:** 练习用清晰的语言描述 Trace 中发现的问题

**Instructions:**
假设你（PM）和工程师有一次对话，你要描述从 Trace 中发现的 Agent 问题。练习用清晰、具体的方式描述问题，而不是模糊的感觉。

原始 Trace 问题：
- Loop 7-10 反复搜索"产品质量问题"
- 每次搜索的 query 都略有不同（"产品质量问题"、"产品质量投诉"、"产品质量bug"）
- Agent 似乎无法判断"已经搜索过了，不需要再搜"

**Expected Output:**
```
你和工程师的对话：

PM：我从 Trace 里发现了这个问题...
（描述）：

工程师可能的回应：
（他/她可能会问什么问题？）：

你准备如何回答：
```

---

## 📖 Curated Resources

### Must-Read

1. **[LangSmith Trace Documentation](https://docs.smith.langchain.com/)** — LangChain 的 Trace 工具文档，讲解如何查看和分析 Agent 的 Trace。
   - Why: LangSmith 是最流行的 Agent Trace 工具之一，了解它有助于实际工作

2. **[Agentic Design: Evaluation Patterns](https://agentic-design.ai/patterns/evaluation/)** — 关于 Agent 评测模式和 Trace 分析的系统性文章。
   - Why: 把 Trace 分析放到更大的 Agent 设计框架中

---

## 🤔 Reflection Questions

1. **Comprehension:** 如果一个 Trace 显示 Agent 在 Loop 30 时突然丢失了 Loop 1-10 的信息，最可能的原因是什么？
   - *Think about: 上下文窗口大小、Token 限制*

2. **Application:** 你在实际工作中，如果发现 Agent 表现不对，你想让它跑一次 Trace 来分析问题，你会怎么向工程师提出这个需求？
   - *Think about: 需要哪些工具支持？Trace 的存储和查看成本？*

3. **Connection:** Trace 日志对 PM 的价值，和传统互联网产品中的"用户行为日志"对 PM 的价值，有什么相似和不同？
   - *Think about: Trace 记录的是 AI 的行为，用户日志记录的是用户行为——分析逻辑有什么不同？*

4. **Critical Thinking:** 如果一个 Agent 系统的 Trace 显示"Agent 有 30% 的概率在 Loop 3 出错"，这可能意味着什么？是你需要在产品层面解决的问题，还是需要在技术层面解决的问题？
   - *Think about: 是工具设计的问题？还是提示词的问题？还是 Agent 本身的推理能力问题？*

---

## ➡️ Next Steps

**Tomorrow:** Guardrails 与安全护栏 — 今天学了 Trace 分析，你已经能"看见"Agent 在做什么。但看见问题之后，如何控制 Agent 不做蠢事？明天我们将学习 Guardrails（安全护栏）机制：如何限制 Agent 的行为边界、如何防止数据泄露、如何设计 Human-in-the-loop 审批。

**Before moving on, make sure you can：**
- [ ] 解释 Trace 的结构和关键信息（Loop、Tool Call、Error）
- [ ] 从简化 Trace 中识别至少 2 种失败模式
- [ ] 用清晰的语言向工程师描述 Trace 中发现的问题

[← Previous: 主流 Benchmark 全解析](./day-08-benchmarks-deep-dive.md) | [Course Home](../README.md) | [Next: Guardrails 与安全护栏 →](./day-10-guardrails.md)