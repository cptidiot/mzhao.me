---
section: hacker-news
section_name: Hacker News
date: "2026-12-26 20:59:19 -0800"
title: "HN Daily Top 10 — 2026-12-26"
excerpt: "「人人都在造、没人再用」以 1,496 分登顶，Epoch 量出前沿 AI 晚约 11 个月落到笔记本上；Proxmox 爆出 2013 年埋下的 root 漏洞，Google 则开始把 Bazel 从 Java 搬去 Rust。"
items:
  - title: "Tell HN: Everyone is building something and no one is using anything"
    summary: "本期以断层式差距登顶的站内帖：发帖人说软件现在是严重的供需失衡，每天有成千上万个不是「slop」的认真项目发布，却几乎没人真的去装、去用。原本是某个小圈子受众的人，如今全在做自己的东西，彼此也没空去试别人的；他认为代码不缺、缺的是方向和带头的人，建议 agent 先给用户一份多选题、由更大的组织来定义任务，让 token 至少花出点价值。1066 条评论说明这话戳中了很多人。 1496 分、1066 条评论。"
    stat: "1496 分 · 1066 评论"
    url: "https://news.ycombinator.com/item?id=51061881"
    time: "12-26 07:10"
    link_label: "HN 原帖"
  - title: "Frontier AI arrives in laptop-sized open models approximately 11 months later"
    summary: "Epoch AI 用自家 ECI 指数量出一条挺稳的规律：400 亿参数以下、能跑在 48GB Mac 上的开源权重模型，平均晚 11.2 个月追平前沿模型当时的水平（90% 置信区间 9.8–12.2 个月），按这个趋势 2027 年年中就能在笔记本上跑到 Claude Fable 5 级别。但分项差距很大：agentic 编程和 STEM 推理只落后约 5–7 个月，离线事实记忆（SimpleQA Verified）却落后约 28 个月。 889 分、366 条评论。"
    stat: "889 分 · 366 评论"
    url: "https://epoch.ai/data-insights/laptop-open-models-eci-gap"
    time: "12-26 08:19"
    link_label: "原文"
  - title: "The bitter lesson of biology: Compute doesn’t always win"
    summary: "Aaron Feller 反驳「AI 五到十年治愈大多数疾病」的说法：Rich Sutton 的苦涩教训在围棋和 NLP 成立，是因为那里规则精确、数据免费，而生物学两样都没有——约两万个蛋白编码基因里研究透的只有约两千个，真实数据点只能在湿实验室里一个个合成、测量，肿瘤临床前候选药进到人身上成功的不到 8%。AlphaFold 这类 scaling 成功案例，恰恰都发生在大数据早就现成的地方。 324 分、350 条评论。"
    stat: "324 分 · 350 评论"
    url: "https://aaronfeller.substack.com/p/the-bitter-lesson-of-biology"
    time: "12-26 06:51"
    link_label: "原文"
  - title: "Pill designed to remove radioactive metals well tolerated in first human trial"
    summary: "首个用来排出体内放射性金属的口服药 HOPO 14-1 完成了 I 期人体试验：42 名健康成人单次服药 100–7,500 mg，没有严重不良事件，副作用主要是高剂量下的腹泻、呕吐和胃部不适，都自行消退。现有唯一获批的 DTPA 要静脉注射或雾化吸入、还不能用于铀污染；能口服的版本如果后续顺利，大规模应急时才真正发得下去。 281 分、69 条评论。"
    stat: "281 分 · 69 评论"
    url: "https://www.michiganmedicine.org/health-lab/pill-designed-remove-radioactive-metals-well-tolerated-first-human-trial"
    time: "12-25 16:31"
    link_label: "原文"
  - title: "Roughly Here: Finds where you are from network delay alone"
    summary: "一个只靠网络延迟猜你位置的网页：浏览器给全球公共服务器发请求计时，光在光纤里跑不快于光速，每次往返时间就给「你离它最远多远」划了一条硬边界，所有边界交叠剩下的就是你的大致区域，全程不用 GPS、也不查 IP 地理库。精度就别太当真了——路由绕路、VPN 和移动网络都会把估计拉偏，评论里误差从几十公里到上千公里都有；作者自己也说这只是出于好奇的估计。 262 分、110 条评论。"
    stat: "262 分 · 110 评论"
    url: "https://roughlyhere.com/"
    time: "12-25 12:55"
    link_label: "原文"
  - title: "Pebble mosaic found at the school where Aristotle taught Alexander the Great"
    summary: "希腊北部 Mieza——亚里士多德教少年亚历山大的学校——挖出一块 150 平方米的卵石马赛克地面，公元前 4 世纪中叶的作品，希腊文化部称它是古典时代同类地面里最大、也最精美的一批。中心是金黄色花萼里的白花，周围按严格布局展开百合、玫瑰、鸢尾等花卉，四角各有一个半人半花的形象；它铺在约 240 平方米的宴会厅里，靠一层深厚的土和瓦砾躲过了罗马军队的破坏。 198 分、50 条评论。"
    stat: "198 分 · 50 评论"
    url: "https://archaeologymag.com/2026/12/pebble-mosaic-found-at-the-school-mieza-greece/"
    time: "12-25 22:07"
    link_label: "原文"
  - title: "Proxmox VE flaw lets container console users run commands as root on the host"
    summary: "CVE-2026-157312，CVSS 9.9：只要有某个容器的 VM.Console 权限、容器里的 shell 和到 8006/3128 端口的网络，就能给以 root 运行的 spiceterm 发一个超大屏幕尺寸，让 32 位整数溢出、缓冲区只分配 2,304 个格子却以为自己有七千万列，再用控制台输出往缓冲区外写，拿到宿主机 root。这个溢出 2013 年就埋下了；Proxmox 已在 12 月 22 日用 spiceterm 3.4.3 修掉，但 VE 8 今年 8 月已停止支持、没找到修复包，自托管的人值得今晚就查一下版本。 167 分、77 条评论。"
    stat: "167 分 · 77 评论"
    url: "https://www.stepsecurity.io/blog/proxmox-cve-2026-157312-spiceterm-console-root"
    time: "12-26 09:35"
    link_label: "原文"
  - title: "Project Skymetal: Incrementally Porting Bazel from Java to Rust"
    summary: "Google 公开了把 Bazel 从 Java 渐进移植到 Rust 的计划 Skymetal：二十年的 JVM 在大型 monorepo 上撞到了内存模型的天花板——对象开销、指针密集的对象图、每次构建数百 GB 临时分配、GC 暂停和启动预热。早期原型瞄准峰值内存省 50% 以上、远程缓存命中的构建 CPU 和墙钟时间省 25% 以上；终点是把 JVM 彻底拿掉，但不搞大爆炸重写，Java 实现会一直当对照组，每块移植都挂在分级 feature flag 后面灰度。 164 分、30 条评论。"
    stat: "164 分 · 30 评论"
    url: "https://github.com/bazelbuild/bazel/issues/32824"
    time: "12-25 11:02"
    link_label: "原文"
  - title: "UK Pirate Radio – Archive of British pirate radio stations"
    summary: "一个独立档案站，收了 1,400 家英国海盗电台，从 1960 年代的海上电台船一路到 2010 年代的塔楼屋顶和网络电台，可以按年代、地区或曲风（soul、acid house、jungle、UK garage、grime）逛，伦敦一地就占 598 家。站里还打捞了 2000 年代初 y2kpirates 论坛的 Wayback 存档——当年圈子里聊设备、查抄和谁在哪个频率的地方——并按电台和年份索引了听众当年录下来的磁带。 158 分、42 条评论。"
    stat: "158 分 · 42 评论"
    url: "https://ukpirateradio.co.uk/"
    time: "12-26 12:44"
    link_label: "原文"
  - title: "London's facial recognition cameras blur the lines between security and privacy"
    summary: "伦敦警察厅要在新年启用固定式的实时人脸识别摄像头：Leicester Square 的路口已经装了三台，唐人街附近还要再装三台，路人的脸会被实时拿去和名单比对。警方拿数字说话——今年早些时候南伦敦六个月试点里，用到这套设备的行动抓了 173 人，2024 年以来归功于人脸识别的逮捕近 3,000 起；法律观察者和隐私团体则警告，英国法律已经跟不上街上的技术了，而伦敦本来就约有每千人 13 台摄像头。 153 分、167 条评论。"
    stat: "153 分 · 167 评论"
    url: "https://www.cnn.com/2026/12/24/europe/london-facial-recognition-cameras-surveillance-intl-gbr"
    time: "12-26 03:10"
    link_label: "原文"
