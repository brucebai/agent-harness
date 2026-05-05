# Day 13: 多 Agent 协作

[← Previous: Human-in-the-loop](./day-12-human-in-loop.md) | [Course Home](../README.md) | [Next: 设计你的第一个评测方案 →](./day-14-design-eval-plan.md)

---

## 🎯 Learning Objectives

By the end of today, you will be able to：

1. 理解多 Agent 协作的动机：为什么一个 Agent 不够，需要多个？
2. 识别多 Agent 协作中的三种主要模式：层级模式、协作模式、对抗模式
3. 理解多 Agent 系统中的协调问题（信息同步、任务分配、冲突解决）
4. 评估一个多 Agent 系统的优势和潜在风险

**Difficulty:** 🔴 Advanced  
**Estimated Time:** 1.5 hours

---

## 📚 Core Concepts

### 什么时候需要多 Agent？

单个 Agent 有局限性：
- 能力有限：一个人不可能同时是法律专家+数据分析师+客服
- 上下文窗口有限：复杂任务需要更多工具和信息，单个窗口装不下
- 容错性差：一个 Agent 犯错，整个任务失败

多 Agent 的思路是：**让多个 Agent 各自负责擅长的一部分，通过协作完成复杂任务**。

类比理解：软件开发团队不是一个人写所有代码，而是分为前端、后端、测试、运维，每个人负责自己擅长的部分，通过协作完成整个系统。

> **Key Insight:** 多 Agent 不是"更多 Agent 一起做同一件事"，而是"不同 Agent 做不同的事，然后整合结果"。1+1>2 的关键是专业化分工。

### 三种多 Agent 协作模式

**模式 1：层级模式（Hierarchical）**

一个"主 Agent"（Manager）负责任务分解和分配，其他"子 Agent"执行具体工作。

```
用户 → 主 Agent（分析任务）
         ↓ 分配
    [子 Agent A]    [子 Agent B]    [子 Agent C]
    （搜索数据）    （分析数据）    （写报告）
         ↓ 汇总
      主 Agent（整合结果，输出最终答案）
```

适用场景：任务可以明确分解，每个子任务相对独立。

代表案例：OpenAI 的"Devin"（AI 软件工程师），有一个主 Agent 负责规划，子 Agent 负责搜索、编码、测试。

**模式 2：协作模式（Collaborative）**

多个 Agent 没有固定的"主"，而是平等地协作，共同解决问题。

```
Agent A ←→ Agent B
   ↑          ↑
   └────→←────┘
   （共享信息）
```

每个 Agent 可以贡献自己的专业能力，同时从其他 Agent 获取信息。

适用场景：需要多种专业能力、没有明确的单一负责人、需要集思广益。

**模式 3：对抗模式（Adversarial）**

多个 Agent 互相挑战，一个 Agent 生成方案，另一个 Agent 审查和批评。

```
Agent A（生成方案）→ Agent B（审查批评）→ Agent A（改进）→ Agent B（再次审查）
```

适用场景：需要高质量输出的场景（代码审查、文案审核、决策验证）。

代表案例：有些代码审查 Agent，一个负责写代码，另一个负责找 bug，互相挑战直到质量达标。

### 多 Agent 系统的协调问题

多 Agent 比单 Agent 复杂得多，因为需要解决协调问题：

**问题 1：信息同步（Information Synchronization）**

如果 Agent A 获取了一些信息，Agent B 需要知道这些信息。但 Agent B 怎么知道 Agent A 有了新信息？

解决方案：
- 共享 Context：所有 Agent 共享同一个上下文窗口（但这会快速撑满窗口）
- 消息传递：Agent 之间通过消息传递信息（类似团队沟通）
- 共享黑板：把信息写到一个共享存储，每个 Agent 都可以读写

**问题 2：任务分配（Task Assignment）**

主 Agent 怎么知道哪个子 Agent 适合做哪个任务？

解决方案：
- 预先定义能力边界：每个 Agent 有明确的能力范围
- 动态分配：主 Agent 根据当前状态判断分配给谁
- 抢单模式：子 Agent 抢任务，谁先抢到谁做

**问题 3：冲突解决（Conflict Resolution）**

两个 Agent 对同一个问题给出了不同的答案，听谁的？

解决方案：
- 投票：多数 Agent 的答案优先
- 权威：某个 Agent（通常是主 Agent）有最终决定权
- 用户仲裁：无法解决时，升级给用户决定

**问题 4：循环依赖（Circular Dependency）**

Agent A 在等 Agent B 的结果，Agent B 在等 Agent C，Agent C 在等 Agent A——死锁。

解决方案：
- 检测循环依赖，提前打破
- 超时机制：等太久就升级或使用默认方案
- 层级结构：避免环形依赖，只允许单向依赖

---

## 🔑 Key Terminology

| Term | Definition | Example |
|------|-----------|---------|
| **多 Agent 系统（Multi-Agent System）** | 多个 Agent 协作完成任务的系统 | 主 Agent + 子 Agent，分工合作 |
| **层级模式（Hierarchical）** | 一个主 Agent 负责任务分配，子 Agent 执行 | Manager Agent 分派任务给 Specialized Agents |
| **协作模式（Collaborative）** | 多个 Agent 平等协作，共享信息 | 多个专家 Agent 一起解决复杂问题 |
| **对抗模式（Adversarial）** | Agent 之间互相挑战，提高质量 | 一个生成、一个审查 |
| **信息同步（Information Sync）** | 多 Agent 之间共享信息的机制 | 共享 Context、消息传递、共享黑板 |
| **冲突解决（Conflict Resolution）** | 多 Agent 给出不同答案时的决策机制 | 投票、权威仲裁、用户决定 |
| **循环依赖（Circular Dependency）** | Agent 之间形成环形依赖，导致死锁 | A 等待 B，B 等待 C，C 等待 A |

