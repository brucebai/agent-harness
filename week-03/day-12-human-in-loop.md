# Day 12: Human-in-the-loop

[← Previous: Context Window 管理](./day-11-context-window.md) | [Course Home](../README.md) | [Next: 多 Agent 协作 →](./day-13-multi-agent.md)

---

## 🎯 Learning Objectives

By the end of today, you will be able to：

1. 理解 Human-in-the-loop（HTL）的设计原理和核心价值
2. 在一个具体场景中，判断"哪里需要 HTL"、"什么时候触发"、"谁来审批"
3. 设计一个包含 HTL 机制的 Agent 工作流程
4. 识别 HTL 设计中的常见陷阱（过度干预、干预缺失、体验断裂）

**Difficulty:** 🔴 Advanced  
**Estimated Time:** 1.5 hours

---

## 📚 Core Concepts

### HTL 的本质：平衡自主性和安全性

我们在 Day 10 首次接触 HTL（Human-in-the-loop）概念。HTL 是在关键操作前引入人类判断的设计模式。

但为什么需要 HTL？直接让 Agent 全权决定不行吗？

答案：如果 Agent 100% 自主运行，有三个风险：
1. **不可逆错误**：Agent 做了错误决策，但来不及挽回（比如删了数据、发了邮件）
2. **系统性偏差**：Agent 的判断可能系统性错误（比如对某类用户有偏见），没有人纠正就会一直错
3. **责任缺失**：当 Agent 做出重要决策时，如果没有人的参与，责任链条是断的

HTL 的核心思想是：**把关键决策权保留给人类，Agent 负责执行和辅助**。

> **Key Insight:** HTL 不是"削弱 Agent 的能力"，而是"在最关键的地方保留人类的判断力"。好的 HTL 设计让 Agent 做 90% 的工作，人类做 10% 最重要的事。

### 四种 HTL 触发模式

**模式 1：事前审批（Pre-approval）**

在 Agent 执行前，人类先确认。

```
用户: 帮我删除这个文件
Agent: 我准备删除 /path/to/file.txt，这不可恢复。您确认吗？
用户: 确认
Agent: → 删除文件
```

适用场景：不可逆操作、高风险操作、成本高的操作。

**模式 2：事后确认（Post-execution Approval）**

Agent 先执行，但在结果生效前需要人类确认。

```
Agent: → 删除文件（临时删除，进入回收站）
Agent: 已删除 /path/to/file.txt，等待您确认后才永久删除。
用户: 确认
Agent: → 永久删除
```

适用场景：操作可撤销、不想打断 Agent 高效执行、但在最终生效前需要用户知道。

**模式 3：自动升级（Escalation）**

Agent 在遇到不确定情况时，自动升级给人类。

```
Agent: 您想让我帮您退款，请问退到哪里？
用户: 退到我的支付宝
Agent: [无法确认支付宝账户是否属于用户本人]
→ 升级给人工客服处理
```

适用场景：Agent 无法处理的边界情况、涉及敏感信息的决策、需要法律/合规判断的操作。

**模式 4：持续监督（Continuous Oversight）**

Agent 执行时，人类实时监控，可以随时干预。

```
Agent: → 执行中...
用户（监控中）: 暂停，这个不对
→ Agent 暂停，等待指令
```

适用场景：高风险操作、需要实时判断的场景、首次运行新任务时的验证。

### 如何判断"哪里需要 HTL"

核心判断原则：**不可逆性 × 影响范围 × 错误成本**

| 维度 | 低风险（Agent 自主） | 高风险（需要 HTL） |
|------|---------------------|-------------------|
| 不可逆性 | 可撤销（修改邮件草稿） | 不可撤销（删除数据、发布公开内容） |
| 影响范围 | 仅影响本人（个人邮件） | 影响他人（群发邮件、代表公司做承诺） |
| 错误成本 | 低（垃圾邮件重发） | 高（误删重要文件、错误承诺导致纠纷） |

