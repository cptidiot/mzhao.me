---
section: hacker-news
section_name: Hacker News
date: "2026-12-28 20:59:25 -0800"
title: "HN Daily Top 10 — 2026-12-28"
excerpt: "前三名全是 Anthropic 信任危机：未证实的「偷研究再封号」指控、社区 DeClaude 追踪站、查 Umber Finch 的脚本；OpenSSH 却在感谢它的扫描器，Ansible Galaxy 被零日攻破、man-pages 停维护。"
items:
  - title: "Anthropic is stealing researchers' work and banning their accounts?"
    summary: "这是一条指控帖，不是已证实的事实。首尔的 Martin Steinegger 等研究者确实怀疑未发表想法被 Claude 拿走，他也说收到过 Anthropic 员工谈那些只在 Claude 里聊过的想法的邮件，但他自己承认无法建立因果联系；Anthropic 对另一位研究者则回应说其对话记录没有影响那个模型。How-To Geek 核查后说，12 月 18 日的预训练研究限制是真的，但「偷完再封号」没有可核实证据，所附截图和普通手动取消订阅页面一字不差。 1921 分、561 条评论。"
    stat: "1921 分 · 561 评论"
    url: "https://twitter.com/centendwiz/status/2137249654743941211"
    time: "12-28 04:36"
    link_label: "原文"
  - title: "Time to DeClaude"
    summary: "一个社区自建的独立追踪站，号召取消 Claude、把工作搬去别处，汇总导火索和大家在试的替代工具。要注意站内是 AI 辅助的摘要，日期指原始来源，适合当事件索引读，关键说法还是得回原帖核。 1436 分、323 条评论。"
    stat: "1436 分 · 323 评论"
    url: "https://de-claude.net/"
    time: "12-28 12:36"
    link_label: "原文"
  - title: "Check if Claude Desktop's hidden device check ran on your computer"
    summary: "一个只读本地文件、不联网的 Python 脚本，按 Claude Desktop 留下的三个记录文件和日志，判断 Umber Finch 检查走到了哪一步：无痕迹、已启动、已激活，还是报告已被服务器接受。作者明确说查不到不等于没发生过。Anthropic 今天的官方说明称测试在 12 月 15 至 27 日跑过、覆盖不到 10% 的个人账号、没碰 Team/Enterprise 和 API，没读聊天和文档，现已关停并删除收集的数据，更新到 20.3155.2 可移除代码。 804 分、289 条评论。"
    stat: "804 分 · 289 评论"
    url: "https://github.com/LayoutXML/Umber-Finch-check"
    time: "12-28 12:36"
    link_label: "原文"
  - title: "Claymation with Three.js"
    summary: "给 Three.js 的定格黏土动画工具包，还带一个教编程 agent 用它的 skill：描述一个场景，agent 就用代码捏形状、打光、按每秒 12 个姿势动画化再渲染视频，不下载模型也不用视频 AI。改一个细节只要改一行代码、循环首尾姿势一致；没 agent 也能在浏览器里自己画，MIT 许可。 727 分、126 条评论。"
    stat: "727 分 · 126 评论"
    url: "https://github.com/fournarin/claymation"
    time: "12-28 08:52"
    link_label: "原文"
  - title: "Linux man-pages are no longer maintained due to lack of funding"
    summary: "维护者 Alejandro Colomar 在 12 月 25 日的邮件里说，他要暂时且无限期停下 Linux man-pages 和 shadow 两个项目。两年前的赞助本就按他提议的低端定，之后没涨、赞助方还从 5 家掉到 3 家，Google 给 shadow 的钱也停了，Sovereign Tech Agency 等机构没回他，Linux Foundation 本身也没出资。 697 分、340 条评论。"
    stat: "697 分 · 340 评论"
    url: "https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/"
    time: "12-28 12:16"
    link_label: "原文"
  - title: "OpenSSH 10.7"
    summary: "这一版修的 bug 多到前所未有：10.6 到 10.7 这两个半月提交的改动，比整个 2025 年还多，一部分来自社区、也来自 Anthropic 的开源扫描器。团队说 AI 找到的安全问题常被别人独立再找到，意味着对手多半也找得到，所以以后会更频繁发版、不再攒着；这一版同时开始加速淘汰经典密码学，向后量子迁移。 545 分、149 条评论。"
    stat: "545 分 · 149 评论"
    url: "https://www.openssh.org/releasenotes.html"
    time: "12-28 05:41"
    link_label: "原文"
  - title: "Major breach of Ansible's official registry"
    summary: "Lava 说它在 12 月 26 日发现攻击者用一个零日漏洞攻破了 Ansible Galaxy 的生产基础设施，攻击发生在 12 月 7 日，当天就报了 Red Hat，Galaxy 自此下线；Red Hat 在 12 月 28 日公开确认了安全事件。漏洞细节在协调披露中暂未公开。自 12 月 7 日以来下载过 collection 的组织应拿原始构建时保存的档案核对 SHA-256，锁版本号本身保证不了下载到的就是审过的那份。 504 分、131 条评论。"
    stat: "504 分 · 131 评论"
    url: "https://lava.security/blog/ansible-galaxy-compromise"
    time: "12-28 09:00"
    link_label: "原文"
  - title: "The Mind of a DeepSeek Engineer"
    summary: "Fred Gao 翻译并介绍了 DeepSeek kernel 研究者刘胜与的年终随笔。他上半年把华为平台 Attention kernel 的 tensor 单元利用率推到 98% 以上，下半年就看着 AI 从外围任务走进 kernel 设计本身；他拒绝「大睡理论」的理由很具体：现在不做这些工作，几个月后那个更强的模型就不会存在。 397 分、212 条评论。"
    stat: "397 分 · 212 评论"
    url: "https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer"
    time: "12-28 11:51"
    link_label: "原文"
  - title: "What will enter the public domain in 2027?"
    summary: "Public Domain Review 的年度清单，提醒各国规则不同：美国是 1931 年出版的电影和书，作者终生加 70 年的地区（英国、欧盟大部等）是 1956 年去世者的作品，终生加 50 年的地区（包括中国）则是 1976 年去世者的。站上按 12 月 31 天做了倒计时，每天开一位创作者或一件作品。 370 分、116 条评论。"
    stat: "370 分 · 116 评论"
    url: "https://publicdomainreview.org/features/entering-the-public-domain/2027/"
    time: "12-28 11:39"
    link_label: "原文"
  - title: "A SpaceX Odyssey: Hacking the Starlink User Terminal"
    summary: "40C3 的一场演讲，讲者称这是据他们所知第一个针对 Starlink 用户终端的远程全链利用，只要本地网络访问、不需要物理接触，之前 KU Leuven 的工作得靠电压毛刺绕过 Secure Boot。链条从远程代码执行漏洞、musl mallocng 的新利用手法，一路到用内核漏洞逃出 AppArmor 沙箱拿到 root；演讲也交代了向 SpaceX 的披露和对方已部署的缓解。 300 分、72 条评论。"
    stat: "300 分 · 72 评论"
    url: "https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/"
    time: "12-28 05:07"
    link_label: "原文"
