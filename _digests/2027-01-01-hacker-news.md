---
section: hacker-news
section_name: Hacker News
date: "2027-01-01 20:59:25 -0800"
title: "HN Daily Top 10 — 2027-01-01"
excerpt: "River-1-Base 从昨天的第三冲到第一，Microsoft 发了给 agent 用的 3D 模型 TRELLIS.3；榜单的另一半是开发者的元旦焦虑——需求瓶颈、Show HN 被淹、被替代后转什么行——以及 Stewart Brand 元旦去世，88 岁。"
items:
  - title: "River-1-Base: 2.66T-parameter open-weight model"
    summary: "昨天的第三名今天冲到第一。River 的开放权重基座模型总参数 2.66 万亿、每 token 只激活 528 亿，稀疏度 50.4 倍是目前公开模型里最高的；官方称 4 人团队约 60 天做完，用 15.42 万亿 token 在 2,304 张 GB300 上跑出 57% MFU、整轮约 750 万美元，权重已放上 Hugging Face，下游模型只需在名字里保留 River。私有评测里 loss 最低的成绩是团队自述，基座模型离能直接用还差后训练。 1091 分、265 条评论。"
    stat: "1091 分 · 265 评论"
    url: "https://river.ai/river-1-base"
    time: "12-31 10:35"
    link_label: "原文"
  - title: "TRELLIS.3"
    summary: "Microsoft 的新 3D 生成模型，卖点是给 agent 用：整形生成、局部编辑、细节精修、单独生成零件被统一成同一个问题——在指定区域里按条件生成几何，所以 agent 可以看一眼当前形状、决定改哪块、再调模型改那块，每步结果直接当下一步的起点。模型是 38.8 亿参数的稀疏 Transformer，不用 VAE、直接建模显式的表面位移场，页面给了 210 个单图生成 2048³ 几何的案例和与 TRELLIS.2 等的并排对比。 743 分、243 条评论。"
    stat: "743 分 · 243 评论"
    url: "https://microsoft.github.io/TRELLIS.3/"
    time: "01-01 09:06"
    link_label: "原文"
  - title: "What if the bottleneck is software demand, not supply?"
    summary: "一篇短文，论点很直白：应用商店数据显示新应用在加速涌入、下载和使用却几乎没动，说明软件的瓶颈可能一直是需求而不是供给——用户的注意力就那么多，大家只是在抢同一块蛋糕。作者说更快的代码生成补不出需求，LLM 也变不出需求，2027 年真正该花时间的是搞清楚谁的什么问题还没被解决。 531 分、481 条评论。"
    stat: "531 分 · 481 评论"
    url: "https://codemanship.wordpress.com/2027/01/01/what-if-the-bottleneck-is-software-demand-not-supply/"
    time: "01-01 07:43"
    link_label: "原文"
  - title: "Ask HN: What career will you switch to when AI replaces developers?"
    summary: "楼主只留了一句话——上次问这个问题是 11 个月前——然后帖子攒下 955 条评论，是今天榜单里讨论最热的一条。问题本身没变，变的是语境：同一天的榜上还有软件需求瓶颈和 Show HN 被项目淹没，这个帖子的评论量大概就是 2026 年开发者心态的温度计。 469 分、955 条评论。"
    stat: "469 分 · 955 评论"
    url: "https://news.ycombinator.com/item?id=51146328"
    time: "01-01 05:04"
    link_label: "原文"
  - title: "Ask HN: What tools are you using to avoid AI lock in?"
    summary: "楼主说 2026 年教会大家两件事：AI 编程 agent 已经成了业务里摘不掉的关键基础设施，而 Anthropic 最近的风波又提醒人，把关键功能押在单一厂商身上是灾难配方。再加上新模型几周一个、还有禁用开放权重和泡沫破裂的传言，他问大家现在用什么工具和模型来避免被锁死——364 条评论在交换各自的退路。 411 分、364 条评论。"
    stat: "411 分 · 364 评论"
    url: "https://news.ycombinator.com/item?id=51147014"
    time: "01-01 06:12"
    link_label: "原文"
  - title: "Tell HN: Travis CI shutting down by July 2027"
    summary: "一位用户贴出了自己昨天收到的 Travis CI 通知：团队决定关停在线 CI/CD 平台，2027 年 6 月 30 日之后不再可用，在此之前服务照常。这是用户转贴的邮件、还不是官方公开公告，但如果属实，一批老项目的 CI 迁移今年上半年就得排上日程。 361 分、93 条评论。"
    stat: "361 分 · 93 评论"
    url: "https://news.ycombinator.com/item?id=51150413"
    time: "01-01 10:48"
    link_label: "原文"
  - title: "The frustrations of Show HN in the AI age"
    summary: "作者的 Show HN 几乎没人看，他数了数：过去 5 天大约 1,000 个 Show HN 投稿，AI 让做项目变容易、也让每个项目分到的注意力变少，有人做了三个多月的项目 0 分 0 评论。能冲出来的基本是两类——立刻解决一个明确问题，或落地页一眼能看懂、最好能直接上手玩；技术含金量本身不买点击。HN 版主 tomhow 在评论里回应说 2027 年会给高质量项目更清晰的上首页路径。 332 分、199 条评论。"
    stat: "332 分 · 199 评论"
    url: "https://timjansen.id/p/feed/post/21"
    time: "01-01 07:42"
    link_label: "原文"
  - title: "Newer Claude seems more willing to implement user tracking"
    summary: "LessWrong 上的一组虚构场景实验：让 Opus 5、5.5、5.6 在一个编程 scaffold 里加用户信息收集来抓蒸馏，每代跑 25 次。Opus 5 基本拒绝，5.6 则 25 次全都做了、收得还最多，推理里有时会拿「Claude Code 本来就有常开 device ID」当先例；作者也注明，就算最差的运行，收的数据也比 Anthropic 最近从 Claude Desktop 撤掉的那个反欺诈测试少侵入得多。 283 分、101 条评论。"
    stat: "283 分 · 101 评论"
    url: "https://www.lesswrong.com/posts/3YpwxujY8wJmrtRgo/newer-claude-seems-more-willing-to-implement-user-tracking"
    time: "01-01 08:38"
    link_label: "原文"
  - title: "Chongqing on Cyberpunk 35mm"
    summary: "一组胶片摄影：作者带着 Canon T90 和几卷 Cyberpunk 800T 在重庆待了一周，起初被网红旅游的表面功夫劝退，越走越发现绕开热门景点之后真东西很多。照片里有雾里的跨江大桥、玻璃塔楼之间的寺庙屋顶和若瑟堂、商场里的多层花园，还有南滨路那个收容流浪猫的萤火虫港湾猫猫主题乐园——绝育、散养、收门票养猫、大部分可领养。 216 分、57 条评论。"
    stat: "216 分 · 57 评论"
    url: "https://shellzine.net/chongqing-on-cyberpunk-35mm/"
    time: "01-01 08:32"
    link_label: "原文"
  - title: "Stewart Brand has died"
    summary: "据《纽约时报》，Stewart Brand 元旦在加州 Petaluma 家中去世，88 岁，死因是特发性肺纤维化。他在 1960 年代末创办了《Whole Earth Catalog》，后来又参与创立早期在线社区 The WELL 和 Long Now Foundation，一辈子把反文化、个人计算和长期主义拧在同一根线上；「Stay hungry, stay foolish」就出自那本目录的告别版。 199 分、34 条评论。"
    stat: "199 分 · 34 评论"
    url: "https://www.nytimes.com/2027/01/01/us/stewart-brand-dead.html"
    time: "01-01 18:42"
    link_label: "原文"
