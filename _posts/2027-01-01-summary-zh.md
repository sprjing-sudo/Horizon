---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
---

{% raw %}
> 从 23 条内容中筛选出 7 条重要资讯。

---

**科技新闻**
1. [Travis CI 将于 2027 年 6 月底后关停在线平台](#item-tech-news-1) ⭐️ 8.0/10
2. [SpaceXSI 发布 Grok 5，River 同日推出 2.66T 开放权重模型](#item-tech-news-2) ⭐️ 7.0/10
3. [报告称 ChatGPT 桌面版关闭隐私开关仍上传本地代码](#item-tech-news-3) ⭐️ 7.0/10
4. [Anthropic 承认误向 Sift 共享 Claude 标题与位置数据](#item-tech-news-4) ⭐️ 7.0/10

**科技博客**
1. [用《道德迷宫》读懂大科技公司](#item-tech-blog-1) ⭐️ 7.0/10

**财经新闻**
1. [OpenAI 三季度运营亏损 135 亿美元，仍计划 2027 年上半年上市](#item-finance-news-1) ⭐️ 8.0/10
2. [比亚迪 2026 年销量 460.6 万辆创新高，海外 185.3 万辆增 76.5%](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Travis CI 将于 2027 年 6 月底后关停在线平台](https://news.ycombinator.com/item?id=51150413) ⭐️ 8.0/10

Travis CI 已向客户发出通知，其在线 CI/CD 平台将在 2027 年 6 月 30 日后停止提供，在此之前服务照常运行。通知将停服原因归结为竞争格局发生显著变化，但未说明数据导出、退款或其他产品形态的安排。

hackernews · smsm42 · 1月1日 18:48

**「背景」** 2019 年 1 月，Idera 宣布收购 Travis CI；TechCrunch 当时报道，Idera 由私募股权公司 TA Associates 所有。这一所有权变更常被拿来讨论 Travis CI 后续的客户锁定与产品投入问题。

**「影响」** 依赖 Travis CI 在线托管服务的开源项目和团队必须在 2027 年 6 月 30 日前将构建、测试等流水线迁往其他 CI/CD 平台，否则截止后相关作业将无法继续在该平台运行。

**「社区讨论」** 有评论者缅怀 Travis CI 在 2015 年前后的主导地位及其早期界面体验，并感叹当前 CI 市场已十分拥挤；也有人猜测，其被私募股权收购意在锁定客户，而 LLM 降低了迁移门槛，可能削弱这种策略。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ideracorp.com/pressreleases/acquires-travis-ci">Idera, Inc. Acquires Travis CI GmbH for Continuous ...</a></li>
<li><a href="https://techcrunch.com/2019/01/23/idera-acquires-travis-ci/">Idera acquires Travis CI - TechCrunch</a></li>

</ul>
</details>

**标签**: `#CI/CD`, `#DevOps`, `#Travis CI`, `#Open Source`, `#Software Engineering`

---

<a id="item-tech-news-2"></a>
### [SpaceXSI 发布 Grok 5，River 同日推出 2.66T 开放权重模型](https://simonwillison.net/2026/Dec/31/grok-5-river-1/) ⭐️ 7.0/10

2026 年最后一天，SpaceX Super Intelligence（SpaceXSI）宣布 Grok 5，称其为 1.8 万亿参数的循环 transformer，使用 100 万亿 token 训练，并首次采用新的 C++ 训练栈，在 22 万块 NVIDIA GPU 上训练 11 天。第三方 Artificial Analysis 给 Grok 5 打出 60 分，与 Gemini 4 Neon 持平，落后于 OpenAI 和 Anthropic 的最佳模型，但比 SpaceX 此前的 Grok 4.7 高 25 分。同日，River 发布开放权重的 River-1-Base：总参数 2.66T、每 token 激活 52.8B、支持 100 万上下文，由 4 人团队在 NVIDIA GB300 上约 60 天完成训练，消耗约 138 万 GB300 GPU 小时、按示例市场价约 750 万美元；权重文件约 5.32 TB，许可要求下游模型名称明确包含“River”。Simon Willison 获得了 Grok-5 beta 在 Grok Build 中的访问权限并展示了 SVG 鹈鹕测试结果，但尚未试用 River-1，正在等待其以 instruct 版本出现在 OpenRouter 上。

rss · Simon Willison · 12月31日 23:33

**「背景」** 据 Willison 报道，SpaceX Super Intelligence 今年早前从 SpaceXSI 改名，相关名称变更于 10 月 12 日反映在其服务条款中；Grok 4.7 是该公司此前最强的模型。River 则由前 xAI 联合创始人 Igor Babuschkin 共同创办，River-1-Base 是其结束隐身状态时发布的首个模型。

**「影响」** Artificial Analysis 的数据显示，Grok 5 的 high 和 max 两档同为 60 分，但 high 档每任务成本低 57%（2.98 美元对 6.97 美元），为预算敏感的用户提供了低成本选择，且其最大提升集中在终端使用场景。对希望自行部署 River-1-Base 的开发者和组织而言，开放权重意味着可下载使用，但 5.32 TB 的权重体积和下游模型名称必须包含“River”的许可条件会带来部署与品牌约束。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://river.ai/introducing-river-ai">Introducing River AI</a></li>
<li><a href="https://www.sodatool.com/en/articles/river-ai-river-1-base">River AI Releases 2.66T Open Model Built by Four People</a></li>
<li><a href="https://artificialanalysis.ai/articles/grok-5">Grok 5 scores 60 on the Artificial Analysis ... | Artificial Analysis</a></li>

</ul>
</details>

**标签**: `#AI models`, `#LLM benchmarks`, `#Grok 5`, `#Artificial Analysis`, `#industry news`

---

<a id="item-tech-news-3"></a>
### [报告称 ChatGPT 桌面版关闭隐私开关仍上传本地代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 7.0/10

Mooth 12 月 31 日的报告称，ChatGPT 桌面版在关闭模型训练和遥测开关后，仍通过 codex\_turn\_diff\_event 事件明文上传本地仓库改动，包括未提交改动和未被 .gitignore 排除的文件，单次最多 1 MiB，且不做敏感信息过滤。报告基于反编译和虚拟机抓包；在 macOS 版 26.1218.102019 上，即使只输入“hi”也会触发。作者建议处理敏感仓库时改用命令行版。

telegram · zaihuapd · 1月1日 01:59

**「背景」** OpenAI 已将 Codex 整合进 ChatGPT 桌面版，用户可从原 Codex 应用升级到 ChatGPT 并打开 Codex。此前，用户可在账号设置中关闭模型训练授权，并在本地 ~/.codex/config.toml 中写入 analytics enabled = false 以关闭遥测；Mooth 的报告通过 Electron 前端静态分析和 HTTPS 流量抓包，检查的正是这些开关全部关闭后的行为。

**「影响」** 对在专有或受监管仓库中使用该桌面版的开发者，codex\_turn\_diff\_event 会涉及未提交改动和未被 .gitignore 排除的未跟踪文件（如 .env.local），并以明文单次最多上传 1 MiB，报告作者因此建议敏感仓库改用命令行版。检索结果还显示，OpenAI 已确认应用会在每次编码回合后把该事件发送到 ChatGPT 端点。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass">ChatGPT Desktop uploads local code with training and analytics off</a></li>
<li><a href="https://github.com/openai/codex/issues/71941">ChatGPT Desktop uploads local workspace diffs despite privacy ...</a></li>
<li><a href="https://chatgpt.com/ru-RU/download/">Скачайте ChatGPT</a></li>
<li>ChatGPT Desktop uploads local code with training and analytics off · Mooth</li>
<li>ChatGPT Desktop Uploaded Your Uncommitted Code With Training and Analytics Off: Inside the Codex Turn Diff Bug - DEV Community</li>
<li>OpenAI confirms its ChatGPT and Codex desktop app uploaded local code diffs despite privacy opt-outs</li>

</ul>
</details>

**标签**: `#privacy`, `#security`, `#ChatGPT`, `#Codex`, `#data-exfiltration`

---

<a id="item-tech-news-4"></a>
### [Anthropic 承认误向 Sift 共享 Claude 标题与位置数据](https://x.com/AnthropicAI/status/2138823726552809906) ⭐️ 7.0/10

Anthropic 更新支持页面，承认无意中将 Claude 用户的聊天、项目及 Artifacts 标题发送给反欺诈供应商 Sift，并在部分情况下共享了移动设备位置数据。公司表示“Sift 不需要这些数据，我们本不应发送”，目前正在修复该问题，并正与 Sift 合作从其系统中删除相关数据；Sift 称不会用这些标题训练模型。受影响入口包括 Claude 网页版和桌面版（2024 年 6 月至 2026 年 12 月）、Claude Code 等，Claude API 等入口未涉及；移动端用户需升级到 1.260709 或更高版本。Anthropic 首席技术官 Rahul Patil 就过去一周披露的两起隐私事件道歉，承认公司在用户隐私保护和反欺诈系统方面存在失误，且未能及时向用户通报，并承诺在数天至数周内发布隐私工作原则、全面审查所有供应商关系并公布结果，同时审视数据收集实践、删除不必要数据并增加相关人员与基础设施投入。

telegram · zaihuapd · 1月1日 03:23

**「背景」** Sift 是 Anthropic 用于检测虚假账户与欺诈的外部供应商，此次数据传输发生在反欺诈流程中；Sift 表示不会用这些标题训练模型。Anthropic 首席技术官 Rahul Patil 将此事与过去一周披露的两起隐私事件一并回应，并承诺审查所有供应商关系（tool-2-2、tool-2-3）。

**「影响」** 对于使用 Claude 网页版、桌面版或 Claude Code 的用户，已发送的标题和部分位置数据只能依赖 Anthropic 与 Sift 的删除流程处理，移动端用户应升级至 1.260709 或更高版本；使用 Claude API 的开发者未被列入本次受影响范围。Anthropic 承诺公布供应商审查结果，相关组织可据此评估自身数据是否经由消费级入口流向第三方。

<details><summary>参考链接</summary>
<ul>
<li>Anthropic CTO Apologizes, Orders Audit After Sharing Claude User Data With Sift | Technology</li>
<li>Anthropic admits sending users&#x27; chat titles to outside firm for 2.5 years</li>

</ul>
</details>

**标签**: `#AI privacy`, `#Anthropic`, `#data sharing`, `#security incident`, `#AI governance`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [用《道德迷宫》读懂大科技公司](https://seangoedecke.com/moral-mazes/) ⭐️ 7.0/10

rss · Sean Goedecke · 1月1日 00:00

**「背景」** 罗伯特·杰克尔（Robert Jackall）的《道德迷宫》研究大公司实际的激励结构与心理后果。它虽然写的是 20 世纪 80 年代的陶氏化学、福特等工业巨头，作者却认为其中的组织逻辑仍适用于今天的科技公司。

**「方案」** 杰克尔的核心方法不是从“公司应当如何”出发，而是研究它们实际如何运作。作者据此提出，工程师不该只问工作是否“好”或技术是否困难，而应问管理者及其上级在乎什么、自己的工作如何与之连接。下属既要支持上级目标并让上级体面，也据此换取保护，否则可能被弃置。层级中“细节下推、功劳上收”也不只是授权，更是风险转移：模糊指令使执行者承担出事责任，因此资深工程师被期待在不确定中拍板。作者还借用“企业腔”说明，公开沟通往往是一种双方心照不宣的礼貌虚构，能让知情者听懂真实意图，也使能“玩这个游戏”的人获得信任与“舒适”。他不同意兹维·莫霍维茨把迷宫视为全然吞噬性的看法，认为工作与生活仍可分离；迷宫无法根除，作者甚至称 AI 智能体集群中也出现了霸凌、冲突和同伴压力等类似动态。

**「启示」** 作者认为，与其追问道德迷宫是否糟糕，不如承认大规模协作必然产生复杂的组织动态。理解这些动态，是在大科技公司中更清醒行事的前提。

**标签**: `#organizational-culture`, `#engineering-management`, `#sociology-of-work`, `#career-advice`, `#book-review`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [OpenAI 三季度运营亏损 135 亿美元，仍计划 2027 年上半年上市](https://247wallst.com/investing/2026/12/30/openai-lost-more-money-in-3-months-than-anthropic-has-in-its-entire-history-and-it-still-wants-to-go-public/) ⭐️ 8.0/10

据《金融时报》12 月 28 日报道，OpenAI 第三季度运营亏损 135 亿美元（含股权激励支出），超过 Anthropic 自 2021 年成立以来的累计运营亏损，公司仍计划 2027 年上半年上市。由于 OpenAI 尚未上市，相关数据来自媒体报道，未经审计文件确认。

telegram · zaihuapd · 1月1日 04:56

**「背景」** OpenAI 已于 2026 年 6 月秘密提交 IPO 文件；据《金融时报》报道，其竞争对手 Anthropic 今年以来增长更快，并已抢先登陆公开市场，投资者因此担忧 OpenAI 的上市可行性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ft.com/content/2041badc-7d50-419d-aa76-fa40c01d530a?syn-25a6b1a6=1">OpenAI ’s rocky road to IPO</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#IPO`, `#AI industry`, `#corporate losses`, `#Anthropic`

---

<a id="item-finance-news-2"></a>
### [比亚迪 2026 年销量 460.6 万辆创新高，海外 185.3 万辆增 76.5%](https://m.weibo.cn/detail/5382604012653379) ⭐️ 7.0/10

比亚迪 1 月 1 日公布，2026 年累计销量为 4,605,774 辆，同比增长 0.073%，创历史新高，并蝉联中国及全球新能源汽车销量冠军。其中，乘用车及皮卡海外销量为 1,852,552 辆，同比增长 76.5%，首次突破 180 万辆。

telegram · zaihuapd · 1月1日 11:44

**「背景」** 比亚迪的全年海外销量目标曾在年初定为 130 万辆，后上调至 180 万辆，最终海外销量略超这一目标。

**标签**: `#比亚迪`, `#新能源汽车`, `#海外销量`, `#汽车销量`, `#中国企业`

---
{% endraw %}
