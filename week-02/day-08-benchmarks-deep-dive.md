# Day 8: 主流 Benchmark 全解析

[← Previous: 评测维度二：工具调用质量](./day-07-tool-call-quality.md) | [Course Home](../README.md) | [Next: Trace 日志阅读指南 →](./day-09-reading-traces.md)

---

## 🎯 Learning Objectives

By the end of today, you will be able to：

1. 理解什么是 Benchmark，以及为什么它对 Agent 评测很重要
2. 深入理解四个主流 Benchmark：SWE-bench、WebArena、GAIA、τ-bench 的设计逻辑和适用场景
3. 知道在什么场景下应该使用哪个 Benchmark（或者不使用）
4. 识别 Benchmark 评测的局限性，避免被分数"忽悠"

**Difficulty:** 🟡 Intermediate  
**Estimated Time:** 1.5 hours

---

## 📚 Core Concepts

### 什么是 Benchmark？为什么需要它？

Benchmark（基准测试）是标准化的评测任务集合，用来衡量 AI 系统在特定任务上的表现。

类比理解：如果你要比较不同品牌手机的拍照效果，你不能只拍一张照片就下结论——你需要同一个场景、同一光线条件下、用不同手机拍，然后对比质量。Benchmark 就是这个"同一场景"。

对于 Agent 评测，Benchmark 的价值在于：
- **可比性**：大家用同一个标准，才能比较不同 Agent 的优劣
- **可重复性**：Benchmark 是固定的，测出来的分数可以复现
- **排除主观**：有标准答案，避免"我觉得好/不好"的主观偏差

但 Benchmark 也有局限：
- **无法覆盖所有场景**：Benchmark 再多，也只是现实世界的一个子集
- **分数高不等于产品好**：Benchmark 测的是特定能力，不代表在实际业务中的表现
- **可以过拟合**：团队可能针对 Benchmark 优化（刷分），而忽视了真实能力的提升

> **Key Insight:** Benchmark 是参考，不是真理。用 Benchmark 评估 Agent，但不要让 Benchmark 成为你的"天花板"。

### Benchmark 1：SWE-bench（软件工程任务）

**SWE-bench** 是目前最权威的代码类 Agent Benchmark，测试 Agent 解决真实 GitHub Issue 的能力。

**设计逻辑：**
- 从 GitHub 真实项目中收集软件开发问题（Issue）
- 每个 Issue 都有问题描述（用户描述的需求）和ground truth（正确答案是一个代码修复）
- Agent 需要理解问题、分析代码库、写出正确的修复

**评测指标：**
- **Verified Pass Rate**：在人工验证过的"高质量 Issue 集"上的通过率
- **Live Pass Rate**：在所有 Issue（包括更难的新增 Issue）上的通过率
- 当前最强的 Agent 在 Verified 集上约 50-60%，在 Live 集上约 19%

**适用场景：**
- 评测代码生成、代码修复类 Agent
- 比较不同模型在编程任务上的能力
- 不适合：非代码任务、纯对话类任务

**局限性：**
- 只测代码生成，不测其他维度（安全性、用户体验等）
- 高分不代表代码质量好（可能通过了测试但代码风格很差）

### Benchmark 2：WebArena（网页操作任务）

**WebArena** 测试 Agent 在真实网页环境中完成任务的能力。

**设计逻辑：**
- 构建了多个真实网站（电商、论坛、日历、地图等）
- Agent 需要像人一样操作浏览器：点击、填表、搜索、导航
- 每个任务有明确的目标和评判标准（比如"成功订到机票"）

**评测指标：**
- **Task Success Rate**：Agent 完成任务的比例
- 当前最强 Agent 的成功率约 40-50%（说明网页操作对 Agent 仍然很难）

**适用场景：**
- 评测网页自动化、浏览器操控类 Agent
- 测试 Agent 在复杂 UI 中的导航和操作能力

**局限性：**
- 网站结构固定，无法泛化到新网站
- 操作类任务的多样性受限

### Benchmark 3：GAIA（通用助手评测）

**GAIA（General AI Assistants）** 测试 Agent 作为"通用 AI 助手"的综合能力。