举例：
- ✅ Agent 自主：整理文件、生成摘要、搜索信息
- ⚠️ HTL 审批后：删除文件（不可逆）、发送邮件（影响他人）、做承诺（责任归属）
- 🔴 禁止 Agent 自主：财务操作、法律决策、医疗建议

### HTL 的用户体验设计

HTL 设计中最常见的陷阱：

**陷阱 1：过度干预**

HTL 触发太频繁，Agent 每次小操作都要审批，用户体验支离破碎，Agent 的效率优势完全丧失。

例子：Agent 写邮件时，每个句子都要用户确认，导致用户需要花比不用 Agent 更多的时间。

**陷阱 2：干预缺失**

应该 HTL 的场景没有 HTL，导致严重后果后才发现。

例子：Agent 有权限删除任何文件，没有 HTL，结果误删了重要数据。

**陷阱 3：体验断裂**

HTL 审批流程和 Agent 工作流程没有无缝衔接，用户在审批界面上不知道该看什么、该做什么。

**好的 HTL 设计原则：**
1. **最小化干预**：只在必要时候触发 HTL，不要过度
2. **透明化**：用户清楚地知道"Agent 做了什么决策，正在等待你确认什么"
3. **快速响应**：审批流程不能太复杂，否则 HTL 会成为效率瓶颈
4. **可跳过时跳过**：低风险操作不要触发 HTL，高风险操作才触发

---

## 🔑 Key Terminology

| Term | Definition | Example |
|------|-----------|---------|
| **Human-in-the-loop (HTL)** | 在关键操作前引入人类判断的设计模式 | 删除文件前需要用户确认 |
| **Pre-approval（事前审批）** | 执行前先获得人类批准 | "您确认要删除吗？" |
| **Post-execution Approval（事后确认）** | 先执行，但在最终生效前确认 | 临时删除，等待确认后才永久删除 |
| **Escalation（自动升级）** | Agent 遇到不确定情况时升级给人类 | 无法处理的问题 → 人工客服 |
| **Continuous Oversight（持续监督）** | 人类实时监控 Agent 执行 | 监控面板，可随时暂停 |
| **Approval Fatigue（审批疲劳）** | HTL 触发太频繁导致用户厌烦 | 每次小操作都要确认，用户不再认真看 |

---

## 💻 Code Examples

### HTL 工作流示例

```
场景：AI 邮件助手，帮用户发送邮件并处理附件

HTL 设计：

1. 普通邮件（低风险）
   Agent: → 生成邮件内容
   Agent: → 用户点击"发送"按钮
   → 直接发送，无额外 HTL

2. 含附件的外发邮件（中风险）
   Agent: → 生成邮件内容
   Agent: → 提醒"邮件含附件，请确认"
   用户: 确认
   → 发送

3. 代表用户做承诺的邮件（高风险）
   Agent: → 生成邮件内容
   Agent: ⚠️ 检测到邮件包含承诺性内容（"我们承诺..."）
   Agent: → 暂停执行，显示给用户审批
   用户: 审批通过
   → 发送

4. 涉及法律/合规的内容（极高风险）
   Agent: ⚠️ 检测到法律相关措辞
   Agent: → 自动升级给合规团队审核
   合规团队: 审核通过
   → 发送
```

---

## ✏️ Hands-On Exercises

### Exercise 1: HTL 触发点设计（⏱️ ~20 min）

**Goal:** 为一个复杂工作流设计 HTL 触发点

**场景：** 你的产品是一个"AI 合同审查助手"，功能是：
- 读取合同文本
- 识别合同中的关键条款（付款、违约金、保密、终止条件）
- 标记潜在风险点
- 生成修改建议

**任务：**
1. 列出这个 Agent 可能执行的所有操作
2. 对每个操作，判断是否需要 HTL，以及 HTL 的方式（事前/事后/升级）
3. 设计一个完整的 HTL 流程图