---
HN Daily Top 10 — 2026-12-28

来源：Hacker News 官方 API｜抓取时间：2026-12-28 20:59 America/Los_Angeles（取当时排名前 30 条，排除 deleted/dead 后按 score 选 Top 10）

### 1. Anthropic is stealing researchers' work and banning their accounts?

分数 1921｜评论 561

这是一条指控帖，不是已证实的事实。首尔的 Martin Steinegger 等研究者确实怀疑未发表想法被 Claude 拿走，他也说收到过 Anthropic 员工谈那些只在 Claude 里聊过的想法的邮件，但他自己承认无法建立因果联系；Anthropic 对另一位研究者则回应说其对话记录没有影响那个模型。How-To Geek 核查后说，12 月 18 日的预训练研究限制是真的，但「偷完再封号」没有可核实证据，所附截图和普通手动取消订阅页面一字不差。

[原文](https://twitter.com/centendwiz/status/2137249654743941211) · [HN 讨论](https://news.ycombinator.com/item?id=51086611)

### 2. Time to DeClaude

分数 1436｜评论 323

一个社区自建的独立追踪站，号召取消 Claude、把工作搬去别处，汇总导火索和大家在试的替代工具。要注意站内是 AI 辅助的摘要，日期指原始来源，适合当事件索引读，关键说法还是得回原帖核。

[原文](https://de-claude.net/) · [HN 讨论](https://news.ycombinator.com/item?id=51093837)

### 3. Check if Claude Desktop's hidden device check ran on your computer

分数 804｜评论 289

一个只读本地文件、不联网的 Python 脚本，按 Claude Desktop 留下的三个记录文件和日志，判断 Umber Finch 检查走到了哪一步：无痕迹、已启动、已激活，还是报告已被服务器接受。作者明确说查不到不等于没发生过。Anthropic 今天的官方说明称测试在 12 月 15 至 27 日跑过、覆盖不到 10% 的个人账号、没碰 Team/Enterprise 和 API，没读聊天和文档，现已关停并删除收集的数据，更新到 20.3155.2 可移除代码。

[原文](https://github.com/LayoutXML/Umber-Finch-check) · [HN 讨论](https://news.ycombinator.com/item?id=51093851)

### 4. Claymation with Three.js

分数 727｜评论 126

给 Three.js 的定格黏土动画工具包，还带一个教编程 agent 用它的 skill：描述一个场景，agent 就用代码捏形状、打光、按每秒 12 个姿势动画化再渲染视频，不下载模型也不用视频 AI。改一个细节只要改一行代码、循环首尾姿势一致；没 agent 也能在浏览器里自己画，MIT 许可。

[原文](https://github.com/fournarin/claymation) · [HN 讨论](https://news.ycombinator.com/item?id=51090336)

### 5. Linux man-pages are no longer maintained due to lack of funding

分数 697｜评论 340

维护者 Alejandro Colomar 在 12 月 25 日的邮件里说，他要暂时且无限期停下 Linux man-pages 和 shadow 两个项目。两年前的赞助本就按他提议的低端定，之后没涨、赞助方还从 5 家掉到 3 家，Google 给 shadow 的钱也停了，Sovereign Tech Agency 等机构没回他，Linux Foundation 本身也没出资。

[原文](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) · [HN 讨论](https://news.ycombinator.com/item?id=51093501)

### 6. OpenSSH 10.7

分数 545｜评论 149

这一版修的 bug 多到前所未有：10.6 到 10.7 这两个半月提交的改动，比整个 2025 年还多，一部分来自社区、也来自 Anthropic 的开源扫描器。团队说 AI 找到的安全问题常被别人独立再找到，意味着对手多半也找得到，所以以后会更频繁发版、不再攒着；这一版同时开始加速淘汰经典密码学，向后量子迁移。

[原文](https://www.openssh.org/releasenotes.html) · [HN 讨论](https://news.ycombinator.com/item?id=51087429)

### 7. Major breach of Ansible's official registry

分数 504｜评论 131

Lava 说它在 12 月 26 日发现攻击者用一个零日漏洞攻破了 Ansible Galaxy 的生产基础设施，攻击发生在 12 月 7 日，当天就报了 Red Hat，Galaxy 自此下线；Red Hat 在 12 月 28 日公开确认了安全事件。漏洞细节在协调披露中暂未公开。自 12 月 7 日以来下载过 collection 的组织应拿原始构建时保存的档案核对 SHA-256，锁版本号本身保证不了下载到的就是审过的那份。

[原文](https://lava.security/blog/ansible-galaxy-compromise) · [HN 讨论](https://news.ycombinator.com/item?id=51090466)

### 8. The Mind of a DeepSeek Engineer

分数 397｜评论 212

Fred Gao 翻译并介绍了 DeepSeek kernel 研究者刘胜与的年终随笔。他上半年把华为平台 Attention kernel 的 tensor 单元利用率推到 98% 以上，下半年就看着 AI 从外围任务走进 kernel 设计本身；他拒绝「大睡理论」的理由很具体：现在不做这些工作，几个月后那个更强的模型就不会存在。

[原文](https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer) · [HN 讨论](https://news.ycombinator.com/item?id=51093131)

### 9. What will enter the public domain in 2027?

分数 370｜评论 116

Public Domain Review 的年度清单，提醒各国规则不同：美国是 1931 年出版的电影和书，作者终生加 70 年的地区（英国、欧盟大部等）是 1956 年去世者的作品，终生加 50 年的地区（包括中国）则是 1976 年去世者的。站上按 12 月 31 天做了倒计时，每天开一位创作者或一件作品。

[原文](https://publicdomainreview.org/features/entering-the-public-domain/2027/) · [HN 讨论](https://news.ycombinator.com/item?id=51092981)

### 10. A SpaceX Odyssey: Hacking the Starlink User Terminal

分数 300｜评论 72

40C3 的一场演讲，讲者称这是据他们所知第一个针对 Starlink 用户终端的远程全链利用，只要本地网络访问、不需要物理接触，之前 KU Leuven 的工作得靠电压毛刺绕过 Secure Boot。链条从远程代码执行漏洞、musl mallocng 的新利用手法，一路到用内核漏洞逃出 AppArmor 沙箱拿到 root；演讲也交代了向 SpaceX 的披露和对方已部署的缓解。

[原文](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) · [HN 讨论](https://news.ycombinator.com/item?id=51086990)

趋势观察：今天前三名是同一场信任危机的三层——未证实的「偷研究」指控、社区自建的 DeClaude 追踪站、和一个查自己电脑有没有被查过的脚本，而 Anthropic 的官方说明下午才出来。讽刺的是同一天的 OpenSSH 10.7 还在感谢 Anthropic 的开源扫描器帮它修了比去年一整年还多的 bug。另一条线是基础设施的老问题：Ansible Galaxy 被零日攻破、Starlink 终端被远程全链拿下，man-pages 却因为凑不齐赞助停了。
