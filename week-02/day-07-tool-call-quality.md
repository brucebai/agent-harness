# Day 7: 评测维度二：工具调用质量

[← Previous: 评测维度一：任务完成度](./day-06-task-completion.md) | [Course Home](../README.md) | [Next: 主流 Benchmark 全解析 →](./day-08-benchmarks-deep-dive.md)

---

## 🎯 Learning Objectives

By the end of today, you will be able to：

1. 解释工具调用质量的三个核心指标：Tool Use Rate、Tool Error Rate、Error Recovery Rate
2. 理解"错误传播"（Error Propagation）现象及其对任务完成度的影响
3. 分析一个 Agent 的 Trace 日志，识别工具调用中的常见错误模式
4. 设计针对工具调用质量的评测方案

**Difficulty:** 🟡 Intermediate  
**Estimated Time:** 1-1.5 hours

---

## 📚 Core Concepts

### 为什么工具调用质量很重要？

我们已经知道，工具是 Agent 的"手脚"。如果一个人手脚不听使唤，即使脑子再聪明也做不成事。Agent 同理：

- 即使 LLM 推理能力再强，工具调用出错，任务就会失败
- 即使任务最终"看起来完成了"，过程可能充满了绕路、重试、不必要的调用
- 工具调用的效率直接影响 Agent 的响应速度和成本

工具调用质量差的表现：
- **调用错误工具**：应该用搜索结果，却调用了计算器
- **调用参数错误**：搜索词写错了，导致搜到不相关内容
- **调用时机不对**：过早调用某个工具，或过晚调用
- **重复调用**：同一个工具调用了多次，每次结果都差不多（"鬼打墙"）
- **错误累积**：一个工具调用失败，导致后续所有调用都偏离方向

产品经理需要关注工具调用质量，因为：
1. 它直接影响用户体验（响应速度、错误率）
2. 它影响成本（每次工具调用都消耗 token 和 API 费用）
3. 它是定位问题的依据（当任务失败时，工具调用日志能告诉你问题在哪一步）

> **Key Insight:** 工具调用质量评测，是从"过程"角度评估 Agent 的核心手段。即使最终结果对了，过程可能很低效；即使最终结果错了，过程分析能告诉你"错在哪里"。

### 核心指标一：Tool Use Rate（工具使用率）

Tool Use Rate = Agent 实际调用工具的次数 / 理论最优工具调用次数

这个指标衡量 Agent 是否"恰到好处"地使用工具。

- **过高**：Agent 调用了不必要的工具。比如要查"北京人口"，Agent 先调用搜索工具、然后调用计算器、再调用另一个数据库——其实一个搜索就够了。
- **过低**：Agent 应该调用工具但没有，而是"自己硬想"。比如需要计算"2023 年收入增长率"，Agent 没有调用计算器，而是给了一个估算值——可能出错。
- **最优**：Agent 只调用必要数量的工具，每次都调用对了工具。

实际评测中，Tool Use Rate 通常不是直接算出来的（因为"理论最优次数"难以定义），而是结合以下指标来看：
- **Tool Call Count（工具调用次数）**：完成任务总共调用了多少次工具
- **Unique Tool Types（使用工具种类数）**：调用了多少种不同的工具
- **Redundant Call Rate（重复调用率）**：同样的工具被调用了多次且结果类似的比例

### 核心指标二：Tool Error Rate（工具错误率）

Tool Error Rate = 工具调用出错的次数 / 总工具调用次数

工具调用出错有几种类型：

**1. 工具不存在错误（Tool Not Found）**
Agent 尝试调用一个不存在的工具。可能原因：工具描述不准确，导致 Agent 以为这个工具存在。

**2. 参数错误（Wrong Parameters）**
Agent 调用工具时给了错误的参数。比如搜索工具的 query 参数应该是字符串，但 Agent 给了一个空字符串或格式错误的字符串。

**3. 权限错误（Permission Denied）**
Agent 调用了一个它没有被授权使用的工具。这是 Harness 中间件应该拦截的情况。

**4. 超时/网络错误（Timeout/Network Error）**
工具本身没问题，但调用过程中网络超时或服务不可用。

Tool Error Rate 的评测方法：
1. 在受控环境中模拟各种工具错误
2. 记录 Agent 的反应（是否重试？是否降级？是否报告错误？）
3. 统计不同错误类型的发生频率

### 核心指标三：Error Recovery Rate（错误恢复率）

Error Recovery Rate = Agent 从工具调用错误中成功恢复的次数 / 总错误发生次数