**设计逻辑：**
- 设计了三个难度等级的问题（Level 1/2/3）
- 涵盖需要搜索、推理、多步骤的复杂问题
- 每个问题有明确的、可以在公开资料中验证的答案

**评测指标：**
- **Accuracy**：答对的比例
- Level 1 较简单，Level 3 需要多工具协作和深度推理
- 当前最强 Agent 在 Level 3 上的准确率约 40-50%

**适用场景：**
- 评测通用助手能力（不像特定垂直场景的限制）
- 综合测试 Agent 的推理、搜索、多步执行能力

**局限性：**
- "有明确答案"本身限制了问题的范围（现实任务往往没有唯一正确答案）
- 评测的是"回答问题"能力，不是"完成任务"能力

### Benchmark 4：τ-bench（客户服务任务）

**τ-bench（tau-bench）** 测试 Agent 在客户服务场景中的表现。

**设计逻辑：**
- 模拟真实的客户服务对话（航空客服、酒店客服）
- Agent 需要理解用户需求、查询信息、执行操作（如改签/退款）
- 评测时模拟"用户"角色，可以多轮对话

**评测指标：**
- **Trial Reliability**：在多轮对话中成功完成任务的概率
- **Success Rate**：单轮任务完成率

**适用场景：**
- 评测客服类 Agent
- 测试 Agent 在"工具-用户交互"场景中的表现

**局限性：**
- 场景单一（客服），不适用于其他领域
- 模拟用户和真实用户的行为可能有差异

### 四大 Benchmark 对比

| Benchmark | 核心场景 | 关键指标 | 主要局限 |
|-----------|---------|---------|---------|
| **SWE-bench** | 代码修复 | Pass Rate | 只测代码，无通用性 |
| **WebArena** | 网页操作 | Task Success | 场景固定，泛化难 |
| **GAIA** | 通用问答 | Accuracy | 有标准答案限制 |
| **τ-bench** | 客服对话 | Trial Reliability | 场景单一 |

> **Key Insight:** 没有完美的 Benchmark。每个 Benchmark 都测特定维度，你选择的 Benchmark 决定了你能评估什么。建议根据你的实际业务场景，选择最接近的 Benchmark，而不是盲目追随流行分数。

---

## 🔑 Key Terminology

| Term | Definition | Example |
|------|-----------|---------|
| **Benchmark（基准测试）** | 标准化的任务集和评测方法，用于比较不同 AI 系统的能力 | SWE-bench、WebArena |
| **Ground Truth（标准答案）** | Benchmark 中用来判断正确答案的标准 | GitHub Issue 的正确代码修复 |
| **Pass Rate（通过率）** | Agent 在 Benchmark 上成功完成任务的比例 | 50% Pass Rate = 一半任务完成 |
| **Verified vs Live** | SWE-bench 的两个评测集，Verified 是人工筛选的高质量子集 | Verified 更简单，Live 更难 |
| **Level 1/2/3** | GAIA 的难度分级，Level 3 需要复杂多步推理 | Level 3 通常需要多工具协作 |
| **Trial Reliability** | τ-bench 的指标，测试多轮对话中的任务完成率 | 模拟用户多轮交互 |

---

## 💻 Code Examples

### Benchmark 分数的正确理解方式

假设你看到两个 Agent 的评测分数：

```
Agent A:
- SWE-bench: 52% (Verified)
- GAIA Level 3: 48%
- WebArena: 42%

Agent B:
- SWE-bench: 49% (Verified)
- GAIA Level 3: 55%
- WebArena: 38%
```

**错误的解读：** Agent A 比 Agent B 好（因为 SWE-bench 更高）

**正确的解读：**
- Agent A 在代码类任务上更强
- Agent B 在通用问答和多步推理上更强
- WebArena 两者都不高，说明网页操作对两者都是挑战
- 具体选哪个，取决于你的业务场景

---

## ✏️ Hands-On Exercises

### Exercise 1: 为你的业务场景选择 Benchmark（⏱️ ~15 min）

**Goal:** 根据实际业务场景，选择合适的 Benchmark

