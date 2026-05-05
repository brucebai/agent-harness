# Agent Harness 评测实战课

> 从 0 到 1 理解 AI Agent 的测试、评估与生产环境运行

[![PWA Ready](https://img.shields.io/badge/PWA-Ready-c4825a)](https://dami-gpt.github.io/agent-harness-course/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Days](https://img.shields.io/badge/Course-15_days-blue.svg)](#course-outline)

## About This Course

你是否见过这样的场景：团队上线了一个 AI Agent，花了大价钱，但上线后发现它经常乱调用工具、遇到错误就卡住、换了模型效果就下降——没有人知道为什么，也没有人知道怎么测。

**问题根源：Agent 是一个复杂的系统，而大多数团队只测"它能不能跑"，不测"它跑得好不好"。**

本课程专门解决这个问题。你将系统性地理解什么是 Agent Harness（评测与运行环境框架），掌握评测 Agent 的核心方法论，并能够与工程师一起设计有效的测试方案——即使你完全不懂代码。

**Duration:** 15 days (3 weeks)  
**Daily commitment:** 1-1.5 hours  
**Language:** 中文  
**Level:** 产品经理友好 · 不需要技术背景

## Learning Goals

By the end of this course, you will be able to:

- 理解 AI Agent 与传统聊天机器人的本质区别（Perceive-Decide-Act 循环）
- 掌握 Agent 评测的四大维度：任务完成度、能力、可靠性、安全性
- 读懂 Agent 执行日志（Trace），发现 Agent 的失败模式
- 评估主流 Benchmark 工具（SWE-bench、WebArena、GAIA、τ-bench）的适用场景
- 设计针对自己产品需求的 Agent 评测方案
- 理解 Guardrails、Human-in-the-loop、Context Management 等核心概念
- 判断一个 Agent 项目是"测试充分"还是"仓促上线"

## Course Outline

### Week 1: 入门 — 理解 Agent 思维与核心概念

| Day | Topic | Type |
|-----|-------|------|
| Day 1 | AI Agent 到底是什么？ | 🟢 Foundations |
| Day 2 | Perceive-Decide-Act 循环 | 🟢 Foundations |
| Day 3 | 工具调用（Tool Use）：Agent 的手脚 | 🟢 Foundations |
| Day 4 | 什么是 Harness？—— 让 Agent 可靠地跑 | 🟢 Foundations |
| Day 5 | 第一周复盘 + 小项目 | 🟡 Review |

### Week 2: 进阶 — 掌握评测方法与主流工具

| Day | Topic | Type |
|-----|-------|------|
| Day 6 | 评测维度一：任务完成度（Success Rate / Pass@k） | 🟡 Concepts |
| Day 7 | 评测维度二：工具调用质量（Tool Use Rate / Error Recovery） | 🟡 Concepts |
| Day 8 | 主流 Benchmark 全解析（SWE-bench / WebArena / GAIA / τ-bench） | 🟡 Concepts |
| Day 9 | Trace 日志阅读指南：发现 Agent 的失败模式 | 🔴 Advanced |
| Day 10 | Guardrails 与安全护栏：让 Agent 不做蠢事 | 🔴 Advanced |

### Week 3: 深入 — 设计与落地评测方案

| Day | Topic | Type |
|-----|-------|------|
| Day 11 | Context Window 管理：长期记忆的代价 | 🔴 Advanced |
| Day 12 | Human-in-the-loop：何时让人介入 | 🔴 Advanced |
| Day 13 | 多 Agent 协作：1+1>2 还是越帮越忙？ | 🔴 Advanced |
| Day 14 | 设计你的第一个评测方案 | 🟡 Project |
| Day 15 | 复盘与前瞻：Agent 评测的行业趋势 | 🟡 Review |

## 🚀 Get Started

### 学习在线课程（PWA 可安装）

访问 GitHub Pages 部署的课程网站（支持离线使用）：

```
https://dami-gpt.github.io/agent-harness-course/
```

### 本地学习

```bash
# 1. 克隆课程仓库
git clone https://github.com/dami-gpt/agent-harness-course.git
cd agent-harness-course

# 2. 直接阅读每日学习指南（Markdown 文件）
open week-01/day-01-what-is-agent.md
open week-01/day-02-pda-loop.md
# 依次类推

# 3. 或在浏览器中打开课程网站
open website/index.html
```

### 部署到自己的 GitHub Pages

1. Fork 本仓库到你的 GitHub 账户
2. 进入 **Settings → Pages**
3. Source 选择 **GitHub Actions**
4. 推送到 `main` 分支，自动触发部署（workflow 已配置）
5. 访问 `https://<your-username>.github.io/agent-harness-course/`

### 安装为 PWA（手机/桌面应用）

1. 在 Chrome/Edge 中打开课程网站
2. 点击地址栏的"安装"图标，或页面内的安装提示
3. 安装完成后直接从桌面/主屏幕打开——支持离线使用

## 📦 Repo Structure

```
agent-harness-course/
├── README.md
├── .github/workflows/deploy.yml
├── week-01/
│   ├── day-01-what-is-agent.md
│   ├── day-02-pda-loop.md
│   ├── day-03-tool-use.md
│   ├── day-04-what-is-harness.md
│   ├── day-05-week1-review.md
│   └── quiz-01.json
├── week-02/
│   ├── day-06-task-completion.md
│   ├── day-07-tool-call-quality.md
│   ├── day-08-benchmarks-deep-dive.md
│   ├── day-09-reading-traces.md
│   ├── day-10-guardrails.md
│   └── quiz-02.json
├── week-03/
│   ├── day-11-context-window.md
│   ├── day-12-human-in-loop.md
│   ├── day-13-multi-agent.md
│   ├── day-14-design-eval-plan.md
│   ├── day-15-review-lookahead.md
│   └── quiz-03.json
├── flashcards/
│   └── flashcards.json
├── diagrams/
│   └── pda-loop.excalidraw
└── website/
    ├── index.html
    ├── styles.css
    ├── main.js
    ├── manifest.json
    ├── sw.js
    ├── offline.html
    ├── data/
    ├── modules/
    ├── diagrams/
    └── icons/
```

## Resources

### 必读文章

1. **[Anthropic: Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)** — Claude 官方出品，讲解 Agent 设计的核心原则
2. **[LangChain: The Anatomy of an Agent Harness](https://blog.langchain.com/the-anatomy-of-an-agent-harness/)** — Harness 的系统性拆解
3. **[Redis: AI Agent Benchmarks](https://redis.io/blog/ai-agent-benchmarks/)** — 主流 Benchmark 深度解析

### 视频资源

- **[OpenAI: Harness Engineering](https://openai.com/index/harness-engineering/)** — Codex 在生产环境中的 Harness 设计实践

## License

MIT — See [LICENSE](./LICENSE).