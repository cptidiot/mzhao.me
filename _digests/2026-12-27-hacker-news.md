---
section: hacker-news
section_name: Hacker News
date: "2026-12-27 20:59:31 -0800"
title: "HN Daily Top 10 — 2026-12-27"
excerpt: "榜首在担心前沿实验室抽梯子，第三名就爆出 Claude Desktop 的加密设备检查；SHA-512 削减版被推进到 38 步实际碰撞，Nvidia 则吃掉了全球 EUV 产能的 6–9%。"
items:
  - title: "Pulling up the ladder, locking down the future"
    summary: "Josh Strange 认为 Anthropic 和 OpenAI 正在以安全为名收紧前沿模型：不许拿模型做竞品或预训练，网络安全等更少受限的能力只留给受信伙伴和内部。他担心下一步会轮到开放权重模型，结论是开放模型才是普通用户保留计算自由的出路。 1247 分、562 条评论。"
    stat: "1247 分 · 562 评论"
    url: "https://joshstrange.com/2026/12/27/pulling-up-the-ladder-locking-down-the-future/"
    time: "12-27 07:02"
    link_label: "原文"
  - title: "New Collision Attacks on SHA-512"
    summary: "清华团队在 Cryptology ePrint 上给出削减步数 SHA-512 的新碰撞攻击：37 和 38 步首次做到实际的标准 IV 碰撞，复杂度约 2^52.39 和 2^53.58 次压缩，39 步的理论攻击也降到约 2^93.01。这还不是攻破完整 SHA-512，价值在于量清它还剩多少安全余量。 579 分、176 条评论。"
    stat: "579 分 · 176 评论"
    url: "https://eprint.iacr.org/2026/3595"
    time: "12-27 03:10"
    link_label: "原文"
  - title: "Anthropic engineer confirms putting a trojan in Claude Desktop"
    summary: "HN 标题用了 trojan，但可核实的内容没那么实：逆向报告称 Claude Desktop 内置加密的 umber-finch.bin，服务器下发密钥后能做设备检查并加密回传，HN 评论为这算木马还是设备指纹吵了起来。据多家转述，Addy Osmani 回应说这是对部分账号抓账号农场和转卖访问的测试、没读聊天、已经关停；原帖我未能直接打开。 521 分、145 条评论。"
    stat: "521 分 · 145 评论"
    url: "https://twitter.com/addyosmani/status/2137276318526148657"
    time: "12-27 18:32"
    link_label: "原文"
  - title: "JSON Huang: an algorithm for parsing JSON on GPUs"
    summary: "系列第一篇把看似天生顺序的 JSON 解析拆成 GPU 并行原语：先用 map、monoid 和 prefix scan 判断每个字节是否在字符串里，再分六步建 token tape 并校验语法。实现基于作者的 Rust 库 pleasant；和 simdjson 的基准还没发，作者只说本地优化很有希望。 521 分、92 条评论。"
    stat: "521 分 · 92 评论"
    url: "http://chunkofcoal.com/posts/gpu-json/"
    time: "12-27 08:51"
    link_label: "原文"
  - title: "Asahi Linux Progress Linux 7.4"
    summary: "Linux 7.4 周期里 Asahi 提交了 M5 家族的初始 DeviceTree（能启动到 framebuffer）和 M3 的 CPU 工作点信息，还修了 M1 Air/Pro 在 96 kHz 下 speakersafetyd 崩溃的时钟边沿问题。更贴近日常的是触控板：驱动开始用固件报告的手掌接触数据，默认防误触大幅改善，Taptic Engine 驱动也为 Force Touch 铺了路。 480 分、193 条评论。"
    stat: "480 分 · 193 评论"
    url: "https://asahilinux.org/2026/12/progress-report-7-4/"
    time: "12-27 02:13"
    link_label: "原文"
  - title: "Nvidia's AI chips use 6–9% of world EUV capacity, up from 1% in 2023"
    summary: "Epoch AI 估计 Nvidia 旗舰 AI 芯片在 2026 年吃掉了全球 EUV 光刻产能的 6–9%，2023 年还只有约 1%，逻辑 die 和 HBM 都算在内。要注意口径：曝光按比销售早两个季度推算，2026 年第二季度往后的数字部分或全部基于销量预测。 379 分、300 条评论。"
    stat: "379 分 · 300 评论"
    url: "https://epoch.ai/data-insights/nvidia-euv-capacity-share"
    time: "12-27 05:29"
    link_label: "原文"
  - title: "I spent 4 days trying to fake a human mouse"
    summary: "作者从直线和 Bézier 曲线一路做到 minimum jerk 加 Fitts 定律，才发现难点不在轨迹形状而在速度：真人会猛加速、早刹车，再叠一个修正的小鼓包，而且每次都不一样。他还拆了复用 2,356 条真人录制的 cursory，十秒左右就能在 61% 的生成轨迹里找回原始录制。 366 分、108 条评论。"
    stat: "366 分 · 108 评论"
    url: "https://sylvestre.dev/blog/human-mouse-movement"
    time: "12-24 02:27"
    link_label: "原文"
  - title: "Tinyapps.org: catalog of <1.44MB software for Windows and Mac"
    summary: "一个老牌小软件目录，收的主要是 Windows 上小而精的程序，分类有网络、文本、图形、系统、文件、Palm OS 和 macOS。站点自己说它现在主要是不定期更新的技术博客和文档库，适合当怀旧兼工具考古来逛。 356 分、74 条评论。"
    stat: "356 分 · 74 评论"
    url: "https://tinyapps.org/"
    time: "12-27 05:45"
    link_label: "原文"
  - title: "New stool test detects 90% of colorectal cancer cases"
    summary: "日内瓦大学团队用机器学习建了首个全面的人类肠道菌亚种目录，只凭粪便样本里的细菌信息就检出了 90% 的结直肠癌病例，接近结肠镜的 94%，成果发在 Cell Host & Microbe。它还不是现成筛查产品：临床试验正在组织，定位也是先筛一遍、阳性再做结肠镜确认。 338 分、129 条评论。"
    stat: "338 分 · 129 评论"
    url: "https://www.sciencedaily.com/releases/2026/12/261220230524.htm"
    time: "12-27 10:46"
    link_label: "原文"
  - title: "He was one of the world’s most wanted men, so he bought a west African country"
    summary: "这是 9 月《经济学人》1843 的长篇调查，Pulitzer Center 支持：报道称荷兰逃犯 Jos Leijdekkers 自 2022 年底在塞拉利昂经营可卡因网络，并受总统身边人士保护，总统府、警方和军方当时都没回应。HN 评论补充了后续：悬赏已涨到 200 万欧元，塞拉利昂总统本月也基本承认他在境内。 329 分、177 条评论。"
    stat: "329 分 · 177 评论"
    url: "https://pulitzercenter.org/stories/he-was-one-worlds-most-wanted-men-so-he-bought-west-african-country"
    time: "12-27 02:48"
    link_label: "原文"
