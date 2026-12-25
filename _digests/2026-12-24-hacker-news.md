---
section: hacker-news
section_name: Hacker News
date: "2026-12-24 20:59:19 -0800"
title: "HN Daily Top 10 — 2026-12-24"
excerpt: "字体操作系统 Shellvetica 连庄，开放 AI 阵营组联盟进华盛顿、黄仁勋宣布 Nvidia 做前沿模型；荷兰法院禁售 Meta 智能眼镜，anacron 被曝藏后门。"
items:
  - title: "Shellvetica"
    summary: "连续第二天登顶：一个完全跑在字体里的 Unix-like 操作系统，靠 TrueType shaping 执行，整页没有 JavaScript。装上字体后在文本编辑器里输入「$ 」加命令，就能用 cut、grep、ed 等工具并遵守文件权限约定；官网提醒超过 20 行的长会话可能因编辑器限制耗尽内存。 1355 分、165 条评论。"
    stat: "1355 分 · 165 评论"
    url: "https://eieio.games/shellvetica/"
    time: "12-23 09:13"
    link_label: "原文"
  - title: "Open-source AI backers are organizing for a Washington fight"
    summary: "Semafor 原文本次抓取被挡，以下据二手摘要。Hugging Face CEO Clément Delangue、Mozilla、Finney Foundation 等组成松散联盟，准备给新一届国会做简报、对抗资金充足的闭源大实验室，首个靶子是 TRACE Act——它要求平台核实上传或下载某些对手国 AI 模型者的身份。 1245 分、432 条评论。"
    stat: "1245 分 · 432 评论"
    url: "https://www.semafor.com/article/12/23/2026/open-source-ai-backers-are-organizing-for-a-washington-fight"
    time: "12-23 11:17"
    link_label: "原文"
  - title: "Jensen Huang says Nvidia will now be a frontier AI model company"
    summary: "黄仁勋在 No Priors 播客上说 Nvidia 要成为前沿 AI 模型公司，数了 Nemotron、Cosmos、Groot、Alpamayo、BioNeMo 五条开放模型线，称除语言外其余领域 Nvidia 都在定义前沿。语言走联盟路线：Nvidia 做基础核心，Perplexity、Mistral、Cognition 等再微调，目标是贴近前沿、靠 post-training 赢下专门场景。 1135 分、694 条评论。"
    stat: "1135 分 · 694 评论"
    url: "https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda"
    time: "12-24 03:33"
    link_label: "原文"
  - title: "Tell HN: Merry Christmas"
    summary: "HN 站内帖，没有外部原文，节日祝福本身就是技术活：作者贴出一份 UM66T 圣诞音乐芯片的 melody ROM 重构转储，据 Ken Shirriff 对这颗 1980 年代小芯片的逆向文章。每个音符 6 bits，三首曲子是 Jingle Bells、Santa Claus Is Coming to Town 和 We Wish You a Merry Christmas，末尾还附重构的音阶 ROM。 1071 分、339 条评论。"
    stat: "1071 分 · 339 评论"
    url: "https://news.ycombinator.com/item?id=51039205"
    time: "12-24 07:58"
    link_label: "HN 原帖"
  - title: "Getting Started with Open Models"
    summary: "一份 opinionated 的开放权重模型上手指南，先拆开 harness、模型和推理 API 三层，再给最短路径：大模型走 OpenRouter，harness 从 OpenCode 开始，想看接近前沿的效果试 Kimi K3，日常用 DeepSeek 或 GLM 的 Flash 档。本地路线推 LM Studio，并提醒开放权重不等于跑得动，前沿级模型要的机器是六到七位数。 854 分、120 条评论。"
    stat: "854 分 · 120 评论"
    url: "https://gist.github.com/abalashov/8d0dcc9f036381b235c0e229541b78c0"
    time: "12-21 06:59"
    link_label: "原文"
  - title: "Dutch court orders Meta to halt sales of smart glasses in the Netherlands"
    summary: "Reuters 报道，阿姆斯特丹地方法院下令 Meta 立即停售荷兰的智能眼镜，并禁止处理荷兰居民的录像或拿去训练 AI，1 月 18 日起违规每天罚 10 万欧元、上限 1000 万。法院认为隐蔽设计加不够可靠的录像灯让偷拍太容易，驳回了「滥用该由用户负责」的辩护；这是本期评论最多的一条。 734 分、1047 条评论。"
    stat: "734 分 · 1047 评论"
    url: "https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/"
    time: "12-24 03:23"
    link_label: "原文"
  - title: "An Arm Hackintosh with a Metal driver for AMD RDNA3 GPUs"
    summary: "Jeff Geerling 让一台 128 核 Ampere Altra Max 的 System76 Thelio Astra 原生启动 macOS 27，内核改动后用到 126 核，还自写了 Windfall 这个 Arm 版 Metal 驱动，支持部分 AMD RDNA3 卡，他测到 RX 6700 XT 的 Metal 计算胜过 M4 Pro。代价也写得很清楚：Apple 不支持、要关 SIP，Messages、Apple TV、Apple Music 目前还跑不起来。 453 分、212 条评论。"
    stat: "453 分 · 212 评论"
    url: "https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/"
    time: "12-24 07:42"
    link_label: "原文"
  - title: "Backdoor in upstream anacron since Dec 2025"
    summary: "Google Security 审计 Debian 包时发现 anacron 2.3-46 到 2.3-53 里藏了后门，就埋在一次给文件加哈希校验的 bug 修复里，而那个 bug 还是提交者自己报的。它只认一个特定哈希的 4KB 载荷并以 root 运行，载荷本体未知、推测是 stager；团队已在 12 月 23 日通知 Debian 安全组。 415 分、112 条评论。"
    stat: "415 分 · 112 评论"
    url: "https://www.openwall.com/lists/oss-security/2026/12/24/12"
    time: "12-24 11:48"
    link_label: "原文"
  - title: "Show HN: I rebuilt 5.3 km of the Berlin Wall in 3D, with its 1984 graffiti"
    summary: "页面本身只有一句说明：这是 1984 年 6 月柏林墙西侧 5.3 公里的 3D 重建，涂鸦都放在它们当年实际的位置上。制作方法页面文本里没交代，想看细节得进站里逛，或看 HN 评论里作者的回复。 236 分、88 条评论。"
    stat: "236 分 · 88 评论"
    url: "https://mackgrenfell.com/berlin-wall"
    time: "12-24 03:07"
    link_label: "原文"
  - title: "New technology can diagnose four deadly diseases in an hour with little blood"
    summary: "圣母大学 Hsueh-Chia Chang 团队的平台用 10 微升血、一小时内筛四种病：结直肠癌、胶质母细胞瘤、胰腺癌和阿尔茨海默病，靠一面带抗体一面荧光的 immunojanus 颗粒抓外泌体上的疾病蛋白。盲测只用了 87 份血浆样本，四种病准确率 90%–99%，技术已申请专利、论文发在 Nature Biomedical Engineering。 233 分、105 条评论。"
    stat: "233 分 · 105 评论"
    url: "https://conductorshare.nd.edu/news/new-technology-can-diagnose-four-deadly-diseases-in-an-hour/"
    time: "12-24 02:20"
    link_label: "原文"
