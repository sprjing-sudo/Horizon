---
layout: default
title: "Horizon Summary: 2026-12-25 (EN)"
date: 2026-12-25
lang: en
---

{% raw %}
> From 28 items, 5 important content pieces were selected

---

**Technology News**
1. [Google reports root-execution backdoor in Debian anacron 2.3-46 to 2.3-53](#item-tech-news-1) ⭐️ 9.0/10
2. [vLLM v0.36.0 adds FP8/NVFP4 KV cache, Qwen4 MoE, attention backends](#item-tech-news-2) ⭐️ 7.0/10
3. [Freenet 1.0 released as Rust rewrite with WebAssembly architecture](#item-tech-news-3) ⭐️ 7.0/10
4. [ZeroTier Discloses Unauthorized Access, Advises Rebuilding Hosted Networks](#item-tech-news-4) ⭐️ 7.0/10

**Financial News**
1. [Goldman Sachs forecasts AI-driven memory costs will raise PC and phone prices through 2027](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Google reports root-execution backdoor in Debian anacron 2.3-46 to 2.3-53](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 9.0/10

Google security researchers say they found a backdoor in Debian&\#x27;s anacron package, in versions 2.3-46 through 2.3-53, that can run a specific 4 KB payload with root privileges. The code has reportedly been present since December 2025 and was hidden in a bug-fix change, according to the disclosure. The payload&\#x27;s contents are unknown and are suspected to be a loader for additional code. Google says it verified the backdoor locally and notified Debian on December 23; the report does not identify a fixed version.

telegram · zaihuapd · Dec 25, 04:40

**「Background」** Anacron is a Linux utility that runs scheduled jobs that were missed while a computer was switched off.

**「Impact」** Debian&\#x27;s security tracker identifies the issue as CVE-2026-159651 \(CVSS 7.0\) and says it is exploitable by a local user able to create /tmp content matching a specific SHA-256 hash; it lists 2.3-53.1 as the fixed version and notes that 2.3-50ubuntu1 in Ubuntu 26.10 is also affected. Administrators running affected anacron builds should upgrade to 2.3-53.1.

<details><summary>References</summary>
<ul>
<li><a href="https://cybersecuritynews.com/debian-anacron-backdoor/">Google Uncovers Year-Old Backdoor in Debian’s Anacron That ...</a></li>
<li><a href="https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html">Google Uncovers Linux Backdoor Hidden in Anacron Package...</a></li>
<li><a href="https://security-tracker.debian.org/tracker/CVE-2026-159651">CVE -2026-159651</a></li>

</ul>
</details>

**Tags**: `#security`, `#supply-chain`, `#Debian`, `#backdoor`, `#Linux`

---

<a id="item-tech-news-2"></a>
### [vLLM v0.36.0 adds FP8/NVFP4 KV cache, Qwen4 MoE, attention backends](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 7.0/10

vLLM v0.36.0 is a minor release covering 1,055 commits from 427 contributors, with broad model, attention/KV-cache, backend, and API changes. It adds native FP8-KV attention on NVIDIA Hopper SM90 through FlashAttention 4, an NVFP4 KV cache for full-attention layers paired with FP8 for sliding-window layers, and a CAKE attention backend, while expanding model coverage to Qwen4 MoE across NVIDIA, AMD ROCm, and Intel XPU plus multimodal and audio models including Molmo3 and Cohere Transcribe 2.0. The Rust frontend adds Anthropic \`/v1/messages\` and \`/v1/responses/render\` endpoints, beam search, and gRPC KV-cache event streaming. Release artifacts are available via PyPI and Docker with CUDA 13.2 as the default, alongside separate ROCm 10.1, CPU, and XPU builds; the CUDA 13.2 wheels use \`cp311-abi3\` tagging for x86\_64 and arm64.

github · khluu · Dec 25, 10:21

**「Background」** vLLM is an open-source LLM inference and serving engine that ships hardware-specific wheels and Docker images for NVIDIA CUDA, AMD ROCm, Intel XPU, and CPU. Its release notes group changes across model support, engine-core work such as attention and KV-cache optimization, frontend/API features, and packaging.

**「Deployment impact」** Teams on NVIDIA Hopper SM90 can enable native FP8-KV attention via FlashAttention 4, while upgrades on AMD, Intel XPU, or CPU require the corresponding v0.36.0 wheel index or Docker image because the default installation targets CUDA 13.2 and Python 3.14.

**Tags**: `#LLM inference`, `#vLLM`, `#KV cache`, `#Quantization`, `#Open source`

---

<a id="item-tech-news-3"></a>
### [Freenet 1.0 released as Rust rewrite with WebAssembly architecture](https://freenet.org/about/news/freenet-1-0/) ⭐️ 7.0/10

Freenet 1.0 has been released as a Rust rewrite of the decentralized peer-to-peer platform, using a WebAssembly-based architecture. The available announcement material does not provide supported-platform details, migration guidance from earlier versions, or benchmark results, so the practical effect on existing users and developers remains unclear.

hackernews · theanonymousone · Dec 25, 18:01 · [Discussion](https://news.ycombinator.com/item?id=51052051)

**「Background」** Freenet is a peer-to-peer platform for serverless, real-time decentralized applications, with WebAssembly contracts defining public application state and replica-merge semantics \(tool-2-3\). HN commenters note that today&\#x27;s Freenet is not the older Java-based project of the same name: the older project is now called Hyphanet, while the current Freenet was previously called Locutus and has been rebuilt in Rust.

**「Community discussion」** Commenters debated whether Freenet has a compelling advantage without strong anonymity, with one arguing that anonymity is inseparable from free speech and another asking what protects users from contributing compute to malicious actors. Others focused on technical friction, saying Freenet&\#x27;s bespoke WebAssembly ABI makes automatic toolchain support harder, and clarified the Hyphanet/Locutus naming history.

<details><summary>References</summary>
<ul>
<li><a href="https://freenet.org/pdf/freenet-whitepaper.pdf">Freenet A Peer-to-Peer Platform for Real-Time Decentralized ...</a></li>

</ul>
</details>

**Tags**: `#Freenet`, `#decentralized systems`, `#peer-to-peer`, `#WebAssembly`, `#Rust`

---

<a id="item-tech-news-4"></a>
### [ZeroTier Discloses Unauthorized Access, Advises Rebuilding Hosted Networks](https://status.zerotier.com/posts/details/PEAUZTB) ⭐️ 7.0/10

ZeroTier said it detected unauthorized access to its systems on December 21, 2026, with preliminary findings placing the activity between December 18 and 22. The company said internal networks, databases, and limited billing data were involved, and code repositories may also have been affected. It warned that hosted controller keys may have been exposed—potentially allowing network configuration changes—but said it cannot confirm access and has no evidence of tampering. ZeroTier advised users to create new networks and migrate devices, reset multifactor authentication, and watch for account anomalies.

telegram · zaihuapd · Dec 25, 04:13

**「Context」** Hosted controller keys are what ZeroTier Central uses to control a virtual network&\#x27;s configuration; if exposed, they could be used to alter that configuration. Because ZeroTier cannot yet confirm whether those keys were accessed, its notice treats existing hosted networks as potentially untrusted and directs users toward creating replacements rather than assuming the current setup is safe.

**「Practical Impact」** For organizations using ZeroTier&\#x27;s hosted controller, the advisory creates a migration task rather than a routine credential reset: it calls for new networks, device migration, MFA resets, and account monitoring. This is precautionary, since the company has not confirmed that the keys were accessed or that any tampering occurred.

**Tags**: `#security-incident`, `#ZeroTier`, `#network-security`, `#credential-compromise`, `#incident-response`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Goldman Sachs forecasts AI-driven memory costs will raise PC and phone prices through 2027](https://www.businessinsider.com/goldman-sachs-ai-inflation-computers-smartphones-prices-2026-12) ⭐️ 7.0/10

Goldman Sachs chief US economist David Mericle forecasts that AI data-center demand will keep memory costs elevated, pushing PC prices up about 10% and smartphone prices up about 5% by the end of 2027 while adding roughly 0.15 percentage point to US PCE inflation, a key inflation measure, over the next year.

telegram · zaihuapd · Dec 25, 06:03

**「Background」** Memory chip prices rose about 300% in 2026 as AI data centers increased demand for them, and Goldman expects those higher component costs to feed through to consumer electronics.

**Tags**: `#AI infrastructure`, `#consumer electronics`, `#inflation`, `#memory chips`, `#Goldman Sachs`

---
{% endraw %}