---

## 💻 Code Examples

### 多 Agent 协作示例：研究 Agent 团队

```
场景：用多 Agent 团队完成一个市场调研任务

团队构成：
- Manager Agent：负责任务规划、分工、结果整合
- Search Agent：负责搜索和收集信息
- Analyst Agent：负责数据分析和趋势判断
- Writer Agent：负责撰写报告

协作流程：

1. Manager 接收任务："做一份电动车市场报告"
2. Manager 分解任务：
   - Search Agent：搜索市场份额、主要厂商、最新数据
   - Analyst Agent：分析数据，识别趋势
   - Writer Agent：撰写报告各章节
3. Search Agent → Manager：数据收集完成
4. Manager → Analyst Agent：数据已准备好，开始分析
5. Analyst Agent → Manager：分析完成，趋势如下...
6. Manager → Writer Agent：分析结果出来了，开始写
7. Writer Agent → Manager：报告草稿完成
8. Manager → User：最终报告

潜在问题：
- Search Agent 和 Analyst Agent 的进度不同步怎么办？
  → Manager 需要等待所有子 Agent 完成才能进入下一步
- 如果 Search Agent 和 Analyst Agent 给出矛盾的信息怎么办？
  → Manager 仲裁，或者升级给用户
```

---

## ✏️ Hands-On Exercises

### Exercise 1: 选择多 Agent 协作模式（⏱️ ~15 min）

**Goal:** 根据场景判断最合适的多 Agent 协作模式

**任务：** 判断以下三个场景最适合的协作模式（层级/协作/对抗），并说明理由：
1. 帮用户写一份技术文档，需要搜集信息、分析结构、撰写内容
2. 帮用户审查一段代码，需要有人写、有人找 bug
3. 帮用户做投资决策，需要不同背景的分析师分别分析，然后综合意见

**Expected Output:**
```
多 Agent 协作模式选择：

场景 1（技术文档写作）：
- 推荐模式：
- 理由：

场景 2（代码审查）：
- 推荐模式：
- 理由：

场景 3（投资决策）：
- 推荐模式：
- 理由：
```

---

### Exercise 2: 识别协调问题（⏱️ ~20 min）

**Goal:** 分析一个多 Agent 系统可能出现的协调问题

**场景：** 一个"智能客服团队"由三个 Agent 组成：
- Router Agent：接收用户消息，判断转给哪个 Agent
- Order Agent：处理订单相关问题
- FAQ Agent：回答常见问题

**任务：** 分析这个系统可能出现的问题：
1. 什么情况下会出现信息同步问题？
2. 什么情况下会出现任务分配问题？
3. 什么情况下会出现冲突？
4. 如果 Router Agent 把消息转错了，User 会收到错误回复——如何防止？

**Expected Output:**
```
智能客服团队协调问题分析：

信息同步问题：
- 场景：
- 解决方案：

任务分配问题：
- 场景：
- 解决方案：

冲突问题：
- 场景：
- 解决方案：

错误转发问题：
- 预防机制：
```

---

## 📖 Curated Resources

### Must-Read

1. **[OpenAI: Codex and multi-agent collaboration](https://openai.com/index/harness-engineering/)** — OpenAI 关于 Harness Engineering 的文章，包含多 Agent 协作的内容。
   - Why: 理解实际生产环境中的多 Agent 协作设计

2. **[LangGraph: Multi-agent orchestration](https://langchain.github.io/langgraph/)** — LangChain 的多 Agent 编排框架文档。
   - Why: 理解工程上如何实现多 Agent 协作

---

## 🤔 Reflection Questions

1. **Comprehension:** 多 Agent 系统和单 Agent 相比，最核心的优势是什么？最核心的风险是什么？
   - *Think about: 专业化 vs 协调成本*

2. **Application:** 在你的业务场景中，是否有需要多 Agent 的需求？如果拆成多个 Agent，每个 Agent 负责什么？
   - *Think about: 任务的哪些部分可以专业化分工？*

3. **Connection:** 多 Agent 协作和人类团队协作有什么相似和不同？
   - *Think about: 人类团队有"信任"机制，Agent 之间有吗？*

4. **Critical Thinking:** 如果一个多 Agent 系统中的某个子 Agent 总是出错，会发生什么？系统如何容错？
   - *Think about: 单点故障问题、冗余设计*

---

## ➡️ Next Steps

**Tomorrow:** 设计你的第一个评测方案 — 经过 12 天的学习，你已经掌握了 Agent 评测的核心概念和工具。明天我们将把所有知识整合起来，你将为一个实际场景设计一个完整的评测方案。

**Before moving on, make sure you can：**
- [ ] 解释三种多 Agent 协作模式及适用场景
- [ ] 识别多 Agent 系统中的协调问题
- [ ] 评估一个多 Agent 系统是否适合某个场景

[← Previous: Human-in-the-loop](./day-12-human-in-loop.md) | [Course Home](../README.md) | [Next: 设计你的第一个评测方案 →](./day-14-design-eval-plan.md)