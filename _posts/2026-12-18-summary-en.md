---
layout: default
title: "Horizon Summary: 2026-12-18 (EN)"
date: 2026-12-18
lang: en
---

> From 42 items, 15 important content pieces were selected

---

**Technology News**
1. [PHP publishes CVE-2026-128988 advisory for legacy-charset shell-escaping bypass](#item-tech-news-1) ⭐️ 8.0/10
2. [Claude Conjectures Sparks Debate on Validation and Grants](#item-tech-news-2) ⭐️ 8.0/10
3. [Linux kTLS &\#x27;Dirty Wrap&\#x27; flaw allows local root escalation](#item-tech-news-3) ⭐️ 8.0/10
4. [Mistral Announces Mistral 5 Nano and Flash Models](#item-tech-news-4) ⭐️ 7.0/10
5. [Go 1.28 release candidate adds vetfiles and new literal syntax](#item-tech-news-5) ⭐️ 7.0/10
6. [Magnolia launches free post-quantum CA in Europe](#item-tech-news-6) ⭐️ 7.0/10
7. [OpenCode&\#x27;s Rune v2.6.0 replaces Electron with Rust](#item-tech-news-7) ⭐️ 7.0/10
8. [1Password autofill reported to leak names, emails, partial card numbers](#item-tech-news-8) ⭐️ 7.0/10
9. [Keycloak authentication bypass reports prompt upgrade and complexity concerns](#item-tech-news-9) ⭐️ 7.0/10
10. [EU fines TikTok €1.91B under DSA over addictive design](#item-tech-news-10) ⭐️ 7.0/10
11. [AMD discloses Radeon vBIOS flaws; RX 5000 and RX 6000 get no fix](#item-tech-news-11) ⭐️ 7.0/10

**Technology Blog**
1. [Nostalgia for the Old Internet Is Really Nostalgia for Youth](#item-tech-blog-1) ⭐️ 4.0/10

**Financial News**
1. [China fines Kuaishou 417 million yuan over vetting of food-delivery merchants](#item-finance-news-1) ⭐️ 8.0/10
2. [US Senate passes bill to ban Chinese-made cars until 2042, China&\#x27;s Foreign Ministry responds](#item-finance-news-2) ⭐️ 7.0/10
3. [Global Carbon Project forecasts China&\#x27;s fossil CO2 emissions to fall 0.9% in 2026](#item-finance-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [PHP publishes CVE-2026-128988 advisory for legacy-charset shell-escaping bypass](https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp) ⭐️ 8.0/10

PHP has published a GitHub security advisory for CVE-2026-128988, a shell-escaping bypass involving legacy character sets that can lead to command injection. The supplied advisory has no body text, so the exact affected functions, versions, and exploitation conditions are not detailed here. A commenter points to the PHP 8.6, 8.5, 8.4, 8.3, and 8.2 changelogs, which list the CVE among critical fixes, indicating that patched releases are available in those branches.

hackernews · petecooper · Dec 17, 14:22 · [Discussion](https://news.ycombinator.com/item?id=50936130)

**「How the escaping bypass works」** PHP&\#x27;s shell-escaping functions—escapeshellcmd\(\), escapeshellarg\(\), and the escaping applied to mail\(\)&\#x27;s fifth argument—use php\_mblen\(\) and the process LC\_CTYPE locale to determine each input character&\#x27;s length. When the locale reports a multibyte character, PHP copies all of its bytes to the output before checking them for shell syntax. With legacy multibyte charsets such as GBK, GB18030, Big5, or Shift\_JIS in use, that behavior creates the escaping bypass tracked as CVE-2026-128988.

**「Impact」** Applications that pass untrusted input to PHP&\#x27;s shell-escaping routines while running under legacy, non-UTF-8 locales may remain exposed to command injection unless updated to a release containing the fix.

**「Community discussion」** Commenters noted that non-UTF-8 locales persist because older CJK binaries and runtimes can mangle or crash on UTF-8 input, and one speculated that seven seemingly unrelated reporters suggested automated tooling helped find the bug. A sysadmin reported updating six servers in about five minutes, framing the patch as routine.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp">Shell escaping bypass with legacy charsets can lead to command ...</a></li>
<li><a href="https://vulners.com/cve/CVE-2026-128988">CVE - 2026 - 128988 - vulnerability database | Vulners.com</a></li>
<li><a href="https://news.resiliencesecurities.com/cve/CVE-2026-128988">CVE - 2026 - 128988 : Shell escaping bypass ... | Resilience Intel</a></li>

</ul>
</details>

**Tags**: `#PHP`, `#CVE`, `#command injection`, `#shell escaping`, `#legacy charsets`

---

<a id="item-tech-news-2"></a>
### [Claude Conjectures Sparks Debate on Validation and Grants](https://www.anthropic.com/conjectures) ⭐️ 8.0/10

Anthropic&\#x27;s Claude Conjectures project presents AI-generated scientific conjectures as candidate ideas for investigation. The supplied announcement does not detail how those conjectures are validated, what experimental evidence supports them, or what access and eligibility conditions apply. Commenters focused on the gap between generating hypotheses and testing them in a laboratory, and on whether the project&\#x27;s grant terms can cover the wet-lab work required.

hackernews · acossta · Dec 17, 17:05 · [Discussion](https://news.ycombinator.com/item?id=50938868)

**「Background」** The catalog grew out of a two-month effort by Anthropic&\#x27;s molecular biology team, which Reuters reports used thousands of Claude agents to mine public genomics data and narrow tens of thousands of leads to several hundred research candidates. Anthropic&\#x27;s own project page says each accepted project receives $120,000 in cash, including up to $20,000 for indirect costs, plus $100,000 in Claude credits.

**「Validation bottleneck」** Academic researchers pursuing the conjectures face a validation bottleneck rather than an idea-generation one: commenters citing the award terms—$120,000 in cash plus $100,000 in Claude credits per conjecture—warn that wet-lab consumables can quickly exceed that funding, while research on self-driving labs aims to reduce validation time and cost but still faces its own bottlenecks. Teams should therefore secure experimental partners or budget for wet-lab validation before treating an award as sufficient to test a conjecture.

**「Community Discussion」** Commenters argued that generating conjectures is not the main bottleneck: skybrian said validation requires wet-lab experiments and organizations outside data centers, while rbartelme questioned whether a grant of $120,000 plus $100,000 in Claude credits per conjecture—the terms quoted in the thread—could cover laboratory consumables. 6thbit raised a separate concern that funding academics to validate model-generated ideas could create incentive problems, and the thread provided no independent verification of the project&\#x27;s results.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/conjectures">Introducing Claude Conjectures \ Anthropic</a></li>
<li><a href="https://tech.yahoo.com/ai/claude/articles/anthropic-offers-scientists-100-million-182036747.html">Anthropic offers scientists up to $100 million in grants to ...</a></li>
<li><a href="https://arxiv.org/abs/2607.04508">[2607.04508] Compressing the Validation Bottleneck: An ...</a></li>
<li><a href="https://www.nature.com/articles/d41586-026-03270-1">AI agents enter the ‘wet lab’ | Nature</a></li>

</ul>
</details>

**Tags**: `#AI for science`, `#scientific discovery`, `#Claude`, `#research funding`, `#AI-generated hypotheses`

---

<a id="item-tech-news-3"></a>
### [Linux kTLS &\#x27;Dirty Wrap&\#x27; flaw allows local root escalation](https://thehackernews.com/2026/12/new-linux-dirty-wrap-exploit-lets.html?hl=zh-CN&amp;amp;m=1) ⭐️ 8.0/10

Security researcher Juan Agustin Niccolini has published exploit code for a Linux kernel kTLS vulnerability, tracked as CVE-2026-145930 and named &quot;Dirty Wrap,&quot; that lets an unprivileged local user modify read-only files in the page cache and escalate to root. The flaw has been verified on default configurations of six major distribution families, affecting unfixed Linux kernels from v4.20 through v7.4-rc6 and some backported kernels such as RHEL 8.10; listed affected systems include RHEL, AlmaLinux, Rocky, Oracle and CloudLinux 8–10, Debian 12/13, and Ubuntu 24.04. RHEL/CentOS 6 and 7 are not affected, and Ubuntu 26.04 is generally difficult to exploit because it restricts loading the tls module by default. The vulnerability is not remotely exploitable and requires local code execution plus a loaded tls module, but hosts that load the module could allow escape from a default Docker container.

telegram · zaihuapd · Dec 17, 03:32

**「Background」** kTLS is a Linux kernel facility that lets an application hand TLS encryption for a TCP socket over to the kernel, which then encrypts records using a key supplied by the program. Because that path operates on file-backed memory, the Dirty Wrap flaw allows an unprivileged local user to overwrite the page cache of a file they could otherwise only read.

**「Impact」** Administrators of affected systems need to apply kernel fixes, with particular attention to container hosts where the tls module is loaded, since a local attacker could potentially move from a default Docker container to the host; environments that do not load tls, such as Ubuntu 26.04 by default, have a reduced exposure.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/16/3">oss-security - CVE - 2026 - 145930 &quot; Dirty Wrap &quot;: Linux privilege...</a></li>
<li><a href="https://agus.red/DirtyWrap">Dirty Wrap : any user becomes root through kTLS</a></li>

</ul>
</details>

**Tags**: `#Linux 内核`, `#kTLS`, `#本地提权`, `#CVE-2026-145930`, `#容器逃逸`

---

<a id="item-tech-news-4"></a>
### [Mistral Announces Mistral 5 Nano and Flash Models](https://mistral.ai/news/mistral-5/) ⭐️ 7.0/10

Mistral has announced Mistral 5 Nano and Flash, two new models in its Mistral 5 line. The supplied source contains no product page or official details on specifications, pricing, availability, or benchmark claims. Community discussion focuses on benchmark results and parameter efficiency, but those figures are commenter reports rather than verified vendor details.

hackernews · terramex · Dec 17, 18:33 · [Discussion](https://news.ycombinator.com/item?id=50940325)

**「Background」** Mistral 5 is the branding for a new Mistral model family that the company&\#x27;s Hugging Face organization calls &quot;NemoChonks,&quot; described there as pareto-frontier general-purpose models pitched on performance, speed, and cost. Commenters frame the release as a generational jump over earlier Mistral models such as Mistral Large 4, which they say had been lagging in their own evaluations, and the open weights are published under names like NemoChonk-Nano-95B-A7B.

**「Impact」** Mistral 5 Flash launches in Preview at $0.21 per million input tokens, $0.025 per million cached input tokens, and $0.60 per million output tokens, so adopters should plan around preview-stage pricing and availability and compare cost per completed task rather than per-token rates. One commenter makes exactly that point, estimating that a rival priced 16.7 times higher per output token can still cost only about 22% more per benchmark because it emits roughly 65% fewer output tokens. For Mistral 5 Nano, a commenter reports that 5- or 6-bit quantizations run comfortably with large context on machines such as a DGX Spark or Strix Halo, though with an assumed small quality loss, which would make per-commit security scanning practical.

**「Community discussion」** Commenters reported strong benchmark showings—one said Flash answered 41 of 43 questions in a data-analytics exam, and another cited Nano&\#x27;s 64 on the AA cyber index—while a recurring caveat was whether these results reflect real-world use. One commenter argued that Mistral had made a significant parameter-efficiency breakthrough but remained far behind models such as gpt-6.2-sol on token efficiency, citing Artificial Analysis figures; another described Nano as cheap and locally runnable for per-commit security scanning.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/mistralai">Org profile for Mistral on Hugging Face, the AI community building the...</a></li>
<li>Mistral 5 Flash - Intelligence, Performance &amp; Price Analysis</li>
<li>Mistral 5. Nano and Flash</li>

</ul>
</details>

**Tags**: `#LLM release`, `#Mistral AI`, `#parameter efficiency`, `#benchmarking`, `#AI industry`

---

<a id="item-tech-news-5"></a>
### [Go 1.28 release candidate adds vetfiles and new literal syntax](https://go.dev/doc/go1.28) ⭐️ 7.0/10

Go 1.28 has reached release candidate status with a sizable set of language and tooling changes for Go developers. The release introduces vetfiles, which package static analyzers into libraries, adds new composite-literal syntax, and changes gofmt&\#x27;s doc-comment behavior. As a release candidate, it is available for testing ahead of the final release rather than as a stable release.

hackernews · typical182 · Dec 17, 17:08 · [Discussion](https://news.ycombinator.com/item?id=50938897)

**「Background」** Go composite literals have traditionally required writing the type before the brace-bound elements, and a 2015 Go issue requested type-inferred composite literals to remove that repetition. The Go 1.28 release was scheduled for February 2027; this release candidate includes the inferred-literal syntax along with other planned changes such as stricter string\(int\) conversions and a real RSS memory measurement.

**「What this changes for adopters」** For library authors, vetfiles lets custom checks be attached to a package and consumed by existing drivers such as cmd/vet and gopls through the go/analysis Analyzer, Pass, and Diagnostic interface, instead of requiring users to build and run a separate binary with their own repeated type-checking step — the gap one commenter on the thread said had kept minor checks out of shared libraries. On the compatibility side, gofmt and go fmt no longer rewrite ASCII quote sequences such as &\#x27;&\#x27; and \`\` in doc comments into Unicode quotes, so documentation that intentionally contains those sequences is no longer altered by formatting. Because this is a release candidate, not a final release, teams should treat both behaviors as candidates for verification rather than settled until Go 1.28 ships.

**「Community discussion」** Commenters welcomed vetfiles as closing a library-usability gap in Go&\#x27;s analysis framework, with Groxx noting that minor checks previously did not justify adding another binary and repeated linting steps to a build process. Another commenter compared the new composite-literal initialization syntax to C++ initialization, describing it as similarly complex.

<details><summary>References</summary>
<ul>
<li>What&#x27;s Coming in Go 1.28: Early Look at the Draft Release Notes - Gopher Guides</li>
<li>spec: type inferred composite literals · Issue #12854 · golang/go - GitHub</li>
<li><a href="https://pkg.go.dev/golang.org/x/tools/go/analysis">analysis package - golang.org/x/tools/go/analysis - Go Packages</a></li>
<li><a href="https://www.good.box/horizon/2026-12-18-2">Go 1.28 候选版发布：vetfiles 与 gofmt 调整 · goodBOX</a></li>
<li><a href="https://go.dev/doc/go1.28">Go 1.28 Release Notes - The Go Programming Language</a></li>

</ul>
</details>

**Tags**: `#Go`, `#programming languages`, `#static analysis`, `#tooling`, `#release`

---

<a id="item-tech-news-6"></a>
### [Magnolia launches free post-quantum CA in Europe](https://blog.magnolia-ca.eu/hello/) ⭐️ 7.0/10

Magnolia has launched a free post-quantum certificate authority operated in Europe, as described in its announcement post. The available material is an announcement rather than a technical deep-dive and does not establish supported signature algorithms, ACME issuance behavior, or trust-store status. Community discussion focused on Merkle Tree Certificates and on distributing issuance to ccTLD operators.

hackernews · toomuchtodo · Dec 17, 20:30 · [Discussion](https://news.ycombinator.com/item?id=50942178)

**「Background」** A post-quantum certificate authority issues certificates signed with algorithms that are intended to resist attack by a quantum computer rather than the classical signature schemes used in today&\#x27;s Web PKI. Google said in February 2026 that it was launching a program in Chrome to make HTTPS certificates secure against quantum computers, and the supplied comments refer to Merkle Tree Certificates as one approach to batching issuance into a published tree.

**「Community discussion」** Commenters recommended an introductory talk on Merkle Tree Certificates, asked whether ACME issuance for batched MTCs would require clients to poll until the next tree head is published, and suggested that issuing intermediate certificates to ccTLD operators could distribute load and improve sovereignty and resilience. A separate commenter cautioned that a &quot;post-quantum&quot; label typically reflects the absence of a publicly disclosed attack rather than a proof that quantum computers provide no advantage.

<details><summary>References</summary>
<ul>
<li>Cultivating a robust and efficient quantum-safe HTTPS - Google Blog</li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#certificate authorities`, `#Merkle Tree Certificates`, `#ACME`, `#digital sovereignty`

---

<a id="item-tech-news-7"></a>
### [OpenCode&\#x27;s Rune v2.6.0 replaces Electron with Rust](https://opencode.ai/changelog/v2.6.0) ⭐️ 7.0/10

OpenCode&\#x27;s Rune v2.6.0 moves the developer tool to a native Rust desktop and web stack, replacing Electron. The release is being discussed for startup-speed and memory-efficiency gains. A community commenter, citing linked PRs, reports Windows warm-start first paint dropping from 556 ms to 38.1 ms and input readiness from 597 ms to 40.0 ms, roughly 15x faster; these figures are not independently verified here.

hackernews · wondersky · Dec 17, 15:01 · [Discussion](https://news.ycombinator.com/item?id=50936753)

**「Background」** Electron apps bundle a browser runtime, which simplifies cross-platform UI work but adds startup time and memory overhead. Coverage before the v2.6.0 changelog described OpenCode Rune as a native desktop client for the open-source OpenCode coding agent, rebuilt from scratch in Rust; the changelog announces the switch away from Electron to that native desktop and web stack.

**「Impact」** If the cited desktop gains hold, Windows users get near-instant first paint and input readiness, while the main reported tradeoff is Rust build cost: a commenter describes compilation as slow and disk-intensive even when the resulting binaries are small and memory-efficient.

**「Community discussion」** Commenters welcomed renewed attention to memory efficiency, but challenged the &quot;100x&quot; framing by pointing to roughly 15x measured startup gains. Another participant argued that Rust&\#x27;s slow, disk-heavy compilation and caching requirements can offset its runtime advantages.

<details><summary>References</summary>
<ul>
<li>All New Native Rust Desktop App for the OpenCode Coding Agent - YouTube</li>

</ul>
</details>

**Tags**: `#Electron migration`, `#Rust desktop apps`, `#startup performance`, `#memory efficiency`, `#developer tools`

---

<a id="item-tech-news-8"></a>
### [1Password autofill reported to leak names, emails, partial card numbers](https://www.terra.security/blog/1leak-1password-autofill-leak) ⭐️ 7.0/10

A Terra Security report examined a 1Password browser-autofill issue that could expose a user’s name, email address, and partial card numbers. The reported exposure is limited to those fields rather than full credentials or complete payment-card numbers. The disclosure prompted Hacker News discussion about whether the risk is specific to 1Password or inherent to running password managers inside browser extensions.

hackernews · mkmk · Dec 17, 17:43 · [Discussion](https://news.ycombinator.com/item?id=50939439)

**「Background」** Autofill works by having a browser extension surface saved identities and payment cards in a menu attached to page forms, which runs in the browser&\#x27;s page context. The Terra Security report says the exposure affected pages visited while the 1Password vault was unlocked, that name and card-digit leaks were fixed, and that email addresses still leak by default; its demo ran only in Chromium browsers.

**「Practical consequence」** Users who rely on the browser extension should note that the reported exposure covers identity and partial payment data, not full credentials. Because the demo page runs its checks only in Chromium browsers, applicability to Firefox, Safari, and other browsers remains unclear.

**「Community debate」** Commenters debated where the fault lies: one argued browser extensions should be abandoned in favor of native autofill, while another said the issue reflects a browser security-model failure rather than a 1Password-specific flaw. Another commenter said 1Password moved to an extension-resident manager after Manifest V2 deprecation, and a further commenter asked whether shorter vault-lock and clipboard-clear timers would mitigate the risk.

<details><summary>References</summary>
<ul>
<li><a href="https://www.terra.security/blog/1leak-1password-autofill-leak">1 Password Autofill Leaked Name , Email &amp; Card Digits</a></li>

</ul>
</details>

**Tags**: `#security`, `#password-managers`, `#browser-extensions`, `#autofill`, `#privacy`

---

<a id="item-tech-news-9"></a>
### [Keycloak authentication bypass reports prompt upgrade and complexity concerns](https://nvd.nist.gov/vuln/detail/cve-2026-127227) ⭐️ 7.0/10

A Hacker News submission links a CERT-EU security advisory for a Keycloak vulnerability tracked as CVE-2026-127227, described as an authentication bypass that can lead to account takeover in the open-source identity provider. The item as supplied provides no affected versions, patch status, or exploit conditions, so the precise scope and remediation cannot be verified from it. Commenters reading the advisory describe a bug that lets a signed-in user switch into another user&\#x27;s account, reported to involve both passkeys and federated login; one commenter argued that the cited 9.6 severity rating understates the exposure for a component sitting in so many critical authentication flows.

hackernews · mahmoudimus · Dec 17, 20:44 · [Discussion](https://news.ycombinator.com/item?id=50942394)

**「Background」** Keycloak is an open-source identity and access management server used to centralize authentication and single sign-on for applications. Because it can act as a shared identity layer, flaws affecting login flows or account mapping can have consequences beyond a single application.

**「Impact」** An affected deployment can be taken over by logging in as any local user — including a realm administrator — without that user&\#x27;s password or MFA, according to Ostorlab&\#x27;s analysis, so internal-only use does not remove the risk if untrusted users can reach the login flow. Administrators should plan the upgrade to a fixed release carefully: a commenter reports that moving from an older version can trigger a lengthy \`EVENT\_ENTITY\` index build that locks the database, and recommends truncating event data and setting an expiration beforehand.

**「Community discussion」** One commenter reported that upgrading from a much older release to the latest can stall on schema migration: adding an index to a large EVENT\_ENTITY table locked the database and left Keycloak unusable for what would likely have been hours, so they advised truncating event data and setting a sensible expiration before upgrading. Another, who uses Keycloak as the primary identity provider for their own product, said repeated security issues make it harder to sell, and questioned whether adopting software with a thousand unused features is worth the added attack surface even while agreeing with the principle of not rolling your own authentication.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.ostorlab.co/keycloak-broker-account-takeover-cve-2026-127227.html">Keycloak Identity Brokering Account Takeover ( CVE - 2026 - 127227 )</a></li>

</ul>
</details>

**Tags**: `#security vulnerability`, `#authentication`, `#Keycloak`, `#open source`, `#identity management`

---

<a id="item-tech-news-10"></a>
### [EU fines TikTok €1.91B under DSA over addictive design](https://digital-strategy.ec.europa.eu/en/news/commission-fines-tiktok-eur191-billion-breaching-digital-services-act?hl=zh-CN) ⭐️ 7.0/10

The European Commission fined TikTok €1.91 billion on December 17 under the Digital Services Act, its largest DSA penalty to date, over addictive design and inadequate safeguards for minors. The Commission found that infinite scrolling, autoplay, and personalized recommendations posed serious risks to users&\#x27; physical and mental health, particularly minors, and that TikTok&\#x27;s mitigation measures were insufficient. It required TikTok to submit a remediation plan by the end of May 2027, including disabling addictive features and adding rest reminders; TikTok disputes the decision as politically motivated rather than evidence-based and says it will appeal to EU courts.

telegram · zaihuapd · Dec 17, 14:32

**「DSA risk-management rules behind the fine」** Under the Digital Services Act, very large online platforms must assess systemic risks to users — including risks to minors&\#x27; physical and mental well-being — under Article 34, and take measures to mitigate them under Article 35. The Commission&\#x27;s press release said TikTok was fined for neglecting the harmful impact of its addictive design, with €317 million attributed to the Article 34 breach and €1.59 billion to the Article 35 breach.

**「Compliance deadline」** TikTok must submit a remediation plan by the end of May 2027 that includes disabling addictive features and adding break reminders, even as it says it will challenge the decision in EU courts.

<details><summary>References</summary>
<ul>
<li><a href="https://digital-strategy.ec.europa.eu/en/news/commission-fines-tiktok-eur191-billion-breaching-digital-services-act">Commission fines TikTok € 1 . 91 billion for breaching the Digital ...</a></li>
<li><a href="https://www.euronews.com/2026/12/17/eu-fines-tiktok-191-billion-and-orders-overhaul-of-addictive-features">EU fines TikTok € 1 . 91 billion and orders overhaul of addictive features</a></li>
<li><a href="https://thenextweb.com/news/eu-tiktok-dsa-fine-addictive-design">EU fines TikTok €1.91B for addictive design and orders app changes</a></li>

</ul>
</details>

**Tags**: `#EU DSA`, `#TikTok`, `#platform regulation`, `#recommendation algorithms`, `#tech policy`

---

<a id="item-tech-news-11"></a>
### [AMD discloses Radeon vBIOS flaws; RX 5000 and RX 6000 get no fix](https://news.qq.com/rain/a/20261216A07S9B00) ⭐️ 7.0/10

AMD published two security advisories on December 8, 2026, disclosing vulnerabilities in Radeon vBIOS and related firmware. The company says hardware limitations prevent firmware updates for RX 5000 and RX 6000 GPUs, so no fix is planned. The most severe issue, CVE-2023-20502, has a CVSS 4.0 score of 8.5; RX 7000 GPUs already have fixed firmware, RX 9000 GPUs are unaffected, and the vulnerabilities mainly require local access.

telegram · zaihuapd · Dec 17, 15:02

**「Background」** vBIOS is firmware on a graphics card used to initialize the GPU during boot, which is why AMD&\#x27;s disclosure separates cards that can receive a firmware update from those that cannot. Coverage of the advisory reports that the most severe issue, CVE-2023-20502, concerns the video boot loader and, according to AMD, could allow a privileged attacker to perform out-of-bounds memory reads or writes, potentially causing loss of confidentiality or integrity.

**「Impact」** Owners of RX 5000 and RX 6000 cards cannot eliminate these flaws through a vBIOS update and should account for the residual risk, particularly where local access to a system is possible. RX 7000 owners can apply the updated firmware, while RX 9000 owners are not affected.

<details><summary>References</summary>
<ul>
<li><a href="https://www.guru3d.com/story/amd-radeon-vbios-security-flaws-leave-rx-5000-and-rx-6000-owners-without-fixes/">AMD Radeon vBIOS Security Flaws Leave RX 5000 and RX 6000 ...</a></li>
<li><a href="https://www.pcgamer.com/hardware/graphics-cards/generations-of-amd-radeon-gpus-have-a-potentially-nasty-vbios-vulnerability-but-only-a-handful-of-cards-will-actually-get-a-fix-for-it/">Generations of AMD Radeon GPUs have a potentially nasty vBIOS ...</a></li>

</ul>
</details>

**Tags**: `#AMD`, `#Radeon`, `#vBIOS vulnerability`, `#GPU security`, `#CVE-2023-20502`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Nostalgia for the Old Internet Is Really Nostalgia for Youth](https://seangoedecke.com/the-internet-didnt-get-worse-you-just-got-old/) ⭐️ 4.0/10

rss · Sean Goedecke · Dec 18, 00:00

**「Background」** A new wave of nostalgia for the pre-2005 internet, prompted by Randall Munroe&\#x27;s xkcd comic Internet Friends, has people mourning forums, IRC, and the ease of making online friends.

**「Solution」** Sean Goedecke, who grew up on 2000s text-only forums and dialup, argues those memories mostly reflect being a teenager rather than a better internet. The giddy novelty, free time for hundred-page threads, and obsession with inside jokes as proof of authenticity were traits of youth; the same experiences now happen on Reddit, YouTube, Discord, and Twitch. He warns nostalgia whitewashes real problems: misogyny, the &quot;there are no girls on the internet&quot; refrain, contempt culture, and gatekeeping that excluded anyone on the wrong side. The old internet still exists in places like 4chan, running since 2003, but he says most people avoid it because of regressive culture and worse discussion; they moved to better-moderated spaces for a reason. He also rejects the claim that niche, non-algorithmic communities are harder to find, pointing to Discord, small subreddits, and Bluesky, and notes his own reduced participation reflects changed interests, not higher barriers.

**「Takeaway」** What people miss is not the old internet but the experience of encountering friends, ideas, and subcultures for the first time; recovering it requires cultivating wonder, not building a PGP-signed, cryptographically trusted social platform.

**Tags**: `#internet-history`, `#online-communities`, `#digital-culture`, `#nostalgia`, `#moderation`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China fines Kuaishou 417 million yuan over vetting of food-delivery merchants](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=3951529932942218615) ⭐️ 8.0/10

China&\#x27;s State Administration for Market Regulation fined and confiscated a total of 417 million yuan from Kuaishou and ordered it to suspend signing up new online food-delivery merchants for three months, saying the platform failed to verify the qualifications of 3,740 restaurant vendors. The regulator also fined the platform&\#x27;s legal representative and food-safety director a combined 3.27 million yuan, and said all the stores involved have been taken down.

telegram · zaihuapd · Dec 17, 10:30

**「Background」** &quot;Ghost takeaways&quot; generally refer to online food outlets that lack valid operating qualifications or use borrowed or forged licenses; according to media reports, after receiving a related report in August 2025, China&\#x27;s market regulator set up a task force and investigated multiple platforms, including Pinduoduo, Meituan, JD, Ele.me and Douyin.

**「Impact」** The three-month freeze holds back Kuaishou&\#x27;s food-delivery expansion, while the regulator said it will deepen a nationwide campaign against so-called &quot;ghost&quot; food outlets — online listings not backed by properly licensed restaurants — signalling more scrutiny for other delivery platforms.

<details><summary>References</summary>
<ul>
<li><a href="https://m.21jingji.com/article/20260418/herald/2e423590904b561b18afbe5cfcfd6713.html">天天315｜一个蛋糕为何引出7大 平 台 35.97亿元 罚 单 - 21财经</a></li>

</ul>
</details>

**Tags**: `#regulatory enforcement`, `#Kuaishou`, `#food delivery`, `#food safety`, `#platform regulation`

---

<a id="item-finance-news-2"></a>
### [US Senate passes bill to ban Chinese-made cars until 2042, China&\#x27;s Foreign Ministry responds](https://m.thepaper.cn/newsDetail_forward_34721527?hl=zh-CN) ⭐️ 7.0/10

The US Senate unanimously passed an amended version of the 2026 Connected Vehicle Security Act on Dec. 16, which would bar vehicles from Chinese, Russian, Iranian and North Korean automakers from US import, sale or manufacture until at least 2042, while setting phased limits on connected-vehicle communications hardware and software. Chinese Foreign Ministry spokesperson Guo Jiakun responded on Dec. 17 by urging Washington to stop politicizing and weaponizing trade and pledging to safeguard Chinese firms&\#x27; rights; the bill must still be re-approved by the House and signed by the president before becoming law.

telegram · zaihuapd · Dec 17, 07:50

**「背景」** 该法案源自众议院此前通过的版本，参议院于12月16日晚间以一致同意程序通过了修正文本，因此需退回众议院重新表决，之后还要经总统签署才能成为法律。

**「Impact」** If the bill becomes law, the ownership thresholds mean the restriction would not stop at finished cars: Chinese-invested suppliers of connected-vehicle hardware and software — capped at 25% before 2029 and 20% from 2030 — would also be exposed, though the measure still requires a House re-vote and presidential signature.

<details><summary>References</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20261217A0A87A00">美参议院通过《2026年联网汽车安全法案》，禁止关联中国等联网车辆入...</a></li>
<li><a href="https://www.usatoday.com/story/cars/news/2026/12/09/house-chinese-car-ban-bill-passes/93165425007/">Congress passes Chinese car ban bill through 2042. What&#x27;s next?</a></li>

</ul>
</details>

**Tags**: `#trade policy`, `#China-US relations`, `#automotive industry`, `#connected vehicles`, `#regulation`

---

<a id="item-finance-news-3"></a>
### [Global Carbon Project forecasts China&\#x27;s fossil CO2 emissions to fall 0.9% in 2026](https://www.reuters.com/sustainability/cop/chinas-carbon-emissions-set-first-fall-decade-early-peak-looks-likelier-2026-12-17/) ⭐️ 7.0/10

The Global Carbon Project forecasts China&\#x27;s fossil CO2 emissions will fall 0.9% in 2026 to 12.3 billion tonnes, which would be the country&\#x27;s first annual decline since 2016. The estimate, cited by Reuters, shows coal emissions still expected to edge up 0.3% while oil, cement and gas emissions fall 4.6%, 6.2% and 0.9% respectively, with the Centre for Research on Energy and Clean Air \(CREA\) also expecting a declining trend unless coal use surges late in the year.

telegram · zaihuapd · Dec 17, 08:26

**「Background」** China&\#x27;s carbon emissions had grown modestly for two consecutive years before 2026, according to the Global Carbon Budget, the annual research project whose 2026 edition forecasts the decline. That same project expects global fossil CO2 emissions to fall 0.4% in 2026, helped by the expansion of solar and wind power.

**「What it means」** The projected 4.6% fall in oil-related emissions implies less transport fuel burned in China, easing its demand for imported crude, and the IEA estimates China&\#x27;s emissions already fell around 0.5% in 2026 as power-generation and industrial-process emissions declined.

<details><summary>References</summary>
<ul>
<li><a href="https://www.sciencedaily.com/releases/2026/12/261208005303.htm">Global fossil fuel emissions are finally falling , but... | ScienceDaily</a></li>
<li><a href="https://globalcarbonbudget.org/">Global Carbon Budget | Home</a></li>
<li><a href="https://www.iea.org/reports/global-energy-review-2026/co2-emissions">CO2 emissions - Global Energy Review 2026 - IEA</a></li>

</ul>
</details>

**Tags**: `#China emissions`, `#carbon forecasting`, `#energy transition`, `#coal`, `#renewables and EVs`

---