---
HN Daily Top 10 — 2026-12-27

来源：Hacker News 官方 API｜抓取时间：2026-12-27 20:59 America/Los_Angeles（取当时排名前 30 条，排除 deleted/dead 后按 score 选 Top 10）

### 1. Pulling up the ladder, locking down the future

分数 1247｜评论 562

Josh Strange 认为 Anthropic 和 OpenAI 正在以安全为名收紧前沿模型：不许拿模型做竞品或预训练，网络安全等更少受限的能力只留给受信伙伴和内部。他担心下一步会轮到开放权重模型，结论是开放模型才是普通用户保留计算自由的出路。

[原文](https://joshstrange.com/2026/12/27/pulling-up-the-ladder-locking-down-the-future/) · [HN 讨论](https://news.ycombinator.com/item?id=51074546)

### 2. New Collision Attacks on SHA-512

分数 579｜评论 176

清华团队在 Cryptology ePrint 上给出削减步数 SHA-512 的新碰撞攻击：37 和 38 步首次做到实际的标准 IV 碰撞，复杂度约 2^52.39 和 2^53.58 次压缩，39 步的理论攻击也降到约 2^93.01。这还不是攻破完整 SHA-512，价值在于量清它还剩多少安全余量。

[原文](https://eprint.iacr.org/2026/3595) · [HN 讨论](https://news.ycombinator.com/item?id=51072633)

### 3. Anthropic engineer confirms putting a trojan in Claude Desktop

分数 521｜评论 145

HN 标题用了 trojan，但可核实的内容没那么实：逆向报告称 Claude Desktop 内置加密的 umber-finch.bin，服务器下发密钥后能做设备检查并加密回传，HN 评论为这算木马还是设备指纹吵了起来。据多家转述，Addy Osmani 回应说这是对部分账号抓账号农场和转卖访问的测试、没读聊天、已经关停；原帖我未能直接打开。

[原文](https://twitter.com/addyosmani/status/2137276318526148657) · [HN 讨论](https://news.ycombinator.com/item?id=51080837)

### 4. JSON Huang: an algorithm for parsing JSON on GPUs

分数 521｜评论 92

系列第一篇把看似天生顺序的 JSON 解析拆成 GPU 并行原语：先用 map、monoid 和 prefix scan 判断每个字节是否在字符串里，再分六步建 token tape 并校验语法。实现基于作者的 Rust 库 pleasant；和 simdjson 的基准还没发，作者只说本地优化很有希望。

[原文](http://chunkofcoal.com/posts/gpu-json/) · [HN 讨论](https://news.ycombinator.com/item?id=51075712)

### 5. Asahi Linux Progress Linux 7.4

分数 480｜评论 193

Linux 7.4 周期里 Asahi 提交了 M5 家族的初始 DeviceTree（能启动到 framebuffer）和 M3 的 CPU 工作点信息，还修了 M1 Air/Pro 在 96 kHz 下 speakersafetyd 崩溃的时钟边沿问题。更贴近日常的是触控板：驱动开始用固件报告的手掌接触数据，默认防误触大幅改善，Taptic Engine 驱动也为 Force Touch 铺了路。

[原文](https://asahilinux.org/2026/12/progress-report-7-4/) · [HN 讨论](https://news.ycombinator.com/item?id=51072336)

### 6. Nvidia's AI chips use 6–9% of world EUV capacity, up from 1% in 2023

分数 379｜评论 300

Epoch AI 估计 Nvidia 旗舰 AI 芯片在 2026 年吃掉了全球 EUV 光刻产能的 6–9%，2023 年还只有约 1%，逻辑 die 和 HBM 都算在内。要注意口径：曝光按比销售早两个季度推算，2026 年第二季度往后的数字部分或全部基于销量预测。

[原文](https://epoch.ai/data-insights/nvidia-euv-capacity-share) · [HN 讨论](https://news.ycombinator.com/item?id=51073598)

### 7. I spent 4 days trying to fake a human mouse

分数 366｜评论 108

作者从直线和 Bézier 曲线一路做到 minimum jerk 加 Fitts 定律，才发现难点不在轨迹形状而在速度：真人会猛加速、早刹车，再叠一个修正的小鼓包，而且每次都不一样。他还拆了复用 2,356 条真人录制的 cursory，十秒左右就能在 61% 的生成轨迹里找回原始录制。

[原文](https://sylvestre.dev/blog/human-mouse-movement) · [HN 讨论](https://news.ycombinator.com/item?id=51035710)

### 8. Tinyapps.org: catalog of <1.44MB software for Windows and Mac

分数 356｜评论 74

一个老牌小软件目录，收的主要是 Windows 上小而精的程序，分类有网络、文本、图形、系统、文件、Palm OS 和 macOS。站点自己说它现在主要是不定期更新的技术博客和文档库，适合当怀旧兼工具考古来逛。

[原文](https://tinyapps.org/) · [HN 讨论](https://news.ycombinator.com/item?id=51073734)

### 9. New stool test detects 90% of colorectal cancer cases

分数 338｜评论 129

日内瓦大学团队用机器学习建了首个全面的人类肠道菌亚种目录，只凭粪便样本里的细菌信息就检出了 90% 的结直肠癌病例，接近结肠镜的 94%，成果发在 Cell Host & Microbe。它还不是现成筛查产品：临床试验正在组织，定位也是先筛一遍、阳性再做结肠镜确认。

[原文](https://www.sciencedaily.com/releases/2026/12/261220230524.htm) · [HN 讨论](https://news.ycombinator.com/item?id=51076855)

### 10. He was one of the world’s most wanted men, so he bought a west African country

分数 329｜评论 177

这是 9 月《经济学人》1843 的长篇调查，Pulitzer Center 支持：报道称荷兰逃犯 Jos Leijdekkers 自 2022 年底在塞拉利昂经营可卡因网络，并受总统身边人士保护，总统府、警方和军方当时都没回应。HN 评论补充了后续：悬赏已涨到 200 万欧元，塞拉利昂总统本月也基本承认他在境内。

[原文](https://pulitzercenter.org/stories/he-was-one-worlds-most-wanted-men-so-he-bought-west-african-country) · [HN 讨论](https://news.ycombinator.com/item?id=51072509)

趋势观察：今天榜首和第三名其实是同一件事的两面——一边担心前沿实验室以安全为名把能力收回去，一边就爆出 Claude Desktop 里没公开过的加密设备检查，信任问题比模型能力更先到了。另一条线是算力的账：Nvidia 一家吃掉全球 EUV 产能的 6–9%，而 SHA-512 的安全余量又被实测削掉两步。
