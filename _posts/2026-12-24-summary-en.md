---
layout: default
title: "Horizon Summary: 2026-12-24 (EN)"
date: 2026-12-24
lang: en
---

{% raw %}
> From 30 items, 6 important content pieces were selected

---

**Technology News**
1. [Backdoor in upstream anacron 2.3-46 to 2.3-53](#item-tech-news-1) ⭐️ 8.0/10
2. [Arm Hackintosh with a Custom Metal Driver for AMD RDNA3 GPUs](#item-tech-news-2) ⭐️ 8.0/10
3. [Dutch court orders Meta to halt smart glasses sales in Netherlands](#item-tech-news-3) ⭐️ 7.0/10
4. [Jensen Huang says Nvidia will become a frontier AI model company](#item-tech-news-4) ⭐️ 7.0/10
5. [Tencent Hunyuan open-sources Hy4.1 flash with stronger office and computer-use abilities](#item-tech-news-5) ⭐️ 7.0/10

**Financial News**
1. [Reuters: Dreame Shelves 2027 Hong Kong IPO as Local State Funding Tightens](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Backdoor in upstream anacron 2.3-46 to 2.3-53](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

A backdoor in upstream anacron affects versions 2.3-46 through 2.3-53, according to an oss-security report, with Debian testing and sid, Ubuntu 26.10, and Kali Linux identified as exposed. Debian stable is not affected because its trixie release ships anacron 2.3-43, older than the affected range. Commenters also report that Ubuntu 26.10 desktop, Debian testing live images, and Ubuntu 27.04 daily images include anacron by default.

hackernews · amlweems · Dec 24, 19:48 · [Discussion](https://news.ycombinator.com/item?id=51041924)

**「Background」** Anacron is a long-standing Linux job scheduler that distributions package independently, so exposure depends on the exact package version a release ships rather than on the upstream project alone.

**「Impact」** External reports describe the issue as local root code execution and say that, as of December 24, no patched version was available for Debian testing, Kali rolling, or Ubuntu 26.10. Users on those tracks should check the installed anacron version and remove the package if it falls in the 2.3-46 to 2.3-53 range.

**「Community discussion」** Commenters questioned why a large change to an old, stable package was merged, while one noted that Debian stable is unaffected and that Ubuntu 26.10 and Kali did ship the affected package. Another commenter, testing a harmless payload, reported that a search for 4096-byte files in /tmp can miss the artifact because anacron adds mail headers, and suggested grepping for a specific Message-ID instead.

<details><summary>References</summary>
<ul>
<li>Google Security have reported on a backdoor in the anacron package in Debian, which would execute a file as root.</li>
<li>Google Security finds a backdoor in Debian&#x27;s anacron package, versions 2.3-46 to 2.3-53 | ForeThreat</li>
<li>CVE-2026-159651: Anacron local root code execution via backdoor in job scheduler</li>

</ul>
</details>

**Tags**: `#security`, `#supply-chain`, `#Linux`, `#open-source`, `#anacron`

---

<a id="item-tech-news-2"></a>
### [Arm Hackintosh with a Custom Metal Driver for AMD RDNA3 GPUs](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 8.0/10

Jeff Geerling has documented an Arm Hackintosh built on Thelio Astra hardware, running macOS with a custom Metal driver for AMD RDNA3 GPUs. The project pairs non-Apple Arm hardware with a bespoke graphics driver, an unusually deep piece of engineering for a Hackintosh build.

hackernews · trollied · Dec 24, 15:42 · [Discussion](https://news.ycombinator.com/item?id=51039008)

**「Background」** Hackintoshes traditionally run macOS on non-Apple Intel PCs, and moving to Arm means solving both platform bring-up and graphics acceleration on non-Apple hardware. Geerling&\#x27;s setup uses the open-source Pectin and Project Malum Arm macOS projects; coverage reports that he booted macOS 27 on a System76 Thelio Astra with a native Arm Metal driver called Windfall, which he described as “vibecoded.”

**「Impact」** For now the result is a bespoke experiment rather than a supported macOS configuration: reproducing it would depend on the same combination of Thelio Astra hardware and the custom Metal driver.

**「Community discussion」** steelbrain noted that Metal ships without public specs for GPU driver authors and offered the metal2vulkan conformance suite to test the new driver, while matthewfcarlson and orthogonal\_cube said they had assumed Hackintoshing would end with Apple Silicon and the Intel support drop. georgeburdell disagreed with the premise, arguing that Apple&\#x27;s hardware is best-in-class and its OS is the limitation.

<details><summary>References</summary>
<ul>
<li>An Arm Hackintosh with a Metal driver for AMD RDNA3 GPUs - Jeff Geerling</li>
<li>126 cores and AMD RDNA3 Metal driver push Arm Hackintosh past M4 Pro | LavX News</li>

</ul>
</details>

**Tags**: `#Hackintosh`, `#Arm macOS`, `#Metal`, `#AMD RDNA3`, `#GPU drivers`

---

<a id="item-tech-news-3"></a>
### [Dutch court orders Meta to halt smart glasses sales in Netherlands](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 7.0/10

A Dutch court has ordered Meta to halt sales of its smart glasses in the Netherlands, citing privacy concerns around the camera-equipped wearables. The decision turns on bystanders’ difficulty in telling whether ordinary-looking glasses are Meta glasses and whether an LED recording indicator shows they are being filmed.

hackernews · jacquesm · Dec 24, 11:23 · [Discussion](https://news.ycombinator.com/item?id=51036098)

**「Background」** The case concerns a broader feature of camera-equipped glasses: they can record video while resembling ordinary eyewear, so bystanders cannot readily tell whether they are being filmed or whether a recording light is active. Dutch coverage characterized the court’s concern as widespread covert filming and a “large-scale and structural” privacy threat.

**「Impact」** The immediate effect is a national sales stop for the glasses in the Netherlands, according to Dutch court coverage. The Guardian reported that the order also bars Meta from processing or using recordings of individuals, extending the restriction beyond retail availability.

**「Community discussion」** One commenter questioned why Meta glasses are singled out when stores, shirt-pocket phones, and other small cameras already record in public; another responded that covert filming of strangers in public or recording audio is already a criminal act under Dutch law \(Art. 139a–b, 441b\), with civil liability for posting without consent. A further commenter noted that the suit also named eyewear giant Luxottica and that the glasses are sold under the Ray-Ban brand.

<details><summary>References</summary>
<ul>
<li><a href="https://www.aljazeera.com/news/2026/12/24/dutch-court-orders-meta-to-halt-sales-of-smart-glasses-over-privacy-fears">Dutch court orders Meta to halt sales of smart glasses ... | Al Jazeera</a></li>
<li><a href="https://cyprus-mail.com/2026/12/24/dutch-court-orders-meta-to-halt-sales-of-smart-glasses-in-the-netherlands">Dutch court orders Meta to halt sales of smart glasses ... | Cyprus Mail</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/24/netherlands-dutch-court-bans-meta-smart-glasses-sales-privacy-concerns">Dutch court bans sale of Meta smart glasses over... | The Guardian</a></li>
<li>Dutch court bans sale of Meta smart glasses over personal privacy concerns | Meta | The Guardian</li>
<li>Sale of Meta smart glasses banned in Netherlands</li>
<li>Dutch court bans sales of Meta glasses in the Netherlands over privacy concerns</li>

</ul>
</details>

**Tags**: `#privacy`, `#wearables`, `#regulation`, `#Meta`, `#Netherlands`

---

<a id="item-tech-news-4"></a>
### [Jensen Huang says Nvidia will become a frontier AI model company](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) ⭐️ 7.0/10

Nvidia CEO Jensen Huang said the company &quot;is gonna be a frontier AI model company,&quot; claiming Nvidia is already at the frontier in physical AI, robotics and biology and is now pushing for the frontier in language models. Alongside that ambition, Huang said Nvidia will retain ownership of its technology &quot;through the entire supply chain&quot; wherever there are questions about end use, describing a shift from selling chips to renting them: &quot;Rather than selling the product, we&\#x27;re essentially going to be renting the product.&quot; The account is a single-source report with little technical detail, so no model names, timelines, training specifics or rental terms are established here.

hackernews · theanonymousone · Dec 24, 11:33 · [Discussion](https://news.ycombinator.com/item?id=51036170)

**「Why it matters now」** Nvidia&\#x27;s chip business has been reshaped by US export controls, and the Guardian recently reported that orders for cutting-edge Nvidia AI chips could not be completed once Bureau of Industry and Security restrictions took effect, leaving a glut in the secondhand AI chip market. Huang&\#x27;s talk of retaining ownership and tracking chips through the supply chain arrives against that regulatory backdrop and the resulting scrutiny over where Nvidia hardware ends up. The same report notes Huang&\#x27;s framing that Nvidia already counts physical AI, robotics and biology as frontier territory, with language models the next target.

**「Supplier and customer at once」** The immediate consequence lands on Nvidia&\#x27;s own buyers: developers such as OpenAI are reported to be pursuing their own AI chips, so companies that both purchase or rent Nvidia compute and compete with Nvidia on frontier models face a supplier that is also a rival. If hardware is rented rather than sold, procurement terms also become a compatibility issue for buyers who need inference on their own premises, since ownership and control of the silicon would stay with Nvidia.

**「Talent, customers and the robotics use case」** Commenters split over the strategy: one gave Huang credit for turning regulatory pressure on chip tracking into a subscription growth engine, while another welcomed more competition for OpenAI and Anthropic but noted the historical warning of 3dfx, which competed with its own customers and was later acquired by Nvidia. Others argued inference for robotics cannot simply be rented from the cloud, citing latency, safety and continuity concerns when a factory runs hundreds of robots, and one contended that the biggest roadblock is talent, since the small pool of people who know how to train frontier models is heavily concentrated in and ideologically drawn to existing labs.

<details><summary>References</summary>
<ul>
<li><a href="https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda">Huang : Nvidia Will Now Be a Frontier AI Model Company</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/23/cancelled-nvidia-orders-spark-glut-in-secondhand-ai-chip-market">Cancelled Nvidia orders spark glut in secondhand AI ... | The Guardian</a></li>
<li><a href="https://news.ycombinator.com/item?id=51036170">Jensen Huang says Nvidia will now be a frontier AI model company</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#AI industry`, `#frontier models`, `#hardware-as-a-service`, `#robotics`

---

<a id="item-tech-news-5"></a>
### [Tencent Hunyuan open-sources Hy4.1 flash with stronger office and computer-use abilities](https://mp.weixin.qq.com/s?src=11&amp;amp;timestamp=1798096080&amp;amp;ver=7167&amp;amp;signature=MaeB1Lm*NsHIONrjx0odosrgFnXSCctkWTL68FPNWgX2w*ZB6aSSiBAEoshe8fzK-BGJpYN90u2r3bWixE25RqcUQiHplk2peY3hsnK6*pIZ7USzto7ei6sFSIaDIsH4&amp;amp;new=1&amp;amp;poc_token=HN3ELGujhgsgIcDa4snq06FfJnSwH8w_cgv5Ho_c) ⭐️ 7.0/10

Tencent&\#x27;s Hunyuan team released and open-sourced Hy4.1 flash on December 24, positioning it as its most cost-effective Hy model and citing improvements in office work, frontend development, and computer operation. The model has 220 billion total parameters, activates 12 billion per token, accepts text and image input, and supports a 1-million-token context window. Tencent reports a 74.9% success rate on OSWorld 2.1, a 6.8-percentage-point increase over Hy4 flash, while keeping pricing unchanged. The flagship Hy4 was also updated to reduce overthinking and token use at the same price.

telegram · zaihuapd · Dec 24, 07:34

**「Background」** Hy4.1 flash follows Tencent&\#x27;s earlier Hy4 flash model, whose Hugging Face model card lists a 220-billion-total-parameter design—including 64 billion Engram parameters—with 12 billion active per token, native text-and-image input, and a 1-million-token context window. Hy4.1 flash retains those headline specifications while claiming capability gains, making it a refresh of the same size class rather than a new architecture.

**「Impact」** Teams evaluating computer-use agents can test an open model at the same API price as Hy4 flash, but Tencent&\#x27;s 74.9% result comes from OSWorld 2.1, a 106-task benchmark of realistic Ubuntu desktop work, and should not be treated as proof of performance on proprietary workflows.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/tencent/Hy4-flash">tencent/Hy4-flash · Hugging Face</a></li>
<li><a href="https://www.kaggle.com/benchmarks/kaggle/osworld-2-1">OSWorld 2 . 1 Leaderboard | Kaggle</a></li>

</ul>
</details>

**Tags**: `#open-source models`, `#large language models`, `#Tencent Hunyuan`, `#computer-use agents`, `#multimodal AI`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Reuters: Dreame Shelves 2027 Hong Kong IPO as Local State Funding Tightens](https://www.reuters.com/business/retail-consumer/how-chinas-dreame-went-2-billion-state-pledges-bailout-2026-12-24) ⭐️ 7.0/10

Reuters, citing about 20 sources, reported that Dreame has shelved a planned 2027 Hong Kong IPO tied to a prior-round valuation of roughly RMB 70 billion after local-government funding tightened, and has turned to JD.com for support.

telegram · zaihuapd · Dec 24, 10:17

**「Background」** The report said 23 of 29 funds linked to Dreame’s Sky Factory affiliate had local-government participation, with RMB 14.2 billion in cumulative pledged contributions committed to more than 80 startups.

**「Impact」** After local-fund approvals tightened in June, the report said Dreame shut satellite, car and aviation units and internal software showed staff fell by about 10,000 over four months to 13,000.

**Tags**: `#Dreame`, `#local-government-funding`, `#IPO`, `#layoffs`, `#JD.com`

---
{% endraw %}