**任务：** 假设你要评测三类 Agent，请判断每个场景最合适的 Benchmark：
1. 你的产品是"AI 代码审查助手"
2. 你的产品是"网页内容抓取和整理工具"
3. 你的产品是"企业内部智能问答机器人"（类似 ChatBot 但更复杂）

**Expected Output:**
```
Benchmark 选择分析：

场景 1（AI 代码审查）：
- 推荐 Benchmark：
- 理由：
- 需要额外补充的评测维度：

场景 2（网页内容抓取）：
- 推荐 Benchmark：
- 理由：
- 需要额外补充的评测维度：

场景 3（企业智能问答）：
- 推荐 Benchmark：
- 理由：
- 需要额外补充的评测维度：
```

---

### Exercise 2: 分析 Benchmark 局限性（⏱️ ~20 min）

**Goal:** 理解为什么"Benchmark 分数高"不等于"产品好"

**Instructions:**
选择一个你熟悉的 AI 产品（如 ChatGPT、Claude、Copilot 等），思考以下问题：
1. 这个产品主要在哪些 Benchmark 上得分高？
2. 它的 Benchmark 分数能代表你在实际使用中的体验吗？
3. 你在实际使用中遇到过什么问题，而这些在 Benchmark 评测中没有测到？

**Expected Output:**
```
AI 产品Benchmark局限性分析：

产品名称：
Benchmark 分数高的地方：
Benchmark 分数无法体现的实际体验问题：
- 问题 1：未被 Benchmark 覆盖的原因
- 问题 2：...

你的结论：
```

---

## 📖 Curated Resources

### Must-Read

1. **[SWE-bench Official](https://www.swebench.com/)** — 官方网站，包含评测方法、Leaderboard 和论文。
   - Why: 理解代码类 Agent 评测的"黄金标准"

2. **[GAIA Paper (arXiv)](https://arxiv.org/abs/2311.12983)** — GAIA 论文，详细解释了通用助手评测的设计。
   - Why: 理解"有标准答案"的评测框架的优缺点

3. **[Redis: AI Agent Benchmarks](https://redis.io/blog/ai-agent-benchmarks/)** — 我们之前学过，但 Day 8 的内容值得再看一遍，这次结合 Benchmark 背景理解。
   - Why: 把今天学的四大 Benchmark 放到完整的评测维度框架中

---

## 🤔 Reflection Questions

1. **Comprehension:** 如果一个 Agent 在 SWE-bench 上拿了 70% 的分数，这说明什么？它能完成所有代码任务吗？还有什么它可能做不到？
   - *Think about: Benchmark 是子集，不可能覆盖所有场景*

2. **Application:** 你的团队如果要评测自己开发的 Agent，应该用什么策略？是用现有的 Benchmark，还是自己造 Benchmark？
   - *Think about: 现有 Benchmark 适合通用比较，自己造 Benchmark 适合垂直场景*

3. **Connection:** Benchmark 评测和 PM 平时做的"用户测试"有什么相似和不同？
   - *Think about: Benchmark 是标准化的，用户测试可能更灵活但也更主观*

4. **Critical Thinking:** 有些团队会专门针对 Benchmark"刷分"——优化模型让它在特定 Benchmark 上拿高分，但在实际使用中体验一般。这种现象说明什么？应该如何避免？
   - *Think about: 评测目标和实际目标的偏差，可能是组织激励问题，不只是技术问题*

---

## ➡️ Next Steps

**Tomorrow:** Trace 日志阅读指南 — 今天学了 Benchmark，但实际工作中你更需要掌握的技能是"读 Trace"。Benchmark 是标准化的测试，但 Trace 分析能帮你诊断具体问题。明天我们会学习：什么是 Trace、怎么看懂一个 Agent 的 Trace 日志、如何从 Trace 中发现失败模式。

**Before moving on, make sure you can：**
- [ ] 描述四个主流 Benchmark 的设计逻辑和适用场景
- [ ] 根据业务场景选择合适的 Benchmark
- [ ] 解释 Benchmark 分数的局限性

[← Previous: 评测维度二：工具调用质量](./day-07-tool-call-quality.md) | [Course Home](../README.md) | [Next: Trace 日志阅读指南 →](./day-09-reading-traces.md)