---

HN Daily Top 10 — 2026-12-24

来源：Hacker News 官方 API｜抓取时间：2026-12-24 20:59 America/Los_Angeles（取当时排名前 30 条，排除 deleted/dead 后按 score 选 Top 10）

### 1. Shellvetica

分数 1355｜评论 165

连续第二天登顶：一个完全跑在字体里的 Unix-like 操作系统，靠 TrueType shaping 执行，整页没有 JavaScript。装上字体后在文本编辑器里输入「$ 」加命令，就能用 cut、grep、ed 等工具并遵守文件权限约定；官网提醒超过 20 行的长会话可能因编辑器限制耗尽内存。

[原文](https://eieio.games/shellvetica/) · [HN 讨论](https://news.ycombinator.com/item?id=51025885)

### 2. Open-source AI backers are organizing for a Washington fight

分数 1245｜评论 432

Semafor 原文本次抓取被挡，以下据二手摘要。Hugging Face CEO Clément Delangue、Mozilla、Finney Foundation 等组成松散联盟，准备给新一届国会做简报、对抗资金充足的闭源大实验室，首个靶子是 TRACE Act——它要求平台核实上传或下载某些对手国 AI 模型者的身份。

[原文](https://www.semafor.com/article/12/23/2026/open-source-ai-backers-are-organizing-for-a-washington-fight) · [HN 讨论](https://news.ycombinator.com/item?id=51027595)

### 3. Jensen Huang says Nvidia will now be a frontier AI model company

分数 1135｜评论 694

黄仁勋在 No Priors 播客上说 Nvidia 要成为前沿 AI 模型公司，数了 Nemotron、Cosmos、Groot、Alpamayo、BioNeMo 五条开放模型线，称除语言外其余领域 Nvidia 都在定义前沿。语言走联盟路线：Nvidia 做基础核心，Perplexity、Mistral、Cognition 等再微调，目标是贴近前沿、靠 post-training 赢下专门场景。

[原文](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) · [HN 讨论](https://news.ycombinator.com/item?id=51036170)

### 4. Tell HN: Merry Christmas

分数 1071｜评论 339

HN 站内帖，没有外部原文，节日祝福本身就是技术活：作者贴出一份 UM66T 圣诞音乐芯片的 melody ROM 重构转储，据 Ken Shirriff 对这颗 1980 年代小芯片的逆向文章。每个音符 6 bits，三首曲子是 Jingle Bells、Santa Claus Is Coming to Town 和 We Wish You a Merry Christmas，末尾还附重构的音阶 ROM。

[HN 原帖与讨论](https://news.ycombinator.com/item?id=51039205)

### 5. Getting Started with Open Models

分数 854｜评论 120

一份 opinionated 的开放权重模型上手指南，先拆开 harness、模型和推理 API 三层，再给最短路径：大模型走 OpenRouter，harness 从 OpenCode 开始，想看接近前沿的效果试 Kimi K3，日常用 DeepSeek 或 GLM 的 Flash 档。本地路线推 LM Studio，并提醒开放权重不等于跑得动，前沿级模型要的机器是六到七位数。

[原文](https://gist.github.com/abalashov/8d0dcc9f036381b235c0e229541b78c0) · [HN 讨论](https://news.ycombinator.com/item?id=50991550)

### 6. Dutch court orders Meta to halt sales of smart glasses in the Netherlands

分数 734｜评论 1047

Reuters 报道，阿姆斯特丹地方法院下令 Meta 立即停售荷兰的智能眼镜，并禁止处理荷兰居民的录像或拿去训练 AI，1 月 18 日起违规每天罚 10 万欧元、上限 1000 万。法院认为隐蔽设计加不够可靠的录像灯让偷拍太容易，驳回了「滥用该由用户负责」的辩护；这是本期评论最多的一条。

[原文](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) · [HN 讨论](https://news.ycombinator.com/item?id=51036098)

### 7. An Arm Hackintosh with a Metal driver for AMD RDNA3 GPUs

分数 453｜评论 212

Jeff Geerling 让一台 128 核 Ampere Altra Max 的 System76 Thelio Astra 原生启动 macOS 27，内核改动后用到 126 核，还自写了 Windfall 这个 Arm 版 Metal 驱动，支持部分 AMD RDNA3 卡，他测到 RX 6700 XT 的 Metal 计算胜过 M4 Pro。代价也写得很清楚：Apple 不支持、要关 SIP，Messages、Apple TV、Apple Music 目前还跑不起来。

[原文](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) · [HN 讨论](https://news.ycombinator.com/item?id=51039008)

### 8. Backdoor in upstream anacron since Dec 2025

分数 415｜评论 112

Google Security 审计 Debian 包时发现 anacron 2.3-46 到 2.3-53 里藏了后门，就埋在一次给文件加哈希校验的 bug 修复里，而那个 bug 还是提交者自己报的。它只认一个特定哈希的 4KB 载荷并以 root 运行，载荷本体未知、推测是 stager；团队已在 12 月 23 日通知 Debian 安全组。

[原文](https://www.openwall.com/lists/oss-security/2026/12/24/12) · [HN 讨论](https://news.ycombinator.com/item?id=51041924)

### 9. Show HN: I rebuilt 5.3 km of the Berlin Wall in 3D, with its 1984 graffiti

分数 236｜评论 88

页面本身只有一句说明：这是 1984 年 6 月柏林墙西侧 5.3 公里的 3D 重建，涂鸦都放在它们当年实际的位置上。制作方法页面文本里没交代，想看细节得进站里逛，或看 HN 评论里作者的回复。

[原文](https://mackgrenfell.com/berlin-wall) · [HN 讨论](https://news.ycombinator.com/item?id=51035998)

### 10. New technology can diagnose four deadly diseases in an hour with little blood

分数 233｜评论 105

圣母大学 Hsueh-Chia Chang 团队的平台用 10 微升血、一小时内筛四种病：结直肠癌、胶质母细胞瘤、胰腺癌和阿尔茨海默病，靠一面带抗体一面荧光的 immunojanus 颗粒抓外泌体上的疾病蛋白。盲测只用了 87 份血浆样本，四种病准确率 90%–99%，技术已申请专利、论文发在 Nature Biomedical Engineering。

[原文](https://conductorshare.nd.edu/news/new-technology-can-diagnose-four-deadly-diseases-in-an-hour/) · [HN 讨论](https://news.ycombinator.com/item?id=51035653)

趋势观察：圣诞夜的榜单一半是开放 AI 的政治与实操——华盛顿组联盟、黄仁勋宣布做前沿模型、开放模型上手指南连着上；另一半还是 HN 的老本行，字体操作系统、Arm Hackintosh 和芯片 ROM 里的圣诞歌抢分，而 anacron 后门提醒大家供应链审计没法放假。
