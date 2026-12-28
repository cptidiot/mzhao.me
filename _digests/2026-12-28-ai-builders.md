---
section: ai-builders
section_name: AI Builders
date: 2026-12-28 09:49:35 -0800
title: "AI Builders Digest — 2026-12-28"
excerpt: "假期周日只有 X 在更新：Levie 说 agent 脚手架的半衰期短到架构每 3 到 6 个月就得重做，Swyx 则贴了反例——Hacker News 单机十年没变，每天扛 7000 万次人加 agent 的访问。博客无新文，播客也无新集。"
items:
  - title: "Aaron Levie"
    role: "CEO @ Box"
    summary: "Levie 说 agent 的「苦涩教训」很真实：你为让 agent 好用而搭的脚手架，半衰期短得前所未见，架构大概每 3 到 6 个月就得根本性重做，因为模型新能力会把旧拐杖直接作废。两年前团队忙着约束 agent 精准听话，现在目标反过来——在安全前提下大幅扩张它能做的事。他给的处方是架构保持高度灵活、对旧设计毫无留恋，模型一让某样东西没必要，就立刻扔掉，留着只会拖累 agent 表现。"
    url: "https://x.com/levie/status/2137398295471509893"
    link_label: "X 原帖"
    time: "12-27 20:00"
  - title: "Swyx"
    role: "Latent Space / AI Engineer"
    summary: "Swyx 贴了 Hacker News 的架构：单机方案十年完全没变，现在每天扛 7000 万次访问，访客里既有人也有 agent。机器是一台 Xeon E5-2637 v4、跑 FreeBSD，数据放在镜像 SSD 上、日志放在镜像机械盘上。在 agent 流量把很多站点逼去扩容的时候，这个例子提醒人：简单的单机加克制的功能面，本身就是一种扩展策略。"
    url: "https://x.com/swyx/status/2137315027711643712"
    link_label: "X 原帖"
    time: "12-27 14:29"
  - title: "Peter Yang"
    role: "AI 教程与访谈作者"
    summary: "Yang 说 Claude Projects 很适合写 app 和游戏，因为能同时推进多个功能；但他不确定自己喜不喜欢拿它做知识工作，那类活他往往想在一条对话里钻深。这条区分很实用：并行适合彼此独立、能拼回去的产出，深挖一条线时，项目式的多线程反而可能把上下文切碎。"
    url: "https://x.com/petergyang/status/2137393998381953215"
    link_label: "X 原帖"
    time: "12-27 19:43"
  - title: "Peter Yang"
    role: "AI 教程与访谈作者"
    summary: "Yang 吐槽说，没什么比看到 Reddit 上的玩家断言「AI 做不出任何好东西」更让他翻白眼，反问人得守旧到什么程度才会这么否认现实。这只是他的一句个人判断、没附例子，但它点出游戏圈一个真实的裂缝：做游戏的人已经在用 AI 出活，一部分玩家社区还在原则上拒绝承认产出存在。"
    url: "https://x.com/petergyang/status/2137339572547883505"
    link_label: "X 原帖"
    time: "12-27 16:07"
  - title: "Thibault Sottiaux"
    role: "Codex & ChatGPT @ OpenAI"
    summary: "Sottiaux 在太平洋时间下午 4 点刚过发了一句：今天下午 4 点，有什么东西被按下了，世界要过 10 到 15 分钟才会注意到。时间正好对上他前一天预告的 12 月 27 日假期额度重置，不过这条本身没明说按的是什么，只能当作那次重置已经执行的信号看，不能读成新功能发布。"
    url: "https://x.com/thsottiaux/status/2137338978378641753"
    link_label: "X 原帖"
    time: "12-27 16:04"
  - title: "Guillermo Rauch"
    role: "CEO @ Vercel"
    summary: "Rauch 预热 Vercel 的 2027 年产品线，说有些是大家盼了很久的、有些会让人意外，最后一句是「Let's ship」。推文没给任何具体产品名或时间，所以信息量只到「Vercel 明年有大动作」为止；结合他前一天说软件最难的是签字交付，值得看的是这些新东西有多少是冲着交付和维护去的。"
    url: "https://x.com/rauchg/status/2137429404385182045"
    link_label: "X 原帖"
    time: "12-27 22:04"
  - title: "Zara Zhang"
    role: "Follow Builders 作者，正在做 Pomelo"
    summary: "Zhang 用日语拍了支视频，介绍她用 Muse 做的、又可爱又实用的 dashboard，发在她的日语账号 @zarazhangjp 上。这条本身是内容分发，但方向值得记：她在把「用 AI 给自己做小工具」这类英文圈已经很热的题材，主动搬到日语受众那边去。"
    url: "https://x.com/zarazhangrui/status/2137347308090184089"
    link_label: "X 原帖"
    time: "12-27 16:38"
  - title: "Zara Zhang"
    role: "Follow Builders 作者，正在做 Pomelo"
    summary: "Zhang 说，如果你正趁假期更新个人作品集，她有一支完整的 walkthrough，讲她自己的作品集是怎么做的。假期正是很多人翻修个人站的时候，这种从头到尾的真实过程记录，比成品截图更能让人抄作业——包括哪些步骤交给了 AI、哪些还得自己拿主意。"
    url: "https://x.com/zarazhangrui/status/2137260966073315378"
    link_label: "X 原帖"
    time: "12-27 10:54"
