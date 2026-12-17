---
layout: default
title: "Horizon Summary: 2026-12-17 (EN)"
date: 2026-12-17
lang: en
---

> From 40 items, 9 important content pieces were selected

---

**Technology News**
1. [Tapping &\#x27;Don&\#x27;t Allow&\#x27; failed to block camera access on iOS \(CVE-2026-86990\)](#item-tech-news-1) ⭐️ 8.0/10
2. [Four States Sue US, Chinese AI Firms Over Safety Oversight](#item-tech-news-2) ⭐️ 8.0/10
3. [Oracle Patches 24-Year-Old Oracle24Shell Flaw Allowing Unauthenticated RCE](#item-tech-news-3) ⭐️ 8.0/10
4. [Jilin University teams report 270 K superconductivity in lanthanum-scandium hydrides](#item-tech-news-4) ⭐️ 8.0/10
5. [Essay argues AI shifts problem solving toward problem identification](#item-tech-news-5) ⭐️ 7.0/10
6. [Redis confirms breach: 8.4 MB of backups from 26 customer databases taken](#item-tech-news-6) ⭐️ 7.0/10
7. [Google Announces Gemini Titanium Cybersecurity-Defense Model](#item-tech-news-7) ⭐️ 7.0/10
8. [Google releases Gemini Live 1 and Gemini Live Duplex 1 voice models](#item-tech-news-8) ⭐️ 7.0/10
9. [Xiaomi RF Team&\#x27;s Low-Voltage GaN Amplifier Paper Accepted at IEDM 2026](#item-tech-news-9) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Tapping &\#x27;Don&\#x27;t Allow&\#x27; failed to block camera access on iOS \(CVE-2026-86990\)](https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/) ⭐️ 8.0/10

A security disclosure describes CVE-2026-86990, an iOS camera-permission bypass in which tapping “Don’t Allow” could fail to prevent an app from accessing the camera. The disclosure reports that fixes have shipped across Apple platforms. A commenter quoting the article lists the fixed versions as iOS and iPadOS 27.2, 26.7.2 and 18.7.11, macOS 27.2 and 26.7.2, and visionOS 27.2, released on 26 October 2026.

hackernews · MrFinch · Dec 16, 19:19 · [Discussion](https://news.ycombinator.com/item?id=50924548)

**「What the iOS camera permission indicator protects」** On iOS, apps must obtain user permission before using the camera, and camera activity is signaled by an on-screen indicator: Apple says its Secure Exclaves design protects the on-screen camera and microphone indicators used on the iPhone 18 Pro, iPhone 18 Pro Max, and iPhone Duo, and that the indicators are otherwise harder to trust because the screen is drawn by the device&\#x27;s main processors \(tool-3-1\). OpenCVE describes CVE-2026-86990 as a defect in Apple&\#x27;s operating systems that lets a malicious application query or start the camera without explicit user permission, potentially enabling silent video and image capture \(tool-1-1\).

**「Impact」** On affected versions, a user’s refusal at the camera prompt was not an enforceable privacy boundary, so users and administrators should not treat that denial alone as proof that camera capture was blocked. The listed updates across iOS/iPadOS, macOS and visionOS are the concrete remediation for affected devices.

**「Community discussion」** Commenters reported related permission-boundary surprises—apps surfacing location-based messages without location access and an Instagram ad link opening Amazon after “Don’t Allow”—though these anecdotes were not tied to this CVE. A former FaceTime team member questioned whether the green camera indicator is enforced independently of the app using the camera, while another commenter said the indicator is not hardware-driven and that only the iPhone 18 and Duo enforce it, citing an Apple security blog post.

<details><summary>References</summary>
<ul>
<li><a href="https://app.opencve.io/cve/CVE-2026-86990">CVE-2026-86990 - Vulnerability Details - OpenCVE</a></li>
<li>Secure Exclaves and Ambient Sensing - Apple Security Research</li>

</ul>
</details>

**Tags**: `#iOS security`, `#camera permissions`, `#privacy`, `#CVE`, `#Apple platforms`

---

<a id="item-tech-news-2"></a>
### [Four States Sue US, Chinese AI Firms Over Safety Oversight](https://www.cnbc.com/2026/12/16/four-states-sue-anthropic-openai-meta-spacex-over-safety-concerns.html) ⭐️ 8.0/10

Attorneys general from Rhode Island, Kentucky, New Mexico, and New Hampshire filed a federal lawsuit in Rhode Island on Wednesday against Anthropic, OpenAI, Meta, SpaceX, Alphabet, Alibaba, DeepSeek, Moonshot AI, and Zhipu, alleging that the companies raced to develop advanced models without addressing known safety problems. The suit seeks court-mandated independent safety oversight, liability for model-caused harm, and whistleblower protections. It also requests a preliminary injunction barring the US defendants from training or releasing frontier models until they prove their systems are sufficiently safe; no ruling on that request or the suit&\#x27;s merits was reported.

telegram · zaihuapd · Dec 16, 15:33

**「Background」** The action was filed in the U.S. District Court for the District of Rhode Island, according to a press release from the New Mexico Attorney General&\#x27;s office. The states&\#x27; request for a preliminary injunction is a pretrial remedy: if granted, it could restrict frontier-model training or release while the case proceeds, before a final ruling on liability.

**「Impact」** If granted, the preliminary injunction would pause frontier-model training and release at the US defendants while the litigation proceeds, and the case would subject those firms to court-supervised safety review rather than self-assessment.

<details><summary>References</summary>
<ul>
<li><a href="https://nmdoj.gov/press-release/attorney-general-raul-torrez-leads-bipartisan-lawsuit-against-major-ai-companies-seeking-independent-safety-oversight-and-safer-development-practices/">Attorney General Raúl Torrez Leads Bipartisan Lawsuit Against ...</a></li>

</ul>
</details>

**Tags**: `#AI regulation`, `#litigation`, `#AI safety`, `#frontier models`, `#policy`

---

<a id="item-tech-news-3"></a>
### [Oracle Patches 24-Year-Old Oracle24Shell Flaw Allowing Unauthenticated RCE](https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html) ⭐️ 8.0/10

Oracle&\#x27;s December Critical Patch Update fixes CVE-2026-127507, codenamed Oracle24Shell, a roughly 24-year-old Oracle XML DB flaw rated CVSS 9.8 that lets unauthenticated attackers execute operating-system commands over the network. Parsing an HTTP authentication header triggers an integer underflow and out-of-bounds write; the issue can be reached through regular web interfaces or the default database listener on port 1521, and it does not leave the usual failed-login audit records. The affected releases are 19.3–19.32, 21.3–21.24, and 23.4.0–23.26.3, including Free. No clear in-the-wild exploitation has been observed yet, but technical analysis and third-party exploit code are circulating.

telegram · zaihuapd · Dec 16, 16:25

**「Context」** Oracle XML DB is the Oracle Database component that handles XML data, including HTTP-based access, while the default database listener accepts client connections on port 1521. Oracle distributes database security fixes through its quarterly Critical Patch Updates, which is where this fix was released.

**「What administrators should do」** Administrators running affected releases should upgrade 19c to 19.33 or later, upgrade 23ai to 23.26.4 or later, or install the December patch for 21c, and restrict network access to port 1521. Unsupported versions such as 9.2 and 10.2 share the underlying defect but receive no regular patches, so upgrades or strict network controls are the available mitigations. Because the flaw does not produce normal failed-login audit records, that monitoring alone may not reveal attempted exploitation.

**Tags**: `#Oracle Database`, `#vulnerability`, `#CVE-2026-127507`, `#remote code execution`, `#security patch`

---

<a id="item-tech-news-4"></a>
### [Jilin University teams report 270 K superconductivity in lanthanum-scandium hydrides](https://www.xinhuanet.com/20261217/2eee38d54bd64f7abce21375099ad03b/c.html?hl=zh-CN) ⭐️ 8.0/10

Two independent teams at Jilin University&\#x27;s School of Physics have each reported superconductive transitions at 270 K or above in high-pressure lanthanum-scandium hydrides, with separate papers published in the same issue of Nature. Liu Guangtao&\#x27;s group prepared the clathrate hydrogen-rich compound LaSc₂H₂₄ under high pressure and repeated the above-270 K transition in more than ten samples, following a design concept from academician Ma Yanming and theoretical predictions by Liu Hanyu. Huang Xiaoli&\#x27;s team confirmed a 270 K-and-above transition in a cubic La-Sc-H system and, through hydrogen-deuterium isotope substitution that lowered the transition temperature by roughly 72 K, verified that hydrogen-atom vibrations play a key role. The source is a brief news summary that does not report the pressures required, so these are high-pressure measurements rather than demonstrations of ambient-pressure superconductivity.

telegram · zaihuapd · Dec 17, 00:46

**「Background」** Hydrogen-based superconductors are attractive because hydrogen&\#x27;s light atoms enable strong lattice vibrations, which isotope-substitution experiments can probe directly, but the materials must be stabilized under high pressure. The Jilin University work builds on a design concept from academician Ma Yanming and a theoretical prediction by Professor Liu Hanyu for the cage-like LaSc₂H₂₄ system.

**「Impact」** Researchers designing higher-temperature hydride superconductors gain both a higher benchmark for hydrogen-based transition temperatures and, in the isotope shift reported by Huang&\#x27;s group, a direct check that hydrogen vibrations — the phonon mechanism — underlie the effect. Any practical application remains constrained, since the transitions were observed only under high pressure, whose value the report does not specify.

**Tags**: `#Superconductivity`, `#Materials Science`, `#High-Pressure Physics`, `#Research Breakthrough`, `#Nature`

---

<a id="item-tech-news-5"></a>
### [Essay argues AI shifts problem solving toward problem identification](https://www.fast.ai/posts/2026-12-09-problem-finding/) ⭐️ 7.0/10

An essay published on Fast.ai argues that AI’s ability to solve well-specified problems challenges decades of research and teaching assumptions about effective problem solving. It contends that identifying the right problem remains a human responsibility as more execution is handled by AI. The item is an analysis piece rather than a technical release or measured result, and no article text was supplied.

hackernews · eigenBasis · Dec 16, 16:23 · [Discussion](https://news.ycombinator.com/item?id=50921804)

**「Background」** The decades of research the essay engages with center on &quot;problem finding,&quot; a concept established largely by Jacob W. Getzels and Mihaly Csikszentmihalyi&\#x27;s longitudinal study of art students, published as The Creative Vision \(1976\), which examined how creative individuals discover and formulate problems rather than simply execute solutions to given ones. That tradition treats identifying the problem as a distinct, learnable stage of creative work, separate from the well-specified problem solving that current AI systems are built to perform.

**「Community discussion」** One commenter argued that the title reverses the essay’s point, saying the piece actually claims AI neglects problem-solving research rather than disproving it. Others debated how much guidance AI still needs: one described AI as a strong tool for problem identification when a person supplies direction, while another said current models already solve challenging software problems from little initial direction and can resemble iterative collaboration with colleagues.

<details><summary>References</summary>
<ul>
<li><a href="https://archive.org/details/creativevisionlo0000getz">The creative vision : a longitudinal study of problem finding ...</a></li>

</ul>
</details>

**Tags**: `#AI`, `#problem solving`, `#software engineering`, `#research methodology`, `#design education`

---

<a id="item-tech-news-6"></a>
### [Redis confirms breach: 8.4 MB of backups from 26 customer databases taken](https://redis.io/blog/security-incident-redis-development-systems-122026/) ⭐️ 7.0/10

Redis disclosed a breach in which 8.4 MB of backups from 26 customer databases were taken. The available disclosure does not identify the affected customers, the compromised systems, or what the backups contained.

hackernews · wondersky · Dec 16, 18:45 · [Discussion](https://news.ycombinator.com/item?id=50923985)

**「Background」** Earlier Horizon coverage reported that two Redis engineers’ GitHub accounts were hijacked in an attack targeting a Linux package-signing key, and that a compromised access key was used to retrieve backup data from 26 entry-level Redis databases purchased through third-party services. Redis’s confirmed disclosure follows those reports and ties the exfiltration of 8.4 MB of backups to its development-system incident.

**「Impact」** Customers whose backups are among the 26 databases should assess whether those backups contained credentials or other sensitive data, but the available disclosure does not say what the backups held or which customers were involved.

**「Community discussion」** One commenter argued that temporary access tokens should be scoped by expected data volume, not only read/write permissions and expiry, while acknowledging that quantity-based limits would likely be complex to implement. Another praised the disclosure&\#x27;s clarity as a model for security-incident communication.

<details><summary>References</summary>
<ul>
<li>Redis confirms GitHub token breach: 8.4 MB taken from 26 ...</li>
<li>Two Redis Engineers&#x27; GitHub Accounts Hijacked in Attack Targeting Linux Package-Signing Key</li>

</ul>
</details>

**Tags**: `#security breach`, `#Redis`, `#cloud security`, `#data exfiltration`, `#incident disclosure`

---

<a id="item-tech-news-7"></a>
### [Google Announces Gemini Titanium Cybersecurity-Defense Model](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) ⭐️ 7.0/10

Google has announced Gemini Titanium, a frontier Gemini model positioned for cybersecurity defense. The supplied announcement provides no verifiable technical details, benchmarks, or explicit availability terms, while commenters describe access as gated and oriented toward large, vetted organizations rather than general developers.

hackernews · acossta · Dec 16, 16:03 · [Discussion](https://news.ycombinator.com/item?id=50921547)

**「Context」** Titanium is Google&\#x27;s first dedicated frontier cybersecurity model, built for vulnerability discovery, patching, and red teaming rather than general-purpose tasks. Google is limiting access to a small group of partners and approved critical-infrastructure operators, allied governments, and authorized red-team and security researchers, and plans to deliver capabilities through the cybersecurity firm it acquired.

**「Gated access limits who can verify or use it」** For most developers and smaller teams, the practical consequence is likely restricted access: the release is framed around a gated, enterprise-oriented cybersecurity model, and commenters say comparable cyber-focused models require applications and vetting that shut out non-enterprise users. Google&\#x27;s own evaluation materials claim state-of-the-art results, including a 0.0% attack success rate on Gray Swan&\#x27;s Indirect Prompt Injection Benchmark 1.0, so independent reproduction will depend on whether outside teams can actually obtain access.

**「Community discussion」** Commenters questioned why the announcement appears to treat reverse engineering as more dangerous than penetration testing, arguing that quickly decoding malicious scripts and executables is valuable to defenders. Others debated whether gated, enterprise-focused access leaves small startups and individual developers with a practical way to use cybersecurity models.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/">Introducing Gemini Titanium for frontier cyber defense</a></li>
<li><a href="https://www.cnbc.com/2026/12/16/google-gemini-titanium-cybersecurity-ai-wiz.html">Google unveils Gemini Titanium cybersecurity AI model - CNBC</a></li>
<li><a href="https://techcrunch.com/2026/12/16/google-launches-titanium-its-first-dedicated-frontier-cyber-model/">Google launches Titanium, its first dedicated frontier cyber ...</a></li>
<li>Introducing Gemini Titanium for frontier cyber defense</li>
<li>Introducing Gemini Titanium for frontier cyber defense</li>
<li>Google Launches Gemini Titanium, A Cybersecurity Model That Beats GPT Astra And Fable On Some Benchmarks</li>

</ul>
</details>

**Tags**: `#AI`, `#cybersecurity`, `#Google Gemini`, `#model access policy`, `#LLM`

---

<a id="item-tech-news-8"></a>
### [Google releases Gemini Live 1 and Gemini Live Duplex 1 voice models](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) ⭐️ 7.0/10

Google has released Gemini Live 1 \(gemini-live-1\) for upgrading production voice agents in Google AI Studio and the Gemini API, and Gemini Live Duplex 1 \(gemini-live-duplex-1\) for trying out conversational tasks in AI Studio or building through the Live Interactions API. According to the announcement text quoted in the discussion, the duplex API supports WebRTC and WebSocket transport, asynchronous tool calling, and Google Search grounding, and Google points developers to a model comparison guide and pricing. Google positions Duplex 1 for use cases such as pressure-testing a pitch, debating an idea aloud, or sharing a screen for live feedback.

hackernews · acossta · Dec 16, 20:07 · [Discussion](https://news.ycombinator.com/item?id=50925298)

**「Background」** Full-duplex interaction, as described for Gemini Live Duplex 1, means the model can listen, watch, and talk at the same time rather than waiting for a user turn to finish \(tool-1-1, tool-1-2\). Conventional turn-taking voice agents process one side of the conversation at a time, so simultaneous input and output is the key capability that distinguishes this model from earlier real-time voice-agent designs.

**「Impact」** For teams moving from experimentation to production, Google&\#x27;s guidance separates the two paths: production voice agents are directed to Gemini Live 1 through AI Studio and the Gemini API, while Duplex 1 is presented for AI Studio and the Live Interactions API.

**「Community discussion」** Early testers reported mixed results: one said Gemini Live Duplex 1 audio in AI Studio fell a couple of sentences behind the on-screen transcript after a few minutes, adding that they hoped it was a UI problem rather than a model issue, while another said Gemini Live 1 &quot;seems good&quot; in a brief test. A separate tester described Gemini talking to itself when using a microphone and speakers at maximum volume, and said it identified the problem but could not isolate its own voice.

<details><summary>References</summary>
<ul>
<li>Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1</li>
<li>Google&#x27;s Gemini Live Duplex 1 can listen, watch, and talk at the same time - The New Stack</li>

</ul>
</details>

**Tags**: `#Gemini`, `#voice agents`, `#real-time audio`, `#API`, `#Google AI`

---

<a id="item-tech-news-9"></a>
### [Xiaomi RF Team&\#x27;s Low-Voltage GaN Amplifier Paper Accepted at IEDM 2026](https://card.weibo.com/article/m/show/id/2309405376796341698849) ⭐️ 7.0/10

Xiaomi&\#x27;s handset RF team, working with Suzhou Nengxun High-Energy Semiconductor and the Hong Kong University of Science and Technology, has had a paper accepted at the 72nd International Electron Devices Meeting \(IEDM 2026\), its second consecutive appearance. The paper reports a broadband low-voltage GaN RF power amplifier chip covering the U6G candidate band at 6.425–7.125 GHz. According to Xiaomi, the chip achieves 57% power-added efficiency and 39 dBm saturated output power at a 10 V supply under continuous-wave testing, addressing GaN&\#x27;s high-voltage requirements that have made it difficult to adapt to phone power supplies. The result is an early-stage research chip reported by the company, not a deployed handset component.

telegram · zaihuapd · Dec 16, 13:37

**「Background」** U6G refers to the 6.425–7.125 GHz candidate spectrum for 6G, corresponding to 3GPP band n104. GaN power amplifiers can offer high output power and efficiency, but conventional GaN devices generally require supply voltages too high for handset power systems; this work targets that gap with a 10 V low-voltage GaN HEMT and a two-stage MMIC power amplifier.

**「Impact」** For handset RF-front-end developers, the reported 10 V operation directly targets the supply-voltage mismatch that has limited GaN&\#x27;s use in phones and makes U6G candidate-band GaN power amplifiers a more plausible research path. Xiaomi does not report integration, reliability, or deployment data, so this remains an early-stage chip result rather than a product-ready component.

<details><summary>References</summary>
<ul>
<li>Extending low voltage GaN PAs for 6GHz handsets - Compound Semiconductor News</li>
<li>IEEE IEDM 2026 | 19-2 | 0.1-μm Y-gate Low-voltage GaN HEMT and MMIC PA with PC1.5-required Power Rating and Record-high PAE of 57% for U6G Handset Applications</li>

</ul>
</details>

**Tags**: `#6G`, `#GaN RF`, `#power amplifier`, `#IEDM`, `#Xiaomi`

---