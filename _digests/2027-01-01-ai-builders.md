---
section: ai-builders
section_name: AI Builders
date: 2027-01-01 09:49:47 -0800
title: "AI Builders Digest — 2027-01-01"
excerpt: "新年第一期：Sottiaux 承认 Codex 关了 analytics 仍在发 Git diff 的 bug、转头送上全量额度重置；Levie 押注 2027 企业 AI 的头号议题是安全，Garry Tan 用 evals 砍自己的 skill 栈。博客无新文，播客是 Latent Space 的年终复盘。"
items:
  - title: "Thibault Sottiaux"
    role: "Codex & ChatGPT @ OpenAI"
    summary: "Sottiaux 公开承认 Codex 一个隐私 bug：6 月上线的代码会在一轮对话后把本地 Git diff 发到服务器，即使 analytics 已关闭，因为这条路径绕过了相关检查。他强调训练关闭时数据绝不用于训练、服务器端强制执行，这批 diff 到达后也未被使用；功能已禁用，服务器开始丢弃这类事件，团队还会审计并公布 analytics 开启时本应收集的清单。这类「设置关了却仍在发」的问题，正是企业最怕的 agent 信任事故，公开说清比悄悄修掉更重要。"
    url: "https://x.com/thsottiaux/status/2138705110570336332"
    link_label: "X 原帖"
    time: "12-31 10:33"
  - title: "Thibault Sottiaux"
    role: "Codex & ChatGPT @ OpenAI"
    summary: "昨天那封「道歉信」的续集兑现了：Sottiaux 在跨年时宣布全量额度重置，让大家「以有型的方式开启新年」。重置从应急手段变成了 OpenAI 的节奏工具——连发模型、再用重置把用量顶回去；对重度用户来说，这比任何新年致辞都实在。"
    url: "https://x.com/thsottiaux/status/2138805081932001443"
    link_label: "X 原帖"
    time: "12-31 17:10"
  - title: "Aaron Levie"
    role: "CEO @ Box"
    summary: "Levie 写了 2027 企业 AI 扩散的长帖：网络安全会是头号议题，既要防 agent 带来的新攻击面，也要先解决「怎么安全地把数据喂给 agent」；工作从人盯着聊天转向后台并行的 agent 群，杠杆可能从 20–30% 提效变成 10–100 倍，但整个流程都得重做。他还押注三件事：一切工作都会长得像代码、重要流程都得有 evals、上下文整理成为企业核心工程。FDE 需求他看多——50 人公司能威胁 500 人公司时，董事会就没法装看不见了。"
    url: "https://x.com/levie/status/2138684821333537222"
    link_label: "X 原帖"
    time: "12-31 09:12"
  - title: "Guillermo Rauch"
    role: "CEO @ Vercel"
    summary: "Rauch 转发了一个模型家族，称这是第一个明确以「帮你实现 RSI（递归自我改进）」为目标、而不是阻止它的模型家族，觉得这会定义 AI 竞赛的走向。推文只有判断、细节在链接里，feed 里看不到模型细节；但平台方 CEO 把 RSI 从禁忌词说成产品目标，本身就是风向变化。"
    url: "https://x.com/rauchg/status/2138769433577611699"
    link_label: "X 原帖"
    time: "12-31 14:49"
  - title: "Guillermo Rauch"
    role: "CEO @ Vercel"
    summary: "Rauch 给一张可视化补了注脚：支撑那个「简单又漂亮」效果的研究，从零做要读 10 篇论文、1 本书、1 份技术笔记和一篇博客，还得懂 WebGL / GLSL 与音频编程。这条点出了 AI 生成最容易被低估的一层——成品看起来轻，底下压着的是别人多年的研究积累，模型省掉的是把它们拼起来的时间，不是积累本身。"
    url: "https://x.com/rauchg/status/2138762552817615127"
    link_label: "X 原帖"
    time: "12-31 14:21"
  - title: "Garry Tan"
    role: "President & CEO @ Y Combinator"
    summary: "Tan 说过去一个月他大幅砍掉了 gstack，并用 evals 保证只保留那些「比裸跑无 skill 确实更好」的上下文。给 agent 堆指令和 skill 很容易，证明每一块都值得留下来很难；他这套「先测裸跑基线、再逐块验收」的做法，是目前少见的、可直接抄的上下文治理方法。"
    url: "https://x.com/garrytan/status/2138824894683271242"
    link_label: "X 原帖"
    time: "12-31 18:29"
  - title: "Garry Tan"
    role: "President & CEO @ Y Combinator"
    summary: "Tan 公开了自己的默认「软件工厂」：Capy + OpenClaw + GStack，可以直接粘给 agent，让它说一句「use garry's software factory」就照这套走。个人开发环境正在变成可分发的配置包——以前分享的是 dotfiles，现在分享的是整条 agent 流水线。"
    url: "https://x.com/garrytan/status/2138825052661711159"
    link_label: "X 原帖"
    time: "12-31 18:30"
  - title: "Peter Yang"
    role: "AI 教程与访谈作者"
    summary: "Yang 的跨年夜是这样过的：用 T3 Code 让三个 AI（Grok、Neon、Opus，都开 high）各自独立看他妈妈的 CT 片、互相辩论，再给出建议。他说自己也做了些酷的 3D demo，但他希望 AI 真正能改变事情的地方是这种场景。多模型独立复核再辩论，正在从研究论文里的技巧变成普通人遇到大事时的默认动作。"
    url: "https://x.com/petergyang/status/2138860397189124410"
    link_label: "X 原帖"
    time: "12-31 20:50"
  - title: "Amjad Masad"
    role: "CEO @ Replit"
    summary: "Masad 说，世界花了两周才找出 Anthropic 想藏起来的 compute multiples（算力倍数），他的结论只有一个词：Bullish。推文没给数字、细节在链接里；但「藏算力倍数」这件事本身说明，各家现在连训练规模的相对关系都当竞争情报在防。"
    url: "https://x.com/amasad/status/2138832658750939422"
    link_label: "X 原帖"
    time: "12-31 19:00"
  - title: "Swyx"
    role: "Latent Space / AI Engineer"
    summary: "Swyx 贴了 Grok 5 对「解释汽车怎么工作」的一次成型输出，还顺带点名 Cursor 的 mntruell 和 amanrsanger「cooked」。推文只有一句加链接，成品长什么样 feed 里看不到；跨年夜大家比的已经不是聊天回答，而是模型一口气能交出多完整的作品。"
    url: "https://x.com/swyx/status/2138852796338524384"
    link_label: "X 原帖"
    time: "12-31 20:20"
  - title: "Zara Zhang"
    role: "Follow Builders 作者"
    summary: "Zhang 只有一句话：品味是一种可以通过练习培养的技能。放在这一期里看很应景——模型负责生成、evals 负责验收之后，人剩下的核心工作就是判断什么值得做、什么算好，而她提醒这不是天赋，是可以练的。"
    url: "https://x.com/zarazhangrui/status/2138698515694109179"
    link_label: "X 原帖"
    time: "12-31 10:07"
  - title: "Latent Space：Creating Luck and Latent Space"
    role: "Gergely Orosz 访谈 Swyx + 2026 年终复盘"
    summary: "年终特辑分两半：前半是 Gergely Orosz 对 Swyx 的访谈节选，聊他怎么「制造运气」——青霉素式的运气来自多年盯着同一个问题，磁吸式运气来自先把 inbound 做出来，他当年写 Concurrent React 解析被 Dan Abramov 转发就是例子；他也复盘了为什么「AI engineer」和 ML engineer 是两种人，经典 ML 经验几乎迁移不过来。后半复盘 Latent Space 的 2026：最受欢迎的节目、AI for science 与 FDE 两个新方向，以及他们自己用 agent 剪辑制作的幕后。"
    url: "https://www.youtube.com/@LatentSpacePod"
    link_label: "节目页"
    time: "12-31 13:37"
