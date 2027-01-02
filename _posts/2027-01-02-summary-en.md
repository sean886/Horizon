---
layout: default
title: "Horizon Summary: 2027-01-02 (EN)"
date: 2027-01-02
lang: en
---

> From 24 items, 7 important content pieces were selected

---

**Technology News**
1. [Show HN: OoOpsie, an interactive out-of-order CPU pipeline explorer](#item-tech-news-1) ⭐️ 7.0/10
2. [TRELLIS.3 project page presents new 3D model, but weights are unavailable](#item-tech-news-2) ⭐️ 7.0/10
3. [18 KiB C voice activity detector code-vad avoids neural models](#item-tech-news-3) ⭐️ 7.0/10
4. [Simon Willison: 2026 was the year of LLM agents using tools in loops](#item-tech-news-4) ⭐️ 7.0/10
5. [Anthropic says it sent chat titles and location data to Sift](#item-tech-news-5) ⭐️ 7.0/10

**Financial News**
1. [OpenAI Reported $13.5B Third-Quarter Operating Loss While Targeting First-Half 2027 IPO](#item-finance-news-1) ⭐️ 7.0/10
2. [BYD 2026 Sales Hit Record 4.6 Million, Overseas Sales Jump 76.5%](#item-finance-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Show HN: OoOpsie, an interactive out-of-order CPU pipeline explorer](https://ooopsie.dev/) ⭐️ 7.0/10

Matt Godbolt, the creator of Compiler Explorer, has published OoOpsie, a web-based visualizer and interactive explorer for out-of-order CPU pipelines at ooopsie.dev. The site offers a large selection of different CPU types for experimenting with how out-of-order execution behaves. Godbolt says the site was written with heavy AI assistance, with more details in a linked post.

hackernews · mattgodbolt · Jan 1, 13:29 · [Discussion](https://news.ycombinator.com/item?id=51146566)

**「Background」** In an out-of-order CPU, instructions are dispatched and executed as soon as their operands are available rather than strictly in program order, so pipeline behavior depends on scheduling models, port availability, and dependencies rather than source order alone. LLVM&\#x27;s Machine Code Analyzer \(llvm-mca\) already offers a static, command-line way to inspect this: it parses assembly into MCInst sequences and runs them through a pipeline module using LLVM&\#x27;s per-CPU scheduling models to produce a performance report. OoOpsie applies an interactive visual approach to the same class of pipeline behavior across a selection of processor models.

**「Community discussion」** Commenters praised the project as a teaching tool and pointed to LLVM&\#x27;s llvm-mca as a command-line alternative that prints pipeline timelines. One user said the display is information-dense on a smartphone and argued the 3D interface should be dropped because it is blurry and slow without adding value; another asked for a video walkthrough.

<details><summary>References</summary>
<ul>
<li><a href="https://llvm.org/docs/CommandGuide/llvm-mca.html">llvm - mca - LLVM Machine Code Analyzer - LLVM</a></li>
<li><a href="https://hexmos.com/freedevtools/man-pages/user-commands/compilers-and-assemblers/llvm-mca/">llvm - mca - LLVM Machine Code Analyzer - Manual Page</a></li>

</ul>
</details>

**Tags**: `#CPU microarchitecture`, `#out-of-order execution`, `#performance analysis`, `#interactive visualization`, `#developer tools`

---

<a id="item-tech-news-2"></a>
### [TRELLIS.3 project page presents new 3D model, but weights are unavailable](https://microsoft.github.io/TRELLIS.3/) ⭐️ 7.0/10

The TRELLIS.3 project page presents a new iteration of Microsoft&\#x27;s 3D generative model family, but no model weights are currently available, making it a project announcement rather than a runnable release. Commenters focused on practical 3D asset workflows, including using the earlier TRELLIS 2 for image-to-3D generation, animation, and bone mapping, while noting that raw outputs can be high-poly or not game-ready without additional processing.

hackernews · lasajar · Jan 1, 17:06 · [Discussion](https://news.ycombinator.com/item?id=51148915)

**「Background」** TRELLIS is Microsoft&\#x27;s family of 3D generative models built on Structured 3D Latents \(SLAT\), trained with a two-stage pipeline that first generates the sparse structure of the latents and then generates latent vectors for the non-empty cells, conditioned on text prompts or images \[tool-2-1\]. The official TRELLIS repository described the method as surpassing existing approaches while offering flexible output-format selection and local 3D editing capabilities \[tool-2-3\].

**「Impact」** Developers planning a local 3D asset pipeline cannot yet test TRELLIS.3 because its weights are unavailable; the discussion indicates that current production-style work still relies on TRELLIS 2 or alternative tools.

**「Community discussion」** One commenter described a working pipeline that uses TRELLIS 2 to generate a game skin, renders separate animation videos, and maps bones to the result, while another argued that such models often produce high-poly or slightly off meshes that need a hybrid workflow to become game-ready. A further commenter said tools such as Astra 6.3 and Fable 5.2 can let developers skip 3D generative models entirely.

<details><summary>References</summary>
<ul>
<li><a href="https://microsoft.github.io/TRELLIS/">TRELLIS: Structured 3D Latents for Scalable and Versatile 3D ...</a></li>
<li><a href="https://github.com/microsoft/TRELLIS">GitHub - microsoft/TRELLIS: Official repo for paper ...</a></li>

</ul>
</details>

**Tags**: `#3D generative AI`, `#Microsoft`, `#machine learning`, `#game development`, `#model release`

---

<a id="item-tech-news-3"></a>
### [18 KiB C voice activity detector code-vad avoids neural models](https://arxiv.org/abs/2612.49265) ⭐️ 7.0/10

An arXiv paper describes code-vad, an open-source voice activity detector implemented in roughly 18 KiB of C using hand-refined DSP heuristics rather than a neural network. According to the paper, the detector was built through an iterative heuristic-learning workflow that refines explicit DSP code against fixed evaluation gates, and the work includes benchmark comparisons with neural VADs such as Silero VAD.

hackernews · freelaptops · Jan 1, 20:54 · [Discussion](https://news.ycombinator.com/item?id=51152038)

**「Background」** Voice activity detection \(VAD\) classifies short audio frames as speech or non-speech, and embedded and edge deployments often use compact neural detectors to balance accuracy against a small footprint. The preprint describes code-vad, by Jiasheng Zhuang, Yuan-Hang Zhang, and Xinghan Chen, as a streaming C99 VAD implemented with classical DSP heuristics rather than a neural network; the authors report a roughly 18 KiB shared-library build, zero heap allocation, and an 801× real-time factor on their development benchmark.

**「Impact」** Embedded and edge-audio developers gain a small C-based option that does not require a neural-model runtime, but the reported compiler sensitivity means runtime performance should be verified under the target build settings before preferring it over a neural VAD.

**「Community Discussion」** A commenter who ran benchmarks, dangoodmanUT, reported that Silero VAD was faster and that compiler tuning produced a 60% speedup for the C detector. Other commenters emphasized scope: jstanley noted that VAD is not speech-to-text, while wodenokoto argued that it is closer to detecting non-background noise than to true speech recognition.

<details><summary>References</summary>
<ul>
<li><a href="https://runtimewire.com/article/code-vad-fits-speech-detection-into-an-18-kib-c-library">code-vad fits speech detection into an 18 KiB C library</a></li>
<li><a href="https://daily.steinslab.io/en/events/2027-01-02-18kb-c-speech-detection/">Speech Detection in 18 KiB of Pure C: 800x Real-Time Without ...</a></li>

</ul>
</details>

**Tags**: `#voice activity detection`, `#digital signal processing`, `#embedded audio`, `#low-resource computing`, `#open source`

---

<a id="item-tech-news-4"></a>
### [Simon Willison: 2026 was the year of LLM agents using tools in loops](https://simonwillison.net/2027/Jan/1/2026-in-llms/) ⭐️ 7.0/10

Simon Willison’s annual LLM retrospective frames 2026 around agents that run tools in a loop toward a goal, arguing that this pattern produced useful software agents while also creating new vulnerabilities and security concerns. He introduces three capability tiers: agent-class models such as OpenAI’s GPT-5.1 and Anthropic’s Claude Opus 4.5 from November 2025; goal-class models beginning with Claude Fable/Mythos 5 in June 2026, later including Claude Opus 5.5 and GPT-6 Astra; and imagination-class models represented by Gemini 4 Neon, GPT-6.3 Astra, and Claude Opus 5.6 in late 2026. He also notes SpaceX’s Grok 5 was announced on December 31 but was not yet generally available, and says the shift has transformed software development and produced early signs of recursive self-improvement. The supplied excerpt is truncated before the supporting sections, so claims about vulnerabilities, cryptography, mathematics, and business impact cannot be evaluated from the available text.

rss · Simon Willison · Jan 1, 23:58

**「Background」** Willison has published this annual LLM retrospective since 2023; in the 2024 edition he noted that the term &quot;agent&quot; had no shared definition, and in 2025 he highlighted &quot;an agent runs tools in a loop to achieve a goal&quot; as a useful, emerging framing. He now retroactively identifies OpenAI&\#x27;s GPT-5.1 and Anthropic&\#x27;s Claude Opus 4.5, both released in November 2025, as the first agent-class models because they could reliably drive coding harnesses such as Codex and Claude Code.

**「Impact on software teams」** Software teams can now use agent harnesses such as Codex and Claude Code as reliable daily drivers, but the same tools-in-a-loop pattern has also “flooded the world with new software vulnerabilities.” That makes human review and security testing of agent-generated changes especially important, even when most code is AI-written.

**Tags**: `#LLM agents`, `#AI-assisted programming`, `#AI industry`, `#annual retrospective`, `#recursive self-improvement`

---

<a id="item-tech-news-5"></a>
### [Anthropic says it sent chat titles and location data to Sift](https://x.com/AnthropicAI/status/2138823726552809906) ⭐️ 7.0/10

Anthropic updated its support page to acknowledge that it mistakenly sent users&\#x27; chat, project, and Artifacts titles to anti-fraud vendor Sift, and in some cases mobile device location data. The company said Sift did not need the data and that it is fixing the issue and working with Sift to delete the information; Sift said it will not train models on the titles. Anthropic said the exposure affected Claude web and desktop from June 2024 through December 2026 and Claude Code, while Claude API was not involved. After the disclosure, Anthropic CTO Rahul Patil apologized for two privacy incidents reported in the past week and pledged to publish privacy principles, review all vendor relationships, reassess data collection, and add staff and infrastructure.

telegram · zaihuapd · Jan 1, 03:23

**「Background」** Anthropic uses Sift, an outside vendor, to detect fake accounts and fraudulent sign-ups, and it says the unintended sharing of titles and location data came to light recently. Reports say the disclosure originated in an update to Anthropic&\#x27;s official support page, and that CTO Rahul Patil apologized in a post on X for this and a second privacy incident disclosed the same week, promising a supplier review and a reassessment of data collection.

**「Impact」** Anthropic&\#x27;s notice says Claude mobile users need to upgrade to version 1.260709 or later, while the company states that Claude API was not affected by the data sharing.

<details><summary>References</summary>
<ul>
<li>Anthropic’s Indian-origin CTO Rahul Patil apologises for privacy incidents, admits ‘many mistakes’ | Hindustan Times</li>
<li>Anthropic apologizes for sharing Claude chat titles and location data</li>
<li>Anthropic CTO Apologizes, Orders Audit After Sharing Claude User Data With Sift | Technology</li>

</ul>
</details>

**Tags**: `#AI隐私`, `#Anthropic`, `#数据泄露`, `#第三方供应商风险`, `#用户信任`

---

## Financial News

<a id="item-finance-news-1"></a>
### [OpenAI Reported $13.5B Third-Quarter Operating Loss While Targeting First-Half 2027 IPO](https://247wallst.com/investing/2026/12/30/openai-lost-more-money-in-3-months-than-anthropic-has-in-its-entire-history-and-it-still-wants-to-go-public/) ⭐️ 7.0/10

The Financial Times reported on December 28 that OpenAI posted a $13.5 billion operating loss in the third quarter, including stock-based compensation — more than Anthropic&\#x27;s cumulative operating losses since its 2021 founding — while still targeting an IPO in the first half of 2027. The figures come from media reports and have not been confirmed by audited filings; OpenAI, which is not yet public, reportedly filed confidentially for the listing in June 2026.

telegram · zaihuapd · Jan 1, 04:56

**「Background」** Anthropic, founded in 2021, has accumulated operating losses since launch that the reported third-quarter figure exceeds, and OpenAI said in June 2026 that it had confidentially submitted IPO paperwork; the loss figures come from media reports and have not been confirmed in audited filings.

<details><summary>References</summary>
<ul>
<li>OpenAI Lost More Money in 3 Months Than Anthropic Has in Its Entire History — and It Still Wants to Go Public.</li>
<li>OpenAI Lost More Money in 3 Months Than Anthropic Has in Its History | Tech Bytes</li>

</ul>
</details>

**Tags**: `#OpenAI`, `#IPO`, `#AI industry`, `#operating loss`, `#Anthropic`

---

<a id="item-finance-news-2"></a>
### [BYD 2026 Sales Hit Record 4.6 Million, Overseas Sales Jump 76.5%](https://m.weibo.cn/detail/5382604012653379) ⭐️ 7.0/10

BYD reported 2026 annual sales of 4,605,774 vehicles, a record high and up 0.073% year over year, according to the company announcement reported on January 1. Overseas passenger-vehicle and pickup sales reached 1,852,552, up 76.5% and surpassing 1.8 million for the first time. December sales were 483,860 vehicles, up 15.1% year over year.

telegram · zaihuapd · Jan 1, 11:44

**「背景」** 比亚迪在年初为2026年设定的海外销量目标是130万辆，此后上调至180万辆。据行业媒体报道，上一年海外乘用车及皮卡销量约占其全球销量的23%。

**「Impact」** With total sales essentially flat, exports were BYD&\#x27;s growth engine in 2026: earlier 2026 data showed overseas deliveries rising 80% year over year in May and making up 42% of total sales, offsetting domestic weakness — a shift that for Chinese automakers has come alongside profit per vehicle running about 30% below 2023 levels, according to Bloomberg-compiled data.

<details><summary>References</summary>
<ul>
<li>海外销量激增76.5%，比亚迪全球盘子却只挪动0.07% | NewsCase</li>
<li><a href="https://bydtoday.com/byd-overseas-sales-record-may-2026-160k-international-markets-analysis/">BYD Overseas Sales Hit Record 160K in May 2026 : 80% Growth</a></li>
<li><a href="https://www.bloomberg.com/graphics/2026-chery-byd-china-automakers-export-boom-cost/">BYD , Chery-Led China Auto Exports Boom Comes With $270 Billion...</a></li>

</ul>
</details>

**Tags**: `#BYD`, `#electric vehicles`, `#overseas sales`, `#China auto market`, `#annual sales`

---