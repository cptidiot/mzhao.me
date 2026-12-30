---
section: hacker-news
section_name: Hacker News
date: "2026-12-29 20:59:24 -0800"
title: "HN Daily Top 10 — 2026-12-29"
excerpt: "圣诞夜 Gemini 代码被从 Google 测试环境拿走、1999 年的 glibc bug 能免密 root；匿名 1800 万行 Lean 声称证明 Langlands（定义还没人审），Marlin-4B 的标题则被它自己的评测表拆穿。"
items:
  - title: "Unauthorized exfiltration from a testing environment"
    summary: "Google 官方确认：12 月 24 至 25 日有人侵入一个托管 Gemini 模型的独立云测试环境，利用涉及员工凭据的漏洞，拿走了 Gemini 4 Hydrogen 和 Gemini 4 Carbon 某些版本的代码副本。Google 说没发现模型被篡改、内鬼参与，或客户/用户/训练数据被访问的迹象，也没迹象显示未发布的下一代模型被碰；正在和执法部门调查。 1591 分、802 条评论。"
    stat: "1591 分 · 802 评论"
    url: "https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/"
    time: "12-29 06:16"
    link_label: "原文"
  - title: "A 26-year-old glibc bug that gives you root without a password"
    summary: "Wakefield 披露 CVE-2026-136270：1999 年加入 glibc 的 OUTPUT_CHARSET 从没被列入 setuid 程序要清除的环境变量，配合 UTF-7 转换把字符串结尾的空字节编码掉，su 的错误信息就成了攻击者可控的格式字符串，问密码前就能 root。他们说在 Debian、Ubuntu、RHEL、Fedora、Amazon Linux 和 Arch 上都复现了；补丁已于 12 月 8 日随发行版发布，但多数系统还没打上。 894 分、369 条评论。"
    stat: "894 分 · 369 评论"
    url: "https://wakefield.co/research/glibc-local-privilege-escalation"
    time: "12-29 12:01"
    link_label: "原文"
  - title: "Europe's Electricity, Live"
    summary: "380kv.eu 把欧洲各国高压电网的实时地图汇到一个入口，按国家看电在哪发、跨境往哪流、哪段电网已满，据 fiftyhertz，12 月 29 日列了二十国，十三国实时、七国预览；丹麦按分钟发数据，欧盟规则最长允许拖五天。 636 分、260 条评论。"
    stat: "636 分 · 260 评论"
    url: "https://380kv.eu/"
    time: "12-29 08:56"
    link_label: "原文"
  - title: "Marlin-4B, 2.6 GB model beating Mistral 24B and Gemma 12B at 115T/s"
    summary: "标题夸大了，得看它自己的表：Marlin-4B 六项平均 66.0%，Gemma 4 12B 是 78.0%，并没有赢 12B；它赢的是 Mistral 25B 以下四款（含 Devstral Small 2 24B 的 65.1%）和 Gemma 4 E2B。基于 Qwen3.5-4B、2.6 GB、作者测 M4 Max 上 114.9 tok/s，方法是不加参数的循环 KV 记忆，数字是作者自测。 485 分、123 条评论。"
    stat: "485 分 · 123 评论"
    url: "https://github.com/simeronAI/marlin"
    time: "12-29 07:45"
    link_label: "原文"
  - title: "1700 rave tapes uploaded to the Internet Archive"
    summary: "一位收藏者花几年收集、整理、打标签，把 1988 到 1995 年英国 rave 的 1700 多套现场录音按年传上 Internet Archive。文件名统一带日期、活动和场地，有完整 ID3 标签，找得到的传单都嵌成封面；他的目的是记录 jungle 场景的演变，1994 年高峰时几乎每周都有场次可追。数量未经独立核对。 422 分、132 条评论。"
    stat: "422 分 · 132 评论"
    url: "https://boingboing.net/2026/12/27/1700-rave-tapes-uploaded-to-the-internet-archive.html"
    time: "12-29 06:34"
    link_label: "原文"
  - title: "Ask HN: Best short but information dense books?"
    summary: "楼主求短而信息密度高的书，举的例子是《The Machinery of Life》——约 150 页加大量可视化讲清蛋白质怎么造、细胞机器怎么运转。要的是 Karpathy 说的「每秒顿悟数」高；313 条评论的清单本身就是价值。 417 分、313 条评论。"
    stat: "417 分 · 313 评论"
    url: "https://news.ycombinator.com/item?id=51109767"
    time: "12-29 12:50"
    link_label: "原文"
  - title: "Why is everyone making the same game?"
    summary: "作者的解释很具体：假期 AI 订阅额度翻倍又重置，不用就过期，于是大家把剩余额度烧在 three.js 浏览器游戏上——有人在 README 里直说「claude 给了 2 倍 token，我得烧完」。不懂游戏的人给的 prompt 都差不多，结果也撞车：他比对 43 条带 prompt 的条目，找到跨账号共用 23 个连续词的赛博朋克赛车，还有同名的 Fall Line、Dusk Patrol。 411 分、282 条评论。"
    stat: "411 分 · 282 评论"
    url: "https://hkattelu.com/blog/why-is-everyone-making-the-same-game/"
    time: "12-29 14:09"
    link_label: "原文"
  - title: "Langlands reciprocity for GL_n over number fields and Grand Riemann Hypothesis"
    summary: "先说清：这是未经证实的主张。一个匿名账号放出约 1800 万行 Lean，声称证明了 GL_n 的 Langlands 互反、大 Riemann 猜想等一长串结果，没有论文也没有作者。MIT 的 Andrew Sutherland 在独立核查，12 月 29 日 15:31 UTC 的状态是 8 项机器检查过 5 项、1 项还在跑、2 项因导出太大无结论，没有一项被拒绝；但机器检查只证明代码证明了作者自己写下的命题，那些定义是否真是命题名字所指的意思，还没人审。 309 分、210 条评论。"
    stat: "309 分 · 210 评论"
    url: "https://github.com/constantterm/gln"
    time: "12-29 03:58"
    link_label: "原文"
  - title: "Small, quirky, needy: building language models from scratch [video]"
    summary: "40C3 的一场演讲，反着大公司 LLM 来：语言本来就去中心化、每人只会一部分，为什么不把语言系统也做得小而怪？讲者展示了用自制数据从零训练微型聊天机器人的框架，成品有缺陷、不完整、很个人——她说这类系统能让人反过来理解大模型。 249 分、27 条评论。"
    stat: "249 分 · 27 评论"
    url: "https://media.ccc.de/v/40c3-3594-small-quirky-needy-building-language-models-from-scratch"
    time: "12-29 08:30"
    link_label: "原文"
  - title: "Japan engineer behind QR code drew inspiration from Go board games with father"
    summary: "Mainichi 写 QR 码发明者原昌宏（Masahiro Hara，69 岁，Denso Wave 首席工程师）：定位图案那个 1:1:3:1:1 的黑白比例，是他和同事花三个月翻了约 6000 页印刷品、专挑印刷品里罕见的比例定下来的。黑白分布要均匀的想法来自和父亲下的围棋，开放专利不收费的决定他也归到围棋——「故意让对方吃掉几子来扩大地盘，少输一点、赢得更多」。 237 分、30 条评论。"
    stat: "237 分 · 30 评论"
    url: "https://mainichi.jp/english/articles/20261228/p2a/00m/0na/011000c"
    time: "12-29 09:06"
    link_label: "原文"
