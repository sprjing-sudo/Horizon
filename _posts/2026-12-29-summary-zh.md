---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

{% raw %}
> 从 31 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [26 年旧 glibc 漏洞可让本地用户免密获得 root](#item-tech-news-1) ⭐️ 8.0/10
2. [谷歌确认测试环境遭入侵，两款 Gemini 4 模型代码被复制](#item-tech-news-2) ⭐️ 7.0/10
3. [Telegram 开源 TinyASR 语音识别模型，覆盖 75 种语言](#item-tech-news-3) ⭐️ 7.0/10

**科技博客**
1. [MAGI-2 的 vLLM-Omni 首日支持与推理优化](#item-tech-blog-1) ⭐️ 8.0/10
2. [MiniCPM-o 5.5 全双工工具调用解析](#item-tech-blog-2) ⭐️ 8.0/10
3. [vime v0.4.0：跨硬件的 RL 训练效率与可靠性](#item-tech-blog-3) ⭐️ 8.0/10
4. [vLLM-Omni 推出 Cloud TPU 后端](#item-tech-blog-4) ⭐️ 4.0/10

**财经新闻**
1. [蚂蚁系 AI 公司 RobbyAnt 完成 60 亿元 A 轮融资](#item-finance-news-1) ⭐️ 7.0/10
2. [2027 年设备更新与以旧换新政策公布：住宅电梯更新、清洁机器人纳入支持范围](#item-finance-news-2) ⭐️ 7.0/10
3. [六部门印发城市基础设施建设“十五五”规划，2030 年基本建成现代化体系](#item-finance-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [26 年旧 glibc 漏洞可让本地用户免密获得 root](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

一项新公开的研究披露，glibc 中长期潜伏的一个本地提权漏洞可让普通用户通过操纵环境变量与字符集解析逻辑获得 root 权限。问题出在字符串处理路径，而非单一的内存破坏缺陷；攻击者可借此影响特权程序的解析行为。完整受影响范围和利用前提仍需结合技术报告与厂商公告判断。

hackernews · MrFinch · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**「背景」** 在 Linux 中，su 等 setuid 程序以 AT\_SECURE 模式运行，通常会清理或限制继承的环境变量，以防调用者通过环境配置影响特权代码。外部报道将该缺陷编号为 CVE-2026-136270，并指出 glibc 在安全执行模式下仍处理 OUTPUT\_CHARSET 等字符集相关环境变量；该入口正是既有环境变量防护未覆盖的路径。

**「影响」** 公开漏洞信息显示，glibc 2.2 至 2.44 受影响，修复于 2026 年 12 月 8 日发布，修法是在 AT\_SECURE 程序中剥离 OUTPUT\_CHARSET。管理员应通过发行版包管理器更新 glibc，因为绕过点位于运行时库对环境变量的处理，而不在单个应用的输入校验。

**「社区讨论」** BoppreH 认为，问题不是单点失误，而是多层字符串设计叠加：环境变量黑名单遗漏 OUTPUT\_CHARSET、字符集名称可携带替换规则、未知选项被忽略，以及 NUL 分隔和编码后的长度计算变化。另有评论者 tux1968 表示，文中未提供 exploit.py，因此无法自行验证利用是否在其环境中可用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26-Year-Old glibc Flaw Could Let Local Attackers Escalate ...</a></li>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://www.noisgate.com/report/CVE-2026-136270">CVE - 2026 -136270 · GNU C Library OUTPUT _ CHARSET ... — noisgate</a></li>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE - 2026 -136270 · Wakefield</a></li>
<li><a href="https://sploitus.com/exploit?id=KITPLOIT:TOOLS-GITHUB-DEXTEON-CVE-2026-136270-POC">CVE - 2026 -136270-poc — PoC exploit for CVE - 2026 -136270... | Sploitus</a></li>

</ul>
</details>

**标签**: `#glibc`, `#security-vulnerability`, `#privilege-escalation`, `#linux`, `#C`

---

<a id="item-tech-news-2"></a>
### [谷歌确认测试环境遭入侵，两款 Gemini 4 模型代码被复制](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 7.0/10

谷歌确认，12 月 24 日至 25 日，其一个托管 Gemini 模型的独立云测试环境遭到网络入侵，攻击者利用与员工凭据相关的漏洞，获取了 Gemini 4 Hydrogen 和 Gemini 4 Carbon 两款广泛提供模型的代码副本。谷歌安全团队已阻断攻击者对测试环境的访问，并表示没有迹象显示模型被篡改或存在内部人员参与，客户与用户数据、训练数据均未遭未授权访问，未发布的下一代模型也未被触及。谷歌正与执法部门合作调查，并称针对 AI 公司模型代码的窃取和蒸馏尝试持续增多。该披露目前仅来自谷歌自身声明，具体被复制的“代码”范围以及是否涉及权重仍不清楚。

hackernews · acossta · 12月29日 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**「背景」** 谷歌将承载 Gemini 模型的测试环境与生产环境分开运行，本次事件发生在这样一个独立的云测试环境中；谷歌称攻击的入口是与员工凭据相关的漏洞。谷歌同时表示，针对 AI 公司模型代码的窃取与蒸馏尝试正在增多，并把此次事件放在这一背景下来描述。

**「影响」** 按谷歌的说法，攻击者带走的是 Gemini 4 Hydrogen 和 Gemini 4 Carbon 的代码副本。谷歌表示，安全团队已经阻断攻击者进入测试环境，并称相关模型未被篡改、客户和用户数据未被访问。谷歌把此事归因于员工凭据相关漏洞。因此，依赖类似凭据机制访问模型的测试或开发环境的组织，需要审查这类访问路径。谷歌还称，正与执法部门合作调查。

**「社区讨论」** 有评论者（gabriela\_c）指出，谷歌博客一方面说攻击者获取的是“两款已广泛提供模型的代码副本”，另一方面又说没有迹象表明攻击者访问了“其他模型”，因此难以判断被拿走的是推理引擎之类的代码，还是模型权重。giwook 则质疑谷歌为何主动公开一起未影响用户数据的事件。ljoshua 一方面肯定谷歌安全团队过往的记录，另一方面也借此提出警示。gnfargbl 把此事放在前沿实验室与开放权重模型之间的争论中来看，并提到外界怀疑开放权重模型会通过提取前沿模型权重来追赶。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>
<li><a href="https://thehackernews.com/2026/12/google-confirms-hackers-stole-gemini-4.html">Google Confirms Hackers Stole Gemini 4 AI Model Code in...</a></li>

</ul>
</details>

**标签**: `#AI security`, `#Google`, `#model IP theft`, `#incident disclosure`, `#Hacker News`

---

<a id="item-tech-news-3"></a>
### [Telegram 开源 TinyASR 语音识别模型，覆盖 75 种语言](https://github.com/dkaraush/tinyasr) ⭐️ 7.0/10

Telegram 已在 GitHub 和 Hugging Face 开源语音识别库 tinyasr，其中包含覆盖 75 种语言的 INT4 量化 Zipformer 模型，单个模型约 30–38 MiB。模型可在手机、电脑和浏览器（WebAssembly）上运行，发布方称任何人都可免费用于自己的项目。创始人 Pavel Durov 称 TinyASR 是 Hugging Face 全类别排名第一的模型，也是 75 种语言中最好的端侧语音转文字模型；这些排名和“最好”的说法属于其单方表述，尚未经独立验证。

telegram · zaihuapd · 12月29日 16:11

**「背景」** TinyASR 的 GitHub 仓库说明将其定位为轻量语音识别库及一批量化 INT4 模型，目标是在约 30–38 MiB 的单模型体积下为 75 种语言提供多语言 ASR，并覆盖移动端、桌面端和浏览器（WebAssembly）。第三方报道则称，Hugging Face 的英语短音频榜单将 TinyASR 排在末位，与“全类别第一”的说法并不一致。

**「影响」** 对需要在离线或低带宽环境部署多语言识别的开发者，单个模型约 30–38 MiB 的体积和 WebAssembly 支持可减少对云端上传的依赖；但在选型时，应针对目标语言自行测试，不能把未经验证的排名说法当作性能保证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/dkaraush/tinyasr">GitHub - dkaraush/tinyasr: Lightweight speech recognition ...</a></li>
<li><a href="https://traictory.com/news/2026-12-28-telegram-tiny-asr">Telegram&#x27;s TinyASR: 75 languages in 34 MB, ranked 91st of 91 ...</a></li>

</ul>
</details>

**标签**: `#开源模型`, `#语音识别`, `#端侧AI`, `#模型量化`, `#多语言`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [MAGI-2 的 vLLM-Omni 首日支持与推理优化](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** MAGI-2 是 Sand.ai 的 482B 参数扩散 Transformer，可联合生成视频与立体声，vLLM-Omni 为其提供首日支持。其超大规模 MoE 路由、数十万级视频 token 和显存占用，使朴素实现难以直接运行。

**「方案」** 作者将 36 个 MoE 层按 16 个路由头切分：在 8 路 Ulysses 下，每个 worker 持有 2 个头及其 512 个专家，通过两次 all-to-all 交换激活，使每头每 token 的通信载荷保持为 512 维向量。专家计算交由 FlashInfer 按专家聚类 token。在 B300 上将路由专家从 BF16 降至 NVFP4 后，峰值显存由 173.42 GiB 降至 89.41 GiB，生成时间 113.36→111.58 秒，但 RGB 误差升至 7.23，且作者强调仅单次计时，不能据此认定稳定加速，也未评估音频质量与口型同步。针对 226,800 个视频 token 的稠密注意力，Sol-Attn 以 64-token 块估计重要性，并保持音频、文本和参考块双向稠密；在 93,795 token 时，RTX PRO 6000 和 RTX 5090 分别获得 3.55×和 3.31×加速。预取诊断中，H100 上的 Sol-Attn 使 4 秒片段服务时间从 62.16 降至 39.81 秒，10 秒片段从 263.30 降至 141.90 秒；B200 上将驻留层从 8 增至 22 虽减少 43.6%权重流量，却因初始拷贝增加 608.7 ms，单步仅快 16.9 ms。B300 八卡优化版中位时间 131.12→120.57 秒，四卡 306.87→246.03 秒，但布局随卡数改变，不能单独归因于 GPU 翻倍。

**「启示」** 作者表明，超大 MoE 扩散模型的可用性依赖专家切分、低精度、稀疏注意力与 offload 的协同，而非单一内核；这些优化会改变输出且收益受负载和布局影响，应以端到端结果和保真度验证为准。

**标签**: `#MoE inference`, `#diffusion models`, `#quantization`, `#GPU memory`, `#vLLM`

---

<a id="item-tech-blog-2"></a>
### [MiniCPM-o 5.5 全双工工具调用解析](https://vllm.ai/blog/2026-12-29-minicpm-o-5-5) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** 实时语音会话中，模型每秒都要同时判断“是否说话”和“是否调用工具”；如果客户端等到首个音频块才检查调用，就可能彻底漏掉请求。vLLM-Omni 的 Realtime 会话让 MiniCPM-o 5.5 支持这种并行，但其槽位协议、结果时序与资源代价需要明确。

**「方案」** 核心机制是 OmniAgent-Flow 将每个一秒输入单元的 Thinker 输出拆成“说槽”和“非说槽”：说槽先决定 Speak/Listen 并生成待合成文本，非说槽再处理推理和工具调用，且只有说槽的文本及隐状态进入语音合成。工具调用可跨单元接力，非说槽在聆听和说话时的默认预算分别为 45 和 25 token，未完成的片段由 ToolStream 带到下一单元；服务器收齐后按会话声明的 JSON Schema 校验，分配 call\_id 并发出 function\_call，客户端异步执行并以同一 call\_id 回传结果。时序上，若结果在下一输入单元提交前抵达，Thinker 可把它与新音频一起读取，据此回复并发起第二次调用；否则结果只能影响更晚的单元，无法改写已生成的语音。语音侧，Talker 把说槽隐状态从 2048 维投影到 768 维，每单元生成最多 25 个语音码，Code2Wav 从首批 13 码启动并保留 3 码前瞻，经 HiFT 输出 24 kHz PCM，客户端用 playback.ack 反馈播放进度。资源方面，40 层 MoE 骨干只有 10 层全注意力随位置增长 KV 缓存，在每秒一帧 720p 时一分钟媒体嵌入约增加 4560 个位置、估算约 89 MiB KV，但路由专家权重本身约 60 GiB，因此双 80 GB H100 需显式启用 TP2 并行。

**「启示」** 全双工工具调用的关键在于把“说”与“想/调用”解耦为槽位，并严格控制调用 ID、结果到达时机及缓存与权重开销；客户端也必须持续推流、异步执行，并接受结果只能影响未来语音的因果约束。

**标签**: `#full-duplex`, `#tool-calling`, `#vLLM-Omni`, `#MiniCPM-o`, `#speech-serving`

---

<a id="item-tech-blog-3"></a>
### [vime v0.4.0：跨硬件的 RL 训练效率与可靠性](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** 随着模型与推理集群扩大，RL 训练中的 rollout 调度、策略权重同步和生成速度成为端到端瓶颈，单 worker 调度与每次全量同步已难以支撑。

**「方案」** vime v0.4.0 把完全异步 rollout 扩展到多节点：Ray 节点并行调度、评分和过滤请求，全局调度器用已完成样本组装批次；PipelineRL 在权重同步时暂停解码并保留 KV cache，避免重算长响应前缀。作者报告在 2×16 NPU 的 Qwen3.5-35B-A3B GRPO 测试中，每步 rollout 由 451.65 s 降至 383.24 s，端到端吞吐提升 19.22%。权重更新通过 vLLM 原生 Weight Transfer 解耦 HTTP 协调与张量传输；稀疏增量同步按位比较本地分片，仅发送变化值和索引，在 Qwen3-30B-A3B 上把载荷从 56.87 GiB 降至 0.38 GiB、同步时间从 31.63 s 降至 12.58 s（禁用打包），输出与全量检查点一致，但当前仍未打包传输。在线投机解码让 DSpark/EAGLE3 草稿模型随策略训练并热更新到 vLLM；8 GPU 上 DSpark 使 rollout 提速 2.02 倍、整步训练提速 1.21 倍。另有 Weight Checker、Trace Replay、中断恢复，以及 Ascend NPU 原生支持和 ROCm 改进。

**「启示」** 作者的经验表明，RL 训练效率的瓶颈常在 rollout 调度、权重同步与推理协同；异步化、稀疏更新和在线适配可在多硬件上提升训练吞吐与可靠性，但基准为作者自报，且尚未充分利用打包等优化。

**标签**: `#RL training infrastructure`, `#weight synchronization`, `#speculative decoding`, `#distributed training`, `#vLLM`

---

<a id="item-tech-blog-4"></a>
### [vLLM-Omni 推出 Cloud TPU 后端](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 4.0/10

rss · vLLM Blog · 12月30日 00:00

**「背景」** vLLM-Omni 将 vLLM 扩展到文本、图像、视频和音频等多模态模型，而要让图像与视频生成流水线在 Cloud TPU 上运行，需要补充 TPU 专属的底层支持。作者称，新后端建立在 2026 年 10 月发布的 vllm-torchtpu 之上。

**「方案」** 此次发布的 vllm-omni-torchtpu 0.34.0 是 vLLM-Omni 的树外平台插件，位于 vllm-torchtpu-core 之上；安装后会被自动识别，使扩散引擎、worker、模型运行器、调度器和 OpenAI 兼容 API 服务无需修改即可在 TPU v7x（Ironwood）上运行。首版验证了 FLUX、Qwen-Image、Wan 和 LTX-2 四个图像/视频模型家族，加速手段包括默认的 Pallas flash attention（PyTorch SDPA 为回退）以及 Wan 的融合 QK-norm/RoPE 内核。模型默认以 eager 模式运行，可通过 VLLM\_OMNI\_COMPILE 为 FLUX、Qwen-Image 和 Wan 启用 torch.compile，LTX-2 尚在路线图中。并行支持 TP、CFG、Ulysses 和 ring attention，单台 v7x 主机最多可扩展至 8 个设备，但尚不支持多主机。安装需 Python 3.12，且 vllm-torchtpu 与 vllm-omni-torchtpu 必须同版本，因为二者都会在运行时修补 vLLM；此外，每次出现新的分辨率、帧数或步数，首个请求都会触发 TPU 编译，作者建议先发送预热请求。CI 和 nightly 任务会将输出与 diffusers 参考结果比对，但文章未给出延迟或吞吐数据。

**「启示」** 该插件为 TPU 上的多模态生成服务提供了可用的基础层和明确的模型覆盖范围，但当前仍局限于单主机，且缺少实测性能与取舍分析；多主机、缓存和 FP8 等能力仍待后续路线图补齐。

**标签**: `#TPU`, `#vLLM`, `#diffusion models`, `#model serving`, `#parallelism`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [蚂蚁系 AI 公司 RobbyAnt 完成 60 亿元 A 轮融资](https://www.reuters.com/world/asia-pacific/ant-group-founded-ai-firm-robbyant-raises-840-million-funding-round-2026-12-29/) ⭐️ 7.0/10

蚂蚁集团孵化的 AI 公司 RobbyAnt 12 月 29 日宣布完成 60 亿元人民币（约 8.4 亿美元）A 轮融资，20 多家战略和财务投资方参与，未披露估值，资金将用于进一步开发具身原生基础模型并加快商业化部署。

telegram · zaihuapd · 12月29日 05:18

**「背景」** RobbyAnt 成立于 2024 年 12 月，是蚂蚁集团旗下具身智能公司，此前已启动外部融资；具身智能指让 AI 通过机器人等实体在物理世界中感知和行动的技术方向。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.scmp.com/tech/big-tech/article/3362822/ant-groups-embodied-ai-arm-robbyant-kicks-external-funding">Ant Group ’s embodied AI arm Robbyant kicks off external funding</a></li>

</ul>
</details>

**标签**: `#AI financing`, `#robotics/embodied AI`, `#venture capital`, `#China tech`, `#Ant Group`

---

<a id="item-finance-news-2"></a>
### [2027 年设备更新与以旧换新政策公布：住宅电梯更新、清洁机器人纳入支持范围](https://www.news.cn/politics/20261229/4ee5be6c8b7943bca6c143c87052a460/c.html) ⭐️ 7.0/10

国家发展改革委、财政部经国务院同意印发通知，部署 2027 年大规模设备更新和消费品以旧换新政策，总体延续 2026 年的支持内容。消费品方面将家庭清洁机器人购置、厨房燃气安防配件和卫生间适老化改造等纳入支持，设备更新方面包括住宅电梯更新和老旧小区加装电梯，通知未公布补贴标准或资金规模。

telegram · zaihuapd · 12月29日 11:22

**「背景」** 这项政策源自 2024 年国务院印发的《推动大规模设备更新和消费品以旧换新行动方案》，之后由发展改革委、财政部按年度印发通知部署实施。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ndrc.gov.cn/xxgk/zcfb/tz/202612/t20261229_1410918_ext.html">关于2027年实施大规模设备更新和消费品以旧换新政策的通知 (发改环资...</a></li>

</ul>
</details>

**标签**: `#fiscal policy`, `#consumer subsidies`, `#equipment renewal`, `#new-energy vehicles`, `#China economy`

---

<a id="item-finance-news-3"></a>
### [六部门印发城市基础设施建设“十五五”规划，2030 年基本建成现代化体系](https://www.bjnews.com.cn/detail/1798547765129904.html) ⭐️ 7.0/10

住房城乡建设部等六部门联合印发《全国城市基础设施建设“十五五”规划》，提出到 2030 年基本建成系统完备、高效实用、智能绿色、安全可靠的现代化城市基础设施体系，其中明确建设改造地下管网 77 万公里。

telegram · zaihuapd · 12月29日 15:00

**「背景」** “十五五”规划期覆盖 2026 年至 2030 年，2030 年因此是该五年规划收官时的阶段性节点；除地下管网外，规划还把综合交通和停车设施、供水供热、无障碍适老化设施以及燃气、排水防涝和道路桥梁安全韧性列为补短板重点。

**「影响」** 城市燃气、排水、供水、供热等管网施工与运营企业将面对更大的项目建设改造需求；按照相关部门 2026 年 6 月的介绍，这类地下管网建设改造此前已纳入超长期特别国债支持范围。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20260608A040MX00">住建部：“十五五”期间 将继续建设改造城市地下管网约77万公里</a></li>

</ul>
</details>

**标签**: `#china-policy`, `#infrastructure`, `#urban-development`, `#15th-five-year-plan`, `#construction`

---
{% endraw %}
