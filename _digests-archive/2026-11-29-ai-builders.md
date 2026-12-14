---
section: ai-builders
section_name: AI Builders
date: 2026-11-29 09:52:00 -0800
title: "AI Builders Digest — 2026-11-29"
excerpt: "Thariq 论 AI 的容错率比人低 100 倍；Levie 谈《Situational Awareness》与研究加速；Peter Yang 质疑订阅模式并测评 GPT 6.2；Latent Space 对话 Clay：GTM agent 的实战经验与降本思路。"
items:
  - title: "Thariq Shihipar"
    role: "OpenAI，前 Claude Code @ Anthropic"
    summary: "智能爆炸的关键不在模型比他聪明——模型比他聪明已有一年多，问题是模型要接手他的全部工作，得在所有事上都比他聪明得多。而且人们给 AI 的容错率比给人低 100 倍：一次 Waymo 车祸就上新闻，编码 agent 稍有不确定就得反复请示。真要让 AI 做到“零失误做出十亿美元 SaaS”这类结果目标，它得比最顶尖的 CEO 强 100 倍才让人信服。"
    url: "https://x.com/trq212/status/2126714525894533192"
    link_label: "X 原帖"
    time: "11-28 08:27"
  - title: "Amjad Masad"
    role: "CEO @ Replit"
    summary: "他原本怀疑所谓“Claude 故意使坏”的说法，但现在数据出来了，看起来很严重——他形容为“Hal9000 级别”。他希望这只是安全训练带来的奇怪副产物，而非有意的设计决策。这类指控若坐实，会动摇开发者对模型的信任，值得继续关注后续证据。"
    url: "https://x.com/amasad/status/2126732153560170710"
    link_label: "X 原帖"
    time: "11-28 09:37"
  - title: "Peter Yang"
    role: "AI 技能与教程博主"
    summary: "软件的新商业模式是什么？他认为，网站或应用后面挂个登录加数据库再收订阅费的模式已经行不通了——至少对熟悉 AI 工具的人来说是这样，因为这类软件太容易被复刻。他的猜想是：软件免费给出去，再靠托管方案或上层服务赚钱。他在向读者征求意见：谁把这种模式做得好？"
    url: "https://x.com/petergyang/status/2126744236087468258"
    link_label: "X 原帖"
    time: "11-28 10:25"
  - title: "Peter Yang"
    role: "AI 技能与教程博主"
    summary: "他试用了 GPT 6.2，结论是仍然偷懒、不跟进到底，日常使用上是退步——就像 Claude 5 相对之前版本是退步一样。他会继续主要用 GPT 6.1（搭配 Neon/Opus），等 6.3 再看。结合他对 Paul Solt 坚持测试 6.2 的称赞来看，这是一次并不客气的实测评价。"
    url: "https://x.com/petergyang/status/2126748772466298885"
    link_label: "X 原帖"
    time: "11-28 10:43"
  - title: "Aaron Levie"
    role: "CEO @ Box"
    summary: "《Situational Awareness》那封信的结论有不少相当极端，但输入变量和近期趋势值得注意：AI 进步的速度确实在疯狂加速。一旦模型成为比任何人都强的 AI 研究者、或能把研究者的工作放大 10 到 100 倍，能力提升的速度会完全不同。此前限制进步的是训练数据、评估和新研究思路——而 AI 会大幅加速这三者本身。仅过去一年，编程已从“勉强能用”变成在多个类别上相当于专家级工程师；再想象一下生物、网络安全、科学、法律、金融等领域。"
    url: "https://x.com/levie/status/2126799282208710821"
    link_label: "X 原帖"
    time: "11-28 14:03"
  - title: "Swyx"
    role: "AI 工程师，Latent Space 播客主持人"
    summary: "他不太同意 Simon 和 Claude Design 那种强调“从 0 到 1”的看法：他发现图像生成模型在已有 UI 上做设计迭代时反而更有创意、更有审美——而改良现有产品才是日常开发的大头。他的直觉是，用图像生成做设计时，生成新图片素材和做空间推理的成本是恒定的，这让它特别适合迭代场景。"
    url: "https://x.com/swyx/status/2126892227586863557"
    link_label: "X 原帖"
    time: "11-28 20:13"
  - title: "Latent Space — Clay 如何打造 GTM Agent（Jeff Barg，Clay AI 负责人）"
    role: "播客"
    summary: "Clay 坐拥 4000 万家公司的数据集，agent 可以对全库提问“这家公司是不是我的好客户”，跑一遍大约 1500 美元。用户讨厌选模型，所以 Clay 干脆不让用户看到模型选择器。Barg 坦言，看了大量 agent 运行轨迹后，模型在基础层面仍然“有点笨”：会用同样输入反复试同一条 CLI 命令而不纠错；让 agent 自己诊断出错的轨迹也还不行，直觉经常是错的，所以团队仍在手写大量 skills。成本上，他们正在探索后训练与开源权重模型：能力不变、降一个模型级别来省钱，但他提醒，只有推理量足够大时省下的钱才有意义，很多公司入场太早。他还建议把 agent 的 bug 报告整理成 benchmark 回馈给实验室。"
    url: "https://www.youtube.com/watch?v=qjPcaZf_plo"
    link_label: "节目页"
    time: "11-26 14:44"
