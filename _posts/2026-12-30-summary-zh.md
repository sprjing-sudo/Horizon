---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: zh
---

{% raw %}
> 从 32 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [Ladybird 浏览器引擎发布 Windows alpha 版](#item-tech-news-1) ⭐️ 8.0/10
2. [CCC：逃逸序列可指纹识别终端](#item-tech-news-2) ⭐️ 7.0/10
3. [USB-C 兼容性陷阱与充电诊断工具](#item-tech-news-3) ⭐️ 7.0/10
4. [glibc 曝出潜伏 26 年的本地 root 提权漏洞](#item-tech-news-4) ⭐️ 7.0/10
5. [Qwen 发布 Qwen-Image-3.5 图像生成与编辑模型](#item-tech-news-5) ⭐️ 7.0/10
6. [中国首个 L2 组合驾驶辅助强制性国标 GB 47955—2026 将于 2027 年实施](#item-tech-news-6) ⭐️ 7.0/10

**科技博客**
1. [vLLM-Omni 推出 Cloud TPU 后端](#item-tech-blog-1) ⭐️ 4.0/10

**财经新闻**
1. [市场监管总局发布外卖平台补贴规范十条](#item-finance-news-1) ⭐️ 8.0/10
2. [甲骨文据报安排至多 157 亿美元贷款购买 OpenAI 定制芯片](#item-finance-news-2) ⭐️ 7.0/10
3. [两部门赴比亚迪等企业督导优化账期管理](#item-finance-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Ladybird 浏览器引擎发布 Windows alpha 版](https://ladybird.org/posts/windows-alpha/) ⭐️ 8.0/10

Ladybird 这一从零编写的独立开源浏览器引擎现已提供 Windows alpha 版本，让 Windows 用户和开发者可以试用。此次发布仍处于 alpha 阶段，属于早期可用版本而非稳定版。

hackernews · frabjoused · 12月30日 16:50 · [社区讨论](https://news.ycombinator.com/item?id=51120999)

**「背景」** Ladybird 是独立开发的开源浏览器引擎，其 alpha 构建此前面向 macOS 和 Linux。项目页面显示，Windows alpha 从 2026.53.0 版本开始提供，发布日期为 2026 年 12 月 30 日。

**「影响」** Windows 开发者现在可以在本地用 Ladybird 评估渲染与嵌入方案，无需依赖其他操作系统；不过 alpha 标签意味着它仍应被视为早期测试版本，不能当作稳定的生产依赖。

**「社区讨论」** 有评论者认为，Ladybird 是首个特别适合嵌入的非 Chromium 引擎，并预计会出现类似 Electron 或 Tauri 的封装；另一位用户报告空载约 112MB、打开 5–6 个重站点约 1.5GB，关闭后回落到约 180MB。也有 macOS 用户体验后称，重画布站点和 WASM 乐器比 Chrome 稍慢，并指出已有可用的 uBlock Origin 版本。

<details><summary>参考链接</summary>
<ul>
<li>Ladybird is now available for Windows - Ladybird</li>
<li>Ladybird is now available for Windows (ladybird.org) | Tech Bytes</li>

</ul>
</details>

**标签**: `#browsers`, `#open source`, `#web engines`, `#Ladybird`, `#cross-platform`

---

<a id="item-tech-news-2"></a>
### [CCC：逃逸序列可指纹识别终端](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

在 40C3 的一场讲座中，讲者展示了如何用精心构造的转义序列和侧信道指纹识别终端模拟器：例如利用各终端不同的 Unicode 字符宽度测量结果，以及光标位置报告（CPR）自动响应的延迟差异。对依赖终端连接远程系统的用户而言，这意味着终端软件本身可能成为额外的可识别信息。该内容属于技术演示，尚不能据此认定某一终端必然可被准确识别。

hackernews · ryan-c · 12月30日 13:37 · [社区讨论](https://news.ycombinator.com/item?id=51118740)

**「背景」** 终端转义序列长期用于控制光标、颜色和显示行为，也曾引发多起安全漏洞。CCC 对这场讲座的介绍称，其关注点从利用序列执行代码转向信息泄漏，即通过终端对特定序列的响应推断其实现。

**「影响」** 对于需要匿名性的用户，终端模拟器的实现类型本身会成为额外的指纹线索；在与不可信程序交互时，应留意终端是否会自动应答查询类转义序列。

**「社区讨论」** 评论者 jquast 报告称，除 Unicode 宽度测量外，光标位置报告自动响应的延迟也可有效区分终端软件；另一位评论者 nuc1e0n 则质疑自动检测 256 色或 24 位 ANSI 的可靠性，认为用启发式探测既可能出错又侵犯隐私，主张直接询问用户所见或所需输出。Bender 对演示中的客户端泄漏示例表示关注，并询问指纹识别代码是否会公开。

<details><summary>参考链接</summary>
<ul>
<li>Fingerprinting the Terminally Online: Lies, Damned Lies, and TERM=xterm-256color - media.ccc.de</li>

</ul>
</details>

**标签**: `#terminal emulators`, `#fingerprinting`, `#privacy`, `#security`, `#escape sequences`

---

<a id="item-tech-news-3"></a>
### [USB-C 兼容性陷阱与充电诊断工具](https://chuck.is/usb-c/) ⭐️ 7.0/10

这篇解释性长文深入梳理 USB-C 线缆、供电协商与充电互操作中的常见陷阱，面向希望统一线缆并排查供电问题的硬件和软件工程师。文章讨论不合规 USB-C 设备、线缆能力识别以及多口充电器功率重新协商等现象，属于对现有生态兼容性缺口的实用技术整理，而不是新的标准、产品或独立测试结果。

hackernews · speckx · 12月30日 17:21 · [社区讨论](https://news.ycombinator.com/item?id=51121362)

**「背景」** USB-C 供电依赖 CC（Configuration Channel）引脚完成设备检测：受电端需要分别在 CC1 和 CC2 上各接一个约 5.1 kΩ 的下拉电阻，供电端检测到后才会开启 VBUS。若 CC 引脚悬空或设计上省料，符合规范的充电器可能根本不输出电压，这正是文中所述兼容性陷阱的技术基础。

**「影响」** 对于想统一线缆的用户，仍需为部分不合规 USB-C 设备保留 USB-A 转 USB-C 线缆或旧充电器；评论者 jwr 称这是最不麻烦的变通办法。欧盟共同充电要求自 2024 年 12 月 28 日起覆盖手机、平板、数码相机、耳机等设备，并从 2026 年 4 月 28 日起扩展到笔记本电脑，但这些规则针对指定设备类别，不保证第三方线缆和廉价配件都符合 USB-C 规范。

**「社区讨论」** jwr 指出，许多廉价 USB-C 设备无法从符合 PD 的充电器取电，原因是它们只按其他廉价不合规充电器测试，关键在两个电阻，并建议用 USB-A 转 USB-C 短线绕过。pixelmonkey 推荐 macOS 的 whatcable 以及 Linux/Rust 的 usbeehive（配套 GNOME 扩展 usbee）来识别线缆能力；kphorn 则报告，其 Anker 240W 多口充电座在拔出 MacBook 后会重新协商所有端口，导致同时供电的 HomePod mini 重启。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://sheetsdata.com/blog/usb-c-power-delivery-rabbit-hole">The USB - C Power Delivery Rabbit Hole | SheetsData</a></li>
<li><a href="https://yksi.ai/learn/usb-c-cc-resistors/">USB - C CC Resistor : 5 . 1 k on CC 1 and CC 2, Rp Values and Wiring</a></li>
<li><a href="https://retrofps.xyz/fast-charge-negotiation/">Handheld USB - C Fast Charging &amp; 9 V /12 V PD Negotiation Guide</a></li>
<li>EU common charger rules: Power all your devices with a single charger - European Commission</li>
<li>The EU common charger</li>

</ul>
</details>

**标签**: `#USB-C`, `#hardware standards`, `#power delivery`, `#interoperability`, `#cables`

---

<a id="item-tech-news-4"></a>
### [glibc 曝出潜伏 26 年的本地 root 提权漏洞](https://x.com/sysxplore/status/2138055330793693479) ⭐️ 7.0/10

社交平台转述称，glibc 中存在一个潜伏约 26 年的本地提权漏洞，普通用户仅修改语言设置即可在无需密码的情况下取得 root 权限，相关修复已于 12 月 8 日发布。该说法称问题源于 UTF-7 字符集处理，错误信息可被用于以 root 权限写内存；Wakefield 的 AI 智能体在测试德语错误信息时发现该问题，并在 Ubuntu、Debian 和 Fedora 上取得 root，编写利用程序花费“几分钱”。但该条目只是社交平台转述，未给出 CVE 编号、受影响版本、攻击前提或补丁内容，相关细节仍需以发行版公告和 glibc 补丁为准，未更新系统应立即更新。

telegram · zaihuapd · 12月30日 05:37

**「背景」** 外部检索结果将该漏洞编号为 CVE-2026-136270，并称 Wakefield 于 11 月 11 日报告，glibc 在 12 月 8 日发布正式补丁，以阻止 OUTPUT\_CHARSET 在安全相关路径中的使用。这些报道补充了 CVE 编号和报告时间，但具体覆盖范围仍需核对各发行版公告。

**「影响」** 若上述转述属实，使用受影响 glibc 的 Ubuntu、Debian、Fedora 等多用户系统应在发行版提供更新后立即升级；由于低权限本地账户可通过修改语言设置尝试提权，主机和容器宿主机的管理员应优先核查 glibc 补丁状态。

<details><summary>参考链接</summary>
<ul>
<li>glibc local root bug, CVE-2026-136270 · Wakefield</li>
<li>26-year-old Linux glibc flaw gives hackers root on most distros</li>

</ul>
</details>

**标签**: `#Linux`, `#glibc`, `#安全漏洞`, `#权限提升`, `#AI辅助发现`

---

<a id="item-tech-news-5"></a>
### [Qwen 发布 Qwen-Image-3.5 图像生成与编辑模型](https://x.com/Alibaba_Qwen/status/2138184689110405281) ⭐️ 7.0/10

12 月 30 日，Qwen 发布 Qwen-Image-3.5，支持文生图、图生图和多轮图像编辑。官方称该模型在 100 轮以上编辑后仍能保持像素级一致，可参考最多 10 张图片，并原生输出 RGBA 透明图像、支持数十种语言渲染。价格按张计费：输入每张 0.008 美元，1K 与 2K 同价；输出 1K 每张 0.012 美元，2K 每张 0.024 美元。上述能力与指标均为官方说法，当前摘要未提供独立基准或技术细节。

telegram · zaihuapd · 12月30日 09:56

**「背景」** 多轮图像编辑的难点在于每次修改后保持主体、配色和文字布局不漂移，长链条编辑尤其容易累积偏差。Qwen 将 Qwen-Image-3.5 定位为统一生成与编辑的模型，并以“第 100 次编辑”和最多 10 张参考图作为主要展示点，同时强调 RGBA 透明输出与多语言文字渲染。

**「影响」** 对需要多轮改图的用户，输入按每张 0.008 美元计费，且 2K 输出单价是 1K 的两倍；若每轮编辑都传入图像，长链条 2K 工作流的成本会随轮次和张数累积，需要在生成前核算预算。

<details><summary>参考链接</summary>
<ul>
<li>Qwen-Image-3.5: From Generation to the 100th Edit</li>

</ul>
</details>

**标签**: `#image generation`, `#image editing`, `#multimodal AI`, `#Qwen`, `#model release`

---

<a id="item-tech-news-6"></a>
### [中国首个 L2 组合驾驶辅助强制性国标 GB 47955—2026 将于 2027 年实施](https://www.cs.com.cn/ssgs/cj2020/2026/12/30/detail_2026123010062992.html) ⭐️ 7.0/10

市场监管总局 12 月 30 日宣布，《智能网联汽车 组合驾驶辅助系统安全要求》（GB 47955—2026）自 2027 年 1 月 1 日起实施，这是中国 L2 级组合驾驶辅助首个强制性国家标准。标准按功能分为基础单车道、基础多车道、领航驾驶辅助三类，并对驾驶员状态检测、人机交互作出明确规定，以厘清驾驶员与系统的责任边界。试验场景纳入施工区域识别与响应、环岛通行等国内典型道路场景，标准同时规定了数据记录要求。

telegram · zaihuapd · 12月30日 13:38

**「标准背景」** 国家标准全文公开系统显示，GB 47955—2026 的正式名称为《智能网联汽车 组合驾驶辅助系统安全要求》。该标准由工业和信息化部组织制定并归口，市场监管总局和国家标准化管理委员会发布，工信部还发布了官方图解解读。

**「影响与合规」** 对车企及组合驾驶辅助系统供应商而言，相关功能需按三类划分完成对应场景验证，并具备驾驶员状态检测、人机交互提示和数据记录能力，开发与合规准备须以 2027 年 1 月 1 日为实施节点。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openstd.samr.gov.cn/bzgk/std/newGbInfo?hcno=A606486C4B8AFC2BE009FE3705E31B2E">国 家 标 准 | GB 47955 - 2026</a></li>
<li><a href="https://jxt.hubei.gov.cn/bmdt/rdjj/202607/t20260713_5975299.shtml">jxt.hubei.gov.cn/bmdt/rdjj/202607/t20260713_5975299.shtml</a></li>
<li><a href="https://www.miit.gov.cn/zwgk/zcjd/art/2026/art_43dcb370f6a4459cb6dea8cfe5564abf.html">一图读懂 强 制 性 国 家 标 准 GB 47955 — 2026 ...</a></li>

</ul>
</details>

**标签**: `#autonomous driving`, `#ADAS`, `#regulatory standards`, `#automotive AI`, `#China tech policy`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM-Omni 推出 Cloud TPU 后端](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 4.0/10

rss · vLLM Blog · 12月30日 00:00

**「背景」** vLLM-Omni 将 vLLM 扩展到文本、图像、视频和音频等全模态模型，但要在 Cloud TPU 上运行其中的图像与视频生成管线，仍缺少相应的平台适配层。

**「方案」** Google 与 Inferact 团队发布的 vllm-omni-torchtpu 0.34.0 插件建立在 2026 年 10 月推出的 vllm-torchtpu 之上。公告称，vLLM-Omni 的扩散引擎、worker、模型运行器、调度器和 OpenAI 兼容 API 服务器无需修改即可运行在 TPU v7x（Ironwood）上，插件在底层提供 TPU 注意力、Pallas 内核和分布式初始化，其中 Pallas flash attention 是默认的扩散注意力后端，PyTorch SDPA 作为回退。首批验证覆盖 FLUX、Qwen-Image、Wan 和 LTX-2 四个系列的部分检查点，支持文生图、图像编辑、文生视频以及图生视频与 VACE；安装要求为 Cloud TPU v7x 上的 Python 3.12，并且 vllm-torchtpu 与 vllm-omni-torchtpu 必须版本一致。模型默认以 eager 模式运行，FLUX、Qwen-Image 和 Wan 的 transformer 可通过 VLLM\_OMNI\_COMPILE 启用 torch.compile，LTX-2 的编译支持仍在路线图中。并行方式包括张量并行、CFG 并行、Ulysses 序列并行和 ring attention，最多可扩展到单台 TPU v7x 主机上的 8 个设备，多主机服务尚未支持。由于 TPU 会在遇到新分辨率、帧数或步数时于首个请求重新编译，公告建议先发送一次预热请求再测延迟；CI 与夜间测试会将输出与 diffusers 参考结果比对。不过，公告只提供功能清单和配置项，没有给出基准、延迟数据，也没有分析不同并行方案或编译选项的取舍，模型覆盖目标目前仍是“旨在匹配”。

**「启示」** 作者将此次发布定位为 vLLM-Omni 的 TPU 支持基础，使现有管线无需改动即可运行并为后续扩展铺路；其真实性能收益与各选项的成本，仍有待基准测试和更详细的工程验证。

**标签**: `#TPU`, `#vLLM`, `#diffusion models`, `#model serving`, `#parallelism`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [市场监管总局发布外卖平台补贴规范十条](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 8.0/10

市场监管总局 12 月 30 日发布《外卖平台补贴行为规范十条》，明确平台不得强制或变相强制商家参加补贴活动，也不得要求商家和外卖骑手承担补贴成本；平台开展补贴须至少提前 7 日公开补贴金额、类型及起止时间等交易规则。

telegram · zaihuapd · 12月30日 12:53

**「背景」** 市场监管总局表示，平台“拼补贴、拼价格、控流量”挤压实体经济，损害商家、骑手和消费者利益，加剧行业非理性竞争；该文件以市场监管总局公告 2026 年第 44 号的形式发布。

**「影响」** 对平台而言，以长期、大额补贴排除或限制竞争被明令禁止，叠加补贴规则须提前 7 日公示，靠补贴抢份额的竞争方式将受到约束。

<details><summary>参考链接</summary>
<ul>
<li>市场监管总局发文 外卖平台补贴行为迎“十条红线”_新浪科技_新浪网</li>
<li>外卖平台补贴行为规范十条发布 不得强制商家骑手承担补贴成本_新浪财经</li>

</ul>
</details>

**标签**: `#regulation`, `#food-delivery`, `#platform-economy`, `#antitrust`, `#China`

---

<a id="item-finance-news-2"></a>
### [甲骨文据报安排至多 157 亿美元贷款购买 OpenAI 定制芯片](https://www.cnbc.com/2026/12/30/oracle-broadcom-financing-openai-chips.html) ⭐️ 7.0/10

据 The Information 援引两名知情人士报道，甲骨文已安排向博通借款至多 157 亿美元，用于购买 OpenAI 的 Jalapeño 定制芯片，并可将芯片租给 OpenAI。两家公司在监管文件中披露的融资条款一致，但均未点名对方或芯片，相关消息也未获公司确认。

telegram · zaihuapd · 12月30日 07:31

**「背景」** Jalapeño 是博通为 OpenAI 设计的定制 AI 芯片；据 CNBC 报道，甲骨文可在 2029 年 3 月前以 5.5%的固定利率提取这笔资金。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/30/oracle-broadcom-financing-openai-chips.html">Oracle lines up to $15.7 billion to buy OpenAI chips , report says</a></li>

</ul>
</details>

**标签**: `#AI chips`, `#Oracle`, `#Broadcom`, `#OpenAI`, `#financing`

---

<a id="item-finance-news-3"></a>
### [两部门赴比亚迪等企业督导优化账期管理](https://www.cls.cn/detail/2577259) ⭐️ 7.0/10

工信部会同市场监管总局近期赴比亚迪、赛力斯、上汽集团、欣旺达、中创新航等企业，现场督导调研货款支付方式、管理机制和实际付款周期，督促企业落实《保障中小企业款项支付条例》、及时支付供应商账款。

telegram · zaihuapd · 12月30日 10:01

**「背景」** 工信部此前于 2025 年 7 月开通“重点车企践行账期承诺线上问题反映窗口”，中汽协同年 9 月发布供应商账款支付规范倡议，推动车企落实 60 天账期承诺。

**「影响」** 工信部拟建立的常态化监督检查和公开评估机制，将使汽车、动力电池企业的付款周期受到更持续的外部监督，影响供应链中小供应商的回款。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://m.nbd.com.cn/articles/2025-07-09/3938265.html">利好重点 车 企 供应商！ 工 信 部 出招： 支 付 账 期 超过 60 ...</a></li>
<li><a href="https://finance.cnr.cn/gundong/20250916/t20250916_527363411.shtml">多家 车 企 积极落实“ 60 天 账 期 ” 承 诺 _央广网</a></li>

</ul>
</details>

**标签**: `#China policy`, `#auto industry`, `#battery supply chain`, `#supplier payment terms`, `#SME regulation`

---
{% endraw %}
