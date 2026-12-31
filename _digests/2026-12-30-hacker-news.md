---
section: hacker-news
section_name: Hacker News
date: "2026-12-30 20:59:20 -0800"
title: "HN Daily Top 10 — 2026-12-30"
excerpt: "NIST 把后量子迁移大幅提前，P-256 和 Ed25519 现在就 deprecated；HackerRank 测评开口要 Full Disk Access，Claude 的「新间谍软件」指控则被拆解证明一半不对，真正还在发数据的是 Sift。"
items:
  - title: "Ask HN: Is requiring Full Disk Access for a coding test normal now?"
    summary: "楼主收到 90 分钟 HackerRank 测评，macOS 桌面应用没给 Screen Recording、Accessibility 和 Full Disk Access 就不让看题。他指出 HackerRank 自己 12 月 22 日更新的文档根本没提后两项，他本人走得起就退出了，担心的是真需要这份工作、没筹码说不的人。 1106 分、744 条评论。"
    stat: "1106 分 · 744 评论"
    url: "https://news.ycombinator.com/item?id=51090202"
    time: "12-28 08:44"
    link_label: "原文"
  - title: "Ladybird is now available for Windows"
    summary: "Ladybird alpha 今天出了原生 Windows 版（2026.53.0，仅 x64），比原计划提前，因为要的人太多。同一个引擎，Direct3D 绘制、GPU 解码视频、网页跑在沙箱里；团队明说这是三个平台里最年轻的，alpha 阶段对安全性不作任何承诺。 1021 分、479 条评论。"
    stat: "1021 分 · 479 评论"
    url: "https://ladybird.org/posts/windows-alpha/"
    time: "12-30 08:50"
    link_label: "原文"
  - title: "How LLMs work, an intuitive and visual guide"
    summary: "Jonathan Huang 用一个「The capital of France is」的小例子，从头把 LLM 拆开讲：embedding、attention 的 query/key/value、RoPE、causal masking、softmax，再到 MLP。每一步都有可视化的矩阵和伪代码，矩阵维度全程标着，适合想真正看懂 transformer 而不是记名词的人。 870 分、187 条评论。"
    stat: "870 分 · 187 评论"
    url: "https://www.jonathanlhuang.com/llms/"
    time: "12-30 08:38"
    link_label: "原文"
  - title: "Shrooms.md – recreational drugs for your agent"
    summary: "一个玩笑性质的 agent skill：把一份叫 SHROOMS.md 的混合文本喂给 agent，声称靠重构上下文刺激新想法，还分 light、common、heroic 三档剂量，附了 1966 年迷幻剂与创造性解题的试点研究当引用。创意效果没人测过，本质是把「换个上下文再想」包装成了仪式。 467 分、145 条评论。"
    stat: "467 分 · 145 评论"
    url: "https://github.com/xraymemory/shrooms.md"
    time: "12-30 08:34"
    link_label: "原文"
  - title: "NIST – Cryptographic Algorithm Transitions"
    summary: "NIST 今天更新的密码迁移表把时间表大幅提前，理由是量子计算机进展加上美国前沿 SI 实验室最近披露的密码分析突破：P-256、Ed25519 等 384 位以下椭圆曲线现在就已 deprecated，2027 年底后禁用（仅留验证旧签名等遗留用途）；RSA 和 P-384 以上 2028 年底后 deprecated，量子脆弱的公钥算法计划 2032 年底后全面禁用，迁往 ML-KEM、ML-DSA、SLH-DSA。 437 分、275 条评论。"
    stat: "437 分 · 275 评论"
    url: "https://csrc.nist.gov/projects/crypto-transitions"
    time: "12-30 14:47"
    link_label: "原文"
  - title: "Down the USB-C rabbit hole"
    summary: "作者买了个便宜的 USB-C 供电交换机，发现 C-to-C 线不供电：厂家省了两个 5.1 kΩ 的 CC 电阻，合规的供电口检测不到就不送电。更坑的是 USB-C 母口转 A 公口的转接头本身就违反规范，插反方向 USB 3 会悄悄掉到 480 Mbps——他的千兆网卡就这样被限速了几个月，修好后 USB 3 又开始干扰 2.4 GHz 的键盘。 368 分、224 条评论。"
    stat: "368 分 · 224 评论"
    url: "https://chuck.is/usb-c/"
    time: "12-30 09:21"
    link_label: "原文"
  - title: "RSS is the modern web at a more sensible pace"
    summary: "一篇反社交网络的散文：作者觉得全人类大小的广场不是人能承受的，Fediverse 也还是太快。RSS 的好处全在慢——没有推送、没人能 ping 你，想回应就回自己博客写一篇想清楚的文章，像写信；而且生成 RSS 的程序谁都能写，不像 ActivityPub 那样非得跑一套大软件。 364 分、139 条评论。"
    stat: "364 分 · 139 评论"
    url: "https://chrs.wales/posts/rss-is-the-best-social-media-networkplatformprotocol,-heres-why.html"
    time: "12-30 12:12"
    link_label: "原文"
  - title: "IBM ends U.S. visa sponsorship for most positions in its consulting division"
    summary: "据 Law Commentary，IBM 停止为其咨询部门大多数受赞助职位办美国签证和绿卡赞助，受影响员工要在 12 月 31 日前决定去海外继续为公司工作还是离开。文章提醒 H-1B 员工失业后通常有最多 60 天宽限期找新雇主或转身份，绿卡已 pending 满 180 天的人也可能能带走进度；具体人数文章没给。 288 分、238 条评论。"
    stat: "288 分 · 238 评论"
    url: "https://www.lawcommentary.com/articles/ibm-visa-green-card-sponsorship-december-31-deadline"
    time: "12-30 09:52"
    link_label: "原文"
  - title: "Anthropic replaced the spyware Umber Finch with another: Glistening Summit"
    summary: "HN 标题说 Anthropic「换了个间谍软件」，但独立拆解的结论是这说法一半不对：Glistening Summit 出现在 12 月 11 日的构建里，比已道歉的 Umber Finch（12 月 15 日上线、28 日移除）还早，12 月 29 日的版本里它也没了。真正还在发数据的是第三方反欺诈商 Sift——研究者 12 月 30 日实测 Claude Desktop 登录页发了 77 项设备信息，登录后 79 项。 269 分、69 条评论。"
    stat: "269 分 · 69 评论"
    url: "https://www.reddit.com/r/Anthropic/comments/1yxbzbi/they_just_replaced_the_spyware_with_another/"
    time: "12-30 17:14"
    link_label: "原文"
  - title: "Vegetables are now half as nutritious than 60 years ago"
    summary: "标题取的是上限：Deep Science Ventures 的报告说谷物、面包、胡萝卜、苹果、豌豆等食物的若干关键营养素自 1960 年代下降了 20% 到 50%，某些矿物质要吃两倍果蔬才补得回来，归因于几十年育种和耕作只追产量、土壤质量下降。历史营养数据库的检测方法几十年间变过，跨年代比较本身就有争议，别把「减半」当成所有蔬菜的定论。 265 分、120 条评论。"
    stat: "265 分 · 120 评论"
    url: "https://www.independent.co.uk/news/uk/home-news/vegetables-nutrition-carrots-soil-quality-decline-b3110058.html"
    time: "12-30 08:38"
    link_label: "原文"
