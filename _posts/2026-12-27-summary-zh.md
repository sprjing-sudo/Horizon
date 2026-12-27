---
layout: default
title: "Horizon Summary: 2026-12-27 (ZH)"
date: 2026-12-27
lang: zh
---

{% raw %}
> 从 32 条内容中筛选出 8 条重要资讯。

---

**科技新闻**
1. [Asahi Linux 7.4 报告详解触控板与音频](#item-tech-news-1) ⭐️ 8.0/10
2. [JSON Huang：在 GPU 上用前缀和解析 JSON](#item-tech-news-2) ⭐️ 7.0/10
3. [SHA-512 38 轮碰撞攻击取得进展，完整算法未破](#item-tech-news-3) ⭐️ 7.0/10
4. [Willison 分享 Ronacher 对 agentic engineering 与开源社区的担忧](#item-tech-news-4) ⭐️ 7.0/10
5. [SK 海力士提前量产 HBM4E，八层 32GB 版本先行](#item-tech-news-5) ⭐️ 7.0/10
6. [OpenAI 称其 AI 证明 BSD 猜想更强形式](#item-tech-news-6) ⭐️ 7.0/10

**科技博客**
1. [为什么管理者仍应雇用人类工程师](#item-tech-blog-1) ⭐️ 5.0/10

**财经新闻**
1. [前 11 个月工业企业利润同比增长 14.8%，电子设备利润翻倍](#item-finance-news-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Asahi Linux 7.4 报告详解触控板与音频](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 8.0/10

Asahi Linux 发布了 7.4 进展报告，详细说明为 Apple Silicon 提供硬件支持所做的反向工程和工程更新，重点涉及触控板及其 Taptic Engine 的行为，以及音频采样率处理。该报告面向在 Apple 硬件上运行 Linux 的开发者和用户，技术细节比常规版本公告更深入。

hackernews · hjun1052 · 12月27日 10:13 · [社区讨论](https://news.ycombinator.com/item?id=51072336)

**「背景」** Apple 的触控板集成了 Taptic Engine；这一力反馈装置最初为 iPhone 开发，用于取代振动马达并实现精确的触觉反馈。Asahi Linux 是面向 Apple Silicon Mac 的 Linux 移植项目，其进展报告通常用于说明内核驱动和硬件启用工作的细节。

**「社区讨论」** 多名评论者称赞报告的技术深度和沟通方式，认为对 Taptic Engine 及音频采样率的逆向工程说明尤其有价值，甚至有人认为这种沟通比代码本身更重要。一名使用 NixOS 的 M1 Pro 用户表示更偏好 Asahi Linux，另一名用户则称会在 Touch ID 获得支持后再安装。

<details><summary>参考链接</summary>
<ul>
<li>Progress Report: Linux 7.4 - Asahi Linux</li>

</ul>
</details>

**标签**: `#Asahi Linux`, `#Apple Silicon`, `#reverse engineering`, `#Linux kernel`, `#open source`

---

<a id="item-tech-news-2"></a>
### [JSON Huang：在 GPU 上用前缀和解析 JSON](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 7.0/10

《JSON Huang》一文介绍了在 GPU 上解析 JSON 的算法思路：把解析过程表示为状态机，并用并行前缀和（parallel prefix sum）在数据块之间传播解析状态。作者 matthewmatthew 表示，这一系列文章意在解释底层算法并展示其 \`pleasant\` 项目；他正在本地优化该解析器，希望原始吞吐量和能效都超过 simdjson，并用 \`graph.profile\(\)\` 查看计算图各阶段的 GPU 耗时。当前材料没有给出与 simdjson 的基准测试结果，因此这些超越目标仍属开发中的计划。

hackernews · matthewmatthew · 12月27日 16:51 · [社区讨论](https://news.ycombinator.com/item?id=51075712)

**「背景」** JSON 解析通常依赖分支密集的状态转移，CPU 侧已有 simdjson 等 SIMD 方案；GPU 版本的关键难点是在大量并行工作项之间保持正确的词法和语法状态。GpJSON 这项此前的研究也探索过 GPU 上的 JSON 数据处理，并与 SIMD 解析库进行比较。

**「影响」** 对考虑采用的开发者，关键不是单看解析吞吐，而是端到端成本：小文档的传输和启动开销可能抵消并行收益，只有大文件或大批量、且结果可留在 GPU 上的场景才更有希望；基准测试需要把主机—设备传输计入。

**「社区讨论」** 讨论中，halflife 称赞前缀和的讲解以及把 monad 用于状态机的做法；ashvardanian 则提到 StringZilla v6 候选版本已有面向 NVIDIA、AMD 和 Apple GPU 的后端，并在其 UStore 数据库引擎中把 JSON 文档暂存到 GPU 上以连接 OLTP 与 OLAP。carterschonwald 还分享了一种“预语法”解析思路，称可把 JSON、CBOR 和 STEP CAD 文件解码到紧凑二进制表示，速度约为 1 GB/s。

<details><summary>参考链接</summary>
<ul>
<li>[PDF] GpJSON: High-performance JSON Data Processing on GPUs</li>

</ul>
</details>

**标签**: `#GPU computing`, `#JSON parsing`, `#parallel algorithms`, `#performance optimization`, `#state machines`

---

<a id="item-tech-news-3"></a>
### [SHA-512 38 轮碰撞攻击取得进展，完整算法未破](https://eprint.iacr.org/2026/3595) ⭐️ 7.0/10

一篇新密码分析论文报告了对缩减轮数 SHA-512 的碰撞攻击取得显著进展，重点是把 38 步版本的攻击复杂度大幅降低；社区讨论给出的成本约为 2^53.58 次压缩。该结果仍未攻破完整的 80 步 SHA-512，现有标准 SHA-512 部署没有被破解，但安全裕度缩减成为讨论焦点。

hackernews · quantumauditlab · 12月27日 11:10 · [社区讨论](https://news.ycombinator.com/item?id=51072633)

**「背景」** SHA-512 是 NIST SHA-2 家族的 64 位成员，完整版本执行 80 个压缩步。评估缩减步数版本的碰撞阻力，是衡量其剩余安全裕度的常用方法：此前使用标准初始向量的实用碰撞达到 36 步，而 37、38、39 步攻击仍属理论结果，复杂度分别约为 2^75.2、2^99.0 和 2^101 次压缩。

**「影响」** 对当前使用标准 SHA-512 的组织，攻击仅覆盖 80 步中的 38 步，仍有 42 步未被攻击，且没有已知技术能弥合这一差距，因此不构成现实碰撞风险。实际应对是保持密码敏捷性并跟踪此类缩减轮数攻击的进展，而非立即替换 SHA-512。

**「社区讨论」** 评论区对结果的意义存在分歧：一位评论者强调进展速度，称 38 步碰撞成本已从 2^99 降至 2^53.58 次压缩（约 1,479 V100 小时），且相关方法也适用于 38–39 步 SHA-256；另一位则指出已有 57 轮 SHA-512 攻击，38 步攻击距离完整的 80 步仍远。还有评论提醒 SHA-512 有 80 步，这属于对大幅削弱版本的攻击，不应理解为完整算法被攻破。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://eprint.iacr.org/2026/3595">New Collision Attacks on SHA-512 - eprint.iacr.org</a></li>
<li><a href="https://quantumauditlab.com/en/articles/sha-512-38-step-collision-attack-explained/">SHA-512 38-Step Collision Attack: Is SHA-512 Broken?</a></li>
<li><a href="https://www.solosoft.dev/post/sha512-38-step-collision-cost/">SHA-512 Collisions Reach 38 of 80 Steps: A Four-Week Sprint ...</a></li>
<li>Researchers erode SHA-512 security margin with new collision attacks — TechNewsReel</li>
<li>Practical collision attacks reach 38 steps on reduced SHA-512 - Newzino</li>
<li>Tsinghua team reports first practical 37- and 38-step SHA-512 collisions | MLQ.ai</li>

</ul>
</details>

**标签**: `#cryptography`, `#cryptanalysis`, `#SHA-512`, `#security`, `#research paper`

---

<a id="item-tech-news-4"></a>
### [Willison 分享 Ronacher 对 agentic engineering 与开源社区的担忧](https://simonwillison.net/2026/Dec/27/endings-and-beginnings/) ⭐️ 7.0/10

Simon Willison 于 12 月 27 日发文，突出并赞同 Armin Ronacher 年终回顾《Endings and Beginnings》中的一项警告：agentic engineering 将对 Python、Rust 和 JavaScript 等开源社区造成痛苦冲击。Ronacher 认为，LLM 在开放信息上训练，而先发公司随后关闭了大门，这一矛盾使社区同时面对存亡风险与既有开源价值之间的张力。他还指出，许多最有经验、最能帮助社区找对方向的人已经选择退出这场讨论，并希望他们重新参与；Willison 表示自己也有同样的担忧。

rss · Simon Willison · 12月27日 11:54

**「背景」** 这里的 agentic engineering 指把大语言模型和编码代理用于软件开发的实践，也是 Ronacher 这篇年终回顾讨论的主题。Ronacher 在文中称，他已在认真尝试 agentic 编程，并经常用“vibecoded”软件替代过去付费使用的 Photoshop 和 Premiere。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lucumr.pocoo.org/2026/12/27/endings-and-beginnings/">Endings and Beginnings | Armin Ronacher &#x27;s Thoughts and Writings</a></li>

</ul>
</details>

**标签**: `#agentic engineering`, `#open source`, `#AI industry`, `#software engineering`, `#community`

---

<a id="item-tech-news-5"></a>
### [SK 海力士提前量产 HBM4E，八层 32GB 版本先行](https://www.bloomberg.com/news/articles/2026-12-27/sk-hynix-starts-mass-output-of-hbm4e-early-amid-samsung-rivalry) ⭐️ 7.0/10

SK 海力士于 12 月 27 日宣布完成下一代 AI 用 DRAM HBM4E 的开发，并比原计划提前启动量产，最先投产八层 32 GB 版本，由 8 颗 32 Gb DRAM 裸片垂直堆叠。该产品采用第六代 10 纳米级 DRAM 工艺、12 纳米基底芯片和 Advanced MR-MUF 封装，每引脚速度超过 16 Gbps，能效较上一代 HBM4 提升逾 20%。公司已于 2026 年 6 月开始 12 层 48 GB 版本送样；彭博称，此次提前量产正值 SK 海力士与三星电子的竞争加剧。

telegram · zaihuapd · 12月27日 06:06

**「背景」** HBM 通过垂直堆叠多颗 DRAM 裸片来提高带宽和容量，堆叠层数与单颗裸片密度共同决定单堆栈容量。SK 海力士称，提前量产基于 32 Gb DRAM 的八层 32 GB HBM4E 是为了主动应对客户需求变化；此前该公司从 2026 年 6 月的 12 层 48 GB 版本送样推进到此次量产。

**「影响」** 此次提前量产使 AI 加速器厂商可先获得八层 32 GB 的 HBM4E 量产供货，而需要 12 层 48 GB 单堆栈的客户只能等待该版本后续放量。作为对比，三星在 2026 年 3 月的 GTC 上展示了 HBM4E，并强调与英伟达的合作；其 2026 年 2 月公布的计划是 HBM4E 在 2026 年下半年开始送样。

<details><summary>参考链接</summary>
<ul>
<li>SK hynix Completes Development and Begins Mass Production of ‘HBM4E’ | SK hynix Newsroom</li>
<li>SK hynix (SKHY) Starts HBM4E Production With the 32GB Stack Before the 48GB One</li>
<li><a href="https://news.samsung.com/global/samsung-unveils-hbm4e-showcasing-comprehensive-ai-solutions-nvidia-partnership-and-vision-at-nvidia-gtc-2026">Samsung Unveils HBM4E, Showcasing Comprehensive AI Solutions ...</a></li>
<li><a href="https://news.samsung.com/global/samsung-ships-industry-first-commercial-hbm4-with-ultimate-performance-for-ai-computing">Samsung Ships Industry-First Commercial HBM4 With Ultimate ...</a></li>

</ul>
</details>

**标签**: `#HBM4E`, `#SK Hynix`, `#AI memory`, `#semiconductor manufacturing`, `#Samsung competition`

---

<a id="item-tech-news-6"></a>
### [OpenAI 称其 AI 证明 BSD 猜想更强形式](https://the-decoder.com/openai-says-its-ai-has-now-solved-the-stronger-version-of-a-millennium-prize-problem/) ⭐️ 7.0/10

OpenAI 声称，其内部 AI 已证明伯奇和斯温纳顿-戴尔（BSD）猜想的更强形式；该猜想是七大千禧年大奖难题之一。相关证明已发布在 GitHub 上，距该公司 12 月 19 日提出较弱形式的证明仅 6 天。OpenAI 称，模型在过程中提出两个新数学理论，其中一个需要 4 篇配套长文展开；但这些证明仍需独立审查和验证，目前不能视为已经确立的结果。

telegram · zaihuapd · 12月27日 13:53

**「背景」** BSD 猜想是七大千禧年大奖难题之一，涉及椭圆曲线的有理点群秩与其 L 函数在 s=1 附近行为之间的关系。OpenAI 本月已在该公司的 GitHub 数学仓库发布针对 Schanuel 猜想等问题的预印本，这次的 BSD 主张也延续了同一模式，且同样尚待外部审查。

**「影响」** 该主张目前以 8 份手稿的形式放在 OpenAI 的数学仓库中，外部数学家尚未确认；在独立审查完成前，依赖 BSD 的研究应将其视为未验证声明，而不是可直接引用的已证定理。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/openai/math/tree/main/preprints/Schanuels-conjecture-December-11-2026">Schanuels-conjecture-December-11-2026 - GitHub</a></li>
<li><a href="https://www.slate.co.il/en/news/2026-12-27-openai-says-its-ai-proved-the-full-bsd-conjecture">OpenAI says its AI proved the full BSD conjecture - slate.co.il</a></li>

</ul>
</details>

**标签**: `#AI for mathematics`, `#BSD conjecture`, `#OpenAI`, `#proof verification`, `#research claims`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [为什么管理者仍应雇用人类工程师](https://seangoedecke.com/managers-heres-why-you-should-still-hire-human-engineers/) ⭐️ 5.0/10

rss · Sean Goedecke · 12月27日 00:00

**「背景」** 面对 LLM 编码代理，管理者难免会问：是否该用“软件工厂”取代昂贵的人类工程师？作者从工程师视角认为，至少目前还不行，而管理者看到的往往只是演示，并非真实生产系统。

**「方案」** 作者的核心判断是，LLM 会放大专家能力：同一模型在资深工程师手中与在非技术用户手中表现迥异。模型也不擅长提出新想法，常把明显或糟糕的点子当宝贝并抗拒纠正；其怪异行为目前靠人类不断纠偏才未酿成问题，一旦移出人类，这些问题可能持续并放大。演示与生产工程的关键差别在于：演示没有持久数据、客户、监管合规和长期维护需求，错误容易修复；而真实产品要面对冲突需求、紧急故障与多年演进。作者承认无人知道“氛围编程”产品能否像 Chrome 或 JIRA 那样长期存活，重写并迁移数据的方案也未必可行，而人类团队已被证明能维护数十年盈利产品。他坦言不少论证只能“相信我”，因为自己每天都在把编码代理拉回正轨；但最“AI 化”的实验室在提前数月使用模型、部署大规模代理集群的同时，仍在大举招聘工程师。编辑补充提到，评论者认为上下文与反驳能力仍是护城河，AI 或许会减少所需工程师数量但作者未对此表态。

**「启示」** 作者认为当前仍是“半人马时代”：人机配对远胜于任一方单独工作，管理者应按此招聘，并保留能承担责任的人类岗位。

**标签**: `#LLM coding agents`, `#software engineering`, `#engineering management`, `#AI limitations`, `#maintainability`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [前 11 个月工业企业利润同比增长 14.8%，电子设备利润翻倍](https://www.peopleapp.com/column/30053859878-500007847075) ⭐️ 8.0/10

国家统计局 12 月 27 日公布，2026 年前 11 个月中国工业企业利润同比增长 14.8%，总额达 7.45 万亿元人民币；其中，电子设备制造商的利润同比增长 103.1%。统计局把利润增长归因于人工智能相关设备的持续需求，并称 11 月当月工业企业利润同比增长 4.9%。

telegram · zaihuapd · 12月27日 04:27

**「背景」** 此前电子行业已是工业利润增长的主要拉动力量：国家统计局数据显示，1—7 月电子行业利润同比增长 1.1 倍；其中的集成电路行业利润增长 18.5 倍，对电子行业利润增长的贡献率超过八成。

**「影响」** 这轮工业利润增长集中在与 AI 硬件相关的电子制造商；据媒体报道，同期汽车行业利润下降 28.5%，表明制造业各行业受影响程度并不均衡。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://juejin.cn/post/7678969473363935258">每天60秒读懂世界｜ 2026 年 8 月 28日@TOC 每天60秒读懂世界｜ 2026 ...</a></li>
<li><a href="https://thetechnews.com/story/china-industrial-profits-rise-14-8-ai-electronics-boom-2026">China&#x27;s Industrial Profits Climb 14.8% as AI Hardware Makers ...</a></li>

</ul>
</details>

**标签**: `#China economy`, `#industrial profits`, `#electronics manufacturing`, `#AI demand`, `#National Bureau of Statistics`

---
{% endraw %}
