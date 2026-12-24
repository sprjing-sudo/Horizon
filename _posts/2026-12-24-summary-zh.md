---
layout: default
title: "Horizon Summary: 2026-12-24 (ZH)"
date: 2026-12-24
lang: zh
---

{% raw %}
> 从 30 条内容中筛选出 6 条重要资讯。

---

**科技新闻**
1. [上游 anacron 2.3-46 至 2.3-53 被曝存在后门](#item-tech-news-1) ⭐️ 8.0/10
2. [Thelio Astra 上的 Arm Hackintosh 获得 AMD RDNA3 自定义 Metal 驱动](#item-tech-news-2) ⭐️ 8.0/10
3. [荷兰法院下令 Meta 停售智能眼镜](#item-tech-news-3) ⭐️ 7.0/10
4. [黄仁勋称英伟达将成前沿 AI 模型公司](#item-tech-news-4) ⭐️ 7.0/10
5. [腾讯混元开源 Hy4.1 flash，强化办公与电脑操作](#item-tech-news-5) ⭐️ 7.0/10

**财经新闻**
1. [路透社：追觅搁置香港上市计划，转向京东寻求纾困](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [上游 anacron 2.3-46 至 2.3-53 被曝存在后门](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

上游 anacron 的 2.3-46 至 2.3-53 版本被指包含后门；Debian testing/sid、Ubuntu 26.10 和 Kali Linux 的打包版本受到影响。Debian stable 不在范围内，trixie 仅提供 2.3-43。社区已给出检测线索，包括检查 anacron 在 /tmp 中留下的邮件文件。

hackernews · amlweems · 12月24日 19:48 · [社区讨论](https://news.ycombinator.com/item?id=51041924)

**「背景」** anacron 是 Linux 上常见的周期性任务调度器，用于在系统并非持续开机时补跑每日、每周等任务，通常由各发行版作为系统组件打包。此次事件的关键在于受影响的上游版本区间与 Debian stable 所带版本不同，因此并非所有基于 Debian 的系统都处于同一暴露状态。

**「影响」** 据 ForeThreat 转述 Google Security 的报告，该后门会以 root 权限执行文件；报道建议运行 Debian testing、Kali Linux 或 Ubuntu 26.10 的用户检查 anacron 版本，若受影响就移除该软件包。报道并称，截至 12 月 24 日，Kali rolling 和 Ubuntu 26.10 尚无已修复版本。

**「社区讨论」** 有评论者质疑，为何要对一个老旧稳定包合入如此大的改动，并认为这没有实际价值、审查可能流于形式——这是社区观点而非已证实事实。另一位评论者报告，按 4096 字节查找 /tmp 文件会漏掉已运行的样本，因为 anacron 会追加邮件头使文件约为 4300 字节，并给出按特定 Message-ID 字符串搜索 /tmp/anacron-\* 的检测命令；他还指出 Ubuntu 26.10 桌面版、27.04 每日构建和 Debian testing live 镜像默认安装 anacron。

<details><summary>参考链接</summary>
<ul>
<li>Google Security have reported on a backdoor in the anacron package in Debian, which would execute a file as root.</li>
<li>Google Security finds a backdoor in Debian&#x27;s anacron package, versions 2.3-46 to 2.3-53 | ForeThreat</li>
<li>CVE-2026-159651: Anacron local root code execution via backdoor in job scheduler</li>

</ul>
</details>

**标签**: `#security`, `#supply-chain`, `#Linux`, `#open-source`, `#anacron`

---

<a id="item-tech-news-2"></a>
### [Thelio Astra 上的 Arm Hackintosh 获得 AMD RDNA3 自定义 Metal 驱动](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 8.0/10

Jeff Geerling 记录了一台基于 Thelio Astra 的 Arm Hackintosh，并为其编写了面向 AMD RDNA3 显卡的自定义 Metal 驱动。该方案的目标是在非 Apple 的 Arm 硬件上运行 macOS 并驱动独立 AMD GPU；从现有信息看，这属于个人工程实验，而非官方支持的产品。驱动与系统组合的兼容性、稳定性和性能尚未经过独立验证。

hackernews · trollied · 12月24日 15:42 · [社区讨论](https://news.ycombinator.com/item?id=51039008)

**「背景」** Hackintosh 指在非 Apple 硬件上运行 macOS；过去这类方案主要基于 Intel x86，随着 Apple 转向自研 Arm 芯片，社区开始转向适配 Arm 启动环境。公开报道显示，在非 Apple Arm 硬件上运行 macOS 需依赖 Pectin、Project Malum 等开源项目，而 AMD 独立显卡还需要单独实现 Metal 驱动。

**「影响」** 对希望在非 Apple Arm 工作站上使用 AMD RDNA3 显卡运行 macOS 的用户，这项工作展示了一条可实验的技术路径；但它依赖个人编写的驱动，缺乏官方支持，实际使用前应把兼容性和稳定性视为未验证条件。

**「社区讨论」** steelbrain 指出 Metal 未向 GPU 驱动作者提供公开规范，并建议用其 metal2vulkan 一致性测试套件测试该驱动；matthewfcarlson、orthogonal\_cube 等则讨论 Intel 支持退场后 Hackintosh 的延续性，认为此类 Arm 方案可能比过去更昂贵。

<details><summary>参考链接</summary>
<ul>
<li>126 cores and AMD RDNA3 Metal driver push Arm Hackintosh past M4 Pro | LavX News</li>
<li>Arm Hackintosh boots macOS 27 on 128-core Ampere CPU with AMD Metal driver | MLQ.ai</li>

</ul>
</details>

**标签**: `#Hackintosh`, `#Arm macOS`, `#Metal`, `#AMD RDNA3`, `#GPU drivers`

---

<a id="item-tech-news-3"></a>
### [荷兰法院下令 Meta 停售智能眼镜](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 7.0/10

荷兰法院已下令 Meta 停止在荷兰销售其智能眼镜，争议焦点是带摄像头的可穿戴设备对旁观者隐私的影响。现有材料未涵盖该命令的执行期限或 Meta 的回应。

hackernews · jacquesm · 12月24日 11:23 · [社区讨论](https://news.ycombinator.com/item?id=51036098)

**「背景」** 智能眼镜将摄像头嵌入眼镜外形，使佩戴者能在日常互动中拍摄，监管争议集中在旁人能否察觉拍摄以及此类设备应否受限。据报道，荷兰法院在 12 月 24 日的裁决中认为，Meta 眼镜可导致“大规模、结构性”的隐私侵害，并命令立即停售。

**「影响」** 裁决还限制 Meta 处理或使用个人录像，使该公司同时面临销售与数据处理两方面的合规要求。若裁决维持，荷兰消费者将无法通过正常渠道购买这款眼镜，已售设备的录像处理也会受到约束。

**「社区讨论」** 评论区有人质疑，若隐蔽拍摄是禁令理由，商店监控和放在口袋里的手机拍摄是否也应受同等限制；也有评论者称，荷兰刑法第 139a–b、441b 条本就禁止秘密拍摄他人，关键在于执法。还有评论者指出，诉讼对象也包括雷朋所有者 Luxottica，认为品牌责任在讨论中被低估。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.aljazeera.com/news/2026/12/24/dutch-court-orders-meta-to-halt-sales-of-smart-glasses-over-privacy-fears">Dutch court orders Meta to halt sales of smart glasses ... | Al Jazeera</a></li>
<li><a href="https://cyprus-mail.com/2026/12/24/dutch-court-orders-meta-to-halt-sales-of-smart-glasses-in-the-netherlands">Dutch court orders Meta to halt sales of smart glasses ... | Cyprus Mail</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/24/netherlands-dutch-court-bans-meta-smart-glasses-sales-privacy-concerns">Dutch court bans sale of Meta smart glasses over... | The Guardian</a></li>
<li>Dutch court bans sale of Meta smart glasses over personal privacy concerns | Meta | The Guardian</li>
<li>Sale of Meta smart glasses banned in Netherlands</li>
<li>Dutch court bans sales of Meta glasses in the Netherlands over privacy concerns</li>

</ul>
</details>

**标签**: `#privacy`, `#wearables`, `#regulation`, `#Meta`, `#Netherlands`

---

<a id="item-tech-news-4"></a>
### [黄仁勋称英伟达将成前沿 AI 模型公司](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) ⭐️ 7.0/10

英伟达 CEO 黄仁勋表示，英伟达现在将成为一家前沿 AI 模型公司；相关报道还提到，公司正在探索硬件即服务和机器人推理。黄仁勋还称，对于存在最终用途疑问的芯片，“我们本质上将不再出售产品，而是出租产品”，并将在整个供应链保留技术所有权。报道未提供模型名称、发布时间、训练规模或性能指标，因此这目前是一项战略表态，而非已交付产品。

hackernews · theanonymousone · 12月24日 11:33 · [社区讨论](https://news.ycombinator.com/item?id=51036170)

**「背景」** 英伟达的 AI 业务此前主要依赖向实验室、云厂商和企业出售 GPU；据《卫报》报道，美国出口管制生效后，许多尖端 AI 芯片订单未能完成，二手市场出现积压。芯片最终用途审查趋严，正是黄仁勋提出对部分芯片保留供应链所有权、改售为租的背景之一。

**「影响」** 若该模式按黄仁勋所述落地，存在最终用途疑问的客户将无法买断芯片，而需接受租用安排，英伟达则保留整个供应链中的技术所有权；具体适用范围、合同条款和时间表尚未披露。

**「社区讨论」** 评论者 rawsyn 认为，英伟达直接做前沿模型会与 OpenAI、Anthropic 形成竞争，但也会与自己的客户竞争，并可能促使这些客户自研 GPU/ASIC；amluto 则指出，工厂机器人等场景因延迟、安全和断网连续性要求，更可能需要在本地运行推理。blueblisters 认为最大障碍是人才，因为能训练前沿模型的人集中在已有实验室，且不少研究者受 AI 安全/对齐理念驱动。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theguardian.com/technology/2026/dec/23/cancelled-nvidia-orders-spark-glut-in-secondhand-ai-chip-market">Cancelled Nvidia orders spark glut in secondhand AI ... | The Guardian</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#AI industry`, `#frontier models`, `#hardware-as-a-service`, `#robotics`

---

<a id="item-tech-news-5"></a>
### [腾讯混元开源 Hy4.1 flash，强化办公与电脑操作](https://mp.weixin.qq.com/s?src=11&amp;amp;timestamp=1798096080&amp;amp;ver=7167&amp;amp;signature=MaeB1Lm*NsHIONrjx0odosrgFnXSCctkWTL68FPNWgX2w*ZB6aSSiBAEoshe8fzK-BGJpYN90u2r3bWixE25RqcUQiHplk2peY3hsnK6*pIZ7USzto7ei6sFSIaDIsH4&amp;amp;new=1&amp;amp;poc_token=HN3ELGujhgsgIcDa4snq06FfJnSwH8w_cgv5Ho_c) ⭐️ 7.0/10

12 月 24 日，腾讯混元发布并开源 Hy4.1 flash，面向日常办公、前端开发和电脑操作场景，定价与 Hy4 flash 持平。该模型总参数 2200 亿、每 token 激活 120 亿，支持图文输入和 100 万 token 上下文。腾讯称其在 OSWorld 2.1 上的任务成功率为 74.9%，较 Hy4 flash 提升 6.8 个百分点；这一成绩目前是厂商自报数据。旗舰 Hy4 也同步更新，官方称减少了过度思考、消耗更少 token，价格不变。

telegram · zaihuapd · 12月24日 07:34

**「背景」** 腾讯混元此前的 Hy4 flash 已采用 2200 亿总参数（含 640 亿 Engram 参数）、每 token 激活 120 亿的配置，并支持图文输入和 100 万 token 上下文。Hy4.1 flash 延续了相同的参数规模、图文输入和 100 万 token 上下文规格，定位仍是该系列中主打性价比的 flash 版本。

**「影响」** OSWorld 2.1 是同一基准的修复版本，目前包含 106 项真实 Ubuntu 桌面长流程任务。对计划采用电脑操作智能体的团队，74.9% 的厂商自报成绩可作为初步选型参考，但在部署前仍需用自有办公软件和流程复测，不能直接等同于生产环境成功率。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/Tencent-Hunyuan/Hy4.1-flash">GitHub - Tencent-Hunyuan/Hy4.1-flash</a></li>
<li><a href="https://huggingface.co/tencent/Hy4-flash">tencent/Hy4-flash · Hugging Face</a></li>
<li><a href="https://github.com/Tencent-Hunyuan/Hy4-flash">GitHub - Tencent-Hunyuan/Hy4-flash</a></li>
<li><a href="https://www.kaggle.com/benchmarks/kaggle/osworld-2-1">OSWorld 2 . 1 Leaderboard | Kaggle</a></li>
<li><a href="https://themodelgap.com/benchmarks/osworld-2-0">OSWorld 2 .0 scores &amp; leaderboard · The Model Gap</a></li>

</ul>
</details>

**标签**: `#open-source models`, `#large language models`, `#Tencent Hunyuan`, `#computer-use agents`, `#multimodal AI`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [路透社：追觅搁置香港上市计划，转向京东寻求纾困](https://www.reuters.com/business/retail-consumer/how-chinas-dreame-went-2-billion-state-pledges-bailout-2026-12-24) ⭐️ 7.0/10

路透社援引约 20 名知情人士报道，追觅已搁置原计划在 2027 年赴香港上市的安排（此前一轮估值约 700 亿元人民币），并转向京东寻求支持。报道称，追觅过度依赖地方国资，旗下 Sky Factory 关联的 29 只基金中有 23 只获地方政府参投，累计承诺出资 142 亿元。

telegram · zaihuapd · 12月24日 10:17

**「背景」** 报道称，这些政府参投基金共投向 80 余家初创企业，有前员工将政府资金称为“替代性收入来源”；今年 6 月地方基金审批收紧后，追觅的外部资金供给受阻，并遭追债，随后陆续关停卫星、造车与航空业务。据其内部软件显示，员工在四个月内从约 2.3 万人减至约 1.3 万人，减少约 1 万人。

**标签**: `#Dreame`, `#local-government-funding`, `#IPO`, `#layoffs`, `#JD.com`

---
{% endraw %}
