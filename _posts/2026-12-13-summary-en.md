---
layout: default
title: "Horizon Summary: 2026-12-13 (EN)"
date: 2026-12-13
lang: en
---

> From 25 items, 5 important content pieces were selected

---

**Technology News**
1. [Researcher reports WPA2/WPA3 bypass in MediaTek Wi-Fi drivers](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenAI posts abc conjecture preprint with claimed Lean formalization](#item-tech-news-2) ⭐️ 7.0/10
3. [Home Assistant releases critical security update for 2026.12.2](#item-tech-news-3) ⭐️ 7.0/10
4. [Mozilla: SECOM issued 1.01 million certificates with predictable serial numbers](#item-tech-news-4) ⭐️ 7.0/10

**Technology Blog**
1. [Bugs Are Social Agreements, Not Just Code Defects](#item-tech-blog-1) ⭐️ 6.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Researcher reports WPA2/WPA3 bypass in MediaTek Wi-Fi drivers](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 8.0/10

Security researcher Mohammed al-Ramadany reported on December 12 that flaws in MediaTek&\#x27;s mt\_wifi access-point driver let him join WPA2 and WPA3 networks without a password on a GL.iNet GL-MT6000 router. He also claimed that attackers can recover WPA3 session keys or trigger a router reboot before authentication, and said every firmware he checked lacked fixes. The report does not provide a complete list of affected chipsets or a remediation timeline in the supplied material, and the findings have not been independently confirmed there.

hackernews · throwaway887228 · Dec 12, 17:42 · [Discussion](https://news.ycombinator.com/item?id=50867581)

**「Background」** The affected component is MediaTek&\#x27;s closed-source mt\_wifi AP driver, which is separate from the open-source mt76 driver used by some community firmware. The researcher&\#x27;s write-up says testing was done on a GL.iNet GL-MT6000 \(Flint 2\) running firmware that uses mt\_wifi, and discussion of the write-up notes that exposure depends on using the official mt\_wifi driver rather than mt76.

**「Who is exposed and what they can do」** For operators of MediaTek-based access points, the reported flaws leave no patch to apply: the researcher says every firmware build he checked, tested on a GL.iNet GL-MT6000, was still vulnerable. Until MediaTek or individual router vendors publish fixed firmware, admins on these devices cannot rely on the WPA2/WPA3 passphrase alone as an access control and should confirm fix status directly with their hardware vendor.

**「Community discussion」** Commenters compared the report with earlier router flaws, including a WPS bypass that worked even when WPS was disabled and a Broadcom Wi-Fi stack flaw that Broadcom declined to assign a CVE, according to the comments. One GL.iNet MT-6000 owner also reported finding SSH exposed on the internet by default with password authentication enabled, a separate configuration issue on the same router model.

<details><summary>References</summary>
<ul>
<li>Wifi auth bypass and other vulnerabilities in the Mediatek Wifi ...</li>
<li>MediaTek mt_wifi AP Driver: WPA2/WPA3 Authentication Bypass</li>
<li>Flint 2 (GL-MT6000) Wi-Fi 6 High-Performance Home Router</li>

</ul>
</details>

**Tags**: `#Wi-Fi security`, `#MediaTek`, `#WPA3`, `#vulnerability disclosure`, `#embedded networking`

---

<a id="item-tech-news-2"></a>
### [OpenAI posts abc conjecture preprint with claimed Lean formalization](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 7.0/10

A Hacker News post links to a PDF titled &\#x27;The abc conjecture&\#x27; in OpenAI&\#x27;s math repository, dated December 11, 2026. The item provides no paper text, so the preprint&\#x27;s claimed results, the extent of AI involvement, and whether the proofs are complete remain unverified. Commenters citing the repository describe a large Lean development—roughly 100,000 lines total, about 27,000 for abc and 70,000 for transcendence, excluding mathlib—and say the same batch covers the Extended Riemann Hypothesis and Schanuel&\#x27;s conjecture. Those figures and claims come from the discussion, not from supplied source material.

hackernews · asdfologist · Dec 12, 18:11 · [Discussion](https://news.ycombinator.com/item?id=50867875)

**「Background」** The abc conjecture is a long-standing number-theory claim about coprime integers satisfying a + b = c, roughly that the product of their distinct prime factors cannot be much smaller than c. The relevant development here is formal verification: search results report that an MIT mathematician&\#x27;s checks confirmed OpenAI&\#x27;s Lean code proves its stated theorems, and that OpenAI added 12 manuscripts claiming proofs of results including abc and Schanuel&\#x27;s conjecture.

**「Impact」** For Lean users, the reported ~100,000-line formalization would be a substantial artifact to compile and audit, and the commenters&\#x27; figures exclude mathlib, leaving the full dependency footprint unestablished. The item supplies no paper text, so readers cannot verify the claims from the supplied material.

**「Community discussion」** Commenters highlighted that the OpenAI batch is said to include an Extended Riemann Hypothesis proof, with one describing it as a second distinct route to the Riemann hypothesis within three weeks, while another asked why Levent Alpöge pre-announced related results but did not release them. These are discussion claims and questions, not verified findings in the item.

<details><summary>References</summary>
<ul>
<li>MIT mathematician&#x27;s checks pass OpenAI&#x27;s Lean Riemann and abc ...</li>

</ul>
</details>

**Tags**: `#mathematics`, `#formal-verification`, `#Lean`, `#OpenAI`, `#number-theory`

---

<a id="item-tech-news-3"></a>
### [Home Assistant releases critical security update for 2026.12.2](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/) ⭐️ 7.0/10

Home Assistant has published a critical security update for version 2026.12.2, aimed at users and operators of the home automation platform. The supplied material does not specify the vulnerability, affected versions, or exploitation conditions. It also does not state what manual action, if any, is required beyond upgrading to 2026.12.2.

hackernews · coryalthoff · Dec 12, 17:04 · [Discussion](https://news.ycombinator.com/item?id=50867211)

**「Background」** Home Assistant 2026.12.2 is a patch release addressing critical vulnerabilities in orjson, the JSON library used by the platform. The security advisory states that updating fixes those orjson flaws, and third-party upgrade notes describe replacing orjson as part of the 2026.12.2 installation.

**「Upgrade exposure and backup risk」** Users should install Home Assistant 2026.12.2, with urgency depending on how the instance is reachable: one commenter said they upgraded but considered themselves mostly protected because they access Home Assistant only through WireGuard. A Docker user with an external config directory also reported losing all device names after an earlier upgrade from 2026.9 because their setup did not match the documented migration scenario, so validating a backup before upgrading remains prudent.

**「Community discussion」** Commenters focused on upgrade experience: one reported losing all device names after upgrading from 2026.9 in a Docker setup with an external config directory, while another praised Home Assistant&\#x27;s backup-and-upgrade flow and linked release notes. A third said they upgraded and believed WireGuard-only access had mostly protected them.

<details><summary>References</summary>
<ul>
<li><a href="https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/">Critical security update in Home Assistant 2026.12.2</a></li>
<li><a href="https://computingforgeeks.com/home-assistant-orjson-security-update/">Home Assistant 2026.12.2 Security Update | ComputingForGeeks</a></li>

</ul>
</details>

**Tags**: `#security`, `#home-assistant`, `#open-source`, `#vulnerability`, `#release-update`

---

<a id="item-tech-news-4"></a>
### [Mozilla: SECOM issued 1.01 million certificates with predictable serial numbers](https://bugzilla.mozilla.org/show_bug.cgi?id=2096366) ⭐️ 7.0/10

Mozilla disclosed that SECOM Trust Systems generated certificate serial numbers in some issuance environments using a random-number generator seeded with startup time, making the serials weakly randomized and reproducible across roughly 1.01 million certificates. Mozilla filed the Bugzilla report on October 30, 2026, after a third-party researcher found the issue; SECOM replaced the generator and removed the time-dependent seed on November 5, so certificates issued afterward are unaffected. As of November 30, 143,179 of the affected certificates were still valid. The report describes a serial-number randomness defect, not a private-key compromise or known exploitation.

telegram · zaihuapd · Dec 12, 13:39

**「Background」** SECOM Trust Systems operates a certification authority whose roots are included in Mozilla&\#x27;s root store through the CA Certificate Root Program; its certificate policy has been publicly reviewed as part of that process. Mozilla tracks CA compliance matters in its Bugzilla instance, where the serial-number flaw was disclosed.

**「Impact」** The practical exposure is concentrated in the 143,179 affected certificates still valid as of November 30: subscribers and relying parties that depend on unpredictable serial numbers may need to identify those certificates and plan reissuance, while certificates issued after SECOM&\#x27;s November 5 generator change fall outside the affected set. No private-key compromise or exploitation is reported, so the defect alone does not mean the associated keys should be treated as compromised.

<details><summary>References</summary>
<ul>
<li><a href="https://groups.google.com/a/mozilla.org/g/dev-security-policy/c/d3LIsEHnJkc">Public Discussion of SECOM Trust Systems &#x27; Inclusion Request</a></li>
<li><a href="https://bugzilla.mozilla.org/show_bug.cgi?id=1943001">1943001 - Add SECOM TLS RSA Root CA 2024 and SECOM TLS...</a></li>

</ul>
</details>

**Tags**: `#CA certificates`, `#weak randomness`, `#certificate security`, `#Mozilla`, `#SECOM`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Bugs Are Social Agreements, Not Just Code Defects](https://seangoedecke.com/software-bugs-are-socially-constructed/) ⭐️ 6.0/10

rss · Sean Goedecke · Dec 13, 00:00

**「Background」** Sean Goedecke argues that a software bug is not a brute fact about a program, like its speed or memory use, but a gap between the program and the humans who use and maintain it.

**「Solution」** He illustrates this with an onboarding flow he made “smart” by hiding settings users could not edit; users reported the missing settings as a visual bug, and the team reverted the feature—so a carefully built feature became a bug because users treated it as one. The author extends the point to missing features, Linux-style “you’re holding it wrong” failures that only skilled users are allowed to classify, and obvious crashes or 500 errors; even obvious cases are bugs because people agree they are, not because the code alone settles the question. Who gets to decide shifts with scale: small projects answer to their developer, larger projects to their users, and large companies to their owners, so an enterprise customer’s complaint can outweigh free users’ preferences. Because developers, managers, and users can never be perfectly aligned, the author concludes that bug-free code is a conceptual impossibility, though reducing the obvious-bug end of the spectrum remains worthwhile.

**「Takeaway」** For the author, bug triage is therefore a social negotiation over whose expectations matter, not a purely technical cleanup, and even bug-resistant languages or superhuman AI agents will not eliminate bug reports.

**Tags**: `#software bugs`, `#bug triage`, `#user expectations`, `#product management`, `#engineering culture`

---