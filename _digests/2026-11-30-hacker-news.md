---
section: hacker-news
section_name: Hacker News
date: "2026-11-30 21:00:00 -0800"
title: "HN Daily Top 10 — 2026-11-30"
excerpt: "Anthropic 格密码成果引 CIRG 评估与原始论文同日上榜；Nvdriver 开源 Rust 驱动登顶，Roc 0.1.0 八年磨一剑。"
items:
  - title: "Nvdriver is a clean-room, open-source Rust Linux kernel driver for Nvidia GPUs"
    summary: "QuixiAI 发布的干净室开源 Rust 版 Nvidia GPU Linux 内核驱动，不含 Nvidia 专有代码；目标是给 Linux 上的 Nvidia 显卡提供一个真正开源的内核驱动选择。840 分、418 条评论。"
    stat: "840 分 · 418 评论"
    url: "https://github.com/QuixiAI/nvdriver"
    time: "11-30 04:24"
    link_label: "原文"
  - title: "I built an LLM where Gemini 4 wrote the initial weights as code"
    summary: "作者用 Gemini 4 直接把一个 LLM 的初始权重写成代码，做出一个能跑的模型；实验性质的项目，展示了把权重当作代码生成的另类思路。496 分、165 条评论。"
    stat: "496 分 · 165 评论"
    url: "https://weights-as-code.pages.dev/"
    time: "11-30 05:00"
    link_label: "原文"
  - title: "Roc version 0.1.0, eight years in the making"
    summary: "酝酿八年的函数式语言 Roc 发布 0.1.0；作者 Richard Feldman 长文回顾这八年，语言主打快速、友好、零样板代码。456 分、119 条评论。"
    stat: "456 分 · 119 评论"
    url: "https://rtfeldman.com/roc-0.1.0"
    time: "11-30 04:15"
    link_label: "原文"
  - title: "Initial Assessment of Anthropic's Findings on Lattice Cryptography (CIRG)"
    summary: "密码学事件审查组对 Anthropic 格密码研究成果的初步评估：Anthropic 11 月 16 日分享的成果称，对某些模格问题（包括部分 Ring/Module-LWE）存在量子准多项式时间算法；但未发现对主流格密码的经典攻击改进，也未发现对无结构格的量子攻击改进；评估认为这对无结构格密码是正面证据。424 分、260 条评论。"
    stat: "424 分 · 260 评论"
    url: "https://cirg.org/statements/1/?dedupe"
    time: "11-30 14:55"
    link_label: "原文"
  - title: "We Must Pace the Frontier, Part 2"
    summary: "Anthropic CEO Dario Amodei 续写《为前沿划定节奏》第二篇，提出 AI 立法的原则建议，并列出 Anthropic 已采取的自愿行动；核心是治理节奏要跟上能力增长。417 分、856 条评论。"
    stat: "417 分 · 856 评论"
    url: "https://darioamodei.com/post/we-must-pace-the-frontier-part-2"
    time: "11-30 05:35"
    link_label: "原文"
  - title: "CrowdGPT – A Collaboratively Trained AI"
    summary: "众包训练 AI 的项目：不用数据中心，用全球闲置游戏电脑（RTX 显卡）的算力共同训练一个完全开源、人人所有的模型；客户端支持 Windows、Linux 与 macOS。373 分、143 条评论。"
    stat: "373 分 · 143 评论"
    url: "https://www.crowdgpt.net/"
    time: "11-30 11:48"
    link_label: "原文"
  - title: "Best Buy will officially sell physical media in stores again"
    summary: "Best Buy 将重新在门店销售实体影碟，此前多年逐步撤出；对收藏实体碟的影迷是好消息。287 分、184 条评论。"
    stat: "287 分 · 184 评论"
    url: "https://media4k.pages.dev/best-buy-will-officially-sell-physical-media-in-stores-again/"
    time: "11-30 14:58"
    link_label: "原文"
  - title: "A Visual Guide to Agent Harnesses"
    summary: "可视化讲解 Agent 框架（harness）的工作方式：模型、工具、循环与状态如何组织成能自主执行任务的智能体。218 分、39 条评论。"
    stat: "218 分 · 39 评论"
    url: "https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses"
    time: "11-30 08:45"
    link_label: "原文"
  - title: "Galactic quasi-polynomial quantum algorithms for integral and module lattices [pdf]"
    summary: "Anthropic 正式数学仓库放出的论文：针对整数格与模格的银河准多项式量子算法，即 CIRG 评估所讨论成果的原始论文（与第 4 条同一批成果）。209 分、103 条评论。"
    stat: "209 分 · 103 评论"
    url: "https://github.com/anthropics/formal-math/blob/main/lattices/papers/01-quasi-polynomial-quantum-algorithms.pdf"
    time: "11-30 15:00"
    link_label: "原文"
  - title: "DoorDash reduced LLM search costs by 98% without losing accuracy"
    summary: "DoorDash 分享如何把 LLM 搜索成本降低 98% 且不损失准确率；工程优化案例。194 分、169 条评论。"
    stat: "194 分 · 169 评论"
    url: "https://careersatdoordash.com/blog/how-doordash-reduced-llm-search-costs-by-98-without-losing-accuracy/"
    time: "11-30 10:11"
    link_label: "原文"
