---
section: ai-builders
section_name: AI Builders
date: 2026-12-31 09:50:06 -0800
title: "AI Builders Digest — 2026-12-31"
excerpt: "年末这一期，速度和它的代价一起出现：Sottiaux 为 OpenAI 12 月的连发「道歉」、重置明天还有，Rauch 说每一粒沙都是一个合并的 PR；Latent Space 则请来 Commure 的 CTO，讲 agent 如何接管医疗账单、又为什么让错误决定变得更贵。博客无新文。"
items:
  - title: "Thibault Sottiaux"
    role: "Codex & ChatGPT @ OpenAI"
    summary: "Sottiaux 用一篇半真半假的「道歉信」复盘 OpenAI 的 12 月：几周内连发 GPT-6.3 Astra、原生音频视频理解、Codex Persistent mode、Skydive、GPT-Live-1.2 和 GPT-Ada，确实过分了，本该更透明。他说额度重置是人决定的、那个人就是他，限流本来按设计工作，直到他把它关掉；宣布「今年最后一次重置」时，他其实已经排好了下一次。玩笑归玩笑，信息很实在：重置还会再来，明天见。"
    url: "https://x.com/thsottiaux/status/2138488687654748540"
    link_label: "X 原帖"
    time: "12-30 20:13"
  - title: "Swyx"
    role: "Latent Space / AI Engineer"
    summary: "Swyx 猛批 AI 检测工具 Pangram，说它的误报率惊人地高，居然还宣传能做到句子级检测——要积累多少熵，才能「100%」确信一段话是 AI 写的？他提醒，有些人写得太多，结果是 AI 听起来像他们，而不是反过来；拿有缺陷的工具去围攻一个作者，不如去谈实际造成的伤害。检测工具的营销，正在跑在统计上可能做到的事情前面。"
    url: "https://x.com/swyx/status/2138456364330443216"
    link_label: "X 原帖"
    time: "12-30 18:05"
  - title: "Swyx"
    role: "Latent Space / AI Engineer"
    summary: "2027 年第一场 AI Engineer 大会（伦敦）的分会场主题定了：Evals、Graphs、安全、前沿 AI、主权 AI、Context（MCP）、Outcome Engines、可验证系统、System One 模型、产品工程和技术领导力，CFP 次日截止。这份清单本身就是一份行业议程快照——评测、上下文和可验证性排在前面，说明圈子里最想听的已经不是「模型多强」，而是「怎么证明它靠谱」。"
    url: "https://x.com/swyx/status/2138431656059109403"
    link_label: "X 原帖"
    time: "12-30 16:26"
  - title: "Aaron Levie"
    role: "CEO @ Box"
    summary: "Levie 说，编程很难找到想回到过去的专家：以前大部分时间花在繁琐但必要的活上，客户从中几乎得不到直接价值；现在时间整个倒了过来，精力主要投在有意思的部分，软件到客户手里也快得多，反馈回路从几个月变成几天。他说医生、建筑师、律师那里也听到不少类似故事——凡是充斥例行长尾工作的职业，AI 拿走的恰恰是没人入行想做的那部分。"
    url: "https://x.com/levie/status/2138161568659677228"
    link_label: "X 原帖"
    time: "12-29 22:33"
  - title: "Madhu Guru"
    role: "Sr Director, AI @ Meta"
    summary: "Madhu 提出一个 AI 影响医疗的先行指标：患者用 AI 研究完自己的病情后，带去问医生的问题质量。他自己最近两次就诊都带了 AI 研究，医生觉得一些意料之外的假设说得通，还欣赏建议的检查思路，主动要了他的详细笔记并跟进。他判断，AI 的影响目前多半还在医疗旅程的前段发酵——患者研究、医患对话和诊断探索，健康结果的规模化影响要更久才能量出来。"
    url: "https://x.com/realmadhuguru/status/2138414517575107061"
    link_label: "X 原帖"
    time: "12-30 15:18"
  - title: "Peter Yang"
    role: "AI 教程与访谈作者"
    summary: "Peter Yang 说，对大多数普通人来说，智能其实没有大家以为的那么重要；多数人宁愿要一个智能够用、但性格出色的 AI。这句话放在各家拼榜单分数的当下很逆耳，却点出了消费级产品的真实竞争面：普通用户留下来，往往不是因为模型多答对了几道题，而是因为跟它说话舒服、它懂分寸。"
    url: "https://x.com/petergyang/status/2138443332359700723"
    link_label: "X 原帖"
    time: "12-30 17:13"
  - title: "Amjad Masad"
    role: "CEO @ Replit"
    summary: "Masad 出面为 Jensen Huang 辩护，说很多做 AI 的人公开厌世、想毁掉一切，这不奇怪；Huang 是少数相信 AI 能够也应该是由人掌控、人人可及的工具的领袖，也相信 AI 安全是个可解的技术问题。他把 Huang 被当替罪羊归因于政治建制同样厌世。这条的立场很鲜明：AI 的分歧不只是技术路线之争，也是「要不要让人继续掌控」之争。"
    url: "https://x.com/amasad/status/2138187559565971732"
    link_label: "X 原帖"
    time: "12-30 00:16"
  - title: "Guillermo Rauch"
    role: "CEO @ Vercel"
    summary: "Rauch 更新了 Vercel 的安全指引，并宣布 P-256 和 Ed25519 现在正式弃用。推文只有一句加一个链接，没展开迁移细节，但对还在用这两种椭圆曲线算法签名的团队来说，这是一条需要排进日程的变更——平台方把「不推荐」升级成「正式弃用」，通常意味着支持窗口开始收窄。"
    url: "https://x.com/rauchg/status/2138481898263556439"
    link_label: "X 原帖"
    time: "12-30 19:46"
  - title: "Guillermo Rauch"
    role: "CEO @ Vercel"
    summary: "Rauch 发了一张可视化：每一粒沙子是一个合并的 PR，2026 年出现了大规模加速，2027 年还会更快。图的具体口径在链接里，推文没给数字；但用「沙粒」来量 PR 本身就说明了问题——coding agent 把提交的粒度打碎、把频率拉高，工程组织的瓶颈正从「写不出来」挪到「审不完、验不过来」。"
    url: "https://x.com/rauchg/status/2138451554386813098"
    link_label: "X 原帖"
    time: "12-30 17:45"
  - title: "Matt Turck"
    role: "VC @ FirstMark"
    summary: "Turck 画了顶级机构的自我强化回路：常春藤录取最被预先验证过的孩子，顶级 VC 挑最「可读」的创始人，顶级投行选最可能被收购的公司。预定的成功反过来强化品牌，然后循环往复。对创始人来说这条的潜台词很实际：可读性本身就是一种资产，让别人一眼看懂你为什么会赢，有时和真的会赢同样值钱。"
    url: "https://x.com/mattturck/status/2138332816811450601"
    link_label: "X 原帖"
    time: "12-30 09:54"
  - title: "Dan Shipper"
    role: "CEO @ Every"
    summary: "Shipper 给自己一年前的 2026 年 AI 预测打分，逐条复盘对错：2026 是 agent-native 软件之年、AI 订阅像新的手机流量套餐、他猜错的 Cursor 预测、知识工作者离开终端、一个公司 agent 胜过人手一个的个人 agent、AI 创造更多工作而不是大规模失业。年末公开给自己的预测打分，比再发一份新预测更稀缺——错在哪，往往比对在哪更有信息量。"
    url: "https://x.com/danshipper/status/2138273921585774879"
    link_label: "X 原帖"
    time: "12-30 06:00"
  - title: "Zara Zhang"
    role: "Follow Builders 作者"
    summary: "Zhang 说他们把 20 多个人的网站重新设计了一遍，当作圣诞礼物，全部在 48 小时内完成。推文没展开流程，细节在链接里；但「48 小时重做 20 多个网站」这个量级本身就是年末最好的注脚——过去一个网站改版要排几周，现在它可以是一份批量生产的节日礼物。"
    url: "https://x.com/zarazhangrui/status/2138455042109985173"
    link_label: "X 原帖"
    time: "12-30 17:59"
  - title: "Latent Space：How AI Agents are Transforming Healthcare"
    role: "Dhruv Parthasarathy，Commure CTO"
    summary: "Commure 从一台 FDA 批准的家用血液检测设备起家，最后发现医疗里更尖锐的痛点不在硬件，而在软件：医生做完服务，却没有可靠的办法拿到钱。保险公司合同里说付 20 美元，实际可能只付 15，你得自己发现、自己去争。这集最实在的数字是，Commure 的大部分账单工作现在由 agent 处理——约 70% 的申诉由 agent 撰写并发出，约 90% 的门户判定由 agent 完成，连电话都包括在内。Dhruv 也提醒了反面：agent 能让你朝一个方向跑得快得多、猛得多，所以错误决定的代价也涨得非常高。"
    url: "https://www.youtube.com/@LatentSpacePod"
    link_label: "节目页"
    time: "12-30 14:38"
