# Day 4: 什么是 Harness？—— 让 Agent 可靠地跑

[← Previous: 工具调用](./day-03-tool-use.md) | [Course Home](../README.md) | [Next: 第一周复盘 →](./day-05-week1-review.md)

---

## 🎯 Learning Objectives

By the end of today, you will be able to：

1. 用自己的话解释 Agent Harness 的含义及核心功能
2. 描述 Harness 的五个核心组成部分
3. 将 Agent 系统类比为"汽车+Harness"，理解 Harness 的必要性
4. 判断一个 Agent 系统是否有充分的 Harness 设计

**Difficulty:** 🟢 Beginner  
**Estimated Time:** 1-1.5 hours

---

## 📚 Core Concepts

### 从开车说起：为什么 Agent 需要 Harness？

想象你要学开车。你已经学会了踩油门、打方向盘——这些是"做事情"的能力。但只靠这些，你能安全地开车上路吗？

不能。你还需要：
- **红绿灯**：告诉你什么时候该停、什么时候该走
- **车道线**：告诉你应该开在哪条道上
- **后视镜**：让你知道后方的情况
- **刹车**：让你在危险时能停下来
- **安全气囊**：在事故时保护你

这些"辅助设施"不是车的一部分，但它们让车能在真实道路上安全行驶。

**AI Agent 的 Harness 就是这些"辅助设施"。**

Agent 有 LLM（大脑）和工具（手脚），但这还不够。在生产环境中，Agent 需要：
- **执行控制**：任务该什么时候停？循环多少次该退出？
- **权限管理**：Agent 能否执行"删除数据"这类危险操作？
- **状态追踪**：Agent 跑了一半，进展到哪了？
- **错误处理**：工具调用失败了怎么办？
- **人机协作**：什么时候该让人类介入确认？

Harness 就是这一层"环境基础设施"，让 Agent 在真实环境中可靠运行。

> **Key Insight:** Harness 的核心作用是：把一个"能跑"的 Agent 变成一个"能安全、可控、可靠地跑"的 Agent。没有 Harness，Agent 就像一辆没有安全带的赛车——能跑，但风险极高。

### Harness 的五个核心组成部分

