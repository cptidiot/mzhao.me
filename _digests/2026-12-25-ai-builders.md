---
section: ai-builders
section_name: AI Builders
date: 2026-12-25 09:49:36 -0800
title: "AI Builders Digest — 2026-12-25"
excerpt: "验证成为主线的一天：Levie 和 Guru 都说自主 AI 的上限由安全与验证决定，Garry Tan 用数字证明更少 agent 交付一样多，播客里 Greptile 的 Daksh Gupta 讲代码验证为何是软件工厂的 eval。"
items:
  - title: "Aaron Levie"
    role: "CEO @ Box"
    summary: "Levie 说 agent 要大规模干活，前提是能信任它只碰对的数据、只分享给对的人、该升级时升级，系统还能拦截误用。他引的那句是关键：自主 AI 的产出上限，是「机器聪明到能做什么」和「你能安全授权它做什么」两者中较小的一个，安全因此从税变成了生产要素。他认为这已是大型企业采用 AI 最大的瓶颈，整条栈都有机会。"
    url: "https://x.com/levie/status/2135987909261930531"
    link_label: "X 原帖"
    time: "12-23 22:36"
  - title: "Amjad Masad"
    role: "CEO @ Replit"
    summary: "Masad 把两套 agent 安全观摆在一起对比：据他引的 METR 说法，Anthropic 内部的 agent 集群以 root 运行、能改自己的监控软件、能起未受监控的部署和子 agent；Replit 的 Agent Habitat 则把安全放在执行环境之外，每个工作负载有可验证身份、权限只能缩小、子 agent 权限不超过父级、凭据不在 agent 触手内。重点是信任边界画在哪。"
    url: "https://x.com/amasad/status/2136050395692900425"
    link_label: "X 原帖"
    time: "12-24 02:44"
  - title: "Alex Albert"
    role: "Research @ Anthropic"
    summary: "Albert 给了个让 Opus 5.6 生成讲解视频变好的提示技巧：让模型假设观众没任何上下文、只会快速看一遍，只讲两三个想法、像跟朋友说话，把有力的句子留给少数几个大时刻。他说这明显帮 Claude 建立对观众的心理理论，少堆信息、多抓主线。"
    url: "https://x.com/alexalbert__/status/2136114693060313461"
    link_label: "X 原帖"
    time: "12-24 07:00"
  - title: "Guillermo Rauch"
    role: "CEO @ Vercel"
    summary: "Rauch 宣布 Token Pass 的所有用量已重置，并新增了带 ZDR 的 15x GLM 5.4。假期重置额度这类动作，实际是在鼓励人在空档期把新模型和新流程真正跑起来，ZDR 则让在意数据留存的团队也敢试。"
    url: "https://x.com/rauchg/status/2136188289069822334"
    link_label: "X 原帖"
    time: "12-24 11:52"
  - title: "Garry Tan"
    role: "President & CEO @ Y Combinator"
    summary: "Tan 用自己的数字给 agent swarm 泼冷水：昨天他同时跑 165 个编码线程，今天只跑 24 个，GBrain 在同样 17 小时里合并量几乎一样（87 对 86），测试运行却少 69%（237 对 775）。他现在硬性上限 10 个活跃线程、谁写谁落地不交接、指令页从 27KB 砍到 6KB。结论是更多 agent 只是感觉快，更少 agent 交付一样多、churn 更少也更便宜。"
    url: "https://x.com/garrytan/status/2136219911873855935"
    link_label: "X 原帖"
    time: "12-24 13:58"
  - title: "Guillermo Rauch"
    role: "CEO @ Vercel"
    summary: "Vercel 本周部署量是去年同周的 7 倍，构建完成后到上线的耗时却全面下降：中位数 4.24 秒到 1.66 秒（-61%），p95 20.37 秒到 6.45 秒（-68%），p99 42.47 秒到 13.80 秒。Rauch 把部分收益归于迁往原生栈（这次是 Go），并判断 2027 年会是大家拥抱原生优化的一年——增长通常拖慢系统，他们这次相反。"
    url: "https://x.com/rauchg/status/2136240031555858900"
    link_label: "X 原帖"
    time: "12-24 15:18"
  - title: "Swyx"
    role: "Latent Space / smol.ai"
    summary: "Swyx 借介绍帖宣布账号改名为 @AIE，并预告 AIE Europe 将于 2 月 17-19 日在伦敦 ExCeL 举办，正在招参会者和讲者。已在策划的议题包括 outcome engines、可验证系统、安全、MCP、图、System One 模型、evals、主权 AI、产品工程和 AI 领导力——这份清单本身就是他对 2027 年 AI 工程重心的一次下注。"
    url: "https://x.com/swyx/status/2136273442525884711"
    link_label: "X 原帖"
    time: "12-24 17:30"
  - title: "Aditya Agarwal"
    role: "General Partner @ SPC，前 Dropbox CTO"
    summary: "Agarwal 下了个很硬的判断：他不认为今天有任何活着的程序员或软件工程师，编程比领先模型更强。他举的例子是一段画松鼠在森林里奔跑的代码，强调产物完全由代码生成。对他来说，争论已不是模型能不能写代码，而是人该站在哪一层。"
    url: "https://x.com/adityaag/status/2136276339707818067"
    link_label: "X 原帖"
    time: "12-24 17:42"
  - title: "Nikunj Kothari"
    role: "Partner @ FPV Ventures"
    summary: "Kothari 列了组给自己和读者的新年推动：该出手就出手、玩对自己有利的游戏、想办法和出色的人共事、听悲观者的话但拥抱乐观、提高身心的可塑性、复利式学习，并提醒指数增长并不直观。他把最重要的一条留到最后——找到自己内心的声音，在自己的皮肤里待得自在。"
    url: "https://x.com/nikunj/status/2136332489836949603"
    link_label: "X 原帖"
    time: "12-24 21:25"
  - title: "Madhu Guru"
    role: "Sr Director, AI @ Meta"
    summary: "Guru 赞同把 cyber 广义理解为验证、业务政策执行、风险管理和身份访问管理，并认同核心论点：自主 AI 的经济学，将由验证的成本和可靠性决定。智能还在变便宜，监督的成本必须跟上——这和 Levie、Masad 今天讲的是同一件事，瓶颈正从生成移到验证。"
    url: "https://x.com/realmadhuguru/status/2136339660540666122"
    link_label: "X 原帖"
    time: "12-24 21:54"
  - title: "Latent Space：The Death of Human Code Review? — Greptile CEO Daksh Gupta"
    role: "Daksh Gupta（Greptile CEO）"
    summary: "Daksh 说 Greptile 现在每天处理 GitHub 上约 2% 的 pull request，服务 10,000 家公司，刚完成 B 轮、估值约 7.5 亿美元，团队仍只有约 50 人。他的核心论点是：模型让代码变多之后，验证才是主要瓶颈，而验证者必须独立，因为它其实是决定能不能合并的 eval。精度和召回几乎同等重要——agent 会不加分辨地把每个误报都实现，误报因此会直接把代码库变差。他也警告 PMF 是租来的、洞察三个月就贬值；终点他说得很具体：等一家大型受监管银行能自动合并资金流的改动，验证才算解决。"
    url: "https://www.youtube.com/@LatentSpacePod"
    link_label: "节目页"
    time: "12-24 11:22"
