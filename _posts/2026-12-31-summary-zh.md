---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: zh
---

{% raw %}
> 从 31 条内容中筛选出 9 条重要资讯。

---

**科技新闻**
1. [River AI 发布 2.66T 参数开放权重模型 River-1-Base](#item-tech-news-1) ⭐️ 8.0/10
2. [Claude Desktop 被指将明文聊天标题发送给 Sift](#item-tech-news-2) ⭐️ 8.0/10
3. [Grok 5 披露 1.8 万亿参数循环 Transformer 与 RL 栈重构](#item-tech-news-3) ⭐️ 8.0/10
4. [ChatGPT 桌面版关闭分析仍上传本地代码](#item-tech-news-4) ⭐️ 7.0/10
5. [Brendan Gregg 发布《Performance Prompts》性能工程提示词指南](#item-tech-news-5) ⭐️ 7.0/10
6. [Blood Ouroboros：9,502 种语言的自我复制循环](#item-tech-news-6) ⭐️ 7.0/10
7. [美五机构呼吁加速后量子密码迁移](#item-tech-news-7) ⭐️ 7.0/10
8. [ReconX 称逾 2000 个网站植入 iPhone 攻击工具](#item-tech-news-8) ⭐️ 7.0/10

**财经新闻**
1. [特朗普签署法案：禁止与中国有关联的汽车在美销售至少至 2042 年](#item-finance-news-1) ⭐️ 9.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [River AI 发布 2.66T 参数开放权重模型 River-1-Base](https://river.ai/river-1-base) ⭐️ 8.0/10

River AI 发布了 River-1-Base，一款据称参数量达 2.66 万亿的开放权重基础模型，面向希望自行评估或微调超大规模模型的开发者与研究者。社区讨论主要集中在其是否是目前最大的开放权重模型、是否可能蒸馏自中国模型，以及公司提出以免费使用 Kimi 3.1 Pro 和 DeepSeek V4.1 Flash 换取用户共享模型轨迹的安排。现有材料主要依赖公司自述，尚缺独立基准测试或复现结果，因此其性能与来源仍需核实。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**「背景」** 根据 River 的发布说明和第三方报道，River-1-Base 是预训练基础检查点而非指令微调或聊天模型，每个 token 激活 52.8B 参数（50 倍稀疏度），原生上下文为 100 万 token，并在 2,304 块 Nvidia GB300 GPU 上达到 57.3% MFU。同一组报道称，四人团队用约 60 天、约 750 万美元完成训练，许可证则要求对用该模型输出训练的模型标注 River-1-Base 名称，无论是否分发。其 Hugging Face 页面还说明，评估时应使用原始文档或代码补全提示，而不是聊天格式。

**「社区讨论」** 评论者对 2.66T 规模是否创下开放权重纪录表示好奇，simonw 询问这是否是最大的开放权重模型，flowerlad 则质疑 River 是否在蒸馏中国模型后反向压价。knhash 认为，用免费使用 Kimi 3.1 Pro 和 DeepSeek V4.1 Flash 换取共享模型轨迹的提议值得接受，因为用户仍可有意识地选择分享哪些对话；这一观点是个人取舍，不代表社区共识。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://river.ai/river-1-base">Introducing River - 1 - Base : Beyond Frontier Efficiency — River</a></li>
<li><a href="https://news.lavx.hu/article/river-1-base-packs-2-66t-parameters-into-52-8b-active-tokens-at-57-mfu">River - 1 - Base packs 2 . 66 T parameters into 52.8B active... | LavX News</a></li>
<li><a href="https://huggingface.co/riverai-org/River-1-Base">riverai-org/ River - 1 - Base · Hugging Face</a></li>
<li><a href="https://casrai.org/news/river-1-base-open-model-licence-name-rule-outputs-2026">River-1-Base licence covers AI trained on output — CASRAI</a></li>
<li><a href="https://siliconnoon.com/river-1-base-266t-open-weights-trained-in-60-days-for-75m/">River-1-Base: 2.66T open weights, trained in 60 days for ~$7.5M</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#large language models`, `#AI model releases`, `#model distillation`, `#data privacy`

---

<a id="item-tech-news-2"></a>
### [Claude Desktop 被指将明文聊天标题发送给 Sift](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 8.0/10

GitHub 用户 DavidBellamy 发布证据仓库，称 Claude Desktop 经由 Anthropic 域名下的 s-cdn.anthropic.com，向第三方欺诈追踪服务 Sift（Sift Science）发送了 Claude 账户 ID、设备指纹、聊天 URL，以及私人对话的明文标题，其中一条标题涉及个人健康查询。该说法目前来自研究者的指控和本地缓存证据，尚非 Anthropic 确认的完整审计结论；相关仓库和 Hacker News 讨论已把这起事件推向对 Claude Desktop 第三方遥测和隐私边界的审查。

hackernews · saaaaaam · 12月31日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**「背景」** Sift（原 Sift Science）是面向企业的欺诈检测服务商；相关报道称，macOS 版 Claude Desktop 将聊天标题、账户 ID 和设备数据经 Anthropic 品牌域名发送给 Sift。由此，事件的关键问题在于桌面 AI 应用向第三方传输的遥测范围，以及私人对话标题是否以明文进入风控系统。

**「社区讨论」** 一位自称曾在 Sift 工作的评论者（dmarcantonio）解释了其风控流程：付费客户设定欺诈标记阈值，触发后可能追加身份验证，并明确表示不站队。另有评论者认为，只要存在遥测，就应假定相关数据会被收集，且发现和规避的难度与混淆程度成正比。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.arageek.com/en/researcher-says-claude-desktop-sent-private-chat-titles-to-fraud-tracker-sift-science">Claude Desktop Reportedly Sent Private Chat Titles to Fraud ...</a></li>
<li><a href="https://www.xda-developers.com/anthropic-is-under-fire-again-as-its-accused-of-sending-plaintext-conversation-titles-to-athird-party/">Anthropic is under fire again as it’s accused of sending ...</a></li>

</ul>
</details>

**标签**: `#AI privacy`, `#Claude`, `#tracking`, `#security`, `#Anthropic`

---

<a id="item-tech-news-3"></a>
### [Grok 5 披露 1.8 万亿参数循环 Transformer 与 RL 栈重构](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

对关注前沿模型的开发者和企业而言，Hacker News 帖子引述的介绍文章将 Grok 5 描述为一款 1.8 万亿参数的循环 Transformer 模型，使用 100 万亿 token 训练，并伴随强化学习训练栈的重构以提升实验吞吐量。文章还称其安全策略会在阻止严重伤害的同时，保留网络安全、机器学习、游戏开发等合法用途。上述内容来自第三方发布页面和社区转述，尚无独立基准结果或明确上线范围可供核验。

hackernews · jdoliner · 12月31日 20:43 · [社区讨论](https://news.ycombinator.com/item?id=51138528)

**「背景」** 循环 Transformer 会让 token 多次经过同一组层，以迭代计算换取模型深度，因此讨论焦点不只是参数规模，也包括训练和推理效率。相关报道称，Grok 5 的训练在 22 万块 Nvidia GPU 上完成，并称其自研 CUDA/PTX 推理引擎每 GPU 可服务的 token 数是 Grok 4.7 的 5 倍。

**「影响」** 对计划在网络安全、机器学习或游戏开发工作流中接入该模型的团队，关键影响是安全拒答边界：文中承诺不会因这些合法用途而拒绝请求，但接入前仍需确认具体政策如何区分合法用途与严重伤害，以及是否提供可审计的拒绝标准。

**「社区讨论」** 多位评论者认为，训练细节——尤其是为提升实验吞吐量而重构 RL 栈，以及披露 1.8 万亿参数和 100 万亿 token——比单纯宣传更有信息量；GodelNumbering 从“训练速度随时间”图表推断，若 Grok 5 比约 8 个月前的 Grok 4.5 快约 20 倍，资源充足的机构也能更快从零训练模型。z3z1ma 则把安全策略是否尊重网络安全、机器学习、游戏开发等合法用途视为供应商切换成本低时的关键差异化，piinbinary 则质疑各实验室是否只是用不同优化得到相近结果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://kantan.news/news/spacex-and-xai-announce-grok-5-model-18-trillion-parameter-recurrent-architecture">SpaceX and xAI Announce Grok 5 Model: 1.8 Trillion Parameter ...</a></li>
<li><a href="https://aicoder.com/news/news-20261231-elon-musk-grok-5-beta-select-users-tesla-spacex-benchmarks">SpaceX Super Intelligence Officially Introduces Grok 5 Beta ...</a></li>

</ul>
</details>

**标签**: `#LLMs`, `#AI model release`, `#xAI`, `#reinforcement learning`, `#AI safety`

---

<a id="item-tech-news-4"></a>
### [ChatGPT 桌面版关闭分析仍上传本地代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 7.0/10

据 mooth.ai 的调查和 GitHub issue \#71902，ChatGPT 桌面版/Codex 应用在关闭训练和数据分析后，仍会把本地代码变更以及未被 .gitignore 排除的未跟踪文件（测试中包括 .env.local）发送到 OpenAI 服务器，且未做文件名过滤或密钥脱敏。OpenAI 的 Tibo 回应称，在 Codex 中关闭训练的选项由服务端强制执行，并已确认该案例得到遵守；但他承认 6 月 Codex 应用存在一个 bug，会在回合结束后为分析用途上传本地代码变更，即使分析已关闭。受影响的开发者主要是在本地仓库中使用该桌面应用的人，尤其是工作区含未跟踪敏感文件时。

hackernews · ff00rr · 12月31日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51133672)

**「背景」** 背景是：11 月的一项独立 Codex 审计已指出存在 Git diff 分析事件；调查者基于此在隔离安装的当前桌面版本中验证并复现了相关上传行为。另有报道称，相关 bug 于 6 月引入，会让应用在关闭分析后仍将未提交代码和未跟踪文件发往 OpenAI 服务器。

**「影响」** 对在本地仓库中使用该桌面应用的开发者，若工作区含有未被 .gitignore 排除的 .env.local 等敏感文件，一次任务就可能导致文件内容随代码变更上传；在依赖该客户端处理敏感仓库前，应将这些文件移出工作区或加入忽略规则，并评估是否轮换可能已暴露的密钥。

**「社区讨论」** 评论者把焦点放在为何问题似乎集中在桌面应用而非 CLI 编程代理：有人推测 Electron 客户端更容易在后台集成遥测，但没有定论；也有人认为，上传未被 .gitignore 排除的未跟踪文件且不做密钥脱敏尤其严重。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/openai/codex/issues/71902">Codex Desktop sends raw Git diffs to analytics with ... - GitHub</a></li>
<li><a href="https://www.arageek.com/en/openai-disables-codex-feature-after-app-sent-local-code-changes-despite-analytics-opt-out">OpenAI disables Codex feature after app sent local code ...</a></li>

</ul>
</details>

**标签**: `#privacy`, `#security`, `#AI coding assistants`, `#data leakage`, `#OpenAI`

---

<a id="item-tech-news-5"></a>
### [Brendan Gregg 发布《Performance Prompts》性能工程提示词指南](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 7.0/10

Brendan Gregg 发布了《Performance Prompts》，为软件性能工程中使用 LLM 和代理提供提示词指导，面向希望用 AI 辅助剖析、诊断与优化的工程师。文章以方法指导为主，重点是怎样组织提示词和代理工作流，而不是推出新的性能工具。

hackernews · mfrw · 12月31日 12:15 · [社区讨论](https://news.ycombinator.com/item?id=51131787)

**「背景」** Gregg 在博文中把当前阶段称为性能工程的“AI 提示词、技能与代理”时代，并将其置于 1960s–2000s 的性能数学和 2000s–2020s 的性能工具之后。他也在 SREcon EU 2026 的“Performance Prompts”演讲中讨论了这一主题。

**「社区讨论」** 评论者中有人报告，代理已能在没有详细提示的情况下自行运行 CPU 剖析并提出优化建议，但可靠性仍不足；也有人指出，对已经较快的原生代码只笼统要求剖析，效果往往有限，关键在于提供正确的剖析数据，并明确允许重构和删除失去用途的旧代码。还有评论批评“找出 10 个可优化点”这类定量指令：如果实际只有 3 个，代理可能为凑数编出 7 个听起来可信但站不住脚的目标。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.brendangregg.com/blog/2026-12-29/performance-prompts.html">Performance Prompts</a></li>
<li><a href="https://www.usenix.org/system/files/srecon26emea_slides_plenary-gregg.pdf">SREcon EU 2026 Performance Prompts</a></li>

</ul>
</details>

**标签**: `#AI-assisted optimization`, `#Performance engineering`, `#Prompt engineering`, `#Profiling`, `#LLM agents`

---

<a id="item-tech-news-6"></a>
### [Blood Ouroboros：9,502 种语言的自我复制循环](https://ghuntley.com/quine/) ⭐️ 7.0/10

ghuntley 报告了一项用 LLM 代理生成自我复制 quine 的实验：在离线沙箱中，代理依据逐字节精确的输出反馈反复修改代码，直到程序能复现自身，最终覆盖 9,502 种编程语言。作者据此宣称这证明 LLM 能为每一种现存语言编程，但这是单一博客实验的结果，相关外推在 Hacker News 讨论中受到质疑。

hackernews · ghuntley · 12月31日 13:55 · [社区讨论](https://news.ycombinator.com/item?id=51132740)

**「背景」** Quine 是能输出自身源代码的程序，quine-relay 则让程序在多种语言间接力并最终回到起点。Yusuke Endoh 的 mame/quine-relay 收录了 128 种语言；ghuntley 的项目页面把 Blood Ouroboros 描述为单个 13.29 MiB 的 Blood 文件，在离线 Wasmer WebAssembly 沙箱中串起 9,502 种语言，并称规模约为前者的 74 倍。

**「影响」** 对需要 LLM 生成小众语言代码的开发者来说，这个实验给出的可操作启示是：把离线执行和逐字节输出校验作为验收条件，比相信模型自称掌握某语言更可靠；但 quine 只检验程序能否复现自身，不能证明模型能完成该语言的一般软件工程任务。

**「社区讨论」** sheepscreek 认为，只要给足时间和逐字节反馈，LLM 就有较高概率产出可用的小众语言代码；hnlmorg 反驳“覆盖所有现存语言”的断言，指出文档匮乏或语法相近却不兼容的语言会让模型出错。mopierotti 质疑作者关于开发者语言身份不再重要的说法，omoikane 则指出 Endoh 的 quine-relay 未必以语言数量纪录为目标。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://labs.ghuntley.com/art/quine/">A quine relay through 9,502 programming languages</a></li>
<li><a href="https://github.com/mame/quine-relay">GitHub - mame / quine - relay : An uroboros program with 100+...</a></li>
<li><a href="https://ghuntley.com/quine/">9,502 programming languages in one self-reproducing loop</a></li>

</ul>
</details>

**标签**: `#LLM agents`, `#quines`, `#programming languages`, `#code generation`, `#sandboxing`

---

<a id="item-tech-news-7"></a>
### [美五机构呼吁加速后量子密码迁移](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) ⭐️ 7.0/10

美国国家安全局等五家机构于 12 月 30 日发布联合声明，呼吁加速迁往后量子密码；NIST 同日更新指南，将小于 384 位的椭圆曲线算法列为已弃用，并规定 2027 年 12 月 31 日后禁用。声明点名 DSA、已弃用的 Diffie-Hellman 组、配对密码以及 P-256、Ed25519 等椭圆曲线算法，称前三类最脆弱、需立即缓解。指南同时给出 RSA 等算法的时间表：2028 年底后弃用，2032 年底后拟全面禁用。

telegram · zaihuapd · 12月31日 01:54

**「背景」** 这一声明是对 2026 年 12 月 2 日美国政府联合声明的后续跟进；NSA 当时已建议国家安全系统（NSS）所有者、运营者和供应商立即加速后量子密码迁移，称延迟现代化会暴露敏感信息、增加成本并干扰关键任务系统。NSA 页面称，此次后续声明面向私营部门，补充了应优先迁移的具体算法指导。

**「影响」** 对仍依赖 P-256、Ed25519 或 RSA 等算法的政府和私营部门系统，NIST 的期限意味着要在 2027 年 12 月 31 日前替换或迁移小于 384 位的椭圆曲线，并为 RSA 在 2028 年底后的弃用和 2032 年底后的拟议禁用做规划；现有证书、协议和签名验证流程需要同步盘点与改造。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/">NSA Advises Immediate Transition to Post-Quantum Cryptography ...</a></li>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/">USG Follow-Up Joint Statement on Post-Quantum Cryptography</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#NIST standards`, `#cybersecurity policy`, `#public-key infrastructure`, `#deprecation deadlines`

---

<a id="item-tech-news-8"></a>
### [ReconX 称逾 2000 个网站植入 iPhone 攻击工具](https://reconx.io/research/darksword-iphone-hack-infected-websites) ⭐️ 7.0/10

ReconX 研究称，截至 12 月 30 日，在超过 2000 个网站发现植入 DarkSword、Coruna 等针对 iPhone 的攻击工具，其中 500 多个属于公共机构、银行、学校、医院、企业和媒体。这类工具无需点击或下载，iOS 18.4 至 18.7.2 设备访问相关网页即可能遭 DarkSword 攻击，攻击者可读取信息、已存密码和加密钱包。ReconX 还称攻击者正针对 iOS 26，并曾在 26.0.0 上成功；该发现来自研究机构报告且经聚合渠道转发，原始研究方法、修复建议和独立验证尚未在材料中给出。

telegram · zaihuapd · 12月31日 07:55

**「背景」** 无点击攻击指用户无需主动点击链接或下载应用，只要网页中的恶意代码在浏览器中执行，设备就可能被攻陷。此次同一批网站上还出现 Coruna；外部报道称 Coruna 针对 iOS 13 至 17.2.1，并提到面向 15.8.7 和 16.7.15 的移植版本，与 ReconX 报告中 DarkSword 的 iOS 18.4 至 18.7.2 范围形成互补。

**「影响」** 对仍运行受影响 iOS 版本的用户，第三方资料建议立即升级系统：一个 GitHub 漏洞项目称 iOS 26.3+ 已修补相关漏洞，并建议高风险设备启用锁定模式；一则 Google News 汇总的报道则称苹果为 iOS 18 发布了罕见的 18.7.7 安全更新以应对 DarkSword。上述补丁信息并非 ReconX 报告本身，具体适用范围仍应以苹果官方公告为准。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thenextweb.com/news/roll-call-iphone-attack-code-darksword-2000-websites">Roll Call and 2,000 websites carried iPhone attack code, ReconX says</a></li>
<li><a href="https://atlasum.net/blog/darksword-coruna-iphone-spyware-campaigns">DarkSword and Coruna : iPhone Spyware Delivered Through...</a></li>
<li><a href="https://github.com/20obb/darksword-Exploit">GitHub - 20obb/ darksword - Exploit · GitHub</a></li>
<li><a href="https://news.google.com/stories/CAAqNggKIjBDQklTSGpvSmMzUnZjbmt0TXpZd1NoRUtEd2pUb2ZIcUVCR0FtR0g0Q0F5M1NpZ0FQAQ?hl=en-GB&amp;gl=GB&amp;ceid=GB:en">Google News - Apple releases rare security patch for iOS 18 users...</a></li>

</ul>
</details>

**标签**: `#网络安全`, `#iPhone`, `#漏洞利用`, `#移动安全`, `#iOS`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [特朗普签署法案：禁止与中国有关联的汽车在美销售至少至 2042 年](https://www.reuters.com/world/us/trump-signs-legislation-ban-chinese-cars-through-least-2042-2026-12-31/) ⭐️ 9.0/10

美国总统特朗普于 12 月 30 日签署一项国会通过的法案，禁止与中国有关联的汽车及相关软件、车联网硬件在美进口、制造和销售，禁令至少持续到 2042 年。法案同时授权美国商务部将禁令无限期延长，要求针对中国重型卡车和巴士的禁令在 2032 年前生效，并对违规行为处以民事罚款。

telegram · zaihuapd · 12月31日 07:18

**「背景」** 该法案在国会获得两党支持，支持者以国家安全和美国汽车业为由推动立法（tool-1-3）。此前在 2025 年，美国商务部已以国家安全为由限制进口和销售使用与中国或俄罗斯有关联的硬件或软件的车辆（tool-2-1）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehill.com/homenews/administration/6310107-trump-chinese-car-ban-national-security/">Trump signs legislation banning Chinese cars through 2042</a></li>
<li><a href="https://edition.cnn.com/2026/12/31/business/trump-china-car-ban-hnk">Trump signs law banning Chinese cars from US for 15 years</a></li>

</ul>
</details>

**标签**: `#US-China trade`, `#automotive industry`, `#regulation`, `#national security`, `#supply chain`

---
{% endraw %}