根据 [LangChain: The Anatomy of an Agent Harness](https://blog.langchain.com/the-anatomy-of-an-agent-harness/)，一个完整的 Harness 包含以下五个部分：

**1. 提示词工程（Prompt Engineering）**

提示词是 Agent 的"指令集"。好的 Harness 包含精心设计的系统提示词，告诉 Agent：
- 它是什么角色（"你是产品经理的助手"）
- 它能做什么、不能做什么（"你可以搜索信息，但不要修改数据库"）
- 它遇到不确定情况时该怎么办（"遇到错误，停止并询问用户"）

提示词还包含工具描述（Day 3 学过）和输出格式规范。

**2. 中间件（Middleware）**

中间件是 Agent 执行过程中的"关卡"。它可以：
- 在 Agent 调用工具前进行检查（这个工具是否允许调用？）
- 在 Agent 输出最终结果前进行审核（这个输出是否安全？）
- 记录每次工具调用的日志（用于后续分析）

常见的中间件包括：授权检查（"这个操作需要用户确认"）、内容过滤（"这个输出含有敏感信息"）、速率限制（"这个用户每分钟只能调用 10 次"）。

**3. 编排层（Orchestration）**

编排层负责管理 Agent 的执行流程。它决定：
- Agent 应该在什么顺序调用工具？
- 当某个工具失败时，是重试还是换工具？
- 多步骤任务如何被分解和执行？

类似于生产流水线上的"调度器"，编排层确保整个流程有序进行。

**4. 运行时基础设施（Runtime Infrastructure）**

运行时基础设施是 Agent 执行的环境：
- Agent 在哪里运行？（云端服务器？边缘设备？）
- Agent 的状态如何持久化？（任务执行到一半，服务器重启了怎么办？）
- Agent 如何访问外部资源？（数据库、API、文件系统）

这部分对产品经理来说，主要关注点是：**服务是否稳定？数据是否安全？**

**5. 可观测性（Observability）**

可观测性让你能看见 Agent 在做什么：
- Trace 日志：记录 Agent 每一步的 Perceive-Decide-Act
- 指标监控：工具调用成功率、平均执行时间、错误率
- 用户反馈：用户对 Agent 输出满意吗？

可观测性是运维的基础，也是产品优化的依据。没有可观测性，就像蒙着眼睛开车——你知道车在跑，但不知道它开去哪里了。

---

## 🔑 Key Terminology

| Term | Definition | Example |
|------|-----------|---------|
| **Agent Harness** | Agent 运行的环境基础设施，包含控制、监控、安全等功能 | 让 Agent 从"能跑"变成"安全可靠地跑" |
| **Prompt Engineering（提示词工程）** | 设计和优化 Agent 的系统提示词 | 写"你是一个产品助手，只能搜索不能修改" |
| **Middleware（中间件）** | Agent 执行过程中的"关卡"，做检查、过滤、日志 | 授权检查、内容审核、速率限制 |
| **Orchestration（编排）** | 管理 Agent 执行流程，决定工具调用顺序和错误处理 | 失败时重试还是跳过？下一步做什么？ |
| **Runtime Infrastructure（运行时基础设施）** | Agent 运行的环境——服务器、存储、网络 | Agent 在云端还是边缘？状态如何持久化？ |
| **Observability（可观测性）** | 看见 Agent 在做什么的能力——日志、指标、追踪 | Trace 日志、监控仪表盘、用户反馈 |
| **Trace（追踪日志）** | 记录 Agent 每一步 PDA 循环的详细日志 | "Loop 3: 调用 search → 获得结果 X" |

---

## 💻 Code Examples

### Harness 类比：汽车的安全系统

| 组件 | 汽车中的对应物 | 在 Agent Harness 中的作用 |
|------|--------------|--------------------------|
| 提示词工程 | 驾驶手册和仪表盘说明 | 告诉 Agent 怎么开、什么能做 |
| 中间件 | 安全带和安全气囊 | 在危险时保护系统和用户 |
| 编排层 | GPS 和自动驾驶系统 | 规划路线、管理行程 |
| 运行时基础设施 | 发动机和底盘 | 提供执行的能力和稳定性 |
| 可观测性 | 后视镜和仪表盘 | 让你看见车在跑、跑得怎么样 |

---

## ✏️ Hands-On Exercises

### Exercise 1: 找出你使用的 AI 产品缺少哪些 Harness（⏱️ ~15 min）

**Goal:** 理解一个现有 AI 产品是否有完整的 Harness 设计

**Instructions:**
选择一个你常用的 AI 产品（ChatGPT、Claude、AI 邮件助手等），从 Harness 的五个组成部分分析它：

1. 提示词工程：它的系统提示词设计得好吗？它有没有清晰的边界（比如"不能做什么"）？
2. 中间件：它有没有对危险操作做检查？比如当你要求它"删掉我的所有数据"时，它会怎么处理？
3. 编排：它的多步骤任务执行流畅吗？遇到错误会重试吗？
4. 运行时：它的服务稳定吗？有没有遇到过"服务器错误"？
5. 可观测性：你能看见它在做什么吗？它有没有显示执行步骤的功能？

**Expected Output:**
```
产品名称分析：

提示词工程：✅ 完整 / ⚠️ 部分 / ❌ 缺失
中间件：✅ 完整 / ⚠️ 部分 / ❌ 缺失
编排：✅ 完整 / ⚠️ 部分 / ❌ 缺失
运行时：✅ 完整 / ⚠️ 部分 / ❌ 缺失
可观测性：✅ 完整 / ⚠️ 部分 / ❌ 缺失

总体评分：X / 5 分
最大风险：
```

---

### Exercise 2: 设计一个智能客服 Agent 的 Harness（⏱️ ~20 min）

**Goal:** 练习为一个具体场景设计 Harness 的核心组件

**Instructions:**
假设你要为一个电商平台设计一个智能客服 Agent，它需要：
- 回答用户关于订单、物流、退换货的问题
- 当检测到用户情绪激动时，升级给人工客服
- 绝对不能透露用户的完整银行卡号

请设计这个 Agent 的 Harness 四个部分（提示词、中间件、编排、可观测性）：

**Expected Output:**
```
智能客服 Agent Harness 设计：

提示词工程：
- 系统提示词（角色定义）：
- 边界设定（什么不能做）：
- 情绪检测触发升级的指令：

中间件：
- 内容过滤：检查输出是否包含银行卡号（需要脱敏）
- 授权检查：涉及退款/修改订单时需要用户确认
- ...

编排：
- 情绪检测流程：
- 升级人工的触发条件：
- 多轮对话状态管理：

可观测性：
- 关键指标：平均对话轮次、解决率、升级率
- 日志记录：...
```

---

## 📖 Curated Resources

### Must-Read

1. **[LangChain: The Anatomy of an Agent Harness](https://blog.langchain.com/the-anatomy-of-an-agent-harness/)** — 把 Agent 拆解为"模型+Harness"的框架，是理解 Harness 最清晰的文章。
   - Why: 帮你建立 Harness 的系统框架，任何 Agent 产品的设计都可以套用这个框架来评估

2. **[Microsoft: Agent Harness in Agent Framework](https://devblogs.microsoft.com/agent-framework/agent-harness-in-agent-framework/)** — Microsoft 的官方实现，讲解 Shell Harness（本地 Shell 执行）和 Context Compaction（上下文压缩）。
   - Why: 理解实际生产环境中 Harness 的具体实现方式

3. **[Inngest: Your Agent Needs a Harness, Not a Framework](https://www.inngest.com/blog/your-agent-needs-a-harness-not-a-framework)** — 为什么状态管理、重试、追踪是 Harness 的核心，而不是"又加一个框架"。
   - Why: 帮你理解 Harness 不是"额外的东西"，而是 Agent 产品不可或缺的基础设施

---

## 🤔 Reflection Questions

1. **Comprehension:** 如果一个 Agent 系统有"强大的 LLM"和"丰富的工具"，但缺少 Harness，可能会发生什么问题？试举三个例子。
   - *Think about: 工具调用的错误处理、用户隐私保护、任务何时停止——这些问题如何解决？*

2. **Application:** 你的产品团队如果要用 AI Agent 代替某个现有流程（比如客服），你们最担心哪类风险？这些风险中，哪些是 Harness 能解决的，哪些不能？
   - *Think about: "说错话"是 Harness 问题，"理解错了"可能是模型问题——区分清楚很重要*

3. **Connection:** Harness 的五个部分（提示词、中间件、编排、运行时、可观测性）和传统软件系统的哪些部分相似？哪些不同？
   - *Think about: 中间件有点像 API 网关，编排层类似工作流引擎——但 Agent 的不确定性带来了哪些新挑战？*

4. **Critical Thinking:** 有些团队为了"让 Agent 更强"，不断给它加工具。但如果不加 Harness，可能会发生什么问题？
   - *Think about: 更多工具意味着更多可能的失败点，如果没有控制，Agent 的行为边界会越来越模糊*

---

## ➡️ Next Steps

**Tomorrow:** 第一周复盘 — 我们会回顾 Week 1 的所有核心概念（Agent、PDA 循环、工具调用、Harness），并做一个综合练习：为一个实际场景设计一个完整的 Agent 系统，理解各个部分如何协作。

**Before moving on, make sure you can:**
- [ ] 解释 Harness 在 Agent 系统中的角色和五个核心组成部分
- [ ] 描述 Trace 日志的作用，以及它对运维和产品优化的价值
- [ ] 评估一个现有 AI 产品在 Harness 五个部分的完善程度

[← Previous: 工具调用](./day-03-tool-use.md) | [Course Home](../README.md) | [Next: 第一周复盘 →](./day-05-week1-review.md)