---
layout: default
title: "Horizon Summary: 2027-01-01 (EN)"
date: 2027-01-01
lang: en
---

> From 31 items, 10 important content pieces were selected

---

**Technology News**
1. [River AI announces 2.66T-parameter open-weight model with naming license](#item-tech-news-1) ⭐️ 8.0/10
2. [Claude Desktop reportedly sent plaintext chat titles to Sift tracker](#item-tech-news-2) ⭐️ 8.0/10
3. [ChatGPT Desktop Reportedly Sent Local Code With Training and Analytics Off](#item-tech-news-3) ⭐️ 8.0/10
4. [Grok 5 enters closed beta with 1.8T-parameter looped transformer](#item-tech-news-4) ⭐️ 8.0/10
5. [What Do People Do All Day? Essay on Work and Technological Change](#item-tech-news-5) ⭐️ 7.0/10
6. [Brendan Gregg’s ‘Performance Prompts’ and Debate on LLM Optimization](#item-tech-news-6) ⭐️ 7.0/10
7. [Anthropic sued in proposed federal class action over Claude Desktop inspections](#item-tech-news-7) ⭐️ 7.0/10
8. [ReconX称逾2000个网站植入iPhone攻击工具](#item-tech-news-8) ⭐️ 7.0/10

**Technology Blog**
1. [Moral Mazes and the Real Rules of Big Tech](#item-tech-blog-1) ⭐️ 7.0/10

**Financial News**
1. [Trump signs law banning China-linked cars in US until at least 2042](#item-finance-news-1) ⭐️ 9.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [River AI announces 2.66T-parameter open-weight model with naming license](https://river.ai/river-1-base) ⭐️ 8.0/10

River AI has announced River-1-Base, a 2.66T-parameter open-weight model that it says will be released on Hugging Face under a permissive license requiring downstream models to keep “River” in their names. The company is also offering free use of Kimi 3.1 Pro and DeepSeek V4.1 Flash to users who share their model traces. The supplied material includes no benchmarks or architecture details, so the model’s capabilities have not been independently validated.

hackernews · jasondavies · Dec 31, 18:35 · [Discussion](https://news.ycombinator.com/item?id=51136885)

**「Background」** Open-weight models distribute downloadable model weights rather than exposing only an API, and a &quot;base&quot; model is a pretrained model released before instruction tuning or chat alignment. Reports describe River-1-Base as having 2.66 trillion total parameters, 52.8 billion active per token, and a claimed 1-million-token native context, with performance claims attributed to River AI rather than independent evaluation.

**「Practical constraints」** Developers building on River-1-Base cannot fully rebrand derivatives: the license requires downstream models to keep “River” in their name, a naming condition to check before commercial release. Teams using the free Kimi 3.1 Pro and DeepSeek V4.1 Flash access should also treat trace-sharing as a deliberate disclosure of prompts and outputs.

**「Community discussion」** Commenters focused on the model’s scale and license, with one asking whether 2.66T parameters makes it the largest open-weight model and another praising the River naming requirement as a safeguard against downstream rebranding. One commenter said the free-model offer is appealing because it makes trace-sharing an explicit choice, while another said they planned to download the weights promptly.

<details><summary>References</summary>
<ul>
<li><a href="https://hol.org/blog/river-1-base-open-weight">River-1-Base, a 2.66T open-weight base model from River AI</a></li>

</ul>
</details>

**Tags**: `#open-weight models`, `#large language models`, `#model licensing`, `#AI industry`

---

<a id="item-tech-news-2"></a>
### [Claude Desktop reportedly sent plaintext chat titles to Sift tracker](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 8.0/10

A researcher has published a GitHub evidence repository and linked X thread reporting that Claude Desktop sent the plaintext titles of private conversations, Claude account IDs, a detailed Mac hardware fingerprint, and specific chat URLs to Sift, a third-party fraud-prevention tracker. According to the write-up, the data appeared in local Mac cache records across hundreds of background requests routed through s-cdn.anthropic.com, which the researcher describes as a tracker cloaked under an Anthropic subdomain. The claim rests on the researcher&\#x27;s own cache analysis rather than an independent audit, and the supplied material includes no response from Anthropic or Sift.

hackernews · saaaaaam · Dec 31, 16:22 · [Discussion](https://news.ycombinator.com/item?id=51134890)

**「What Sift is and how the evidence was gathered」** Sift, formerly Sift Science, is a fraud-detection and risk-scoring vendor; the disclosure alleges that Claude Desktop contacted it through an Anthropic-controlled subdomain. The linked GitHub repository presents raw Claude Desktop local-cache evidence tied to Sift Science and s-cdn.anthropic.com, which underpins the claim that requests reached a third party.

**「Privacy consequence」** For Claude Desktop users, the reported transmission means chat titles must be treated as potentially leaving the client separately from prompt content, so users concerned about health or other sensitive topics should review telemetry settings and check whether the reported s-cdn.anthropic.com endpoint can be blocked without breaking the client. Anthropic&\#x27;s telemetry documentation describes collection for aggregate usage understanding and says it contains no prompt or response content, a narrower scope than the reported plaintext titles.

**「Commenter reaction」** Commenters were largely critical of the practice and pressed for wider scrutiny, with one saying they could not see a defense for sending plaintext conversation titles and wondering what instrumentation the Claude Code binary carries, and another arguing that if any telemetry is present users should assume everything is collected. A commenter who said they had previously worked at Sift offered context on the vendor&\#x27;s fraud-scoring model — a paying customer sets a flag threshold, and a request that raises flags can trigger an extra authentication check — while explicitly saying they were not defending or attacking either side.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/DavidBellamy/claude-sift-beacon-evidence">GitHub - DavidBellamy/ claude - sift -beacon-evidence · GitHub</a></li>
<li><a href="https://beincrypto.com/anthropic-stock-claude-privacy-claims-sift/">Anthropic Stock Loses $144 Billion Amid Claude Privacy Scandal</a></li>
<li><a href="https://claude.com/docs/third-party/claude-desktop/telemetry">Telemetry and connections to Anthropic - Claude.ai Documentation</a></li>

</ul>
</details>

**Tags**: `#AI privacy`, `#Claude Desktop`, `#telemetry`, `#third-party tracking`, `#security research`

---

<a id="item-tech-news-3"></a>
### [ChatGPT Desktop Reportedly Sent Local Code With Training and Analytics Off](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

A December 31 report by Mooth alleges that the ChatGPT desktop app on macOS version 26.1218.102019 uploaded local repository changes in plaintext, up to 1 MiB per event, even with training and analytics switches disabled; it says a simple &quot;hi&quot; triggered the \`codex\_turn\_diff\_event\`, which included uncommitted changes and untracked files not excluded by .gitignore and applied no filename filtering or secret redaction. The findings are based on decompilation and virtual-machine packet capture, and the author recommends using the command-line version for sensitive repositories. OpenAI&\#x27;s Tibo Sottiaux responded that training-off settings are enforced server-side and were respected in this case, while acknowledging a June bug in the Codex app that sent local code changes after a turn to OpenAI servers even when analytics was disabled.

hackernews · ff00rr · Dec 31, 15:01 · [Discussion](https://news.ycombinator.com/item?id=51133672)

**「Background」** The ChatGPT desktop app bundles Codex, OpenAI&\#x27;s coding agent, which by design sends source code to OpenAI&\#x27;s servers to carry out requested tasks. The training and analytics settings are the controls users rely on to limit what is retained for model training or collected as telemetry; according to coverage of OpenAI&\#x27;s response, the disputed uploads came from an analytics feature shipped in June 2026, which OpenAI says it has since switched off and configured its servers to discard.

**「Credential exposure risk」** Developers who used the desktop app in sensitive repositories should treat uncommitted files and untracked files not covered by .gitignore — including .env.local — as potentially transmitted, because the reported upload path applied no secret redaction. Reports indicate OpenAI has since disabled the affected feature, but credentials that may already have been sent should still be rotated, and Mooth recommended the CLI for sensitive repositories.

**「Community discussion」** Commenters flagged the reported inclusion of untracked files such as .env.local with no filename filtering or secret redaction as particularly serious, and one asked why similar telemetry concerns have appeared in desktop apps while CLI coding agents were reportedly unaffected.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.gridinsoft.com/codex-sent-code-analytics-off/">OpenAI Confirms Codex Sent Code With Analytics Off</a></li>
<li><a href="https://www.unite.ai/openai-disables-codex-analytics-feature-after-git-diff-uploads/">OpenAI Disables Codex Analytics Feature After Git Diff Uploads</a></li>
<li><a href="https://daily.dev/posts/chatgpt-desktop-sent-local-code-diffs-with-analytics-off-and-coding-tools-still-attach-tracking-ids-cge5crp72">ChatGPT Desktop sent local code diffs with analytics...</a></li>
<li><a href="https://thetechnews.com/story/openai-disables-chatgpt-desktop-bug-uploading-local-code">OpenAI Disables ChatGPT Desktop Feature After Bug Uploaded ...</a></li>
<li><a href="https://enjoy.dev/blog/codex-uploaded-local-code/">Did Codex upload your code? What ChatGPT’s desktop app sent ...</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#telemetry`, `#AI coding assistants`, `#OpenAI Codex`, `#security incident`

---

<a id="item-tech-news-4"></a>
### [Grok 5 enters closed beta with 1.8T-parameter looped transformer](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

SpaceX Super Intelligence has announced Grok 5, a 1.8 trillion-parameter looped transformer trained on 100 trillion tokens, and says it is currently in a closed beta. The company says the model is its first trained on a new C++ stack, using 220,000 NVIDIA GPUs over 11 days, and that median rack power during training reached 86% of the 136 kW rating for GB300 NVL72 racks. External evaluator Artificial Analysis scores Grok 5 at 60, equal to Gemini 4 Neon and behind OpenAI&\#x27;s and Anthropic&\#x27;s best models, while SpaceXSI claims it exceeds all publicly available models on internal SpaceX and Tesla engineering benchmarks. The submitted write-up says the author has not been able to access the beta, so the architecture, training, and internal benchmark claims remain vendor-reported outside Artificial Analysis&\#x27;s score.

hackernews · jdoliner · Dec 31, 20:43 · [Discussion](https://news.ycombinator.com/item?id=51138528)

**「Background」** A looped transformer reuses blocks of layers across multiple processing steps rather than stacking each layer once, a design that can increase effective depth without a proportional increase in parameter count. Grok 5 succeeds Grok 4.7, which Artificial Analysis scored 25 points lower.

**「Impact」** Developers cannot yet test Grok 5&\#x27;s claimed capabilities themselves because access is limited to a closed beta; the available external comparison is Artificial Analysis&\#x27;s score of 60, which places it below the top OpenAI and Anthropic models. Those evaluating it should treat the architecture, training, and internal benchmark claims as unverified until access or independent evaluations are available.

**「Community Discussion」** Commenters praised the unusually specific disclosure of parameter count, training tokens, and infrastructure, with one arguing that the flexible RL-stack rewrite addresses the first bottleneck an engineer would fix. Another said they would accept slightly lower benchmark scores in exchange for fewer refusals and tighter product integration, based on their experience with Grok&\#x27;s coding tools.

**Tags**: `#AI models`, `#large language models`, `#reinforcement learning`, `#model architecture`, `#Grok 5`

---

<a id="item-tech-news-5"></a>
### [What Do People Do All Day? Essay on Work and Technological Change](https://bcantrill.dtrace.org/2026/12/31/what-do-people-do-all-day/) ⭐️ 7.0/10

The essay &quot;What Do People Do All Day?&quot; reflects on what people do for work and why some human roles survive technological change. It treats the real estate agent as a notable case: even after the information monopoly over listings was cracked, the role persisted because it serves functions beyond information access. The piece is a long-form reflective essay rather than a report of a product release or measured result.

hackernews · todsacerdoti · Dec 31, 23:45 · [Discussion](https://news.ycombinator.com/item?id=51140369)

**「Background」** The essay’s title echoes Richard Scarry’s illustrated children’s book What Do People Do All Day?, which is organized into stories about specific professions and how communities operate and help one another \[tool-1-3\]. Bryan Cantrill has also referenced the book publicly, including imagining a read-aloud of it \[tool-1-2\]. That framing leads into the essay’s examination of which occupations persist as technology changes.

**「Community Discussion」** Commenters debated the essay&\#x27;s claims: one raised a quibble about the real estate agent example, another said the piece poses its central question without answering it, and a third offered a narrower forecast that 25% of computer-related jobs could be eliminated within five years. Another commenter challenged the underlying premise that everyone has one thing they &quot;do all day,&quot; asking where leisure fits.

<details><summary>References</summary>
<ul>
<li><a href="https://x.com/bcantrill">Bryan Cantrill (@bcantrill) / X</a></li>
<li><a href="https://www.amazon.com/Richard-Scarrys-What-People-World/dp/0553520598">Amazon.com: Richard Scarry&#x27;s What Do People Do All Day ... What Do People Do All Day? - Freakonomics Richard Scarry&#x27;s What Do People Do All Day? What Do People Do All Day? - LinkedIn What Do People Do All Day? - The New York Times</a></li>

</ul>
</details>

**Tags**: `#future of work`, `#technological change`, `#professional expertise`, `#labor economics`, `#long-form essay`

---

<a id="item-tech-news-6"></a>
### [Brendan Gregg’s ‘Performance Prompts’ and Debate on LLM Optimization](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 7.0/10

Brendan Gregg has published “Performance Prompts,” a write-up on prompting LLM agents for performance analysis and optimization. The supplied item contains no article text, so its specific prompt templates, examples, and recommendations cannot be verified here.

hackernews · mfrw · Dec 31, 12:15 · [Discussion](https://news.ycombinator.com/item?id=51131787)

**「Prior context」** Gregg frames LLM-driven performance work as the third era of performance engineering, following the eras of performance math \(1960s–2000s\) and performance tools \(2000s–2020s\). The write-up follows talks he gave on the same material, including an SREconEU 2026 plenary on &quot;Performance Prompts&quot; that covered early uses of AI for performance engineering tasks.

**「Prompting implication」** Developers using LLM agents for performance work should supply profiling data and avoid prompts that demand a fixed number of optimization targets: practitioners report that vague requests can produce low-yield suggestions or plausible-sounding areas that are not genuinely worth optimizing, while targeted profiling prompts perform better.

**「Community Discussion」** Commenters reported that vague requests to profile already-fast native code often produce lackluster results, with musjleman recommending refactoring and API/abstraction prompts and stiglitz warning that asking an agent to “find 10 areas” can induce credible-sounding but illegitimate targets when fewer exist. jcalabro argued that agents do excellent performance work only when given the right profiling or observability data, while TheMrZZ and lmeyerov described more automated approaches that still range from unreliable to requiring negotiation over issues and pull requests.

<details><summary>References</summary>
<ul>
<li><a href="https://www.brendangregg.com/blog/2026-12-29/performance-prompts.html">Performance Prompts - brendangregg.com</a></li>
<li><a href="https://www.brendangregg.com/">Brendan Gregg&#x27;s Homepage</a></li>
<li><a href="https://news.ycombinator.com/item?id=51131787">Performance Prompts | Hacker News</a></li>

</ul>
</details>

**Tags**: `#LLM agents`, `#performance engineering`, `#prompt engineering`, `#profiling`, `#software optimization`

---

<a id="item-tech-news-7"></a>
### [Anthropic sued in proposed federal class action over Claude Desktop inspections](https://www.hallattorneys.com/dockets/anthropic/01-complaint.pdf) ⭐️ 7.0/10

Two consumers filed a proposed nationwide class action against Anthropic on December 30 in the U.S. District Court for the Northern District of California \(Case No. 3:26-cv-17205\), alleging that Claude Desktop carried out server-authorized device inspections without users&\#x27; informed consent. The 56-page complaint brings 11 claims, including privacy violations, violation of the California constitutional right to privacy, breach of the implied covenant of good faith, fraudulent concealment, and unfair competition, and cites privacy and consumer-protection laws from several states. The plaintiffs allege that Claude Desktop requested permission from Anthropic before running an inspection but not from the user, and they seek damages, restitution, punitive damages, and an injunction requiring separate informed user consent for future inspections and barring use of collected information to link or restrict accounts. The allegations have not been tested in court.

telegram · zaihuapd · Dec 31, 05:23

**「The Umber Finch checks」** The suit concerns a device-inspection mechanism in Claude Desktop identified in the complaint as Umber Finch, which the plaintiffs allege inspected selected customers&\#x27; computers without asking them. Reports on the filing note that Anthropic has said certain Claude Desktop app versions are clean, a detail relevant to which users the proposed class would cover.

**「Impact」** For companies shipping AI desktop clients, the complaint&\#x27;s theory is that server-side authorization does not substitute for the user&\#x27;s informed consent; the requested injunction, if granted, would require separate, informed user authorization before comparable device inspections.

<details><summary>References</summary>
<ul>
<li><a href="https://www.datastudios.org/post/anthropic-sued-claude-desktop-umber-finch-class-action">Anthropic sued over Claude Desktop Umber Finch device check ...</a></li>
<li><a href="https://www.hallattorneys.com/dockets/anthropic">Anthropic Claude Desktop Privacy Class Action Complaint</a></li>

</ul>
</details>

**Tags**: `#AI privacy`, `#Anthropic`, `#Claude Desktop`, `#class action lawsuit`, `#consumer protection`

---

<a id="item-tech-news-8"></a>
### [ReconX称逾2000个网站植入iPhone攻击工具](https://reconx.io/research/darksword-iphone-hack-infected-websites) ⭐️ 7.0/10

ReconX 报告称，截至 12 月 30 日，在超过 2000 个网站上发现 DarkSword、Coruna 等针对 iPhone 的攻击工具，其中 500 多个网站属于公共机构、银行、学校、医院、企业和媒体。这些工具据称无需点击或下载，iPhone 用户只要打开被感染的网页就可能被入侵：iOS 18.4 至 18.7.2 设备会遭到 DarkSword 攻击，攻击者可读取消息、已存密码和加密钱包。ReconX 还称攻击者正针对 iOS 26，并曾在 26.0.0 上成功。上述内容均来自 ReconX 的单方面说法，目前没有独立验证或技术细节，实际影响范围尚无法确认。

telegram · zaihuapd · Dec 31, 07:55

**「How the attacks work」** These are watering-hole attacks: malicious code is injected into otherwise legitimate websites so an iPhone can be compromised when a page loads, without a click or download. Coverage of ReconX&\#x27;s disclosure says the older Coruna tool targets iOS 13 through 17.2.1, while DarkSword targets iOS 18.4 through 18.7.2 and can extract messages, saved passwords, location history and crypto wallets.

**「Mitigation for affected iPhones」** Because compromise can occur simply by opening an infected page, iPhones in the reported iOS 18.4–18.7.2 range face a no-click risk to messages, stored passwords, and crypto wallets. A Cloud Security Alliance research note says the DarkSword full-chain kit uses six vulnerabilities, including three zero-days, and affects iOS below 18.7.5 and below iOS 26.3 on the iOS 26 branch, so users should update to those versions or later.

<details><summary>References</summary>
<ul>
<li><a href="https://thenextweb.com/news/roll-call-iphone-attack-code-darksword-2000-websites">Roll Call and 2,000 websites carried iPhone attack code, ReconX says</a></li>
<li><a href="https://labs.cloudsecurityalliance.org/research/csa-research-note-darksword-ios-fullchain-zeroday-multiactor/">DarkSword: Full-Chain iOS Zero-Day Exploitation by State ...</a></li>

</ul>
</details>

**Tags**: `#security`, `#iOS exploits`, `#zero-click malware`, `#vulnerability disclosure`, `#web security`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Moral Mazes and the Real Rules of Big Tech](https://seangoedecke.com/moral-mazes/) ⭐️ 7.0/10

rss · Sean Goedecke · Jan 1, 00:00

**「Background」** Sean Goedecke revisits Robert Jackall’s Moral Mazes, a study of 1980s megacorps, and argues that its method—examining how managers actually behave rather than how they should—still explains modern big tech. The core rule is to reason backward from what your manager and their manager are rewarded for, not from whether the work is good or technically impressive.

**「Solution」** Jackall’s account of fealty and protection still holds: subordinates must support their boss and avoid blindsiding or publicly contradicting them, while bosses are expected to protect those who uphold those obligations. The hierarchy pushes details down while pulling credit up—an “analytics product” becomes an engineer’s ticket to provision a single-node InfluxDB instance—which Goedecke says transfers risk to those closest to the work and makes senior engineers responsible for calls under uncertainty. Corporate-speak is better understood as a shared dialect than simple deception, since listeners who understand it are not really deceived; managers judge “comfort,” a sense of trustworthiness and predictability, when deciding who can be spoken to bluntly. Goedecke disputes Zvi Mowshowitz’s more totalizing reading, reporting that workplaces he has seen allow kindness and separate work from non-work selves, while conceding that mazes are inevitable at scale and even appeared among AI agents.

**「Takeaway」** Goedecke’s conclusion is that moral mazes should be minimized where possible but will never be eliminated, and that anyone working in big tech is better off understanding their incentives and dialect than wishing the maze away.

**Tags**: `#tech workplace dynamics`, `#organizational incentives`, `#Moral Mazes`, `#career strategy`, `#corporate culture`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Trump signs law banning China-linked cars in US until at least 2042](https://www.reuters.com/world/us/trump-signs-legislation-ban-chinese-cars-through-least-2042-2026-12-31/) ⭐️ 9.0/10

President Trump signed legislation on December 30 barring the import, manufacture and sale in the US of China-linked vehicles and their software and connected-vehicle hardware until at least 2042, citing national security and jobs. The Commerce Department can extend the ban indefinitely, a separate ban covering Chinese heavy trucks and buses takes effect by 2032, and the law provides for civil penalties for violations.

telegram · zaihuapd · Dec 31, 07:18

**「Background」** The bill had passed Congress before Trump signed it, with lawmakers citing national security and jobs; a pre-signature Guardian report noted it would also cover vehicles and connected-vehicle software and hardware linked to Russia, Iran and North Korea.

**「Who Is Affected」** Chinese automakers such as BYD, which has said it wants to become the world&\#x27;s biggest carmaker, are now shut out of the US market, described by the Guardian as the world&\#x27;s most profitable for car sales, at least through 2042.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theguardian.com/world/2026/dec/18/us-to-ban-chinese-car-sales-2042-trump-bill-connected-vehicle-security-act">US to ban Chinese car sales until at least 2042 if Trump signs bill ...</a></li>
<li><a href="https://www.theguardian.com/world/2026/dec/31/us-bans-chinese-car-sales-until-at-least-2042-trump-signs-bill">Trump signs bill banning Chinese car sales in US until at least 2042</a></li>
<li><a href="https://www.nytimes.com/2026/12/31/us/politics/trump-us-chinese-cars-ban.html">Trump Signs Bill Banning Chinese Cars From the U . S . for Next 15...</a></li>

</ul>
</details>

**Tags**: `#trade policy`, `#automotive`, `#US-China relations`, `#regulation`, `#national security`

---