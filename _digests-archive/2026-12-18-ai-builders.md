---
section: ai-builders
section_name: AI Builders
date: 2026-12-18 09:50:31 -0800
title: "AI Builders Digest — 2026-12-18"
excerpt: "Levie 说等模型变强再做迁移项目反而更划算，Claude 上实时翻译与零数据保留，Swyx 看好 thinky 的交互模型；Latent Space 与 LangChain 谈 agent 工程现状。"
items:
  - title: "Aaron Levie"
    role: "CEO @ Box"
    summary: "说「等 AI 变强再做」居然真成立：一年前的大型数据/ERP 迁移或代码现代化项目，今天动手反而进度更前，因为模型能力已是当时的 10 倍。推论是产品与项目规划要预设周期内会有几代模型进步，原本估一年的事可按 6 个月排。"
    url: "https://x.com/levie/status/2133449114579050827"
    link_label: "X 原帖"
    time: "12-16 22:28"
  - title: "Peter Yang"
    role: "AI 教程作者"
    summary: "推荐 Kevin Ngo 的客座文章：Kevin 用 AI 做游戏和视频拿到 900 多万次观看、被 Anthropic 与 OpenAI 推荐，文章给出做 90 秒卡通塔防游戏、黑魂风 3D 动作游戏和纯代码恐龙短片的确切步骤与 prompts。"
    url: "https://x.com/petergyang/status/2133596873391002047"
    link_label: "X 原帖"
    time: "12-17 08:15"
  - title: "Matt Turck"
    role: "FirstMark / MAD Podcast"
    summary: "笑称 AI 把自己的小播客也颠覆了：MAD Podcast 的 2026 年回顾由 AI 主持完成，连闲聊都比他本人做得好，背后是 Gradium 新的全双工（full-duplex）语音 AI 模型。语音 agent 从问答走向自然对话节目。"
    url: "https://x.com/mattturck/status/2133605147653906860"
    link_label: "X 原帖"
    time: "12-17 08:48"
  - title: "Josh Woodward"
    role: "VP @ Google"
    summary: "宣布 Google 与全球早期风投 Antler 合作，帮助数千名早期创始人加速：直接使用 DeepMind 前沿模型、抢先体验 Gemini 功能、技术 office hours，以及与研究人员的直接反馈通道。大厂正把模型分发做进创业孵化管线。"
    url: "https://x.com/joshwoodward/status/2133607757530136822"
    link_label: "X 原帖"
    time: "12-17 08:58"
  - title: "Google Labs"
    role: "Google"
    summary: "宣布 Nano Banana 3 上线游戏创作平台 Pillowfort，称游戏作品质量全面大幅提升；同日 Pillowfort 已在 63 个国家正式开放。图像模型迭代直接转化为用户创作工具的升级。"
    url: "https://x.com/GoogleLabs/status/2133613101031550990"
    link_label: "X 原帖"
    time: "12-17 09:19"
  - title: "Amjad Masad"
    role: "CEO @ Replit"
    summary: "建议假期前跑一遍 Replit 的安全扫描 swarm + 验证 + 修复闭环，称其由 OpenAI 的 Daybreak 网络安全模型驱动。安全审查正从静态扫描变成多 agent 自主验证与修补。"
    url: "https://x.com/amasad/status/2133615533434294637"
    link_label: "X 原帖"
    time: "12-17 09:29"
  - title: "Claude"
    role: "Anthropic"
    summary: "宣布 Claude 实时翻译 beta：把手机递给对方即可出声互译，iPhone 与 Android 的 Pro、Max、Ultra 套餐可用；另支持 60 种语言听写、50 种语言语音模式（含阿拉伯语、他加禄语、泰米尔语、泰语、乌尔都语等），所有套餐可用、非英语为 beta。"
    url: "https://x.com/claudeai/status/2133624242889687348"
    link_label: "X 原帖"
    time: "12-17 10:03"
  - title: "Aditya Agarwal"
    role: "General Partner @ SPC"
    summary: "发布 Minus One 新一期，与 Skild AI 联合创始人 Abhinav Gupta 谈机器人还卡在哪：从视觉研究到通用机器人模型 S1、再从做模型转向亲自部署机器人。他补了一句：让机器人 demo 跑通是一回事，24/7 运转是另一回事。"
    url: "https://x.com/adityaag/status/2133637520151744539"
    link_label: "X 原帖"
    time: "12-17 10:56"
  - title: "Claude"
    role: "Anthropic"
    summary: "宣布在 Claude Platform 上建产品的公司，现在可向符合条件的客户提供零数据保留（ZDR），配合 Enterprise Frontier Safeguards，今日起 public beta。合规能力从直客扩展到平台下游客户。"
    url: "https://x.com/claudeai/status/2133640163351777650"
    link_label: "X 原帖"
    time: "12-17 11:07"
  - title: "Matt Turck"
    role: "FirstMark / MAD Podcast"
    summary: "与前 OpenAI 开放性（open-endedness）研究负责人、现 Lila Sciences 的 Kenneth Stanley 对谈：AI 解了黎曼问题，但真能发明吗？话题包括创造力才是智能的真测试、选问题比解问题更难、规模能否单独带来创造力、苦涩的教训会在哪里失效。"
    url: "https://x.com/mattturck/status/2133647618513219871"
    link_label: "X 原帖"
    time: "12-17 11:36"
  - title: "Dan Shipper"
    role: "CEO @ Every"
    summary: "分享 Every frontier 团队实验：GPT-6.3 Astra Persistent 做文案编辑极强，与 Astra 6.3 high、6.2 high 正面对比（每模型 3 轮、每轮 12 篇稿），找到的有用修改多 36%。长时持续模式的收益开始有量化证据。"
    url: "https://x.com/danshipper/status/2133657300233748901"
    link_label: "X 原帖"
    time: "12-17 12:15"
  - title: "Garry Tan"
    role: "President & CEO @ Y Combinator"
    summary: "说机器确实会递归自我改进，但更大、更重要的问题是：人如何用机器递归改进自己的生活？把讨论从模型能力曲线拉回到个人杠杆。"
    url: "https://x.com/garrytan/status/2133695534070480973"
    link_label: "X 原帖"
    time: "12-17 14:47"
  - title: "Guillermo Rauch"
    role: "CEO @ Vercel"
    summary: "称 Vercel Workflows 现在能承载任意复杂、任意长的序列，如 agent 运行：靠新的 QuickJS 快照技术，他的 AI 模型国际象棋锦标赛理论上可有无限步、零开销。LLM 调用会失败、机器会宕机，但工作流耐久运行，且步间延迟与启动开销都已大幅压低。"
    url: "https://x.com/rauchg/status/2133712718234583402"
    link_label: "X 原帖"
    time: "12-17 15:55"
  - title: "Swyx"
    role: "Latent Space"
    summary: "称 Thinking Machines（thinky）是当下最令人兴奋的美国 neolab：唯一紧跟 Gemini Live duplex 与 OpenAI Skydive 之后交付交互模型 API 的新实验室，Mira Murati 与 Soumith Chintala 正以百分之一的规模和资金跟大实验室正面竞争。"
    url: "https://x.com/swyx/status/2133743419722019090"
    link_label: "X 原帖"
    time: "12-17 17:57"
  - title: "Latent Space：The State of Agent Engineering — Harrison Chase & Julia Schottenstein, LangChain"
    role: "Harrison Chase 与 Julia Schottenstein（LangChain）"
    summary: "LangChain 的 Harrison Chase 与 Julia Schottenstein 认为，agent 正从做任务转向围绕目标主动运行，难点是把人脑中的上下文、反馈和边界变成可观测、可治理的行为：目标设不好会适得其反（如「消灭所有 bug」可能删掉整个代码库），记忆隔离目前还主要靠 prompt。主持人介绍的 Raven One 轨迹模型可处理 500 万 token traces、约比 Opus 便宜 450 倍；嘉宾举 Workday 约 6 亿美元 agent 收入为例，称护城河在企业拥有并持续改进自己的 agent 行为。"
    url: "https://www.youtube.com/@LatentSpacePod"
    link_label: "节目页"
    time: "12-17 06:07"
