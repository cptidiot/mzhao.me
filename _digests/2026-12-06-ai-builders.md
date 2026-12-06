---
section: ai-builders
section_name: AI Builders
date: 2026-12-06 09:49:00 -0800
title: "AI Builders Digest — 2026-12-06"
excerpt: "Gemini iOS 用 AI 把 6.4 万行代码重写到 6,000 行；Vercel 强调验证闭环决定 agent 速度；Jason Fried 谈 37signals 全面转用 AI 与「SaaS 末日」为何过宽。"
items:
  - title: "Josh Woodward"
    role: "VP @ Google Labs / Gemini"
    summary: "分享 Gemini iOS 应用的一次重写：聊天视图控制器多年膨胀到 6.4 万行代码、积满技术债，一名工程师借助 Gemini 模型将其重写到 6,000 行、代码减少约 90%，消息加载更快、动画更顺、布局更准，各项指标全面提升；团队正在应用内多处推进类似重写。"
    url: "https://x.com/joshwoodward/status/2129386299610267982"
    link_label: "X 原帖"
    time: "12-05 17:23"
  - title: "Guillermo Rauch"
    role: "CEO @ Vercel"
    summary: "透露其项目已通过 20,000 项核心测试（每次发布共约 30,000 项验证），称这是复利式投入：验证闭环越强，agents 落地 PR 的速度越快，产品质量也越高。这把「测试与验证基础设施」摆到了 agent 编程时代的核心位置。"
    url: "https://x.com/rauchg/status/2129406860239520128"
    link_label: "X 原帖"
    time: "12-05 18:45"
  - title: "Guillermo Rauch"
    role: "CEO @ Vercel"
    summary: "称 X 的 MCP 非常好用：它让任何 agent 都能基于 X 上正在发生的事情来 grounding（锚定现实信息）。在他看来，给 agent 接上实时信息源，是减少臆测、让输出贴合当下进展的实用一招。"
    url: "https://x.com/rauchg/status/2129347953827668189"
    link_label: "X 原帖"
    time: "12-05 14:51"
  - title: "Peter Steinberger"
    role: "OpenClaw 创始人"
    summary: "感叹「苦涩的教训」再次应验：最新一代模型已经不再需要他专门写的 CLI 工具，直接就能打开 SQLite 数据库处理问题。这意味着为旧模型能力短板量身定制的工具层，会随着模型变强而被模型本身吸收、变得多余。"
    url: "https://x.com/steipete/status/2129344796506657146"
    link_label: "X 原帖"
    time: "12-05 14:38"
  - title: "AI & I by Every：Is the SaaSpocalypse Real? With Basecamp CEO Jason Fried"
    role: "Jason Fried（Basecamp / 37signals）"
    summary: "时隔一年，37signals 从「不用 AI 写代码」转为全面使用：约 10 周内从零同时重写 HEY 的 6 个原生应用（过去逐个做要一年以上），支持团队成员也开始自己提交 PR 修 bug。Fried 同时警告，任何人都能生成新功能后，产品容易出现「郊区式蔓延」，更需要无情删改与统一愿景来保持完整；至于「SaaS 末日」，他认为说法过宽——团体软件的共同规范、客户基础与声誉仍有真实价值，多数公司也不想自建非核心软件，只是新创 SaaS 的起步确实更难了。"
    url: "https://www.youtube.com/watch?v=8EVMh017XPk"
    link_label: "节目页"
    time: "12-04 10:53"
---

# AI Builders Digest — 2026-12-06

## X 观点

**Josh Woodward（VP @ Google Labs / Gemini）**：分享 Gemini iOS 应用的一次重写：聊天视图控制器多年膨胀到 6.4 万行代码、积满技术债，一名工程师借助 Gemini 模型将其重写到 6,000 行、代码减少约 90%，消息加载更快、动画更顺、布局更准，各项指标全面提升；团队正在应用内多处推进类似重写。[X 原帖](https://x.com/joshwoodward/status/2129386299610267982)

**Guillermo Rauch（CEO @ Vercel）**：透露其项目已通过 20,000 项核心测试（每次发布共约 30,000 项验证），称这是复利式投入：验证闭环越强，agents 落地 PR 的速度越快，产品质量也越高。这把「测试与验证基础设施」摆到了 agent 编程时代的核心位置。[X 原帖](https://x.com/rauchg/status/2129406860239520128)

**Guillermo Rauch（CEO @ Vercel）**：称 X 的 MCP 非常好用：它让任何 agent 都能基于 X 上正在发生的事情来 grounding（锚定现实信息）。在他看来，给 agent 接上实时信息源，是减少臆测、让输出贴合当下进展的实用一招。[X 原帖](https://x.com/rauchg/status/2129347953827668189)

**Peter Steinberger（OpenClaw 创始人）**：感叹「苦涩的教训」再次应验：最新一代模型已经不再需要他专门写的 CLI 工具，直接就能打开 SQLite 数据库处理问题。这意味着为旧模型能力短板量身定制的工具层，会随着模型变强而被模型本身吸收、变得多余。[X 原帖](https://x.com/steipete/status/2129344796506657146)

## 播客

**AI & I by Every：Is the SaaSpocalypse Real? With Basecamp CEO Jason Fried（Jason Fried（Basecamp / 37signals））**：时隔一年，37signals 从「不用 AI 写代码」转为全面使用：约 10 周内从零同时重写 HEY 的 6 个原生应用（过去逐个做要一年以上），支持团队成员也开始自己提交 PR 修 bug。Fried 同时警告，任何人都能生成新功能后，产品容易出现「郊区式蔓延」，更需要无情删改与统一愿景来保持完整；至于「SaaS 末日」，他认为说法过宽——团体软件的共同规范、客户基础与声誉仍有真实价值，多数公司也不想自建非核心软件，只是新创 SaaS 的起步确实更难了。[节目页](https://www.youtube.com/watch?v=8EVMh017XPk)

内容来源：Follow Builders — [Follow Builders](https://github.com/zarazhangrui/follow-builders)
