---
layout: default
title: "Horizon Summary: 2026-12-29 (EN)"
date: 2026-12-29
lang: en
---

> From 35 items, 12 important content pieces were selected

---

**Technology News**
1. [OpenSSH 10.7 ships large fix batch, initial classical-crypto response](#item-tech-news-1) ⭐️ 8.0/10
2. [CCC Talk on Hacking the Starlink User Terminal](#item-tech-news-2) ⭐️ 8.0/10
3. [Reported Breach at Ansible&\#x27;s Galaxy Registry Prompts Integrity Checks](#item-tech-news-3) ⭐️ 8.0/10
4. [Critical Cacti flaw allows unauthenticated admin creation on some nginx setups](#item-tech-news-4) ⭐️ 8.0/10
5. [Linux man-pages project reportedly unmaintained over lack of funding](#item-tech-news-5) ⭐️ 7.0/10
6. [Morris Worm source code reportedly recovered after 38 years](#item-tech-news-6) ⭐️ 7.0/10
7. [Claymation with Three.js: open-source browser stop-motion clay animation](#item-tech-news-7) ⭐️ 7.0/10
8. [China&\#x27;s CVERC reports Windows trojan stealing AI coding credentials and mining](#item-tech-news-8) ⭐️ 7.0/10
9. [China Submits First Comprehensive AI Law Draft for Initial Review](#item-tech-news-9) ⭐️ 7.0/10

**Technology Blog**
1. [vLLM-Omni Adds Day-0 Support for MAGI-2 MoE Diffusion Model](#item-tech-blog-1) ⭐️ 8.0/10
2. [vime v0.4.0: Faster, More Reliable RL Training with vLLM](#item-tech-blog-2) ⭐️ 7.0/10

**Financial News**
1. [2026 market review: record S&amp;P rally, AI swings and Fed rate hikes](#item-finance-news-1) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenSSH 10.7 ships large fix batch, initial classical-crypto response](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 is a security-relevant release that, according to release notes quoted in the discussion, includes an unusually large number of bug fixes, some with security impact. The notes say that in the 2.5 months between 10.6 and 10.7 more changes were committed than in all of 2025, and that the release is the project&\#x27;s initial response to growing uncertainty about classical cryptography, especially finite-field cryptography and elliptic-curve cryptography in 256-bit prime fields. The supplied excerpt does not establish a completed cryptographic transition.

hackernews · hellcow · Dec 28, 13:41 · [Discussion](https://news.ycombinator.com/item?id=51087429)

**「Background」** Elliptic-curve cryptography is a public-key approach built on the algebraic structure of elliptic curves over finite fields. OpenSSH&\#x27;s 10.7 release notes describe the release as the project&\#x27;s initial response to growing uncertainty about classical cryptography, especially finite-field cryptography and elliptic-curve cryptography in 256-bit prime fields.

**「Operational impact」** Administrators should treat OpenSSH 10.7 as a security update and test compatibility before broad deployment, since it includes security-impacting fixes alongside initial cryptography changes. They should not assume those changes complete a post-quantum migration: OpenSSH still requires endpoints to negotiate a supported post-quantum key-agreement algorithm such as mlkem768x25519-sha256.

**「Community discussion」** Commenters welcomed the apparent removal of compression at this layer as a separation-of-concerns and cryptographic improvement, while another asked whether moving back to ECDSA raises nonce-reuse concerns and what operational guidance, such as ensuring VMs have entropy sources, should accompany it. A separate commenter asked whether a minimal modern OpenSSH subset with no backward-compatibility requirements exists.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Elliptic-curve_cryptography">Elliptic - curve cryptography - Wikipedia</a></li>
<li><a href="https://www.openssh.org/txt/release-10.7">openssh .org/txt/ release - 10 . 7</a></li>
<li><a href="https://www.openssh.org/pq.html">OpenSSH: Post-Quantum Cryptography</a></li>

</ul>
</details>

**Tags**: `#OpenSSH`, `#security fixes`, `#post-quantum cryptography`, `#elliptic curve cryptography`, `#open source`

---

<a id="item-tech-news-2"></a>
### [CCC Talk on Hacking the Starlink User Terminal](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 8.0/10

A CCC conference talk, “A SpaceX Odyssey: Hacking the Starlink User Terminal,” covers security research on the Starlink user terminal. According to commenters citing the talk, SpaceX fixed the affected TFTP daemon on the same calendar day and paid a $100,000 bounty, then brought two students to Redmond to harden the rest of the stack with PAC, MDWE, and seccomp. Those remediation details are attributed to the talk and community discussion rather than independent confirmation.

hackernews · ersinesen · Dec 28, 13:07 · [Discussion](https://news.ycombinator.com/item?id=51086990)

**「Context」** The Starlink user terminal, often called the Dish, is the entry point into SpaceX&\#x27;s satellite constellation and is protected by multiple layers, including Secure Boot with signed firmware to block unauthorized software. Reporting ahead of the CCC talk described research by 0x6fe1be2 and berndoJ into a vulnerability that allowed remote code execution over the local network, which SpaceX had already fixed.

**「Impact」** According to a write-up of the talk, exploitation requires direct network access to the Starlink user terminal via Ethernet or through the supplied router in bypass mode, so terminals are not exposed to remote attacks over the internet by default. Commenters on the item report that the disclosed TFTP daemon issue was fixed the same calendar day and that SpaceX later worked with the researchers on hardening measures including PAC, MDWE, and seccomp, though those specific remediation details are attributed to the discussion rather than independently verified here.

**「Community Discussion」** Commenters praised the same-day TFTP fix and the reported deeper hardening, contrasting it with IoT and router vendors that take months to answer an initial report. One commenter questioned why the researchers reported the issue to SpaceX rather than the Ukrainians, while another noted where to find the recording link.

<details><summary>References</summary>
<ul>
<li><a href="https://media.ccc.de/v/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal">A SpaceX Odyssey : Hacking the Starlink User Terminal</a></li>
<li><a href="https://techora.ru/news/starlink-udalennoe-vypolnenie-koda-cherez-lokalnuyu-2026-11-07">Starlink : удаленное выполнение кода через локальную сеть...</a></li>
<li><a href="https://gerfalk.com/briefs/hacking-the-starlink-user-terminal/">Hacking the Starlink User Terminal · Gerfalk</a></li>

</ul>
</details>

**Tags**: `#security research`, `#hardware hacking`, `#Starlink`, `#vulnerability disclosure`, `#embedded security`

---

<a id="item-tech-news-3"></a>
### [Reported Breach at Ansible&\#x27;s Galaxy Registry Prompts Integrity Checks](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

A report from Lava Security describes a compromise of Ansible&\#x27;s official Galaxy registry and advises organizations that downloaded collections or roles since December 7 to verify their integrity, including downloads obtained through mirrors or caches. The supplied item does not include technical details of the incident or its confirmed scope, so the affected packages and attack method remain unclear.

hackernews · geerlingguy · Dec 28, 17:00 · [Discussion](https://news.ycombinator.com/item?id=51090466)

**「Background」** Ansible Galaxy is Ansible&\#x27;s official registry for community collections and roles, which users and CI/CD pipelines commonly fetch directly or through internal artifact repositories and third-party mirrors or proxies. Lava&\#x27;s report dates the compromise to December 7, 2026, and directs integrity checks at collections downloaded since then, including copies obtained automatically or through mirrors and caches.

**「Impact」** Organizations that downloaded collections or roles from Ansible Galaxy since December 7, whether directly or through a mirror or cache, should verify the integrity of what they installed, since the registry is reported offline and unverified during the investigation. With Galaxy unavailable, teams that depend on it for installs and releases need a fallback such as pinned, locally checked copies or internal mirrors; a separate StepSecurity review of collections shipped in official Ansible container images found no unexpected network activity in its tests, so systematic tampering through that channel is not established.

**「Community Discussion」** One commenter cross-posted guidance on the Ansible forum for checking which collections and roles are installed, including versions, paths, sources, and installation dates, after an earlier comment containing the instructions disappeared. Other commenters argued that package-manager repositories are currently among the highest-risk targets, and one described tightening access to self-hosted services behind a VPN in response to supply-chain concerns.

<details><summary>References</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>
<li><a href="https://www.stephane-robert.info/en/post/ansible-galaxy-compromised/">Ansible Galaxy breach: what we know and how to check your ...</a></li>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible’s Official Registry | LAVA</a></li>
<li><a href="https://insight.tmcnet.com/insight/security-incident-keeps-ansible-galaxy-offline-delays-releases-698822">Security Incident Keeps Ansible Galaxy Offline, Delays ...</a></li>

</ul>
</details>

**Tags**: `#supply-chain security`, `#Ansible Galaxy`, `#open-source security`, `#package registries`, `#incident response`

---

<a id="item-tech-news-4"></a>
### [Critical Cacti flaw allows unauthenticated admin creation on some nginx setups](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

Researchers disclosed a critical Cacti vulnerability, tracked as GHSA-qpc4-4j9q-wc9g and rated CVSS 9.8, that affects versions 1.2.0 through 1.2.31 and lets unauthenticated attackers create persistent administrator accounts. The flaw is exploitable when nginx passes requests to PHP-FPM without first checking whether the requested file exists. No fix is available, no CVE has been assigned, and a proof-of-concept exploit is public, though no attacks have been confirmed. The researchers reproduced the issue in a lab and identified three configurations that block exploitation.

telegram · zaihuapd · Dec 28, 13:57

**「Background」** Cacti is an open-source network monitoring application typically served through nginx and PHP-FPM, with its web interface executing PHP scripts dynamically. The bypass tracked as GHSA-qpc4-4j9q-wc9g depends on a deployment where nginx passes requests to PHP-FPM without first confirming that the requested file exists, a configuration the advisory and external write-ups identify as the prerequisite for the bypass.

**「Impact」** Administrators of affected Cacti deployments should restrict access and either add a file-existence check to PHP locations or set cgi.fix\_pathinfo=0, and should audit existing accounts and SNMP strings because exploitation grants persistent administrator access.

<details><summary>References</summary>
<ul>
<li><a href="https://ethiack.com/info-hub/cve-explained/ghsa-qpc4-4j9q-wc9g">GHSA-qpc4-4j9q-wc9g (Cacti authentication bypass) explained</a></li>
<li><a href="https://github.com/Cacti/cacti/security/advisories/GHSA-qpc4-4j9q-wc9g">Cacti 1.2.31 and develop: a stranger without a login creates ...</a></li>

</ul>
</details>

**Tags**: `#security-vulnerability`, `#Cacti`, `#nginx`, `#PHP-FPM`, `#CVSS-9.8`

---

<a id="item-tech-news-5"></a>
### [Linux man-pages project reportedly unmaintained over lack of funding](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 7.0/10

The Linux man-pages project is reportedly no longer maintained because of a lack of funding, according to a mailing-list post archived by LWN. The project publishes the manual pages for Linux kernel and C-library interfaces, which developers and distributions use as reference documentation. The notice does not say whether a successor maintainer, fork, or new funding source has been secured.

hackernews · LawnGnome · Dec 28, 20:16 · [Discussion](https://news.ycombinator.com/item?id=51093501)

**「Funding model behind the stoppage」** The Linux man-pages project had been maintained by Alejandro Colomar under an agreement with corporate sponsors for about two years before work stopped, according to reports on the funding shortfall. Those reports said the number of sponsors had fallen from five to three and total funding had dropped below sustainable levels, with Colomar citing inflation and a lack of support from the Linux Foundation and Sovereign Tech Agency.

**「Impact」** Distributions and downstream packagers that ship man-pages face a choice between taking over or funding maintenance and accepting documentation that may no longer track kernel and library changes.

**「Community discussion」** Commenters split on whether AI can fill the gap: one said technical writing has been hit hardest by AI and that laid-off peers now hear colleagues say “AI can do this,” while another reported that a Claude-assisted documentation project produced poorly organized output, documented things that seemed like bugs rather than features, and needed more human guidance than many of the features it covered. A separate commenter noted that Michael Kerrisk maintained the project from 2004 to 2021 and called the handover a major loss.

<details><summary>References</summary>
<ul>
<li><a href="https://technewsreel.com/software-and-development/linux-man-pages-maintenance-suspended-indefinitely-over-funding-shortfall">Linux man-pages maintenance suspended indefinitely over ...</a></li>
<li><a href="https://www.startuphub.ai/ai-news/technology/2026/man-pages-dies-of-a-funding-model-not-neglect">Man-pages dies of a funding model, not neglect | StartupHub.ai</a></li>

</ul>
</details>

**Tags**: `#Linux`, `#open source`, `#documentation`, `#software maintenance`, `#funding`

---

<a id="item-tech-news-6"></a>
### [Morris Worm source code reportedly recovered after 38 years](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 7.0/10

A Stratosphere IPS blog post reports that the original source code of the Morris Worm has been recovered after 38 years. The report has drawn provenance questions rather than independent confirmation: commenters ask whether the author contacted Robert T. Morris, whether he queried U.S. government archives through FOIA, and who held the archives used for the release. One commenter links to an Internet Archive item for the source-code release, but the available material does not establish its completeness or authenticity.

hackernews · WaluigiBSOD · Dec 28, 22:13 · [Discussion](https://news.ycombinator.com/item?id=51095312)

**「Background」** The Morris Worm was a self-replicating program that spread on November 2, 1988, affecting VAX computers and SUN-3 workstations running 4.2 and 4.3 Berkeley UNIX \[tool-2-1\]. A Cornell alumni account notes that a disk containing the worm’s source code was once displayed at the Computer History Museum and that Morris became the first person convicted under the Computer Fraud and Abuse Act \[tool-2-3\].

**「Impact」** For malware researchers and historians, the release is a candidate primary artifact for studying the worm&\#x27;s implementation, but until provenance and completeness are resolved, any use should be labeled a reported recovery rather than a verified original.

**「Community discussion」** Commenters questioned how the code was obtained, asking whether the author contacted Robert T. Morris, whether FOIA requests were made to U.S. agencies, and why he says he is not authorized to identify who held the archives; one commenter also linked to an Internet Archive copy. Another noted that Morris later cofounded ViaWeb and Y Combinator with Paul Graham.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Morris_worm">Morris worm - Wikipedia</a></li>
<li><a href="https://alumni.cornell.edu/cornellians/morris-worm/">The ‘ Morris Worm ’: A Notorious Chapter of the Internet ’s Infancy...</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#malware history`, `#source code preservation`, `#Morris Worm`, `#internet history`

---

<a id="item-tech-news-7"></a>
### [Claymation with Three.js: open-source browser stop-motion clay animation](https://github.com/fournarin/claymation) ⭐️ 7.0/10

Claymation with Three.js is an open-source browser tool for creating stop-motion-style clay animation with Three.js and WebGL. On Hacker News, the project drew 720 points and 121 comments, with users praising its drawing interface and reporting that children enjoyed using it.

hackernews · \_doctor\_love · Dec 28, 16:52 · [Discussion](https://news.ycombinator.com/item?id=51090336)

**「Background」** Claymation is a stop-motion animation technique in which modeled clay figures are photographed frame by frame. This project packages that idea as a Three.js “clay kit” in which scenes are described to a coding agent and built entirely from code, with no downloaded models or video AI.

**「Impact」** For developers inspecting the open-source implementation, one commenter identified a concrete data-format inefficiency: recipe.js handles surface marks with pair\(p\[2\], 0\), leaving 12 bits per sample unused in a format that packs x/y coordinates into 24-bit pairs.

**「Community discussion」** Commenters praised the drawing UX—one called it delightful—and reported that children used it and then played with actual clay. AntonyGarand argued that the animations feel more like stop-motion with a claymation style than like claymation itself, because the frames are too perfect and lack the material variation a human animator would introduce.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Claymation">Claymation - Wikipedia</a></li>
<li><a href="https://github.com/fournarin/claymation">GitHub - fournarin / claymation : Draw something and it comes alive in...</a></li>

</ul>
</details>

**Tags**: `#Three.js`, `#WebGL`, `#creative coding`, `#open source`, `#stop-motion animation`

---

<a id="item-tech-news-8"></a>
### [China&\#x27;s CVERC reports Windows trojan stealing AI coding credentials and mining](https://www.chinanews.com.cn/gn/2026/12-28/10755870.shtml) ⭐️ 7.0/10

China&\#x27;s National Computer Virus Emergency Response Center \(CVERC\) and other institutions recently reported a Windows trojan targeting AI development environments. The malware masquerades as a Windows system service, uses delayed sleep and anti-debugging to evade detection, runs seven cryptominers covering more than 30 cryptocurrencies, and steals saved credentials from AI coding assistants including Claude Code and Cursor IDE, messaging apps such as Telegram and Discord, and 18 browsers. The relayed report warns of possible sensitive-information leaks and financial losses but does not include indicators of compromise or remediation guidance.

telegram · zaihuapd · Dec 28, 06:00

**「Context」** The finding comes from an early-warning report \(预警报告\) published on December 28 by China&\#x27;s National Computer Virus Emergency Response Center and the National Engineering Laboratory for Computer Virus Prevention Technology, based on analysis conducted through the national collaborative virus analysis platform. That framing is the basis for treating the notice as a national CERT advisory rather than a vendor blog post.

**「Impact」** Engineers and organizations running Claude Code, Cursor IDE, Telegram, Discord, or browsers on affected Windows systems should treat credentials stored in those applications as potentially exposed and consider rotating them, although the available report does not identify affected machines or specify cleanup steps.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cverc.org.cn/head/zhaiyao/news20261228-fhxmmbd.htm">信息安全摘要 - cverc.org.cn</a></li>
<li><a href="https://news.cctv.cn/2026/12/28/ARTIpx7gTF7pR5CJdEfAF4AV261228.shtml">我国境内发现针对人工智能开发环境的木马病毒_新闻频道_央视网 (cctv....</a></li>

</ul>
</details>

**Tags**: `#malware-security`, `#AI-coding-assistants`, `#credential-theft`, `#cryptomining`, `#Windows`

---

<a id="item-tech-news-9"></a>
### [China Submits First Comprehensive AI Law Draft for Initial Review](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 7.0/10

China submitted its first comprehensive artificial intelligence law draft, the Artificial Intelligence Law of the People&\#x27;s Republic of China \(Draft\), to the 14th National People&\#x27;s Congress Standing Committee&\#x27;s 26th session for initial review on December 28. The draft contains 6 chapters and 81 articles covering AI development, governance, and international cooperation, while leaving institutional room for applications across industries. It calls for balancing development and security, establishing an AI coordination mechanism, a full-lifecycle safety risk prevention system, tiered and classified governance, and a dynamically adaptive regulatory system, and it specifies legal liability for failing to meet safety obligations or causing safety risks or serious consequences. The source does not give specific obligations, risk thresholds, or implementation timelines, and the draft has not yet been enacted.

telegram · zaihuapd · Dec 28, 08:18

**「背景」** 在此之前，中国的 AI 治理主要依托国务院及各部委层面的行政法规、规章和部门措施，而非一部统一的综合性法律。Sputnik 的中文报道将这份草案描述为中国 AI 领域的基础性、综合性立法。

**「Impact」** Because the draft establishes a tiered, category-based governance regime, full-lifecycle safety-risk controls, and explicit legal liability for failing safety obligations, AI developers and deployers in China face compliance duties whose specific thresholds and deadlines are not yet defined in this first-reading text. The draft is only at initial review by the NPC Standing Committee, so no obligations are in force; reported analysis of the draft frames the pending boundaries around data, algorithms, and platform responsibility, meaning affected organizations should track subsequent readings for the operative requirements.

<details><summary>References</summary>
<ul>
<li><a href="https://sputniknews.cn/20261228/1074846501.html">中 国 人 工 智 能 法 草 案 首 次 提请 全 国 人 大常委会 审 议 - 2026年12月28...</a></li>
<li><a href="https://news.qq.com/rain/a/20261228A07ZNK00">人工智能法草案初审：数据、算法与平台责任的三重边界</a></li>
<li><a href="https://news.cctv.cn/2026/12/28/ARTIHRWoQyO0oz5pe6TTRxUA261228.shtml">人工智能法草案提请全国人大常委会会议初次审议</a></li>

</ul>
</details>

**Tags**: `#AI regulation`, `#China`, `#AI governance`, `#policy`, `#legislation`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [vLLM-Omni Adds Day-0 Support for MAGI-2 MoE Diffusion Model](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** MAGI-2 is a 482B-parameter diffusion transformer that generates video and stereo audio together, so serving it means distributing a very large routed-expert workload alongside expensive joint attention across accelerators.

**「Solution」** The vLLM-Omni team reports day-zero support built around MAGI-2&\#x27;s multi-head latent mixture-of-experts: each of the 16 routing heads owns a bank of 256 experts and selects eight per token, so a token activates 128 of a layer&\#x27;s 4,096 experts. Sharding by routing head with eight-way Ulysses gives each worker two heads and their 512 experts, letting it route locally and exchanging only one 512-element vector per head per token in each direction. On eight B300s, switching FlashInfer&\#x27;s routed experts from BF16 to NVFP4 cut the highest peak PyTorch allocation from 173.42 to 89.41 GiB, while generation time moved only from 113.36 to 111.58 seconds; the authors stress each configuration was timed once, RGB error rose from 1.44 to 7.23, and audio quality and lip sync were not scored. Sol-Attn&\#x27;s block-sparse attention, which keeps audio, text, and reference blocks dense, reached up to 3.55× and 3.31× operator speedups at roughly 93,795 tokens on RTX PRO 6000 and RTX 5090, though B300 video runs used dense attention. Offload and scheduling changes reduced mean offline latency by 8.0% on eight B300s and 19.8% on four, although the four-GPU comparison also changed decoder layout and weight placement. The team also documents Ascend 950 support through MindIE-SD sparse attention and fused multi-head MoE.

**「Takeaway」** The work shows that expert sharding, low-precision routed weights, and sparse attention can make a 482B joint audio-video diffusion model practical shortly after release, but the authors&\#x27; caveats make clear that memory and latency gains still require repeatable isolated benchmarks and full audio-visual quality checks.

**Tags**: `#MoE diffusion`, `#expert parallelism`, `#quantization`, `#inference performance`, `#GPU memory`

---

<a id="item-tech-blog-2"></a>
### [vime v0.4.0: Faster, More Reliable RL Training with vLLM](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 7.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** RL training with vLLM requires rollout engines to follow a changing policy while training and generation overlap. As models and clusters grow, weight synchronization, request scheduling, and train-rollout mismatches become bottlenecks, and accelerator support remains uneven.

**「Solution」** vime v0.4.0 tackles these with distributed asynchronous rollout, native weight updates, and online speculative decoding. It spreads request scheduling, scoring, and filtering across Ray nodes with a global scheduler, while PipelineRL pauses decoding during sync and retains the KV cache; on Qwen3.5-35B-A3B, rollout time per step fell 15.15% and throughput rose 19.22% \(5,576 to 6,648 tokens/s\). Sparse delta sync compares Megatron shards against a snapshot and sends only changed values and indices, cutting payload 99.33% \(56.87 to 0.38 GiB\) and sync time 60.2% on Qwen3-30B-A3B; outputs matched a full-checkpoint sync. Online DSpark and EAGLE3 draft models train from Actor intermediate features and publish weights to running engines, with DSpark delivering a 2.02× rollout and 1.21× full-step speedup in the authors&\#x27; benchmark. New Weight Checker and Trace Replay tools help locate weight or probability mismatches, and native Ascend NPU support plus ROCm fixes broaden hardware coverage.

**「Takeaway」** The release argues that treating synchronization, rollout scheduling, and consistency checks as core infrastructure can produce substantial RL training gains; online draft adaptation and KV-cache retention are especially valuable when training and generation overlap.

**Tags**: `#RL training systems`, `#vLLM`, `#speculative decoding`, `#weight synchronization`, `#distributed inference`

---

## Financial News

<a id="item-finance-news-1"></a>
### [2026 market review: record S&amp;P rally, AI swings and Fed rate hikes](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html) ⭐️ 8.0/10

CNBC&\#x27;s year-end review of 2026 markets says the S&amp;P 500 rallied more than 20% from its March lows to a record closing high of 7,818.93 on Oct. 6, then fell into a correction \(a drop of at least 10%\) in November. It also notes the Federal Reserve raised its benchmark overnight lending rate twice, in September and December, to a range of 4.00% to 4.25%, its first hikes since 2023.

rss · CNBC Finance · Dec 28, 17:31

**「Background」** The Fed&\#x27;s return to tighter policy came as inflation remained above its 2% target, while the Iran war that began in late February disrupted shipping through the Strait of Hormuz, a critical route for global energy supplies.

**「Impact」** U.S. drivers faced higher fuel costs, with gasoline rising to $3.98 a gallon by late March from $2.98 in late February, according to AAA.

**Tags**: `#US equities`, `#AI investment`, `#Federal Reserve`, `#Oil shock`, `#Bitcoin`

---