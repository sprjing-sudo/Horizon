---
layout: default
title: "Horizon Summary: 2026-12-28 (EN)"
date: 2026-12-28
lang: en
---

{% raw %}
> From 35 items, 12 important content pieces were selected

---

**Technology News**
1. [OpenSSH 10.7 ships large security fix set, initial post-quantum response](#item-tech-news-1) ⭐️ 8.0/10
2. [Ansible Galaxy registry breached; users told to verify downloads](#item-tech-news-2) ⭐️ 8.0/10
3. [Trump declines to sign chip export control bill, letting it become law](#item-tech-news-3) ⭐️ 8.0/10
4. [China&\#x27;s draft AI Law, 6 chapters and 81 articles, gets first reading](#item-tech-news-4) ⭐️ 8.0/10
5. [Critical Cacti flaw allows unauthenticated admin creation under specific nginx setups](#item-tech-news-5) ⭐️ 8.0/10
6. [Linux man-pages project halts maintenance over lack of funding](#item-tech-news-6) ⭐️ 7.0/10
7. [CCC Talk Documents Starlink Terminal Hack and Same-Day SpaceX Fix](#item-tech-news-7) ⭐️ 7.0/10
8. [Anthropic disables hidden Umber Finch device check in Claude Desktop](#item-tech-news-8) ⭐️ 7.0/10
9. [FastAPI adds MCP support powered by FastMCP](#item-tech-news-9) ⭐️ 7.0/10
10. [China warns of Windows trojan stealing Claude Code and Cursor credentials](#item-tech-news-10) ⭐️ 7.0/10

**Technology Blog**
1. [vLLM-Omni Adds Day-0 Support for MAGI-2, a 482B MoE Diffusion Model](#item-tech-blog-1) ⭐️ 8.0/10
2. [vLLM Ascend&\#x27;s Plugin Architecture: From Vendor Fork to Native Backend](#item-tech-blog-2) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenSSH 10.7 ships large security fix set, initial post-quantum response](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 delivers what the project calls an unprecedented number of bug fixes for users and administrators, including some with security impact; the release notes quoted in the discussion claim more changes were committed in the 2.5 months since 10.6 than in all of 2025. It is also the project&\#x27;s initial response to growing uncertainty about classical cryptography, especially finite-field cryptography and elliptic-curve cryptography in 256-bit prime fields. The quoted excerpt is truncated before describing the specific cryptographic changes or defaults.

hackernews · hellcow · Dec 28, 13:41 · [Discussion](https://news.ycombinator.com/item?id=51087429)

**「Background」** Finite-field and elliptic-curve cryptography are classical public-key approaches; elliptic-curve cryptography is built on the algebraic structure of elliptic curves over finite fields. OpenSSH&\#x27;s 10.7 release note singles out finite-field cryptography and elliptic-curve cryptography in 256-bit prime fields as areas affected by the uncertainty.

**「Impact」** OpenSSH 10.7 makes ECDSA P-384 the default key type and adds a post-quantum signature option, according to release coverage. Administrators should test both against their SSH clients and servers before rollout, and note that replacing a login key with P-384 will not clear the existing warning when key exchange falls back to a method without post-quantum protection.

**「Community discussion」** A commenter welcomed removing compression at the SSH layer, citing separation of concerns and cryptographic implications, while others raised operational concerns: one warned that both endpoints must upgrade and that distribution delays could stretch adoption by months, and another asked whether moving back to ECDSA reintroduces nonce-reuse risk and what non-obvious entropy guidance, such as requiring virtio-rng for VMs, operators should follow. Another comment pointed to an Ubuntu 24.04 post-quantum PPA whose openssh-pq package was then at 10.6p2.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Elliptic-curve_cryptography">Elliptic - curve cryptography - Wikipedia</a></li>
<li><a href="https://www.openssh.org/txt/release-10.7">openssh .org/txt/ release - 10 . 7</a></li>
<li><a href="https://vinish.dev/openssh-10-7-released-post-quantum-p384">OpenSSH 10.7 Released With P-384 Default Keys and Many ...</a></li>
<li><a href="https://cybersecuritynews.com/openssh-ecdsa-p-384-default-key/">OpenSSH Dropped Ed25519 as Default Key and Upgrades to ECDSA ...</a></li>

</ul>
</details>

**Tags**: `#OpenSSH`, `#security`, `#cryptography`, `#post-quantum`, `#software-releases`

---

<a id="item-tech-news-2"></a>
### [Ansible Galaxy registry breached; users told to verify downloads](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

Ansible&\#x27;s official Galaxy registry has suffered a major breach, and users are being told to verify the integrity of collections and roles downloaded since December 7. The initial report does not establish whether malicious versions were actually served or how many packages were affected.

hackernews · geerlingguy · Dec 28, 17:00 · [Discussion](https://news.ycombinator.com/item?id=51090466)

**「Background」** Ansible Galaxy is Ansible&\#x27;s official registry for collections and roles. Lava says it discovered on December 26, 2026, that an attacker had exploited a zero-day vulnerability to compromise Galaxy&\#x27;s production infrastructure, raising the risk that malicious updates could be distributed through trusted collections.

**「Impact」** According to a report on the incident, Galaxy has been offline since December 26, the Ansible Community team has confirmed a security incident, rotated credentials, and invalidated all Galaxy sessions, and no restoration date has been given. StepSecurity said it recovered the attacker&\#x27;s uploads and that the attacker targeted Galaxy credentials and users&\#x27; GitHub OAuth tokens; it verified 1,026 collection versions and published guidance on checking exposure.

**「Community discussion」** Commenters focused on practical checks and exposure. One cross-posted guidance to the Ansible forum for identifying which collections and roles are installed, including versions, paths, sources, and dates, after an earlier comment was unavailable. Another said the incident had made them reconsider exposing self-hosted services and planned to limit access to a VPN.

<details><summary>References</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>
<li><a href="https://www.stepsecurity.io/blog/ansible-galaxy-compromise-what-we-verified-how-to-check-exposure">Ansible Galaxy Compromise: What We Verified Across 1,026 ...</a></li>
<li><a href="https://classyainews.com/article/ansible-galaxy-breach-check-collections-dec-2026">Ansible Galaxy breach means teams should check every</a></li>

</ul>
</details>

**Tags**: `#supply-chain security`, `#Ansible Galaxy`, `#open-source security`, `#package registry compromise`, `#incident response`

---

<a id="item-tech-news-3"></a>
### [Trump declines to sign chip export control bill, letting it become law](https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d) ⭐️ 8.0/10

President Donald Trump said he will neither sign nor veto the Export Controls Modernization Act of 2026, allowing the bill to become law automatically on January 1, 2027; he criticized it as unnecessary and harmful to U.S.-China relations. The legislation writes AI-chip performance thresholds into statute, including total processing performance and DRAM bandwidth, and bans exports of Nvidia Blackwell-class chips to China, replacing administrative discretion with rules that would require Congress to loosen. It also adds location-verification requirements for controlled chips, a licensing regime for remote cloud access by entities in countries of concern, per-shipment foundry licensing, and a cap limiting China and Macau shipments of a controlled chip model to 50% of U.S. deliveries. The bill extends permitting to maintenance of certain allied chipmaking equipment, adds entity-list and asset-freeze authorities targeting unauthorized AI model distillation, and raises civil penalties to $1.2 million or four times the transaction value.

telegram · zaihuapd · Dec 28, 01:01

**「Background」** The Export Controls Modernization Act of 2026 passed Congress with bipartisan support and was sent to Trump in the final days of the 119th Congress. Previously, restrictions on advanced chips to China relied largely on Commerce Department rules, giving the executive branch discretion to tighten or relax them; the new statute locks specific thresholds and controls into law. Reports said Trump had said three days earlier that he would sign the bill, before reversing course amid concerns about China ties and threatened retaliation.

**「Impact」** For Nvidia, cloud operators and foundries, the law converts previously discretionary export controls into statutory licensing requirements: Blackwell-class sales to China are barred, remote access for entities in countries of concern requires authorization under a Commerce rule due within 60 days, and foundry shipments face case-by-case review and the 50% cap. Samsung and SK hynix&\#x27;s China memory fabs receive an exemption but still need annual permits for specific equipment, while ASML and Tokyo Electron face licensing for maintenance and service of tools already sold; Asian chip stocks fell after Trump&\#x27;s decision was reported.

<details><summary>References</summary>
<ul>
<li><a href="https://ca.finance.yahoo.com/news/trump-says-won-t-sign-215737801.html">Trump says he won’t sign chips export control bill but it will become...</a></li>
<li><a href="https://www.aljazeera.com/news/2026/12/28/trump-refuses-to-sign-us-congresss-effort-to-restrict-chip-sales-to-china">Trump refuses to sign US Congress’s effort to restrict chip sales to...</a></li>
<li><a href="https://www.trendforce.com/news/2026/12/28/news-trump-wont-sign-ai-chip-export-bill-over-concerns-about-china-ties-but-will-let-it-become-law-on-january-1/">[ News ] Trump Won’t Sign AI Chip Export Bill Over Concerns About...</a></li>
<li><a href="https://www.koreatimes.co.kr/business/tech-science/20261222/samsung-sk-hynix-face-tougher-fight-to-sustain-china-operations">Samsung , SK hynix face tougher fight to sustain China operations</a></li>
<li><a href="https://www.globaltimes.cn/page/202612/1377042.shtml">US president reverses stance on chip export control bill amid...</a></li>
<li><a href="https://admiralmarkets.com/analytics/traders-blog/nvidia-blackwell-china-ban-ndaa-2027">Nvidia Blackwell China Ban in the FY2027 NDAA (Dec 2026)</a></li>

</ul>
</details>

**Tags**: `#芯片出口管制`, `#AI 芯片`, `#半导体供应链`, `#美中科技政策`, `#立法监管`

---

<a id="item-tech-news-4"></a>
### [China&\#x27;s draft AI Law, 6 chapters and 81 articles, gets first reading](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

China&\#x27;s draft Artificial Intelligence Law was submitted on Dec. 28 for its first reading at the 26th session of the 14th National People&\#x27;s Congress \(NPC\) Standing Committee. The draft contains 6 chapters and 81 articles covering AI development, governance, and international cooperation, while leaving institutional room for applications across industries. It calls for an AI coordination mechanism, a safety-risk prevention system spanning the full lifecycle, a tiered and classified governance mechanism, and a dynamically adaptive regulatory system, and it specifies legal liability for failing safety obligations that cause safety risks or serious consequences. As a first-reading draft with only high-level provisions reported, it does not yet establish final obligations, risk thresholds, or penalties.

telegram · zaihuapd · Dec 28, 08:18

**「Background」** The report describes the measure as China&\#x27;s first dedicated AI law, addressing development, governance, and international cooperation in a single statute rather than leaving them to separate issue-specific rules. A first reading is the initial review stage at the NPC Standing Committee, and the report does not indicate a timetable for further review or adoption.

**「Impact」** Organizations developing or deploying AI in China would face obligations shaped by a tiered and classified governance regime, with legal liability attached to failures of safety duties that create risks or serious consequences. Because the reported provisions are high-level, the specific classification criteria, compliance duties, and penalties remain to be defined in later stages, leaving developers and deployers without settled compliance requirements for now.

**Tags**: `#AI governance`, `#China regulation`, `#AI policy`, `#legislation`, `#AI safety`

---

<a id="item-tech-news-5"></a>
### [Critical Cacti flaw allows unauthenticated admin creation under specific nginx setups](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

Cacti 1.2.0 through 1.2.31 contains a CVSS 9.8 flaw that lets an unauthenticated attacker create a permanent administrator account when nginx passes requests to PHP-FPM without checking whether the requested file exists. No fixed release is available, and public proof-of-concept code has been published. The issue is tracked as GHSA-qpc4-4j9q-wc9g, has no CVE identifier yet, and has no confirmed attacks so far.

telegram · zaihuapd · Dec 28, 13:57

**「Background」** The vulnerability is an authentication bypass tied to the nginx–PHP-FPM request path: when nginx forwards a request without verifying that the target file exists, PHP can process a path that Cacti did not intend to expose. The Cacti project published advisory GHSA-qpc4-4j9q-wc9g on December 27, 2026, according to a threat-intelligence summary.

**「Impact」** Operators running affected versions should restrict access to Cacti, add a file-existence check to PHP locations, or set cgi.fix\_pathinfo=0, and should then review administrator accounts and SNMP strings for unauthorized changes.

<details><summary>References</summary>
<ul>
<li><a href="https://threatseye.io/blog/cacti-auth-bypass-on-misconfigured-nginx-lets-anyone-create-an-admin-account-wit">Critical Cacti Flaw Enables Unauthenticated Admin Creation</a></li>

</ul>
</details>

**Tags**: `#security-vulnerability`, `#Cacti`, `#nginx-PHP-FPM`, `#open-source`, `#critical-CVSS`

---

<a id="item-tech-news-6"></a>
### [Linux man-pages project halts maintenance over lack of funding](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 7.0/10

The Linux man-pages project is reportedly no longer maintained because of a lack of funding. The report does not give details on the funding gap or say whether a new maintainer will take over, leaving Linux developers without an actively maintained upstream reference for man pages.

hackernews · LawnGnome · Dec 28, 20:16 · [Discussion](https://news.ycombinator.com/item?id=51093501)

**「Background」** The project had already faced a funding interruption: LWN reported that maintainer Alejandro Colomar suspended work in September over a lack of support, then said funding had been secured for at least another year. Subsequent coverage described a second year of sponsorship.

**「Impact」** Developers and distributions that rely on man pages may see documentation lag behind kernel and user-space changes unless a new maintainer or funding source is found.

**「Community discussion」** Commenters disagreed about whether AI can fill the gap: one argued that documentation roles have been hit hard by AI-related layoffs, while another reported that a Claude-assisted documentation project produced disorganized material and required more human guidance than the features it documented. Others emphasized the loss of Michael Kerrisk&\#x27;s long stewardship, from 2004 to 2021, and the clarity of the man pages he and later maintainers produced.

<details><summary>References</summary>
<ul>
<li><a href="https://lwn.net/Articles/997193/">Funding restored for man - page maintenance [LWN.net]</a></li>
<li><a href="https://www.ioupdate.com/2026/02/02/celebrating-the-second-year-of-linux-man-pages-maintenance-sponsorship/">Revitalizing Linux Documentation: Man - Pages Project Update</a></li>

</ul>
</details>

**Tags**: `#Linux`, `#open source`, `#documentation`, `#software maintenance`, `#funding`

---

<a id="item-tech-news-7"></a>
### [CCC Talk Documents Starlink Terminal Hack and Same-Day SpaceX Fix](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 7.0/10

A 40C3/CCC talk, “A SpaceX Odyssey: Hacking the Starlink User Terminal,” presents original security research on the terminal’s hardware and firmware, including a reported TFTP daemon vulnerability that SpaceX fixed on the same day it was reported. The talk is available as a recording on media.ccc.de; the submitted item itself contains only the event link and comment discussion, so technical specifics depend on the talk and commenter reports.

hackernews · ersinesen · Dec 28, 13:07 · [Discussion](https://news.ycombinator.com/item?id=51086990)

**「Background」** Starlink user terminals, commonly called the Dish, are the customer-side entry point into the satellite constellation, so SpaceX layers protections including Secure Boot with signed firmware to prevent unauthorized software from loading. The disclosed flaw was reported by two students in the Gerfalk research group, and The Next Web notes that SpaceX’s $100,000 payment is the maximum listed for Starlink hardware on its bug bounty page.

**「Impact」** For Starlink terminal owners, remediation is not a user-side configuration change: the reported flaw is in the terminal’s TFTP daemon, so protection depends on SpaceX shipping fixed firmware to the Dish.

**「Community Discussion」** Commenters praised SpaceX’s response, with one saying it patched the issue the same day, paid $100,000, and flew two students to Redmond to harden the stack with PAC, MDWE, and seccomp, and argued most IoT and router vendors would not reply for nine months. Another commenter flagged the 34:30 video mark for the same-day TFTP daemon fix, while a separate commenter questioned why the researchers reported to SpaceX rather than the Ukrainians.

<details><summary>References</summary>
<ul>
<li><a href="https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/">A SpaceX Odyssey : Hacking the Starlink User Terminal - 40C3</a></li>
<li><a href="https://thenextweb.com/news/starlink-dish-hack-tu-wien-students-spacex-bounty">SpaceX paid 2 students $100,000 for a Starlink flaw it fixed in a day</a></li>

</ul>
</details>

**Tags**: `#hardware-security`, `#embedded-security`, `#vulnerability-disclosure`, `#satellite-networking`, `#firmware-exploitation`

---

<a id="item-tech-news-8"></a>
### [Anthropic disables hidden Umber Finch device check in Claude Desktop](https://twitter.com/addyosmani/status/2137276318526148657) ⭐️ 7.0/10

Anthropic says it has turned off a device-checking test in Claude Desktop after it was discovered and reported. According to the source account, the module, codenamed Umber Finch, ran 153 system queries and produced a report with 136 fields in an offline test of the Windows build, covering system language and time zone, device identifiers, hardware, proxy and listening ports, keyboard and mouse activity, Secure Boot and TPM status, and virtual-machine traits; it also checked port 7890 for a Clash-style proxy. Anthropic characterized it as a test on a subset of Claude Desktop accounts aimed at identifying account farms and people reselling Claude access, said it did not read chat contents, and said it would explain the mechanism if such a check becomes part of its anti-abuse systems. The Hacker News submission is titled as an engineer confirming a “trojan,” but the supplied material contains only that claim and Anthropic&\#x27;s anti-abuse statement, so the trojan characterization remains unverified.

hackernews · stefan\_ · Dec 28, 02:32 · [Discussion](https://news.ycombinator.com/item?id=51080837)

**「Background」** The check was named Umber Finch, and LiteLoaderCC, an unofficial project that builds a plugin tool for Claude Desktop, published a detailed public report on it, after which developers confirmed Anthropic had removed the check from its latest apps. According to reports, the core of the module was an encrypted file, umber-finch.bin, whose decryption key only arrived from Anthropic&\#x27;s server when a check was triggered, so the inner program could not be read from the app alone.

**「Impact」** For security and procurement teams that audit software before deployment, the practical problem is verifiability: as described in the comments, the payload is ciphertext with no local key and the returned report is also encrypted, so neither inspecting the app&\#x27;s files nor watching network traffic would reveal which queries ran or what data left the machine. Anthropic has not specified exactly which accounts were covered or how much data was retained, so organizations with policies against unvetted telemetry must treat the desktop app&\#x27;s behavior as a trust assumption and watch for the further disclosure Anthropic says it would provide before adopting the check as an anti-abuse measure.

**「Community discussion」** Commenters focused on the delivery mechanism: one described a 255 KB encrypted binary at resources/umber-finch.bin with no local decryption key, where a server-side gate sent the key in /device\_check\_token and then received another encrypted report so the payload could not be inspected even on the wire, calling it a poor way to ship software. Others framed the incident as a trust problem rather than a technical one — one critic objected to an “encrypted code from the good guys” posture, another said the loss of trust makes the app unacceptable for high-stakes data — while a separate argument held that any shell-capable coding agent connected to a third-party inference provider is effectively a remote-access trojan, with one commenter speculating that compiling Claude with Bun into an ahead-of-time binary makes reverse engineering harder.

<details><summary>References</summary>
<ul>
<li><a href="https://thenextweb.com/news/claude-desktop-hidden-device-check-umber-finch-anthropic">Anthropic removes a hidden Claude check that scanned some...</a></li>
<li><a href="https://www.indiatoday.in/technology/news/story/anthropic-caught-secretly-checking-130-pc-details-on-claude-desktop-and-now-turns-it-off-3069816-2026-12-28">Anthropic caught secretly checking 130 PC details on Claude ...</a></li>
<li><a href="https://shiftdelete.net/en/claude-desktop-umber-finch-device-check-removed">Claude Desktop update removes hidden &#x27; umber - finch &#x27; device check</a></li>

</ul>
</details>

**Tags**: `#AI security`, `#Claude Desktop`, `#privacy`, `#software supply chain`, `#HN discussion`

---

<a id="item-tech-news-9"></a>
### [FastAPI adds MCP support powered by FastMCP](https://fastapi.tiangolo.com/tutorial/mcp/) ⭐️ 7.0/10

FastAPI now provides MCP support through FastMCP, with the integration documented in an official FastAPI tutorial. The feature lets Python developers expose selected application functions as tools that MCP clients can call.

hackernews · tiangolo · Dec 28, 12:43 · [Discussion](https://news.ycombinator.com/item?id=51086720)

**「Background」** FastMCP already offered ways to integrate with FastAPI, including generating an MCP server from a FastAPI application and converting existing endpoints into tools. In the FastAPI tutorial, \`app.mcp\(\)\` creates an MCP server at \`/mcp\`, and \`@mcp.tool\` exposes a function such as \`get\_stock\`, with FastMCP using the docstring and type annotations to describe the tool and its arguments.

**「Impact」** Developers using the integration must configure MCP authentication through FastMCP&\#x27;s dependency mechanism: the tutorial imports \`Depends\` from \`fastmcp.dependencies\` as \`MCPDepends\`. An MCP tool should therefore not be assumed to inherit the authentication or global dependencies applied to a FastAPI route.

**「Community discussion」** Commenters warned that FastAPI dependencies, including global ones, do not apply to MCP tools, and that a parameter declared only with FastAPI&\#x27;s \`Depends\(\)\` can be exposed to MCP clients as an argument. Another commenter reported that the release packages FastMCP into FastAPI, so projects already using both need no change unless they want FastAPI to manage FastMCP versions; others argued for short-lived, tightly scoped tokens or browser-based WebMCP to reduce the trust-boundary risk.

<details><summary>References</summary>
<ul>
<li><a href="https://fastapi.tiangolo.com/tutorial/mcp/">MCP - Model Context Protocol - FastAPI</a></li>
<li><a href="https://gofastmcp.com/integrations/fastapi">Integrate FastMCP with FastAPI applications</a></li>
<li><a href="https://fastapi.tiangolo.com/tutorial/mcp/">MCP - Model Context Protocol - FastAPI</a></li>

</ul>
</details>

**Tags**: `#FastAPI`, `#Model Context Protocol`, `#FastMCP`, `#Python`, `#API security`

---

<a id="item-tech-news-10"></a>
### [China warns of Windows trojan stealing Claude Code and Cursor credentials](https://www.chinanews.com.cn/gn/2026/12-28/10755870.shtml) ⭐️ 7.0/10

China&\#x27;s National Computer Virus Emergency Response Center \(CVERC\) and other institutions warned that a trojan found in Windows AI development environments in China can steal credentials and abuse local compute. The malware disguises itself as a Windows system service, uses delayed sleep and anti-debugging to evade detection, can run seven mining programs across more than 30 cryptocurrencies, and uses CPU and GPU capacity. It targets saved logins in Claude Code, Cursor IDE, Telegram, Discord, and 18 browsers, and the notice says the theft could expose sensitive data and cause financial loss. The notice did not provide sample details, an infection chain, or remediation guidance.

telegram · zaihuapd · Dec 28, 06:00

**「Background」** AI coding assistants such as Claude Code and Cursor keep saved logins on developer machines alongside browsers and chat clients, so one infection can expose several accounts at once. In October 2026, a Microsoft Security blog post reported that Cursor had briefly served a tampered Claude Code extension \(versions 2.1.312 and 2.1.313\) from its marketplace in a supply-chain attack on Cursor users.

**「Impact」** For Windows developers using these tools, a successful infection could expose multiple saved accounts and consume local CPU and GPU capacity for cryptocurrency mining. Because the malware targets credentials stored in Claude Code, Cursor, Telegram, Discord, and 18 browsers, affected users should treat those saved logins as compromised and rotate them.

<details><summary>References</summary>
<ul>
<li><a href="https://www.microsoft.com/en-us/security/blog/2026/10/30/inside-malicious-claude-code-branded-cursor-extension-persistent-ssh-backdoor/">Inside a malicious Claude Code-branded extension and its ...</a></li>

</ul>
</details>

**Tags**: `#网络安全`, `#AI开发工具`, `#恶意软件`, `#凭据窃取`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [vLLM-Omni Adds Day-0 Support for MAGI-2, a 482B MoE Diffusion Model](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** vLLM-Omni&\#x27;s day-zero support for Sand.ai&\#x27;s MAGI-2 required serving a 482B-parameter diffusion transformer that jointly denoises video and audio in one sequence. Its middle 36 layers are routed-expert layers holding 864 GiB of BF16 weights, while 720p clips produce hundreds of thousands of video tokens, so expert placement, attention cost, and GPU memory all constrain practicality.

**「Solution」** The authors shard MAGI-2&\#x27;s multi-head latent MoE by routing head: each of 16 heads selects its top eight experts from a dedicated 256-expert bank, and eight workers each own two heads, exchanging 512-element vectors through all-to-all so selection and reduction stay local. On eight B300s, moving routed experts from FlashInfer BF16 to NVFP4 cut peak GPU memory from 173.42 to 89.41 GiB while a single timed ten-second render moved only from 113.36 to 111.58 seconds; the authors caution that one run cannot establish a repeatable speedup, and RGB error rose from 1.44 to 7.23 without audio or lip-sync scoring. Sol-Attn&\#x27;s block-sparse attention, which keeps audio, text and reference blocks dense, delivered 1.9–3.55× operator-level speedups on RTX GPUs, but faster attention exposed prefetch stalls on H100. Residency and offload traces on B200/B300 showed that keeping more layers resident cut transfer traffic by 43.6% but added 608.7 ms of initial copies for only 16.9 ms saved per pass. End-to-end medians improved 8.0% on eight B300s and 19.8% on four, though the GPU-count comparison changed decoder layout and weight placement.

**「Takeaway」** Day-zero serving of a 482B MoE diffusion model is practical through head-wise expert sharding and reduced precision, but memory savings, attention speedups and offload gains interact and must be measured end to end rather than assumed.

**Tags**: `#MoE inference`, `#diffusion models`, `#inference optimization`, `#quantization`, `#GPU memory offloading`

---

<a id="item-tech-blog-2"></a>
### [vLLM Ascend&\#x27;s Plugin Architecture: From Vendor Fork to Native Backend](https://vllm.ai/blog/2026-12-28-vllm-ascend-hardware-plugin) ⭐️ 8.0/10

rss · vLLM Blog · Dec 28, 00:00

**「Background」** The Ascend team set out to run Ascend NPUs on vLLM without maintaining a lagging vendor fork or scattering device branches through vLLM core, and by May 2025 an out-of-tree package could boot by implementing Platform, Worker, ModelRunner, AttentionBackend, and Communicator. That still left four open challenges: V1 engine and VLM maturity, deeper hooks for operators and graph mode, native performance, and stability across fast-moving upstream releases.

**「Solution」** Replacing whole subsystems got vllm-ascend out of tree, but the authors found that duplicating shared upstream model files or forking a runner to accelerate one operator brings the maintenance debt back. Working with the community, they pushed hooks much deeper: a lazy \`vllm.platform\_plugins\` entry point avoids creating an NPU context in the API server process, while \`vllm.general\_plugins\` runs in every spawned EngineCore and worker subprocess. \`@CustomOp.register\_oot\` swaps in Ascend subclasses at construction time, which lets RoPE allocate extra buffers and quantized layers repack weights into Cube-friendly FRACTAL\_NZ layouts; once MMEncoderAttention and vision RoPE became standard operators, the team deleted its Qwen2.5-VL monkey-patch, and one registration now serves dozens of vision and audio models. \`PluggableLayer\` goes further for multi-operator fusion: replacing the MLA wrapper keeps tensors unsplit so a single \`npu\_kv\_rmsnorm\_rope\_cache\` kernel can normalize, rotate, and write to cache. A Triton dispatcher rebinds kernels by object identity across importing modules, replacing five separate upstream patches for \`gumbel\_sample\`, and pluggable KV-cache dtype handlers plus custom specs capture PA\_NZ formats and heterogeneous page layouts. Transitional shims stay in \`vllm\_ascend/patch/\` with documented retirement plans, guarded by static AST interface checks on upstream PRs and dual CI against both a pinned release and main — which is how they caught new int32 KV block-ID storage.

**「Takeaway」** The team&\#x27;s conclusion is that a hardware backend can deliver Day-0 optimizations without forking if it intercepts at the narrowest boundary where fused inputs are still intact, then graduates each local shim into a shared upstream contract. Their remaining open problem is expressing data-readiness and synchronization timing as behavioral contracts in Model Runner V2 rather than brittle positional callbacks.

**Tags**: `#vLLM`, `#plugin architecture`, `#hardware backend`, `#LLM inference`, `#kernel fusion`

---
{% endraw %}