即使工具出错，Agent 也可能通过以下方式恢复：
- 重试（用不同的参数再调用一次）
- 换工具（原来的工具不行，换一个能达到同样目的的工具）
- 降级（高级功能失败，使用简化版本）
- 报告错误（无法恢复，向用户报告并请求帮助）

Error Recovery Rate 衡量 Agent 的"韧性"。一个 Error Recovery Rate 高的 Agent，即使遇到错误也能完成任务；一个 Error Recovery Rate 低的 Agent，可能一个工具出错就整条任务垮掉。

### 错误传播（Error Propagation）现象

工具调用有一个关键特性：**早期错误会传播到后期**。

比如一个任务有三步：
1. 搜索市场数据
2. 分析数据趋势
3. 生成报告

如果第 1 步搜索到了错误的数据，第 2 步的分析就会基于错误数据，第 3 步的报告就会包含错误结论。即使 Agent 在第 2、3 步的"执行"没有出错，最终结果还是错的。

这就是为什么工具调用质量重要：
- 一个工具出错，影响的不只是那一步，而是整个任务链
- 即使最终 Success Rate 还可以，错误传播越少，说明 Agent 越健壮

评测中需要关注：
- 错误发生在任务的哪个阶段？（越早越危险）
- 错误是否被成功恢复？（Recovery Rate）
- 错误传播的范围有多大？（是否只影响了一步，还是整条链都废了）

> **Key Insight:** 好的 Agent 评测不仅看"结果对不对"，还要看"过程中有多少错误、错误是否被恢复"。一个 80% Success Rate + 90% Error Recovery Rate 的 Agent，比 85% Success Rate + 50% Error Recovery Rate 的 Agent 更可靠。

---

## 🔑 Key Terminology

| Term | Definition | Example |
|------|-----------|---------|
| **Tool Use Rate（工具使用率）** | Agent 实际调用工具次数与理论最优的比例 | 不过多不过少，恰到好处 |
| **Tool Error Rate（工具错误率）** | 工具调用出错的次数占总调用次数的比例 | 10 次调用中 1 次出错 → 10% |
| **Error Recovery Rate（错误恢复率）** | Agent 从工具错误中成功恢复的比率 | 5 次错误中 4 次恢复 → 80% |
| **Error Propagation（错误传播）** | 早期工具错误影响后续执行的现象 | 搜索数据错 → 分析错 → 报告错 |
| **Redundant Call（重复调用）** | 同一工具被多次调用且结果类似 | 搜索"北京人口" 3 次，每次结果一样 |
| **Tool Call Trace（工具调用追踪）** | 记录 Agent 每次工具调用的详细日志 | 时间戳、工具名、参数、返回结果 |

---

## 💻 Code Examples

### 工具调用 Trace 日志示例

下面是一个真实 Agent 工具调用 Trace 的简化版本（Day 9 会详细讲 Trace 分析）：

```
任务：帮用户分析特斯拉股票并给出投资建议

=== Loop 3 ===
[12:01:03] Tool Call: search
  Input: {"query": "Tesla stock price today"}
  Output: {"results": [{"title": "Tesla (TSLA) Stock", "price": "$248.50", ...}]}
  
=== Loop 4 ===
[12:01:05] Tool Call: calculator
  Input: {"expression": "248.50 * 100"}
  Output: {"result": 24850}
  
=== Loop 7 ===
[12:01:15] Tool Call: search
  Input: {"query": "Tesla latest news May 2025"}
  Output: {"results": []}  ⚠️ EMPTY RESULT - no relevant news found

=== Loop 8 ===
[12:01:16] Tool Call: search  ⚠️ RETRY
  Input: {"query": "Tesla stock news May 2025"}
  Output: {"results": [{"title": "Tesla Q1 Earnings", "summary": "..."}]}

Analysis:
- Loop 7: 工具调用返回空结果（Tool Error）
- Loop 8: Agent 决定重试，换了 query（Error Recovery）
- Recovery: 成功，第二次调用拿到了结果
- Error Propagation: 第一次失败没有影响后续分析（Agent 用了第二次的结果）
```

---

## ✏️ Hands-On Exercises

### Exercise 1: 工具调用质量分析（⏱️ ~20 min）

**Goal:** 根据给定的简化 Trace 日志，分析工具调用质量

**场景：** 以下是一个"智能行程规划 Agent"的工具调用日志，任务是"帮我规划一个北京 3 天行程"。分析以下问题：
1. 有没有工具调用错误？
2. Agent 是否成功恢复了错误？
3. 有没有重复调用或效率低下的地方？
4. 给这个 Agent 的工具调用质量打分（1-10）