---
HN Daily Top 10 — 2026-12-30

来源：Hacker News 官方 API｜抓取时间：2026-12-30 20:59 America/Los_Angeles（前 30 条排除 deleted/dead，按 score 选 Top 10）

### 1. Ask HN: Is requiring Full Disk Access for a coding test normal now?

分数 1106｜评论 744

楼主收到 90 分钟 HackerRank 测评，macOS 桌面应用没给 Screen Recording、Accessibility 和 Full Disk Access 就不让看题。他指出 HackerRank 自己 12 月 22 日更新的文档根本没提后两项，他本人走得起就退出了，担心的是真需要这份工作、没筹码说不的人。

[原文](https://news.ycombinator.com/item?id=51090202) · [HN 讨论](https://news.ycombinator.com/item?id=51090202)

### 2. Ladybird is now available for Windows

分数 1021｜评论 479

Ladybird alpha 今天出了原生 Windows 版（2026.53.0，仅 x64），比原计划提前，因为要的人太多。同一个引擎，Direct3D 绘制、GPU 解码视频、网页跑在沙箱里；团队明说这是三个平台里最年轻的，alpha 阶段对安全性不作任何承诺。

[原文](https://ladybird.org/posts/windows-alpha/) · [HN 讨论](https://news.ycombinator.com/item?id=51120999)

### 3. How LLMs work, an intuitive and visual guide

分数 870｜评论 187

Jonathan Huang 用一个「The capital of France is」的小例子，从头把 LLM 拆开讲：embedding、attention 的 query/key/value、RoPE、causal masking、softmax，再到 MLP。每一步都有可视化的矩阵和伪代码，矩阵维度全程标着，适合想真正看懂 transformer 而不是记名词的人。

[原文](https://www.jonathanlhuang.com/llms/) · [HN 讨论](https://news.ycombinator.com/item?id=51120884)

### 4. Shrooms.md – recreational drugs for your agent

分数 467｜评论 145

一个玩笑性质的 agent skill：把一份叫 SHROOMS.md 的混合文本喂给 agent，声称靠重构上下文刺激新想法，还分 light、common、heroic 三档剂量，附了 1966 年迷幻剂与创造性解题的试点研究当引用。创意效果没人测过，本质是把「换个上下文再想」包装成了仪式。

[原文](https://github.com/xraymemory/shrooms.md) · [HN 讨论](https://news.ycombinator.com/item?id=51120843)

### 5. NIST – Cryptographic Algorithm Transitions

分数 437｜评论 275

NIST 今天更新的密码迁移表把时间表大幅提前，理由是量子计算机进展加上美国前沿 SI 实验室最近披露的密码分析突破：P-256、Ed25519 等 384 位以下椭圆曲线现在就已 deprecated，2027 年底后禁用（仅留验证旧签名等遗留用途）；RSA 和 P-384 以上 2028 年底后 deprecated，量子脆弱的公钥算法计划 2032 年底后全面禁用，迁往 ML-KEM、ML-DSA、SLH-DSA。

[原文](https://csrc.nist.gov/projects/crypto-transitions) · [HN 讨论](https://news.ycombinator.com/item?id=51125724)

### 6. Down the USB-C rabbit hole

分数 368｜评论 224

作者买了个便宜的 USB-C 供电交换机，发现 C-to-C 线不供电：厂家省了两个 5.1 kΩ 的 CC 电阻，合规的供电口检测不到就不送电。更坑的是 USB-C 母口转 A 公口的转接头本身就违反规范，插反方向 USB 3 会悄悄掉到 480 Mbps——他的千兆网卡就这样被限速了几个月，修好后 USB 3 又开始干扰 2.4 GHz 的键盘。

[原文](https://chuck.is/usb-c/) · [HN 讨论](https://news.ycombinator.com/item?id=51121362)

### 7. RSS is the modern web at a more sensible pace

分数 364｜评论 139

一篇反社交网络的散文：作者觉得全人类大小的广场不是人能承受的，Fediverse 也还是太快。RSS 的好处全在慢——没有推送、没人能 ping 你，想回应就回自己博客写一篇想清楚的文章，像写信；而且生成 RSS 的程序谁都能写，不像 ActivityPub 那样非得跑一套大软件。

[原文](https://chrs.wales/posts/rss-is-the-best-social-media-networkplatformprotocol,-heres-why.html) · [HN 讨论](https://news.ycombinator.com/item?id=51123718)

### 8. IBM ends U.S. visa sponsorship for most positions in its consulting division

分数 288｜评论 238

据 Law Commentary，IBM 停止为其咨询部门大多数受赞助职位办美国签证和绿卡赞助，受影响员工要在 12 月 31 日前决定去海外继续为公司工作还是离开。文章提醒 H-1B 员工失业后通常有最多 60 天宽限期找新雇主或转身份，绿卡已 pending 满 180 天的人也可能能带走进度；具体人数文章没给。

[原文](https://www.lawcommentary.com/articles/ibm-visa-green-card-sponsorship-december-31-deadline) · [HN 讨论](https://news.ycombinator.com/item?id=51121758)

### 9. Anthropic replaced the spyware Umber Finch with another: Glistening Summit

分数 269｜评论 69

HN 标题说 Anthropic「换了个间谍软件」，但独立拆解的结论是这说法一半不对：Glistening Summit 出现在 12 月 11 日的构建里，比已道歉的 Umber Finch（12 月 15 日上线、28 日移除）还早，12 月 29 日的版本里它也没了。真正还在发数据的是第三方反欺诈商 Sift——研究者 12 月 30 日实测 Claude Desktop 登录页发了 77 项设备信息，登录后 79 项。

[原文](https://www.reddit.com/r/Anthropic/comments/1yxbzbi/they_just_replaced_the_spyware_with_another/) · [HN 讨论](https://news.ycombinator.com/item?id=51127182)

### 10. Vegetables are now half as nutritious than 60 years ago

分数 265｜评论 120

标题取的是上限：Deep Science Ventures 的报告说谷物、面包、胡萝卜、苹果、豌豆等食物的若干关键营养素自 1960 年代下降了 20% 到 50%，某些矿物质要吃两倍果蔬才补得回来，归因于几十年育种和耕作只追产量、土壤质量下降。历史营养数据库的检测方法几十年间变过，跨年代比较本身就有争议，别把「减半」当成所有蔬菜的定论。

[原文](https://www.independent.co.uk/news/uk/home-news/vegetables-nutrition-carrots-soil-quality-decline-b3110058.html) · [HN 讨论](https://news.ycombinator.com/item?id=51120890)

趋势观察：今天最硬的一条是 NIST 把后量子迁移表整张提前——P-256 和 Ed25519 现在就 deprecated，理由里明写前沿 AI 实验室的密码分析突破。另一条线是信任在被两头索取：招聘测评开口要 Full Disk Access，Claude Desktop 的设备检查则被研究者逐个版本拆出来数。