**Expected Output:**
```
AI 合同审查助手 HTL 设计：

操作清单及 HTL 判断：
1. [操作名]
   - HTL 需要：✅ / ❌
   - 方式：事前审批 / 事后确认 / 自动升级 / 无需 HTL
   - 触发条件：

2. ...

HTL 流程图：
[开始] → [操作 1] → [需要 HTL?] → 是 → [审批] → ...
                          → 否 → [继续执行] → ...
```

---

### Exercise 2: 发现 HTL 设计问题（⏱️ ~15 min）

**Goal:** 识别一个 HTL 设计中的问题

**场景：** 一个"AI 日程助手"的 HTL 设计如下。找出问题并提出改进建议：

```
当前设计：
- 用户说"帮我约张总明天下午开会"，Agent 自动查询日历、发送邀请，全程无 HTL
- 用户说"帮我取消和赵总的会议"，Agent 直接取消，无 HTL
- 用户说"帮我把所有下午的会议都改到上午"，Agent 直接批量修改，无 HTL

问题分析：
1. [问题描述]
2. [问题描述]

改进建议：
1. [建议]
2. [建议]
```

**Expected Output:**
```
AI 日程助手 HTL 设计审查：

发现的问题：
1. 问题：[描述]
   - 风险：
   - 改进：

2. 问题：[描述]
   - 风险：
   - 改进：

建议的 HTL 改进方案：
```

---

## 📖 Curated Resources

### Must-Read

1. **[Anthropic: Claude Code Sandboxing](https://www.anthropic.com/engineering/claude-code-sandboxing)** — 讲解如何在减少 Approval 摩擦的同时保持安全。
   - Why: 理解"如何做到 HTL 但不过度打扰用户"的设计平衡

2. **[HumanLayer: How to build reliable AI agents](https://www.humanlayer.dev/blog/how-to-build-reliable-ai-agents)** — 关于 Human-in-the-loop 在 Agent 设计中的系统性文章。
   - Why: 把 Day 12 的 HTL 概念放到更完整的 Agent 可靠性框架中

---

## 🤔 Reflection Questions

1. **Comprehension:** HTL（Human-in-the-loop）和 Day 10 的 Guardrails 有什么联系和区别？
   - *Think about: Guardrails 是技术层面的控制，HTL 是人的层面的控制*

2. **Application:** 在你的实际工作中，有没有遇到"HTL 太多导致效率低下"的场景？反过来，有没有"HTL 不够导致出问题"的场景？
   - *Think about: 评估你现在的业务流程，哪些环节的 HTL 设计是过度或不足的*

3. **Connection:** HTL 的设计思路，和传统软件系统的"审批流"有什么相似和不同？
   - *Think about: Agent 的 HTL 和审批流的主要区别在于：Agent 的行为是不确定的，难以预设所有场景*

4. **Critical Thinking:** 如果一个 Agent 有 50% 的操作都需要 HTL，这说明什么问题？——是 Agent 设计有问题，还是任务本身就不适合 Agent 来做？
   - *Think about: HTL 占比过高，意味着 Agent 的自主性价值没有发挥*

---

## ➡️ Next Steps

**Tomorrow:** 多 Agent 协作 — 今天的 HTL 讲的是"人和 Agent 的协作"。明天我们会讨论"Agent 和 Agent 的协作"：当多个 Agent 一起工作，会有什么新的能力和挑战？多 Agent 系统中，如何避免"Agent A 做的事 Agent B 不知道"的协调问题？

**Before moving on, make sure you can：**
- [ ] 解释四种 HTL 触发模式及其适用场景
- [ ] 用"不可逆性 × 影响范围"矩阵判断 HTL 需要
- [ ] 识别 HTL 设计中的常见陷阱

[← Previous: Context Window 管理](./day-11-context-window.md) | [Course Home](../README.md) | [Next: 多 Agent 协作 →](./day-13-multi-agent.md)