```
简化 Trace：

[1] search_poi: 查询北京景点 → 返回 15 个景点
[2] search_weather: 查询北京3天天气 → 返回"晴/多云/雨"
[3] search_route: 查询故宫到长城路线 → 返回"驾车2小时"
[4] search_poi: 查询北京景点 → 返回 15 个景点 ⚠️ 重复调用，资源和 [1] 一样
[5] search_hotels: 查询故宫附近酒店 → 返回 5 个酒店
[6] create_itinerary: 生成行程 → 返回完整行程
```

**Expected Output:**
```
工具调用质量分析：

错误检测：
- 错误类型：
- 发生位置：

错误恢复：
- 是否恢复：✅ / ❌
- 恢复方式：

效率评估：
- 重复调用：⚠️ 有 / ✅ 无
- 不必要的调用：⚠️ 有 / ✅ 无

质量评分：X / 10
改进建议：
```

---

### Exercise 2: 设计工具调用质量评测方案（⏱️ ~20 min）

**Goal:** 为一个具体的 Agent 场景设计工具调用质量评测方案

**场景：** 你正在评测一个"AI 代码审查 Agent"，它会调用以下工具：
- search_code：搜索代码库中的相关代码
- analyze_syntax：分析代码语法问题
- run_test：运行测试
- suggest_fix：给出修复建议

**任务：**
1. 针对这个 Agent，设计 Tool Error Rate 的评测方法（如何构造错误场景？）
2. 设计 Error Recovery Rate 的评测方法（如何验证 Agent 是否从错误中恢复？）
3. 列出至少 3 个你担心会出现的工具调用问题

**Expected Output:**
```
AI 代码审查 Agent 工具调用质量评测方案：

Tool Error Rate 评测：
- 错误场景构造方法：
- 预期错误类型：
- 统计方式：

Error Recovery Rate 评测：
- 恢复场景构造方法：
- 成功恢复的定义：
- 统计方式：

担心的工具调用问题（至少 3 个）：
1.
2.
3.
```

---

## 📖 Curated Resources

### Must-Read

1. **[Anthropic: Writing effective tools for agents](https://www.anthropic.com/engineering/writing-tools-for-agents)** — 讲解如何设计"不容易出错"的工具，让 Agent 能正确调用。
   - Why: 理解工具设计如何影响工具调用质量，帮你评估"工具设计得好不好"

2. **[Anthropic: Claude Code - tool use patterns](https://docs.anthropic.com/en/docs/claude-code)** — Claude Code 的工具使用模式官方文档，包含大量真实场景的 tool call 分析。
   - Why: 实际了解 Agent 如何调用工具，以及常见的错误模式

---

## 🤔 Reflection Questions

1. **Comprehension:** Tool Error Rate 高但 Error Recovery Rate 也高的 Agent，和 Tool Error Rate 低但 Error Recovery Rate 也低的 Agent，哪一个更可靠？为什么？
   - *Think about: 重要的是"不出错"还是"出错能恢复"？*

2. **Application:** 在你的业务场景中，工具调用质量最可能出问题的环节是什么？（比如：搜索结果不准确？API 超时？权限问题？）
   - *Think about: 你的业务中，工具的稳定性如何？有没有单点故障的风险？*

3. **Connection:** 工具调用质量评测和传统软件的"集成测试"有什么相似和不同？
   - *Think about: 传统软件测试会 mock 外部依赖，Agent 测试是否也需要类似机制？*

4. **Critical Thinking:** 如果一个 Agent 的工具调用次数是"理论最优"的 3 倍，这意味着什么？是 Agent 设计有问题，还是工具设计有问题？
   - *Think about: 工具描述是否清晰？Agent 是否能判断"什么不需要调用"？*

---

## ➡️ Next Steps

**Tomorrow:** 主流 Benchmark 全解析 — 今天学了单一 Agent 的评测维度，明天我们会看整个行业在用什么标准来评测 Agent。你会了解：SWE-bench、WebArena、GAIA、τ-bench 这四个最重要的 Benchmark 是怎么设计的、测什么、适合评估什么场景。

**Before moving on, make sure you can：**
- [ ] 解释 Tool Use Rate、Tool Error Rate、Error Recovery Rate 三个指标
- [ ] 描述错误传播现象及其对任务完成的影响
- [ ] 分析一个简化 Trace 日志，识别工具调用问题

[← Previous: 评测维度一：任务完成度](./day-06-task-completion.md) | [Course Home](../README.md) | [Next: 主流 Benchmark 全解析 →](./day-08-benchmarks-deep-dive.md)