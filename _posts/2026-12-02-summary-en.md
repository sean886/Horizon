---
layout: default
title: "Horizon Summary: 2026-12-02 (EN)"
date: 2026-12-02
lang: en
---

> From 42 items, 9 important content pieces were selected

---

**Technology News**
1. [NSA urges immediate transition to post-quantum cryptography](#item-tech-news-1) ⭐️ 8.0/10
2. [Astral&\#x27;s ty 1.0 recommends production use, cites OpenAI gains](#item-tech-news-2) ⭐️ 8.0/10
3. [AT Protocol launches Spaces public beta for private and group-shared data](#item-tech-news-3) ⭐️ 8.0/10
4. [Simon Willison argues code-generated illustrations beat image-model output](#item-tech-news-4) ⭐️ 7.0/10
5. [Amazon releases Ergo, a 1.1T open-weight MoE model on Bedrock](#item-tech-news-5) ⭐️ 7.0/10
6. [Tencent to Shift Up to Half Its Nvidia Budget to Chinese Chips](#item-tech-news-6) ⭐️ 7.0/10
7. [CAS institute reports 1 Tbps laser downlink in domestic record](#item-tech-news-7) ⭐️ 7.0/10
8. [Xiaomi Releases Xiaomi-Robotics-U1 Embodied Multi-View Model](#item-tech-news-8) ⭐️ 7.0/10

**Financial News**
1. [China to require export licences for large humanoid robots from Dec. 29](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [NSA urges immediate transition to post-quantum cryptography](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) ⭐️ 8.0/10

The NSA has issued a press release advising organizations to begin an immediate transition to post-quantum cryptography to protect the nation. The supplied material frames this as migration guidance rather than a confirmed break of current algorithms; it does not provide specific algorithms, protocols, deadlines, or migration steps.

hackernews · intunderflow · Dec 2, 15:52 · [Discussion](https://news.ycombinator.com/item?id=50730738)

**「Earlier NSA post-quantum guidance」** The NSA&\#x27;s prior post-quantum requirements were set out in CNSA 2.0, the Commercial National Security Algorithm Suite, which mandates post-quantum algorithms for national security systems by 2030 and lays out phased migration timelines for federal and defense systems. The new advisory pushes organizations to begin that migration immediately rather than waiting for the 2030 target.

**「Impact」** The near-term work falls on operators of TLS, SSH, VPN, and IKEv2 infrastructure, who need to identify where classical key exchange is still in use and check which hybrid or post-quantum options their vendors support before changing defaults. The supplied material does not specify configurations or a compliance deadline, so those choices remain implementation-dependent.

**「Community discussion」** Commenters treated the release as an urgency signal rather than evidence that RSA or ECDSA is broken: one noted the NSA says &quot;transition&quot; and &quot;must prioritize implementation,&quot; not &quot;must immediately stop&quot; using non-PQC cryptography, while another cited a separate same-day release saying recent SI advances do not present an immediate and widespread threat. Others asked for practical guides to hybrid configurations for TLS, WireGuard, SSH, and IKEv2, and one questioned why BitLocker defaulted to AES-128 on a new PC.

<details><summary>References</summary>
<ul>
<li><a href="https://corvusintell.com/blog/secure-cloud/post-quantum-cnsa-2-defence/">Post - quantum cryptography for defense: CNSA 2 . 0 guide</a></li>
<li><a href="https://www.linkedin.com/pulse/operationalizing-quantum-resilient-networking-scale-federal-ken-camp-zm4kc">Operationalizing Quantum -Resilient Networking at Scale: Federal...</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#cybersecurity`, `#NSA`, `#TLS`, `#encryption migration`

---

<a id="item-tech-news-2"></a>
### [Astral&\#x27;s ty 1.0 recommends production use, cites OpenAI gains](https://simonwillison.net/2026/Dec/1/ty/) ⭐️ 8.0/10

Astral has released ty 1.0, its Python type checker, and now recommends it for production use. Astral says ty is OpenAI&\#x27;s default and most widely deployed type checker, covering millions of lines of critical Python, and that migrating produced a median 24x speedup and a 73% reduction in peak memory usage. The release includes built-in Django support, but only when the separate django-types package is installed.

rss · Simon Willison · Dec 1, 21:53

**「Context」** Python type checkers analyze type annotations without executing the program, catching mismatches before runtime. ty is Astral&\#x27;s type checker for that workflow; its 1.0 release is the point at which the project says it is ready for production use rather than only experimentation.

**「Impact」** Teams adopting ty for Django projects must also install django-types to get the built-in Django support; the OpenAI speed and memory figures are Astral&\#x27;s reported migration results rather than independently measured benchmarks.

**Tags**: `#Python`, `#type checking`, `#Astral`, `#developer tools`, `#performance`

---

<a id="item-tech-news-3"></a>
### [AT Protocol launches Spaces public beta for private and group-shared data](https://simonwillison.net/2026/Dec/1/at-protocol-spaces/) ⭐️ 8.0/10

AT Protocol has opened a public beta of Spaces, a model for private and selectively shared data on a network where everything published was previously public and widely mirrored. A space is a group that users can join to gain permission to read data hosted on another user&\#x27;s Personal Data Server; the data stays on that PDS, with the free Bluesky-hosted bsky.social named as the most popular host. AT Protocol describes a space as potentially as small as a personal journal or as large as a community of thousands or millions. The project frames Spaces as a platform for developers to build on rather than an end-user feature.

rss · Simon Willison · Dec 1, 20:48

**「Why Spaces matters」** AT Protocol, the network used by Bluesky, has until now treated everything published as public and widely mirrored across the network. Each account&\#x27;s data is stored on a Personal Data Server, or PDS, with the free Bluesky-hosted bsky.social the most widely used. Spaces is intended as a platform for developers to build private and group-sharing applications on that existing PDS model.

**「Impact」** Developers can now build applications in which data on a user&\#x27;s PDS is readable only by members of a chosen space, rather than by the whole network, without moving that data off the user&\#x27;s own server. Because this is a public beta and a building block rather than a finished consumer feature, what gets built on it — and how membership and permissions behave in practice — remains to be seen.

**「Community discussion」** Commenters were broadly enthusiastic: one said they had used the Spaces alpha with friends to build small apps for their group, while another pointed to AT Protocol&\#x27;s visual Spaces guide as the clearest explanation of the model. A separate commenter argued that support for private repositories on tangled.org would remove one of the last barriers to adopting that service, and another asked why encrypted archives stored on ATProto or other servers would not serve the same purpose.

**Tags**: `#AT Protocol`, `#Bluesky`, `#decentralized social`, `#privacy`, `#protocol design`

---

<a id="item-tech-news-4"></a>
### [Simon Willison argues code-generated illustrations beat image-model output](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/) ⭐️ 7.0/10

Simon Willison argues that code-generated AI illustrations—visual assets produced as SVG, HTML, or other code by an LLM—are more useful than images from text-to-image models because the result remains editable. He also points to Anthropic&\#x27;s decision not to offer a text-to-image model, arguing that regular Claude is good enough at producing business-relevant visual design assets from code. The Hacker News discussion tests that claim against output quality, with commenters divided on whether editable code-generated results are attractive enough for real use.

hackernews · gmays · Dec 2, 01:56 · [Discussion](https://news.ycombinator.com/item?id=50724017)

**「Why code instead of pixels」** Claude has generally been a text-and-code model without a built-in raster image generator, while ChatGPT and Gemini ship with dedicated image models such as DALL-E 3 and Imagen/Nano Banana. That contrast is the backdrop for Willison&\#x27;s argument: instead of producing fixed pixels, Claude can emit SVG or HTML that renders as an illustration and remains editable as code.

**「Impact」** For developers and designers, the practical takeaway is to choose the output format by how the asset will be used: request code when the illustration needs to be edited or parameterized, and use an image model when a fixed image is sufficient. Commenters&\#x27; quality concerns mean code-generated assets should be checked visually before adoption, not assumed usable because they are editable.

**「Community Discussion」** jjcm, who says he left Figma to build an image-model-based UI design tool, agreed that code output is editable but questioned whether it is good enough—asking whether anyone would want the resulting parrot on a T-shirt. bambax said code generation is especially useful for 3D work in Blender or FreeCAD because parameters can be tweaked immediately, while Willison clarified that his point was Anthropic&\#x27;s lack of a text-to-image model is not hurting it because Claude can produce business visual assets from code.

<details><summary>References</summary>
<ul>
<li><a href="https://noov.ai/en/blog/chatgpt-claude-gemini-generate-images">ChatGPT, Claude, or Gemini for Image Generation? - noov.ai</a></li>
<li><a href="https://www.dreampixelforge.com/blog/can-claude-generate-images">Can Claude Generate Images? No, and Here Is the Fix (2026)</a></li>

</ul>
</details>

**Tags**: `#LLM code generation`, `#AI illustration`, `#design tooling`, `#AI industry analysis`, `#SVG/HTML generation`

---

<a id="item-tech-news-5"></a>
### [Amazon releases Ergo, a 1.1T open-weight MoE model on Bedrock](https://pasqualepillitteri.it/en/news/38315/amazon-launches-ergo-open-weights-model-1-1-trillion-parameters) ⭐️ 7.0/10

Amazon announced Ergo, its first self-developed open-weight model, at re:Invent on December 1; the 1.1-trillion-parameter mixture-of-experts model activates 55 billion parameters per token and is available on Amazon Bedrock. Amazon priced it at $1 per million input tokens and $3 per million output tokens, and media reports framed it as a U.S. alternative to Chinese open-weight models. Amazon claims Ergo ranks first or second among open-weight models—second to Moonshot&\#x27;s Kimi in the comparison cited—while remaining behind OpenAI and Anthropic&\#x27;s closed models, and cites coding costs one-tenth of Claude Opus 5.5 and 10% below Kimi K3.1 Pro; the Telegram report does not independently verify these benchmarks or version comparisons.

telegram · zaihuapd · Dec 2, 02:00

**「Background」** Open-weight models make their weights available so users can fine-tune, modify, and deploy them on their own hardware or through a hosted service such as Amazon Bedrock. Ergo uses a mixture-of-experts design: its 1.1 trillion total parameters are not all active for each token, with 55 billion active per token.

**「Impact」** Developers who want an open-weight model through a U.S. cloud provider can now call Ergo on Amazon Bedrock at $1 per million input tokens and $3 per million output tokens, with 55 billion of its 1.1 trillion parameters active per token; this gives teams evaluating Chinese open-weight models such as Kimi a U.S.-provider-hosted option while Washington weighs restrictions on those models. Before migrating, teams should independently verify Ergo’s benchmark and pricing claims and confirm Bedrock regional availability, since the source is an aggregator and the restrictions remain a proposal rather than an enacted rule.

<details><summary>References</summary>
<ul>
<li><a href="https://www.testingcatalog.com/amazon-releases-ergo-open-weights-model-for-coding-agents/">Amazon releases Ergo open - weights model for coding agents</a></li>
<li><a href="https://fourweekmba.com/ai-kimi-k3-chinese-ai-open-weight-restrictions-us/">Kimi K3 and the Open-Weight Enforceability Problem: Why the ...</a></li>
<li><a href="https://www.axios.com/2026/07/20/ai-us-china-open-source-kimi">The secret Trump administration battle to fight Chinese AI</a></li>

</ul>
</details>

**Tags**: `#Amazon`, `#open-weight models`, `#MoE`, `#Amazon Bedrock`, `#AI pricing`

---

<a id="item-tech-news-6"></a>
### [Tencent to Shift Up to Half Its Nvidia Budget to Chinese Chips](https://www.reuters.com/business/retail-consumer/tencent-alibaba-bytedance-shift-nvidia-budgets-domestic-chips-after-us-curbs-2026-12-02/) ⭐️ 7.0/10

Tencent reportedly plans to redirect up to half of its 2027 Nvidia chip and compute budget to domestic suppliers, after originally planning to spend at least 30 billion yuan on Nvidia purchases next year, while Alibaba and ByteDance are making similar shifts from larger Nvidia budgets, according to Reuters. Tencent is expected to buy more from Huawei and Enflame; Alibaba is increasing reliance on its self-developed T-Head chips, and ByteDance is combining in-house development with purchases from Huawei and Cambricon. The report says domestic capacity cannot meet near-term demand because advanced-node foundry access and domestic expansion are constrained; Tencent&\#x27;s total spending is expected to fall next year, and Alibaba may lower a 20 GW long-term data-center target.

telegram · zaihuapd · Dec 2, 05:34

**「Background: closing the overseas rental loophole」** The reallocation follows U.S. moves against a specific workaround: Chinese AI firms renting Nvidia GPUs housed in third-country data centers rather than buying them directly. Forbes reported in August 2026 that a new rule aimed to block Chinese firms from renting Nvidia GPUs in third-country data centers, a loophole that had let developers reach advanced chips through Southeast Asian facilities. CNBC subsequently reported that neoclouds renting out AI computing power have faced increasing scrutiny over Chinese access to Nvidia chips housed in overseas data centers.

**「Capacity planning」** For organizations buying AI compute from these platforms, the practical effect is tighter 2027 capacity rather than a like-for-like Nvidia replacement: Tencent is redirecting up to half of its at least RMB 30 billion Nvidia budget to domestic suppliers, while its total spending is expected to fall and Alibaba may lower its 20 GW data-center target. Huawei is expected to remain Tencent’s largest domestic AI chip supplier in 2027, with Enflame potentially receiving more orders, but domestic output remains constrained by advanced-node foundry limits and expansion bottlenecks.

<details><summary>References</summary>
<ul>
<li><a href="https://www.forbes.com/sites/viviantoh/2026/08/31/the-ai-chip-wars-new-front-control-the-cloud-not-the-silicon/">The U.S. Tried To Keep AI Chips From China. The ... - Forbes</a></li>
<li><a href="https://www.cnbc.com/2026/11/30/nvidia-ai-chip-export-controls-jensen-huang.html">Nvidia strengthens AI chip export controls as Jensen Huang ...</a></li>
<li><a href="https://cnbizinsight.com/inside-chinas-ai-chip-race/">China AI Chip Market 2026 — Huawei, Cambricon, and the ...</a></li>
<li><a href="https://casrai.org/news/china-tech-giants-domestic-ai-chips-us-nvidia-export-curbs-2026">Tencent, Alibaba, ByteDance Cut 2027 Nvidia Spend — CASRAI</a></li>

</ul>
</details>

**Tags**: `#AI infrastructure`, `#Nvidia`, `#China tech`, `#semiconductor supply chain`, `#export controls`

---

<a id="item-tech-news-7"></a>
### [CAS institute reports 1 Tbps laser downlink in domestic record](https://www.ithome.com/1/035/627.htm) ⭐️ 7.0/10

The Aerospace Information Research Institute of the Chinese Academy of Sciences says it completed a laser-communication experiment with a 1 Tbps downlink, which it calls a domestic speed record for laser communications. Conducted with multiple partners at the Miyun station of China&\#x27;s Remote Sensing Satellite Ground Station, the test maintained hour-level stable zero-error transmission with efficiency above 95% under strong atmospheric turbulence, according to the report. The team says the approach could provide Tbps-class links for remote-sensing satellites and 6G satellite networks; the source gives no independent verification, peer-review details, or comparison with international records.

telegram · zaihuapd · Dec 2, 10:40

**「Background」** Tbps-class satellite-to-ground laser communication had no mature engineering solution in China or abroad before this experiment, according to IT Home, making it a key research target in the field. The demonstration therefore addresses a capability that had remained at the research stage rather than an established operational baseline.

**「What it means for satellite operators」** The result gives remote-sensing satellite operators a domestic ground-station reference for Tbps-class optical downlinks under strong atmospheric turbulence. It remains a station-based experiment: the report discloses no space-qualified terminal, link distance, or operational timeline, so satellite designers and ground-segment planners cannot yet treat 1 Tbps as a service specification.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ithome.com/1/035/627.htm">面向 6G 卫星网络，我 国 完成 Tbps ...</a></li>

</ul>
</details>

**Tags**: `#laser communication`, `#satellite networks`, `#6G`, `#optical wireless`, `#China research`

---

<a id="item-tech-news-8"></a>
### [Xiaomi Releases Xiaomi-Robotics-U1 Embodied Multi-View Model](https://card.weibo.com/article/m/show/id/2309405371737000247323) ⭐️ 7.0/10

Xiaomi announced Xiaomi-Robotics-U1 on December 2, an embodied model that unifies multi-view generation and editing and supports five operation types: transfer, replacement, addition, removal, and movement. Xiaomi says the model scored highest on its own evaluation set for total score, instruction following, and multi-view consistency. The company also reports that using edited data to train Xiaomi-Robotics-1 raised the average success rate on five tasks in unseen environments from 11.1% to 82.2%, with only 1–8 hours of real demonstrations per task. The claims come from a short social-media post without a paper, benchmark details, or independent verification.

telegram · zaihuapd · Dec 2, 11:42

**「Why multi-view data matters」** In embodied AI, a policy is trained from demonstrations, and the amount and diversity of those demonstrations limit how well it transfers to new scenes. U1 sits upstream of the policy model Xiaomi-Robotics-1: it generates and edits multi-view observations, and the reported experiment trains the policy on that edited data. The five supported operations—transfer, replace, add, remove, and move—are intended to expand training coverage from a small number of real demonstrations.

**「Impact for robotics teams」** For robot-learning teams short on demonstrations, U1&\#x27;s edited multi-view outputs are designed to be consumed directly by downstream perception and policy components, so synthetic editing data can substitute for scarce real teleoperation when training policies for unfamiliar scenes. The trade-off is scale: the model is a 34B-parameter autoregressive system, and the headline jump from 11.1% to 82.2% average success across five tasks comes from Xiaomi&\#x27;s own evaluation set, so teams should validate it on their own hardware before relying on it.

<details><summary>References</summary>
<ul>
<li><a href="https://robotics.xiaomi.com/xiaomi-robotics-u1.html">Robotics @ XIAOMI</a></li>
<li><a href="https://arxiv.org/abs/2612.01730">[2612.01730] Xiaomi-Robotics-U1: Controllable Multi-View ...</a></li>

</ul>
</details>

**Tags**: `#embodied AI`, `#robotics`, `#multi-view generation`, `#data augmentation`, `#Xiaomi`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China to require export licences for large humanoid robots from Dec. 29](https://www.cnbc.com/2026/12/01/china-humanoid-robot-export-controls.html) ⭐️ 7.0/10

China&\#x27;s Commerce Ministry and Customs Agency said late Monday that from Dec. 29, companies will need a licence to export humanoid robots weighing at least 80 kg with a battery, or 65 kg without one, along with related software and technology. The notice cited national-security and dual-use concerns, meaning items that could serve both civilian and military users abroad; robots able to operate at or above 131°F or at or below -22°F, or above specified speeds, are also covered.

rss · CNBC Finance · Dec 2, 13:11

**「Background」** The measure adds the covered robots to China’s dual-use export-control list, meaning exporters need Commerce Ministry licenses rather than facing an outright ban, and Chinese suppliers dominate humanoid-robot hardware.

**「Impact」** Counterpoint Research analyst Shaochen Wang said the measure is not a blanket ban and compliant applications will still be approved, but he expects Chinese robot makers to face higher compliance costs and more cautious product design, and supply-chain diversification to accelerate.

<details><summary>References</summary>
<ul>
<li><a href="https://clashreport.com/world/articles/china-export-controls-robot-dogs-humanoids-pai635u3i3n">China Imposes Export Controls on Robot Dogs and Humanoid ...</a></li>

</ul>
</details>

**Tags**: `#China export controls`, `#humanoid robots`, `#technology policy`, `#supply chain`, `#robotics industry`

---