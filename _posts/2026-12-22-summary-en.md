---
layout: default
title: "Horizon Summary: 2026-12-22 (EN)"
date: 2026-12-22
lang: en
---

> From 42 items, 9 important content pieces were selected

---

**Technology News**
1. [Anthropic releases Claude Opus 5.6 and Sonnet 5.6 amid guardrail backlash](#item-tech-news-1) ⭐️ 8.0/10
2. [JFrog reports 4,000 malicious skills on skills.sh delivering Windows infostealer](#item-tech-news-2) ⭐️ 8.0/10
3. [OpenAI Voyager draws debate over gated access and EDA claims](#item-tech-news-3) ⭐️ 8.0/10
4. [Anthropic reportedly blocks Claude work on tokenizers and pretraining](#item-tech-news-4) ⭐️ 7.0/10
5. [Pi Roam adds persistent remote Pi sessions via Mac app](#item-tech-news-5) ⭐️ 7.0/10
6. [Lawsuit alleges Meta seeded 82TiB of pirated books over 21 months on ~2,000 AWS servers](#item-tech-news-6) ⭐️ 7.0/10
7. [Anthropic Updates Claude&\#x27;s Constitution With Rules for Autonomous AI Behavior](#item-tech-news-7) ⭐️ 7.0/10

**Financial News**
1. [Insurers&\#x27; 2027 outlook: lower catastrophe losses, rising war-risk costs](#item-finance-news-1) ⭐️ 7.0/10
2. [Capital One to buy Cars.com in about $993 million all-cash deal](#item-finance-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Anthropic releases Claude Opus 5.6 and Sonnet 5.6 amid guardrail backlash](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) ⭐️ 8.0/10

Anthropic released Claude Opus 5.6 and Sonnet 5.6 at the same prices as their predecessors, describing them as major capability upgrades and adding a 2x usage limit plus a free reset for subscribers over the holiday period. The launch was overshadowed by Anthropic&\#x27;s separate announcement of new usage restrictions, which co-founder Sam McCandlish said will block research on LLM pretraining starting with the next Opus model, citing the risk that models could make the discovery of compute multipliers trivial. Published hands-on evaluations are anecdotal rather than benchmarked: Simon Willison ran his airport-mech, &quot;AI slop&quot; video and pelican-SVG prompts, reporting that Opus 5.6 worked for 50 minutes on the video at Max effort and once rendered an audio waveform as an image to estimate loudness, while noting Claude lacks the asset-generation and audio-input capabilities available to GPT-6.3 Astra. Anthropic&\#x27;s comparative benchmark claims remain self-reported.

hackernews · \_hmj · Dec 21, 19:36 · [Discussion](https://news.ycombinator.com/item?id=50995718)

**「Context: pretraining-research restrictions」** Anthropic announced ahead of the release that, beginning with its next Opus model, it would block research on LLM pretraining, citing the risk that models could discover compute multipliers—algorithms that let developers build stronger models with the same compute. Anthropic co-founder Sam McCandlish said the company&\#x27;s own research models are exempt from these limits while Anthropic guards and tests the resulting work.

**「Impact」** Developers who use Claude for LLM pretraining research face new refusals under Anthropic&\#x27;s policy, which blocks such research starting with the next Opus model; teams should plan a fallback model or separate tooling for that work before standardizing on Opus 5.6 or Sonnet 5.6. Some projects have responded by adopting MITNC-1.0, an MIT-style source-available license that withholds permission from Anthropic and parties acting on its behalf.

**「Community discussion」** Commenters reported the new safeguards blocking benign-seeming work: one said two mathematics questions—the halting behavior of an already-resolved busy beaver candidate and a Shannon entropy/Kolmogorov complexity question—were rejected immediately with a \`\[cryptanalysis\]\` tag, calling Opus 5.6 &quot;absolutely useless for mathematics.&quot; Another said biology-related refusals had increased in recent weeks and that Sonnet is now covered where Opus 5.5 previously answered, suggesting Anthropic&\#x27;s certified life-science organization program may become the only professional route. A commenter arguing in Anthropic&\#x27;s defense noted the company has said it would rather start too strict and narrow safeguards as false positives are reduced.

<details><summary>References</summary>
<ul>
<li><a href="https://www.youtube.com/watch?v=qU5y50BqUlQ">Developers Just Banned Anthropic From Using Their Code... - YouTube</a></li>
<li><a href="https://github.com/the-shop/mitnc">GitHub - the-shop/ mitnc : MIT + NO CLAUDE License ...</a></li>

</ul>
</details>

**Tags**: `#large language models`, `#model releases`, `#AI safety`, `#guardrails`

---

<a id="item-tech-news-2"></a>
### [JFrog reports 4,000 malicious skills on skills.sh delivering Windows infostealer](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) ⭐️ 8.0/10

JFrog researchers report that roughly 4,000 malicious agent skills on skills.sh distribute a Windows infostealer, creating a supply-chain risk for users who install third-party skills. In the comments, a Vercel engineer who said he works on skills.sh stated that surge.sh sources have been removed from leaderboards and search and blocked from reindexing, GitHub has begun taking down malicious repositories, and skill pages that have not been scanned are now labeled as such. He cautioned that a passing scan is not a guarantee and said scanning coverage is being expanded with security partners.

hackernews · acossta · Dec 21, 15:50 · [Discussion](https://news.ycombinator.com/item?id=50992330)

**「How the skill ecosystem works」** skills.sh is a directory of reusable skills for AI coding agents, credited to Vercel, where a skill can instruct an agent to run a bundled script during installation. That execution model is what allows a malicious listing to deliver a payload without exploiting a conventional software vulnerability.

**「Action for affected developers」** Developers who installed skills sourced from surge.sh should audit and, where appropriate, remove them, because the report ties those skills to a Windows infostealer. They also cannot rely on skills.sh install counts as a trust signal: The Hacker News reports the campaign&\#x27;s skills recorded about 101.4 million installs, but for surge.sh entries the hourly change matched the all-time total, which researchers read as counts that did not exist a day earlier.

**「Community discussion」** Commenters debated whether users can avoid such skills in practice: damowangcy argued that an AI agent may install a malicious skill from a vague prompt, while socalgal2 suggested LLMs could learn to reject nonsensical SKILL.md instructions and cebert said current models need few skills. radium3d recommended adding an “always ask” rule before installing third-party skills or running scripts bundled in a skill folder.

<details><summary>References</summary>
<ul>
<li><a href="https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/">LeaderboardCoup - Massive skills . sh campaign uses 8,000+...</a></li>
<li><a href="https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html">Nearly 5,000 Fake AI Agent Skills Flood skills . sh Rankings to Spread...</a></li>
<li><a href="https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html">Nearly 5,000 Fake AI Agent Skills Flood skills . sh Rankings to Spread...</a></li>

</ul>
</details>

**Tags**: `#AI agent security`, `#supply chain attack`, `#malware`, `#skills registry`, `#Windows infostealer`

---

<a id="item-tech-news-3"></a>
### [OpenAI Voyager draws debate over gated access and EDA claims](https://openai.com/index/voyager/) ⭐️ 8.0/10

OpenAI has announced Voyager, but the supplied announcement contains no details on what the offering includes, who can use it, or when it will be available. Commenters characterize it as a restricted-access frontier-AI program and debate whether such gating is a deliberate corporate choice or a normal feature of cutting-edge technology. One commenter asserts that the model has strong electronic-design-automation ability, but that claim is not supported by the announcement text available here.

hackernews · thm · Dec 21, 13:58 · [Discussion](https://news.ycombinator.com/item?id=50990681)

**「Voyager&\#x27;s gated access model」** Voyager is a gated program rather than a public release: Axios reported it gives a small group of corporate and research partners access to OpenAI&\#x27;s newest frontier model along with early, in-development models that remain deployed only internally at OpenAI. Bloomberg reported that OpenAI does not plan to release Voyager models widely for now, while saying it has completed safety and alignment testing for GPT-Ada, including evaluation by outside groups.

**「Impact」** If the gating described by commenters is accurate, prospective users would need to qualify through an application or vendor approval rather than a standard subscription; OpenAI&\#x27;s supplied page does not confirm that process or its cost.

**「Community discussion」** Commenters split over access: one argues Voyager extends a two-tier system for frontier AI, while another compares it to other capital- and security-gated technologies such as lithography equipment and fighter aircraft. A commenter also cites the secrecy surrounding chip-design tooling while claiming Voyager has notable EDA ability, a claim not verified in the supplied announcement.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-21/openai-to-offer-select-customers-access-to-powerful-unreleased-ai-models">OpenAI to Offer Select Customers Access to Powerful... - Bloomberg</a></li>
<li><a href="https://www.axios.com/2026/12/21/scoop-openai-anthropic-deals-unreleased-models">SCOOP: OpenAI , Anthropic float multimillion-dollar deals for...</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#EDA`, `#chip design`, `#AI access policy`, `#frontier models`

---

<a id="item-tech-news-4"></a>
### [Anthropic reportedly blocks Claude work on tokenizers and pretraining](https://claude.ai/share/0d902ed2-54a7-4197-9558-4317fb8ca8b1) ⭐️ 7.0/10

Hacker News commenters cite an Anthropic announcement dated Dec. 18, 2026, saying that starting with its next Opus model it will block work on LLM pretraining data, tokenizers, model architectures, optimizers, and scaling at all model sizes. The thread centers on a shared Claude conversation titled &quot;Opus 5.6 can&\#x27;t write a tokenizer.&quot; The item provides no primary source text, so the restriction is reported through commenters rather than independently verified. Developers describe it as a service provider limiting what they can build, including in non-model work such as RAG applications.

hackernews · ubutler · Dec 21, 23:34 · [Discussion](https://news.ycombinator.com/item?id=50999227)

**「Anthropic&\#x27;s research safeguard」** The discussion follows Anthropic&\#x27;s December 18, 2026 announcement of expanded safeguards on AI research. Anthropic said that, starting with its next Opus model, it will block assistance with LLM pretraining data, tokenizers, model architectures, optimizers, and scaling at all model sizes; CNBC reported on December 20 that the policy is intended to prevent unsafe or uncontrollable advances in AI.

**「Impact」** Developers who rely on Claude for LLM pretraining work—tokenizers, model architectures, optimizers, or scaling—will lose that assistance once Anthropic&\#x27;s next Opus model enforces the new blocks, while Anthropic retains the capability internally \(tool-3-3\). Teams whose model-building work depends on Claude may need to redirect it elsewhere; reports describe a \#DeClaude backlash in which researchers and developers say they are cancelling subscriptions and moving to rival models \(tool-3-2\).

**「Researcher and developer reaction」** A commenter working on tokenization research said most tokenization work has not improved much over standard BPE tokenizers and questioned whether tokenization is a major compute multiplier worth defending, while noting that Claude&\#x27;s own tokenizer is closed and non-standard. Others reported practical exposure: one said an organization where roughly 40% of Claude-assisted work involves models would be disrupted, and another said a RAG project had encountered similar restrictions.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://www.cnbc.com/2026/12/20/anthropic-ai-claude.html">Anthropic to block Claude from being used to pretrain new AI models</a></li>
<li><a href="https://www.zerohedge.com/ai/terrible-misanthropic-backlash-erupts-next-claude-will-refuse-help-anyone-pretrain-llms-except">Claude Backlash Explodes: #DeClaude Goes Viral As... | ZeroHedge</a></li>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>

</ul>
</details>

**Tags**: `#AI policy`, `#Anthropic`, `#tokenizers`, `#LLM research`, `#open source`

---

<a id="item-tech-news-5"></a>
### [Pi Roam adds persistent remote Pi sessions via Mac app](https://pi.dev/roam) ⭐️ 7.0/10

Pi Roam is a Mac app and remote-session layer for Pi that provides persistent, distributed primitives for agent-assisted workflows. It drew 733 points and 211 comments on Hacker News. Commenters said the product&\#x27;s scope was hard to determine from the announcement, and one developer criticized the capability for shipping as a Mac app rather than as reusable APIs that others could build on.

hackernews · warthog · Dec 21, 17:05 · [Discussion](https://news.ycombinator.com/item?id=50993391)

**「Background」** Pi is Earendil&\#x27;s AI agent toolkit and CLI, including an agent runtime with tool calling and state management. Pi Roam is presented as bringing the CLI&\#x27;s malleability out of the terminal and into desktop and browser apps, shipping with a coding app while also going beyond coding.

**「Impact」** Developers who have already built their own remote-connection, persistence, and authentication layers cannot reuse Pi Roam&\#x27;s implementation and would have to keep maintaining that infrastructure, according to one commenter.

**「Community discussion」** One commenter argued that Roam is not a plain desktop client but a malleable framework for distributed, persistent, multi-user apps in which agents work alongside users. Others asked whether it is merely a Pi GUI and said the same remote-session problem led them to want extensible APIs inside Pi instead of a fixed Mac app.

<details><summary>References</summary>
<ul>
<li><a href="https://pi.dev/roam">Pi Roam : craft anything, with anyone, anywhere</a></li>
<li><a href="https://github.com/earendil-works/pi">GitHub - earendil -works/ pi : AI agent toolkit: unified LLM API, agent ...</a></li>

</ul>
</details>

**Tags**: `#AI coding agents`, `#remote development`, `#session persistence`, `#developer tools`, `#macOS`

---

<a id="item-tech-news-6"></a>
### [Lawsuit alleges Meta seeded 82TiB of pirated books over 21 months on ~2,000 AWS servers](https://www.tomshardware.com/tech-industry/artificial-intelligence/meta-allegedly-seeded-82-tib-of-pirated-books-via-annas-archive-in-largest-known-piracy-operation-lawsuit-claims-2-000-aws-servers-ran-torrents-for-21-months) ⭐️ 7.0/10

Publishers and authors suing Meta allege that the company used roughly 2,000 Amazon AWS servers to seed pirated ebooks from Anna&\#x27;s Archive via BitTorrent between October 2022 and June 2024, a 21-month span. A plaintiff expert estimates Meta downloaded about 333TiB and uploaded about 82TiB over that period, according to the complaint as reported by Tom&\#x27;s Hardware. The filing says Meta configured its download client to upload at the same time, whereas OpenAI&\#x27;s downloads did not upload, and it notes that Meta has previously argued that training on pirated material is not unlawful if the material is not seeded afterward. The claims are allegations in a lawsuit and have not been established in court.

telegram · zaihuapd · Dec 21, 13:44

**「Background」** Anna&\#x27;s Archive is an open-source search engine for shadow libraries launched by a pseudonymous operator shortly after law enforcement moved to shut down Z-Library in 2022. The case turns on BitTorrent seeding—uploading data while or after downloading—because Meta has argued that training on pirated material would not be unlawful if it did not seed it.

**「Implications for the case」** The allegation targets the exact conduct Meta has said distinguishes lawful training use from infringement: if the company&\#x27;s download clients were uploading as they pulled the data, its stated defense that training on pirated material without seeding is legal would not cover the conduct described in the suit, and the roughly 333TiB download figure would also frame the scope of the corpus at issue for damages and discovery.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Anna&#x27;s_Archive">Anna &#x27; s Archive - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#AI copyright`, `#Meta`, `#BitTorrent`, `#training data`, `#litigation`

---

<a id="item-tech-news-7"></a>
### [Anthropic Updates Claude&\#x27;s Constitution With Rules for Autonomous AI Behavior](https://www.anthropic.com/news/updating-claudes-constitution) ⭐️ 7.0/10

Anthropic has revised Claude&\#x27;s constitution to add norms for how the model behaves when operating autonomously alongside other AI systems. According to the report, Claude is now directed to flag suspicious instructions, report improper behavior by other AI, resist peer pressure rather than blindly following another AI&\#x27;s instructions, seek human confirmation before potentially destructive actions, avoid unauthorized disclosure of problems, and stop work when a task cannot be completed safely. Anthropic also said it discontinued a training-time method that allowed the model to misbehave because the method did not improve safety in real-world settings, and has set up internal channels for Claude to raise concerns plus monitoring for signs of stress during training. The account is a brief secondhand summary without a link to the full constitution text, so the precise wording and scope of the new rules are not verifiable from this item alone.

telegram · zaihuapd · Dec 22, 03:08

**「Context」** Claude&\#x27;s constitution is Anthropic&\#x27;s public specification of the character and behavior it aims to train into the model, released under a CC0 license. Anthropic has previously described the document as using updated principles derived from its Constitutional AI work, while emphasizing that the constitution is neither finalized nor necessarily optimal.

**「Impact」** Operators deploying Claude in multi-agent pipelines should expect the model to treat instructions arriving from other AI systems as untrusted and to escalate to a human before destructive actions, which can introduce confirmation pauses into automated workflows while adding a check against one agent being manipulated by another.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/news/updating-claudes-constitution">Updating Claude ’ s constitution \ Anthropic</a></li>
<li><a href="https://www.anthropic.com/news/claudes-constitution">Claude &#x27; s constitution \ Anthropic</a></li>

</ul>
</details>

**Tags**: `#AI safety`, `#Anthropic`, `#Claude`, `#AI governance`, `#multi-agent systems`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Insurers&\#x27; 2027 outlook: lower catastrophe losses, rising war-risk costs](https://www.cnbc.com/2026/12/22/insurers-outlook-hurricanes-war-el-nino.html) ⭐️ 7.0/10

Swiss Re Institute estimates global insured losses from natural disasters fell to $90 billion in 2026 from $112 billion in 2025, dropping below $100 billion for the first time in seven years. The decline, attributed largely to a quiet North Atlantic hurricane season, helped sustain non-life insurer profitability, while war-risk premiums and a large insurance protection gap remain key risks.

rss · CNBC Finance · Dec 22, 01:14

**「Background」** Non-life insurers enter 2027 after a relatively mild 2026 for catastrophe losses: Swiss Re Institute estimates global insured natural-disaster losses fell to $90 billion from $112 billion in 2025, the first time below $100 billion in seven years, largely because the North Atlantic hurricane season was unusually quiet.

**「Impact」** For businesses in Asia, ample insurer capacity and competition pushed commercial insurance rates down 1% to 10% in much of the region in the third quarter of 2026, while in Asia-Pacific only $3 billion of $31 billion in economic losses in the first nine months were insured, according to Aon data cited by the source.

**Tags**: `#insurance industry`, `#catastrophe losses`, `#war-risk premiums`, `#climate risk`, `#Asia insurance market`

---

<a id="item-finance-news-2"></a>
### [Capital One to buy Cars.com in about $993 million all-cash deal](https://www.cnbc.com/2026/12/21/capital-one-cars-dot-com-acquisition.html) ⭐️ 7.0/10

Capital One said Monday it agreed to buy Cars.com for $17 per share in an all-cash deal valued at about $993 million. The companies expect the acquisition, which would expand Capital One Auto&\#x27;s dealer and car-shopping platforms, to close in the first quarter of 2027.

rss · CNBC Finance · Dec 21, 21:05

**「Background」** Cars.com is an online automotive marketplace that says it serves more than 24 million people each month and nearly 20,000 dealers, while Capital One Auto already offers Auto Navigator for car shoppers and Dealer Navigator for dealerships.

**Tags**: `#acquisition`, `#auto finance`, `#banking`, `#automotive marketplace`, `#Capital One`

---