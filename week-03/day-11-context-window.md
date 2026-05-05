# Day 11: Context Window 管理

[← Previous: Guardrails 与安全护栏](../week-02/day-10-guardrails.md) | [Course Home](../README.md) | [Next: Human-in-the-loop →](./day-12-human-in-loop.md)

---

## 🎯 Learning Objectives

By the end of today, you will be able to：

1. 解释 Context Window（上下文窗口）的概念及其作为 Agent"记忆"的局限性
2. 理解 Context Overflow（上下文溢出）带来的问题
3. 认识三种主要的 Context 管理策略：Summary、Compression、Selective Memory
4. 在产品设计中考虑 Context Window 的影响，选择合适的任务切分方式

**Difficulty:** 🔴 Advanced  
**Estimated Time:** 1.5 hours

---

## 📚 Core Concepts

### Context Window：Agent 的"记忆空间"

我们在 Day 2 首次提到 Context Window，现在来深入理解它。

Context Window（上下文窗口）是 Agent 在"思考"时能看到的信息总量，通常以 Token 数量计量。GPT-4 的上下文窗口约 128K tokens，Claude 3 支持 200K tokens，这大约相当于：
- 128K tokens ≈ 30 万汉字
- 200K tokens ≈ 50 万汉字

但这个空间不是"无限"的。当上下文窗口接近满的时候，Agent 会丢失早期信息——就像人类在记忆时，如果信息太多，早期的东西会被遗忘。

> **Key Insight:** Context Window 是 Agent 的"短期记忆"，不是"长期记忆"。它决定了 Agent 在任何时刻能看到多少信息。一旦窗口满了，新信息会"挤出"旧信息。

### Context Overflow 的问题

当上下文窗口被撑满时，Agent 会丢失早期的重要信息。这叫 Context Overflow（上下文溢出）。

一个典型的场景：用户让 Agent 完成一个复杂任务，需要 100 轮循环。假设上下文窗口只能容纳 50 轮的信息。

```
Loop 1-50: Agent 收集了大量数据，推进顺利
Loop 51: 上下文窗口满了，最早的 Loop 1 信息被挤出
Loop 52: Agent 继续执行，但已经忘记了一些早期约束
Loop 53-60: Agent 行为开始"漂移"，和原始目标产生偏差
Loop 61: Agent 问用户："等等，我们最开始想做什么来着？"
```

这就是 Context Lost（上下文丢失）——我们在 Day 9 Trace 分析中提到的失败模式之一。

Context Overflow 的后果：
1. **目标遗忘**：Agent 忘记最初的任务目标，开始做别的事
2. **约束丢失**：Agent 忘记重要的限制条件（比如"不要删除数据"）
3. **不一致性**：Agent 前后的行为互相矛盾
4. **效率下降**：Agent 反复搜索相同信息（因为不记得已经搜过）

### 三种 Context 管理策略

策略 1：Summary（摘要）

定期把上下文窗口中的信息压缩成摘要，用更少的 Token 表达核心信息。

```
原始上下文（5000 tokens）：
"用户要求帮他在周三下午和张总开会...Loop 1：查询日历...Loop 2：发现 14:00-15:00 可用...Loop 3：用户确认时间...Loop 4：发送邀请...Loop 5：张总确认...Loop 6：邮件已发...Loop 7：通知用户...Loop 8：用户问能不能改成 15:00..."

压缩后（500 tokens）：
"任务：帮用户和张总在周三下午开会。状态：已完成。用户新请求：改到 15:00。"
```

优点：简单直接，保持最近的信息。缺点：早期细节丢失，Summary 可能"失真"。

策略 2：Compression（压缩）

不是摘要，而是把"不重要"的 Token 删掉或合并。比如：
- 删除重复的信息（同一个搜索结果被引用多次）
- 合并类似的工具调用记录（"Loop 3-5：连续搜索，均返回结果 X"）
- 把代码文件等大块内容替换为"引用说明"（"file: main.py [已在前面的 Loop 中读取]"）

优点：比 Summary 保留更多细节。缺点：压缩算法复杂，可能删错关键信息。

策略 3：Selective Memory（选择性记忆）

不是所有信息都值得保留。Selective Memory 的思路是：
- 定义哪些是关键信息（任务目标、关键约束、重要决策）
- 关键信息用特殊的标记保护，压缩时不删
- 非关键信息可以丢弃或用简略引用替代

比如：
- "目标：和张总确认 Q2 计划" → 永远保留
- "限制：会议不超过 1 小时" → 永远保留
- "Loop 3-10 的中间搜索结果" → 可以压缩

优点：保留最重要信息，减少"因小失大"。缺点：需要预先定义"什么重要"，定义错了会丢失关键信息。

> **Key Insight:** Context 管理是 Agent 系统的核心技术挑战。目前没有完美的解决方案，选择哪种策略取决于具体场景。

---

## 🔑 Key Terminology

