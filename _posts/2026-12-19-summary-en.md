---
layout: default
title: "Horizon Summary: 2026-12-19 (EN)"
date: 2026-12-19
lang: en
---

> From 48 items, 16 important content pieces were selected

---

**Technology News**
1. [Google Releases Gemini Helium for High-Throughput, Multi-Step Workloads](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenAI GPT-Live-1.2 brings full-duplex video to ChatGPT voice](#item-tech-news-2) ⭐️ 8.0/10
3. [Meta Releases Muse Glimmer 1.5, a 30B Dense Open-Weights Model](#item-tech-news-3) ⭐️ 7.0/10
4. [Anthropic open-sources Rattle, a dependently typed research language](#item-tech-news-4) ⭐️ 7.0/10
5. [Immich v4.0 Release Draws Discussion of Backup and Deployment](#item-tech-news-5) ⭐️ 7.0/10
6. [Google adds LiteRT accelerators for faster desktop Gemma 4 inference](#item-tech-news-6) ⭐️ 7.0/10
7. [Libjpeg-turbo maintainer questions project’s future and value of 17 years’ work](#item-tech-news-7) ⭐️ 7.0/10
8. [CockroachDB moves new versions to closed source](#item-tech-news-8) ⭐️ 7.0/10
9. [Commentary Argues AI Benchmarks Are Misleading and Need Rigor](#item-tech-news-9) ⭐️ 7.0/10
10. [chonk.cpp reports ~108 tok/s decoding 95B Mistral 5 Nano on one RTX 3090](#item-tech-news-10) ⭐️ 7.0/10
11. [Report alleges UK tax agency failed to tell 8.5M of data theft](#item-tech-news-11) ⭐️ 7.0/10
12. [Redis confirms GitHub breach reached a package signing key](#item-tech-news-12) ⭐️ 7.0/10
13. [Huawei Targets Over 2 Million AI Chip Shipments in 2027 as HBM Shortage Looms](#item-tech-news-13) ⭐️ 7.0/10
14. [Nvidia asks cloud firms to vet downstream AI-chip users](#item-tech-news-14) ⭐️ 7.0/10

**Financial News**
1. [Fed Weighs Changes to Dot Plot and Economic Projections](#item-finance-news-1) ⭐️ 8.0/10
2. [New York Fed&\#x27;s Williams Says AI Demand May Require Higher Rates](#item-finance-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Google Releases Gemini Helium for High-Throughput, Multi-Step Workloads](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) ⭐️ 8.0/10

Google has released Gemini Helium, a Gemini model aimed at high-throughput workloads, parallel sub-agents, and complex multi-step tasks. Google says that under default thinking settings Helium matches the highest intelligence level of Hydrogen while producing more than 40% fewer output tokens, and that medium-thinking mode is expected to cut costs by 20% to 30% in an internal real-time coding test. Helium costs $1.50 per million input tokens and $7.50 per million output tokens, supports a 1-million-token context window, and is available starting today in the Gemini API, Google AI Studio, Google Antigravity, enterprise Gemini, the Gemini app, and Google AI Pro and Ultra subscriptions.

hackernews · \_hmj · Dec 18, 16:33 · [Discussion](https://news.ycombinator.com/item?id=50953587)

**「Context」** Google is positioning Gemini Helium against Hydrogen, its earlier Gemini model, claiming that Helium matches Hydrogen&\#x27;s highest intelligence level under default thinking settings while producing more than 40% fewer output tokens. That comparison establishes the baseline for the release&\#x27;s efficiency claims rather than a new capability tier.

**「Impact」** Developers can use Helium today through the Gemini API, Google AI Studio, Google Antigravity, and enterprise Gemini, with a 1-million-token context window; the projected 20% to 30% medium-thinking cost reduction comes from an internal Google coding test and should not be assumed for other workloads.

**「Community discussion」** Commenters widely criticized Google&\#x27;s Gemini naming as difficult to follow when comparing models across providers. One developer reported that Helium was the best-performing Google model on a Minecraft multi-agent benchmark suited to latency-sensitive work, while another questioned Gemini&\#x27;s drafting quality in paid Gmail and Docs.

**Tags**: `#AI models`, `#Google Gemini`, `#LLM releases`, `#benchmarking`, `#community discussion`

---

<a id="item-tech-news-2"></a>
### [OpenAI GPT-Live-1.2 brings full-duplex video to ChatGPT voice](https://openai.com/index/introducing-gpt-live-1-2) ⭐️ 8.0/10

OpenAI has reportedly released GPT-Live-1.2, a voice model that lets ChatGPT listen, speak, and see simultaneously through live camera video and mobile screen sharing. The relay states that Plus, Pro, Business, and Enterprise users get it by default, while Free and Go users default to a GPT-Live-1.2 Quip variant; video and screen sharing are available on iOS and Android, and developers can use the model and video features through the API. ChatGPT also gains 15 voices for a total of 41, though the supplied item is only a brief relay without full announcement details or independent verification.

telegram · zaihuapd · Dec 18, 16:03

**「Background: from full-duplex audio to video」** Full-duplex in a voice model means it can listen while it is speaking, rather than waiting for a turn to finish, which is what makes interruptions and overlapping speech feel like a natural conversation. OpenAI&\#x27;s earlier voice mode applied that capability to audio only, so the model&\#x27;s view of the user&\#x27;s surroundings came from whatever the user described; GPT-Live-1.2 extends the same simultaneous channel to continuous camera video and screen sharing, with coverage of the launch also reporting native full-duplex video support plus 15 new voices.

**「Plan and platform limits on live video」** Because the video and screen-sharing features are offered only in the iOS and Android apps, and because Free and Go accounts default to GPT-Live-1.2 Quip rather than the full model, desktop and free-tier users should not assume the same behavior. Developers who need the video capability must access it through the API instead.

**「Community discussion」** One commenter questioned who the model is meant for and what problem it solves, while a long-time tester said recent OpenAI audio models felt like performance downgrades, particularly for natural, long-running live conversations. Another commenter reported wiring GPT-Live-1.2 into a gaming MCP to receive an H.264 stream and summon real-time assistance, replacing an approach based on extracted screen-recording frames and heuristic models.

<details><summary>References</summary>
<ul>
<li>ChatGPT gets full-duplex video with GPT-Live-1.2</li>
<li>OpenAI launches GPT-Live-1.2 with full-duplex video</li>
<li>OpenAI GPT-Live-1.2: Live Video in ChatGPT, API Pricing and Voices - i10X News</li>
<li>GPT-Live-1.2: OpenAI&#x27;s Full-Duplex Voice Model With Live Video, Pricing, Benchmarks and How to Use It</li>

</ul>
</details>

**Tags**: `#OpenAI`, `#ChatGPT`, `#multimodal AI`, `#real-time voice`, `#API`

---

<a id="item-tech-news-3"></a>
### [Meta Releases Muse Glimmer 1.5, a 30B Dense Open-Weights Model](https://dev.meta.ai/models/muse-glimmer) ⭐️ 7.0/10

Meta has released Muse Glimmer 1.5, an open-weights 30B dense model published on Hugging Face, pitched at improved coding and vision \(document and screen reading\) over version 1.0. The submitted item is mainly a link to the model page, and one commenter noted Meta did not post a direct listing link, supplying the Hugging Face URL instead. Commenters say the coding gains are noticeable — one reports it produced a custom context-menu solution for a Swift macOS app that a larger Qwen model needed heavy prompting to reach — while noting the model is substantially slower than comparably sized alternatives. Independent evaluations posted by a commenter rate image-to-HTML output as much improved over 1.0 but still only &quot;barely usable.&quot;

hackernews · giancarlostoro · Dec 18, 21:24 · [Discussion](https://news.ycombinator.com/item?id=50957517)

**「Background」** Muse Glimmer 1.5 is a follow-up to Meta&\#x27;s earlier Muse Glimmer 1.0, which had already circulated as a local open-weights model that commenters found more capable than expected but slow on consumer hardware such as an M1 Max. Meta now describes 1.5 as its strongest local open model, a 30-billion-parameter dense multimodal language model aimed at agentic and coding tasks, with an eval comparing it directly against 1.0 reporting gains in image-to-HTML work.

**「Impact for Developers」** Because the model is dense at 30B parameters, rather than a mixture-of-experts activating a small fraction per token, it needs enough memory to hold the full weight set and is likely to run slower on the same hardware; one commenter observed it was &quot;very much slower than Qwen 4 35B&quot; on an M1 Max. Anyone deploying it for screenshot or document-to-HTML extraction should expect it to recover basic layout structure without fine detail and budget for human review, and evaluators note its benchmark scores land near those of Mistral 5 Nano despite the far larger active parameter count.

**「Community Discussion」** Commenters disagreed mainly about where the model sits in the field: one found it unexpectedly &quot;useful and clever&quot; and the strongest result on a personal coding test, while another judged its benchmarks comparable to Mistral 5 Nano and its speed a drawback, and a third rated its image-to-HTML capability a large step up from 1.0 yet not production-ready. Those are individual impressions from comments, not consensus or independently verified measurements.

<details><summary>References</summary>
<ul>
<li>Muse Glimmer 1.5: Pushing the Frontier of Local Agentic Models</li>

</ul>
</details>

**Tags**: `#open-weights LLMs`, `#Meta`, `#model release`, `#multimodal vision`, `#LLM benchmarks`

---

<a id="item-tech-news-4"></a>
### [Anthropic open-sources Rattle, a dependently typed research language](https://github.com/anthropics/rattle) ⭐️ 7.0/10

Anthropic has published Rattle on GitHub under the Apache 2.0 license as a research preview: a Rust-style dependently typed language focused on end-to-end verification down to executable bytes for a target processor. The project says it is not maintained and is not accepting contributions, and presents its performance targets—debug builds 10x faster than Rust and under 100 ms from edit to binary in incremental mode—as goals rather than demonstrated results.

hackernews · guybedo · Dec 18, 16:15 · [Discussion](https://news.ycombinator.com/item?id=50953345)

**「What Rattle is building on」** A dependently typed language allows its type system to express properties that depend on runtime values, rather than only fixed types. In this context, end-to-end verification means checking the program through compilation down to the executable bytes produced for the target processor.

**「Adoption and verification caveats」** Developers evaluating Rattle should treat it as a read-only research artifact rather than a dependency: the Apache 2.0 repository is an unmaintained preview that does not accept contributions, and the 10x debug-build and sub-100ms incremental figures are stated aims rather than measured results. Teams trying to judge the end-to-end verification claim will need to check which cases the compiler documentation lists as unsupported, since one commenter reported finding no stated fairness assumption to anchor the refinement theorem.

**「Community discussion」** In the Hacker News thread, a creator posting as sujayakar, alongside Ben Driscoll and Rohan Yadav, answered questions and described the release as an early research artifact intended to share ideas and seek feedback. Commenters scrutinized the verification claims: one said the assumptions behind the refinement theorem are difficult to evaluate because the documentation offers examples of what is unsupported rather than stating which notion of fairness is assumed, while another argued that human understanding should be treated as a fourth pillar of language design in the AI era.

<details><summary>References</summary>
<ul>
<li>GitHub - anthropics/rattle · GitHub</li>

</ul>
</details>

**Tags**: `#programming languages`, `#formal verification`, `#compilers`, `#AI-assisted development`, `#research artifacts`

---

<a id="item-tech-news-5"></a>
### [Immich v4.0 Release Draws Discussion of Backup and Deployment](https://immich.app/blog/v4.0.0-release) ⭐️ 7.0/10

Immich has released v4.0, a major version of its open-source, self-hosted photo management platform, though the supplied item contains no release notes describing specific features or compatibility changes. Discussion around the release focused on operational concerns: backing up and restoring a containerized installation, keeping family devices connected over Tailscale, and whether media should be encrypted by the application. Commenters reported using Immich in mixed iOS/Android households and cited both its direct access to files on disk and the manual work needed for reliable recovery.

hackernews · crtasm · Dec 18, 21:51 · [Discussion](https://news.ycombinator.com/item?id=50957839)

**「Prior release candidates」** Immich v4.0 follows a run of pre-release builds of the same major version: the project&\#x27;s GitHub releases page documented v4.0.0-rc.2 as introducing &quot;new API breaking changes&quot; along with bug fixes, published together with draft release notes and instructions for running the candidate. That record indicates the v4.0 line was already signalling compatibility changes before the stable release.

**「PostgreSQL upgrade planning」** The release notes flag that most Immich instances are still on the long-standing pg14 default, now outdated, so operators should verify their PostgreSQL version and have an upgrade path in place before deploying v4.0.

**「Community Discussion」** One commenter said backup and restore currently require stopping the container and writing a custom shell script for the database, media, and other directories, arguing that nontechnical family members could not recover photos after the primary administrator dies. Another said they chose Immich over Ente because it does not perform its own encryption, leaving photos visibly accessible on disk, while a Tailscale user reported occasional lost connections that require manual reconnection.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/immich-app/immich/releases">Releases · immich -app/ immich · GitHub</a></li>
<li>Release v4.0.0 | Immich Blog</li>

</ul>
</details>

**Tags**: `#open source`, `#self-hosting`, `#photo management`, `#software release`, `#backup`

---

<a id="item-tech-news-6"></a>
### [Google adds LiteRT accelerators for faster desktop Gemma 4 inference](https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/) ⭐️ 7.0/10

Google announced new LiteRT accelerators aimed at faster desktop inference for Gemma 4, according to its developer blog. A benchmark cited in the discussion reports that a portable Gemma 4 E2B model on the Apple Neural Engine summarized a 16k-token input to 128 tokens 1.5x faster while using 13.2x less energy than LiteRT&\#x27;s GPU path on a MacBook Pro with an M4 Pro. These are vendor-post claims rather than independently verified results, and the supplied material does not detail broader hardware support or availability.

hackernews · xnx · Dec 18, 14:57 · [Discussion](https://news.ycombinator.com/item?id=50952346)

**「Background」** LiteRT is Google&\#x27;s on-device inference runtime within Google AI Edge, and LiteRT-LM is its cross-platform path for deploying LLMs on Android, iOS, web, and desktop with GPU and NPU acceleration. InfoQ has reported that the stack added native Gemma 4 Multi-Token Prediction drafters, claimed to deliver up to 2.2x faster inference, before this desktop accelerator update.

**「Deployment consideration」** For developers targeting local long-context code generation on NVIDIA RTX GPUs, TensorRT RTX is the concrete new backend: Google reports that at 64k context on an RTX 5080, LiteRT runs prefill 1.6x faster and decode 1.4x faster than llama.cpp. Teams should benchmark both phases on their own models before switching, since this is a vendor-reported result and commenters note that NPU efficiency gains do not necessarily translate to decode-heavy workloads.

**「Community discussion」** Commenters focused on the benchmark&\#x27;s prefill-heavy workload: one noted that NPUs handle prefill well but struggle with decode compared with GPUs, suggesting a hybrid approach using the NPU for preprocessing and the GPU for decode on shared-memory systems. Another argued that smaller Gemma models have been overlooked amid coding-focused interest in LLMs and awkward earlier model sizes.

<details><summary>References</summary>
<ul>
<li><a href="https://developers.google.com/edge/litert-lm">Google AI Edge | Google for Developers</a></li>
<li><a href="https://www.infoq.com/news/2026/06/google-litertlm-gemma4/">Google LiteRT -LM Speeds up Local Inference up to 2.2x with Gemma ...</a></li>
<li><a href="https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/">Run Gemma 4 faster on desktop with new LiteRT accelerators</a></li>

</ul>
</details>

**Tags**: `#on-device AI`, `#LiteRT`, `#Gemma`, `#NPU acceleration`, `#energy efficiency`

---

<a id="item-tech-news-7"></a>
### [Libjpeg-turbo maintainer questions project’s future and value of 17 years’ work](https://github.com/libjpeg-turbo/libjpeg-turbo/discussions/959) ⭐️ 7.0/10

In a GitHub discussion, libjpeg-turbo’s maintainer questioned the project’s future and whether companies that benefit from the widely deployed codec library value his 17 years of maintenance experience. The post was framed as a call for those companies to decide whether that experience is worth something, and the supplied material does not indicate any concrete funding or governance change.

hackernews · Y-bar · Dec 18, 14:18 · [Discussion](https://news.ycombinator.com/item?id=50951802)

**「Background」** libjpeg-turbo is a widely deployed JPEG codec library that downstream software, including browsers and image-processing tools, relies on for encoding and decoding, usually as an invisible dependency rather than a user-facing application. Its maintainer has spent 17 years working on the codebase, and the project&\#x27;s future funding depends on companies that benefit from it deciding whether that experience is worth supporting.

**「Impact」** Because libjpeg-turbo is described as the most widely used JPEG library — powering image handling in browsers and applications and generally 2–6x faster than libjpeg via SIMD acceleration — downstream projects and vendors have no alternate supply of maintenance if the maintainer steps back from his 17 years of work on the codebase. Commenters who depend on the library argue that, without funding or a willing fork from beneficiary companies, security reports and bug fixes may go unaddressed.

**「Community discussion」** Commenters proposed models such as “one-way open source” with vetted contributors and paid participation, or keeping the code free while charging for test suites and benchmarks, and some urged the maintainer to step back before reaching burnout. One commenter disputed the maintainer’s account of security reporting, saying he filed a 2024 report that was eventually fixed but that the maintainer rewrote and landed the fix under his own name; that allegation was not independently verified in the supplied material.

<details><summary>References</summary>
<ul>
<li>The Future of libjpeg-turbo · libjpeg-turbo libjpeg-turbo · Discussion #959 · GitHub</li>
<li>libjpeg-turbo freezes new features until at least 2028 · freenode</li>
<li>Libjpeg-Turbo maintainer warns of unsustainable AI-driven bug reports</li>
<li><a href="https://en.wikipedia.org/wiki/Libjpeg">libjpeg - Wikipedia</a></li>
<li><a href="https://github.com/libjpeg-turbo/libjpeg-turbo">GitHub - libjpeg-turbo/libjpeg-turbo: Main libjpeg-turbo ...</a></li>
<li><a href="https://infrastructure-heroes.org/projects/libjpeg-turbo/">libjpeg-turbo | Infrastructure Heroes</a></li>

</ul>
</details>

**Tags**: `#open source sustainability`, `#libjpeg-turbo`, `#maintainer burnout`, `#critical infrastructure`, `#security reporting`

---

<a id="item-tech-news-8"></a>
### [CockroachDB moves new versions to closed source](https://www.cockroachlabs.com/blog/source-code-protection/) ⭐️ 7.0/10

Cockroach Labs plans to make new CockroachDB versions closed source, ending source availability for future releases. Commenters note that the linked article dates from September and that CockroachDB had been source-available since 2019, so the change ends that model rather than introducing a new one. They also say release 23.1.28 was the last Business Source release and was relicensed under Apache v2 in April 2026. Existing forks include Oxide&\#x27;s, based on 22.1, and a Cloudflare fork described in a job listing as underpinning products including Durable Objects.

hackernews · aghuang · Dec 18, 20:50 · [Discussion](https://news.ycombinator.com/item?id=50957123)

**「Earlier licensing shift」** CockroachDB has been source-available rather than open source since 2019, when Cockroach Labs adopted the Business Source License; a commenter notes that the last release under that license, v23.1.28, was later re-licensed under Apache 2.0 in April 2026. According to the same discussion, earlier code lines continue in separate forks, including Oxide&\#x27;s fork of the 22.1 series.

**「Impact」** Teams that need to inspect, patch, or build custom modifications from new CockroachDB releases will no longer be able to do so from source and must either stay on older releases or maintain a fork. Commenters point to Cloudflare hiring engineers for its own fork, while Oxide&\#x27;s fork tracks 22.1.

**「Community discussion」** One commenter said the move is simply better for Cockroach Labs&\#x27; business, while another argued that closed source is only security through obscurity and that AI-assisted reverse engineering makes that protection weaker. Others pointed to the timing of Cloudflare&\#x27;s hiring for its fork as notable.

**Tags**: `#CockroachDB`, `#open-source licensing`, `#databases`, `#industry news`

---

<a id="item-tech-news-9"></a>
### [Commentary Argues AI Benchmarks Are Misleading and Need Rigor](https://hamel.dev/blog/posts/benchmarks/) ⭐️ 7.0/10

A commentary post, &quot;Lies, Damned Lies, and AI Benchmarks,&quot; argues that AI benchmarks can be misleading and that model evaluation needs more experimental rigor. No article text or benchmark data was supplied, so the post&\#x27;s specific claims and evidence cannot be independently checked from this item; it is an analysis piece rather than a new benchmark or model release.

hackernews · matt\_d · Dec 18, 08:44 · [Discussion](https://news.ycombinator.com/item?id=50948647)

**「Background」** Concerns about the validity of public LLM benchmarks are longstanding enough that Epoch AI now audits widely used benchmarks and collects previously discovered flaws in a central, browsable table. Building on that record, Hamel Husain and Antaripa Saha&\#x27;s December 17, 2026 article examines perverse incentives in benchmark construction and illustrates the problem by reading model traces, citing cases such as a prompt that contradicts what the benchmark claims to measure and a grader that fails a valid answer for missing a keyword. The piece also notes that awareness of these defects among benchmark creators has not prevented results from flawed versions from continuing to circulate.

**「Community Discussion」** Commenters raised concrete evaluation problems: one said coding benchmarks are easy to game because models can trivially satisfy visible tests, whereas hiding tests makes scores depend on guessing the specification; another proposed signal-to-noise ratios from repeated runs to flag noisy benchmarks, and a third called AI a pseudo-experimental science lacking mature-field rigor. A separate commenter argued frontier models are too &quot;jagged&quot; for benchmarks to guide model choice and reported selecting them by task, such as coding, multimodal work, and research or report writing.

<details><summary>References</summary>
<ul>
<li><a href="https://hamel.dev/blog/posts/benchmarks/">Lies, Damned Lies, and AI Benchmarks – Hamel’s Blog</a></li>
<li><a href="https://hamelhusain.substack.com/p/lies-damned-lies-and-ai-benchmarks">Lies, Damned Lies, and AI Benchmarks - hamelhusain.substack.com</a></li>

</ul>
</details>

**Tags**: `#AI benchmarks`, `#model evaluation`, `#LLMs`, `#experimental rigor`, `#machine learning`

---

<a id="item-tech-news-10"></a>
### [chonk.cpp reports ~108 tok/s decoding 95B Mistral 5 Nano on one RTX 3090](https://github.com/V3sr/chonk.cpp) ⭐️ 7.0/10

An open-source inference project, chonk.cpp, claims roughly 108 tokens per second of decode throughput for the 95B Mistral 5 Nano model on a single RTX 3090, run with Q8\_0 quantization and MTP-2 speculative decoding. In a v1.1 update posted in the thread, the author reports that at 32K context prefill rose from 412.51 to 1,625.37 tok/s and decode from 67.63 to 79.33 tok/s across the same Q8\_0/MTP-2 configuration, and that Q6\_K reached 1,605 tok/s prefill on a 4K prompt of mixed prose cycling through 12 paragraphs. All of these numbers are author-reported on his own hardware with no independent verification or implementation detail in the supplied material, and the thread does not explain why the headline 107.9 tok/s figure exceeds the 79.33 tok/s decode result at 32K.

hackernews · V3sr · Dec 18, 19:57 · [Discussion](https://news.ycombinator.com/item?id=50956530)

**「Model architecture」** Mistral 5 Nano is an open-weight 95.2B-parameter mixture-of-experts model with 6.7B active parameters, jointly pretrained with NVIDIA and post-trained by Mistral, according to Mistral&\#x27;s documentation and a GGUF model listing. In a mixture-of-experts model, only the active subset is computed for each token, while the full set of weights must still be stored, which makes single-GPU deployment plausible but memory-constrained.

**「Impact」** Because the reported throughput depends on quantization level, context length, and speculative decoding settings, users should expect to measure their own configuration before relying on the headline figure: one commenter reports reaching about 70 tok/s after getting it running on an RTX 4090 and says it needs more tuning. Prospective users with less than 24GB of VRAM, such as a commenter with two 16GB RTX 5060 Ti cards plus 64GB of DDR5, would still need to confirm whether the 95B model fits at all, and another commenter cites benchmarks indicating Mistral 5 Nano supports offloading MoE weights to system RAM.

**「Community Discussion」** Commenters focused on portability and real-world fit: matsz asked whether chonk.cpp works on Linux and reported about 70 tok/s on an RTX 4090, while brunoocto questioned whether a 95B model would fit on two 16GB RTX 5060 Ti cards with 64GB of DDR5. xrd, who runs Qwen3.8 and a Q4 Inkling-2-Mini within a 24GB VRAM budget, asked whether Mistral 5 Nano is worth trying given its reported vision projection support and MoE offloading, and throwa356262 noted that Nvidia sponsored Mistral 5 yet had not released comparable software itself.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF">unsloth/NemoChonk- Nano - 95 B -A7B-Preview-GGUF · Hugging Face</a></li>
<li><a href="https://docs.mistral.ai/models/mistral-5-nano">Mistral 5 Nano | Mistral documentation</a></li>

</ul>
</details>

**Tags**: `#LLM inference`, `#GPU optimization`, `#open source`, `#local AI`, `#quantization`

---

<a id="item-tech-news-11"></a>
### [Report alleges UK tax agency failed to tell 8.5M of data theft](https://therecord.media/british-tax-agency-hacked-and-never-told-victims) ⭐️ 7.0/10

A report alleges that the UK tax agency was hacked and that 8.5 million people were never told their data had been stolen. The available item gives no further detail on the breach timeline, attacker, or technical scope.

hackernews · dp-hackernews · Dec 18, 18:20 · [Discussion](https://news.ycombinator.com/item?id=50955223)

**「Background」** The incident concerns a 2023 breach of HMRC call-center records containing names, addresses, and details of when customers contacted the agency; HMRC says the ICO classified the accessed data as “low risk.” The ICO’s reprimand concluded that the breach “could have been avoided” and that HMRC violated UK data protection law from 2018 until 2024.

**「Consequences for affected taxpayers」** The Information Commissioner&\#x27;s Office has issued HMRC a reprimand for breaching data protection law over the exfiltration of data on roughly 8.5 million people, so the regulatory outcome so far is a formal reprimand rather than a monetary penalty \(source: ICO/CIty AM reporting\). Because the stolen records are reported to include callers&\#x27; names, addresses and the dates and times they contacted HMRC, commenters argue the data is precisely what fraudsters need to make HMRC-impersonation scams convincing, and affected individuals should treat unsolicited approaches that cite a prior HMRC contact as suspect and verify them through HMRC&\#x27;s official channels.

**「Community discussion」** Commenters disputed the characterization of the exposed data as low-sensitivity, arguing that callers’ names, addresses, and contact dates and times would be useful for scams impersonating HMRC; one called the decision not to disclose because it might cause “distress” both patronizing and naive. Another commenter raised the security posture of the Canada Revenue Agency and noted its use of two-factor authentication, while a third asked whether the full text of a reprimand is available.

<details><summary>References</summary>
<ul>
<li><a href="https://www.gov.uk/government/publications/hmrcs-response-to-the-information-commission-report/hmrcs-response-to-the-information-commission-report-on-a-2023-data-incident">HMRC’s response to the Information Commission report on a ...</a></li>
<li><a href="https://therecord.media/british-tax-agency-hacked-and-never-told-victims">British tax agency was hacked and never told 8.5 million ...</a></li>
<li><a href="https://ico.org.uk/action-weve-taken/enforcement/2026/12/hm-revenue-customs/">HM Revenue &amp; Customs | ICO</a></li>
<li><a href="https://www.cityam.com/hmrc-reprimanded-by-data-watchdog-over-cyberattack-affecting-8-5m-people/">HMRC reprimanded by data watchdog over cyberattack affecting ...</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#data breach`, `#privacy`, `#government`, `#UK`

---

<a id="item-tech-news-12"></a>
### [Redis confirms GitHub breach reached a package signing key](https://knoxcall.com/blog/article/redis-github-breach-package-signing-key) ⭐️ 7.0/10

Redis confirmed a GitHub breach in which hijacked accounts were able to reach a package signing key, according to a report on the incident. The available account does not establish whether the key was actually used to sign any malicious package, and it gives no specifics on which accounts were compromised, which repositories were affected, or when the access occurred. One commenter said a server build script failed this week after previously working and attributed it to a changed URL for retrieving Redis&\#x27;s public key, but that is an individual report rather than a confirmed part of the breach.

hackernews · MadrasThorn · Dec 18, 20:56 · [Discussion](https://news.ycombinator.com/item?id=50957204)

**「Background」** Redis distributes Linux packages via packages.redis.io, where package authenticity is checked with a signing key. Its CI/CD workflows run through GitHub and can reach the environment tied to that key. Redis confirmed the attack on December 16: two hijacked engineer accounts pushed secret-stealing workflows to nine repositories, two of which reached that signing-key environment.

**「Impact」** Redis says it verified its software releases and published customer guidance for the December 14 incident, so downstream users should follow that guidance when validating packages rather than assume the signing key was used maliciously. For maintainers, the attack demonstrates that CI secrets exposed through GitHub Actions workflows—including the Redis Linux package signing key—need to be treated as compromised and rotated.

**「Community discussion」** Commenters converged on CI/CD secrets as the weak point, with one arguing that a second factor should become standard for secrets holding sensitive read/write access, especially those used to publish packages or deploy infrastructure, and another describing workflows and tests running on GitHub as a common attack vector. A separate commenter questioned why a personal GitHub account had stronger security settings than corporate accounts.

<details><summary>References</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/two-redis-engineers-github-accounts.html">Two Redis Engineers&#x27; GitHub Accounts Hijacked in Attack Targeting...</a></li>
<li><a href="https://robauto.ai/blog/redis-github-accounts-ci-secrets">Redis CI Compromise: Hijacked Engineer GitHub Accounts Pushed...</a></li>
<li><a href="https://thehackernews.com/2026/12/two-redis-engineers-github-accounts.html">Two Redis Engineers&#x27; GitHub Accounts Hijacked in Attack ...</a></li>
<li><a href="https://redis.io/blog/security-incident-redis-development-systems-122026/">Security Incident: Redis development systems | Redis</a></li>

</ul>
</details>

**Tags**: `#supply chain security`, `#GitHub`, `#Redis`, `#CI/CD secrets`, `#open source security`

---

<a id="item-tech-news-13"></a>
### [Huawei Targets Over 2 Million AI Chip Shipments in 2027 as HBM Shortage Looms](https://www.reuters.com/world/china/huawei-targets-over-2-million-ai-chips-2027-memory-shortage-threatens-goal-2026-12-18/) ⭐️ 7.0/10

Huawei has issued planning guidance to suppliers aiming to ship more than 2 million AI chips in 2027, roughly double this year&\#x27;s volume, Reuters reported on December 18, citing three people familiar with the matter. The figure is a planning target rather than a confirmed delivery forecast; rotating chairman Xu Zhijun has said Ascend chip shipments exceeded 1 million units in 2026. According to the sources, a shortage of high-bandwidth memory \(HBM\) could prevent Huawei from meeting the goal: the company has asked some customers to supply their own HBM and warned that certain products may fall back to older HBM2, HBM2E, or LPDDR5 memory.

telegram · zaihuapd · Dec 18, 10:37

**「Background」** Huawei&\#x27;s Ascend line consists of AI accelerators that rely on high-bandwidth memory \(HBM\), a stacked memory technology that determines the bandwidth available to each chip and, in practice, the number of systems that can be shipped. The report notes that Huawei rotating chairman Xu Zhijun previously said Ascend shipments exceeded 1 million units in 2026; Tom&\#x27;s Hardware, citing Reuters, reports that China&\#x27;s domestic HBM3e production is sufficient for only about 800,000 AI chips.

**「Impact on buyers and developers」** Customers procuring Huawei AI accelerators may have to source their own HBM supply, as the report says Huawei has asked some customers to self-provide memory. Buyers should also account for memory-configuration differences across shipments, since Huawei has warned that some products could fall back to older HBM2, HBM2E, or LPDDR5, which would change the memory bandwidth and performance assumptions used in capacity planning and model deployment.

<details><summary>References</summary>
<ul>
<li><a href="https://www.tomshardware.com/tech-industry/semiconductors/chinas-huawei-asks-customers-to-bring-their-own-hbm-memory-as-nvidia-pauses-shipments-targets-2-million-ai-chip-deliveries-but-chinas-homegrown-hbm3e-production-only-enough-for-800-000">China&#x27;s Huawei asks customers to bring their own HBM memory as...</a></li>
<li><a href="https://wccftech.com/huawei-ascend-ai-accelerator-rollout-lpddr5-hbm2-supply-crunch/">Huawei’s Massive Ascend AI Accelerator Rollout In China Hits ...</a></li>
<li><a href="https://www.businessday.co.za/companies/2026-12-18-huawei-targets-2-million-ai-chips-in-2027-but-memory-shortage-threatens-goal-sources/">Huawei targets 2-million AI chips in 2027 but memory shortage ...</a></li>
<li><a href="https://seekingalpha.com/news/4684201-huawei-plans-to-double-ai-chip-shipments-despite-hbm-shortage---report">Huawei plans to double AI chip shipments despite HBM shortage ...</a></li>

</ul>
</details>

**Tags**: `#华为`, `#AI芯片`, `#HBM`, `#内存短缺`, `#半导体供应链`

---

<a id="item-tech-news-14"></a>
### [Nvidia asks cloud firms to vet downstream AI-chip users](https://thenextweb.com/news/nvidia-neoclouds-export-controls-vet-downstream-customers-cnbc) ⭐️ 7.0/10

Nvidia is requiring cloud companies that rent its chips to check downstream users beyond their direct customers and report suspected export-control violations, with vetting records to be provided on request, according to the source report. The document was provided after a U.S. rule took effect on Nov. 19 restricting Chinese companies&\#x27; remote access to advanced AI chips. Nvidia CEO Jensen Huang testified before the Senate on Dec. 3 that chipmakers have almost no way to know who uses a chip several layers downstream.

telegram · zaihuapd · Dec 18, 14:24

**「Background」** The requirements arrive after a U.S. rule effective November 19 restricted Chinese companies&\#x27; remote access to advanced AI chips, with offshore data-center hubs that supply restricted chips to Chinese customers already facing fresh scrutiny, CNBC reported. Separately, Nvidia cloud partner Megaspeed is under U.S. investigation over allegations that it circumvented export restrictions to route large quantities of advanced chips to Chinese companies, according to AP News.

**「Impact」** Cloud providers renting Nvidia hardware will need a process for vetting users beyond direct customers and retaining records that can be produced on request, adding a compliance burden even when the provider is not selling the chips directly.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/11/12/nvidia-trump-jensen-chip-export-controls-china-xi-.html">Nvidia fallout revives push for chip curbs ahead of China summit</a></li>
<li><a href="https://apnews.com/article/nvidia-jensen-huang-china-ai-chips-c4e33f1998a29b8f1497c6d8fe6aa5f5">Nvidia scandal brings scrutiny of China &#x27; s access to... | AP News</a></li>

</ul>
</details>

**Tags**: `#AI chips`, `#export controls`, `#Nvidia`, `#cloud computing`, `#AI policy`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Fed Weighs Changes to Dot Plot and Economic Projections](https://www.cnbc.com/2026/12/18/fed-dot-plot-interest-rate-projections-2027.html) ⭐️ 8.0/10

The Federal Reserve under Chairman Kevin Warsh is weighing an overhaul or elimination of the Summary of Economic Projections and its &quot;dot plot&quot; of officials&\#x27; interest-rate forecasts, with Warsh saying he expects changes to the central bank&\#x27;s communications in 2027. Warsh has declined to submit SEP forecasts since taking office in May, and Fed Governor Michelle Bowman said she would not object to evolving or removing the dots.

rss · CNBC Finance · Dec 18, 17:11

**「Background」** The dot plot is a quarterly grid of individual Fed officials&\#x27; interest-rate projections, published as part of the Summary of Economic Projections and introduced in 2012 under then-Chair Ben Bernanke, and Kevin Warsh — who took office in May — has so far declined to submit forecasts while setting up task forces on Fed communications that begin reporting in January.

**「Impact」** If the dot plot is removed or scaled back, investors who use it to gauge the expected path of interest rates could have to rely more on policymakers&\#x27; speeches and Warsh&\#x27;s press conferences; no replacement has been decided.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Kevin_Warsh">Kevin Warsh - Wikipedia</a></li>
<li><a href="https://pod.wave.co/podcast/notes-on-the-week-ahead/the-fed-communications-debate-bernanke-versus-warsh">The Fed Communications Debate: Bernanke Versus Warsh - Notes...</a></li>

</ul>
</details>

**Tags**: `#Federal Reserve`, `#Monetary Policy`, `#Interest Rates`, `#Market Communication`, `#Dot Plot`

---

<a id="item-finance-news-2"></a>
### [New York Fed&\#x27;s Williams Says AI Demand May Require Higher Rates](https://www.cnbc.com/2026/12/18/fed-williams-ai-inflation-interest-rates.html) ⭐️ 7.0/10

New York Fed President John Williams said Friday that artificial intelligence-related investment and spending are creating a persistent demand shock that is pushing up prices and will likely require somewhat higher interest rates, without specifying how much.

rss · CNBC Finance · Dec 18, 19:54

**「Background」** His remarks came about a week after the Fed&\#x27;s rate-setting Federal Open Market Committee unanimously raised its benchmark rate by a quarter percentage point, the second such increase since September, and put him at odds with the White House, which argues that fading supply shocks should allow rate cuts; consumer price inflation was 3.7% for the year through November, above the Fed&\#x27;s 2% target.

**「Impact」** Traders are pricing an 85% probability of another quarter-point increase at the Fed&\#x27;s January meeting, according to CME Group&\#x27;s FedWatch tool, a market-implied signal that borrowing costs for rate-sensitive households and businesses could stay elevated.

**Tags**: `#Federal Reserve`, `#Monetary policy`, `#Interest rates`, `#Inflation`, `#Artificial intelligence`

---