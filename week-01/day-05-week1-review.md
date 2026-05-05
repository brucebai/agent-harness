# Day 5: 第一周复盘 + 小项目

[← Previous: 什么是 Harness？](./day-04-what-is-harness.md) | [Course Home](../README.md) | [Next: 评测维度一：任务完成度 →](../week-02/day-06-task-completion.md)

---

## 🎯 Learning Objectives

By the end of today, you will be able to：

1. 综合运用 Week 1 所学的四个核心概念（Agent、PDA 循环、工具调用、Harness）分析一个真实场景
2. 识别一个 AI Agent 产品在架构设计上的优点和潜在问题
3. 完成一个完整的 Agent 系统设计方案（概念层面，不需要写代码）

**Difficulty:** 🟡 Review + Project  
**Estimated Time:** 1.5-2 hours

---

## 📚 Core Concepts

### Week 1 知识点回顾

在进入今天的综合练习之前，让我们快速回顾 Week 1 的核心概念：

**AI Agent**：能自主感知、决策、行动的 AI 系统。与 Chatbot 的本质区别是：Agent 接受高层目标后自主推进，不需要每步都被人指令。

**Perceive-Decide-Act（PDA）循环**：Agent 做事的方式。Perceive 感知环境和任务状态，Decide 决定下一步，Act 执行工具调用。这个循环不断迭代直到任务完成。

**工具调用（Tool Use）**：Agent 与世界交互的方式。工具是 Agent 的"手脚"，工具的丰富度直接决定 Agent 的能力边界。每个工具需要清晰的描述，让 Agent 在 Decide 阶段能选择正确的工具。

**Agent Harness**：让 Agent 在生产环境中稳定、可靠、可控运行的环境基础设施。包含五个部分：提示词工程、中间件、编排层、运行时基础设施、可观测性。

### 这些概念之间的关系

```
┌─────────────────────────────────────────────────┐
│                   AI Agent                      │
│                                                  │
│  ┌──────────┐    ┌──────────────┐    ┌──────┐ │
│  │   LLM    │ +  │   Harness    │ +  │ Tools│ │
│  │ (大脑)   │    │ (环境基础设施) │    │ (手脚)│ │
│  └──────────┘    └──────────────┘    └──────┘ │
│                                                  │
│  Agent 运行方式：Perceive → Decide → Act 循环   │
└─────────────────────────────────────────────────┘
```

没有工具，Agent 只能说话不能做事；没有 Harness，Agent 的行为不可控、不稳定；没有 LLM，Agent 没有推理能力。三者缺一不可。

---

## 💻 Project: 设计一个"智能周报助手"Agent

### 项目背景

你的公司每月需要团队成员写周报，但大家普遍反馈：
- 写周报太耗时，要回忆一周做了什么
- 格式不统一，有的详细有的简单，难以横向对比
- 周五下午要赶着写，经常敷衍了事

产品团队提议：做一个"智能周报助手"Agent，帮你：
1. 自动从邮件/聊天记录中提取本周工作内容
2. 按标准格式整理成周报
3. 让你修改确认后输出最终版本

### 你的任务

请用 Week 1 学到的概念，设计这个"智能周报助手"的系统架构。

**Step 1: 确定 Agent 能做什么（工具设计）**

这个 Agent 需要哪些工具？请列出至少 4 个工具，描述每个工具的名称、用途、输入、输出。

**Step 2: 分析 Agent 的执行流程（PDA 循环）**

描述一个典型任务（比如"帮产品经理小明写本周周报"）的执行流程，需要几轮 PDA 循环？每轮 Perceive 什么、Decide 什么、Act 什么？

**Step 3: 设计 Harness**

从 Harness 的五个部分，分析这个 Agent 需要什么样的设计：
- 提示词工程：系统提示词应该包含什么？
- 中间件：需要哪些检查和限制？
- 编排：多步骤如何管理？
- 运行时：状态如何持久化？
- 可观测性：需要监控哪些指标？

**Step 4: 识别潜在风险**

这个 Agent 可能遇到哪些问题？如何通过 Harness 规避？

**Expected Output:**
```
智能周报助手系统设计：

工具设计：
1. [工具名]
   - 用途：
   - 输入：
   - 输出：

...

PDA 执行流程：
Loop 1: Perceive → ... → Act → ...
Loop 2: ...
...

Harness 设计：
提示词工程：
中间件：
编排：
运行时：
可观测性：

风险识别与规避：
风险 1：
规避方案：
...
```

---

## ✏️ Hands-On Exercises

### Exercise 1: 概念串联分析（⏱️ ~20 min）

**Goal:** 巩固 Week 1 核心概念之间的联系