| Term | Definition | Example |
|------|-----------|---------|
| **Context Window（上下文窗口）** | Agent 在思考时能看到的信息总量，以 token 计量 | GPT-4 128K tokens ≈ 30 万汉字 |
| **Context Overflow（上下文溢出）** | 上下文窗口被撑满导致早期信息被丢弃 | Loop 50 之后忘记 Loop 1 的信息 |
| **Context Lost（上下文丢失）** | Agent 丢失了之前上下文中的关键信息 | Agent 问："等等，我们最开始要做什么？" |
| **Summary（摘要策略）** | 把上下文压缩成摘要，减少 token 占用 | "任务：和张总开会，状态：已完成" |
| **Compression（压缩策略）** | 删除或合并不重要的 token，保留细节 | 删除重复的搜索结果引用 |
| **Selective Memory（选择性记忆）** | 保护关键信息，丢弃非关键信息 | 任务目标永远保留，中间过程可以压缩 |
| **Token（令牌）** | LLM 处理文本的基本单位，约等于 1 个汉字或 4 个英文字母 | 1000 tokens ≈ 750 个汉字 |

---

## 💻 Code Examples

### Context Window 的可视化

```
任务：帮用户写一份 50 页的研究报告

正常情况（Context Window 充足）：
User: 帮我写报告
Agent: 收到，开始写...
Context: [用户目标 + 已收集数据 + 写作大纲 + 前 10 页内容]

Context 溢出后：
User: 帮我写报告
Agent: (忘记最初目标) 我现在要做什么？
Context: [后 20 页内容] ← 早期目标信息已被挤出
```

---

## ✏️ Hands-On Exercises

### Exercise 1: Context 管理策略选择（⏱️ ~15 min）

**Goal:** 根据场景选择合适的 Context 管理策略

**任务：** 判断以下三个场景最适合的 Context 管理策略（Summary / Compression / Selective Memory / 组合使用），并说明理由：
1. Agent 需要阅读一份 500 页的法律文档，然后回答问题
2. Agent 需要进行一场 2 小时的面试对话，记录并分析候选人的回答
3. Agent 需要处理一个需要 100 轮工具调用的复杂数据分析任务

**Expected Output:**
```
Context 管理策略分析：

场景 1（500页法律文档）：
- 推荐策略：
- 理由：

场景 2（2小时面试对话）：
- 推荐策略：
- 理由：

场景 3（100轮数据分析）：
- 推荐策略：
- 理由：
```

---

### Exercise 2: 估算 Context Window 消耗（⏱️ ~20 min）

**Goal:** 理解实际应用中 Context Window 的消耗速度

**任务：** 假设你使用一个 Context Window 为 100K tokens 的 Agent，执行以下任务，估算 Context 什么时候会溢出：

任务：帮用户做市场调研，步骤是：
1. 搜索行业数据（每次搜索结果约 5K tokens）
2. 整理成报告（约 3K tokens/章节）
3. 生成 10 章节的报告

假设每一轮工具调用+结果会占用约 8K tokens，回答以下问题：
- 完成这个任务需要多少轮循环？
- 总共会消耗多少 tokens？
- 会不会溢出？

**Expected Output:**
```
Context Window 消耗估算：

任务分解：
- 需要的总循环数：约 X 轮
- 每轮消耗：约 X tokens
- 总消耗：约 X tokens

Context Window 限制：100K tokens
是否会溢出：✅ 会 / ❌ 不会
溢出时间（预计在第 X 轮后溢出）
```

---

## 📖 Curated Resources

### Must-Read

1. **[Anthropic: Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)** — 官方指南，讲解如何管理 Context Window。
   - Why: 这是理解 Context 管理最重要的文章，没有之一

2. **[Anthropic: Harness design for long-running application development](https://www.anthropic.com/engineering/harness-design-long-running-apps)** — 讲解长期运行的 Agent 应用如何处理 Context 挑战。
   - Why: 把 Day 11 的概念放到"长期任务"的语境中

3. **[OpenHands: Context Condensentation](https://openhands.dev/blog/openhands-context-condensentation-for-more-efficient-ai-agents)** — 实际的 Context 压缩实现方案。
   - Why: 理解工程上如何实现 Context 压缩

---

## 🤔 Reflection Questions

1. **Comprehension:** 如果一个 Agent 的 Context Window 是 128K tokens，你在实际使用中发现它经常"忘记"早期的内容，可能是什么原因？
   - *Think about: 是窗口太小？还是信息没有有效管理？还是任务本身就超出了窗口容量？*

2. **Application:** 在你的业务场景中，Agent 最常处理的单次任务大概需要多少轮工具调用？如果超过 50 轮，你需要考虑什么？
   - *Think about: 任务拆分、Context 管理策略选择*

3. **Connection:** Agent 的 Context Window 管理，和人类如何处理"工作记忆"有什么相似和不同？
   - *Think about: 人类会把重要信息转移到长期记忆，Agent 有类似的机制吗？*

4. **Critical Thinking:** 如果你发现一个 Agent 在处理长任务时经常"忘记目标"，是加宽 Context Window（买更大的模型）更有效，还是改进 Context 管理策略更有效？
   - *Think about: 成本 vs 效果的平衡*

---

## ➡️ Next Steps

**Tomorrow:** Human-in-the-loop — Context Window 管理解决的是"记忆"问题，明天我们将讨论另一个问题：什么时候应该让人类介入？HTL 的设计不仅仅是安全考虑，也关乎效率和用户体验。

**Before moving on, make sure you can：**
- [ ] 解释 Context Window 的概念及其局限性
- [ ] 描述 Context Overflow 的后果
- [ ] 比较三种 Context 管理策略的优缺点

[← Previous: Guardrails 与安全护栏](../week-02/day-10-guardrails.md) | [Course Home](../README.md) | [Next: Human-in-the-loop →](./day-12-human-in-loop.md)