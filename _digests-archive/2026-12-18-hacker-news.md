---
section: hacker-news
section_name: Hacker News
date: "2026-12-18 20:59:22 -0800"
title: "HN Daily Top 10 — 2026-12-18"
excerpt: "Anna's Archive torrent 抢救仪表盘居首，Gemini Helium 与 Anthropic Rattle 随后；AI benchmark 审计、GPT-Live-1.2、CockroachDB 闭源同日上榜。"
items:
  - title: "Anna's Archive Torrent Swarm Triage"
    summary: "ATor 是 Anna's Archive torrent swarm 的实时健康仪表盘，把 torrent 分为 dead、critical、endangered、healthy，并可按可用磁盘空间挑最危急的种子复制 magnet 链接做种；本次文本抓取时数据仍在加载，未读到具体数量。 976 分、290 条评论。"
    stat: "976 分 · 290 评论"
    url: "https://project-elyx.github.io/ATor/"
    time: "12-18 10:06"
    link_label: "原文"
  - title: "Gemini Helium"
    summary: "Google 发布 Gemini Helium，主打高量工作负载、并行 subagents 与速度成本：官方称默认 thinking 下匹配 Hydrogen 最高智能分且输出 token 少 40% 以上，定价 $1.50/$7.50 每百万输入/输出 token、100 万 token 上下文，已在 Gemini API 等渠道推出。 643 分、531 条评论。"
    stat: "643 分 · 531 评论"
    url: "https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/"
    time: "12-18 08:33"
    link_label: "原文"
  - title: "Anthropic's Rattle Language"
    summary: "Anthropic 公开 research preview 语言 Rattle：Rust-like、dependently-typed，目标是端到端形式验证、快编译与经验证的 O3 backend，附 AnTT 证明助手和 x86 形式模型；README 明确警告未经安全审计、已知有洞、不要用于生产。 609 分、370 条评论。"
    stat: "609 分 · 370 评论"
    url: "https://github.com/anthropics/rattle"
    time: "12-18 08:15"
    link_label: "原文"
  - title: "Lies, damned lies, and AI benchmarks"
    summary: "作者审计公开 AI benchmarks，指出 grader 错误、不可能任务、答案键错误、重复文档与激励扭曲等问题，认为公开分数只适合粗筛模型，产品决策应读 traces 并靠自己的 evals。 512 分、179 条评论。"
    stat: "512 分 · 179 评论"
    url: "https://hamel.dev/blog/posts/benchmarks/"
    time: "12-18 00:44"
    link_label: "原文"
  - title: "GPT‑Live‑1.2 with full-duplex video"
    summary: "OpenAI 发布 GPT-Live-1.2，全双工视频让 ChatGPT 能同时听、说、看，支持实时摄像头指导、文字翻译与手机屏幕共享；已成 Plus/Pro/Business/Enterprise 默认语音模型，API 同步开放。 420 分、191 条评论。"
    stat: "420 分 · 191 评论"
    url: "https://openai.com/index/introducing-gpt-live-1-2/"
    time: "12-18 08:04"
    link_label: "原文"
  - title: "Muse Glimmer 1.5"
    summary: "HN 帖子链接 Meta 的 Muse Glimmer 模型页，正文另附 Hugging Face 的 Muse-Glimmer-1.5-30B；原文本次未能打开核实，因此只记录标题、链接与讨论，不推断规格或性能。 411 分、129 条评论。"
    stat: "411 分 · 129 评论"
    url: "https://dev.meta.ai/models/muse-glimmer"
    time: "12-18 13:24"
    link_label: "原文"
  - title: "British tax agency was hacked and never told 8.5M people their data was stolen"
    summary: "标题称英国税务机构被黑、850 万人的数据被盗却从未被告知；The Record 原文本次未能打开核实细节，因此只按 HN 标题记录，不转述未读到的内容。 410 分、78 条评论。"
    stat: "410 分 · 78 评论"
    url: "https://therecord.media/british-tax-agency-hacked-and-never-told-victims"
    time: "12-18 10:20"
    link_label: "原文"
  - title: "Three bugs in Anthropic's verified Rattle parser"
    summary: "作者在 Rattle 已验证 parser 中找到三处语法误拒：hint 后的字符字面量、名为 spec 的 supertrait、bounds 后的 target clause；结论是证明只保证 parser 符合 specification，不能保证 specification 符合作者本意。 379 分、90 条评论。"
    stat: "379 分 · 90 评论"
    url: "https://modulovalue.com/blog/bugs-in-a-verified-parser/"
    time: "12-18 15:17"
    link_label: "原文"
  - title: "GTA VI Now Playable at 30 FPS on Linux"
    summary: "HN 标题称 GTA VI 已可在 Linux 上 30 FPS 游玩，但本次抓到的 PortWatch VI 页面文本写的是 Not yet、整体进度 0%（动态数据未加载），两者矛盾，未能核实标题说法。 300 分、281 条评论。"
    stat: "300 分 · 281 评论"
    url: "https://portwatch-vi.xyz/"
    time: "12-18 13:47"
    link_label: "原文"
  - title: "New versions of CockroachDB are going to be closed source"
    summary: "Cockroach Labs 宣布 CockroachDB 与 Pebble 新版本转私有开发、不再公开源码，理由是 AI 让漏洞发现与功能复制更快；许可证不变，现有公开仓库保留为历史快照、不再更新。 272 分、180 条评论。"
    stat: "272 分 · 180 评论"
    url: "https://www.cockroachlabs.com/blog/source-code-protection/"
    time: "12-18 12:50"
    link_label: "原文"