---
HN Daily Top 10 — 2026-12-26

来源：Hacker News 官方 API｜抓取时间：2026-12-26 20:59 America/Los_Angeles（取当时排名前 30 条，排除 deleted/dead 后按 score 选 Top 10）

### 1. Tell HN: Everyone is building something and no one is using anything

分数 1496｜评论 1066

本期以断层式差距登顶的站内帖：发帖人说软件现在是严重的供需失衡，每天有成千上万个不是「slop」的认真项目发布，却几乎没人真的去装、去用。原本是某个小圈子受众的人，如今全在做自己的东西，彼此也没空去试别人的；他认为代码不缺、缺的是方向和带头的人，建议 agent 先给用户一份多选题、由更大的组织来定义任务，让 token 至少花出点价值。1066 条评论说明这话戳中了很多人。

[HN 原帖与讨论](https://news.ycombinator.com/item?id=51061881)

### 2. Frontier AI arrives in laptop-sized open models approximately 11 months later

分数 889｜评论 366

Epoch AI 用自家 ECI 指数量出一条挺稳的规律：400 亿参数以下、能跑在 48GB Mac 上的开源权重模型，平均晚 11.2 个月追平前沿模型当时的水平（90% 置信区间 9.8–12.2 个月），按这个趋势 2027 年年中就能在笔记本上跑到 Claude Fable 5 级别。但分项差距很大：agentic 编程和 STEM 推理只落后约 5–7 个月，离线事实记忆（SimpleQA Verified）却落后约 28 个月。

[原文](https://epoch.ai/data-insights/laptop-open-models-eci-gap) · [HN 讨论](https://news.ycombinator.com/item?id=51062875)

### 3. The bitter lesson of biology: Compute doesn’t always win

分数 324｜评论 350

Aaron Feller 反驳「AI 五到十年治愈大多数疾病」的说法：Rich Sutton 的苦涩教训在围棋和 NLP 成立，是因为那里规则精确、数据免费，而生物学两样都没有——约两万个蛋白编码基因里研究透的只有约两千个，真实数据点只能在湿实验室里一个个合成、测量，肿瘤临床前候选药进到人身上成功的不到 8%。AlphaFold 这类 scaling 成功案例，恰恰都发生在大数据早就现成的地方。

[原文](https://aaronfeller.substack.com/p/the-bitter-lesson-of-biology) · [HN 讨论](https://news.ycombinator.com/item?id=51061657)

### 4. Pill designed to remove radioactive metals well tolerated in first human trial

分数 281｜评论 69

首个用来排出体内放射性金属的口服药 HOPO 14-1 完成了 I 期人体试验：42 名健康成人单次服药 100–7,500 mg，没有严重不良事件，副作用主要是高剂量下的腹泻、呕吐和胃部不适，都自行消退。现有唯一获批的 DTPA 要静脉注射或雾化吸入、还不能用于铀污染；能口服的版本如果后续顺利，大规模应急时才真正发得下去。

[原文](https://www.michiganmedicine.org/health-lab/pill-designed-remove-radioactive-metals-well-tolerated-first-human-trial) · [HN 讨论](https://news.ycombinator.com/item?id=51055663)

### 5. Roughly Here: Finds where you are from network delay alone

分数 262｜评论 110

一个只靠网络延迟猜你位置的网页：浏览器给全球公共服务器发请求计时，光在光纤里跑不快于光速，每次往返时间就给「你离它最远多远」划了一条硬边界，所有边界交叠剩下的就是你的大致区域，全程不用 GPS、也不查 IP 地理库。精度就别太当真了——路由绕路、VPN 和移动网络都会把估计拉偏，评论里误差从几十公里到上千公里都有；作者自己也说这只是出于好奇的估计。

[原文](https://roughlyhere.com/) · [HN 讨论](https://news.ycombinator.com/item?id=51053815)

### 6. Pebble mosaic found at the school where Aristotle taught Alexander the Great

分数 198｜评论 50

希腊北部 Mieza——亚里士多德教少年亚历山大的学校——挖出一块 150 平方米的卵石马赛克地面，公元前 4 世纪中叶的作品，希腊文化部称它是古典时代同类地面里最大、也最精美的一批。中心是金黄色花萼里的白花，周围按严格布局展开百合、玫瑰、鸢尾等花卉，四角各有一个半人半花的形象；它铺在约 240 平方米的宴会厅里，靠一层深厚的土和瓦砾躲过了罗马军队的破坏。

[原文](https://archaeologymag.com/2026/12/pebble-mosaic-found-at-the-school-mieza-greece/) · [HN 讨论](https://news.ycombinator.com/item?id=51057952)

### 7. Proxmox VE flaw lets container console users run commands as root on the host

分数 167｜评论 77

CVE-2026-157312，CVSS 9.9：只要有某个容器的 VM.Console 权限、容器里的 shell 和到 8006/3128 端口的网络，就能给以 root 运行的 spiceterm 发一个超大屏幕尺寸，让 32 位整数溢出、缓冲区只分配 2,304 个格子却以为自己有七千万列，再用控制台输出往缓冲区外写，拿到宿主机 root。这个溢出 2013 年就埋下了；Proxmox 已在 12 月 22 日用 spiceterm 3.4.3 修掉，但 VE 8 今年 8 月已停止支持、没找到修复包，自托管的人值得今晚就查一下版本。

[原文](https://www.stepsecurity.io/blog/proxmox-cve-2026-157312-spiceterm-console-root) · [HN 讨论](https://news.ycombinator.com/item?id=51063954)

### 8. Project Skymetal: Incrementally Porting Bazel from Java to Rust

分数 164｜评论 30

Google 公开了把 Bazel 从 Java 渐进移植到 Rust 的计划 Skymetal：二十年的 JVM 在大型 monorepo 上撞到了内存模型的天花板——对象开销、指针密集的对象图、每次构建数百 GB 临时分配、GC 暂停和启动预热。早期原型瞄准峰值内存省 50% 以上、远程缓存命中的构建 CPU 和墙钟时间省 25% 以上；终点是把 JVM 彻底拿掉，但不搞大爆炸重写，Java 实现会一直当对照组，每块移植都挂在分级 feature flag 后面灰度。

[原文](https://github.com/bazelbuild/bazel/issues/32824) · [HN 讨论](https://news.ycombinator.com/item?id=51052680)

### 9. UK Pirate Radio – Archive of British pirate radio stations

分数 158｜评论 42

一个独立档案站，收了 1,400 家英国海盗电台，从 1960 年代的海上电台船一路到 2010 年代的塔楼屋顶和网络电台，可以按年代、地区或曲风（soul、acid house、jungle、UK garage、grime）逛，伦敦一地就占 598 家。站里还打捞了 2000 年代初 y2kpirates 论坛的 Wayback 存档——当年圈子里聊设备、查抄和谁在哪个频率的地方——并按电台和年份索引了听众当年录下来的磁带。

[原文](https://ukpirateradio.co.uk/) · [HN 讨论](https://news.ycombinator.com/item?id=51066416)

### 10. London's facial recognition cameras blur the lines between security and privacy

分数 153｜评论 167

伦敦警察厅要在新年启用固定式的实时人脸识别摄像头：Leicester Square 的路口已经装了三台，唐人街附近还要再装三台，路人的脸会被实时拿去和名单比对。警方拿数字说话——今年早些时候南伦敦六个月试点里，用到这套设备的行动抓了 173 人，2024 年以来归功于人脸识别的逮捕近 3,000 起；法律观察者和隐私团体则警告，英国法律已经跟不上街上的技术了，而伦敦本来就约有每千人 13 台摄像头。

[原文](https://www.cnn.com/2026/12/24/europe/london-facial-recognition-cameras-surveillance-intl-gbr) · [HN 讨论](https://news.ycombinator.com/item?id=51059804)

趋势观察：圣诞后第一天的榜单，主线是「生产过剩和它的反作用」——1,496 分的榜首帖说人人都在造、没人再用，紧接着 Epoch 就量出前沿 AI 只要 11 个月就会落到笔记本上，供给只会更便宜。剩下值得动手的只有一条：Proxmox 那个 2013 年埋下的 root 漏洞，自托管的人该升级了；Bazel 往 Rust 搬和生物学那篇苦涩教训，则是同一枚硬币的两面——一个领域算力还在涨价，另一个领域数据根本买不到。
