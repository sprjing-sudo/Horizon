---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

{% raw %}
> 从 28 条内容中筛选出 5 条重要资讯。

---

**科技新闻**
1. [谷歌发现 Debian anacron 后门，可 root 权限运行代码](#item-tech-news-1) ⭐️ 9.0/10
2. [vLLM v0.36.0 发布：FP8/NVFP4 KV 缓存与多后端扩展](#item-tech-news-2) ⭐️ 7.0/10
3. [Freenet 1.0 发布：Rust 重写并采用 WebAssembly 架构](#item-tech-news-3) ⭐️ 7.0/10
4. [ZeroTier 披露系统遭未授权访问，建议重建网络并重置 MFA](#item-tech-news-4) ⭐️ 7.0/10

**财经新闻**
1. [高盛预计 AI 热潮推高硬件成本，2027 年底电脑价格或涨约 10%](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [谷歌发现 Debian anacron 后门，可 root 权限运行代码](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 9.0/10

谷歌安全团队称，在审计 Debian 软件包时发现 anacron 被植入后门，影响 2.3-46 至 2.3-53 版本；攻击者可借此以 root 权限运行一个 4 KB 载荷。该团队表示，后门自 2025 年 12 月起存在于一项错误修复代码中，载荷内容尚不明确，推测用于加载更多代码。团队已在本地验证该后门可用，并于 12 月 23 日通报 Debian。

telegram · zaihuapd · 12月25日 04:40

**「背景」** anacron 是 Linux 上用于补跑系统关机期间错过的计划任务的工具，该软件包由 Debian、Ubuntu 和 Kali Linux 等发行版采用。因此，一旦其代码被篡改，影响会波及这些发行版的用户。

**「影响」** 该事件已被分配为 CVE-2026-159651，CVSS 评分为 7.0；Debian 安全追踪页面称，能够创建 /tmp 内容并使其匹配特定 SHA-256 哈希的用户，可利用该后门执行本地代码。修复版本为 2.3-53.1，相关代码修改已在该版本中回退；Ubuntu 26.10 中的 2.3-50ubuntu1 也受影响，用户应升级到修复版本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/">Google finds year-old Anacron backdoor affecting Debian ...</a></li>
<li><a href="https://cybersecuritynews.com/debian-anacron-backdoor/">Google Uncovers Year-Old Backdoor in Debian’s Anacron That ...</a></li>
<li><a href="https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html">Google Uncovers Linux Backdoor Hidden in Anacron Package...</a></li>
<li><a href="https://security-tracker.debian.org/tracker/CVE-2026-159651">CVE -2026-159651</a></li>

</ul>
</details>

**标签**: `#security`, `#supply-chain`, `#Debian`, `#backdoor`, `#Linux`

---

<a id="item-tech-news-2"></a>
### [vLLM v0.36.0 发布：FP8/NVFP4 KV 缓存与多后端扩展](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 7.0/10

vLLM 发布 v0.36.0，包含 1,055 次提交和 427 名贡献者，新增 Qwen4 MoE 在 NVIDIA、AMD ROCm 与 Intel XPU 上的支持，以及 Molmo3、SigLIP2 NaFlex 和多款语音模型。引擎核心加入 Hopper SM90 上经 FlashAttention 4 的原生 FP8-KV attention、全注意力层 NVFP4 与滑动窗口层 FP8 组合的 KV 缓存、CAKE attention 后端，以及 XPU\_ATTN 和可扩展 KV Cache。Rust 前端新增 Anthropic \`/v1/messages\`、\`/v1/responses/render\`、beam search 和 gRPC KV cache 事件流等能力。发布说明列出了 NVIDIA 与 ROCm 的多项吞吐提升，但这些是项目方 changelog 中的报告，未附独立基准；交付物包括 PyPI 上的 CUDA 13.2 wheel，以及 ROCm 10.1、XPU、CPU 等 Docker 镜像。

github · khluu · 12月25日 10:21

**「背景」** vLLM 是开源的大语言模型推理服务引擎，通过为不同加速器选择 attention 后端并管理 KV 缓存来服务生成式模型。KV 缓存保存注意力计算所需的键值张量，而 FP8、NVFP4 等格式改变缓存中每个元素的表示，因此这类支持通常与特定 GPU 架构和 attention 内核绑定。

**「影响」** 对在 Hopper 上服务长上下文或高并发请求的团队，v0.36.0 提供了可评估启用的原生 FP8-KV attention 和混合 NVFP4/FP8 KV 缓存，但实际收益仍需自行压测。升级时还需按平台选择对应制品：PyPI 默认提供 CUDA 13.2 版本，ROCm 10.1 和 XPU 需使用单独索引或镜像。

**标签**: `#LLM inference`, `#vLLM`, `#KV cache`, `#Quantization`, `#Open source`

---

<a id="item-tech-news-3"></a>
### [Freenet 1.0 发布：Rust 重写并采用 WebAssembly 架构](https://freenet.org/about/news/freenet-1-0/) ⭐️ 7.0/10

Freenet 1.0 已发布，这是该去中心化点对点平台的 1.0 版本更新：项目改用 Rust 重写，并采用基于 WebAssembly 的架构。新版本面向希望构建去中心化应用的开发者；社区还澄清，它并非 2023 年前同名的旧 Freenet，旧项目现名 Hyphanet，而新项目此前叫 Locutus。

hackernews · theanonymousone · 12月25日 18:01 · [社区讨论](https://news.ycombinator.com/item?id=51052051)

**「背景」** 社区评论指出，这个 Freenet 与 2023 年以前同名的项目不同：旧项目现名 Hyphanet，而当前 Freenet 的前身是 Locutus；两者都由 Ian Clarke 发起，旧版以 Java 实现，新版则用 Rust 重写。根据项目白皮书，Freenet 面向实时去中心化应用，不依赖全局共识，其核心抽象是定义应用公共状态与副本合并规则的 WebAssembly“合约”。

**「影响」** 对于要在 Freenet 上部署应用的开发者，应用运行环境采用 WebAssembly，意味着需要生成兼容其宿主的 Wasm 模块；评论者指出各 Wasm 平台 ABI 并不统一，工具链难以自动适配类型良好的接口，可能增加额外适配工作。

**「社区讨论」** 主要争议集中在匿名性：一位评论者认为缺少强匿名性会让 Freenet 相对现有互联网失去独特价值，另一个关注点则是贡献算力时如何避免被恶意行为者利用。也有人澄清 Freenet 与 Hyphanet、Locutus 的谱系，并批评 Wasm 平台各自定制 ABI 给工具链带来的困难。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://freenet.org/pdf/freenet-whitepaper.pdf">Freenet A Peer-to-Peer Platform for Real-Time Decentralized ...</a></li>

</ul>
</details>

**标签**: `#Freenet`, `#decentralized systems`, `#peer-to-peer`, `#WebAssembly`, `#Rust`

---

<a id="item-tech-news-4"></a>
### [ZeroTier 披露系统遭未授权访问，建议重建网络并重置 MFA](https://status.zerotier.com/posts/details/PEAUZTB) ⭐️ 7.0/10

ZeroTier 称其系统遭未授权访问，公司已于 2026 年 12 月 21 日发现这一情况，初步认定访问发生在 12 月 18 日至 22 日。公司表示，内部网络、数据库和有限的账单数据可能受影响，代码仓库也可能被波及。ZeroTier 警告称，攻击者可能接触过托管控制器密钥，从而能篡改用户网络配置，但公司无法确认密钥是否确实被访问，也没有证据显示篡改已经发生。公司建议用户新建网络并迁移设备、重置多因素认证，并留意账户异常。

telegram · zaihuapd · 12月25日 04:13

**「背景」** 托管控制器密钥用于授权和管理 ZeroTier 的虚拟网络配置；一旦泄露，持有者可能修改网络设置。对于使用托管控制器的用户，网络配置的完整性因此与账户密码同样需要复核。

**「影响」** 受影响的用户需要重新配置网络设置并迁移现有设备，还应检查网络配置是否出现未经授权的变更。

**标签**: `#security-incident`, `#ZeroTier`, `#network-security`, `#credential-compromise`, `#incident-response`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [高盛预计 AI 热潮推高硬件成本，2027 年底电脑价格或涨约 10%](https://www.businessinsider.com/goldman-sachs-ai-inflation-computers-smartphones-prices-2026-12) ⭐️ 7.0/10

高盛首席美国经济学家 David Mericle 预计，AI 数据中心建设热潮将持续推高内存等零部件成本，到 2027 年底电脑价格将上涨约 10%，智能手机价格上涨约 5%。他预计，未来一年 AI 相关成本将使美国个人消费支出（PCE）通胀率额外增加约 0.15 个百分点。

telegram · zaihuapd · 12月25日 06:03

**「背景」** 高盛称，AI 数据中心对内存芯片等关键零部件的需求激增，已使内存价格在 2026 年上涨约 300%，这部分成本正在向电脑和智能手机传导。

**标签**: `#AI infrastructure`, `#consumer electronics`, `#inflation`, `#memory chips`, `#Goldman Sachs`

---
{% endraw %}
