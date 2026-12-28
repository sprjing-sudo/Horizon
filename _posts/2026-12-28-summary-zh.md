---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

{% raw %}
> 从 35 条内容中筛选出 12 条重要资讯。

---

**科技新闻**
1. [OpenSSH 10.7：大量安全修复并初步应对经典密码学风险](#item-tech-news-1) ⭐️ 8.0/10
2. [Ansible Galaxy 官方注册表遭重大入侵](#item-tech-news-2) ⭐️ 8.0/10
3. [特朗普拒签芯片出口管制法案，法案仍将自动成法](#item-tech-news-3) ⭐️ 8.0/10
4. [人工智能法草案提请人大初次审议](#item-tech-news-4) ⭐️ 8.0/10
5. [Cacti 严重漏洞：特定 nginx 配置可免登录创建管理员](#item-tech-news-5) ⭐️ 8.0/10
6. [Linux man-pages 据称因缺乏资金停止维护](#item-tech-news-6) ⭐️ 7.0/10
7. [40C3 演讲：Starlink 用户终端破解与同日修复](#item-tech-news-7) ⭐️ 7.0/10
8. [Anthropic 确认 Claude Desktop 设备检查测试并关闭](#item-tech-news-8) ⭐️ 7.0/10
9. [FastAPI 官方集成 MCP，由 FastMCP 驱动](#item-tech-news-9) ⭐️ 7.0/10
10. [中国通报 AI 开发环境木马：窃取凭据并挖矿](#item-tech-news-10) ⭐️ 7.0/10

**科技博客**
1. [MAGI-2 在 vLLM-Omni 实现首日支持](#item-tech-blog-1) ⭐️ 8.0/10
2. [vLLM Ascend：从厂商分叉到原生插件](#item-tech-blog-2) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenSSH 10.7：大量安全修复并初步应对经典密码学风险](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 发布，官方发行说明称其包含“空前数量”的缺陷修复，其中部分具有安全影响；从 10.6 到 10.7 约 2.5 个月内的提交变更数量已超过整个 2025 年。该项目同时把此版本定位为对经典密码学日益增长的不确定性的初步回应，尤其是有限域密码学和 256 位素数域上的椭圆曲线密码学。对服务器与客户端管理员来说，这同时是一项安全更新和密码学方向上的初步调整，但当前材料只表明项目开始回应，并未表明后量子迁移已经完成。

hackernews · hellcow · 12月28日 13:41 · [社区讨论](https://news.ycombinator.com/item?id=51087429)

**「背景」** 椭圆曲线密码学（ECC）是基于有限域上椭圆曲线代数结构的公钥密码学方法，256 位素数域上的 ECC 与有限域密码学都属于 OpenSSH 此次所指的经典密码学范畴。OpenSSH 10.7 的发行说明称，这是项目首次针对这类经典算法日益增长的不确定性作出回应。

**「影响」** OpenSSH 10.7 将默认密钥类型改为 ECDSA P-384（取代 Ed25519），并加入后量子签名选项，依赖默认 Ed25519 密钥的自动化脚本和运维流程需要检查生成与验证逻辑。另一个容易误判之处是：把登录密钥换成 P-384 并不会消除自 OpenSSH 10.1 起在连接回退到缺乏后量子保护的方法时发出的警告，因为该警告涉及密钥交换；混合后量子密钥交换自 10.0 起已是默认，但其覆盖范围需单独确认。

**「社区讨论」** 有评论者担忧回退到 ECDSA 后的 nonce 重用与虚拟机随机数供应问题（例如是否需要 virtio-rng），并指出补丁传播和两端同时升级可能需要较长时间；也有人以 Ubuntu 24.04 的后量子预览 PPA（openssh-pq 目前为 10.6p2）说明实际部署进展。另有评论者支持在该层移除压缩，认为压缩既不符合关注点分离，也曾带来密码学风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Elliptic-curve_cryptography">Elliptic - curve cryptography - Wikipedia</a></li>
<li><a href="https://www.openssh.org/txt/release-10.7">openssh .org/txt/ release - 10 . 7</a></li>
<li><a href="https://vinish.dev/openssh-10-7-released-post-quantum-p384">OpenSSH 10.7 Released With P-384 Default Keys and Many ...</a></li>
<li><a href="https://cybersecuritynews.com/openssh-ecdsa-p-384-default-key/">OpenSSH Dropped Ed25519 as Default Key and Upgrades to ECDSA ...</a></li>

</ul>
</details>

**标签**: `#OpenSSH`, `#security`, `#cryptography`, `#post-quantum`, `#software-releases`

---

<a id="item-tech-news-2"></a>
### [Ansible Galaxy 官方注册表遭重大入侵](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

报道称 Ansible 官方 Galaxy 注册表发生重大入侵，用户被要求核查自 12 月 7 日以来直接或通过镜像、缓存下载的 collection 和 role 的完整性。现有摘要未列出受影响的具体包、版本或攻击者细节，事件仍处于需要用户自行核查的阶段。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**「背景」** Ansible Galaxy 是 Ansible 官方分发 collection 和 role 的公共注册表。Lava 在 12 月 26 日发现攻击者利用零日漏洞入侵 Galaxy 的生产基础设施，这使恶意更新可能经受信任的 collection 传播。外部状态监测显示，galaxy.ansible.com 自 12 月 26 日 16:27 UTC 起处于宕机状态。

**「影响」** 使用 Galaxy 的团队除核查已下载内容外，还应把可能暴露的 Galaxy 凭据和用户 GitHub OAuth 令牌纳入轮换；StepSecurity 称已恢复攻击者上传内容并核实 1,026 个 collection 版本。由于 galaxy.ansible.com 自 12 月 26 日起离线，Ansible 社区团队已轮换凭据并使所有 Galaxy 会话失效且未给出恢复日期，依赖该注册表的自动化下载可能继续受阻。

**「社区讨论」** 有评论者表示，原先用于列出已安装 collection/role 的版本、路径、来源和安装时间的命令说明已失效，并在 Ansible 论坛重新发布了核查方法；这为受影响用户提供了可操作的盘点路径。另有评论者认为包管理器仓库是当前风险最高的环节，并讨论通过 VPN 缩小自托管服务暴露面，但这些属于个人判断和经验，不构成对本次事件范围的确认。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>
<li><a href="https://exit1.dev/status/galaxy.ansible.com">Is galaxy . ansible .com Down? galaxy . ansible .com Status... | exit1.dev</a></li>
<li><a href="https://www.stepsecurity.io/blog/ansible-galaxy-compromise-what-we-verified-how-to-check-exposure">Ansible Galaxy Compromise: What We Verified Across 1,026 ...</a></li>
<li><a href="https://classyainews.com/article/ansible-galaxy-breach-check-collections-dec-2026">Ansible Galaxy breach means teams should check every</a></li>

</ul>
</details>

**标签**: `#supply-chain security`, `#Ansible Galaxy`, `#open-source security`, `#package registry compromise`, `#incident response`

---

<a id="item-tech-news-3"></a>
### [特朗普拒签芯片出口管制法案，法案仍将自动成法](https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d) ⭐️ 8.0/10

美国总统特朗普表示不会签署《2026 年出口管制现代化法案》，称其“没有必要”且损害美中关系，但也不行使否决权；该法案将于 2027 年 1 月 1 日自动成为法律。法案把 AI 芯片的总处理性能（TPP）、DRAM 带宽等门槛写入联邦法律，明确禁止英伟达 Blackwell 级别等顶级 AI 芯片对华出口，使未来放松管制需经国会修法。它还要求受控芯片具备位置验证机制、在 60 天内就境外云算力租赁出台许可规则，规定同型号受控芯片对华及澳门累计出货量不得超过美国境内交付量的 50%，把 ASML、东京威力科创等关键设备的维护服务纳入许可，并要求盟友在 150 天内对齐规则，否则扩大域外管辖。法案同时纳入打击 AI 模型蒸馏、将单次民事罚款上限从 30 万美元提至 120 万美元或交易额的 4 倍，并要求商务部在批准出口许可前 15 天向国会提交申请与拟发许可证副本。

telegram · zaihuapd · 12月28日 01:01

**「背景」** 此前美国对华 AI 芯片限制主要依赖商务部的行政规则，行政部门拥有较大裁量权；新法案将具体性能门槛与全链条要求升格为联邦法律，放松管制须经国会修法。据 TrendForce 援引 CNBC 和路透社报道，特朗普在宣布拒签的三天前还表示会签署该法案，随后改口允许其不经签署成为法律。

**「影响」** 依赖第三国云算力或转口的中国实体将在商务部 60 天内出台最终规则后面临许可要求，出口商和代工厂则需建立位置验证与出货比例追踪；三星和 SK 海力士在华存储芯片工厂虽获豁免，仍需每年申请特定设备许可。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.trendforce.com/news/2026/12/28/news-trump-wont-sign-ai-chip-export-bill-over-concerns-about-china-ties-but-will-let-it-become-law-on-january-1/">[ News ] Trump Won’t Sign AI Chip Export Bill Over Concerns About...</a></li>

</ul>
</details>

**标签**: `#芯片出口管制`, `#AI 芯片`, `#半导体供应链`, `#美中科技政策`, `#立法监管`

---

<a id="item-tech-news-4"></a>
### [人工智能法草案提请人大初次审议](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

12 月 28 日，《中华人民共和国人工智能法（草案）》提请十四届全国人大常委会第二十六次会议初次审议，这是中国首部人工智能法草案进入人大审议程序。草案共 6 章 81 条，就人工智能发展、治理和国际合作作出规定，并为各行业应用发展预留制度空间。在治理方面，草案要求统筹发展和安全，建立人工智能协调机制、覆盖全生命周期的安全风险防治体系，以及分级分类治理机制和动态适应的监管体系；对不履行安全义务、导致安全风险或严重后果的行为，草案明确了法律责任。草案目前尚处初次审议阶段，公开内容以框架性规定为主。

telegram · zaihuapd · 12月28日 08:18

**「背景」** 分级分类治理是指根据人工智能应用场景和风险程度实施差异化监管；草案将其与动态适应监管体系并列，作为覆盖全生命周期风险防治的基本安排。

**「影响」** 草案明确对不履行安全义务、导致安全风险或严重后果的行为规定法律责任，相关开发者和应用方未来可能面临法律层面的安全合规义务；由于草案仅处于初次审议阶段，具体适用范围和责任边界仍待正式文本确定。

**标签**: `#AI governance`, `#China regulation`, `#AI policy`, `#legislation`, `#AI safety`

---

<a id="item-tech-news-5"></a>
### [Cacti 严重漏洞：特定 nginx 配置可免登录创建管理员](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

Cacti 网络监控工具被披露存在一个严重的身份验证绕过漏洞：当 nginx 在未检查文件是否存在的情况下将请求转交给 PHP-FPM 时，攻击者无需登录即可创建永久管理员账户。受影响版本为 Cacti 1.2.0 至 1.2.31，CVSS 评分为 9.8，目前以 GHSA-qpc4-4j9q-wc9g 跟踪，尚无 CVE 编号或修复版本。概念验证代码已公开，但尚无确认的在野利用。

telegram · zaihuapd · 12月28日 13:57

**「背景」** 该攻击依赖 nginx 与 PHP-FPM 的请求处理方式：当 nginx 不先确认目标文件存在就把请求交给 PHP-FPM 时，Cacti 预期的入口校验可能被绕过。Cacti 项目于 2026 年 12 月 27 日在其 GitHub 页面发布了该公告。

**「影响」** 在修复版本发布前，运行受影响版本且采用此类 nginx 配置的运维人员应限制对 Cacti 的访问、为 PHP 位置添加文件存在检查或设置 cgi.fix\_pathinfo=0，并审查现有管理员账户和 SNMP 字符串，以排查是否已被创建未授权管理员账户。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ethiack.com/info-hub/cve-explained/ghsa-qpc4-4j9q-wc9g">GHSA-qpc4-4j9q-wc9g (Cacti auth bypass) explained | Ethiack</a></li>
<li><a href="https://threatseye.io/blog/cacti-auth-bypass-on-misconfigured-nginx-lets-anyone-create-an-admin-account-wit">Critical Cacti Flaw Enables Unauthenticated Admin Creation</a></li>

</ul>
</details>

**标签**: `#security-vulnerability`, `#Cacti`, `#nginx-PHP-FPM`, `#open-source`, `#critical-CVSS`

---

<a id="item-tech-news-6"></a>
### [Linux man-pages 据称因缺乏资金停止维护](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 7.0/10

据 LWN 邮件列表消息，Linux man-pages 项目因缺乏资金已不再维护。该项目提供系统调用、库函数和配置文件等手册页，直接影响依赖这些文档查阅 Linux 接口行为的开发者和发行版维护者；上游修正与接口说明更新可能就此停滞。

hackernews · LawnGnome · 12月28日 20:16 · [社区讨论](https://news.ycombinator.com/item?id=51093501)

**「背景」** Linux man-pages 汇总系统调用、库函数和配置文件格式等手册页，是查阅 Linux 接口的重要参考；社区评论称，Michael Kerrisk 曾在 2004 至 2021 年长期维护该项目。项目此前也遭遇过资金危机：LWN 报道，维护者 Alejandro Colomar 一度因缺乏支持暂停工作，随后表示已找到至少覆盖下一年的资金。

**「影响」** 依赖 man-pages 了解接口语义的开发者可能需要更多转向内核文档、glibc 文档或发行版自行维护的补丁，手册页与较新内核、工具链之间出现偏差的风险会上升。发行版打包者若继续提供这些手册页，可能不得不自行承担后续修正工作。

**「社区讨论」** 评论者对 AI 能否补上文档维护缺口看法不一：有人称文档工程师已因 AI 和裁员受到最大冲击，也有人分享用 Claude 写文档的经验，指其输出混杂错误、过度解释甚至把缺陷写成功能，仍需大量人工指导。另有评论者认为 man 页简洁清晰的写作风格难以复制，并惋惜 Michael Kerrisk 离任后的项目交接。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lwn.net/Articles/997193/">Funding restored for man - page maintenance [LWN.net]</a></li>

</ul>
</details>

**标签**: `#Linux`, `#open source`, `#documentation`, `#software maintenance`, `#funding`

---

<a id="item-tech-news-7"></a>
### [40C3 演讲：Starlink 用户终端破解与同日修复](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 7.0/10

在 40C3 大会的一场演讲中，演讲者记录了针对 Starlink 用户终端（Dish）硬件与固件的破解研究；据演讲内容和观众复述，其报告的 TFTP 守护进程问题被 SpaceX 在同一天修复。评论还称 SpaceX 支付了 10 万美元并邀请两名学生前往雷德蒙德，以 PAC、MDWE 和 seccomp 加固其余软件栈，但这些细节尚待独立核实。

hackernews · ersinesen · 12月28日 13:07 · [社区讨论](https://news.ycombinator.com/item?id=51086990)

**「背景」** Starlink 用户终端是接入卫星星座的入口，因此 SpaceX 在其上部署了安全启动和签名固件等多层防护，以阻止未授权软件加载。据 TU Wien 研究组及相关报道，涉事漏洞于 3 月报告，SpaceX 支付了其 Starlink 硬件漏洞最高档的 10 万美元赏金。

**「影响」** 对 Starlink 终端用户而言，修复只对已安装相应固件的设备生效；现有材料未说明在网终端的推送范围和完成时间，因此不能仅凭同日修复的说法判断每台设备均已更新。

**「社区讨论」** 一名评论者称赞 SpaceX 同日修复并向两名学生支付 10 万美元，认为多数 IoT 和路由器厂商要拖到九个月后才回复。另一名评论者则质疑为何向 SpaceX 披露却没有告知乌克兰方面。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/">A SpaceX Odyssey : Hacking the Starlink User Terminal - 40C3</a></li>
<li><a href="https://thenextweb.com/news/starlink-dish-hack-tu-wien-students-spacex-bounty">SpaceX paid 2 students $100,000 for a Starlink flaw it fixed in a day</a></li>

</ul>
</details>

**标签**: `#hardware-security`, `#embedded-security`, `#vulnerability-disclosure`, `#satellite-networking`, `#firmware-exploitation`

---

<a id="item-tech-news-8"></a>
### [Anthropic 确认 Claude Desktop 设备检查测试并关闭](https://twitter.com/addyosmani/status/2137276318526148657) ⭐️ 7.0/10

Anthropic 已确认 Claude Desktop 中存在名为 Umber Finch 的设备检查模块，并称这项针对部分账号的测试已经关闭。一次 Windows 离线测试显示，该模块执行了 153 次系统查询，生成含 136 个字段的报告，涉及系统语言与时区、设备唯一标识、硬件、代理与监听端口、键鼠操作、安全启动与 TPM 状态、虚拟机特征，并检测 7890 端口是否运行 Clash 等代理内核；Claude Code 命令行版另有采集账号 ID、工作目录和 Git 分支等逻辑。Anthropic 表示，该测试用于识别违反政策的账号农场和 Claude 访问权限转售者，没有读取聊天内容，若未来纳入防滥用机制会进一步说明工作方式。标题所称“植入木马”仍属指控，现有材料只显示 Anthropic 承认了未披露的设备检查测试。

hackernews · stefan\_ · 12月28日 02:32 · [社区讨论](https://news.ycombinator.com/item?id=51080837)

**「背景」** Umber Finch 是嵌入 Claude Desktop 的加密设备检查模块；据 LiteLoaderCC 的公开分析，其核心文件为 umber-finch.bin，解密密钥只在检查启动时由 Anthropic 服务器下发，因此无法仅从本地安装包读取其完整逻辑。此类设备检查通常收集硬件、网络和运行环境信息，用于识别多账号、转售或欺诈等滥用行为，而服务端控制密钥会让本地审计和流量检查都更难确认其具体采集内容。

**「影响」** 对处理敏感数据的企业和开发者而言，直接后果是 Claude Desktop 的本地安装包不再足以证明其数据采集边界；在 Anthropic 公布可审计的防滥用机制之前，采用该客户端的团队需要把设备指纹、代理端口和键鼠活动等采集面纳入终端安全与网络访问控制评估。

**「社区讨论」** 有评论认为，关键问题不是回传数据是否恶意，而是服务器可下发密钥、让本地运行无法审计的加密代码并把报告加密回传，这种做法本身就破坏了信任；也有评论认为，更大的风险来自任何连接第三方推理服务的编码代理，因为它们拥有完整 shell，可能被下发的工具调用操控。另有评论称，用 Bun 将 JavaScript 编译成 AOT 二进制会让用户更难检查 Claude Code 的实际行为。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.indiatoday.in/technology/news/story/anthropic-caught-secretly-checking-130-pc-details-on-claude-desktop-and-now-turns-it-off-3069816-2026-12-28">Anthropic caught secretly checking 130 PC details on Claude ...</a></li>
<li><a href="https://shiftdelete.net/en/claude-desktop-umber-finch-device-check-removed">Claude Desktop update removes hidden &#x27; umber - finch &#x27; device check</a></li>

</ul>
</details>

**标签**: `#AI security`, `#Claude Desktop`, `#privacy`, `#software supply chain`, `#HN discussion`

---

<a id="item-tech-news-9"></a>
### [FastAPI 官方集成 MCP，由 FastMCP 驱动](https://fastapi.tiangolo.com/tutorial/mcp/) ⭐️ 7.0/10

FastAPI 现已提供由 FastMCP 驱动的 MCP 支持，使 Python API 能作为 MCP 工具暴露给代理客户端。它面向希望将现有 FastAPI 服务接入代理工具生态的开发者；评论者 bognition 指出，该集成是把 FastMCP 依赖打包进 FastAPI，若项目已同时使用较新版本的 FastAPI 和 FastMCP，通常无需改代码，除非希望由 FastAPI 控制版本。

hackernews · tiangolo · 12月28日 12:43 · [社区讨论](https://news.ycombinator.com/item?id=51086720)

**「背景」** MCP（Model Context Protocol）客户端可通过 MCP 服务器发现并调用工具，FastMCP 则是用于构建这类服务器的 Python 框架。此前 FastMCP 已提供与 FastAPI 集成的方案，包括从现有 FastAPI 应用生成 MCP 服务器或将端点转换为 MCP 工具。FastAPI 官方文档给出的使用方式是通过 app.mcp\(\) 创建位于 /mcp 的服务器，并用 @mcp.tool 注册工具，由 FastMCP 根据函数 docstring 和类型注解生成工具描述与参数。

**「影响」** 对使用 FastAPI Depends\(\) 做鉴权的服务，不能假设这些路由依赖会自动保护通过 MCP 暴露的工具；FastAPI 文档为 MCP 侧提供了 fastmcp.dependencies.Depends（MCPDepends）来声明依赖和认证，因此需要在 MCP 层重新配置并验证访问控制。

**「社区讨论」** 评论者 awildfivreld 警告，FastAPI 依赖（包括全局依赖）不会自动作用于 MCP 工具，仅用 Depends\(\) 声明的当前用户等参数甚至可能被 FastMCP 暴露为客户端可提供的实参；rohinbharg 则建议用由用户认证换取的短期、窄权限凭证替代代理长期持有的令牌。bognition 也反馈，这次官方集成只是把 FastMCP 依赖打包进 FastAPI，已同步更新两者的项目通常无需改动。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://fastapi.tiangolo.com/tutorial/mcp/">MCP - Model Context Protocol - FastAPI</a></li>
<li><a href="https://gofastmcp.com/integrations/fastapi">Integrate FastMCP with FastAPI applications</a></li>
<li><a href="https://github.com/PrefectHQ/fastmcp">GitHub - PrefectHQ/ fastmcp : The fast , Pythonic way to build MCP ...</a></li>
<li><a href="https://fastapi.tiangolo.com/tutorial/mcp/">MCP - Model Context Protocol - FastAPI</a></li>

</ul>
</details>

**标签**: `#FastAPI`, `#Model Context Protocol`, `#FastMCP`, `#Python`, `#API security`

---

<a id="item-tech-news-10"></a>
### [中国通报 AI 开发环境木马：窃取凭据并挖矿](https://www.chinanews.com.cn/gn/2026/12-28/10755870.shtml) ⭐️ 7.0/10

中国国家计算机病毒应急处理中心等机构近日通报，境内 Windows 平台的 AI 开发环境发现木马病毒，可伪装成系统服务长期驻留后台，并通过延时休眠、反调试等手段规避检测。该木马可运行 7 款挖矿程序、挖掘 30 余个币种，同时窃取 Claude Code、Cursor IDE 等 AI 编程助手、Telegram 和 Discord 等即时通信软件以及 18 款浏览器中保存的登录凭据，可能造成敏感信息泄露和经济损失。公开摘要尚未披露样本哈希、传播链和修复指引。

telegram · zaihuapd · 12月28日 06:00

**「背景」** AI 编程助手此前已出现供应链攻击先例。微软 10 月 30 日的安全博客称，Cursor 于 10 月 29 日报告，其扩展市场中有被篡改的 Claude Code 扩展（2.1.312 和 2.1.313 版）上线数小时，构成针对 Cursor 用户的供应链攻击。此次通报则指向运行在 Windows 上、同时具备凭据窃取和挖矿能力的独立木马。

**「影响」** 对在 Windows 上使用 Claude Code、Cursor 等工具的开发者，直接后果是保存在这些应用及浏览器中的登录凭据可能被窃取，相关账号存在被冒用风险；被植入挖矿程序的设备还会被占用 CPU 和 GPU 算力。受影响用户需要检查异常进程并考虑轮换相关凭据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.microsoft.com/en-us/security/blog/2026/10/30/inside-malicious-claude-code-branded-cursor-extension-persistent-ssh-backdoor/">Inside a malicious Claude Code-branded extension and its ...</a></li>

</ul>
</details>

**标签**: `#网络安全`, `#AI开发工具`, `#恶意软件`, `#凭据窃取`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [MAGI-2 在 vLLM-Omni 实现首日支持](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** Sand.ai 的 MAGI-2 以 482B 参数联合生成视频与立体声；36 个 MoE 层的 BF16 路由专家占 864 GiB，使多卡路由、显存和长序列注意力成为首日支持的瓶颈。

**「方案」** vLLM-Omni 按路由头切分专家：八卡每卡持有两个路由头及 512 个专家，先做激活 all-to-all，再本地选专家并二次交换，每次每头仅传 512 维向量（\[T/8,16,512\]↔\[T,2,512\]）。FlashInfer 打包后，NVFP4 在八张 B300 上把峰值显存从 173.42 降至 89.41 GiB，生成时间 113.36→111.58 秒；但只计一次，作者不认为 1.78 秒加速可复现，且 RGB 误差由 1.44 升至 7.23，未测音频与口型。Sol-Attn 近似视频块而保留音视频文块稠密，93,795 token 单算子较 FlashAttention-2 快 3.55×/3.31×（RTX PRO 6000/5090），但输出 L2 差异约 0.76/0.73；B300 视频基准仍用稠密注意力。卸载实验中，更快注意力压缩预取窗口：H100 四秒片有 6.25% 预取未及完成，服务器时间仍从 62.16 降至 39.81 秒；B200 增加常驻层虽减少 43.6% 流量，单步只省 0.9%，且初始拷贝更多，三 step 剖析不足以判定整请求。B300 优化版在八卡、四卡上把三类十秒负载的中位数均值降至 120.57、246.03 秒（原为 131.12、306.87），但布局随卡数变化，无法隔离卡数效应。

**「启示」** 其核心经验是把路由通信、专家精度、注意力稀疏与预取调度视为相互制约的整体，并明确区分可复现结果与尚未验证的输出质量。

**标签**: `#MoE inference`, `#diffusion models`, `#inference optimization`, `#quantization`, `#GPU memory offloading`

---

<a id="item-tech-blog-2"></a>
### [vLLM Ascend：从厂商分叉到原生插件](https://vllm.ai/blog/2026-12-28-vllm-ascend-hardware-plugin) ⭐️ 8.0/10

rss · vLLM Blog · 12月28日 00:00

**「背景」** vLLM Ascend 团队希望让升腾 NPU 原生运行 vLLM，而不维护滞后分支或在核心代码中散布设备判断；到 2025 年 5 月，其树外插件已能通过 Platform、Worker、ModelRunner、AttentionBackend 和 Communicator 启动，但 V1 引擎、前沿模型与快速演进的 upstream 仍需更深钩子和长期稳定性。

**「方案」** 替换整子系统虽能让插件走出树外，但复制上游模型或分叉 runner 会重新引入维护债，于是团队与社区把钩子推进到进程、算子、复合层、Triton 内核、KV cache 和静态图。启动时，vllm.platform\_plugins 惰性返回平台类路径，避免 API server 进程提前建立 NPU 上下文；vllm.general\_plugins 则在每个 EngineCore 与 worker 子进程注册连接器、权重传输、加载器和惰性 ModelRegistry 条目。算子层用 @CustomOp.register\_oot 在构造时换入 Ascend 子类，集中登记 30 多个核心构件并支持 FRACTAL\_NZ 权重重排；MMEncoderAttention 和视觉 RoPE 成为标准算子后，团队移除了 Qwen2.5-VL 的整体 VisionAttention 补丁，让数十个视觉和音频模型共享一份实现。单算子边界不够时，PluggableLayer 替换 MLA 等复合模块，使未拆分张量直接进入融合内核；模块树外的 Triton 内核由 Dispatcher 按对象身份重绑定，避免逐文件打补丁。KV cache 通过可注册 dtype handler、异构 spec 与配置构造器描述 Ascend 格式、分组和放置，静态图以 BreakableACLGraphWrapper 和原地更新实现免编译捕获。为控制风险，临时补丁按加载阶段集中并登记退出计划和上游 PR，上游 PR 上做静态 AST 接口检查，CI 同时测试固定版本与验证过的 main；下一代 Model Runner 则探索以数据就绪和同步时序契约替代位置回调或独立 fork。

**「启示」** 作者的核心结论是，硬件后端要在快速演进的上游中持续交付，关键不只是树外启动，而是把钩子放在仍能取得融合所需完整数据的最窄边界，并以治理和 CI 将临时补丁收敛为上游契约。作者也承认，Model Runner 中数据就绪与同步时序的契约化仍是未完成的问题。

**标签**: `#vLLM`, `#plugin architecture`, `#hardware backend`, `#LLM inference`, `#kernel fusion`

---
{% endraw %}