---

HN Daily Top 10 — 2026-12-18

来源：Hacker News 官方 API｜抓取时间：2026-12-18 20:59 America/Los_Angeles（取当时排名前 30 条，排除 deleted/dead 后按 score 选 Top 10）

### 1. Anna's Archive Torrent Swarm Triage

分数 976｜评论 290

ATor 是 Anna's Archive torrent swarm 的实时健康仪表盘，把 torrent 分为 dead、critical、endangered、healthy，并可按可用磁盘空间挑最危急的种子复制 magnet 链接做种；本次文本抓取时数据仍在加载，未读到具体数量。

[原文](https://project-elyx.github.io/ATor/) · [HN 讨论](https://news.ycombinator.com/item?id=50955002)

### 2. Gemini Helium

分数 643｜评论 531

Google 发布 Gemini Helium，主打高量工作负载、并行 subagents 与速度成本：官方称默认 thinking 下匹配 Hydrogen 最高智能分且输出 token 少 40% 以上，定价 $1.50/$7.50 每百万输入/输出 token、100 万 token 上下文，已在 Gemini API 等渠道推出。

[原文](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) · [HN 讨论](https://news.ycombinator.com/item?id=50953587)

### 3. Anthropic's Rattle Language

分数 609｜评论 370

Anthropic 公开 research preview 语言 Rattle：Rust-like、dependently-typed，目标是端到端形式验证、快编译与经验证的 O3 backend，附 AnTT 证明助手和 x86 形式模型；README 明确警告未经安全审计、已知有洞、不要用于生产。

[原文](https://github.com/anthropics/rattle) · [HN 讨论](https://news.ycombinator.com/item?id=50953345)

### 4. Lies, damned lies, and AI benchmarks

分数 512｜评论 179

作者审计公开 AI benchmarks，指出 grader 错误、不可能任务、答案键错误、重复文档与激励扭曲等问题，认为公开分数只适合粗筛模型，产品决策应读 traces 并靠自己的 evals。

[原文](https://hamel.dev/blog/posts/benchmarks/) · [HN 讨论](https://news.ycombinator.com/item?id=50948647)

### 5. GPT‑Live‑1.2 with full-duplex video

分数 420｜评论 191

OpenAI 发布 GPT-Live-1.2，全双工视频让 ChatGPT 能同时听、说、看，支持实时摄像头指导、文字翻译与手机屏幕共享；已成 Plus/Pro/Business/Enterprise 默认语音模型，API 同步开放。

[原文](https://openai.com/index/introducing-gpt-live-1-2/) · [HN 讨论](https://news.ycombinator.com/item?id=50953208)

### 6. Muse Glimmer 1.5

分数 411｜评论 129

HN 帖子链接 Meta 的 Muse Glimmer 模型页，正文另附 Hugging Face 的 Muse-Glimmer-1.5-30B；原文本次未能打开核实，因此只记录标题、链接与讨论，不推断规格或性能。

[原文](https://dev.meta.ai/models/muse-glimmer) · [HN 讨论](https://news.ycombinator.com/item?id=50957517)

### 7. British tax agency was hacked and never told 8.5M people their data was stolen

分数 410｜评论 78

标题称英国税务机构被黑、850 万人的数据被盗却从未被告知；The Record 原文本次未能打开核实细节，因此只按 HN 标题记录，不转述未读到的内容。

[原文](https://therecord.media/british-tax-agency-hacked-and-never-told-victims) · [HN 讨论](https://news.ycombinator.com/item?id=50955223)

### 8. Three bugs in Anthropic's verified Rattle parser

分数 379｜评论 90

作者在 Rattle 已验证 parser 中找到三处语法误拒：hint 后的字符字面量、名为 spec 的 supertrait、bounds 后的 target clause；结论是证明只保证 parser 符合 specification，不能保证 specification 符合作者本意。

[原文](https://modulovalue.com/blog/bugs-in-a-verified-parser/) · [HN 讨论](https://news.ycombinator.com/item?id=50958822)

### 9. GTA VI Now Playable at 30 FPS on Linux

分数 300｜评论 281

HN 标题称 GTA VI 已可在 Linux 上 30 FPS 游玩，但本次抓到的 PortWatch VI 页面文本写的是 Not yet、整体进度 0%（动态数据未加载），两者矛盾，未能核实标题说法。

[原文](https://portwatch-vi.xyz/) · [HN 讨论](https://news.ycombinator.com/item?id=50957790)

### 10. New versions of CockroachDB are going to be closed source

分数 272｜评论 180

Cockroach Labs 宣布 CockroachDB 与 Pebble 新版本转私有开发、不再公开源码，理由是 AI 让漏洞发现与功能复制更快；许可证不变，现有公开仓库保留为历史快照、不再更新。

[原文](https://www.cockroachlabs.com/blog/source-code-protection/) · [HN 讨论](https://news.ycombinator.com/item?id=50957123)

趋势观察：今天 AI 既在加速（Gemini Helium、GPT-Live-1.2、Muse Glimmer 1.5），也在被质疑与设防——benchmark 审计、Rattle 形式验证及其 parser bugs、CockroachDB 因 AI 风险闭源，同日上榜。
