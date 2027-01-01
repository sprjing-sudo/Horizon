---
layout: default
title: "Horizon Summary: 2027-01-01 (EN)"
date: 2027-01-01
lang: en
---

{% raw %}
> From 23 items, 7 important content pieces were selected

---

**Technology News**
1. [Travis CI hosted platform to shut down June 30, 2027](#item-tech-news-1) ⭐️ 8.0/10
2. [Grok 5, River-1-Base Launch With Detailed Training Compute Disclosures](#item-tech-news-2) ⭐️ 7.0/10
3. [Report: ChatGPT Desktop Uploads Code Diffs Despite Privacy Toggles](#item-tech-news-3) ⭐️ 7.0/10
4. [Anthropic admits unintentionally sharing Claude chat titles and location data with Sift](#item-tech-news-4) ⭐️ 7.0/10

**Technology Blog**
1. [Reading Big Tech Through Moral Mazes](#item-tech-blog-1) ⭐️ 7.0/10

**Financial News**
1. [OpenAI Reports $13.5 Billion Quarterly Operating Loss, Still Targets First-Half 2027 Listing](#item-finance-news-1) ⭐️ 8.0/10
2. [BYD 2026 Sales Hit Record 4.6 Million as Overseas Volume Jumps 76.5%](#item-finance-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Travis CI hosted platform to shut down June 30, 2027](https://news.ycombinator.com/item?id=51150413) ⭐️ 8.0/10

Travis CI has notified customers that its hosted online CI/CD platform will be discontinued after June 30, 2027, with service continuing as normal until then. The company attributed the decision to a significantly changed competitive landscape.

hackernews · smsm42 · Jan 1, 18:48

**「Background」** Travis CI was acquired by Idera in January 2019; TechCrunch reported that Idera was itself owned by private-equity firm TA Associates and said the acquisition was complementary to its testing-tools business.

**「Impact」** Teams that still run builds on Travis CI must move their pipelines to another service before the cutoff or lose hosted CI/CD; the customer notice gives no migration or export details.

**「Community discussion」** Commenters described Travis CI as a formative, unusually personable service and credited it with setting a standard for collaborative CI that GitHub Actions&\#x27; syntax resembles. One commenter speculated that private-equity ownership and LLM-assisted migrations may have weakened the lock-in that justified the acquisition, while others focused on the service&\#x27;s legacy.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ideracorp.com/pressreleases/acquires-travis-ci">Idera, Inc. Acquires Travis CI GmbH for Continuous ...</a></li>
<li><a href="https://techcrunch.com/2019/01/23/idera-acquires-travis-ci/">Idera acquires Travis CI - TechCrunch</a></li>
<li><a href="https://tproger.ru/news/oblachnyj-travis-ci-zakroyut-posle-30-iyunya-2027-goda-kak-perenest">Облачный Travis CI закроют после 30 июня 2027 года: как...</a></li>

</ul>
</details>

**Tags**: `#CI/CD`, `#DevOps`, `#Travis CI`, `#Open Source`, `#Software Engineering`

---

<a id="item-tech-news-2"></a>
### [Grok 5, River-1-Base Launch With Detailed Training Compute Disclosures](https://simonwillison.net/2026/Dec/31/grok-5-river-1/) ⭐️ 7.0/10

SpaceX Super Intelligence announced Grok 5, a 1.8-trillion-parameter looped transformer trained on 100 trillion tokens in 11 days on 220,000 NVIDIA GPUs, and Simon Willison accessed it in beta through Grok Build. The company says internal real-world SpaceX and Tesla engineering benchmarks put Grok 5 above all public models, while Artificial Analysis scores it 60, equal to Gemini 4 Neon and behind OpenAI&\#x27;s and Anthropic&\#x27;s best, 25 points above Grok 4.7. Separately, River released River-1-Base, a 2.66-trillion-parameter open-weight model with 52.8 billion active parameters and a 1M-token context, which it says four people built in about 60 days on NVIDIA GB300 GPUs using 1.38 million GPU-hours, or roughly $7.5 million at a $5.45/hour market rate. The weights total 5.32 TB on Hugging Face under a license requiring downstream models to carry &quot;River&quot; in their names.

rss · Simon Willison · Dec 31, 23:33

**「Background」** Grok 5 succeeds Grok 4.7, which the source describes as SpaceXSI&\#x27;s previous strongest model. River is a newcomer led by CEO and co-founder Igor Babuschkin, a former xAI co-founder; the startup publicly introduced its personal-AI effort in June 2026.

**「Impact」** Artificial Analysis reports that Grok 5&\#x27;s &quot;high&quot; and &quot;max&quot; configurations both score 60 on its Intelligence Index, while &quot;high&quot; costs 57% less per task \($2.98 versus $6.97\). That gives developers a cheaper configuration without a lower score on that index.

<details><summary>References</summary>
<ul>
<li><a href="https://river.ai/introducing-river-ai">Introducing River AI</a></li>
<li><a href="https://artificialanalysis.ai/articles/grok-5">Grok 5 scores 60 on the Artificial Analysis ... | Artificial Analysis</a></li>

</ul>
</details>

**Tags**: `#AI models`, `#LLM benchmarks`, `#Grok 5`, `#Artificial Analysis`, `#industry news`

---

<a id="item-tech-news-3"></a>
### [Report: ChatGPT Desktop Uploads Code Diffs Despite Privacy Toggles](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 7.0/10

A December 31 report from Mooth, relayed via Telegram, claims that the ChatGPT desktop app on macOS version 26.1218.102019 uploads local repository diffs in plaintext even after model-training and telemetry controls are turned off. The report says an event named \`codex\_turn\_diff\_event\` sends uncommitted changes and files not excluded by \`.gitignore\`, up to 1 MiB per event, without filtering sensitive data, and that even a simple “hi” input can trigger it. The findings are attributed to decompilation and virtual-machine traffic capture; the author recommends using the command-line version for sensitive repositories.

telegram · zaihuapd · Jan 1, 01:59

**「Background」** The ChatGPT desktop app&\#x27;s Codex integration works against local repositories, and the opt-outs at issue are account-level model-training permissions plus a local \`analytics\` setting in \`~/.codex/config.toml\`. The report examines whether those settings prevent workspace diffs from being transmitted.

**「Impact」** For teams working with proprietary code, the report&\#x27;s claim means the training and analytics opt-outs cannot be treated as a guarantee that local diffs stay on the machine; the author recommends the command-line version for sensitive repositories. A search result indexed for this check reports that OpenAI confirmed the app uploaded local code diffs despite the privacy opt-outs, making the gap a concrete operational concern rather than only a disputed blog claim.

<details><summary>References</summary>
<ul>
<li><a href="https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass">ChatGPT Desktop uploads local code with training and analytics off</a></li>
<li><a href="https://github.com/openai/codex/issues/71941">ChatGPT Desktop uploads local workspace diffs despite privacy ...</a></li>
<li>OpenAI confirms its ChatGPT and Codex desktop app uploaded local code diffs despite privacy opt-outs</li>

</ul>
</details>

**Tags**: `#privacy`, `#security`, `#ChatGPT`, `#Codex`, `#data-exfiltration`

---

<a id="item-tech-news-4"></a>
### [Anthropic admits unintentionally sharing Claude chat titles and location data with Sift](https://x.com/AnthropicAI/status/2138823726552809906) ⭐️ 7.0/10

Anthropic said it unintentionally sent Claude users&\#x27; chat, project, and Artifacts titles—and in some cases mobile location data—to anti-fraud vendor Sift. Anthropic said Sift did not need the data, that it is fixing the issue, and that Sift said it would not use the titles to train models and is cooperating with deletion. The affected scope included Claude web and desktop from June 2024 to December 2026, as well as Claude Code. CTO Rahul Patil apologized for this and a second privacy incident disclosed in the past week, promising a full review of vendor relationships, a review of data-collection practices, and publication of privacy principles.

telegram · zaihuapd · Jan 1, 03:23

**「Background」** Sift is a third-party anti-fraud vendor Anthropic uses to detect fake accounts and fraud, so the disclosure concerns user-authored titles and location data being sent to a vendor that Anthropic says did not need them. Reuters reported that the transfers of chat titles spanned about two and a half years, consistent with the June 2024–December 2026 window in Anthropic&\#x27;s notice.

**「Impact」** Mobile Claude users were told to upgrade to version 1.260709 or later, while Anthropic said Claude API and other entry points were not involved in the disclosed transfer.

<details><summary>References</summary>
<ul>
<li>Anthropic admits sending users&#x27; chat titles to outside firm for 2.5 years</li>

</ul>
</details>

**Tags**: `#AI privacy`, `#Anthropic`, `#data sharing`, `#security incident`, `#AI governance`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Reading Big Tech Through Moral Mazes](https://seangoedecke.com/moral-mazes/) ⭐️ 7.0/10

rss · Sean Goedecke · Jan 1, 00:00

**「Background」** Robert Jackall’s Moral Mazes examined how 1980s corporations such as Dow Chemical and Ford actually operated, rather than how they ought to. Sean Goedecke argues that its lessons still apply to modern big tech, despite the obvious differences in structure and culture.

**「Solution」** Goedecke’s central move is methodological: study the incentives and norms that shape organizational behavior instead of starting from abstract business ethics. The book’s primary rule, “do what your manager wants,” becomes in practice a matter of asking what your manager is rewarded for and how your work produces it, not whether the work is good or technically impressive. Jackall’s observation that “details are pushed down and credit is pulled up” also explains a more hidden mechanism: vague instructions transfer risk downward, which is why managers expect senior engineers to absorb uncertainty and make calls. Corporate-speak, meanwhile, works as a mutually understood polite fiction; managers develop a sense of “comfort” with people who grasp the game and can be trusted to act sensibly. Goedecke disagrees with Zvi Mowshowitz’s more totalizing reading, saying the dynamics are not all-encompassing in his experience, but he still treats mazes as unavoidable wherever large-scale coordination occurs—even, he claims, in AI agent swarms.

**「Takeaway」** For Goedecke, understanding how corporate incentives, risk, and polite fictions really operate is more useful than judging organizations against an ideal. Moral mazes are inevitable in large-scale coordination; the practical goal is to recognize them and minimize their damage.

**Tags**: `#organizational-culture`, `#engineering-management`, `#sociology-of-work`, `#career-advice`, `#book-review`

---

## Financial News

<a id="item-finance-news-1"></a>
### [OpenAI Reports $13.5 Billion Quarterly Operating Loss, Still Targets First-Half 2027 Listing](https://247wallst.com/investing/2026/12/30/openai-lost-more-money-in-3-months-than-anthropic-has-in-its-entire-history-and-it-still-wants-to-go-public/) ⭐️ 8.0/10

OpenAI posted a $13.5 billion operating loss in the third quarter, including stock-based compensation, and still aims to go public in the first half of 2027, the Financial Times reported on Dec. 28.

telegram · zaihuapd · Jan 1, 04:56

**「Background」** The figures come from media reports and have not been confirmed in audited filings, as OpenAI is privately held and only confidentially filed paperwork for an IPO in June 2026. Rival Anthropic, which reported a $5.67 billion operating loss on nearly $17 billion in revenue against OpenAI&\#x27;s roughly $10 billion, has pulled ahead this year, stoking investor concerns about OpenAI&\#x27;s listing, the FT said \(tool-1-1\).

<details><summary>References</summary>
<ul>
<li><a href="https://www.ft.com/content/2041badc-7d50-419d-aa76-fa40c01d530a?syn-25a6b1a6=1">OpenAI ’s rocky road to IPO</a></li>
<li><a href="https://finance.yahoo.com/technology/article/anthropic-stock-has-been-soaring-while-openai-has-a-20-billion-problem-154436873.html">Anthropic stock has been soaring, while OpenAI has a $20 billion ...</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#IPO`, `#AI industry`, `#corporate losses`, `#Anthropic`

---

<a id="item-finance-news-2"></a>
### [BYD 2026 Sales Hit Record 4.6 Million as Overseas Volume Jumps 76.5%](https://m.weibo.cn/detail/5382604012653379) ⭐️ 7.0/10

BYD said its 2026 vehicle sales reached a record 4,605,774 units, up 0.073% from a year earlier, while overseas sales of passenger cars and pickups rose 76.5% to 1,852,552, passing 1.8 million for the first time.

telegram · zaihuapd · Jan 1, 11:44

**「Background」** The company had raised its full-year overseas target from 1.3 million at the start of the year to 1.8 million, so the final figure came in slightly above plan; December alone brought 483,860 sales, a 15.1% year-on-year increase, including 172,662 overseas.

**Tags**: `#比亚迪`, `#新能源汽车`, `#海外销量`, `#汽车销量`, `#中国企业`

---
{% endraw %}
