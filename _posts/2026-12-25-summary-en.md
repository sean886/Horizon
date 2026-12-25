---
layout: default
title: "Horizon Summary: 2026-12-25 (EN)"
date: 2026-12-25
lang: en
---

> From 31 items, 7 important content pieces were selected

---

**Technology News**
1. [Zero-Click AirDrop Exploit Chain Pairs TLS Bug With iOS PDF Viewer Flaws](#item-tech-news-1) ⭐️ 8.0/10
2. [Nvidia reportedly plans to become a frontier AI model company](#item-tech-news-2) ⭐️ 8.0/10
3. [Backdoor in upstream anacron versions 2.3-46 through 2.3-53](#item-tech-news-3) ⭐️ 7.0/10
4. [Dutch court orders Meta to halt smart glasses sales in Netherlands](#item-tech-news-4) ⭐️ 7.0/10
5. [Thelio Astra Arm Hackintosh gets custom Metal driver for AMD RDNA3](#item-tech-news-5) ⭐️ 7.0/10
6. [Tencent open-sources Hy4.1 flash with stronger office and computer-use performance](#item-tech-news-6) ⭐️ 7.0/10

**Financial News**
1. [Reuters: Dreame Shelves Hong Kong IPO After State Funding Tightens, Turns to JD.com](#item-finance-news-1) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Zero-Click AirDrop Exploit Chain Pairs TLS Bug With iOS PDF Viewer Flaws](https://calif.io/research/airdrop) ⭐️ 8.0/10

A technical write-up describes a zero-click AirDrop exploit chain that combines a TLS bug with weaknesses in the iOS PDF viewer. As characterized, the chain spans remote triggering, a sandbox escape, and forged-identity behaviour that lets a request appear to originate from the victim&\#x27;s own device or one of their contacts. The supplied item does not include CVE identifiers, affected iOS versions, or confirmation that Apple was notified, so the disclosure&\#x27;s scope and patch status are unverified.

hackernews · tech234a · Dec 24, 21:42 · [Discussion](https://news.ycombinator.com/item?id=51043148)

**「Background」** AirDrop&\#x27;s zero-click trust model depends on validating the sender&\#x27;s TLS identity before accepting a file, which is the surface Calif&\#x27;s disclosure targets. The research page describes a full zero-click chain built from a TLS bug and iOS PDF viewer issues, plus a second attack using stolen device credentials, and a secondary report describes the chain as using a damaged certificate and a real validation record against Apple&\#x27;s CVE-2026-114015 TLS fix on iOS 27.3.

**「Impact」** For iOS users, Lockdown Mode&\#x27;s automatic AirDrop-transfer block is not by itself sufficient protection: in a reported researcher demo, a malicious PDF accepted over AirDrop bypassed Lockdown Mode and yielded a jailbreak that survived an iOS 27.2 update. Comments on the disclosure note that the forged sender identity still works under Lockdown Mode, so the request can appear to come from the user&\#x27;s own device or a contact; the practical mitigation is to reject unexpected AirDrop file requests even when the sender looks familiar.

**「Community discussion」** Commenters questioned why the iOS PDF viewer appears repeatedly susceptible to this class of bug and suggested it should be sandboxed, with one calling the combination of the AirDrop and PDF flaws &quot;absolutely fatal.&quot; One commenter asked whether the three critical iOS exploits the write-up reportedly holds, including a sandbox escape, were disclosed to Apple, while another noted that Lockdown Mode stops automatic file acceptance but does not prevent the forged sender identity.

<details><summary>References</summary>
<ul>
<li><a href="https://calif.io/research/airdrop">AirDrop Me If You Can - calif.io</a></li>
<li><a href="https://www.startuphub.ai/ai-news/artificial-intelligence/2026/calif-builds-a-0-click-airdrop-chain-on-ios-27-3">Calif builds a 0-click AirDrop chain on iOS 27.3 - startuphub.ai</a></li>
<li><a href="https://www.gadgetreview.com/apples-lockdown-mode-was-supposed-to-protect-iphones-hackers-found-a-way-around-it">Apple&#x27;s Lockdown Mode Was Supposed to Protect iPhones ...</a></li>
<li><a href="https://tech.yahoo.com/cybersecurity/articles/hackers-jailbreak-iphone-lockdown-mode-134700574.html">Hackers Jailbreak iPhone In Lockdown Mode - Here&#x27;s Why This ...</a></li>
<li><a href="https://andro-news.com/en/iphone-18-pro-in-lockdown-mode-jailbroken-via-a-single-airdrop-pdf-file-surviving-ios-27-2-update/">iPhone 18 Pro in Lockdown Mode Jailbroken via a Single ...</a></li>

</ul>
</details>

**Tags**: `#iOS security`, `#AirDrop`, `#zero-click exploits`, `#TLS`, `#vulnerability research`

---

<a id="item-tech-news-2"></a>
### [Nvidia reportedly plans to become a frontier AI model company](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) ⭐️ 8.0/10

Nvidia is reportedly planning to become a frontier AI model company, according to a report attributed to CEO Jensen Huang. The report also points to a shift toward subscription-based chip offerings—hardware as a service—and robotics ambitions. The supplied excerpt gives no technical details, concrete timeline, or confirmation that the plan has shipped, so the scope of the pivot remains unclear.

hackernews · theanonymousone · Dec 24, 11:33 · [Discussion](https://news.ycombinator.com/item?id=51036170)

**「Background」** Nvidia&\#x27;s business has centered on selling accelerators outright to cloud providers, model developers and enterprises, which makes its largest buyers potential competitors if it builds its own models. Coverage of the announcement reports that Huang framed the move as an extension of existing work, saying Nvidia is already at the frontier in physical AI, robotics and biology and is now pushing for the frontier in language models. The shift also comes amid export-control pressure: The Guardian reported on Dec. 23 that many orders for Nvidia&\#x27;s cutting-edge AI chips could not be completed once US Bureau of Industry and Security controls took effect, leaving a glut in the secondhand chip market — context against which Huang, as quoted in the discussion, said Nvidia would retain ownership of its technology through the supply chain wherever questions exist.

**「Impact」** If Nvidia moves into frontier model development, it would compete directly with customers such as OpenAI and Anthropic while continuing to supply their hardware, creating a potential conflict for GPU buyers. Commenters argued that those customers&\#x27; own plans to build GPUs and ASICs could make such a pivot defensive.

**「Community discussion」** Commenters were split: some welcomed more competition for OpenAI and Anthropic, while others warned that Nvidia would be competing with its own customers and questioned whether it could attract frontier-model talent. Several also argued that robotics inference would need to remain on-premises for latency, safety, and continuity reasons.

<details><summary>References</summary>
<ul>
<li><a href="https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda">Huang : Nvidia Will Now Be a Frontier AI Model Company</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/23/cancelled-nvidia-orders-spark-glut-in-secondhand-ai-chip-market">Cancelled Nvidia orders spark glut in secondhand AI chip market</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#frontier AI models`, `#AI industry strategy`, `#hardware-as-a-service`, `#robotics`

---

<a id="item-tech-news-3"></a>
### [Backdoor in upstream anacron versions 2.3-46 through 2.3-53](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 7.0/10

A backdoor in upstream anacron has affected versions 2.3-46 through 2.3-53 since December 2025. Ubuntu 26.10 and Kali Linux shipped affected packages, while Debian stable releases are unaffected because Debian trixie carries only version 2.3-43.

hackernews · amlweems · Dec 24, 19:48 · [Discussion](https://news.ycombinator.com/item?id=51041924)

**「Background」** Anacron is a periodic job scheduler for systems that are not always powered on, such as desktops and laptops, where it runs scheduled maintenance that cron would otherwise miss. According to the oss-security advisory, the issue was found during an audit of Debian packages and affects versions 2.3-46 through 2.3-53, which can execute a 4KB payload matching a specific SHA-256 hash as root.

**「Impact」** On affected systems, detection is not as simple as looking for a 4096-byte file in /tmp: one commenter reported that anacron adds mail headers to the payload, bringing it to roughly 4300 bytes, and suggested grepping for the embedded Message-ID instead.

**「Community discussion」** Commenters questioned why such a large change to an old, stable package was merged without apparent scrutiny, and why the backdoor was limited to local privilege escalation. Another noted that anacron is installed by default on Ubuntu 26.10 desktop and current Debian testing live images, while the /tmp payload requires attacker write access.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/24/12">oss - security - backdoor in upstream anacron since Dec 2025</a></li>

</ul>
</details>

**Tags**: `#security`, `#supply-chain`, `#open-source`, `#linux`, `#backdoor`

---

<a id="item-tech-news-4"></a>
### [Dutch court orders Meta to halt smart glasses sales in Netherlands](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 7.0/10

A Dutch court has ordered Meta to stop selling its camera-equipped smart glasses in the Netherlands, according to a report on the ruling. The court cited privacy risks to bystanders who cannot reliably determine whether the glasses are recording them, focusing on the difficulty of recognizing Meta frames and checking their LED recording indicator. The source does not specify a compliance deadline or whether Meta will appeal.

hackernews · jacquesm · Dec 24, 11:23 · [Discussion](https://news.ycombinator.com/item?id=51036098)

**「Context」** Meta&\#x27;s camera-equipped smart glasses are consumer wearables whose recording capability has made bystander consent and detection the central legal issue. The Amsterdam court&\#x27;s order is an immediate ban on sales in the Netherlands, according to Al Jazeera, after the court found what POLITICO describes as disproportionate privacy risks.

**「Impact」** For Dutch customers, the order removes the ability to buy Meta&\#x27;s camera-equipped glasses in the Netherlands for as long as it remains in effect; the source does not state whether an appeal or stay is pending.

**「Community discussion」** Commenters debated the scope of the privacy rationale: one questioned why Meta&\#x27;s glasses are singled out when storefronts and concealed phone cameras also film in public, while another cited Dutch criminal provisions on covert recording and audio capture \(Arts. 139a–b, 441b\) and civil liability for posting without consent. A further commenter noted that Luxottica was also sued and claimed the Ray-Ban brand tie aids uptake while receiving little of the criticism.

<details><summary>References</summary>
<ul>
<li><a href="https://www.politico.com/news/2026/12/24/dutch-court-bans-sales-of-meta-smartglasses">Dutch court bans sales of Meta smartglasses - POLITICO</a></li>
<li><a href="https://www.aljazeera.com/news/2026/12/24/dutch-court-orders-meta-to-halt-sales-of-smart-glasses-over-privacy-fears">Dutch court orders Meta to halt sales of smart glasses over ...</a></li>

</ul>
</details>

**Tags**: `#smart glasses`, `#privacy`, `#Meta`, `#regulation`, `#Netherlands`

---

<a id="item-tech-news-5"></a>
### [Thelio Astra Arm Hackintosh gets custom Metal driver for AMD RDNA3](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 7.0/10

Jeff Geerling has documented an Arm-based Hackintosh built on Thelio Astra hardware that uses a custom Metal driver for AMD RDNA3 GPUs. The write-up covers a rare engineering combination: macOS running on non-Apple Arm hardware with a GPU driver written for Metal, which provides no public specification for driver authors.

hackernews · trollied · Dec 24, 15:42 · [Discussion](https://news.ycombinator.com/item?id=51039008)

**「Background」** Traditional Hackintosh builds assumed Intel PCs, and Apple&\#x27;s move to Arm and eventual end of Intel support raised doubts about whether the practice could continue; Geerling&\#x27;s project instead relies on the community efforts Pectin and Project Malum, plus a new Windfall Metal driver, to boot macOS 27 on a System76 Thelio Astra and a Raspberry Pi 5. Because Metal does not publish a driver specification, building a third-party Metal driver for AMD RDNA3 GPUs is a comparatively rare and technically demanding route.

**「Community discussion」** Commenter steelbrain said Metal is complicated and lacks specifications for GPU driver authors, recommending that the driver be tested against the metal2vulkan conformance suite. Other commenters said Apple&\#x27;s shift to custom Arm chips and its eventual drop of Intel support seemed likely to end Hackintosh development, making this build a notable exception.

<details><summary>References</summary>
<ul>
<li><a href="https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/">An Arm Hackintosh with a Metal driver for AMD RDNA3 GPUs</a></li>
<li><a href="https://news.lavx.hu/article/126-cores-and-amd-rdna3-metal-driver-push-arm-hackintosh-past-m4-pro">126 cores and AMD RDNA3 Metal driver push Arm Hackintosh past ...</a></li>

</ul>
</details>

**Tags**: `#hackintosh`, `#metal`, `#amd-rdna3`, `#gpu-drivers`, `#arm`

---

<a id="item-tech-news-6"></a>
### [Tencent open-sources Hy4.1 flash with stronger office and computer-use performance](https://mp.weixin.qq.com/s?src=11&amp;amp;timestamp=1798096080&amp;amp;ver=7167) ⭐️ 7.0/10

Tencent&\#x27;s Hunyuan Hy team released and open-sourced Hy4.1 flash, an incremental upgrade focused on everyday office work, front-end development, and computer-use tasks. The mixture-of-experts model has 220 billion total parameters with 12 billion active per token, accepts image-text input, and supports a 1 million-token context window. Tencent reports a 74.9% success rate on OSWorld 2.1, 6.8 percentage points above Hy4 flash, while keeping pricing unchanged from Hy4 flash. The flagship Hy4 was also updated to reduce overthinking and token use at the same price.

telegram · zaihuapd · Dec 24, 07:34

**「Context: the Hy4 flash line」** Hy4.1 flash is an incremental refresh of Tencent Hunyuan&\#x27;s earlier Hy4 flash rather than a new model line: the announcement positions it as strengthening office work, frontend development and computer-use tasks while holding pricing level with Hy4 flash, and it also updates the flagship Hy4 in the same release. &quot;Flash&quot; denotes the lower-cost variant in Tencent&\#x27;s Hy-series lineup. The source gives no release date or specifications for the earlier Hy4 flash, so the scale of the change beyond the stated 6.8-percentage-point gain on OSWorld 2.1 cannot be checked from the announcement alone.

**「Impact」** Because Tencent kept Hy4.1 flash at the same price as Hy4 flash and released it openly, teams already using the earlier model can swap it in without a budget change while getting the vendor-reported 6.8-percentage-point gain on OSWorld 2.1. The 74.9% figure is Tencent&\#x27;s own claim and has not been independently verified; organizations weighing it against other computer-use models can check the public OSWorld 2.1 leaderboard trackers.

<details><summary>References</summary>
<ul>
<li><a href="https://vectorwire.ai/benchmarks/computer-use-osworld-2-1">Computer use ( OSWorld - 2 . 1 ) Leaderboard — Model ... — Vector Wire</a></li>

</ul>
</details>

**Tags**: `#开源大模型`, `#混合专家模型`, `#多模态`, `#电脑操作智能体`, `#腾讯混元`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Reuters: Dreame Shelves Hong Kong IPO After State Funding Tightens, Turns to JD.com](https://www.reuters.com/business/retail-consumer/how-chinas-dreame-went-2-billion-state-pledges-bailout-2026-12-24) ⭐️ 8.0/10

Reuters, citing about 20 people familiar with the matter, reports that Dreame has shelved a planned 2027 Hong Kong IPO, after a prior funding round valued the company at roughly 70 billion yuan. The report says 23 of the 29 Sky Factory-linked funds secured pledges from local governments totaling 14.2 billion yuan; after local fund approvals tightened in June, Dreame shut its satellite, car-making and aviation units, cut about 10,000 staff in four months to 13,000, and is seeking support from JD.com.

telegram · zaihuapd · Dec 24, 10:17

**「Background」** Much of Dreame&\#x27;s expansion ran through joint industry funds backed by local governments: as of May 2026, one such fund had 3 billion yuan in initial registered capital, with three Dreame platforms holding 55% and three Shaoxing state platforms 45%. After local fund approvals tightened in June 2026, the company came under financing pressure, and a Dec. 22 report said it was urgently seeking funding and in close talks with JD.com.

**「Impact」** The restructuring weighs on the roughly 80 startups that the local-government-backed funds invested in, as well as on the local governments that pledged the 14.2 billion yuan, though the terms of the JD.com support have not been disclosed.

<details><summary>References</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20260512A02Y8M00">追觅科技的2025：地方国资的百亿投入，回报几何？_腾讯新闻</a></li>
<li><a href="https://www.sohu.com/a/1118323804_122553930">京东决定向追觅注资：帮助其走出困境，恢复经营连续性</a></li>

</ul>
</details>

**Tags**: `#China tech`, `#corporate restructuring`, `#local government funds`, `#layoffs`, `#IPO`

---