---

## X 观点

**Thibault Sottiaux（Codex & ChatGPT @ OpenAI）**：Sottiaux 用一篇半真半假的「道歉信」复盘 OpenAI 的 12 月：几周内连发 GPT-6.3 Astra、原生音频视频理解、Codex Persistent mode、Skydive、GPT-Live-1.2 和 GPT-Ada，确实过分了，本该更透明。他说额度重置是人决定的、那个人就是他，限流本来按设计工作，直到他把它关掉；宣布「今年最后一次重置」时，他其实已经排好了下一次。玩笑归玩笑，信息很实在：重置还会再来，明天见。[X 原帖](https://x.com/thsottiaux/status/2138488687654748540)

**Swyx（Latent Space / AI Engineer）**：Swyx 猛批 AI 检测工具 Pangram，说它的误报率惊人地高，居然还宣传能做到句子级检测——要积累多少熵，才能「100%」确信一段话是 AI 写的？他提醒，有些人写得太多，结果是 AI 听起来像他们，而不是反过来；拿有缺陷的工具去围攻一个作者，不如去谈实际造成的伤害。检测工具的营销，正在跑在统计上可能做到的事情前面。[X 原帖](https://x.com/swyx/status/2138456364330443216)

**Swyx（Latent Space / AI Engineer）**：2027 年第一场 AI Engineer 大会（伦敦）的分会场主题定了：Evals、Graphs、安全、前沿 AI、主权 AI、Context（MCP）、Outcome Engines、可验证系统、System One 模型、产品工程和技术领导力，CFP 次日截止。这份清单本身就是一份行业议程快照——评测、上下文和可验证性排在前面，说明圈子里最想听的已经不是「模型多强」，而是「怎么证明它靠谱」。[X 原帖](https://x.com/swyx/status/2138431656059109403)

**Aaron Levie（CEO @ Box）**：Levie 说，编程很难找到想回到过去的专家：以前大部分时间花在繁琐但必要的活上，客户从中几乎得不到直接价值；现在时间整个倒了过来，精力主要投在有意思的部分，软件到客户手里也快得多，反馈回路从几个月变成几天。他说医生、建筑师、律师那里也听到不少类似故事——凡是充斥例行长尾工作的职业，AI 拿走的恰恰是没人入行想做的那部分。[X 原帖](https://x.com/levie/status/2138161568659677228)

**Madhu Guru（Sr Director, AI @ Meta）**：Madhu 提出一个 AI 影响医疗的先行指标：患者用 AI 研究完自己的病情后，带去问医生的问题质量。他自己最近两次就诊都带了 AI 研究，医生觉得一些意料之外的假设说得通，还欣赏建议的检查思路，主动要了他的详细笔记并跟进。他判断，AI 的影响目前多半还在医疗旅程的前段发酵——患者研究、医患对话和诊断探索，健康结果的规模化影响要更久才能量出来。[X 原帖](https://x.com/realmadhuguru/status/2138414517575107061)

**Peter Yang（AI 教程与访谈作者）**：Peter Yang 说，对大多数普通人来说，智能其实没有大家以为的那么重要；多数人宁愿要一个智能够用、但性格出色的 AI。这句话放在各家拼榜单分数的当下很逆耳，却点出了消费级产品的真实竞争面：普通用户留下来，往往不是因为模型多答对了几道题，而是因为跟它说话舒服、它懂分寸。[X 原帖](https://x.com/petergyang/status/2138443332359700723)

**Amjad Masad（CEO @ Replit）**：Masad 出面为 Jensen Huang 辩护，说很多做 AI 的人公开厌世、想毁掉一切，这不奇怪；Huang 是少数相信 AI 能够也应该是由人掌控、人人可及的工具的领袖，也相信 AI 安全是个可解的技术问题。他把 Huang 被当替罪羊归因于政治建制同样厌世。这条的立场很鲜明：AI 的分歧不只是技术路线之争，也是「要不要让人继续掌控」之争。[X 原帖](https://x.com/amasad/status/2138187559565971732)

**Guillermo Rauch（CEO @ Vercel）**：Rauch 更新了 Vercel 的安全指引，并宣布 P-256 和 Ed25519 现在正式弃用。推文只有一句加一个链接，没展开迁移细节，但对还在用这两种椭圆曲线算法签名的团队来说，这是一条需要排进日程的变更——平台方把「不推荐」升级成「正式弃用」，通常意味着支持窗口开始收窄。[X 原帖](https://x.com/rauchg/status/2138481898263556439)

**Guillermo Rauch（CEO @ Vercel）**：Rauch 发了一张可视化：每一粒沙子是一个合并的 PR，2026 年出现了大规模加速，2027 年还会更快。图的具体口径在链接里，推文没给数字；但用「沙粒」来量 PR 本身就说明了问题——coding agent 把提交的粒度打碎、把频率拉高，工程组织的瓶颈正从「写不出来」挪到「审不完、验不过来」。[X 原帖](https://x.com/rauchg/status/2138451554386813098)

**Matt Turck（VC @ FirstMark）**：Turck 画了顶级机构的自我强化回路：常春藤录取最被预先验证过的孩子，顶级 VC 挑最「可读」的创始人，顶级投行选最可能被收购的公司。预定的成功反过来强化品牌，然后循环往复。对创始人来说这条的潜台词很实际：可读性本身就是一种资产，让别人一眼看懂你为什么会赢，有时和真的会赢同样值钱。[X 原帖](https://x.com/mattturck/status/2138332816811450601)

**Dan Shipper（CEO @ Every）**：Shipper 给自己一年前的 2026 年 AI 预测打分，逐条复盘对错：2026 是 agent-native 软件之年、AI 订阅像新的手机流量套餐、他猜错的 Cursor 预测、知识工作者离开终端、一个公司 agent 胜过人手一个的个人 agent、AI 创造更多工作而不是大规模失业。年末公开给自己的预测打分，比再发一份新预测更稀缺——错在哪，往往比对在哪更有信息量。[X 原帖](https://x.com/danshipper/status/2138273921585774879)

**Zara Zhang（Follow Builders 作者）**：Zhang 说他们把 20 多个人的网站重新设计了一遍，当作圣诞礼物，全部在 48 小时内完成。推文没展开流程，细节在链接里；但「48 小时重做 20 多个网站」这个量级本身就是年末最好的注脚——过去一个网站改版要排几周，现在它可以是一份批量生产的节日礼物。[X 原帖](https://x.com/zarazhangrui/status/2138455042109985173)

## 播客

**Latent Space：How AI Agents are Transforming Healthcare（Dhruv Parthasarathy，Commure CTO）**：Commure 从一台 FDA 批准的家用血液检测设备起家，最后发现医疗里更尖锐的痛点不在硬件，而在软件：医生做完服务，却没有可靠的办法拿到钱。保险公司合同里说付 20 美元，实际可能只付 15，你得自己发现、自己去争。这集最实在的数字是，Commure 的大部分账单工作现在由 agent 处理——约 70% 的申诉由 agent 撰写并发出，约 90% 的门户判定由 agent 完成，连电话都包括在内。Dhruv 也提醒了反面：agent 能让你朝一个方向跑得快得多、猛得多，所以错误决定的代价也涨得非常高。[节目页](https://www.youtube.com/@LatentSpacePod)

内容来源：Follow Builders — [Follow Builders](https://github.com/zarazhangrui/follow-builders)