---

HN Daily Top 10 — 2026-11-30

来源：Hacker News 官方 API｜抓取时间：2026-11-30 21:00 America/Los_Angeles（取当时排名前 30 条，全部核实、无 deleted/dead，按 score 选 Top 10）

### 1. Nvdriver is a clean-room, open-source Rust Linux kernel driver for Nvidia GPUs

分数 840｜评论 418

QuixiAI 发布的干净室开源 Rust 版 Nvidia GPU Linux 内核驱动，不含 Nvidia 专有代码；目标是给 Linux 上的 Nvidia 显卡提供一个真正开源的内核驱动选择。

[原文](https://github.com/QuixiAI/nvdriver) · [HN 讨论](https://news.ycombinator.com/item?id=50698903)

### 2. I built an LLM where Gemini 4 wrote the initial weights as code

分数 496｜评论 165

作者用 Gemini 4 直接把一个 LLM 的初始权重写成代码，做出一个能跑的模型；实验性质的项目，展示了把权重当作代码生成的另类思路。

[原文](https://weights-as-code.pages.dev/) · [HN 讨论](https://news.ycombinator.com/item?id=50699217)

### 3. Roc version 0.1.0, eight years in the making

分数 456｜评论 119

酝酿八年的函数式语言 Roc 发布 0.1.0；作者 Richard Feldman 长文回顾这八年，语言主打快速、友好、零样板代码。

[原文](https://rtfeldman.com/roc-0.1.0) · [HN 讨论](https://news.ycombinator.com/item?id=50698834)

### 4. Initial Assessment of Anthropic's Findings on Lattice Cryptography (CIRG)

分数 424｜评论 260

密码学事件审查组对 Anthropic 格密码研究成果的初步评估：Anthropic 11 月 16 日分享的成果称，对某些模格问题（包括部分 Ring/Module-LWE）存在量子准多项式时间算法；但未发现对主流格密码的经典攻击改进，也未发现对无结构格的量子攻击改进；评估认为这对无结构格密码是正面证据。

[原文](https://cirg.org/statements/1/?dedupe) · [HN 讨论](https://news.ycombinator.com/item?id=50707834)

### 5. We Must Pace the Frontier, Part 2

分数 417｜评论 856

Anthropic CEO Dario Amodei 续写《为前沿划定节奏》第二篇，提出 AI 立法的原则建议，并列出 Anthropic 已采取的自愿行动；核心是治理节奏要跟上能力增长。

[原文](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) · [HN 讨论](https://news.ycombinator.com/item?id=50699609)

### 6. CrowdGPT – A Collaboratively Trained AI

分数 373｜评论 143

众包训练 AI 的项目：不用数据中心，用全球闲置游戏电脑（RTX 显卡）的算力共同训练一个完全开源、人人所有的模型；客户端支持 Windows、Linux 与 macOS。

[原文](https://www.crowdgpt.net/) · [HN 讨论](https://news.ycombinator.com/item?id=50705136)

### 7. Best Buy will officially sell physical media in stores again

分数 287｜评论 184

Best Buy 将重新在门店销售实体影碟，此前多年逐步撤出；对收藏实体碟的影迷是好消息。

[原文](https://media4k.pages.dev/best-buy-will-officially-sell-physical-media-in-stores-again/) · [HN 讨论](https://news.ycombinator.com/item?id=50707866)

### 8. A Visual Guide to Agent Harnesses

分数 218｜评论 39

可视化讲解 Agent 框架（harness）的工作方式：模型、工具、循环与状态如何组织成能自主执行任务的智能体。

[原文](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses) · [HN 讨论](https://news.ycombinator.com/item?id=50702171)

### 9. Galactic quasi-polynomial quantum algorithms for integral and module lattices [pdf]

分数 209｜评论 103

Anthropic 正式数学仓库放出的论文：针对整数格与模格的银河准多项式量子算法，即 CIRG 评估所讨论成果的原始论文（与第 4 条同一批成果）。

[原文](https://github.com/anthropics/formal-math/blob/main/lattices/papers/01-quasi-polynomial-quantum-algorithms.pdf) · [HN 讨论](https://news.ycombinator.com/item?id=50707904)

### 10. DoorDash reduced LLM search costs by 98% without losing accuracy

分数 194｜评论 169

DoorDash 分享如何把 LLM 搜索成本降低 98% 且不损失准确率；工程优化案例。

[原文](https://careersatdoordash.com/blog/how-doordash-reduced-llm-search-costs-by-98-without-losing-accuracy/) · [HN 讨论](https://news.ycombinator.com/item?id=50703563)

趋势观察：Anthropic 的格密码成果是今日主线——CIRG 的初步评估与原始论文同日上榜，HN 讨论热烈；另一面是开源与去中心化：Nvdriver、Roc、CrowdGPT 都在把过去由大公司垄断的能力交到社区手里。
