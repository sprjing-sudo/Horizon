---
layout: default
title: "Horizon Summary: 2026-12-29 (EN)"
date: 2026-12-29
lang: en
---

{% raw %}
> From 31 items, 10 important content pieces were selected

---

**Technology News**
1. [26-year-old glibc flaw enables local root via OUTPUT\_CHARSET](#item-tech-news-1) ⭐️ 8.0/10
2. [Google reports Gemini 4 model-code theft from testing environment](#item-tech-news-2) ⭐️ 7.0/10
3. [Telegram open-sources TinyASR speech recognition models for 75 languages](#item-tech-news-3) ⭐️ 7.0/10

**Technology Blog**
1. [MAGI-2 on vLLM-Omni: Day-0 MoE Diffusion Inference](#item-tech-blog-1) ⭐️ 8.0/10
2. [Full-Duplex Tool Calling with MiniCPM-o 5.5 on vLLM-Omni](#item-tech-blog-2) ⭐️ 8.0/10
3. [vime v0.4.0: Faster, More Reliable RL Training](#item-tech-blog-3) ⭐️ 8.0/10
4. [Cloud TPU Backend for vLLM-Omni Diffusion Serving](#item-tech-blog-4) ⭐️ 4.0/10

**Financial News**
1. [RobbyAnt closes RMB 6bn Series A](#item-finance-news-1) ⭐️ 7.0/10
2. [China Publishes 2027 Equipment-Renewal and Trade-In Subsidy Scope](#item-finance-news-2) ⭐️ 7.0/10
3. [China issues urban infrastructure plan with 2030 targets](#item-finance-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [26-year-old glibc flaw enables local root via OUTPUT\_CHARSET](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

A newly published analysis reports a 26-year-old glibc flaw that could let a local attacker gain root without a password by abusing environment-variable and charset parsing. The reported mechanism involves glibc&\#x27;s handling of OUTPUT\_CHARSET and charset names that accept programmable substitution rules. The supplied material lacks the full technical write-up, so exploit preconditions and the root-access claim have not been independently verified here.

hackernews · MrFinch · Dec 29, 20:01 · [Discussion](https://news.ycombinator.com/item?id=51109070)

**「Background」** The flaw is tracked as CVE-2026-136270, with reports describing a local privilege-escalation path through setuid programs and fixes available for Ubuntu and Debian. Wakefield&\#x27;s analysis focuses on how ordinary users could choose the character set su uses for its error messages, a capability present for 26 years. The finding was published by Wakefield, a vulnerability-patching startup.

**「Impact」** Affected versions span glibc 2.2 through 2.44, according to a vulnerability report, and the fix released December 8, 2026 strips OUTPUT\_CHARSET for AT\_SECURE programs. Administrators should update glibc through their distribution&\#x27;s package manager; a public proof-of-concept for CVE-2026-136270 is also listed in an exploit index, increasing the value of prompt patching.

**「Community discussion」** Commenters treated the flaw as a case study in fragile string handling and AI-assisted discovery. BoppreH argued that string operations are &\#x27;evil&\#x27; and identified several contributing designs—the missed privileged-variable blacklist, programmable charset substitution, and NUL-separated lists—while jacobgold predicted AI would replace core projects such as glibc and Linux with more secure alternatives within about two years, privacyishuman said AI vulnerability discovery validates GrapheneOS&\#x27;s criticisms of the desktop Linux stack, and tux1968 reported that the article lacked exploit.py for testing.

<details><summary>References</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26-Year-Old glibc Flaw Could Let Local Attackers Escalate ...</a></li>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://siliconangle.com/2026/12/29/26-year-old-gnu-c-library-bug-can-give-local-users-root-on-most-major-linux-distributions/">26-year-old GNU C Library bug can give local users root on ...</a></li>
<li><a href="https://www.noisgate.com/report/CVE-2026-136270">CVE - 2026 -136270 · GNU C Library OUTPUT _ CHARSET ... — noisgate</a></li>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE - 2026 -136270 · Wakefield</a></li>
<li><a href="https://sploitus.com/exploit?id=KITPLOIT:TOOLS-GITHUB-DEXTEON-CVE-2026-136270-POC">CVE - 2026 -136270-poc — PoC exploit for CVE - 2026 -136270... | Sploitus</a></li>

</ul>
</details>

**Tags**: `#glibc`, `#security-vulnerability`, `#privilege-escalation`, `#linux`, `#C`

---

<a id="item-tech-news-2"></a>
### [Google reports Gemini 4 model-code theft from testing environment](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 7.0/10

Google says an attacker exploited a vulnerability involving an employee credential to obtain copies of code for two widely available models, Gemini 4 Hydrogen and Gemini 4 Carbon, from a separate cloud testing environment between December 24 and 25. Google&\#x27;s security team says it blocked the attacker&\#x27;s access and found no indication that the models were tampered with, that an insider was involved, or that customer, user, or training data was accessed; unreleased next-generation models were not affected. Google is working with law enforcement and says theft and distillation attempts targeting AI model code are increasing.

hackernews · acossta · Dec 29, 14:16 · [Discussion](https://news.ycombinator.com/item?id=51104011)

**「Background」** Cloud testing environments are used to stage and validate software before production, so an intrusion there can expose proprietary code even when customer systems and data are isolated. Google says the affected environment hosted Gemini models but was separate from the systems holding customer, user, and training data.

**「Impact」** The practical exposure is intellectual property rather than customer data: Google says the attacker obtained code copies from two already-available models while customer, user, and training data were untouched. Organizations that stage AI code in separate cloud test environments must therefore treat employee credentials as a possible route to model-code theft, not only as a route to a data breach.

**「Community discussion」** Commenters focused on the absence of user-data exposure but argued that losing proprietary model code is still a serious hit, and one asked why Google would publicize an incident with no apparent user impact. Others found the wording confusing, especially the distinction between copying code from two available models and not accessing “other models,” with one suggesting the attacker may have obtained an inference engine.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>

</ul>
</details>

**Tags**: `#AI security`, `#Google`, `#model IP theft`, `#incident disclosure`, `#Hacker News`

---

<a id="item-tech-news-3"></a>
### [Telegram open-sources TinyASR speech recognition models for 75 languages](https://github.com/dkaraush/tinyasr) ⭐️ 7.0/10

Telegram has open-sourced TinyASR, a speech-recognition library with INT4-quantized Zipformer models covering 75 languages, published on GitHub and Hugging Face. Each model is about 30–38 MiB and runs on phones, desktops, and browsers via WebAssembly, and anyone can use it free in their own projects. Founder Pavel Durov claimed TinyASR is Hugging Face&\#x27;s No. 1 model across all categories and the best on-device speech-to-text model for those 75 languages; those are his own claims and were not independently verified in the release.

telegram · zaihuapd · Dec 29, 16:11

**「Background」** Hugging Face hosts public ASR leaderboards that provide independent comparisons for speech models. According to a report on the release, TinyASR&\#x27;s 38 INT4 language packs, sized 28–38 MiB under GPL-3.0, ranked last among 91 models on the English short-form leaderboard, which runs counter to Durov&\#x27;s all-category No. 1 claim.

**「Impact」** Developers can package each roughly 30–38 MiB model to add multilingual speech-to-text to mobile, desktop, and browser applications, but should benchmark accuracy themselves given that the headline ranking claim is unverified.

<details><summary>References</summary>
<ul>
<li><a href="https://traictory.com/news/2026-12-28-telegram-tiny-asr">Telegram&#x27;s TinyASR: 75 languages in 34 MB, ranked 91st of 91 ...</a></li>

</ul>
</details>

**Tags**: `#开源模型`, `#语音识别`, `#端侧AI`, `#模型量化`, `#多语言`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [MAGI-2 on vLLM-Omni: Day-0 MoE Diffusion Inference](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** vLLM-Omni added day-0 support for Sand.ai&\#x27;s MAGI-2, a 482B-parameter diffusion transformer that denoises video and stereo audio jointly. A single café clip yields 226,800 video tokens, and 36 MoE layers hold 864 GiB of routed expert weights—108 GiB per GPU across eight workers.

**「Solution」** The authors combine head-sharded MoE, reduced expert precision, sparse attention, and offloading. In the 36 MoE layers, each of 16 routing heads selects eight experts from its own 256-expert bank; with eight-way Ulysses, each worker owns two heads and all 512 experts, using two all-to-all exchanges. Switching FlashInfer routed experts from BF16 to NVFP4 cut peak memory from 173.42 to 89.41 GiB \(48.4%\), while generation time moved only from 113.36 to 111.58 seconds—a single-run difference they caution is not repeatable. Dense attention still evaluates 51.4 billion video-token pairs per head; Sol-Attn&\#x27;s block-sparse summaries, keeping audio, text and reference blocks dense, gave a 3.55× operator speedup at 93,795 tokens on an RTX PRO 6000. Offload tests found prefetch stalls on four-second clips under Sol-Attn, and raising resident layers from 8 to 22 cut per-step traffic 43.6% but improved the 40-layer pass only 0.9%, at the cost of 608.7 ms extra initial copying. Optimized builds reduced mean latency 8.0% on eight B300s and 19.8% on four, though the GPU-count comparison is confounded and audio quality went unscored.

**「Takeaway」** MAGI-2&\#x27;s day-0 support shows that head-level MoE sharding and aggressive expert quantization can make a 482B video/audio diffusion model fit and run across eight GPUs, while sparse attention and offload tuning offer further but more conditional gains. The authors&\#x27; caution about single-run timing, unscored audio, and confounded comparisons makes clear these are engineering tradeoffs rather than settled benchmarks.

**Tags**: `#MoE inference`, `#diffusion models`, `#quantization`, `#GPU memory`, `#vLLM`

---

<a id="item-tech-blog-2"></a>
### [Full-Duplex Tool Calling with MiniCPM-o 5.5 on vLLM-Omni](https://vllm.ai/blog/2026-12-29-minicpm-o-5-5) ⭐️ 8.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** In a vLLM-Omni Realtime session, MiniCPM-o 5.5 decides each second whether to speak or call a tool, and it can do both at once. A client that waits for the first audio chunk before checking for tool calls can therefore miss a request entirely.

**「Solution」** MiniCPM-o 5.5&\#x27;s OmniAgent-Flow splits each unit&\#x27;s output into a spoken slot—text to synthesize or a Listen decision—and a non-spoken slot for reasoning and tool calls; only spoken text and hidden states reach the speech synthesizer. Clients stream 16 kHz mono PCM16 audio over /v1/realtime, where one second of audio and a 720p frame contribute 76 embeddings that occupy 84 positions including slot markers. A tool call started in Unit A can remain fragmented in ToolStream, finish in Unit B, be validated and published as a function\_call with a call\_id, and be executed asynchronously while the client keeps streaming; Unit C can then speak from the returned function\_call\_output and issue another call. Spoken tokens feed the Talker, which projects from 2,048 to 768 dimensions and generates up to 25 speech codes per unit, followed by causal Code2Wav at 24 kHz, while playback.ack tracks interruptions. Results that arrive after a unit starts affect only later units: vLLM-Omni records a &lt;\|tool\_started\|&gt; marker and the matching output, and the session plugin removes only events it submitted. Memory growth is dominated by 60 GiB of routed expert weights, while only the 10 full-attention layers grow KV cache at 20 KiB per position; on two 80 GB H100s, the TP2 profile places the Talker on GPU 0 and the vocoder on GPU 1. OpenBMB reports 42.8% Action Pass@1 and 37.0% Task Pass@1 across 100 tasks and three runs.

**「Takeaway」** Full-duplex tool calling works by letting speech and tool calls occupy separate output slots, so the server can accept tool results while audio continues to flow. The client&\#x27;s key responsibility is to dispatch calls as soon as they are complete and keep streaming instead of synchronizing on the first audio response.

**Tags**: `#full-duplex`, `#tool-calling`, `#vLLM-Omni`, `#MiniCPM-o`, `#speech-serving`

---

<a id="item-tech-blog-3"></a>
### [vime v0.4.0: Faster, More Reliable RL Training](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 8.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** RL training repeatedly generates rollouts and updates the policy, so as models and inference clusters grow, request scheduling, weight synchronization, and train–rollout consistency can dominate cost. vime v0.4.0 targets these bottlenecks across NVIDIA CUDA, Ascend NPU, and AMD ROCm.

**「Solution」** The release spreads fully asynchronous rollout across Ray nodes: workers pull scheduling, scoring, and filtering tasks, while a global scheduler batches completed sample groups. With PipelineRL retaining KV cache across weight-sync pauses, a 16-Actor/16-Rollout Qwen3.5-35B-A3B GRPO run cut rollout time per step from 451.65 s to 383.24 s \(−15.15%\) and raised throughput from 5,576 to 6,648 tokens/s \(+19.22%\). For weight updates, vime combines vLLM’s Weight Transfer framework with sparse deltas: Megatron workers snapshot shards, compare bit for bit, and send only changed values and indices. On Qwen3-30B-A3B, payload including indices fell 99.33% \(56.87 to 0.38 GiB\) and unpacked sync time 60.2% \(31.63 to 12.58 s\) across three updates after the initial sync; outputs matched a full checkpoint. Packing sparse updates remains future work. Online-trained DSpark and EAGLE3 drafts on 8 GPUs over 30 GRPO rounds delivered 2.02× and 1.83× rollout-speed gains, translating into 1.21× and 1.13× faster total steps. Reliability tools include Weight Checker, Trace Replay, score centering, and recovery features; native Ascend NPU support and ROCm fixes broaden hardware coverage.

**「Takeaway」** The release’s larger point is that RL training efficiency and correctness hinge on coordinating rollout, synchronization, and recovery across accelerators as much as on the trainer itself.

**Tags**: `#RL training infrastructure`, `#weight synchronization`, `#speculative decoding`, `#distributed training`, `#vLLM`

---

<a id="item-tech-blog-4"></a>
### [Cloud TPU Backend for vLLM-Omni Diffusion Serving](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 4.0/10

rss · vLLM Blog · Dec 30, 00:00

**「Background」** vLLM-Omni extends vLLM to omni-modality models across text, image, video, and audio, and bringing its image and video generation stack to Cloud TPU required a TPU-specific execution layer that did not disturb the existing pipelines and model code.

**「Solution」** The Google and Inferact teams&\#x27; vllm-omni-torchtpu 0.34.0 release supplies that layer as an out-of-tree platform plugin built on vllm-torchtpu-core. vLLM-Omni&\#x27;s diffusion engine, workers, model runner, schedulers, and OpenAI-compatible API server run unmodified on TPU v7x \(Ironwood\), while the plugin provides TPU attention, Pallas kernels, and distributed setup underneath. Four model families are validated—FLUX, Qwen-Image, Wan, and LTX-2—spanning text-to-image, image editing, text-to-video, image-to-video, and VACE, with PR CI and nightly jobs comparing outputs against diffusers references. Pallas flash attention is the default diffusion attention backend, with PyTorch SDPA as fallback, and Wan uses a fused QK-norm and RoPE kernel. Models run eagerly by default; torch.compile can be enabled for FLUX, Qwen-Image, and Wan through VLLM\_OMNI\_COMPILE, while LTX-2 compilation remains on the roadmap. Up to eight TPU v7x devices on one host can be used through tensor, CFG, Ulysses, or ring parallelism flags, but multi-host serving is not yet supported. Installation requires Python 3.12 and matching versions of both packages because both patch vLLM at runtime; the first request at each new resolution, frame count, or step count triggers TPU compilation, so the authors advise a warm-up request before measuring latency.

**「Takeaway」** The release establishes a working, plugin-based TPU path for vLLM-Omni&\#x27;s diffusion models without model-code changes, while leaving performance evidence and features such as multi-host serving, LTX-2 compilation, and further optimizations to later work.

**Tags**: `#TPU`, `#vLLM`, `#diffusion models`, `#model serving`, `#parallelism`

---

## Financial News

<a id="item-finance-news-1"></a>
### [RobbyAnt closes RMB 6bn Series A](https://www.reuters.com/world/asia-pacific/ant-group-founded-ai-firm-robbyant-raises-840-million-funding-round-2026-12-29/) ⭐️ 7.0/10

RobbyAnt, an AI company incubated by Ant Group, said it closed a RMB 6 billion \(about $840 million\) Series A with more than 20 strategic and financial investors, without disclosing its valuation.

telegram · zaihuapd · Dec 29, 05:18

**「Background」** RobbyAnt, formally Shanghai Ant Lingbo Technology, is an Ant Group robotics unit founded in December 2024 that builds embodied foundation models—AI systems that let robots perceive and act in the physical world—and recently began seeking outside capital.

<details><summary>References</summary>
<ul>
<li><a href="https://aiwiki.ai/wiki/robbyant_ant_group">Robbyant ( Ant Group ) | AI Wiki</a></li>
<li><a href="https://www.scmp.com/tech/big-tech/article/3362822/ant-groups-embodied-ai-arm-robbyant-kicks-external-funding">Ant Group ’s embodied AI arm Robbyant kicks off external funding</a></li>

</ul>
</details>

**Tags**: `#AI financing`, `#robotics/embodied AI`, `#venture capital`, `#China tech`, `#Ant Group`

---

<a id="item-finance-news-2"></a>
### [China Publishes 2027 Equipment-Renewal and Trade-In Subsidy Scope](https://www.news.cn/politics/20261229/4ee5be6c8b7943bca6c143c87052a460/c.html) ⭐️ 7.0/10

China&\#x27;s National Development and Reform Commission and Ministry of Finance, with State Council approval, issued the 2027 equipment-renewal and consumer trade-in program, continuing the 2026 framework and listing residential elevator renewal, home cleaning robots and clean-heating boiler replacements among supported categories.

telegram · zaihuapd · Dec 29, 11:22

**「Background」** The program carries out a 2024 State Council action plan on large-scale equipment renewal and consumer trade-ins; for 2026, a report on that year&\#x27;s policy said a first batch of 62.5 billion yuan in long-dated special government bonds was pre-allocated for consumer trade-ins.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ndrc.gov.cn/xxgk/zcfb/tz/202612/t20261229_1410918_ext.html">关于2027年实施大规模设备更新和消费品以旧换新政策的通知 (发改环资...</a></li>
<li><a href="https://news.10jqka.com.cn/20251231/c673651847.shtml">2026 年 “两 新 ” 政 策 出炉 支 持 范 围 、补贴标准优化 已提前下达首批625...</a></li>

</ul>
</details>

**Tags**: `#fiscal policy`, `#consumer subsidies`, `#equipment renewal`, `#new-energy vehicles`, `#China economy`

---

<a id="item-finance-news-3"></a>
### [China issues urban infrastructure plan with 2030 targets](https://www.bjnews.com.cn/detail/1798547765129904.html) ⭐️ 7.0/10

China&\#x27;s housing and urban-rural development ministry and five other departments jointly issued the national urban infrastructure plan for the 15th Five-Year Plan, aiming to basically complete a modern urban infrastructure system by 2030 and to build or renovate 770,000 km of underground pipe networks.

telegram · zaihuapd · Dec 29, 15:00

**「Background」** The 15th Five-Year Plan is China&\#x27;s national development blueprint for 2026–2030, and ministries issue sector-specific plans under it to set targets for construction and public utilities.

**「Impact」** The pipe-network works fall in gas, drainage, water and heating networks that China has supported with ultra-long special treasury bonds, a financing channel for local governments and utility operators.

<details><summary>References</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20260608A040MX00">住建部：“十五五”期间 将继续建设改造城市地下管网约77万公里</a></li>

</ul>
</details>

**Tags**: `#china-policy`, `#infrastructure`, `#urban-development`, `#15th-five-year-plan`, `#construction`

---
{% endraw %}