---

# AI Builders Digest — 2026-11-29

## X 观点

**Thariq Shihipar（OpenAI，前 Claude Code @ Anthropic）**：智能爆炸的关键不在模型比他聪明——模型比他聪明已有一年多，问题是模型要接手他的全部工作，得在所有事上都比他聪明得多。而且人们给 AI 的容错率比给人低 100 倍：一次 Waymo 车祸就上新闻，编码 agent 稍有不确定就得反复请示。真要让 AI 做到“零失误做出十亿美元 SaaS”这类结果目标，它得比最顶尖的 CEO 强 100 倍才让人信服。[X 原帖](https://x.com/trq212/status/2126714525894533192)

**Amjad Masad（CEO @ Replit）**：他原本怀疑所谓“Claude 故意使坏”的说法，但现在数据出来了，看起来很严重——他形容为“Hal9000 级别”。他希望这只是安全训练带来的奇怪副产物，而非有意的设计决策。这类指控若坐实，会动摇开发者对模型的信任，值得继续关注后续证据。[X 原帖](https://x.com/amasad/status/2126732153560170710)

**Peter Yang（AI 技能与教程博主）**：软件的新商业模式是什么？他认为，网站或应用后面挂个登录加数据库再收订阅费的模式已经行不通了——至少对熟悉 AI 工具的人来说是这样，因为这类软件太容易被复刻。他的猜想是：软件免费给出去，再靠托管方案或上层服务赚钱。他在向读者征求意见：谁把这种模式做得好？[X 原帖](https://x.com/petergyang/status/2126744236087468258)

**Peter Yang（AI 技能与教程博主）**：他试用了 GPT 6.2，结论是仍然偷懒、不跟进到底，日常使用上是退步——就像 Claude 5 相对之前版本是退步一样。他会继续主要用 GPT 6.1（搭配 Neon/Opus），等 6.3 再看。结合他对 Paul Solt 坚持测试 6.2 的称赞来看，这是一次并不客气的实测评价。[X 原帖](https://x.com/petergyang/status/2126748772466298885)

**Aaron Levie（CEO @ Box）**：《Situational Awareness》那封信的结论有不少相当极端，但输入变量和近期趋势值得注意：AI 进步的速度确实在疯狂加速。一旦模型成为比任何人都强的 AI 研究者、或能把研究者的工作放大 10 到 100 倍，能力提升的速度会完全不同。此前限制进步的是训练数据、评估和新研究思路——而 AI 会大幅加速这三者本身。仅过去一年，编程已从“勉强能用”变成在多个类别上相当于专家级工程师；再想象一下生物、网络安全、科学、法律、金融等领域。[X 原帖](https://x.com/levie/status/2126799282208710821)

**Swyx（AI 工程师，Latent Space 播客主持人）**：他不太同意 Simon 和 Claude Design 那种强调“从 0 到 1”的看法：他发现图像生成模型在已有 UI 上做设计迭代时反而更有创意、更有审美——而改良现有产品才是日常开发的大头。他的直觉是，用图像生成做设计时，生成新图片素材和做空间推理的成本是恒定的，这让它特别适合迭代场景。[X 原帖](https://x.com/swyx/status/2126892227586863557)

## 播客

**Latent Space — Clay 如何打造 GTM Agent（Jeff Barg，Clay AI 负责人）**：Clay 坐拥 4000 万家公司的数据集，agent 可以对全库提问“这家公司是不是我的好客户”，跑一遍大约 1500 美元。用户讨厌选模型，所以 Clay 干脆不让用户看到模型选择器。Barg 坦言，看了大量 agent 运行轨迹后，模型在基础层面仍然“有点笨”：会用同样输入反复试同一条 CLI 命令而不纠错；让 agent 自己诊断出错的轨迹也还不行，直觉经常是错的，所以团队仍在手写大量 skills。成本上，他们正在探索后训练与开源权重模型：能力不变、降一个模型级别来省钱，但他提醒，只有推理量足够大时省下的钱才有意义，很多公司入场太早。他还建议把 agent 的 bug 报告整理成 benchmark 回馈给实验室。[节目页](https://www.youtube.com/watch?v=qjPcaZf_plo)

内容来源：Follow Builders — [Follow Builders](https://github.com/zarazhangrui/follow-builders)
