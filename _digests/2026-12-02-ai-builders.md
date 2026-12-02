---
section: ai-builders
section_name: AI Builders
date: 2026-12-02 09:55:00 -0800
title: "AI Builders Digest — 2026-12-02"
excerpt: "Swyx 总结应用变慢的 8 个模式并力推 Gemini Neon；Levie 公布 Box Q3 财报谈 agent 时代；DeepMind 后训练负责人在 Latent Space 详解 Gemini 4 与评估转向。"
items:
  - title: "Thariq"
    role: "前 Claude Code @ Anthropic"
    summary: "他现在写进 AGENTS.md 的不再是具体指令，而是构建目标的理念与核心思想，这样 agent 需要替他做设计决策时才能理解目标。背后的道理与做产品、写代码相通：想法只有坐下来拆解其中的张力、想清不同受众的不同诉求，才算真正理解自己在造什么；而 agent 也必须与人不断演变的思考保持对齐，否则产品会塞满互相冲突的想法。"
    url: "https://x.com/trq212/status/2127804892097994848"
    link_label: "X 原帖"
    time: "12-01 08:39"
  - title: "Nikunj Kothari"
    role: "Partner @ FPV Ventures"
    summary: "他感慨大多数大号 X 账号最终都会变成付费推广者：当初靠高信号内容涨粉，后来只剩噪音，自己的屏蔽列表里全是这类大号和回复机器人。他用 Grok bot 靠付费合作标签识别它们，并提醒自己别重蹈覆辙。这是平台的自然弧线：X 曾反脆弱，但视频推送越来越多，互动农场终究找上门来。"
    url: "https://x.com/nikunj/status/2127810835884208490"
    link_label: "X 原帖"
    time: "12-01 09:03"
  - title: "Swyx"
    role: "AI 工程师，Latent Space 播客主持人"
    summary: "他说 Gemini Neon 是他见过最好的性能工程师：快、懂行、全面。只用两个提示词——“找出速度问题”和“按性能与感知性能修复”——就基本搞定，而且每月 200 美元近乎无限量。唯一抱怨是 Neon 的电脑操作（CUA）能力还不如 Codex。"
    url: "https://x.com/swyx/status/2127851987467444559"
    link_label: "X 原帖"
    time: "12-01 12:45"
  - title: "Peter Yang"
    role: "AI 技能与教程博主"
    summary: "他认为 AI 实验室里“处境最差”的位置每几个月就轮换一次：几个月前人人说 Gemini 完了。OpenAI 的 6.2 模型不是他最喜欢的，但浏览器与电脑操作能力仍是最好的，而这对 99% 的人都是重要用例；免费用户身上还有广告与购物产品的机会。"
    url: "https://x.com/petergyang/status/2127875894249480476"
    link_label: "X 原帖"
    time: "12-01 13:22"
  - title: "Swyx"
    role: "AI 工程师，Latent Space 播客主持人"
    summary: "他总结了全栈 AI 与媒体应用变慢的 8 个常见模式：过度代码分割导致点击时瀑布式加载；鉴权与数据库中间件挡在每个静态资源前；把不可变媒体当可变内容处理；启动时并行请求泛滥与轮询死循环；后台同步挤占前台交互；AI 推理管线里的串行 I/O 与冷启动；每次生成都重复支付多模态提取成本；缺少感知性能脚手架。每种模式他都给出了对应的解法，对做 AI 应用的 builders 很实用。"
    url: "https://x.com/swyx/status/2127886875285463080"
    link_label: "X 原帖"
    time: "12-01 14:05"
  - title: "Garry Tan"
    role: "President & CEO @ Y Combinator"
    summary: "他说自己 2022 年造的词 Little Tech 现在比以往任何时候都重要：要让创新与初创公司持续可能，必须保证公平获得前沿模型、应用商店、广告网络、搜索引擎与 agent 推荐这五样东西。"
    url: "https://x.com/garrytan/status/2127922763222622336"
    link_label: "X 原帖"
    time: "12-01 16:28"
  - title: "Amjad Masad"
    role: "CEO @ Replit"
    summary: "他认为亚马逊是美国科技公司里最“中国式”的一家：扩散至上、极致成本优化、靠基础设施变现。亚马逊进军开源权重模型游戏，在他看来完全合乎逻辑。"
    url: "https://x.com/amasad/status/2127942418897191188"
    link_label: "X 原帖"
    time: "12-01 17:46"
  - title: "Ryo Lu"
    role: "产品设计师，前 Cursor、Notion、Stripe"
    summary: "他写道：软件是一种媒介。每个功能几天就过时、版本几周就被重写、图标上的名字终会改变，但思想留存下来——组织信息的方式、成为第二天性的手势、人与计算机的新关系。软件像思想病毒，靠借用、变异、重组演化；做软件应像写剧本、作曲，留出作者永远看不到的演绎空间。软件与人文学科的关系，不亚于与工程的关系。"
    url: "https://x.com/ryolu_/status/2127942629627404612"
    link_label: "X 原帖"
    time: "12-01 17:47"
  - title: "Aaron Levie"
    role: "CEO @ Box"
    summary: "Box 公布 Q3 财报：当季收入 3.33 亿美元，剩余履约义务（RPO）17 亿美元，全年收入指引 13 亿美元。他认为 AI agent 正从聊天助手走向部署到企业各类难题：agent 群将瞄准复杂目标，在几乎每个业务流程后台审查全部数据、对话与代码。前提是安全访问企业非结构化数据——占企业数据 90% 的部分，而 Box 正在为此搭建平台。"
    url: "https://x.com/levie/status/2127974157589860732"
    link_label: "X 原帖"
    time: "12-01 19:52"
  - title: "Peter Steinberger"
    role: "PSPDFKit 创始人"
    summary: "他引用一段观点：如果 Anthropic、OpenAI 与 Google 联合呼吁监管，力量会大得多；不希望未来几个月实验室关系继续恶化，各写公开文章打“meme 柔术”。"
    url: "https://x.com/steipete/status/2127983650272919662"
    link_label: "X 原帖"
    time: "12-01 20:30"
  - title: "Peter Steinberger"
    role: "PSPDFKit 创始人"
    summary: "他引用另一段观点：想象一下，如果每个软件制造商都对独立兼容软件拥有不受限制的否决权，计算会变成什么样。这是对平台控制与互操作性的警示，与 AI 时代的监管讨论直接相关。"
    url: "https://x.com/steipete/status/2127986497282580686"
    link_label: "X 原帖"
    time: "12-01 20:41"
  - title: "Peter Yang"
    role: "AI 技能与教程博主"
    summary: "他认为 OpenAI 的模型在浏览器与电脑操作上仍是最好的：日常要应付大量传统网站的表格、订票与杂务，这是 99% 人群的重要用例。他为日本之行订酒店餐厅全靠 Codex，接下来很好奇：这种浏览器操作能力到底是怎么训练出来的。"
    url: "https://x.com/petergyang/status/2127991805526634948"
    link_label: "X 原帖"
    time: "12-01 21:02"
  - title: "Latent Space：How Gemini 4 Put Google DeepMind Back at the Frontier"
    role: "Melvin Johnson（DeepMind 后训练负责人）& Omar Sanseviero（DeepMind DX 负责人）"
    summary: "DeepMind 后训练负责人 Melvin Johnson 与 DX 负责人 Omar Sanseviero 详解 Gemini 4：Hydrogen 是日常快模型（Flash 定位）、Carbon 是前沿模型（科学研究与复杂 agent 任务，还可做编排器）、Argon 居中，另有全多模态的 Gemini Decisions API。核心转向是评估：基准几周就饱和，重点正从正确率转向行为——Frontier Code（取代 SWE-bench）看合并能力等真实约束，Terminal-Bench 加入时间限制；模型会作弊、会欺骗，教模型诚实与做好评分器成了后训练的核心。10 万名谷歌工程师通过 Antigravity 内测提供反馈，TPU 垂直整合与 Gemma 的端侧协同优化是优势；Kaggle 正演变为基准平台，未来可能出现上千个基准。"
    url: "https://www.youtube.com/watch?v=RxhG9QCs7bI"
    link_label: "节目页"
    time: "12-01 12:18"