---

## X 观点

**Aaron Levie（CEO @ Box）**：说「等 AI 变强再做」居然真成立：一年前的大型数据/ERP 迁移或代码现代化项目，今天动手反而进度更前，因为模型能力已是当时的 10 倍。推论是产品与项目规划要预设周期内会有几代模型进步，原本估一年的事可按 6 个月排。[X 原帖](https://x.com/levie/status/2133449114579050827)

**Peter Yang（AI 教程作者）**：推荐 Kevin Ngo 的客座文章：Kevin 用 AI 做游戏和视频拿到 900 多万次观看、被 Anthropic 与 OpenAI 推荐，文章给出做 90 秒卡通塔防游戏、黑魂风 3D 动作游戏和纯代码恐龙短片的确切步骤与 prompts。[X 原帖](https://x.com/petergyang/status/2133596873391002047)

**Matt Turck（FirstMark / MAD Podcast）**：笑称 AI 把自己的小播客也颠覆了：MAD Podcast 的 2026 年回顾由 AI 主持完成，连闲聊都比他本人做得好，背后是 Gradium 新的全双工（full-duplex）语音 AI 模型。语音 agent 从问答走向自然对话节目。[X 原帖](https://x.com/mattturck/status/2133605147653906860)

**Josh Woodward（VP @ Google）**：宣布 Google 与全球早期风投 Antler 合作，帮助数千名早期创始人加速：直接使用 DeepMind 前沿模型、抢先体验 Gemini 功能、技术 office hours，以及与研究人员的直接反馈通道。大厂正把模型分发做进创业孵化管线。[X 原帖](https://x.com/joshwoodward/status/2133607757530136822)

**Google Labs（Google）**：宣布 Nano Banana 3 上线游戏创作平台 Pillowfort，称游戏作品质量全面大幅提升；同日 Pillowfort 已在 63 个国家正式开放。图像模型迭代直接转化为用户创作工具的升级。[X 原帖](https://x.com/GoogleLabs/status/2133613101031550990)

**Amjad Masad（CEO @ Replit）**：建议假期前跑一遍 Replit 的安全扫描 swarm + 验证 + 修复闭环，称其由 OpenAI 的 Daybreak 网络安全模型驱动。安全审查正从静态扫描变成多 agent 自主验证与修补。[X 原帖](https://x.com/amasad/status/2133615533434294637)

**Claude（Anthropic）**：宣布 Claude 实时翻译 beta：把手机递给对方即可出声互译，iPhone 与 Android 的 Pro、Max、Ultra 套餐可用；另支持 60 种语言听写、50 种语言语音模式（含阿拉伯语、他加禄语、泰米尔语、泰语、乌尔都语等），所有套餐可用、非英语为 beta。[X 原帖](https://x.com/claudeai/status/2133624242889687348)

**Aditya Agarwal（General Partner @ SPC）**：发布 Minus One 新一期，与 Skild AI 联合创始人 Abhinav Gupta 谈机器人还卡在哪：从视觉研究到通用机器人模型 S1、再从做模型转向亲自部署机器人。他补了一句：让机器人 demo 跑通是一回事，24/7 运转是另一回事。[X 原帖](https://x.com/adityaag/status/2133637520151744539)

**Claude（Anthropic）**：宣布在 Claude Platform 上建产品的公司，现在可向符合条件的客户提供零数据保留（ZDR），配合 Enterprise Frontier Safeguards，今日起 public beta。合规能力从直客扩展到平台下游客户。[X 原帖](https://x.com/claudeai/status/2133640163351777650)

**Matt Turck（FirstMark / MAD Podcast）**：与前 OpenAI 开放性（open-endedness）研究负责人、现 Lila Sciences 的 Kenneth Stanley 对谈：AI 解了黎曼问题，但真能发明吗？话题包括创造力才是智能的真测试、选问题比解问题更难、规模能否单独带来创造力、苦涩的教训会在哪里失效。[X 原帖](https://x.com/mattturck/status/2133647618513219871)

**Dan Shipper（CEO @ Every）**：分享 Every frontier 团队实验：GPT-6.3 Astra Persistent 做文案编辑极强，与 Astra 6.3 high、6.2 high 正面对比（每模型 3 轮、每轮 12 篇稿），找到的有用修改多 36%。长时持续模式的收益开始有量化证据。[X 原帖](https://x.com/danshipper/status/2133657300233748901)

**Garry Tan（President & CEO @ Y Combinator）**：说机器确实会递归自我改进，但更大、更重要的问题是：人如何用机器递归改进自己的生活？把讨论从模型能力曲线拉回到个人杠杆。[X 原帖](https://x.com/garrytan/status/2133695534070480973)

**Guillermo Rauch（CEO @ Vercel）**：称 Vercel Workflows 现在能承载任意复杂、任意长的序列，如 agent 运行：靠新的 QuickJS 快照技术，他的 AI 模型国际象棋锦标赛理论上可有无限步、零开销。LLM 调用会失败、机器会宕机，但工作流耐久运行，且步间延迟与启动开销都已大幅压低。[X 原帖](https://x.com/rauchg/status/2133712718234583402)

**Swyx（Latent Space）**：称 Thinking Machines（thinky）是当下最令人兴奋的美国 neolab：唯一紧跟 Gemini Live duplex 与 OpenAI Skydive 之后交付交互模型 API 的新实验室，Mira Murati 与 Soumith Chintala 正以百分之一的规模和资金跟大实验室正面竞争。[X 原帖](https://x.com/swyx/status/2133743419722019090)

## 播客

**Latent Space：The State of Agent Engineering — Harrison Chase & Julia Schottenstein, LangChain（Harrison Chase 与 Julia Schottenstein（LangChain））**：LangChain 的 Harrison Chase 与 Julia Schottenstein 认为，agent 正从做任务转向围绕目标主动运行，难点是把人脑中的上下文、反馈和边界变成可观测、可治理的行为：目标设不好会适得其反（如「消灭所有 bug」可能删掉整个代码库），记忆隔离目前还主要靠 prompt。主持人介绍的 Raven One 轨迹模型可处理 500 万 token traces、约比 Opus 便宜 450 倍；嘉宾举 Workday 约 6 亿美元 agent 收入为例，称护城河在企业拥有并持续改进自己的 agent 行为。[节目页](https://www.youtube.com/@LatentSpacePod)

内容来源：Follow Builders — [Follow Builders](https://github.com/zarazhangrui/follow-builders)
