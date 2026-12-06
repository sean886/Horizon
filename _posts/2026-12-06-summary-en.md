---
layout: default
title: "Horizon Summary: 2026-12-06 (EN)"
date: 2026-12-06
lang: en
---

> From 33 items, 13 important content pieces were selected

---

**Technology News**
1. [OpenAI and Anthropic report separate cryptography weaknesses, urge post-quantum migration](#item-tech-news-1) ⭐️ 8.0/10
2. [Hacker News debates whether P-256 is effectively broken](#item-tech-news-2) ⭐️ 8.0/10
3. [Google Releases First Android 18 Beta, Plans Biweekly Updates](#item-tech-news-3) ⭐️ 8.0/10
4. [TSMC Breaks Ground on Fifth Arizona Fab as Investment Figure Disputed](#item-tech-news-4) ⭐️ 8.0/10
5. [Intel Confirms Hyper-Threading Errata on 12th–14th Gen and Core Ultra CPUs](#item-tech-news-5) ⭐️ 8.0/10
6. [OpenSSH commit switches default generated key type to ECDSA P-384](#item-tech-news-6) ⭐️ 7.0/10
7. [DKIM&\#x27;s Unlucky Timing and the Long Tail of CVE-2008-0166](#item-tech-news-7) ⭐️ 7.0/10
8. [ESLint Maintainers Explain Why the Linter Has Not Been Rewritten in Rust](#item-tech-news-8) ⭐️ 7.0/10
9. [A &\#x27;Bitter Lesson&\#x27; Take on Agent Memory Design](#item-tech-news-9) ⭐️ 7.0/10
10. [Musk Acknowledges HW3 Chip Defect Affecting About 4 Million Teslas](#item-tech-news-10) ⭐️ 7.0/10
11. [NIST to Accelerate Retirement of Quantum-Vulnerable Encryption Standards](#item-tech-news-11) ⭐️ 7.0/10

**Financial News**
1. [Trump signs BAAJA permitting reform into law](#item-finance-news-1) ⭐️ 9.0/10
2. [黄仁勋：特朗普最初要求英伟达在华芯片销售分成50%，最终定为25%](#item-finance-news-2) ⭐️ 9.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenAI and Anthropic report separate cryptography weaknesses, urge post-quantum migration](https://www.anthropic.com/news/joint-statement-cryptography) ⭐️ 8.0/10

OpenAI and Anthropic said researchers at the two labs separately found weaknesses in some of the cryptography that protects the internet while testing unreleased models. In a joint statement, they said the flaws are in the underlying mathematics, have always existed, are not an immediate threat to the public, and do not affect NIST&\#x27;s post-quantum standards. They urged faster migration to post-quantum cryptography and said the findings are unrelated to Anthropic&\#x27;s recent lattice cryptography papers. The statement did not name the affected algorithms or provide technical details.

hackernews · aghuang · Dec 5, 17:22 · [Discussion](https://news.ycombinator.com/item?id=50775641)

**「The government push the labs are backing」** The statement explicitly endorses a government call issued days earlier: the White House, ONCD, NSA and CISA published a joint statement on December 2, 2026 on &quot;recent advances in cryptographic and cybersecurity capabilities.&quot; CISA&\#x27;s accompanying page links that push to Executive Order 14412, signed in June, which directed an accelerated move to a post-quantum readiness posture. The migration is the recommended response because NIST&\#x27;s post-quantum standards rest on different underlying mathematics from RSA and elliptic-curve schemes, so weaknesses in those older systems would not automatically carry over.

**「Impact」** For organizations, the statement&\#x27;s concrete guidance is to accelerate migration to NIST post-quantum standards, which it says rely on different mathematics and do not share the reported weaknesses; without named algorithms, operators cannot yet assess which current systems may be exposed.

**「Community discussion」** Commenters focused on an unconfirmed hypothesis, relayed through a linked blog post and cryptographer citations, that a new algorithm reduces N-bit elliptic-curve security from N/2 bits to N/3 bits while leaving RSA unchanged. Several argued that withholding methods and discovery timelines is hard to justify because defenders need details for risk management, while another commenter cited djb&\#x27;s point that some elliptic-curve breaks can be certified without revealing the attack.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities">Joint Statement on Recent Advances in Cryptographic and ...</a></li>
<li><a href="https://www.whitehouse.gov/briefings-statements/2026/12/joint-statement-on-recent-advances-in-cryptographic-and-cybersecurity-capabilities/">Joint Statement on Recent Advances in Cryptographic and ...</a></li>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/">Joint Statement from ONCD, NSA, and CISA on Recent Advances ...</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#security`, `#AI labs`, `#responsible disclosure`, `#elliptic-curve cryptography`

---

<a id="item-tech-news-2"></a>
### [Hacker News debates whether P-256 is effectively broken](https://www.int08h.com/post/how-cooked-are-your-keys/) ⭐️ 8.0/10

The supplied material reports no confirmed break of P-256; it captures a Hacker News discussion around the post “Yes, P-256 is probably cooked” that examines whether the elliptic-curve standard is effectively broken and treats the weakness as probable but still uncertain. The post’s technical evidence is not included in the supplied item, so the claim cannot be independently assessed from the available text. Commenters debate whether the issue is an Elliptic Curve-specific “little-b” break, whether P-384 and RSA-2048 remain safe, and what it would mean for data protected today.

hackernews · int08h · Dec 5, 17:37 · [Discussion](https://news.ycombinator.com/item?id=50775795)

**「Background」** P-256 is one of the NIST-standard elliptic curves, defined by an equation of the form y^2 = x^3 + ax + b over a finite field; most elliptic curves used in cryptography, including P-256, follow that construction \[tool-2-1\]. The alarm in this post follows a run of late-2026 developments: subexponential elliptic-curve preprints appeared in the autumn, US agencies issued a December 2 statement, and the eMudhra case was added to the incident-response discussion \[tool-2-3\]. The post itself traces the immediate uproar to a November 30 report that OpenAI told researchers to steer clear of cryptography-breaking math, followed by public comments from Matthew Prince and Bruce Schneier in early December \[tool-2-2\].

**「Impact」** If the claimed weakening is confirmed, secrets sent over HTTPS today could become readable later, so the concrete action raised is to identify P-256 dependencies and plan migration rather than assume captured ciphertext stays safe.

**「Community discussion」** Commenters disagreed about scope: one described a probable Elliptic Curve-specific “little-b” break that would leave P-384 and RSA-2048 comparatively safer, while another speculated that a theoretical attack might need further optimization to become practical. Others focused on retrospective decryption of captured data and on hardware purchases made before the claim is validated.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bitsight.com/blog/is-nist-p-256-elliptic-curve-broken">Is NIST P-256 Broken? Security Risks and What Comes Next ...</a></li>
<li><a href="https://www.int08h.com/post/how-cooked-are-your-keys/">Yes, P-256 is probably cooked - int08h</a></li>
<li><a href="https://postquantum.com/post-quantum/p256-break-incident-response/">Cryptographic Incident Response for a P-256 Break</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#P-256`, `#elliptic-curve cryptography`, `#security`, `#Hacker News`

---

<a id="item-tech-news-3"></a>
### [Google Releases First Android 18 Beta, Plans Biweekly Updates](https://developer.android.com/blog/posts/the-first-beta-of-android-18) ⭐️ 8.0/10

Google released the first beta of Android 18, introducing per-process memory soft caps for background services, extending lock-free message queues to all apps, and adding a camera entry to the photo picker. The company plans to ship beta updates roughly every two weeks, with platform stability targeted for February 2027, when the SDK and NDK interfaces will be finalized. A stable release is planned for the second quarter of 2027. These are beta-stage changes, so the APIs and behavior may still shift before finalization.

telegram · zaihuapd · Dec 5, 04:32

**「Android beta cycle」** Android&\#x27;s beta phase follows developer previews and is when platform behavior and APIs are still subject to change, giving app developers a wider testing window before the final release. Google&\#x27;s “platform stability” milestone is when the SDK and NDK interfaces are finalized, so developers can complete compatibility work against stable APIs even though the finished OS arrives later.

**「Impact for Developers」** Developers with background services should test memory behavior against the new per-process soft caps, since those services now operate under limits that did not previously apply. The February 2027 platform-stability date is the point at which SDK and NDK interfaces are locked, so any API-dependent work needs to be validated before then.

**Tags**: `#Android 18`, `#mobile development`, `#beta releases`, `#platform APIs`, `#memory management`

---

<a id="item-tech-news-4"></a>
### [TSMC Breaks Ground on Fifth Arizona Fab as Investment Figure Disputed](https://apnews.com/article/trump-tsmc-arizona-jensen-huang-nvidia-66ca03be56e2b6c5606e1bb82b4d3b06) ⭐️ 8.0/10

TSMC broke ground on its fifth Arizona fab on Dec. 4, a facility on its 900-acre Phoenix south campus that the company plans to equip for 1.4nm-class production. At the ceremony, President Trump twice described TSMC&\#x27;s total U.S. investment as $365 billion; TSMC afterward said the figure remains $265 billion. The planned fab is intended to expand high-end chip capacity in the United States.

telegram · zaihuapd · Dec 5, 07:53

**「Background」** The ceremony marks the start of construction, not production; the source gives no production date or capacity for Fab 5. The 1.4nm-class designation refers to a leading-edge logic process generation, and the fab is planned for TSMC&\#x27;s multi-fab Phoenix campus.

**「Impact」** For U.S. chip customers and policymakers, the practical effect depends on when Fab 5 is built and begins production; the source provides no timeline or volume, so the groundbreaking alone does not increase available 1.4nm-class supply.

**Tags**: `#TSMC`, `#semiconductor manufacturing`, `#advanced process nodes`, `#Arizona`, `#US chip policy`

---

<a id="item-tech-news-5"></a>
### [Intel Confirms Hyper-Threading Errata on 12th–14th Gen and Core Ultra CPUs](https://www.notebookcheck.net/Intel-finds-Hyper-Threading-bug-affecting-multiple-Core-CPU-generations-but-has-no-fix-for-it.1468434.0.html) ⭐️ 8.0/10

Intel has confirmed in its processor specification-update errata documentation that a hyper-threading hardware defect affects 12th-generation Core, 13th- and 14th-generation Core, first-generation Core Ultra, and some Core Ultra 200U-series processors, catalogued as ADL095, RPL081 and MTL085. When hyper-threading is enabled, under specific microarchitectural conditions one logical thread on a physical core can delay the other logical thread&\#x27;s instruction execution. Intel has not disclosed which instructions trigger the behavior or how much performance is lost, and the errata are marked as having no fix, with only the possibility that motherboard firmware could provide some mitigation.

telegram · zaihuapd · Dec 5, 11:23

**「Background」** Hyper-Threading lets one physical core present two logical threads to the operating system while sharing execution resources; an erratum is Intel&\#x27;s documented record of a silicon-level deviation from specified behavior. Intel published the finding in its November 2026 specification update under separate identifiers for Alder Lake \(ADL095\), Raptor Lake and Raptor Lake Refresh \(RPL081\), and Meteor Lake \(MTL085\), with the practical effect on system behavior described as still unclear.

**「Practical impact」** Systems using the affected Core processors with Hyper-Threading enabled may experience unexpected system-software behavior because one logical thread can delay the other&\#x27;s instructions; Intel has marked the erratum as having no fix, leaving firmware mitigation or disabling Hyper-Threading as the available defensive options. The practical severity remains unclear because Intel has not disclosed the triggering instructions or the size of any performance loss.

<details><summary>References</summary>
<ul>
<li><a href="https://finance.biggo.com/news/2a41d32f-3a92-44ec-b035-f08650020053">Intel Flags Hyper-Threading Flaw Across Four CPU Generations ...</a></li>
<li><a href="https://www.technobezz.com/news/intel-hyper-threading-bug-core-generations">Intel Hyper-Threading Bug Affects Multiple Core Generations ...</a></li>
<li><a href="https://www.technobezz.com/news/intel-hyper-threading-bug-core-generations">Intel Hyper-Threading Bug Affects Multiple Core Generations ...</a></li>
<li><a href="https://finance.biggo.com/news/2a41d32f-3a92-44ec-b035-f08650020053">Intel Flags Hyper-Threading Flaw Across Four CPU Generations ...</a></li>
<li><a href="https://mezha.net/eng/news/mezha-f949932b5c3ca4a7ff897776_intel_documents_hyper-threading/">Intel documents Hyper-Threading bug across multiple Core CPU ...</a></li>

</ul>
</details>

**Tags**: `#Intel`, `#CPU勘误`, `#超线程`, `#硬件缺陷`, `#酷睿Ultra`

---

<a id="item-tech-news-6"></a>
### [OpenSSH commit switches default generated key type to ECDSA P-384](https://github.com/openssh/openssh-portable/commit/5b63da24d393ec5f08ec4371e09b692fc86587a8) ⭐️ 7.0/10

A commit in the OpenSSH portable repository switches the default generated key type to ECDSA NIST P-384. The supplied material gives no release version, date, or prior default, and it does not establish that the change has shipped in a tagged release. Existing keys are not described as being altered; the effect is on keys generated after the change is adopted.

hackernews · throw0101d · Dec 5, 12:51 · [Discussion](https://news.ycombinator.com/item?id=50772977)

**「Background」** OpenSSH&\#x27;s \`ssh-keygen\` previously created Ed25519 keys when no key type was specified. The December 3, 2026 commit changes only that default in \`ssh-keygen.c\`, while also raising the default ECDSA key size from 256 to 384 bits; explicitly requesting Ed25519 with \`-t ed25519\` remains supported.

**「Impact」** Administrators generating new OpenSSH keys will need to confirm that older servers and clients accept ECDSA P-384 keys before relying on the new default. Commenter Bender recommends backing up existing keys, appending the new public key to authorized\_keys, and keeping the old entry until every target system accepts the new key.

**「Community discussion」** Commenter cyphar questioned why Curve448 is not used instead, arguing that it has a larger security margin than P-384 \(224 bits versus 192 bits\) and fewer implementation risks, while acknowledging poor support. Commenter throw0101d pointed to a following commit that adds composite ML-DSA-87/ECDSA P-384 support.

<details><summary>References</summary>
<ul>
<li><a href="https://techaiwire.com/articles/openssh-ssh-keygen-default-ecdsa-p384-ed25519/">OpenSSH ssh-keygen default key: Ed25519 to ECDSA P-384</a></li>
<li><a href="https://www.inyourgeek.com/en/articles/2026-12-05-openssh-ssh-keygen-troque-ed25519-contre-ecdsa-384-bits">OpenSSH: ssh-keygen swaps Ed25519 for 384-bit ECDSA as its ...</a></li>
<li><a href="https://www.pk-sharma.com/briefing/openssh-switches-default-ssh-keygen-key-type-to-ecdsa-p384">OpenSSH commit switches the default ssh-keygen key to ECDSA P ...</a></li>

</ul>
</details>

**Tags**: `#OpenSSH`, `#cryptography`, `#ECDSA P-384`, `#security defaults`, `#post-quantum cryptography`

---

<a id="item-tech-news-7"></a>
### [DKIM&\#x27;s Unlucky Timing and the Long Tail of CVE-2008-0166](https://dreamstation.systems/personal/dkimdebian.html) ⭐️ 7.0/10

A retrospective post argues that DKIM&\#x27;s introduction was badly timed relative to CVE-2008-0166: the Debian OpenSSL bug was introduced in 2006 and fixed in 2008, while DKIM was published as RFC 4871 in 2007, so keys generated during the vulnerable period could remain in use long after the fix. The post examines how those weak historical keys stayed relevant to DKIM deployments. In the comments, badkeys author Hanno Böck says his scans still find a significant number of affected hosts even after his 2024 disclosures.

hackernews · robinpie · Dec 5, 19:12 · [Discussion](https://news.ycombinator.com/item?id=50776787)

**「The Debian OpenSSL flaw」** CVE-2008-0166 was a vulnerability in Debian&\#x27;s and Ubuntu&\#x27;s OpenSSL package: a patch broke the random number generator, effectively leaving the process ID as the only source of randomness, so generated private keys were predictable.

**「Compromised DKIM keys permit forgery」** Domains still publishing a DKIM key generated by the vulnerable Debian OpenSSL package should treat that signing key as compromised: because the corresponding private keys can be derived, an attacker can forge valid DKIM signatures for the domain. A badkeys scan reported in September 2026 found 1,302 such keys among nearly 10 million DKIM keys, so affected operators need to identify and replace them and publish new DNS records rather than continue using the old selector.

**「Community discussion」** Hanno Böck, author of badkeys, confirms in the comments that affected hosts remain common even after his 2024 disclosures. Another commenter describes choosing 1024-bit DKIM keys in 2019 because some DNS providers could not handle TXT records over 255 characters, only moving to 2048-bit keys this year; a separate suggestion is to change the DKIM specification so verifiers ignore known-bad keys.

<details><summary>References</summary>
<ul>
<li><a href="https://badkeys.info/docs/debian.html">Debian OpenSSL bug (CVE-2008-0166) - badkeys</a></li>
<li><a href="https://github.com/badkeys/debianopenssl">GitHub - badkeys/debianopenssl: Private keys vulnerable to ...</a></li>
<li><a href="https://pankeit.com/en/blog/2026-09-15/debian-bug-still-signs-email">A 2008 Debian Bug Still Signs Corporate Email | Panke</a></li>
<li><a href="https://badkeys.info/docs/debian.html">Debian OpenSSL bug (CVE-2008-0166) - badkeys</a></li>

</ul>
</details>

**Tags**: `#DKIM`, `#email security`, `#CVE-2008-0166`, `#Debian OpenSSL`, `#cryptographic keys`

---

<a id="item-tech-news-8"></a>
### [ESLint Maintainers Explain Why the Linter Has Not Been Rewritten in Rust](https://github.com/eslint/eslint/discussions/21626) ⭐️ 7.0/10

An ESLint maintainer opened a GitHub discussion \(eslint/eslint\#21626\) addressing why ESLint has not been rewritten in Rust, noting that the question has come up repeatedly over the past couple of years. The thread lays out the maintainers&\#x27; reasoning rather than announcing any port; no timeline, sponsorship, or committed plan for a Rust core is described in the available material. Hacker News readers responded with a mix of performance complaints about ESLint on large codebases and pointers to existing Rust tooling, notably Oxlint, a linter built on the Rust-based Oxc compiler stack.

hackernews · ksec · Dec 5, 13:19 · [Discussion](https://news.ycombinator.com/item?id=50773224)

**「Background」** ESLint is a widely used JavaScript linter, and the recurring “rewrite it in Rust” question is usually a proxy for asking why it cannot be faster, since Rust is often equated with fast executables. The discussion also confronts a definitional issue: a Rust rewrite might no longer be ESLint, which raises the option of starting a separate project instead of retrofitting the existing codebase.

**「Impact」** Teams whose lint runs are a bottleneck in CI or on large repositories should not expect a native-speed ESLint core in the near term based on this discussion; a commenter points to Oxlint, a separate Rust linter on the Oxc stack, as the alternative to evaluate, which would mean adopting a different tool rather than upgrading ESLint.

**「Community Discussion」** JoshTriplett, speaking as a member of the Rust project, asked users not to pester maintainers of projects they use about rewriting in Rust unless they are colleagues or are paying for an appropriate level of support. Other commenters pushed back on the &quot;fast enough&quot; defense, arguing a faster program is a better one and that choosing not to optimize is still a choice, while dabinat argued that building developer tools and servers in JavaScript was a mistake because its inefficiency becomes visible when linting runs across many users or on every pull request.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/eslint/eslint/discussions/21626">Why not rewrite ESLint in Rust ? · eslint eslint · Discussion # 21626</a></li>
<li><a href="https://news.ycombinator.com/item?id=50773224">Why not rewrite ESLint in Rust ? | Hacker News</a></li>

</ul>
</details>

**Tags**: `#ESLint`, `#Rust`, `#JavaScript tooling`, `#open source`, `#performance`

---

<a id="item-tech-news-9"></a>
### [A &\#x27;Bitter Lesson&\#x27; Take on Agent Memory Design](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory) ⭐️ 7.0/10

A blog post examines lessons for agent-memory design in LLM systems, prompting discussion about naive memory systems, scoping, temporality, and curation. The supplied material frames it as practitioner-oriented technical commentary rather than a product announcement, benchmark, or independently measured result. No specific implementation, version, or performance numbers are provided.

hackernews · tosh · Dec 6, 00:06 · [Discussion](https://news.ycombinator.com/item?id=50779419)

**「What the &quot;bitter lesson&quot; framing refers to」** The title invokes Rich Sutton&\#x27;s &quot;Bitter Lesson,&quot; the argument that general methods which scale with compute tend to beat hand-engineered, domain-specific approaches. Hatchery&\#x27;s Arjun Kumar applies that framing to agent memory: according to third-party summaries of the post, an agent running full-text search and SQL over its own immutable event log matched or outperformed specialized memory systems on major memory benchmarks and improved with model capability, while &quot;dreaming&quot;-style wiki memory mainly helped weaker models.

**「Community Discussion」** Commenters argue that naive memory systems fail because people rarely specify scope or temporality, causing agents to generalize claims incorrectly and later treat valid requests as conflicts; peterbell\_nyc calls for claim classification, an ontology, and human-in-the-loop review of proposed facts. glub reports that after roughly a week of using Claude Code&\#x27;s memory, they settled on a hand-rolled system with dated, slug-named directories kept off the agent&\#x27;s hot path for specs, research, and ideas.

<details><summary>References</summary>
<ul>
<li><a href="https://tldr.tech/story/52fed152-1e68-4635-b510-4d637b9408b9">Hatchery argues SQL event-log agent memory beats learned ...</a></li>
<li><a href="https://rdltr.app/@eddie/76250-the-bitter-lesson-for-agent-memory-hatchery">The bitter lesson for agent memory - Hatchery · RDLTR</a></li>
<li><a href="https://listedarticles.com/articles/the-bitter-lesson-for-agent-memory">The bitter lesson for agent memory - Listed Articles</a></li>

</ul>
</details>

**Tags**: `#agent memory`, `#LLM agents`, `#context engineering`, `#knowledge management`, `#AI architecture`

---

<a id="item-tech-news-10"></a>
### [Musk Acknowledges HW3 Chip Defect Affecting About 4 Million Teslas](https://electrek.co/2026/12/04/musk-admits-tesla-hw3-chip-defect-millions/?utm_source=chatgpt.com) ⭐️ 7.0/10

At Tesla&\#x27;s annual shareholder meeting, Elon Musk acknowledged a hardware defect in the HW3 self-driving chip fitted to roughly 4 million vehicles, according to a report from Electrek relayed on Telegram. Musk attributed the problem to a third-party design issue in the chip&\#x27;s network controller, saying effective memory bandwidth is only about one-eighth that of AI4 — below the roughly one-third the company had originally planned. The admission is notable because Tesla had marketed HW3-equipped cars as having the hardware needed for full self-driving, and Musk had previously said HW3 cannot support unsupervised FSD. Musk also said HW3 owners who already purchased FSD can transfer it to a new HW4 vehicle and receive a purchase discount, but the report says no detailed terms have been published.

telegram · zaihuapd · Dec 5, 09:48

**「Background」** HW3 is Tesla&\#x27;s earlier Full Self-Driving computer, which Tesla sold as hardware capable of supporting FSD; AI4 is the newer FSD computer used as the comparison point. At Tesla&\#x27;s 2026 annual shareholder meeting, Musk said a third-party IP bug left HW3 with about one-eighth of AI4&\#x27;s memory bandwidth, rather than the roughly one-third originally planned, helping explain why Tesla has said HW3 cannot support unsupervised FSD.

**「Impact」** Owners of roughly 4 million HW3 cars face a hardware ceiling on FSD that Tesla&\#x27;s original sales pitch did not anticipate, and the announced remedy is a transfer-and-discount path toward a new HW4 vehicle rather than a published retrofit or upgrade program. Because the eligibility rules, discount size, and time window for the FSD transfer have not been disclosed, affected owners cannot yet assess the cost of staying on HW3 versus buying a new car, and anyone still considering an FSD purchase on an HW3 vehicle has no stated terms to plan around.

<details><summary>References</summary>
<ul>
<li><a href="https://www.notateslaapp.com/news/5139/musk-reveals-hw3-bug-that-crippled-performance-whats-next-for-hw3-fsd-owners">Musk Reveals HW3 Bug That Crippled ... - Not a Tesla App</a></li>
<li><a href="https://electrek.co/2026/12/04/musk-admits-tesla-hw3-chip-defect-millions/">Musk admits millions of Tesla HW3 cars shipped with a ...</a></li>

</ul>
</details>

**Tags**: `#Tesla HW3`, `#autonomous driving`, `#hardware defect`, `#FSD`, `#AI hardware`

---

<a id="item-tech-news-11"></a>
### [NIST to Accelerate Retirement of Quantum-Vulnerable Encryption Standards](https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security) ⭐️ 7.0/10

NIST said it will soon publish a revised timetable to accelerate the retirement of current encryption standards vulnerable to quantum attacks, but it did not announce when that timetable will be released. The agency said it remains confident in its post-quantum cryptography standards after reviewing research findings reported by Anthropic. NIST urged organizations to speed their migration to post-quantum cryptography, prioritizing high-risk and critical applications and systems.

telegram · zaihuapd · Dec 5, 14:16

**「Background」** NIST had already published three post-quantum cryptography standards that it said were ready to implement, while urging organizations to migrate before quantum computers put existing encryption at risk. Its December 3, 2026 statement cited recent reports from Anthropic and the NSA as reinforcing the need to use the latest cryptography.

**「Impact」** Organizations using the affected standards should begin treating high-risk and critical systems as the first migration priority, but they cannot set concrete deadlines until NIST publishes the revised schedule.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security">NIST Statement on Implications of Recent Research on ...</a></li>
<li><a href="https://www.nist.gov/pqc">Post-quantum cryptography | NIST</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#NIST`, `#encryption standards`, `#migration`, `#cybersecurity`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Trump signs BAAJA permitting reform into law](https://www.cnbc.com/2026/12/05/baaja-permitting-law-energy-data-centers.html) ⭐️ 9.0/10

President Donald Trump signed the Bipartisan American Affordability and Jobs Act \(BAAJA\), the broadest overhaul of federal permitting rules in decades, which limits environmental review, restricts Washington&\#x27;s ability to revoke issued permits and shortens the window to sue over projects. The White House estimates the law will cut average household electricity bills by $178 to $251 a year, while Rhodium Group projects smaller savings of $50 to $78 a year by 2040.

rss · CNBC Finance · Dec 5, 16:58

**「Background」** The law follows years of stalled congressional efforts to overhaul federal permitting and passed the Senate 62-33 on Nov. 19 before clearing the House on Dec. 1, according to the Bipartisan Policy Center.

**「Who is affected」** Data-center operators will have to pay the full cost of the grid infrastructure built to serve them, shifting that expense away from other electricity customers, while household bill savings are projected to be modest — Rhodium Group estimates $50 to $78 a year by 2040, versus the White House&\#x27;s $178 to $251 claim.

<details><summary>References</summary>
<ul>
<li><a href="https://bipartisanpolicy.org/explainer/explaining-the-senate-permitting-bill-the-bipartisan-american-affordability-and-jobs-act/">Explaining the Senate Permitting Bill, the Bipartisan American ...</a></li>
<li><a href="https://www.heinrich.senate.gov/newsroom/press-releases/new-data-heinrichs-bipartisan-american-affordability-and-jobs-act-will-hold-data-centers-accountable-lower-electricity-bills-by-50-78-annually-save-54-billion-in-health-related-costs-and-lead-to-cleaner-air-and-healthier-communities">NEW DATA: Heinrich’s Bipartisan American... | Senator Martin ...</a></li>

</ul>
</details>

**Tags**: `#permitting reform`, `#US energy policy`, `#infrastructure`, `#electric grid`, `#critical minerals`

---

<a id="item-finance-news-2"></a>
### [黄仁勋：特朗普最初要求英伟达在华芯片销售分成50%，最终定为25%](https://www.theinformation.com/briefings/huang-says-trump-asked-50-nvidia-china-chip-sales) ⭐️ 9.0/10

英伟达CEO黄仁勋12月1日在美国国会闭门听证中称，特朗普最初要求从英伟达在华芯片销售中抽取50%分成，他还价15%，最终按特朗普提出的25%达成一致；该听证记录由中国众议院外交委员会和中国问题特别委员会于12月4日晚公布，共253页。

telegram · zaihuapd · Dec 5, 07:04

**「Background」** The figures come from a 253-page transcript of Huang&\#x27;s Dec. 1 closed-door testimony before two House committees, released Dec. 4; Huang also said no one in the Trump administration asked Nvidia for equity, after the U.S. government took a 10% stake in Intel.

**「Impact」** The 25% revenue share would directly reduce what Nvidia keeps from each China chip sale, affecting the company’s China revenue and the Chinese buyers purchasing those chips.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2025/12/08/trump-nvidia-h200-sales-china.html">Trump: Nvidia can sell H200 AI chips to China if U.S. gets 25 ...</a></li>
<li><a href="https://finance-monthly.com/nvidia-h200-china-export-fee/">Nvidia H200 China Exports Face 25% US Fee - finance-monthly.com</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#China chip sales`, `#US export policy`, `#semiconductor industry`, `#Trump administration`

---