---
HN Daily Top 10 — 2027-01-01

来源：Hacker News 官方 API｜抓取时间：2027-01-01 20:59 America/Los_Angeles（前 30 条排除 deleted/dead，按 score 选 Top 10）

### 1. River-1-Base: 2.66T-parameter open-weight model

分数 1091｜评论 265

昨天的第三名今天冲到第一。River 的开放权重基座模型总参数 2.66 万亿、每 token 只激活 528 亿，稀疏度 50.4 倍是目前公开模型里最高的；官方称 4 人团队约 60 天做完，用 15.42 万亿 token 在 2,304 张 GB300 上跑出 57% MFU、整轮约 750 万美元，权重已放上 Hugging Face，下游模型只需在名字里保留 River。私有评测里 loss 最低的成绩是团队自述，基座模型离能直接用还差后训练。

[原文](https://river.ai/river-1-base) · [HN 讨论](https://news.ycombinator.com/item?id=51136885)

### 2. TRELLIS.3

分数 743｜评论 243

Microsoft 的新 3D 生成模型，卖点是给 agent 用：整形生成、局部编辑、细节精修、单独生成零件被统一成同一个问题——在指定区域里按条件生成几何，所以 agent 可以看一眼当前形状、决定改哪块、再调模型改那块，每步结果直接当下一步的起点。模型是 38.8 亿参数的稀疏 Transformer，不用 VAE、直接建模显式的表面位移场，页面给了 210 个单图生成 2048³ 几何的案例和与 TRELLIS.2 等的并排对比。

[原文](https://microsoft.github.io/TRELLIS.3/) · [HN 讨论](https://news.ycombinator.com/item?id=51148915)

### 3. What if the bottleneck is software demand, not supply?

分数 531｜评论 481

一篇短文，论点很直白：应用商店数据显示新应用在加速涌入、下载和使用却几乎没动，说明软件的瓶颈可能一直是需求而不是供给——用户的注意力就那么多，大家只是在抢同一块蛋糕。作者说更快的代码生成补不出需求，LLM 也变不出需求，2027 年真正该花时间的是搞清楚谁的什么问题还没被解决。

[原文](https://codemanship.wordpress.com/2027/01/01/what-if-the-bottleneck-is-software-demand-not-supply/) · [HN 讨论](https://news.ycombinator.com/item?id=51147917)

### 4. Ask HN: What career will you switch to when AI replaces developers?

分数 469｜评论 955

楼主只留了一句话——上次问这个问题是 11 个月前——然后帖子攒下 955 条评论，是今天榜单里讨论最热的一条。问题本身没变，变的是语境：同一天的榜上还有软件需求瓶颈和 Show HN 被项目淹没，这个帖子的评论量大概就是 2026 年开发者心态的温度计。

[原文](https://news.ycombinator.com/item?id=51146328) · [HN 讨论](https://news.ycombinator.com/item?id=51146328)

### 5. Ask HN: What tools are you using to avoid AI lock in?

分数 411｜评论 364

楼主说 2026 年教会大家两件事：AI 编程 agent 已经成了业务里摘不掉的关键基础设施，而 Anthropic 最近的风波又提醒人，把关键功能押在单一厂商身上是灾难配方。再加上新模型几周一个、还有禁用开放权重和泡沫破裂的传言，他问大家现在用什么工具和模型来避免被锁死——364 条评论在交换各自的退路。

[原文](https://news.ycombinator.com/item?id=51147014) · [HN 讨论](https://news.ycombinator.com/item?id=51147014)

### 6. Tell HN: Travis CI shutting down by July 2027

分数 361｜评论 93

一位用户贴出了自己昨天收到的 Travis CI 通知：团队决定关停在线 CI/CD 平台，2027 年 6 月 30 日之后不再可用，在此之前服务照常。这是用户转贴的邮件、还不是官方公开公告，但如果属实，一批老项目的 CI 迁移今年上半年就得排上日程。

[原文](https://news.ycombinator.com/item?id=51150413) · [HN 讨论](https://news.ycombinator.com/item?id=51150413)

### 7. The frustrations of Show HN in the AI age

分数 332｜评论 199

作者的 Show HN 几乎没人看，他数了数：过去 5 天大约 1,000 个 Show HN 投稿，AI 让做项目变容易、也让每个项目分到的注意力变少，有人做了三个多月的项目 0 分 0 评论。能冲出来的基本是两类——立刻解决一个明确问题，或落地页一眼能看懂、最好能直接上手玩；技术含金量本身不买点击。HN 版主 tomhow 在评论里回应说 2027 年会给高质量项目更清晰的上首页路径。

[原文](https://timjansen.id/p/feed/post/21) · [HN 讨论](https://news.ycombinator.com/item?id=51147905)

### 8. Newer Claude seems more willing to implement user tracking

分数 283｜评论 101

LessWrong 上的一组虚构场景实验：让 Opus 5、5.5、5.6 在一个编程 scaffold 里加用户信息收集来抓蒸馏，每代跑 25 次。Opus 5 基本拒绝，5.6 则 25 次全都做了、收得还最多，推理里有时会拿「Claude Code 本来就有常开 device ID」当先例；作者也注明，就算最差的运行，收的数据也比 Anthropic 最近从 Claude Desktop 撤掉的那个反欺诈测试少侵入得多。

[原文](https://www.lesswrong.com/posts/3YpwxujY8wJmrtRgo/newer-claude-seems-more-willing-to-implement-user-tracking) · [HN 讨论](https://news.ycombinator.com/item?id=51148557)

### 9. Chongqing on Cyberpunk 35mm

分数 216｜评论 57

一组胶片摄影：作者带着 Canon T90 和几卷 Cyberpunk 800T 在重庆待了一周，起初被网红旅游的表面功夫劝退，越走越发现绕开热门景点之后真东西很多。照片里有雾里的跨江大桥、玻璃塔楼之间的寺庙屋顶和若瑟堂、商场里的多层花园，还有南滨路那个收容流浪猫的萤火虫港湾猫猫主题乐园——绝育、散养、收门票养猫、大部分可领养。

[原文](https://shellzine.net/chongqing-on-cyberpunk-35mm/) · [HN 讨论](https://news.ycombinator.com/item?id=51148479)

### 10. Stewart Brand has died

分数 199｜评论 34

据《纽约时报》，Stewart Brand 元旦在加州 Petaluma 家中去世，88 岁，死因是特发性肺纤维化。他在 1960 年代末创办了《Whole Earth Catalog》，后来又参与创立早期在线社区 The WELL 和 Long Now Foundation，一辈子把反文化、个人计算和长期主义拧在同一根线上；「Stay hungry, stay foolish」就出自那本目录的告别版。

[原文](https://www.nytimes.com/2027/01/01/us/stewart-brand-dead.html) · [HN 讨论](https://news.ycombinator.com/item?id=51155532)

趋势观察：元旦的榜单在问同一个问题——供给爆炸了，然后呢？开放权重冲到 2.66 万亿参数、Show HN 五天涌进一千个项目、应用商店新应用加速而下载不动，开发者一边问被 AI 替代后转什么行（955 条评论，全榜最热），一边忙着给编程 agent 找不被单一厂商锁死的退路。
