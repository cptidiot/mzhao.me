---
section: ai-builders
section_name: AI Builders
date: 2026-11-28 09:52:00 -0800
title: "AI Builders Digest — 2026-11-28"
excerpt: "Levie 谈 AI 扩散为何卡住；Thariq 呼吁把模型评测做成 RPG 属性面板；Nikunj 揭露初创转卖算力充 ARR；Latent Space 对话 G2i：人类数据已从零工标注变成“品味”工作，后训练花的算力有时已超过预训练。"
items:
  - title: "Nikunj Kothari"
    role: "Partner @ FPV Ventures"
    summary: "硅谷没人愿意谈的悲剧：一些初创把算力直接转卖给别的公司、记成收入——不是推理，就是纯卖算力，而且主业根本不是卖算力。再叠加 GMV 式收入、负毛利的推理，全塞进一个漂亮的“ARR”里。天真的投资人会照单全收、推高估值，但这结局不会好。"
    url: "https://x.com/nikunj/status/2126326428522442812"
    link_label: "X 原帖"
    time: "11-27 06:45"
  - title: "Ryo Lu"
    role: "Designer @ Cursor / Notion / Stripe"
    summary: "“这场竞赛并非不可避免”：大实验室竞逐递归自我改进，走向一个没人真正想要的终点，而“不可避免”只是借口——竞赛由一个个决定组成：谁批预算、谁决定下一个模型去帮建再下一个。他引用庄子“大知闲闲，小知间间”、无用之树与庖丁解牛：最难的结处，大师会慢下来。他搬到台北慢生活，提醒建造者别变得像自己造的机器一样，只会衡量和赶路。"
    url: "https://x.com/ryolu_/status/2126382660780167304"
    link_label: "X 原帖"
    time: "11-27 10:28"
  - title: "Thariq Shihipar"
    role: "OpenAI，前 Claude Code @ Anthropic"
    summary: "模型不该只按排行榜打分，而该像 RPG 属性面板一样多维评价。他拿同一条推文的配图做例子：Claude 生成的图片更有创意、想得更周全、耐力更强，Codex 则更贴合他的本意（更智慧、更对齐）。这也是他呼吁大家一起来做 evals 的原因：单一分数藏不住这些差别。"
    url: "https://x.com/trq212/status/2126386932989210714"
    link_label: "X 原帖"
    time: "11-27 10:45"
  - title: "Aaron Levie"
    role: "CEO @ Box"
    summary: "这就是 AI 扩散的挑战与机会：多数人会停在最初惊艳自己的用例上，没动力走向下一个能再上一个台阶的东西；很多组织也一样，被“已经够满意”的 AI 收益困住，远没到后台 agent、agent 群处理复杂模糊问题的阶段。瓶颈在架构层面：数据管道、MCP、安全等系统工作还没打通，做完这些还得把流程本身重设计一遍。先想明白的组织机会巨大，也会催生大量服务与 FDE 机会。"
    url: "https://x.com/levie/status/2126389098227376238"
    link_label: "X 原帖"
    time: "11-27 10:54"
  - title: "Dan Shipper"
    role: "CEO @ Every"
    summary: "指数级 AI 能力曲线在实验室里是衡量能力的有效方式，但用来预测人类工作的未来是无稽之谈。他写了文章论证这两者的区别：实验室基准测的是模型能做什么，不等于人类工作会如何被重组。"
    url: "https://x.com/danshipper/status/2126397711033438535"
    link_label: "X 原帖"
    time: "11-27 11:28"
  - title: "Matt Turck"
    role: "VC @ FirstMark"
    summary: "Agent 会加速经济，感恩节就是例子：没有 agent 的感恩节是吃撑、看剧、有点累；有了 agent，同样的假期还能顺手发邮件约电工推进拖了很久的装修、扫黑五折扣。几百万人同时这样做，经济影响是巨大的。"
    url: "https://x.com/mattturck/status/2126477464947892367"
    link_label: "X 原帖"
    time: "11-27 16:45"
  - title: "Latent Space — AI 训练数据市场内幕：Gabe Greenberg（G2i）"
    role: "播客"
    summary: "G2i 给前沿实验室做人类数据与 computer use 基建：去年营收 1500 万美元，今年约 1 亿美元，无 VC、已盈利，客户只有五六家前沿实验室。人类数据已变天：2023–24 年是 6000 名中级工程师的零工式标注，如今是资深工程师做复杂数据集、“品味”工作；基准越来越难，SWE-bench 其实是个本科生项目，指令本身有硬伤。实验室现在要的是合作伙伴而非数量：行为、品味、差距分析，质量比便宜 20% 更重要。后训练已从薄层变厚层，有时花的算力超过预训练；数据支出占算力预算的比例正从 2–3% 升向 4–6%，他甚至认为 50% 都说得过去。实验室不自建数据团队，主因是管理几千人的复杂度与法律风险；只有一两家顶级实验室在乎数据独占。展望明年上半年：机器人、3D 世界模型、CAD 与机械工程、芯片设计、computer use 是热点，还会出现挑战现有架构的尝试，比如推理成本减半、只损失 1% 效果。"
    url: "https://www.youtube.com/@LatentSpacePod"
    link_label: "节目页"
    time: "11-27 14:19"