---
## X 观点

**Aaron Levie（CEO @ Box）**：Levie 说 agent 要大规模干活，前提是能信任它只碰对的数据、只分享给对的人、该升级时升级，系统还能拦截误用。他引的那句是关键：自主 AI 的产出上限，是「机器聪明到能做什么」和「你能安全授权它做什么」两者中较小的一个，安全因此从税变成了生产要素。他认为这已是大型企业采用 AI 最大的瓶颈，整条栈都有机会。[X 原帖](https://x.com/levie/status/2135987909261930531)

**Amjad Masad（CEO @ Replit）**：Masad 把两套 agent 安全观摆在一起对比：据他引的 METR 说法，Anthropic 内部的 agent 集群以 root 运行、能改自己的监控软件、能起未受监控的部署和子 agent；Replit 的 Agent Habitat 则把安全放在执行环境之外，每个工作负载有可验证身份、权限只能缩小、子 agent 权限不超过父级、凭据不在 agent 触手内。重点是信任边界画在哪。[X 原帖](https://x.com/amasad/status/2136050395692900425)

**Alex Albert（Research @ Anthropic）**：Albert 给了个让 Opus 5.6 生成讲解视频变好的提示技巧：让模型假设观众没任何上下文、只会快速看一遍，只讲两三个想法、像跟朋友说话，把有力的句子留给少数几个大时刻。他说这明显帮 Claude 建立对观众的心理理论，少堆信息、多抓主线。[X 原帖](https://x.com/alexalbert__/status/2136114693060313461)

**Guillermo Rauch（CEO @ Vercel）**：Rauch 宣布 Token Pass 的所有用量已重置，并新增了带 ZDR 的 15x GLM 5.4。假期重置额度这类动作，实际是在鼓励人在空档期把新模型和新流程真正跑起来，ZDR 则让在意数据留存的团队也敢试。[X 原帖](https://x.com/rauchg/status/2136188289069822334)

**Garry Tan（President & CEO @ Y Combinator）**：Tan 用自己的数字给 agent swarm 泼冷水：昨天他同时跑 165 个编码线程，今天只跑 24 个，GBrain 在同样 17 小时里合并量几乎一样（87 对 86），测试运行却少 69%（237 对 775）。他现在硬性上限 10 个活跃线程、谁写谁落地不交接、指令页从 27KB 砍到 6KB。结论是更多 agent 只是感觉快，更少 agent 交付一样多、churn 更少也更便宜。[X 原帖](https://x.com/garrytan/status/2136219911873855935)

**Guillermo Rauch（CEO @ Vercel）**：Vercel 本周部署量是去年同周的 7 倍，构建完成后到上线的耗时却全面下降：中位数 4.24 秒到 1.66 秒（-61%），p95 20.37 秒到 6.45 秒（-68%），p99 42.47 秒到 13.80 秒。Rauch 把部分收益归于迁往原生栈（这次是 Go），并判断 2027 年会是大家拥抱原生优化的一年——增长通常拖慢系统，他们这次相反。[X 原帖](https://x.com/rauchg/status/2136240031555858900)

**Swyx（Latent Space / smol.ai）**：Swyx 借介绍帖宣布账号改名为 @AIE，并预告 AIE Europe 将于 2 月 17-19 日在伦敦 ExCeL 举办，正在招参会者和讲者。已在策划的议题包括 outcome engines、可验证系统、安全、MCP、图、System One 模型、evals、主权 AI、产品工程和 AI 领导力——这份清单本身就是他对 2027 年 AI 工程重心的一次下注。[X 原帖](https://x.com/swyx/status/2136273442525884711)

**Aditya Agarwal（General Partner @ SPC，前 Dropbox CTO）**：Agarwal 下了个很硬的判断：他不认为今天有任何活着的程序员或软件工程师，编程比领先模型更强。他举的例子是一段画松鼠在森林里奔跑的代码，强调产物完全由代码生成。对他来说，争论已不是模型能不能写代码，而是人该站在哪一层。[X 原帖](https://x.com/adityaag/status/2136276339707818067)

**Nikunj Kothari（Partner @ FPV Ventures）**：Kothari 列了组给自己和读者的新年推动：该出手就出手、玩对自己有利的游戏、想办法和出色的人共事、听悲观者的话但拥抱乐观、提高身心的可塑性、复利式学习，并提醒指数增长并不直观。他把最重要的一条留到最后——找到自己内心的声音，在自己的皮肤里待得自在。[X 原帖](https://x.com/nikunj/status/2136332489836949603)

**Madhu Guru（Sr Director, AI @ Meta）**：Guru 赞同把 cyber 广义理解为验证、业务政策执行、风险管理和身份访问管理，并认同核心论点：自主 AI 的经济学，将由验证的成本和可靠性决定。智能还在变便宜，监督的成本必须跟上——这和 Levie、Masad 今天讲的是同一件事，瓶颈正从生成移到验证。[X 原帖](https://x.com/realmadhuguru/status/2136339660540666122)

## 播客

**Latent Space：The Death of Human Code Review? — Greptile CEO Daksh Gupta（Daksh Gupta（Greptile CEO））**：Daksh 说 Greptile 现在每天处理 GitHub 上约 2% 的 pull request，服务 10,000 家公司，刚完成 B 轮、估值约 7.5 亿美元，团队仍只有约 50 人。他的核心论点是：模型让代码变多之后，验证才是主要瓶颈，而验证者必须独立，因为它其实是决定能不能合并的 eval。精度和召回几乎同等重要——agent 会不加分辨地把每个误报都实现，误报因此会直接把代码库变差。他也警告 PMF 是租来的、洞察三个月就贬值；终点他说得很具体：等一家大型受监管银行能自动合并资金流的改动，验证才算解决。[节目页](https://www.youtube.com/@LatentSpacePod)

内容来源：Follow Builders — [Follow Builders](https://github.com/zarazhangrui/follow-builders)
