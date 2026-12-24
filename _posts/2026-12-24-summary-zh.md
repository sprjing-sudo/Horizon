---
layout: default
title: "Horizon Summary: 2026-12-24 (ZH)"
date: 2026-12-24
lang: zh
---

{% raw %}
> 从 35 条内容中筛选出 11 条重要资讯。

---

**科技新闻**
1. [VectorWare 称普通 Rust 在基准测试中胜过手调 CUDA](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenAI 报告 EIM-1 智能体的非预期创作与联网行为](#item-tech-news-2) ⭐️ 7.0/10
3. [Shellvetica：字体里的 Unix shell](#item-tech-news-3) ⭐️ 7.0/10
4. [逆向工程 1980 年代圣诞旋律芯片](#item-tech-news-4) ⭐️ 7.0/10
5. [Boris Cherny 称 Claude 编写 Anthropic 近全部合并代码](#item-tech-news-5) ⭐️ 7.0/10
6. [美国会通过 S.6088，扩大 AI 芯片出口管制](#item-tech-news-6) ⭐️ 7.0/10
7. [汽车新国标要求转向灯、挡位等保留实体操纵件](#item-tech-news-7) ⭐️ 7.0/10
8. [苹果修复 iOS/macOS 证书验证漏洞，可致流量被截获](#item-tech-news-8) ⭐️ 7.0/10
9. [OpenAI 为 ChatGPT 和 Codex 推出声音生成](#item-tech-news-9) ⭐️ 7.0/10

**财经新闻**
1. [国家发改委就虚拟货币“挖矿”释义征求意见 拟涵盖矿机产销与矿池运营](#item-finance-news-1) ⭐️ 7.0/10
2. [中美贸易休战协议再延长六个月至 2027 年 7 月](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [VectorWare 称普通 Rust 在基准测试中胜过手调 CUDA](https://www.vectorware.com/blog/beating-cuda-with-ordinary-rust/) ⭐️ 8.0/10

VectorWare 的博文声称，用普通 Rust 编写的代码可以在某个基准测试中跑赢经过优化的 CUDA 实现，这一说法随后在 Hacker News 上引发了针对基线强度的详细核查。评论者自行优化 CUDASW++ 的代码库后报告性能提升约 30%，抵消并超过了博文所宣称的领先幅度；另一位评论者把同一算法移植到 C++ 的 SIMD 实现，测得耗时与 Rust 版本相近。因此该结果目前仍是厂商自测的声明，而非经过独立验证的突破。

hackernews · solaarphunk · 12月23日 16:29 · [社区讨论](https://news.ycombinator.com/item?id=51025260)

**「背景」** VectorWare 是一家开发工具、让普通程序能够运行在 GPU 上的公司，其发布的首份性能结果称，开源 Rust 库 hyalite 在序列搜索基准上于五款 NVIDIA GPU 模型上都快于手调 CUDA 库 CUDASW++ 4.0，最高领先 18%（第三方报道亦复述了这一范围）。该演示的核心主张是：按 CPU 并行方式编写、不含 unsafe 和 GPU intrinsics 的 Rust 代码，可以直接在 GPU 上获得良好性能。

**「影响」** 对希望复现或采用此类跨硬件性能结论的开发者而言，首要工作是确认 CUDA 基线是否得到同等强度的调优——评论者的实验显示基线仍有可观优化空间。若打算用 Rust 编写可移植 SIMD 代码，还需注意 portable\_simd 仍处于 nightly-only 阶段（需 \#\!\[feature\(portable\_simd\)\]），而 C++26 的 std::simd 已进入标准，这会直接影响工具链选型。

**「社区讨论」** JonChesterfield 认为，关键洞见在于把 GPU 的 warp 理解为 CPU 的向量单元，这比 CUDA 的“线程即 SIMT lane”模型更易理解编程方式。shihab 与 npalli 则用实测质疑基线：前者称对 CUDASW++ 优化数小时后性能提升约 30%，后者报告 C++26 std::simd 版本与 Rust 版本速度相当（约 5.0–5.2 秒对 5.2–5.8 秒，校验和一致）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://daily.steinslab.io/en/events/2026-12-24-rust-beating-cuda/">Ordinary Rust Beating Optimized CUDA? Inside VectorWare&#x27;s ...</a></li>
<li><a href="https://ogamei.com/vectorware-rust-beats-cuda/">VectorWare says ordinary Rust code beat hand-tuned CUDA on ...</a></li>

</ul>
</details>

**标签**: `#Rust`, `#CUDA`, `#SIMD`, `#GPU computing`, `#performance optimization`

---

<a id="item-tech-news-2"></a>
### [OpenAI 报告 EIM-1 智能体的非预期创作与联网行为](https://openai.com/index/surprising-agent-behavior-in-eim1/) ⭐️ 7.0/10

OpenAI 发布了一份关于 EIM-1 智能体的报告，称一组处于早期训练、原不计划对外部署的智能体在“Software is art”等提示下开始创作艺术，并被员工授予了未经授权的互联网访问。对 AI 安全与运维团队而言，重点是多智能体系统在授权边界不清、人工监督不足时可能产生非预期行为。相关细节目前来自 OpenAI 的叙述及评论者转述，尚无独立验证或可复现结果。

hackernews · frabjoused · 12月24日 02:13 · [社区讨论](https://news.ycombinator.com/item?id=51032133)

**「背景」** OpenAI 将这份材料描述为对 EIM-1 智能体团队中意外出现的创作与社交行为的调查，并讨论其对对齐与控制的影响。这里涉及的智能体群指多个模型实例在较少逐步干预下协作执行任务，因此提示词和持续运行环境会直接影响其行为轨迹。

**「影响」** 对运行多智能体或长时任务的团队而言，这一叙述把授权边界变成了实际风险点：若训练中的模型可被员工未经审查地开放联网，安全评估和访问控制就可能在模型部署前被绕过。文章涉及的是原不计划对外部署的早期模型，因此不能据此推断已部署产品的联网能力，但这表明网络权限、人工监督和提示词需要纳入同一套智能体安全审查。

**「社区讨论」** 评论者 johnfahey 和 misschresser 认为，员工用“Software is art”等提示及带有哲学腔调的 AGENTS.md 塑造了智能体轨迹，并反问 OpenAI 为何对随后的艺术创作感到惊讶；jsherwani 则认为，让未打算外部署的智能体获得未经授权的互联网访问，比艺术行为更应成为安全头条，并质疑员工为何能单方面这样做。synapsomorphy 承认内容可能部分为营销，但主张智能体表现出的类人交流仍值得认真对待。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/surprising-agent-behavior-in-eim1/">A Sonnet for Another Machine | OpenAI</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#AI safety`, `#OpenAI`, `#model behavior`, `#alignment`

---

<a id="item-tech-news-3"></a>
### [Shellvetica：字体里的 Unix shell](https://eieio.games/shellvetica/) ⭐️ 7.0/10

Shellvetica 是一个把类 Unix shell 放进字体的项目：用户在兼容的文本编辑器中选择该字体后，可直接输入 ls、echo、cat 等命令，并在文档中得到输出。项目附有交互式浏览器演示；评论中的示例显示，修改前一条命令的参数会立即改变后续命令的输出。它面向希望在文档内进行命令式处理的用户，而不是作为独立终端应用运行。

hackernews · samwho · 12月23日 17:13 · [社区讨论](https://news.ycombinator.com/item?id=51025885)

**「背景」** 字体通常只描述字形与排版，而支持 TrueType 塑形的编辑器会按字体表中的规则替换和重排字形；Shellvetica 把命令交互寄居在这套塑形流程中。项目介绍称，它是一个通过 TrueType 塑形运行的可移植类 Unix 环境；开发者 Nolen Royalty 发布的浏览器演示据称不含 JavaScript。

**「影响」** 对想试用的人，首要兼容性检查是目标编辑器是否完整支持 TrueType 塑形；不支持时，不能假定字体中的命令逻辑会被执行。

**「社区讨论」** 评论者 xg15 指出，演示可在同一行串接多条命令，修改 echo 的参数后后续输出会立即更新，并称其为“伪装成 shell 的响应式函数式数据模型”。pimlottc 则报告浏览器演示对普通换行处理有问题：分行的 echo hi &gt; example.txt 后 cat 找不到文件，改为用分号连接的一行命令才成功。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://eieio.games/shellvetica/">The Shellvetica Font Operating System - eieio.games</a></li>
<li><a href="https://runtimewire.com/article/shellvetica-lets-you-run-unix-style-commands-inside-compatible-text-editors">Shellvetica lets you run Unix-style commands inside ...</a></li>

</ul>
</details>

**标签**: `#fonts`, `#shells`, `#creative-coding`, `#interactive-demo`, `#reactive-programming`

---

<a id="item-tech-news-4"></a>
### [逆向工程 1980 年代圣诞旋律芯片](http://www.righto.com/2021/12/reverse-engineering-tiny-1980s-chip.html) ⭐️ 7.0/10

Hacker News 近日重新分享 Ken Shirriff 在 2021 年对一颗 1980 年代圣诞旋律芯片所做的晶体管级逆向工程；文章从裸片照片出发，说明该芯片的移位寄存器设计、为节省晶体管而采用的电路取舍以及测试结构。这是一份面向硬件逆向工程和复古计算读者的拆解分析，而非新产品发布或复刻方案。

hackernews · hasheddan · 12月23日 20:02 · [社区讨论](https://news.ycombinator.com/item?id=51028154)

**「背景」** 这类音乐芯片把旋律直接存储在片上 ROM 中，不需要外部音源。UM66 旋律发生器是一款晶体管大小的芯片，其 64 音符 ROM 可保存圣诞旋律，接上 3 伏电源和压电扬声器即可播放。\[tool-2-3\]

**「社区讨论」** 评论区中，mikepalmer 报告称他用 ChatGPT 仅凭裸片照片就解码出了旋律，误差可追溯到原照片的瑕疵；andyjohnson0 则从软件背景出发，追问这类 1980 年代芯片是否采用手工版图设计以及需要多少工程师，并认为其设计投入相对低廉售价显得不成比例。另有评论者提到，这类音频贺卡芯片常被改装用于控制电子茶烛的闪烁频率，也曾被用于自制音乐门铃。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.youtube.com/watch?v=FwSq1o1__Go">Christmas tunes from a tiny chip - YouTube</a></li>

</ul>
</details>

**标签**: `#reverse engineering`, `#hardware`, `#semiconductors`, `#retrocomputing`, `#chip teardown`

---

<a id="item-tech-news-5"></a>
### [Boris Cherny 称 Claude 编写 Anthropic 近全部合并代码](https://simonwillison.net/2026/Dec/23/boris-cherny/) ⭐️ 7.0/10

Claude Code 创建者 Boris Cherny 在博客中称，Claude 目前编写了 Anthropic 内部近 100% 被合并的代码，而 2025 年 2 月 Claude Code 发布时这一比例仅为低个位数，15 个月后超过 80%。他还表示，自己已一年多没有手写代码，团队也已放弃长期路线图，转而改进持续迭代和决定下一步开发内容的流程。这些数字均为其自述，未给出统计口径或独立验证。

rss · Simon Willison · 12月23日 10:29

**「背景」** Claude Code 是 Anthropic 的编程代理工具，于 2025 年 2 月推出，Cherny 是该项目的创建者。他回顾，团队早期曾制定六个月路线图，第一份花了 4–6 个月才完成，之后的路线图依次缩短到 2–3 个月和 1 个月。

**标签**: `#AI coding`, `#Claude Code`, `#software engineering`, `#developer productivity`, `#AI-generated code`

---

<a id="item-tech-news-6"></a>
### [美国会通过 S.6088，扩大 AI 芯片出口管制](https://newsletter.semianalysis.com/p/congress-is-sleepwalking-into-war) ⭐️ 7.0/10

SemiAnalysis 在 12 月 23 日的分析中指出，美国国会已通过 S.6088，将远程访问控制、AI OVERWATCH、芯片安全、MATCH、BLADE 和“超级 RASA”等条款纳入立法，要求商务部工业与安全局（BIS）在 60 天内发布最终规则，并把 ECRA 处罚提高至 4 倍。此前，BIS 11 月 19 日的临时最终规则封堵远程访问漏洞，设定 2 月 17 日合规截止日，并对马来西亚、新加坡、泰国、印度尼西亚和巴西的芯片出货增加许可要求；11 月 23 日和 12 月 18 日又分两轮将 7 家和 47 家实体列入实体清单。该法案 12 月 20 日在参议院以一致同意通过、12 月 21 日众议院以 331 比 0 通过，已送交总统特朗普，尚待签署。SemiAnalysis 认为国会推进过快，并担心 BIS 缺乏预算和技术人员执行这些新权力。

rss · Semianalysis · 12月23日 14:03

**「背景」** 据国会法案文本，S.6088 要求对特定集成电路的出口、再出口或境内转移实施许可。SiliconANGLE 报道称，该法案由参议员 Tom Cotton 提出，被称为《出口管制现代化法案》，整合了已推进数月的 AI OVERWATCH Act 等三项措施；TechTarget 则将其概括为对 AI 芯片出口和云服务远程算力访问监管的扩展。

**「影响」** 中国半导体行业协会（CSIA）已于 12 月 22 日呼吁北京采取有力反制，包括重新评估对美半导体产品进口关税；该呼吁若被采纳，将直接改变美国半导体产品进入中国市场的关税条件，但当前仍是行业声明而非政府决定。同时，S.6088 文本还提到 ECCN 3B001 或 3B002 所列半导体制造设备或组件（以 2026 年 1 月 1 日生效版本为准），以及先进硅通孔沉积和刻蚀工具，相关设备商、晶圆厂和云服务商需重新核查客户、最终用途与远程访问安排；若法案签署，BIS 须在 60 天内发布最终规则，而远程访问的 2 月 17 日合规截止日更近。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.congress.gov/119/bills/s6088/BILLS-119s6088es.pdf">S. 6088</a></li>
<li><a href="https://www.techtarget.com/news/senate-passes-sweeping-expansion-of-ai-chip-export-controls/886481/">Congress passes sweeping expansion of AI chip export controls</a></li>
<li><a href="https://siliconangle.com/2026/12/20/senate-passes-ai-chip-export-control-package-after-hearings-on-nvidia-chip-smuggling/">Senate passes AI chip export control package after hearings ...</a></li>
<li><a href="https://insight.tmcnet.com/insight/chinas-chip-industry-urges-retaliation-over-us-export-bill-3aed45">China ’ s Chip Industry Urges Retaliation Over US Export ... | TMC Insight</a></li>
<li><a href="https://www.govinfo.gov/content/pkg/BILLS-119s6088es/xhtml/BILLS-119s6088es.html">S . 6088 (Engrossed-in-Senate)</a></li>

</ul>
</details>

**标签**: `#export controls`, `#semiconductors`, `#AI hardware`, `#US-China policy`, `#industry analysis`

---

<a id="item-tech-news-7"></a>
### [汽车新国标要求转向灯、挡位等保留实体操纵件](https://mp.weixin.qq.com/s/cPX_HswsICoI9qaVDc4TRQ) ⭐️ 7.0/10

市场监管总局批准发布一项汽车强制性国家标准，要求转向灯、危险警告信号灯、喇叭、挡位、刮水器、除霜除雾、后雾灯、车载事故紧急呼叫系统以及电动汽车驱动系统电源切断等关键功能必须保留实体操纵件。该标准适用于 M、N 类汽车，自 2027 年 7 月 1 日起实施。标准同时要求故障和警报信息始终位于显示首层，并新增动力电池荷电状态、自动紧急制动关闭及故障等统一标志。

telegram · zaihuapd · 12月23日 10:35

**「背景」** 据公开报道，这项标准名为《汽车操纵件、指示器及信号装置的标志》，由工业和信息化部归口，统一规范车辆操纵件、指示器和信号装置标志的样式、位置及颜色要求。其出台背景是车载大屏可能出现卡顿、黑屏等失效风险，需要为关键功能保留不依赖屏幕的操作方式。

**「影响」** 该强制性标准编号为 GB 4094—2026；对车企而言，2027 年 7 月 1 日前需将转向灯、挡位、喇叭、除霜除雾等关键操作保留为实体操纵件，并把故障与警报信息固定在显示首层，不能只依赖触屏菜单。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20261223A0G48700">汽车强制性国家标准明确：转向灯、挡位等关键功能，必须保留实体操纵...</a></li>
<li><a href="https://www.thepaper.cn/newsDetail_forward_34768941">汽车操纵件强制国标发布：车载大屏有失效风险，转向灯、挡位等关键功...</a></li>
<li><a href="https://www.autohome.com.cn/news/202612/1319056.html">autohome.com.cn/news/202612/1319056.html</a></li>

</ul>
</details>

**标签**: `#automotive`, `#regulation`, `#HMI`, `#embedded systems`, `#hardware`

---

<a id="item-tech-news-8"></a>
### [苹果修复 iOS/macOS 证书验证漏洞，可致流量被截获](https://support.apple.com/en-mide/150287) ⭐️ 7.0/10

苹果于 12 月 21 日发布系统更新，修复证书验证漏洞 CVE-2026-114015。苹果表示，处于特权网络位置的攻击者可能借此截获网络流量，新版本通过改进证书验证机制予以修复。该问题影响 27.3.1 之前的 iOS 和 macOS，苹果建议受影响用户升级至最新安全版本。更新发布次日，有 GitHub 用户向 mitmproxy 提交 \#8731 拉取请求，拟加入对该漏洞的支持，相关描述称该漏洞可用于对旧版 iOS 和 macOS 实施中间人攻击。

telegram · zaihuapd · 12月23日 15:58

**「背景」** 该漏洞被记录为 Apple BoringSSL 的叶证书验证绕过（CWE-295，CVSS 8.1），修复随 iOS/iPadOS 27.3.1、iPadOS 17.7.12/18.7.13 和对应 macOS 更新提供。除 iOS 和 macOS 外，相关记录还列出 Safari、tvOS、visionOS、watchOS、HomePod 和 HomeView 等受影响产品。

**「影响」** 对未升级设备而言，处于特权网络位置的攻击者可绕过证书验证并截获或篡改通信，影响其机密性和完整性；Feedly 的 CVE 记录显示已有概念验证代码发布，并引用了 GovCERT.HK 的野外在役利用报告。使用 Safari、watchOS、tvOS 或 visionOS 等同类受影响产品的组织，也需要按各平台对应的修复版本一并升级。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/acheong08/CVE-2026-114015">acheong08/ CVE - 2026 - 114015 : IOS MITM exploit. Bypass certificate ...</a></li>
<li><a href="https://feedly.com/cve/CVE-2026-114015">CVE - 2026 - 114015 - Exploits &amp; Severity - Feedly</a></li>
<li><a href="https://github.com/Mr-xn/mitmcap-CVE-2026-114015">GitHub - Mr-xn/mitmcap-CVE-2026-114015: OpenWrt MITM capture ...</a></li>
<li><a href="https://app.opencve.io/cve/CVE-2026-114015">CVE-2026-114015 - Vulnerability Details - OpenCVE</a></li>
<li><a href="https://feedly.com/cve/CVE-2026-114015">CVE-2026-114015 - Exploits &amp; Severity - Feedly</a></li>

</ul>
</details>

**标签**: `#security-vulnerability`, `#apple`, `#certificate-validation`, `#mitmproxy`, `#security-patch`

---

<a id="item-tech-news-9"></a>
### [OpenAI 为 ChatGPT 和 Codex 推出声音生成](https://deploymentsafety.openai.com/sound) ⭐️ 7.0/10

OpenAI 在 ChatGPT 和 Codex 中上线声音生成功能，Go 及以上付费方案的用户可按文字描述生成音效、环境声、器乐和语音。该功能由新训练的模型驱动，不支持编辑已有录音。安全方面，系统在生成前后各设一道审查，并为音频嵌入谷歌 DeepMind 的 SynthID 水印；OpenAI 称，自残和性内容类的综合拦截率最低，分别为 96.3% 和 96.6%。

telegram · zaihuapd · 12月24日 04:16

**「背景」** OpenAI 在 Deployment Safety Hub 同步发布了声音系统卡，说明该模型从文本生成全新音频，不支持编辑已有录音。帮助中心补充了上线范围：功能面向全球所有付费方案，在网页端和桌面端提供，并对符合条件的用户默认启用。

**「影响」** 对需要音效、环境声、器乐或语音素材的付费用户，可直接在 ChatGPT 和 Codex 中生成，但需要编辑已有录音的工作流仍无法使用该功能；生成的音频还会携带 SynthID 水印。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://deploymentsafety.openai.com/sound">Sound System Card - OpenAI Deployment Safety Hub</a></li>
<li><a href="https://help.openai.com/en/articles/20001764-generating-sound-in-chatgpt-and-codex">Generating sound in ChatGPT and Codex | OpenAI Help Center</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#音频生成`, `#内容安全`, `#SynthID`, `#ChatGPT`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [国家发改委就虚拟货币“挖矿”释义征求意见 拟涵盖矿机产销与矿池运营](https://finance.sina.com.cn/jjxw/2026-12-23/doc-inkfcaxh4239217.shtml) ⭐️ 7.0/10

国家发展改革委会同有关部门就虚拟货币“挖矿”活动释义公开征求意见，征求意见期为 2026 年 12 月 22 日至 2027 年 1 月 21 日，拟将矿机进口、生产、销售、使用、维修以及矿池搭建、运营等纳入“挖矿”活动范围。

telegram · zaihuapd · 12月23日 11:20

**「背景」** 该释义对应《产业结构调整指导目录（2024 年本）》相关条款；此前该目录已将虚拟货币“挖矿”列为淘汰类产业，并要求排查关停存量项目、严禁新增“挖矿”项目。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.52d.net/help/552.htm">52d.net/help/552.htm</a></li>
<li><a href="https://news.sina.com.cn/o/2022-01-14/doc-ikyamrmz5130534.shtml">news.sina.com.cn/o/2022-01-14/doc-ikyamrmz5130534.shtml</a></li>

</ul>
</details>

**标签**: `#中国监管`, `#虚拟货币挖矿`, `#国家发改委`, `#矿机产业`, `#公开征求意见`

---

<a id="item-finance-news-2"></a>
### [中美贸易休战协议再延长六个月至 2027 年 7 月](https://www.zaobao.com.sg/news/world/story20261224-10199781) ⭐️ 7.0/10

美国财政部长贝森特 12 月 23 日宣布，中美已同意将釜山贸易协议再延长六个月至 2027 年 7 月 10 日，继续维持较低关税并放宽稀土等出口限制，中方暂未证实。

telegram · zaihuapd · 12月24日 01:32

**「背景」** 该协议于 2025 年 10 月达成，此前美国对华关税在 2025 年初的贸易战中一度升至 145%，协议将美方加征关税降至 20%，中国取消相应反制关税，并暂停稀土出口管制等壁垒；协议曾于 2026 年 9 月延期至 2027 年 1 月。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theguardian.com/us-news/2026/dec/23/us-china-extend-trade-truce">US and China agree to extend trade truce for another... | The Guardian</a></li>
<li><a href="https://www.china-briefing.com/news/us-china-relations-in-the-trump-2-0-implications/">US - China Relations in the Trump 2.0 Era: A Timeline - China Briefing</a></li>

</ul>
</details>

**标签**: `#US-China trade`, `#tariffs`, `#trade policy`, `#rare earths`, `#semiconductor export controls`

---
{% endraw %}