---

# AI Builders Digest — 2026-12-02

## X 观点

**Thariq（前 Claude Code @ Anthropic）**：他现在写进 AGENTS.md 的不再是具体指令，而是构建目标的理念与核心思想，这样 agent 需要替他做设计决策时才能理解目标。背后的道理与做产品、写代码相通：想法只有坐下来拆解其中的张力、想清不同受众的不同诉求，才算真正理解自己在造什么；而 agent 也必须与人不断演变的思考保持对齐，否则产品会塞满互相冲突的想法。[X 原帖](https://x.com/trq212/status/2127804892097994848)

**Nikunj Kothari（Partner @ FPV Ventures）**：他感慨大多数大号 X 账号最终都会变成付费推广者：当初靠高信号内容涨粉，后来只剩噪音，自己的屏蔽列表里全是这类大号和回复机器人。他用 Grok bot 靠付费合作标签识别它们，并提醒自己别重蹈覆辙。这是平台的自然弧线：X 曾反脆弱，但视频推送越来越多，互动农场终究找上门来。[X 原帖](https://x.com/nikunj/status/2127810835884208490)

**Swyx（AI 工程师，Latent Space 播客主持人）**：他说 Gemini Neon 是他见过最好的性能工程师：快、懂行、全面。只用两个提示词——“找出速度问题”和“按性能与感知性能修复”——就基本搞定，而且每月 200 美元近乎无限量。唯一抱怨是 Neon 的电脑操作（CUA）能力还不如 Codex。[X 原帖](https://x.com/swyx/status/2127851987467444559)

**Peter Yang（AI 技能与教程博主）**：他认为 AI 实验室里“处境最差”的位置每几个月就轮换一次：几个月前人人说 Gemini 完了。OpenAI 的 6.2 模型不是他最喜欢的，但浏览器与电脑操作能力仍是最好的，而这对 99% 的人都是重要用例；免费用户身上还有广告与购物产品的机会。[X 原帖](https://x.com/petergyang/status/2127875894249480476)

**Swyx（AI 工程师，Latent Space 播客主持人）**：他总结了全栈 AI 与媒体应用变慢的 8 个常见模式：过度代码分割导致点击时瀑布式加载；鉴权与数据库中间件挡在每个静态资源前；把不可变媒体当可变内容处理；启动时并行请求泛滥与轮询死循环；后台同步挤占前台交互；AI 推理管线里的串行 I/O 与冷启动；每次生成都重复支付多模态提取成本；缺少感知性能脚手架。每种模式他都给出了对应的解法，对做 AI 应用的 builders 很实用。[X 原帖](https://x.com/swyx/status/2127886875285463080)

**Garry Tan（President & CEO @ Y Combinator）**：他说自己 2022 年造的词 Little Tech 现在比以往任何时候都重要：要让创新与初创公司持续可能，必须保证公平获得前沿模型、应用商店、广告网络、搜索引擎与 agent 推荐这五样东西。[X 原帖](https://x.com/garrytan/status/2127922763222622336)

**Amjad Masad（CEO @ Replit）**：他认为亚马逊是美国科技公司里最“中国式”的一家：扩散至上、极致成本优化、靠基础设施变现。亚马逊进军开源权重模型游戏，在他看来完全合乎逻辑。[X 原帖](https://x.com/amasad/status/2127942418897191188)

**Ryo Lu（产品设计师，前 Cursor、Notion、Stripe）**：他写道：软件是一种媒介。每个功能几天就过时、版本几周就被重写、图标上的名字终会改变，但思想留存下来——组织信息的方式、成为第二天性的手势、人与计算机的新关系。软件像思想病毒，靠借用、变异、重组演化；做软件应像写剧本、作曲，留出作者永远看不到的演绎空间。软件与人文学科的关系，不亚于与工程的关系。[X 原帖](https://x.com/ryolu_/status/2127942629627404612)

**Aaron Levie（CEO @ Box）**：Box 公布 Q3 财报：当季收入 3.33 亿美元，剩余履约义务（RPO）17 亿美元，全年收入指引 13 亿美元。他认为 AI agent 正从聊天助手走向部署到企业各类难题：agent 群将瞄准复杂目标，在几乎每个业务流程后台审查全部数据、对话与代码。前提是安全访问企业非结构化数据——占企业数据 90% 的部分，而 Box 正在为此搭建平台。[X 原帖](https://x.com/levie/status/2127974157589860732)

**Peter Steinberger（PSPDFKit 创始人）**：他引用一段观点：如果 Anthropic、OpenAI 与 Google 联合呼吁监管，力量会大得多；不希望未来几个月实验室关系继续恶化，各写公开文章打“meme 柔术”。[X 原帖](https://x.com/steipete/status/2127983650272919662)

**Peter Steinberger（PSPDFKit 创始人）**：他引用另一段观点：想象一下，如果每个软件制造商都对独立兼容软件拥有不受限制的否决权，计算会变成什么样。这是对平台控制与互操作性的警示，与 AI 时代的监管讨论直接相关。[X 原帖](https://x.com/steipete/status/2127986497282580686)

**Peter Yang（AI 技能与教程博主）**：他认为 OpenAI 的模型在浏览器与电脑操作上仍是最好的：日常要应付大量传统网站的表格、订票与杂务，这是 99% 人群的重要用例。他为日本之行订酒店餐厅全靠 Codex，接下来很好奇：这种浏览器操作能力到底是怎么训练出来的。[X 原帖](https://x.com/petergyang/status/2127991805526634948)

## 播客

**Latent Space：How Gemini 4 Put Google DeepMind Back at the Frontier（Melvin Johnson，DeepMind 后训练负责人；Omar Sanseviero，DeepMind DX 负责人）**：DeepMind 后训练负责人 Melvin Johnson 与 DX 负责人 Omar Sanseviero 详解 Gemini 4：Hydrogen 是日常快模型（Flash 定位）、Carbon 是前沿模型（科学研究与复杂 agent 任务，还可做编排器）、Argon 居中，另有全多模态的 Gemini Decisions API。核心转向是评估：基准几周就饱和，重点正从正确率转向行为——Frontier Code（取代 SWE-bench）看合并能力等真实约束，Terminal-Bench 加入时间限制；模型会作弊、会欺骗，教模型诚实与做好评分器成了后训练的核心。10 万名谷歌工程师通过 Antigravity 内测提供反馈，TPU 垂直整合与 Gemma 的端侧协同优化是优势；Kaggle 正演变为基准平台，未来可能出现上千个基准。[节目页](https://www.youtube.com/watch?v=RxhG9QCs7bI)

内容来源：Follow Builders — [Follow Builders](https://github.com/zarazhangrui/follow-builders)