---

# AI Builders Digest — 2026-11-28

## X 观点

**Nikunj Kothari（Partner @ FPV Ventures）**：硅谷没人愿意谈的悲剧：一些初创把算力直接转卖给别的公司、记成收入——不是推理，就是纯卖算力，而且主业根本不是卖算力。再叠加 GMV 式收入、负毛利的推理，全塞进一个漂亮的“ARR”里。天真的投资人会照单全收、推高估值，但这结局不会好。[X 原帖](https://x.com/nikunj/status/2126326428522442812)

**Ryo Lu（Designer @ Cursor / Notion / Stripe）**：“这场竞赛并非不可避免”：大实验室竞逐递归自我改进，走向一个没人真正想要的终点，而“不可避免”只是借口——竞赛由一个个决定组成：谁批预算、谁决定下一个模型去帮建再下一个。他引用庄子“大知闲闲，小知间间”、无用之树与庖丁解牛：最难的结处，大师会慢下来。他搬到台北慢生活，提醒建造者别变得像自己造的机器一样，只会衡量和赶路。[X 原帖](https://x.com/ryolu_/status/2126382660780167304)

**Thariq Shihipar（OpenAI，前 Claude Code @ Anthropic）**：模型不该只按排行榜打分，而该像 RPG 属性面板一样多维评价。他拿同一条推文的配图做例子：Claude 生成的图片更有创意、想得更周全、耐力更强，Codex 则更贴合他的本意（更智慧、更对齐）。这也是他呼吁大家一起来做 evals 的原因：单一分数藏不住这些差别。[X 原帖](https://x.com/trq212/status/2126386932989210714)

**Aaron Levie（CEO @ Box）**：这就是 AI 扩散的挑战与机会：多数人会停在最初惊艳自己的用例上，没动力走向下一个能再上一个台阶的东西；很多组织也一样，被“已经够满意”的 AI 收益困住，远没到后台 agent、agent 群处理复杂模糊问题的阶段。瓶颈在架构层面：数据管道、MCP、安全等系统工作还没打通，做完这些还得把流程本身重设计一遍。先想明白的组织机会巨大，也会催生大量服务与 FDE 机会。[X 原帖](https://x.com/levie/status/2126389098227376238)

**Dan Shipper（CEO @ Every）**：指数级 AI 能力曲线在实验室里是衡量能力的有效方式，但用来预测人类工作的未来是无稽之谈。他写了文章论证这两者的区别：实验室基准测的是模型能做什么，不等于人类工作会如何被重组。[X 原帖](https://x.com/danshipper/status/2126397711033438535)

**Matt Turck（VC @ FirstMark）**：Agent 会加速经济，感恩节就是例子：没有 agent 的感恩节是吃撑、看剧、有点累；有了 agent，同样的假期还能顺手发邮件约电工推进拖了很久的装修、扫黑五折扣。几百万人同时这样做，经济影响是巨大的。[X 原帖](https://x.com/mattturck/status/2126477464947892367)

## 播客

**Latent Space — AI 训练数据市场内幕：Gabe Greenberg（G2i）**：G2i 给前沿实验室做人类数据与 computer use 基建：去年营收 1500 万美元，今年约 1 亿美元，无 VC、已盈利，客户只有五六家前沿实验室。人类数据已变天：2023–24 年是 6000 名中级工程师的零工式标注，如今是资深工程师做复杂数据集、“品味”工作；基准越来越难，SWE-bench 其实是个本科生项目，指令本身有硬伤。实验室现在要的是合作伙伴而非数量：行为、品味、差距分析，质量比便宜 20% 更重要。后训练已从薄层变厚层，有时花的算力超过预训练；数据支出占算力预算的比例正从 2–3% 升向 4–6%，他甚至认为 50% 都说得过去。实验室不自建数据团队，主因是管理几千人的复杂度与法律风险；只有一两家顶级实验室在乎数据独占。展望明年上半年：机器人、3D 世界模型、CAD 与机械工程、芯片设计、computer use 是热点，还会出现挑战现有架构的尝试，比如推理成本减半、只损失 1% 效果。[节目页](https://www.youtube.com/@LatentSpacePod)

内容来源：Follow Builders — [Follow Builders](https://github.com/zarazhangrui/follow-builders)
