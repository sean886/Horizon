---
layout: default
title: "Horizon Summary: 2026-12-23 (EN)"
date: 2026-12-23
lang: en
---

> From 41 items, 10 important content pieces were selected

---

**Technology News**
1. [SGLang v1.0.1 adds model support, requires PyTorch 2.15](#item-tech-news-1) ⭐️ 8.0/10
2. [Samba 修复 CVSS 9.8 分匿名内存泄露漏洞，攻击者可窃取密码哈希](#item-tech-news-2) ⭐️ 8.0/10
3. [OpenWrt 25.12.7 fixes 13-year-old uhttpd root-execution flaw](#item-tech-news-3) ⭐️ 8.0/10
4. [Kansas Declares Emergency After AI Cyberattack Takes Down Unemployment System](#item-tech-news-4) ⭐️ 8.0/10
5. [Blood: a new self-hosted programming language](#item-tech-news-5) ⭐️ 7.0/10
6. [Aurora Silicon Beta Adds Linux Support for M1-M6 Macs](#item-tech-news-6) ⭐️ 7.0/10
7. [Anthropic Publishes Cryptography Notes With Claude&\#x27;s Lower-Bound Attempt](#item-tech-news-7) ⭐️ 7.0/10
8. [Git 2.98 improves large-repo performance, adds squash, signals Git 3.0](#item-tech-news-8) ⭐️ 7.0/10
9. [SemiAnalysis estimates 34GW committed, 4GW delivered in Inner Mongolia](#item-tech-news-9) ⭐️ 7.0/10

**Financial News**
1. [S&amp;P downgrades Nvidia to AA- with negative outlook](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [SGLang v1.0.1 adds model support, requires PyTorch 2.15](https://github.com/sgl-project/sglang/releases/tag/v1.0.1) ⭐️ 8.0/10

SGLang v1.0.1, covering 2,256 PRs from 485 contributors, adds serving support for new LLM, VLM, diffusion, reranking, and VLA models including Qwen4-35B-A3B, Mistral-Large-4, Hy4/Hy4-flash, Amazon Ergo, Step-5-Preview, Nemotron 3.5 variants, and Ideogram 4.6. The release moves to PyTorch 2.15 for CUDA 13.4 and adds features such as retraining-free middle-layer looping with \`--training-free-loop\`, \`nvfp4\_online\` quantization for dense models, and direct loading of community GGUF and ComfyUI FP8 files for image and video models. SGLang also changed its Docker Hub layout so each platform has its own repository, with nightly builds separated from releases, and the alpha \`sglang serve\` command now recommends a Cookbook launch command based on detected hardware. Users upgrading must install from the CUDA 13.4 PyTorch wheel index and use the platform-specific Docker repositories.

github · Fridge003 · Dec 22, 05:08

**「Background」** SGLang is an open-source serving framework for LLM, vision-language, diffusion, and VLA models, with model support delivered through per-model integrations and hardware-specific backends, so its releases accumulate changes across many model families and accelerators rather than a single code path. Because its serving stack depends on tightly coupled external toolchain versions, v1.0.1 pins PyTorch 2.15 for CUDA 13.4 and splits its Docker Hub images by platform, moving AMD images to a separate \`lmsysorg/sglang-rocm\` repository and nightly builds to dedicated \`-nightly\` repositories.

**「Impact」** Organizations upgrading must update deployment tooling for two changes: SGLang 1.0.1 requires PyTorch 2.15 for CUDA 13.4 and the \`--extra-index-url https://download.pytorch.org/whl/cu134\` option, while AMD images are now published under \`lmsysorg/sglang-rocm\` and nightly images under \`lmsysorg/sglang-nightly\` and \`lmsysorg/sglang-rocm-nightly\`.

**Tags**: `#LLM inference`, `#model serving`, `#open source`, `#release notes`, `#SGLang`

---

<a id="item-tech-news-2"></a>
### [Samba 修复 CVSS 9.8 分匿名内存泄露漏洞，攻击者可窃取密码哈希](https://www.samba.org/samba/security/CVE-2026-125632.html) ⭐️ 8.0/10

Samba 已发布 4.25.4、4.24.11 和 4.23.15 版本，修复编号为 CVE-2026-125632 的漏洞（CVSS 评分 9.8），该漏洞影响自 3.4.0 以来的所有 Samba 版本。未认证攻击者每次请求最多可读取 8 KiB 服务器内存，这可能暴露密码哈希，并进一步导致域控制器被接管。已泄露的密码在打补丁后仍然有效，因此管理员应更换可能已暴露的凭据；公告中提到的唯一缓解措施“restrict anonymous = 2”只能阻止匿名攻击者，不能阻止已认证用户。

telegram · zaihuapd · Dec 22, 06:31

**「Why the leak is severe」** Since Samba 4.16.0, svcctl requests have been handled by the rpcd\_classic process, which runs as root and serves multiple clients alongside services such as srvsvc, wkssvc, netdfs and eventlog. According to coverage of the advisory, the unauthenticated disclosure path is the svcctl QueryServiceStatusEx call, which lets an anonymous client read up to 8 KiB of that process&\#x27;s memory per request.

**「影响」** 仅升级并不能彻底消除风险：受影响的部署应假定密码哈希可能已经泄露，并在打补丁之外轮换相关密码。由于是否已认证的攻击者不受缓解配置影响，在打补丁前依靠“restrict anonymous = 2”的站点仍会暴露。

<details><summary>References</summary>
<ul>
<li><a href="https://www.samba.org/samba/security/CVE-2026-125632.html">Samba - Security Announcement Archive</a></li>
<li><a href="https://1275.ru/vulnerability/samba-zakryla-15-uyazvimostey-dve-kriticheskie-zahvat-domena-i-kod-na-servere_62563">Samba закрыла 15 уязвимостей, две критические - захват домена...</a></li>

</ul>
</details>

**Tags**: `#security-vulnerability`, `#samba`, `#cve`, `#open-source`, `#patch-management`

---

<a id="item-tech-news-3"></a>
### [OpenWrt 25.12.7 fixes 13-year-old uhttpd root-execution flaw](https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html) ⭐️ 8.0/10

OpenWrt released version 25.12.7 this week to fix a CVSS 9.8 vulnerability in uhttpd that could allow anyone able to reach the router&\#x27;s web interface to execute commands as root without logging in. The project said the vulnerable code dates back to 2013 and that all builds including uhttpd-mod-ubus are affected. Default firewall rules block internet access to the service, so an attacker must be on a network that can reach the web interface. Root command execution has so far been demonstrated on only one build, and the end-of-life 24.10 branch has no dedicated fix.

telegram · zaihuapd · Dec 22, 11:40

**「Background」** uhttpd is the web server shipped with OpenWrt, and the LuCI web interface relies on its ubus JSON-RPC endpoint at /ubus. The patched flaw is heap corruption in that endpoint&\#x27;s list method, according to the project&\#x27;s 25.12.7 release notes.

**「Impact」** Administrators running affected OpenWrt builds should upgrade to 25.12.7 and keep the web interface inaccessible from untrusted networks; users of the unsupported 24.10 branch will not receive a dedicated patch.

<details><summary>References</summary>
<ul>
<li><a href="https://openwrt.org/releases/25.12/notes-25.12.7">[ OpenWrt Wiki] OpenWrt 25 . 12 . 7 - Service Release - 21. December...</a></li>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/21/1">oss-security - OpenWRT : uhttpd pre-auth RCE etc. prior to 25 . 12 . 7</a></li>

</ul>
</details>

**Tags**: `#OpenWrt`, `#security vulnerability`, `#uhttpd`, `#router firmware`, `#remote code execution`

---

<a id="item-tech-news-4"></a>
### [Kansas Declares Emergency After AI Cyberattack Takes Down Unemployment System](https://content.govdelivery.com/attachments/KSOG/2026/12/21/file_attachments/3905562/EO%2026-08%20KDOL%20Cyberattack%20Response%20Executed.pdf) ⭐️ 8.0/10

Kansas Governor Laura Kelly declared a disaster emergency on December 21 and signed an executive order temporarily loosening unemployment-benefit filing deadlines after an AI-related cyberattack forced the state&\#x27;s unemployment insurance system offline. The state labor department said Social Security numbers and bank account details may have been exposed for claimants who filed between July 1, 2018 and December 9, 2026. The attack is described as contained, but no timeline for full system restoration has been given, and the executive order states that unemployment insurance systems in more than 30 states have been affected by attacks of this kind.

telegram · zaihuapd · Dec 22, 12:01

**「Background」** Kansas unemployment claimants generally must certify their eligibility through the state labor department to receive benefits, so taking the KDOL system offline interrupts both ongoing payments and new claims. The governor’s disaster declaration and executive order use emergency authority to temporarily relax the late-filing deadline while the state works to restore claim certification.

**「Impact」** Claimants who filed in the stated July 2018 to December 2026 window should treat their Social Security numbers and banking details as potentially compromised, and the temporary relaxation of filing deadlines means affected claimants need to check the state&\#x27;s revised reporting window rather than assume standard rules apply. Because the labor department has not set a restoration date, unemployment services remain unreliable for Kansas claimants in the interim.

<details><summary>References</summary>
<ul>
<li><a href="https://www.alexjoneslive.com/2026/12/22/wave-of-cyberattacks-strikes-31-states-sends-kansas-into-state-of-disaster/">Wave Of Cyberattacks Strikes 31 States , Sends Kansas Into State Of...</a></li>

</ul>
</details>

**Tags**: `#AI cyberattack`, `#critical infrastructure`, `#data breach`, `#government systems`, `#cybersecurity`

---

<a id="item-tech-news-5"></a>
### [Blood: a new self-hosted programming language](https://github.com/anomalyco/blood) ⭐️ 7.0/10

Blood is a new open-source programming language that is self-hosted and published on GitHub; the item did not include source content, version numbers, or benchmark results. Its release drew generally favorable technical discussion on Hacker News, with commenters praising its feature set. One commenter flagged a bootstrapping limitation: building it requires trusting a 49 MB binary blob, and they suggested adding a C bootstrap path.

hackernews · closetheloopdev · Dec 22, 20:37 · [Discussion](https://news.ycombinator.com/item?id=51013015)

**「Background」** Blood is a systems programming language whose design emphasizes safety without \`unsafe\` blocks, typed effects, and ownership/value semantics, and it has a self-hosting compiler that targets native code and WebAssembly \(tool-2-3\). The project also provides pure-Blood command-line tools for macOS and Linux \(tool-2-1\).

**「Impact」** Developers who want to audit or reproduce a Blood build from source would need to account for the reported 49 MB bootstrap binary, since that blob sits in the trust chain before self-hosting begins. A C-based bootstrap path, as suggested by a commenter, would give them an inspectable alternative.

**「Community discussion」** Several commenters were positive on technical grounds: one said they came in apprehensive after reading the docs and repository but came away thinking it was nice work, and another—tired of &quot;vibecoded&quot; languages—said Blood included features they consider essential and was much further along than their own language project.

<details><summary>References</summary>
<ul>
<li><a href="https://gitnova.dev/en/r/anomalyco/blood">anomalyco / blood : A systems programming language with... | GitNova</a></li>
<li><a href="https://github.com/anomalyco/blood">GitHub - anomalyco / blood : A stupidly fast language for building...</a></li>

</ul>
</details>

**Tags**: `#programming languages`, `#compilers`, `#self-hosting`, `#open source`, `#bootstrapping`

---

<a id="item-tech-news-6"></a>
### [Aurora Silicon Beta Adds Linux Support for M1-M6 Macs](https://aurorasilicon.org/) ⭐️ 7.0/10

Aurora Silicon has released a beta of Linux support for Apple Silicon systems from M1 through M6, opening the software to owners of those Macs. The announcement provides little technical detail about drivers, installation requirements, or hardware caveats. Early community reports describe alpha builds as usable for daily work on several M1, M4, M5, and M6 machines, but those accounts are anecdotal and the software remains in beta.

hackernews · jgoyvaerts · Dec 22, 13:38 · [Discussion](https://news.ycombinator.com/item?id=51006486)

**「Background」** Aurora Silicon is an open-source project that builds installers for several Linux distributions and adapts the kernel and drivers so an Apple Silicon Mac&\#x27;s display, speakers, and Wi-Fi work under Linux; it is also developing Windows drivers for the same hardware. The project&\#x27;s public beta is described as supporting most Macs across Apple&\#x27;s M1 through M6 generations.

**「Impact」** Mac owners with M1-M6 hardware can now try Linux through the beta, but the lack of published technical details and the anecdotal nature of early reports mean prospective users should not yet treat daily-driver compatibility as established.

**「Community Discussion」** One commenter says alphas ran on an M1 Air, M4 Air, and M5 Max MacBook Pro for months with everything working and deep sleep functioning, while another calls an M6 Mac Mini setup not painless but improving rapidly. Other commenters object to using Omarchy as a base and argue that Asahi Linux&\#x27;s policy against LLM-generated code has left it behind.

<details><summary>References</summary>
<ul>
<li><a href="https://aurorasilicon.org/">Aurora Silicon | Linux and Windows on Apple Silicon</a></li>
<li><a href="https://appleinsider.com/articles/26/12/22/aurora-silicon-beta-brings-linux-to-every-apple-silicon-generation">Aurora Silicon beta brings Linux to all Apple Silicon variants</a></li>

</ul>
</details>

**Tags**: `#Linux`, `#Apple Silicon`, `#Aurora Silicon`, `#hardware support`, `#beta`

---

<a id="item-tech-news-7"></a>
### [Anthropic Publishes Cryptography Notes With Claude&\#x27;s Lower-Bound Attempt](https://github.com/anthropics/crypto-notes) ⭐️ 7.0/10

Anthropic has published a GitHub repository of cryptography research notes, including Claude&\#x27;s attempts to find verifiable lower bounds for cryptographic functions. A commenter points to a theorem in the notes stating that for some c &gt; 0 and all large n, there is a public-key encryption scheme that takes n gates to use and more than n\(log n\)^c gates to break. The commenter notes that this example remains too weak for practical cryptography because of the log\(n\)^c gap between encrypting and breaking. The repository&\#x27;s own index markdown is described as bare, and community members have created third-party searchable and ranked indexes of the notes.

hackernews · madars · Dec 22, 19:56 · [Discussion](https://news.ycombinator.com/item?id=51012335)

**「Background」** The repository is described as a collection of rough working notes and ideas related to cryptography research, published under Anthropic&\#x27;s GitHub organization. The discussion centers on a note in which Claude attempts a verifiable lower-bound result: a proof of a minimum computational cost for breaking a cryptographic scheme, a type of guarantee that conventional cryptography generally lacks.

**「Impact」** The reported lower bound establishes only a polylogarithmic separation between the cost of using and breaking the scheme, so researchers cannot treat it as evidence of practical security for deployed cryptography; the notes instead document an early, weak example of a verifiable bound.

**「Community Discussion」** Commenter samuelknight highlighted the lower-bound theorem but judged it too weak for practical cryptography. madars said the repository&\#x27;s index markdown is bare and linked a self-built Gemini-generated searchable index with full text, while alexcarterhq linked a ranked summary of 187 of the 221 notes; htrp asked whether Claude would refuse to summarize the repository.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/anthropics/crypto-notes">GitHub - anthropics/ crypto - notes · GitHub</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#AI-assisted research`, `#Claude`, `#theoretical computer science`, `#open source`

---

<a id="item-tech-news-8"></a>
### [Git 2.98 improves large-repo performance, adds squash, signals Git 3.0](https://blog.github.com/open-source/git/highlights-from-git-2-98/) ⭐️ 7.0/10

Git 2.98 is out with performance improvements for pushing to large repositories and for repositories that share objects through alternates. The release contains 707 non-merge commits and adds a \`squash\` subcommand to \`git history\`.

The version number jumps from 2.56.1 to 2.98 to signal that Git 3.0 is nearing. Under current plans, 2.99 will be followed by 3.0, which will make SHA-256 and reftable the defaults for new repositories and require Rust to build from source; no date has been set.

telegram · zaihuapd · Dec 22, 05:53

**「Background」** Git&\#x27;s 2.x line has historically advanced one minor version per release, so the next feature release after 2.56.1 would ordinarily have been 2.57. By jumping to 2.98, the project places 2.99 as the final 2.x release before Git 3.0, which is planned to switch new repositories to SHA-256 and reftable and to require Rust for source builds; no release date has been set.

**「Impact」** Teams that build Git from source should plan for a Rust toolchain once Git 3.0 arrives, and administrators should check tooling compatibility before new repositories default to SHA-256 and reftable; neither requirement applies to 2.98, and the 3.0 date is undetermined.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.github.com/open-source/git/highlights-from-git-2-98/">Highlights from Git 2 . 98 - The GitHub Blog</a></li>
<li><a href="https://lwn.net/Articles/1115628/">Git 2 . 98 .0 released [LWN.net]</a></li>

</ul>
</details>

**Tags**: `#Git`, `#version control`, `#open source`, `#release`, `#performance`

---

<a id="item-tech-news-9"></a>
### [SemiAnalysis estimates 34GW committed, 4GW delivered in Inner Mongolia](https://newsletter.semianalysis.com/p/chinas-west-texas-inside-inner-mongolias) ⭐️ 7.0/10

SemiAnalysis estimates that, as of November, Inner Mongolia had about 34GW of committed data-center capacity, including roughly 25GW in Ulanqab, but only about 4GW delivered and another 4GW under construction. The report expects operating capacity to triple between 2026 and 2028. It identifies power transmission as the main bottleneck: generation is sufficient locally but difficult to deliver to campuses, with supply expected to be tight in 2027. Dedicated power facilities under construction are planned to support 7.6GW of load, well short of all committed capacity.

telegram · zaihuapd · Dec 22, 13:43

**「Context」** SemiAnalysis&\#x27;s China Datacenter Model builds its estimates bottom-up and counts projects at land and power-quota stages as &quot;committed,&quot; so the pipeline total is not equivalent to built or operating capacity. The same tracking puts Ulanqab&\#x27;s committed capacity at about 25GW as of November, up from 10GW in 2025.

**「Impact」** Data-center operators and planners should treat the 34GW commitment figure as pipeline rather than usable capacity: even the dedicated power infrastructure under construction is planned for only 7.6GW of load, and transmission constraints are expected to persist through 2027.

<details><summary>References</summary>
<ul>
<li><a href="https://aiweekly.co/alerts/inner-mongolia-delivered-4gw-of-34gw-ai-datacenter-pipeline">Inner Mongolia Delivered 4GW of 34GW AI Datacenter Pipeline</a></li>
<li><a href="https://runtimewire.com/article/semianalysis-counts-about-4gw-of-inner-mongolia-s-estimated-34gw-data-center">SemiAnalysis counts about 4GW of Inner Mongolia’s estimated ...</a></li>

</ul>
</details>

**Tags**: `#AI infrastructure`, `#data centers`, `#energy`, `#China`, `#SemiAnalysis`

---

## Financial News

<a id="item-finance-news-1"></a>
### [S&amp;P downgrades Nvidia to AA- with negative outlook](https://www.spglobal.com/ratings/en/regulatory/article/-/view/type/HTML/id/3679945) ⭐️ 7.0/10

S&amp;P Global Ratings said on Dec. 22 that it downgraded Nvidia&\#x27;s long-term issuer credit rating by one notch, from AA to AA-, with a negative outlook, citing material weaknesses in internal controls, insufficient executive oversight and ongoing investigations. S&amp;P said Nvidia&\#x27;s business and financial fundamentals remain strong but warned that potential export-control violations and related investigations pose downside credit risk.

telegram · zaihuapd · Dec 23, 01:43

**「Background」** S&amp;P had already placed Nvidia&\#x27;s AA issuer credit rating and the AA rating on its senior unsecured debt on CreditWatch with negative implications on Nov. 25, 2026, flagging a possible downgrade.

<details><summary>References</summary>
<ul>
<li><a href="https://www.spglobal.com/ratings/en/regulatory/article/-/view/type/HTML/id/3667832">NVIDIA Corp. &#x27;AA&#x27; Ratings Placed On CreditWatch N | S&amp;P ...</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#credit rating`, `#corporate governance`, `#export controls`, `#S&amp;P Global Ratings`

---