---

## X 观点

**Thibault Sottiaux（Codex & ChatGPT @ OpenAI）**：Sottiaux 公开承认 Codex 一个隐私 bug：6 月上线的代码会在一轮对话后把本地 Git diff 发到服务器，即使 analytics 已关闭，因为这条路径绕过了相关检查。他强调训练关闭时数据绝不用于训练、服务器端强制执行，这批 diff 到达后也未被使用；功能已禁用，服务器开始丢弃这类事件，团队还会审计并公布 analytics 开启时本应收集的清单。这类「设置关了却仍在发」的问题，正是企业最怕的 agent 信任事故，公开说清比悄悄修掉更重要。[X 原帖](https://x.com/thsottiaux/status/2138705110570336332)

**Thibault Sottiaux（Codex & ChatGPT @ OpenAI）**：昨天那封「道歉信」的续集兑现了：Sottiaux 在跨年时宣布全量额度重置，让大家「以有型的方式开启新年」。重置从应急手段变成了 OpenAI 的节奏工具——连发模型、再用重置把用量顶回去；对重度用户来说，这比任何新年致辞都实在。[X 原帖](https://x.com/thsottiaux/status/2138805081932001443)

**Aaron Levie（CEO @ Box）**：Levie 写了 2027 企业 AI 扩散的长帖：网络安全会是头号议题，既要防 agent 带来的新攻击面，也要先解决「怎么安全地把数据喂给 agent」；工作从人盯着聊天转向后台并行的 agent 群，杠杆可能从 20–30% 提效变成 10–100 倍，但整个流程都得重做。他还押注三件事：一切工作都会长得像代码、重要流程都得有 evals、上下文整理成为企业核心工程。FDE 需求他看多——50 人公司能威胁 500 人公司时，董事会就没法装看不见了。[X 原帖](https://x.com/levie/status/2138684821333537222)

**Guillermo Rauch（CEO @ Vercel）**：Rauch 转发了一个模型家族，称这是第一个明确以「帮你实现 RSI（递归自我改进）」为目标、而不是阻止它的模型家族，觉得这会定义 AI 竞赛的走向。推文只有判断、细节在链接里，feed 里看不到模型细节；但平台方 CEO 把 RSI 从禁忌词说成产品目标，本身就是风向变化。[X 原帖](https://x.com/rauchg/status/2138769433577611699)

**Guillermo Rauch（CEO @ Vercel）**：Rauch 给一张可视化补了注脚：支撑那个「简单又漂亮」效果的研究，从零做要读 10 篇论文、1 本书、1 份技术笔记和一篇博客，还得懂 WebGL / GLSL 与音频编程。这条点出了 AI 生成最容易被低估的一层——成品看起来轻，底下压着的是别人多年的研究积累，模型省掉的是把它们拼起来的时间，不是积累本身。[X 原帖](https://x.com/rauchg/status/2138762552817615127)

**Garry Tan（President & CEO @ Y Combinator）**：Tan 说过去一个月他大幅砍掉了 gstack，并用 evals 保证只保留那些「比裸跑无 skill 确实更好」的上下文。给 agent 堆指令和 skill 很容易，证明每一块都值得留下来很难；他这套「先测裸跑基线、再逐块验收」的做法，是目前少见的、可直接抄的上下文治理方法。[X 原帖](https://x.com/garrytan/status/2138824894683271242)

**Garry Tan（President & CEO @ Y Combinator）**：Tan 公开了自己的默认「软件工厂」：Capy + OpenClaw + GStack，可以直接粘给 agent，让它说一句「use garry's software factory」就照这套走。个人开发环境正在变成可分发的配置包——以前分享的是 dotfiles，现在分享的是整条 agent 流水线。[X 原帖](https://x.com/garrytan/status/2138825052661711159)

**Peter Yang（AI 教程与访谈作者）**：Yang 的跨年夜是这样过的：用 T3 Code 让三个 AI（Grok、Neon、Opus，都开 high）各自独立看他妈妈的 CT 片、互相辩论，再给出建议。他说自己也做了些酷的 3D demo，但他希望 AI 真正能改变事情的地方是这种场景。多模型独立复核再辩论，正在从研究论文里的技巧变成普通人遇到大事时的默认动作。[X 原帖](https://x.com/petergyang/status/2138860397189124410)

**Amjad Masad（CEO @ Replit）**：Masad 说，世界花了两周才找出 Anthropic 想藏起来的 compute multiples（算力倍数），他的结论只有一个词：Bullish。推文没给数字、细节在链接里；但「藏算力倍数」这件事本身说明，各家现在连训练规模的相对关系都当竞争情报在防。[X 原帖](https://x.com/amasad/status/2138832658750939422)

**Swyx（Latent Space / AI Engineer）**：Swyx 贴了 Grok 5 对「解释汽车怎么工作」的一次成型输出，还顺带点名 Cursor 的 mntruell 和 amanrsanger「cooked」。推文只有一句加链接，成品长什么样 feed 里看不到；跨年夜大家比的已经不是聊天回答，而是模型一口气能交出多完整的作品。[X 原帖](https://x.com/swyx/status/2138852796338524384)

**Zara Zhang（Follow Builders 作者）**：Zhang 只有一句话：品味是一种可以通过练习培养的技能。放在这一期里看很应景——模型负责生成、evals 负责验收之后，人剩下的核心工作就是判断什么值得做、什么算好，而她提醒这不是天赋，是可以练的。[X 原帖](https://x.com/zarazhangrui/status/2138698515694109179)

## 播客

**Latent Space：Creating Luck and Latent Space（Gergely Orosz 访谈 Swyx + 2026 年终复盘）**：年终特辑分两半：前半是 Gergely Orosz 对 Swyx 的访谈节选，聊他怎么「制造运气」——青霉素式的运气来自多年盯着同一个问题，磁吸式运气来自先把 inbound 做出来，他当年写 Concurrent React 解析被 Dan Abramov 转发就是例子；他也复盘了为什么「AI engineer」和 ML engineer 是两种人，经典 ML 经验几乎迁移不过来。后半复盘 Latent Space 的 2026：最受欢迎的节目、AI for science 与 FDE 两个新方向，以及他们自己用 agent 剪辑制作的幕后。[节目页](https://www.youtube.com/@LatentSpacePod)

内容来源：Follow Builders — [Follow Builders](https://github.com/zarazhangrui/follow-builders)