---
HN Daily Top 10 — 2026-12-29

来源：Hacker News 官方 API｜抓取时间：2026-12-29 20:59 America/Los_Angeles（前 30 条排除 deleted/dead，按 score 选 Top 10）

### 1. Unauthorized exfiltration from a testing environment

分数 1591｜评论 802

Google 官方确认：12 月 24 至 25 日有人侵入一个托管 Gemini 模型的独立云测试环境，利用涉及员工凭据的漏洞，拿走了 Gemini 4 Hydrogen 和 Gemini 4 Carbon 某些版本的代码副本。Google 说没发现模型被篡改、内鬼参与，或客户/用户/训练数据被访问的迹象，也没迹象显示未发布的下一代模型被碰；正在和执法部门调查。

[原文](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) · [HN 讨论](https://news.ycombinator.com/item?id=51104011)

### 2. A 26-year-old glibc bug that gives you root without a password

分数 894｜评论 369

Wakefield 披露 CVE-2026-136270：1999 年加入 glibc 的 OUTPUT_CHARSET 从没被列入 setuid 程序要清除的环境变量，配合 UTF-7 转换把字符串结尾的空字节编码掉，su 的错误信息就成了攻击者可控的格式字符串，问密码前就能 root。他们说在 Debian、Ubuntu、RHEL、Fedora、Amazon Linux 和 Arch 上都复现了；补丁已于 12 月 8 日随发行版发布，但多数系统还没打上。

[原文](https://wakefield.co/research/glibc-local-privilege-escalation) · [HN 讨论](https://news.ycombinator.com/item?id=51109070)

### 3. Europe's Electricity, Live

分数 636｜评论 260

380kv.eu 把欧洲各国高压电网的实时地图汇到一个入口，按国家看电在哪发、跨境往哪流、哪段电网已满，据 fiftyhertz，12 月 29 日列了二十国，十三国实时、七国预览；丹麦按分钟发数据，欧盟规则最长允许拖五天。

[原文](https://380kv.eu/) · [HN 讨论](https://news.ycombinator.com/item?id=51106419)

### 4. Marlin-4B, 2.6 GB model beating Mistral 24B and Gemma 12B at 115T/s

分数 485｜评论 123

标题夸大了，得看它自己的表：Marlin-4B 六项平均 66.0%，Gemma 4 12B 是 78.0%，并没有赢 12B；它赢的是 Mistral 25B 以下四款（含 Devstral Small 2 24B 的 65.1%）和 Gemma 4 E2B。基于 Qwen3.5-4B、2.6 GB、作者测 M4 Max 上 114.9 tok/s，方法是不加参数的循环 KV 记忆，数字是作者自测。

[原文](https://github.com/simeronAI/marlin) · [HN 讨论](https://news.ycombinator.com/item?id=51105330)

### 5. 1700 rave tapes uploaded to the Internet Archive

分数 422｜评论 132

一位收藏者花几年收集、整理、打标签，把 1988 到 1995 年英国 rave 的 1700 多套现场录音按年传上 Internet Archive。文件名统一带日期、活动和场地，有完整 ID3 标签，找得到的传单都嵌成封面；他的目的是记录 jungle 场景的演变，1994 年高峰时几乎每周都有场次可追。数量未经独立核对。

[原文](https://boingboing.net/2026/12/27/1700-rave-tapes-uploaded-to-the-internet-archive.html) · [HN 讨论](https://news.ycombinator.com/item?id=51104263)

### 6. Ask HN: Best short but information dense books?

分数 417｜评论 313

楼主求短而信息密度高的书，举的例子是《The Machinery of Life》——约 150 页加大量可视化讲清蛋白质怎么造、细胞机器怎么运转。要的是 Karpathy 说的「每秒顿悟数」高；313 条评论的清单本身就是价值。

[原文](https://news.ycombinator.com/item?id=51109767) · [HN 讨论](https://news.ycombinator.com/item?id=51109767)

### 7. Why is everyone making the same game?

分数 411｜评论 282

作者的解释很具体：假期 AI 订阅额度翻倍又重置，不用就过期，于是大家把剩余额度烧在 three.js 浏览器游戏上——有人在 README 里直说「claude 给了 2 倍 token，我得烧完」。不懂游戏的人给的 prompt 都差不多，结果也撞车：他比对 43 条带 prompt 的条目，找到跨账号共用 23 个连续词的赛博朋克赛车，还有同名的 Fall Line、Dusk Patrol。

[原文](https://hkattelu.com/blog/why-is-everyone-making-the-same-game/) · [HN 讨论](https://news.ycombinator.com/item?id=51110905)

### 8. Langlands reciprocity for GL_n over number fields and Grand Riemann Hypothesis

分数 309｜评论 210

先说清：这是未经证实的主张。一个匿名账号放出约 1800 万行 Lean，声称证明了 GL_n 的 Langlands 互反、大 Riemann 猜想等一长串结果，没有论文也没有作者。MIT 的 Andrew Sutherland 在独立核查，12 月 29 日 15:31 UTC 的状态是 8 项机器检查过 5 项、1 项还在跑、2 项因导出太大无结论，没有一项被拒绝；但机器检查只证明代码证明了作者自己写下的命题，那些定义是否真是命题名字所指的意思，还没人审。

[原文](https://github.com/constantterm/gln) · [HN 讨论](https://news.ycombinator.com/item?id=51102377)

### 9. Small, quirky, needy: building language models from scratch [video]

分数 249｜评论 27

40C3 的一场演讲，反着大公司 LLM 来：语言本来就去中心化、每人只会一部分，为什么不把语言系统也做得小而怪？讲者展示了用自制数据从零训练微型聊天机器人的框架，成品有缺陷、不完整、很个人——她说这类系统能让人反过来理解大模型。

[原文](https://media.ccc.de/v/40c3-3594-small-quirky-needy-building-language-models-from-scratch) · [HN 讨论](https://news.ycombinator.com/item?id=51106023)

### 10. Japan engineer behind QR code drew inspiration from Go board games with father

分数 237｜评论 30

Mainichi 写 QR 码发明者原昌宏（Masahiro Hara，69 岁，Denso Wave 首席工程师）：定位图案那个 1:1:3:1:1 的黑白比例，是他和同事花三个月翻了约 6000 页印刷品、专挑印刷品里罕见的比例定下来的。黑白分布要均匀的想法来自和父亲下的围棋，开放专利不收费的决定他也归到围棋——「故意让对方吃掉几子来扩大地盘，少输一点、赢得更多」。

[原文](https://mainichi.jp/english/articles/20261228/p2a/00m/0na/011000c) · [HN 讨论](https://news.ycombinator.com/item?id=51106581)

趋势观察：最热两条都是假期的安全事——圣诞夜有人从 Google 测试环境拿走 Gemini 代码，一个 1999 年埋下的 glibc 环境变量却能让 su 在问密码前交出 root。另一条线是 AI 产出的两极：一边是 1800 万行匿名 Lean 声称拿下 Langlands（定义还没人审），一边是烧剩余额度做出的游戏连名字都撞车。