**Instructions:**
选择一个你日常工作中会用到 AI 的场景（比如"用 AI 帮忙写文档"、"用 AI 帮忙做数据分析"），回答以下问题：

1. 这个 AI 是 Agent 还是 Chatbot？为什么？
2. 如果是 Agent，它在 Perceive 阶段会看什么？Decide 阶段会考虑什么？Act 阶段会做什么？
3. 它有哪些工具？工具描述是否清晰？
4. 它的 Harness 设计完整吗？缺少哪些部分？
5. 最大的潜在风险是什么？

**Expected Output:**
```
AI 场景分析：

场景描述：
Agent vs Chatbot 判断：
理由：

PDA 循环分析：
Perceive：
Decide：
Act：

工具列表：
- 工具 1：...
- 工具 2：...

Harness 评估：
- 提示词工程：✅/⚠️/❌
- 中间件：✅/⚠️/❌
- 编排：✅/⚠️/❌
- 运行时：✅/⚠️/❌
- 可观测性：✅/⚠️/❌

潜在风险：
```

---

### Exercise 2: 找出一个真实产品的架构问题（⏱️ ~20 min）

**Goal:** 用 Week 1 的概念分析一个真实 AI 产品

**Instructions:**
在 App Store 或 Google Play 上找一个 AI 助手/Agent 类应用（不要用 ChatGPT、Claude），阅读它的描述和用户评价，然后用 Week 1 的框架分析：

1. 这个产品声称有 Agent 能力吗？它的工具列表是什么？
2. 它的 PDA 循环设计是否清晰？
3. 用户评价中有没有提到"Agent 乱做事情"、"不知道它在干什么"这类问题？这些问题和 Harness 有什么关系？

**Expected Output:**
```
产品名称：
产品描述：
Agent 能力分析：
工具列表：
PDA 循环评估：

用户评价关键词：
- 正面：
- 负面（和问题相关）：

架构问题诊断：
- 问题 1（来自用户反馈）：对应 Harness 的哪个部分缺失？
- 问题 2：...
```

---

## 📖 Curated Resources

### Week 1 综合资料

1. **[Thoughtworks: Harness Engineering](https://martinfowler.com/articles/exploring-gen-ai/harness-engineering.html)** — 把 Harness Engineering 定义为一种实践，包含 Context Engineering、Architectural Constraints、Entropy Management（"垃圾回收"）三个维度。
   - Why: 把 Week 1 的概念放到更大的工程实践语境中理解

2. **[HumanLayer: Skill Issue: Harness Engineering for Coding Agents](https://www.humanlayer.dev/blog/skill-issue-harness-engineering-for-coding-agents)** — 一个实用观点：当你觉得 Agent"不够聪明"的时候，往往是 Harness 的问题，而不是模型的问题。
   - Why: 给 Week 1 的学习打一针"实践预防针"——不要只看模型，要看 Harness

---

## 🤔 Reflection Questions

1. **Comprehension:** 如果你要向一个完全不懂 AI 的同事解释"什么是 AI Agent"，你会怎么用 Week 1 的概念来讲？
   - *Think about: 用类比而非术语，让没有技术背景的人也能听懂*

2. **Application:** Week 1 的四个概念中，哪个对你理解"如何评估 AI Agent 产品"帮助最大？为什么？
   - *Think about: 是 Agent vs Chatbot 的区分？是 PDA 循环？还是 Harness 的框架？*

3. **Connection:** 经过 Week 1 的学习，你现在对 AI Agent 的理解和你一开始想象的有何不同？
   - *Think about: 一开始觉得 Agent 只是一个"更聪明的聊天机器人"，现在觉得它是一个...*

4. **Critical Thinking:** 如果你是一个 PM，你现在会怎么向工程师提 AI Agent 的需求？Harness 的哪些部分是你需要在 PRD 里定义的？
   - *Think about: PRD 中要写清楚工具列表、限制条件、可观测性指标——这些是 PM 的责任*

---

## ➡️ Next Steps

**Tomorrow（Week 2 Day 1）：** 评测维度一：任务完成度 — Week 1 建立了概念基础，从 Week 2 开始我们进入"如何评测 Agent"的核心内容。我们会学习：如何衡量一个 Agent 是否"完成了任务"，什么是 Success Rate 和 Pass@k 指标，为什么重复性测试很重要。

**Before moving on, make sure you can：**
- [ ] 用 Week 1 的四个概念描述一个完整的 AI Agent 系统
- [ ] 为一个具体场景设计 Agent 的工具和 Harness
- [ ] 识别一个现有 AI 产品在架构设计上的问题

[← Previous: 什么是 Harness？](./day-04-what-is-harness.md) | [Course Home](../README.md) | [Next: 评测维度一：任务完成度 →](../week-02/day-06-task-completion.md)