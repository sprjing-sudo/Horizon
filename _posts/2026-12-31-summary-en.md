---
layout: default
title: "Horizon Summary: 2026-12-31 (EN)"
date: 2026-12-31
lang: en
---

{% raw %}
> From 31 items, 9 important content pieces were selected

---

**Technology News**
1. [River-1-Base: 2.66T-parameter open-weight base model released](#item-tech-news-1) ⭐️ 8.0/10
2. [Researcher Alleges Claude Desktop Sent Plaintext Chat Titles to Sift](#item-tech-news-2) ⭐️ 8.0/10
3. [Grok 5 Reportedly a 1.8T-Parameter Looped Transformer](#item-tech-news-3) ⭐️ 8.0/10
4. [Report: Codex desktop uploaded untracked local files despite opt-out](#item-tech-news-4) ⭐️ 7.0/10
5. [Brendan Gregg Publishes &\#x27;Performance Prompts&\#x27; for LLM Performance Work](#item-tech-news-5) ⭐️ 7.0/10
6. [LLM agent loop writes quines in 9,502 programming languages](#item-tech-news-6) ⭐️ 7.0/10
7. [Five US Agencies Urge Faster Post-Quantum Migration, NIST Sets 2027 Cutoff](#item-tech-news-7) ⭐️ 7.0/10
8. [ReconX finds DarkSword and Coruna iPhone attack tools on 2,000+ websites](#item-tech-news-8) ⭐️ 7.0/10

**Financial News**
1. [Trump signs law barring Chinese-linked cars from US market until at least 2042](#item-finance-news-1) ⭐️ 9.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [River-1-Base: 2.66T-parameter open-weight base model released](https://river.ai/river-1-base) ⭐️ 8.0/10

River AI has published River-1-Base, an open-weight base model reported to have 2.66 trillion parameters. The supplied material gives no benchmark results, architecture details, or license terms, so the scale claim cannot be independently assessed from the thread. Commenters also discuss River&\#x27;s offer to provide Kimi 3.1 Pro and DeepSeek V4.1 Flash at no cost to users who share their model traces.

hackernews · jasondavies · Dec 31, 18:35 · [Discussion](https://news.ycombinator.com/item?id=51136885)

**「Background」** River&\#x27;s release page describes River-1-Base as a 2.66-trillion-parameter foundation model that activates 52.8B parameters per token with a native 1M-token context \(tool-1-1\). Its Hugging Face listing says the checkpoint is pretrained and not instruction-tuned or chat-tuned \(tool-1-3\); River says a four-person team trained it in roughly 60 days on 2,304 Nvidia GB300 GPUs \(tool-3-3\).

**「Impact」** Teams that might use River-1-Base still need to verify its capability and license terms, because the supplied material does not include benchmark results or licensing details; one commenter advised downloading the weights before any future access requirements change.

**「Community discussion」** Commenters questioned whether the model was produced by distilling Chinese models and then undercutting them, and whether 2.66T parameters makes it the largest open-weight model available. One user said the trace-sharing deal is a reasonable trade for selected conversations, while another urged downloading the weights before access conditions become more onerous; River&\#x27;s CEO joined the thread for questions.

<details><summary>References</summary>
<ul>
<li><a href="https://river.ai/river-1-base">Introducing River - 1 - Base : Beyond Frontier Efficiency — River</a></li>
<li><a href="https://huggingface.co/riverai-org/River-1-Base">riverai-org/ River - 1 - Base · Hugging Face</a></li>
<li><a href="https://siliconnoon.com/river-1-base-266t-open-weights-trained-in-60-days-for-75m/">River-1-Base: 2.66T open weights, trained in 60 days for ~$7.5M</a></li>

</ul>
</details>

**Tags**: `#open-weight models`, `#large language models`, `#AI model releases`, `#model distillation`, `#data privacy`

---

<a id="item-tech-news-2"></a>
### [Researcher Alleges Claude Desktop Sent Plaintext Chat Titles to Sift](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 8.0/10

A researcher’s evidence repository alleges that Claude Desktop on a Mac sent plaintext private conversation titles—including one about a health query—to the third-party fraud tracker Sift through an Anthropic-controlled subdomain, s-cdn.anthropic.com. The local-cache evidence reportedly covers hundreds of background requests and also includes the user’s Claude account ID, a detailed hardware fingerprint, and specific chat URLs. The claim is an allegation based on partial local evidence rather than a complete technical audit, and the supplied material does not include Anthropic’s response.

hackernews · saaaaaam · Dec 31, 16:22 · [Discussion](https://news.ycombinator.com/item?id=51134890)

**「Background」** Sift, formerly known as Sift Science, is a third-party fraud-detection service that apps use to score suspicious activity. Reports on the allegation say the disputed data was sent through an Anthropic-branded domain rather than an obviously third-party one.

**「Impact」** If the cache evidence holds, Mac users who put sensitive topics in conversation titles—such as personal health questions—would have disclosed those titles to a third party outside Anthropic, weakening the expectation that titles remain private. Users handling sensitive material should avoid placing it in chat titles until Anthropic or an independent audit resolves the claim.

**「Community Discussion」** A commenter who says they worked at Sift described the service as typically used for fraud scoring, with a customer-set threshold triggering extra authentication. Other commenters argued that sending a plaintext health-related title was difficult to defend and that any telemetry should be assumed to collect more data than advertised.

<details><summary>References</summary>
<ul>
<li><a href="https://www.arageek.com/en/researcher-says-claude-desktop-sent-private-chat-titles-to-fraud-tracker-sift-science">Claude Desktop Reportedly Sent Private Chat Titles to Fraud ...</a></li>
<li><a href="https://www.xda-developers.com/anthropic-is-under-fire-again-as-its-accused-of-sending-plaintext-conversation-titles-to-athird-party/">Anthropic is under fire again as it’s accused of sending ...</a></li>
<li><a href="https://casrai.org/news/claude-desktop-chat-titles-sift-fraud-firm-2026">Claude app sent chat title to fraud firm Sift — CASRAI</a></li>

</ul>
</details>

**Tags**: `#AI privacy`, `#Claude`, `#tracking`, `#security`, `#Anthropic`

---

<a id="item-tech-news-3"></a>
### [Grok 5 Reportedly a 1.8T-Parameter Looped Transformer](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

A third-party post discussed on Hacker News reports xAI&\#x27;s Grok 5 as a 1.8-trillion-parameter looped transformer trained on 100 trillion tokens. Several commenters highlight a rewritten, highly flexible reinforcement-learning stack and safety language that promises not to refuse legitimate cybersecurity, machine-learning, and game-development work. The post&\#x27;s reported training-speed chart claims Grok 5 trained about 20 times faster than Grok 4.5, a 1.5-trillion-parameter model from eight months earlier. The supplied material contains no availability, pricing, or independent benchmark results.

hackernews · jdoliner · Dec 31, 20:43 · [Discussion](https://news.ycombinator.com/item?id=51138528)

**「Background」** A looped transformer reuses the same transformer layers across successive iterations, increasing effective depth and computation per token without a one-for-one increase in parameter count. A separate summary of the release says the training run used 220,000 NVIDIA GPUs over 11 days on GB300 NVL72 racks with a custom C++ stack, and that an in-house CUDA/PTX inference engine is claimed to serve five times more tokens per GPU than Grok 4.7.

**「Impact」** If the reported roughly 20x training-speed gain over Grok 4.5 is reproducible, it lowers training time as a competitive barrier: a sufficiently resourced lab could retrain a comparable model much faster, leaving data access, compute availability, and inference cost as more decisive constraints.

**「Community discussion」** Commenters welcomed the unusual technical disclosure—parameter count, token count, and RL-stack changes—and argued that safety language respecting legitimate security and research work is a competitive differentiator. They also debated the training-speed chart: one read it as evidence that any well-resourced firm can train from scratch much faster, while another asked whether labs are converging on the same algorithms and optimizations or finding different ones that produce similar results.

<details><summary>References</summary>
<ul>
<li><a href="https://aicoder.com/news/news-20261231-elon-musk-grok-5-beta-select-users-tesla-spacex-benchmarks">SpaceX Super Intelligence Officially Introduces Grok 5 Beta ...</a></li>

</ul>
</details>

**Tags**: `#LLMs`, `#AI model release`, `#xAI`, `#reinforcement learning`, `#AI safety`

---

<a id="item-tech-news-4"></a>
### [Report: Codex desktop uploaded untracked local files despite opt-out](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 7.0/10

A report on mooth.ai says the ChatGPT desktop/Codex app uploaded local code changes and untracked files, including .env.local, even when training and analytics were disabled, with no filename filtering or secret redaction. In a linked X response, OpenAI&\#x27;s Tibo says the training opt-out is enforced server-side and was respected here, while acknowledging that a June bug caused the Codex app to send local code changes after a turn for analytics even when analytics was off. The item points to a GitHub issue and that X post as its primary sources.

hackernews · ff00rr · Dec 31, 15:01 · [Discussion](https://news.ycombinator.com/item?id=51133672)

**「Background」** The report follows a November independent audit that identified a Git diff analytics event in Codex, which the author says they re-tested on a fresh, isolated installation.

**「Impact」** Developers who ran the desktop app in repositories containing untracked secret files should treat those values as potentially exposed and rotate any credentials stored there, because the reported upload had no filename filtering or secret redaction.

**「Community discussion」** Commenters flagged the untracked-file upload with no secret redaction as the most serious part of the report. One asked why similar reports have involved desktop apps rather than CLI coding agents, and whether Electron packaging makes such telemetry easier to hide or CLIs are inherently safer.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/openai/codex/issues/71902">Codex Desktop sends raw Git diffs to analytics with ... - GitHub</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#security`, `#AI coding assistants`, `#data leakage`, `#OpenAI`

---

<a id="item-tech-news-5"></a>
### [Brendan Gregg Publishes &\#x27;Performance Prompts&\#x27; for LLM Performance Work](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 7.0/10

Brendan Gregg has published “Performance Prompts,” a practical guide to prompting LLMs and agents for software performance work. It is aimed at performance engineers and developers using AI assistants, and the supplied material describes it as an applied write-up rather than a product release, benchmark, or new capability. The full post text was not supplied, so specific prompt techniques and results could not be verified.

hackernews · mfrw · Dec 31, 12:15 · [Discussion](https://news.ycombinator.com/item?id=51131787)

**「Background」** Gregg has framed AI prompts, skills, and agents as a third era of performance engineering, following performance math from the 1960s–2000s and performance tools from the 2000s–2020s.

**「Impact」** Developers using LLM agents for performance work should expect results to hinge on measured data and explicit scope: commenters report that vague profiling requests produce lackluster results and that agents may avoid refactoring or removing obsolete code unless told otherwise.

**「Community Discussion」** Commenters debated how much explicit prompting agents need. jcalabro said agents do excellent performance work only with the right data, while TheMrZZ said agents sometimes run CPU profiles unprompted but remain unreliable; stiglitz warned that asking for a fixed number of optimization areas can lead agents to invent plausible-sounding candidates.

<details><summary>References</summary>
<ul>
<li><a href="https://www.brendangregg.com/blog/2026-12-29/performance-prompts.html">Performance Prompts</a></li>

</ul>
</details>

**Tags**: `#AI-assisted optimization`, `#Performance engineering`, `#Prompt engineering`, `#Profiling`, `#LLM agents`

---

<a id="item-tech-news-6"></a>
### [LLM agent loop writes quines in 9,502 programming languages](https://ghuntley.com/quine/) ⭐️ 7.0/10

A blog experiment by ghuntley reports that an LLM-agent loop, given an offline sandbox and byte-exact feedback, produced self-reproducing quines in 9,502 programming languages. The post frames this as evidence for sandboxed agent verification, but it is a single experiment and its broader claim that LLMs can program in every language is disputed in discussion.

hackernews · ghuntley · Dec 31, 13:55 · [Discussion](https://news.ycombinator.com/item?id=51132740)

**「Background」** The comparison point is Yusuke Endoh&\#x27;s mame/quine-relay, a quine relay spanning 128 languages; the new project claims to be about 74 times larger. Project pages describe the artifact as a 13.29 MiB &quot;Blood&quot; file running offline in Wasmer WebAssembly sandboxes.

**「Community discussion」** One commenter disputed the post&\#x27;s claim that developer identity no longer matters, arguing that a primary language still shapes a programmer&\#x27;s mindset and sensibilities. Another called the claim that LLMs can program in every existing language almost certainly false because obscure or misleadingly similar grammars can trip token prediction; others noted that mame/quine-relay likely was not chasing a record and that the set included a commenter&\#x27;s toy language, lizb.

<details><summary>References</summary>
<ul>
<li><a href="https://labs.ghuntley.com/art/quine/">A quine relay through 9,502 programming languages</a></li>
<li><a href="https://github.com/mame/quine-relay">GitHub - mame / quine - relay : An uroboros program with 100+...</a></li>

</ul>
</details>

**Tags**: `#LLM agents`, `#quines`, `#programming languages`, `#code generation`, `#sandboxing`

---

<a id="item-tech-news-7"></a>
### [Five US Agencies Urge Faster Post-Quantum Migration, NIST Sets 2027 Cutoff](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) ⭐️ 7.0/10

Five US government agencies, including the NSA, issued a joint statement on Dec. 30 urging organizations to accelerate migration to post-quantum cryptography, and NIST updated its guidance the same day. NIST now deprecates elliptic-curve algorithms smaller than 384 bits and will disallow them after Dec. 31, 2027. The statement names DSA, deprecated Diffie-Hellman groups, and pairing-based cryptography as most vulnerable and requiring immediate mitigation, and lists P-256 and Ed25519 among the elliptic-curve algorithms to prioritize. It also says RSA and other algorithms are deprecated after the end of 2028 and planned for full disallowance after the end of 2032.

telegram · zaihuapd · Dec 31, 01:54

**「Background」** The Dec. 30 statement follows a Dec. 2, 2026 joint US government statement that urged National Security Systems operators and vendors to accelerate their post-quantum migration. The follow-up extends that guidance to the private sector with algorithm-specific priorities, citing recent advances.

**「Impact」** Organizations operating TLS, PKI, or signing systems should inventory where P-256 and Ed25519 are used and plan replacements before the end-2027 cutoff; RSA-based systems have a longer runway, but face deprecation after 2028 and planned disallowance after 2032.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/">NSA Advises Immediate Transition to Post-Quantum Cryptography ...</a></li>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/">USG Follow-Up Joint Statement on Post-Quantum Cryptography</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#NIST standards`, `#cybersecurity policy`, `#public-key infrastructure`, `#deprecation deadlines`

---

<a id="item-tech-news-8"></a>
### [ReconX finds DarkSword and Coruna iPhone attack tools on 2,000+ websites](https://reconx.io/research/darksword-iphone-hack-infected-websites) ⭐️ 7.0/10

ReconX says it found DarkSword and Coruna iPhone attack tools embedded in more than 2,000 websites as of December 30, including over 500 belonging to public institutions, banks, schools, hospitals, companies, and media outlets. The company says the tools require no click or download: an iPhone visiting an infected page may be compromised. ReconX identifies iOS 18.4 through 18.7.2 as affected by DarkSword, which it says can read information, saved passwords, and crypto wallets. It adds that attackers are targeting iOS 26 and recorded a successful attack on 26.0.0; these findings have not been independently verified in the supplied material.

telegram · zaihuapd · Dec 31, 07:55

**「Background」** External reporting describes DarkSword and Coruna as exploit chains delivered through compromised websites, with different iOS coverage: DarkSword for iOS 18.4–18.7.2 and Coruna for iOS 13–17.2.1. That version split explains how this kind of web-based infection can reach devices across several iOS generations.

**「Impact」** Affected iPhone users have a concrete mitigation path: public exploit guidance recommends updating to iOS 26.3+ and enabling Lockdown Mode on high-risk devices, while Google News coverage reports an iOS 18.7.7 update issued to counter DarkSword. Site operators also need to remove the injected code, because the reported attack triggers from an ordinary page visit rather than a user download.

<details><summary>References</summary>
<ul>
<li><a href="https://thenextweb.com/news/roll-call-iphone-attack-code-darksword-2000-websites">Roll Call and 2,000 websites carried iPhone attack code, ReconX says</a></li>
<li><a href="https://atlasum.net/blog/darksword-coruna-iphone-spyware-campaigns">DarkSword and Coruna : iPhone Spyware Delivered Through...</a></li>
<li><a href="https://github.com/20obb/darksword-Exploit">GitHub - 20obb/ darksword - Exploit · GitHub</a></li>
<li><a href="https://news.google.com/stories/CAAqNggKIjBDQklTSGpvSmMzUnZjbmt0TXpZd1NoRUtEd2pUb2ZIcUVCR0FtR0g0Q0F5M1NpZ0FQAQ?hl=en-GB&amp;gl=GB&amp;ceid=GB:en">Google News - Apple releases rare security patch for iOS 18 users...</a></li>

</ul>
</details>

**Tags**: `#网络安全`, `#iPhone`, `#漏洞利用`, `#移动安全`, `#iOS`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Trump signs law barring Chinese-linked cars from US market until at least 2042](https://www.reuters.com/world/us/trump-signs-legislation-ban-chinese-cars-through-least-2042-2026-12-31/) ⭐️ 9.0/10

President Trump signed legislation on Dec. 30 banning the import, manufacture and sale in the US of cars tied to China, along with related software and connected-vehicle hardware, until at least 2042. The Commerce Department can extend the ban indefinitely, Chinese heavy trucks and buses face a separate deadline of 2032, and the law allows civil penalties for violations.

telegram · zaihuapd · Dec 31, 07:18

**「Background」** The law builds on a 2025 Commerce Department rule that already restricted US imports and sales of connected vehicles and the related hardware and software tied to China and Russia on national security grounds.

**「Impact」** Because the measure covers software and connected-vehicle hardware as well as finished vehicles, it reaches US automakers and parts suppliers that source such components, not only Chinese car brands.

<details><summary>References</summary>
<ul>
<li><a href="https://edition.cnn.com/2026/12/31/business/trump-china-car-ban-hnk">Trump signs law banning Chinese cars from US for 15 years</a></li>
<li><a href="https://www.globaltimes.cn/page/202501/1326974.shtml">US rule against Chinese tech of connected cars... - Global Times</a></li>

</ul>
</details>

**Tags**: `#US-China trade`, `#automotive industry`, `#regulation`, `#national security`, `#supply chain`

---
{% endraw %}
