---
layout: default
title: "Horizon Summary: 2026-12-27 (EN)"
date: 2026-12-27
lang: en
---

{% raw %}
> From 32 items, 8 important content pieces were selected

---

**Technology News**
1. [Asahi Linux Progress Report Details Linux 7.4 Apple Silicon Work](#item-tech-news-1) ⭐️ 8.0/10
2. [JSON Huang: an algorithm for parsing JSON on GPUs](#item-tech-news-2) ⭐️ 7.0/10
3. [Collision Attacks Reach 38 of 80 SHA-512 Steps](#item-tech-news-3) ⭐️ 7.0/10
4. [Willison highlights Ronacher&\#x27;s warning on agentic engineering opt-out](#item-tech-news-4) ⭐️ 7.0/10
5. [SK hynix starts early HBM4E mass production with 8-high 32 GB stack](#item-tech-news-5) ⭐️ 7.0/10
6. [OpenAI Claims Internal AI Proved Stronger BSD Conjecture](#item-tech-news-6) ⭐️ 7.0/10

**Technology Blog**
1. [Why LLM Coding Agents Still Need Human Engineers](#item-tech-blog-1) ⭐️ 5.0/10

**Financial News**
1. [China Jan–Nov industrial profits up 14.8%, electronics more than double](#item-finance-news-1) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Asahi Linux Progress Report Details Linux 7.4 Apple Silicon Work](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 8.0/10

Asahi Linux published a progress report tied to Linux 7.4 detailing reverse-engineering and engineering work on Apple Silicon hardware support, including trackpad Taptic Engine behavior and audio sample-rate handling. The report is aimed at Linux users and developers tracking Apple Silicon support and is a technical progress update rather than a new distribution release.

hackernews · hjun1052 · Dec 27, 10:13 · [Discussion](https://news.ycombinator.com/item?id=51072336)

**「Background」** Every Apple trackpad integrates a Taptic Engine, a force-feedback device first developed for the iPhone to replace vibration motors and enable precise haptic feedback. Asahi Linux&\#x27;s progress reports document this kind of hardware-level reverse-engineering as part of its Apple Silicon support effort.

**「Community Discussion」** Commenters praised the report&\#x27;s unusually detailed reverse-engineering write-ups, especially the trackpad Taptic Engine and audio sample-rate sections. One M1 Pro user said they prefer Asahi Linux for NixOS, while another said they are waiting to install until Touch ID is supported.

<details><summary>References</summary>
<ul>
<li>Progress Report: Linux 7.4 - Asahi Linux</li>

</ul>
</details>

**Tags**: `#Asahi Linux`, `#Apple Silicon`, `#reverse engineering`, `#Linux kernel`, `#open source`

---

<a id="item-tech-news-2"></a>
### [JSON Huang: an algorithm for parsing JSON on GPUs](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 7.0/10

A new technical write-up, “JSON Huang,” explains an algorithm for parsing JSON on GPUs by applying parallel prefix sums to state-machine parsing. The author says the post is meant to share the underlying algorithm and show off his \`pleasant\` project, and that he is working locally on optimizations aimed at outperforming simdjson in raw throughput and energy efficiency. The author&\#x27;s comment does not include measured comparison results, and the post is presented as an algorithm explainer rather than an announced release.

hackernews · matthewmatthew · Dec 27, 16:51 · [Discussion](https://news.ycombinator.com/item?id=51075712)

**「Background」** A parallel prefix sum is a standard parallel primitive that computes cumulative results across an array, allowing state to be propagated across chunks of input in parallel. GPU JSON parsing also has prior published work: the GpJSON paper presents a GPU-based JSON processing design and compares it with SIMD-based parsers and language frameworks.

**「Impact」** Developers considering GPU JSON parsing should benchmark end-to-end costs for their document sizes; the supplied discussion provides no GPU-versus-CPU measurements, and a commenter notes that transfer overhead can dominate for small documents.

**「Community discussion」** Commenters praised the prefix-sum and monad-based explanation as a clear way to teach parallel state propagation. StringZilla&\#x27;s maintainer pointed to its v6 release candidate, which already has SIMD CPU and GPU backends, as related work for GPU string processing.

<details><summary>References</summary>
<ul>
<li>[PDF] GpJSON: High-performance JSON Data Processing on GPUs</li>

</ul>
</details>

**Tags**: `#GPU computing`, `#JSON parsing`, `#parallel algorithms`, `#performance optimization`, `#state machines`

---

<a id="item-tech-news-3"></a>
### [Collision Attacks Reach 38 of 80 SHA-512 Steps](https://eprint.iacr.org/2026/3595) ⭐️ 7.0/10

A new cryptanalysis paper reports a substantial complexity reduction for collision attacks on 38-step SHA-512, according to the item&\#x27;s analysis. The result applies to a reduced-round variant and does not break the full 80-step algorithm. Its practical relevance to deployed SHA-512 is therefore limited.

hackernews · quantumauditlab · Dec 27, 11:10 · [Discussion](https://news.ycombinator.com/item?id=51072633)

**「Background」** SHA-512 is the 64-bit member of NIST&\#x27;s SHA-2 hash family \(FIPS PUB 180-4\), and cryptanalysts study step-reduced versions to measure its remaining security margin. Before this work, practical standard-IV collisions had reached 36 steps, while 37-, 38-, and 39-step attacks remained theoretical at estimated costs of 2^75.2, 2^99.0, and about 2^101 compressions, respectively.

**「Impact」** The 38-step result leaves 42 of the 80 steps unattacked, and no known technique currently closes that gap, so full SHA-512 deployments remain unbroken. That makes crypto-agility planning the practical response to the narrower analyzed security margin rather than a known attack on production SHA-512.

**「Community Discussion」** Commenters largely agree that the attack does not threaten full SHA-512: one notes that full SHA-512 has 80 steps and that attacks already cover 57 rounds, while another stresses that 38 steps is a weakened variant. A more cautionary commenter points to rapid progress—reporting that the 38-step collision cost fell from 2^99 to 2^53.58 compressions—and argues for larger security margins, while the thread also notes Hongbo Yu&\#x27;s prior MD5 and SHA-1 work and asks whether “steps” and “rounds” are just different terminology.

<details><summary>References</summary>
<ul>
<li><a href="https://eprint.iacr.org/2026/3595">New Collision Attacks on SHA-512 - eprint.iacr.org</a></li>
<li>Researchers erode SHA-512 security margin with new collision attacks — TechNewsReel</li>
<li>Practical collision attacks reach 38 steps on reduced SHA-512 - Newzino</li>
<li>Tsinghua team reports first practical 37- and 38-step SHA-512 collisions | MLQ.ai</li>

</ul>
</details>

**Tags**: `#cryptography`, `#cryptanalysis`, `#SHA-512`, `#security`, `#research paper`

---

<a id="item-tech-news-4"></a>
### [Willison highlights Ronacher&\#x27;s warning on agentic engineering opt-out](https://simonwillison.net/2026/Dec/27/endings-and-beginnings/) ⭐️ 7.0/10

Simon Willison highlighted Armin Ronacher&\#x27;s December 27 year-end review of agentic engineering, emphasizing Ronacher&\#x27;s concern that experienced developers who opt out of the shift are the people whose experience is most needed to guide it. Ronacher argues that the change will affect Python, Rust, and JavaScript communities alike, and that while many communities are not wrong to see risks as LLMs train on open information while companies close their doors, some of the shift aligns with the open-source values those communities fought for. He frames the moral challenges and potential reconfiguration of labor as reasons for skeptics to participate rather than withdraw.

rss · Simon Willison · Dec 27, 11:54

**「Background」** Agentic engineering in this discussion concerns LLM-driven coding agents that can carry out software work, not just suggest code. Ronacher&\#x27;s post is a year-end assessment of that shift; he says he is now seriously experimenting with agentic programming languages over Rust and routinely uses &quot;vibecoded&quot; replacements for software he once paid for, including Photoshop and Premiere.

**「Impact」** Experienced maintainers who opt out risk leaving decisions about agent adoption, licensing, and contributor norms to others, even though Ronacher says the shift will affect Python, Rust, and JavaScript communities alike. For those communities, his argument is a case for staying engaged rather than assuming withdrawal will preserve the status quo.

<details><summary>References</summary>
<ul>
<li><a href="https://lucumr.pocoo.org/2026/12/27/endings-and-beginnings/">Endings and Beginnings | Armin Ronacher &#x27;s Thoughts and Writings</a></li>

</ul>
</details>

**Tags**: `#agentic engineering`, `#open source`, `#AI industry`, `#software engineering`, `#community`

---

<a id="item-tech-news-5"></a>
### [SK hynix starts early HBM4E mass production with 8-high 32 GB stack](https://www.bloomberg.com/news/articles/2026-12-27/sk-hynix-starts-mass-output-of-hbm4e-early-amid-samsung-rivalry) ⭐️ 7.0/10

SK hynix said on December 27 that it has completed development of HBM4E and started mass production ahead of schedule, beginning with an 8-high 32 GB stack built from eight 32 Gb DRAM dies. The company says the part uses sixth-generation 10 nm-class DRAM, a 12 nm base die and Advanced MR-MUF packaging, with per-pin speeds above 16 Gbps and more than 20% better energy efficiency than HBM4. Bloomberg frames the early production move as part of SK hynix&\#x27;s intensifying competition with Samsung.

telegram · zaihuapd · Dec 27, 06:06

**「Background」** SK hynix had been sampling a 12-high 48 GB HBM4E since June 2026, so the first mass-produced version is a lower-capacity, 8-high 32 GB stack rather than the 12-high configuration. SK hynix&\#x27;s newsroom says the early 8-high production is intended to address shifting customer demand.

**「Impact」** Customers qualifying HBM4E should plan around the 8-high 32 GB stack as the initial volume configuration; the 12-high 48 GB version remains a sampled part, so higher-capacity accelerator designs cannot count on it being in mass production yet.

<details><summary>References</summary>
<ul>
<li>SK hynix Completes Development and Begins Mass Production of ‘HBM4E’ | SK hynix Newsroom</li>
<li>SK hynix (SKHY) Starts HBM4E Production With the 32GB Stack Before the 48GB One</li>

</ul>
</details>

**Tags**: `#HBM4E`, `#SK Hynix`, `#AI memory`, `#semiconductor manufacturing`, `#Samsung competition`

---

<a id="item-tech-news-6"></a>
### [OpenAI Claims Internal AI Proved Stronger BSD Conjecture](https://the-decoder.com/openai-says-its-ai-has-now-solved-the-stronger-version-of-a-millennium-prize-problem/) ⭐️ 7.0/10

OpenAI says an internal AI has proved a stronger form of the Birch and Swinnerton-Dyer \(BSD\) conjecture, one of the seven Millennium Prize Problems. The proofs were posted to GitHub six days after OpenAI claimed a proof of a weaker form on December 19. The result has not been independently verified, and the report provides no model name or technical specifics. London mathematics professor Abhishek Saha said the model proposed two new mathematical theories, one of which spans four accompanying long papers.

telegram · zaihuapd · Dec 27, 13:53

**「Background」** The BSD conjecture is one of the seven Millennium Prize Problems. This claim follows OpenAI&\#x27;s December 19 announcement of a weaker-form proof, with the stronger version appearing six days later.

**「Impact」** Slate reports that eight manuscripts dated December 25 were added to OpenAI&\#x27;s mathematics repository, but outside mathematicians have not confirmed the proof. The practical status is therefore a public but unverified result that specialists must review before citing it as established.

<details><summary>References</summary>
<ul>
<li><a href="https://www.slate.co.il/en/news/2026-12-27-openai-says-its-ai-proved-the-full-bsd-conjecture">OpenAI says its AI proved the full BSD conjecture - slate.co.il</a></li>

</ul>
</details>

**Tags**: `#AI for mathematics`, `#BSD conjecture`, `#OpenAI`, `#proof verification`, `#research claims`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Why LLM Coding Agents Still Need Human Engineers](https://seangoedecke.com/managers-heres-why-you-should-still-hire-human-engineers/) ⭐️ 5.0/10

rss · Sean Goedecke · Dec 27, 00:00

**「Background」** As managers weigh whether LLM coding agents can replace software teams, Sean Goedecke argues that the answer is still no, while acknowledging his engineering perspective and conceding that much of his case rests on personal experience.

**「Solution」** His core argument is that LLMs reward expertise: a capable engineer can steer a model toward success by catching architectural mistakes, correcting bad ideas, and questioning bizarre behavior that would otherwise persist and compound. Models cannot yet be trusted to originate new ideas, and the author reports that they produce a mix of obvious and bad suggestions and resist being pushed away from them. The key distinction is between demos and production systems: demos lack persistent data, customers with conflicting demands, regulatory compliance, and years of maintenance, so their mistakes are cheap to fix. By contrast, profitable software products have teams that maintain them over years or decades, while whether vibecoded systems can survive that long—or be rewritten wholesale—remains unknown. As supporting evidence, Goedecke notes that Anthropic and OpenAI, despite early access to models and large agentic swarms, continue hiring human engineers. He admits that if your exposure is mainly to demos, your impressions will differ, and that his conclusions are based largely on his own work struggling to keep agents on track.

**「Takeaway」** Goedecke concludes that we are currently in a “centaur age,” where human–LLM pairings outperform either alone, so managers should hire accordingly rather than replace engineers outright.

**Tags**: `#LLM coding agents`, `#software engineering`, `#engineering management`, `#AI limitations`, `#maintainability`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China Jan–Nov industrial profits up 14.8%, electronics more than double](https://www.peopleapp.com/column/30053859878-500007847075) ⭐️ 8.0/10

China&\#x27;s industrial profits rose 14.8% year on year in January–November 2026 to 7.45 trillion yuan \($1.12 trillion\), while electronics manufacturing profits jumped 103.1%, according to National Bureau of Statistics data cited by People&\#x27;s Daily.

telegram · zaihuapd · Dec 27, 04:27

**「Background」** The figures extend a recovery seen earlier in the year, when a surge in demand for computing power helped lift China&\#x27;s industrial profits in the first half of 2026, according to NBS data reported by 21 Finance.

**「Impact」** The profit growth is concentrated in AI-related electronics and hardware suppliers, while auto manufacturers saw profits fall 28.5% over the same period, underscoring an uneven recovery across China&\#x27;s factory sectors.

<details><summary>References</summary>
<ul>
<li><a href="https://m.21jingji.com/article/20260727/herald/2697c25124bb8feb8d7143768edf9905.html">算力需求爆发等因素推动上半 年 中 国 工 业 企 业 利 润 大涨 - 21财经</a></li>
<li><a href="https://thetechnews.com/story/china-industrial-profits-rise-14-8-ai-electronics-boom-2026">China&#x27;s Industrial Profits Climb 14.8% as AI Hardware Makers ...</a></li>

</ul>
</details>

**Tags**: `#China economy`, `#industrial profits`, `#electronics manufacturing`, `#AI demand`, `#National Bureau of Statistics`

---
{% endraw %}