---

## X 观点

**Aaron Levie（CEO @ Box）**：Levie 说 agent 的「苦涩教训」很真实：你为让 agent 好用而搭的脚手架，半衰期短得前所未见，架构大概每 3 到 6 个月就得根本性重做，因为模型新能力会把旧拐杖直接作废。两年前团队忙着约束 agent 精准听话，现在目标反过来——在安全前提下大幅扩张它能做的事。他给的处方是架构保持高度灵活、对旧设计毫无留恋，模型一让某样东西没必要，就立刻扔掉，留着只会拖累 agent 表现。[X 原帖](https://x.com/levie/status/2137398295471509893)

**Swyx（Latent Space / AI Engineer）**：Swyx 贴了 Hacker News 的架构：单机方案十年完全没变，现在每天扛 7000 万次访问，访客里既有人也有 agent。机器是一台 Xeon E5-2637 v4、跑 FreeBSD，数据放在镜像 SSD 上、日志放在镜像机械盘上。在 agent 流量把很多站点逼去扩容的时候，这个例子提醒人：简单的单机加克制的功能面，本身就是一种扩展策略。[X 原帖](https://x.com/swyx/status/2137315027711643712)

**Peter Yang（AI 教程与访谈作者）**：Yang 说 Claude Projects 很适合写 app 和游戏，因为能同时推进多个功能；但他不确定自己喜不喜欢拿它做知识工作，那类活他往往想在一条对话里钻深。这条区分很实用：并行适合彼此独立、能拼回去的产出，深挖一条线时，项目式的多线程反而可能把上下文切碎。[X 原帖](https://x.com/petergyang/status/2137393998381953215)

**Peter Yang（AI 教程与访谈作者）**：Yang 吐槽说，没什么比看到 Reddit 上的玩家断言「AI 做不出任何好东西」更让他翻白眼，反问人得守旧到什么程度才会这么否认现实。这只是他的一句个人判断、没附例子，但它点出游戏圈一个真实的裂缝：做游戏的人已经在用 AI 出活，一部分玩家社区还在原则上拒绝承认产出存在。[X 原帖](https://x.com/petergyang/status/2137339572547883505)

**Thibault Sottiaux（Codex & ChatGPT @ OpenAI）**：Sottiaux 在太平洋时间下午 4 点刚过发了一句：今天下午 4 点，有什么东西被按下了，世界要过 10 到 15 分钟才会注意到。时间正好对上他前一天预告的 12 月 27 日假期额度重置，不过这条本身没明说按的是什么，只能当作那次重置已经执行的信号看，不能读成新功能发布。[X 原帖](https://x.com/thsottiaux/status/2137338978378641753)

**Guillermo Rauch（CEO @ Vercel）**：Rauch 预热 Vercel 的 2027 年产品线，说有些是大家盼了很久的、有些会让人意外，最后一句是「Let's ship」。推文没给任何具体产品名或时间，所以信息量只到「Vercel 明年有大动作」为止；结合他前一天说软件最难的是签字交付，值得看的是这些新东西有多少是冲着交付和维护去的。[X 原帖](https://x.com/rauchg/status/2137429404385182045)

**Zara Zhang（Follow Builders 作者，正在做 Pomelo）**：Zhang 用日语拍了支视频，介绍她用 Muse 做的、又可爱又实用的 dashboard，发在她的日语账号 @zarazhangjp 上。这条本身是内容分发，但方向值得记：她在把「用 AI 给自己做小工具」这类英文圈已经很热的题材，主动搬到日语受众那边去。[X 原帖](https://x.com/zarazhangrui/status/2137347308090184089)

**Zara Zhang（Follow Builders 作者，正在做 Pomelo）**：Zhang 说，如果你正趁假期更新个人作品集，她有一支完整的 walkthrough，讲她自己的作品集是怎么做的。假期正是很多人翻修个人站的时候，这种从头到尾的真实过程记录，比成品截图更能让人抄作业——包括哪些步骤交给了 AI、哪些还得自己拿主意。[X 原帖](https://x.com/zarazhangrui/status/2137260966073315378)

内容来源：Follow Builders — [Follow Builders](https://github.com/zarazhangrui/follow-builders)
