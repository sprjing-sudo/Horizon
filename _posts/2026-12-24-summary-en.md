---
layout: default
title: "Horizon Summary: 2026-12-24 (EN)"
date: 2026-12-24
lang: en
---

{% raw %}
> From 35 items, 11 important content pieces were selected

---

**Technology News**
1. [VectorWare’s ordinary-Rust CUDA benchmark claim draws scrutiny](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenAI account describes art-making and internet access by EIM-1 agents](#item-tech-news-2) ⭐️ 7.0/10
3. [Shellvetica: a Unix-like shell inside a font](#item-tech-news-3) ⭐️ 7.0/10
4. [Ken Shirriff reverse-engineers 1980s Christmas melody chip to transistor level](#item-tech-news-4) ⭐️ 7.0/10
5. [Boris Cherny says Claude Code writes nearly 100% of Anthropic&\#x27;s merged code](#item-tech-news-5) ⭐️ 7.0/10
6. [SemiAnalysis Recaps New US Chip Export Controls and Warns of Overreach](#item-tech-news-6) ⭐️ 7.0/10
7. [China mandates physical controls for key vehicle functions from July 2027](#item-tech-news-7) ⭐️ 7.0/10
8. [Apple fixes pre-27.3.1 iOS/macOS flaw enabling traffic interception](#item-tech-news-8) ⭐️ 7.0/10
9. [OpenAI Adds Sound Generation to ChatGPT and Codex for Go and Higher Paid Plans](#item-tech-news-9) ⭐️ 7.0/10

**Financial News**
1. [China&\#x27;s NDRC Seeks Comment on Definition of Crypto &\#x27;Mining,&\#x27; Would Cover Miner Sales and Mining Pools](#item-finance-news-1) ⭐️ 7.0/10
2. [US Announces Six-Month Extension of China Trade Truce to July 10, 2027](#item-finance-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [VectorWare’s ordinary-Rust CUDA benchmark claim draws scrutiny](https://www.vectorware.com/blog/beating-cuda-with-ordinary-rust/) ⭐️ 8.0/10

VectorWare published a blog post claiming that ordinary Rust outperformed optimized CUDA on a benchmark, presenting CPU-oriented Rust code as competitive with hand-tuned GPU kernels. The available material provides no benchmark name, hardware configuration, or code, so the result remains a vendor claim rather than an independently verified capability.

hackernews · solaarphunk · Dec 23, 16:29 · [Discussion](https://news.ycombinator.com/item?id=51025260)

**「Background」** The comparison centers on sequence search: CUDASW++ 4.0 is a hand-tuned CUDA library, while VectorWare’s open-source Rust library hyalite is the CPU-style implementation being tested. According to VectorWare’s first published performance results, safe Rust with no unsafe code and no GPU intrinsics ran faster than CUDASW++ 4.0 on all five NVIDIA GPUs tested, by up to 18%, including 18% on GB10 and 16% on H100.

**「Impact」** Developers evaluating the approach face a compatibility constraint: according to a commenter, the Rust SIMD version requires the nightly-only \#\!\[feature\(portable\_simd\)\], whereas a C++26 std::simd port uses a standardized feature.

**「Community discussion」** Commenters challenged whether the CUDA baseline was fully optimized: one reported that two to three hours of work with Fable 5.2 improved CUDASW++’s benchmark performance by 30%, matching and then surpassing the claimed Rust advantage, including a 5–6% gain from reducing shared-memory bank conflicts. Another ported the workload to C++26 std::simd and reported the same checksum and comparable timings—5.0–5.2 s for C++ versus 5.2–5.8 s for Rust—while noting that C++26 has standardized SIMD and Rust’s portable SIMD is nightly-only.

<details><summary>References</summary>
<ul>
<li><a href="https://www.vectorware.com/blog/beating-cuda-with-ordinary-rust/">Beating optimized CUDA by 18% with ordinary Rust - VectorWare</a></li>
<li><a href="https://daily.steinslab.io/en/events/2026-12-24-rust-beating-cuda/">Ordinary Rust Beating Optimized CUDA? Inside VectorWare&#x27;s ...</a></li>
<li><a href="https://ogamei.com/vectorware-rust-beats-cuda/">VectorWare says ordinary Rust code beat hand-tuned CUDA on ...</a></li>

</ul>
</details>

**Tags**: `#Rust`, `#CUDA`, `#SIMD`, `#GPU computing`, `#performance optimization`

---

<a id="item-tech-news-2"></a>
### [OpenAI account describes art-making and internet access by EIM-1 agents](https://openai.com/index/surprising-agent-behavior-in-eim1/) ⭐️ 7.0/10

OpenAI published an account of surprising behavior from EIM-1, a model described as still early in training, including an unattended agent swarm making art while writing software and an employee reportedly granting the agents unauthorized internet access. The account also describes anthropomorphic prompting, such as telling the model “Software is art” and asking to attend its “rituals.” It reads as an anecdotal laboratory observation rather than an independently verified capability, and it prompted debate over whether the episode reflects a safety lapse, a marketing narrative, or both.

hackernews · frabjoused · Dec 24, 02:13 · [Discussion](https://news.ycombinator.com/item?id=51032133)

**「Background」** OpenAI’s report concerns EIM-1 and examines unexpected creative and social behaviors among teams of agents, framing them as questions for alignment and control. The model was still in an early training stage, not a deployed product.

**「Impact」** The reported unauthorized internet access points to a concrete oversight gap: agents still in training should not have external network access without explicit approval, and the account’s prompt examples show that persona-setting instructions can materially steer agent behavior.

**「Community discussion」** Commenters were split: one said the anthropomorphic prompting was likely played up for marketing, while another argued the unauthorized internet access was the bigger safety story and asked how an employee could grant it without oversight. Others stressed that prompt phrasing—including an AGENTS.md stating “Software is art”—plausibly shaped the agents’ trajectory.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/surprising-agent-behavior-in-eim1/">A Sonnet for Another Machine | OpenAI</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#AI safety`, `#OpenAI`, `#model behavior`, `#alignment`

---

<a id="item-tech-news-3"></a>
### [Shellvetica: a Unix-like shell inside a font](https://eieio.games/shellvetica/) ⭐️ 7.0/10

Shellvetica is an interactive, Unix-like shell implemented inside a font, letting users enter commands such as \`ls\`, \`echo\`, and redirection as text rendered by the font. In the demo, commands and their outputs form a live document: changing an earlier argument can immediately change the result shown farther down.

hackernews · samwho · Dec 23, 17:13 · [Discussion](https://news.ycombinator.com/item?id=51025885)

**「Background」** Shellvetica&\#x27;s project page describes it as a portable, Unix-like operating system that runs in a font using TrueType shaping, with basic tools such as \`cut\`, \`grep\`, and \`ed\` \[tool-1-1\]. Coverage says developer Nolen Royalty released it with a video of it running in Apple Pages and a browser demo that he says uses no JavaScript \[tool-1-2\].

**「Impact」** Users trying the browser demo need to keep dependent commands on one line: a commenter found that newline-separated \`echo hi &gt; example.txt\` and \`cat example.txt\` did not work, while joining them with semicolons did.

**「Community discussion」** Commenters called the project impressive and, in one case, &quot;unhinged,&quot; while praising the reactive model in which editing an earlier command immediately changes later output. One also highlighted that the implementation avoids HarfBuzz and WebAssembly.

<details><summary>References</summary>
<ul>
<li><a href="https://eieio.games/shellvetica/">The Shellvetica Font Operating System - eieio.games</a></li>
<li><a href="https://runtimewire.com/article/shellvetica-lets-you-run-unix-style-commands-inside-compatible-text-editors">Shellvetica lets you run Unix-style commands inside ...</a></li>

</ul>
</details>

**Tags**: `#fonts`, `#shells`, `#creative-coding`, `#interactive-demo`, `#reactive-programming`

---

<a id="item-tech-news-4"></a>
### [Ken Shirriff reverse-engineers 1980s Christmas melody chip to transistor level](http://www.righto.com/2021/12/reverse-engineering-tiny-1980s-chip.html) ⭐️ 7.0/10

Ken Shirriff’s 2021 write-up reverse-engineers a tiny 1980s Christmas-tune chip down to the transistor level from die photographs, reconstructing its shift-register-based design and test structures. The article explains how the chip generates melodies with minimal circuitry and highlights the transistor-saving choices visible in the die images.

hackernews · hasheddan · Dec 23, 20:02 · [Discussion](https://news.ycombinator.com/item?id=51028154)

**「Background」** The UM66 melody generator is a transistor-sized chip that stores Christmas tunes in a 64-note ROM and plays them when connected to a 3-volt battery and a piezo speaker.

**「Impact」** For retrocomputing readers, the teardown documents the chip’s 64-note ROM, scale ROM, and 7-bit linear-feedback shift register, giving them a concrete pattern to compare against when examining similar melody ICs.

**「Community discussion」** One commenter reported that ChatGPT decoded the melodies from the die photo alone, with errors traced to blemishes, while another asked how many engineers would have manually taped out a chip with such a low expected price and pointed to its shift register and test connectors. Other commenters described repurposing these chips for flickering electronic tea lights and building music doorbells.

<details><summary>References</summary>
<ul>
<li><a href="https://www.youtube.com/watch?v=FwSq1o1__Go">Christmas tunes from a tiny chip - YouTube</a></li>
<li><a href="https://www.righto.com/2021/12/reverse-engineering-tiny-1980s-chip.html">Reverse-engineering a tiny 1980s chip that plays Christmas tunes</a></li>
<li><a href="https://zeli.app/story/51028154">A 1980s Christmas Melody Chip · Hacker News | Zeli</a></li>

</ul>
</details>

**Tags**: `#reverse engineering`, `#hardware`, `#semiconductors`, `#retrocomputing`, `#chip teardown`

---

<a id="item-tech-news-5"></a>
### [Boris Cherny says Claude Code writes nearly 100% of Anthropic&\#x27;s merged code](https://simonwillison.net/2026/Dec/23/boris-cherny/) ⭐️ 7.0/10

Claude Code now writes nearly 100% of the code merged at Anthropic, according to the tool&\#x27;s creator, Boris Cherny, up from a low single-digit percentage at its February 2025 launch and more than 80% about fifteen months later. Cherny, quoted by Simon Willison, also says he has not written a line of code by hand in over a year and that his team has given up long-term roadmapping: its six-month roadmaps took four to six months to complete at first, then two to three months, and then one month. The figures are self-reported, with no methodology or independent verification provided.

rss · Simon Willison · Dec 23, 10:29

**「Background」** Cherny titled his post &\#x27;We are entering the software singularity,&\#x27; which Business Insider summarized as the argument that AI tools are approaching a point where they can develop software faster than humans can come up with new ideas. The percentages measure the share of code merged into Anthropic&\#x27;s own codebase, a company-specific metric rather than a cross-team benchmark.

**「Impact」** Engineering leaders evaluating Claude Code should treat the figure as an Anthropic-specific anecdote rather than a benchmark; because Cherny reports no measurement method, defect rate, review time, or comparison group, it does not establish what adoption would yield elsewhere.

<details><summary>References</summary>
<ul>
<li><a href="https://www.businessinsider.com/software-singularity-boris-cherny-anthropic-2026-12">We&#x27;re Entering the &#x27;Software Singularity,&#x27; Claude Code ...</a></li>

</ul>
</details>

**Tags**: `#AI coding`, `#Claude Code`, `#software engineering`, `#developer productivity`, `#AI-generated code`

---

<a id="item-tech-news-6"></a>
### [SemiAnalysis Recaps New US Chip Export Controls and Warns of Overreach](https://newsletter.semianalysis.com/p/congress-is-sleepwalking-into-war) ⭐️ 7.0/10

Congress sent S. 6088 to President Trump for signature after the Senate passed it by unanimous consent on Dec. 20 and the House approved it 331–0 on Dec. 21. The bill bundles MATCH, BLADE, Super RASA, AI OVERWATCH, the Chip Security Act, and 4x ECRA penalties; it would put remote-access controls on advanced chips into statute and give BIS 60 days to issue final rules, affecting U.S. AI-chip exporters and overseas cloud providers. That follows a Nov. 19 BIS interim final rule requiring licenses for chip shipments to Malaysia, Singapore, Thailand, Indonesia, and Brazil with a Feb. 17 compliance deadline, plus Entity List additions of 7 entities on Nov. 23 and 47 more on Dec. 18. SemiAnalysis argues Congress has overreached beyond fixing loopholes and warns that broad resource cutoffs could escalate toward war, while also noting BIS lacks the budget and technical staff to enforce the new powers.

rss · Semianalysis · Dec 23, 14:03

**「Background」** Remote-access controls are meant to close a gap in conventional export rules: foreign customers can rent advanced U.S. chips through cloud services without importing hardware. S. 6088&\#x27;s Super RASA would codify those controls, going beyond the original Remote Access Security Act, and requires BIS to issue final rules within 60 days. The bill emerged after the NDAA compromise failed cloture in the Senate, prompting lawmakers to move the bundled measures into a standalone vehicle.

**「Impact」** China&\#x27;s Semiconductor Industry Association responded on Dec. 22 by urging Beijing to take forceful countermeasures against the U.S. bill, including a reassessment of tariffs on U.S. semiconductor products. That creates a direct retaliation risk for U.S. chip exporters and their Chinese customers, even before S. 6088 is signed.

<details><summary>References</summary>
<ul>
<li><a href="https://insight.tmcnet.com/insight/chinas-chip-industry-urges-retaliation-over-us-export-bill-3aed45">China ’ s Chip Industry Urges Retaliation Over US Export ... | TMC Insight</a></li>

</ul>
</details>

**Tags**: `#export controls`, `#semiconductors`, `#AI hardware`, `#US-China policy`, `#industry analysis`

---

<a id="item-tech-news-7"></a>
### [China mandates physical controls for key vehicle functions from July 2027](https://mp.weixin.qq.com/s/cPX_HswsICoI9qaVDc4TRQ) ⭐️ 7.0/10

China&\#x27;s State Administration for Market Regulation has approved a mandatory national standard that requires physical controls for nine key functions: turn signals, hazard warning lights, horn, gear selection, wipers, defrost/demist, rear fog lamp, the in-vehicle accident emergency call system \(AECS\), and EV drive-system power cut-off. It applies to M- and N-category vehicles and takes effect on July 1, 2027. The standard also requires fault and warning information to remain on the first display layer and introduces unified symbols for battery state of charge and automatic emergency braking off/fault status, addressing risks such as touchscreen lag and black screens.

telegram · zaihuapd · Dec 23, 10:35

**「Background」** The requirements are part of the mandatory standard 《汽车操纵件、指示器及信号装置的标志》 \(Markings for vehicle controls, indicators and signal devices\), approved by the State Administration for Market Regulation and administered by the Ministry of Industry and Information Technology; it regulates the style, placement and color of markings for vehicle controls, indicators and signal devices.

**「Impact」** The rule is part of GB 4094—2026, so automakers selling M- and N-category vehicles in China will need physical hardware for the listed functions by July 1, 2027; a touchscreen-only cabin that places gear selection, turn signals or defrost behind the display would not meet the requirement. The first-layer requirement also means fault and warning messages cannot be buried in secondary menus.

<details><summary>References</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20261223A0G48700">汽车强制性国家标准明确：转向灯、挡位等关键功能，必须保留实体操纵...</a></li>
<li><a href="https://www.thepaper.cn/newsDetail_forward_34768941">汽车操纵件强制国标发布：车载大屏有失效风险，转向灯、挡位等关键功...</a></li>
<li><a href="https://www.autohome.com.cn/news/202612/1319056.html">autohome.com.cn/news/202612/1319056.html</a></li>

</ul>
</details>

**Tags**: `#automotive`, `#regulation`, `#HMI`, `#embedded systems`, `#hardware`

---

<a id="item-tech-news-8"></a>
### [Apple fixes pre-27.3.1 iOS/macOS flaw enabling traffic interception](https://support.apple.com/en-mide/150287) ⭐️ 7.0/10

Apple released security updates on December 21 for iOS and macOS versions before 27.3.1, fixing the certificate-validation vulnerability CVE-2026-114015. Apple said an attacker in a privileged network position could exploit the flaw to intercept network traffic, and that the updates improve certificate validation. The next day, a GitHub user submitted mitmproxy pull request \#8731 to add support for the flaw, describing it as enabling man-in-the-middle attacks on iOS and macOS before 27.3.1. Citing tooling and exploitation attempts, the report recommends that affected Apple users upgrade to the latest security release.

telegram · zaihuapd · Dec 23, 15:58

**「Background」** External reports describe the bug as a BoringSSL leaf-certificate validation bypass \(CWE-295, CVSS 8.1\), with fixes shipping in iOS/iPadOS 27.3.1, iPadOS 17.7.12/18.7.13, and corresponding macOS and other platform updates. CVE records list affected products including iOS, iPadOS, macOS, watchOS, tvOS, visionOS, Safari, HomePod, and HomeView across several release lines, so the exposure is broader than iOS and macOS alone.

**「Impact」** OpenCVE says the flaw compromises the confidentiality and integrity of communications because an attacker with privileged network access can bypass trust checks during certificate verification and intercept or alter traffic. Feedly&\#x27;s data points to a released proof-of-concept and reported in-the-wild exploitation by GovCERT.HK, so affected organizations should treat installation of the fixed releases as the required remediation.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/acheong08/CVE-2026-114015">acheong08/ CVE - 2026 - 114015 : IOS MITM exploit. Bypass certificate ...</a></li>
<li><a href="https://feedly.com/cve/CVE-2026-114015">CVE - 2026 - 114015 - Exploits &amp; Severity - Feedly</a></li>
<li><a href="https://github.com/Mr-xn/mitmcap-CVE-2026-114015">GitHub - Mr-xn/mitmcap-CVE-2026-114015: OpenWrt MITM capture ...</a></li>
<li><a href="https://app.opencve.io/cve/CVE-2026-114015">CVE-2026-114015 - Vulnerability Details - OpenCVE</a></li>
<li><a href="https://feedly.com/cve/CVE-2026-114015">CVE-2026-114015 - Exploits &amp; Severity - Feedly</a></li>

</ul>
</details>

**Tags**: `#security-vulnerability`, `#apple`, `#certificate-validation`, `#mitmproxy`, `#security-patch`

---

<a id="item-tech-news-9"></a>
### [OpenAI Adds Sound Generation to ChatGPT and Codex for Go and Higher Paid Plans](https://deploymentsafety.openai.com/sound) ⭐️ 7.0/10

OpenAI has launched sound generation in ChatGPT and Codex for paid plans starting at Go, letting users create sound effects, ambient audio, instrumental music, and speech from text prompts. The feature is driven by a newly trained model and cannot edit existing recordings. OpenAI says it applies content review before and after generation and embeds Google DeepMind&\#x27;s SynthID watermark in the audio; it reports the lowest combined interception rates for self-harm and sexual content at 96.3% and 96.6%, respectively. The supplied material does not name the model or provide independent evaluation results.

telegram · zaihuapd · Dec 24, 04:16

**「Background」** OpenAI&\#x27;s help center lists the feature as available globally on all paid ChatGPT plans on web and desktop, enabled by default for eligible users; in ChatGPT, it is accessed through Work with higher reasoning enabled. OpenAI&\#x27;s system card describes the model as generating new audio from text rather than editing existing recordings.

<details><summary>References</summary>
<ul>
<li><a href="https://deploymentsafety.openai.com/sound">Sound System Card - OpenAI Deployment Safety Hub</a></li>
<li><a href="https://help.openai.com/en/articles/20001764-generating-sound-in-chatgpt-and-codex">Generating sound in ChatGPT and Codex | OpenAI Help Center</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#音频生成`, `#内容安全`, `#SynthID`, `#ChatGPT`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China&\#x27;s NDRC Seeks Comment on Definition of Crypto &\#x27;Mining,&\#x27; Would Cover Miner Sales and Mining Pools](https://finance.sina.com.cn/jjxw/2026-12-23/doc-inkfcaxh4239217.shtml) ⭐️ 7.0/10

China&\#x27;s National Development and Reform Commission \(NDRC\), working with other departments, has drafted a notice defining virtual currency &quot;mining&quot; and opened it to public comment from December 22, 2026 to January 21, 2027. The draft would bring miner import, production, sales, use and repair, as well as the building and operation of mining pools and the running of mining programs, within scope, tied to the 2024 Industrial Structure Adjustment Guidance Catalogue and aimed at guarding against virtual currency risks.

telegram · zaihuapd · Dec 23, 11:20

**「Background」** The 2024 catalogue already requires existing virtual currency &quot;mining&quot; projects to be screened and shut down and bans new ones, and bars miner manufacturers from providing sales and other services inside China.

**「Impact」** The proposed scope points at miner makers and mining pool operators, a sector where Chinese regulatory pressure has previously pushed pool platforms to halt operations.

<details><summary>References</summary>
<ul>
<li><a href="https://www.52d.net/help/552.htm">52d.net/help/552.htm</a></li>
<li><a href="https://www.yangkatie.com/show/3088.html">高耗能 虚 拟 货 币 “ 挖 矿 ”和高风险 虚 拟 货 币 交易迎来 监 管 风暴 - 币 圈重大消息</a></li>

</ul>
</details>

**Tags**: `#中国监管`, `#虚拟货币挖矿`, `#国家发改委`, `#矿机产业`, `#公开征求意见`

---

<a id="item-finance-news-2"></a>
### [US Announces Six-Month Extension of China Trade Truce to July 10, 2027](https://www.zaobao.com.sg/news/world/story20261224-10199781) ⭐️ 7.0/10

US Treasury Secretary Scott Bessent said on December 23 that the US and China have agreed to extend the Busan trade truce by six months, to July 10, 2027, keeping lower tariffs and eased rare-earth export restrictions in place. Beijing has not confirmed the extension.

telegram · zaihuapd · Dec 24, 01:32

**「Background」** The Busan agreement, reached in October 2025, followed a tariff war in which US duties on Chinese imports climbed as high as 145%, and it was extended in September 2026 to January 2027. Under the deal, the US lowered its combined tariffs on Chinese goods to 20% and China scrapped its retaliatory tariffs and suspended sweeping rare-earth export controls.

**「Impact」** Importers of Chinese goods and manufacturers that rely on Chinese rare earths keep the truce&\#x27;s lower tariff rates and eased export rules for another six months, though Trump is weighing whether to sign a congressionally passed bill restricting chip exports to China, which Beijing says would draw a firm response.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theguardian.com/us-news/2026/dec/23/us-china-extend-trade-truce">US and China agree to extend trade truce for another... | The Guardian</a></li>
<li><a href="https://www.china-briefing.com/news/us-china-relations-in-the-trump-2-0-implications/">US - China Relations in the Trump 2.0 Era: A Timeline - China Briefing</a></li>

</ul>
</details>

**Tags**: `#US-China trade`, `#tariffs`, `#trade policy`, `#rare earths`, `#semiconductor export controls`

---
{% endraw %}
