---
layout: default
title: "Horizon Summary: 2026-12-06 (ZH)"
date: 2026-12-06
lang: zh
---

> 从 33 条内容中筛选出 13 条重要资讯。

---

**科技新闻**
1. [Anthropic 与 OpenAI 称发现部分加密数学弱点](#item-tech-news-1) ⭐️ 8.0/10
2. [P-256 疑似被削弱，社区争论影响范围](#item-tech-news-2) ⭐️ 8.0/10
3. [Android 18 首个测试版发布，计划双周更新](#item-tech-news-3) ⭐️ 8.0/10
4. [台积电亚利桑那第五座晶圆厂动工，规划 1.4 纳米级制程](#item-tech-news-4) ⭐️ 8.0/10
5. [英特尔确认多代酷睿超线程勘误且暂无修复方案](#item-tech-news-5) ⭐️ 8.0/10
6. [OpenSSH 默认密钥生成改为 ECDSA P-384](#item-tech-news-6) ⭐️ 7.0/10
7. [DKIM 规范发布与 Debian OpenSSL 漏洞的时间错位](#item-tech-news-7) ⭐️ 7.0/10
8. [ESLint 维护者回应为何不用 Rust 重写](#item-tech-news-8) ⭐️ 7.0/10
9. [智能体记忆设计的“苦涩教训”](#item-tech-news-9) ⭐️ 7.0/10
10. [马斯克承认特斯拉 HW3 芯片缺陷，涉及约 400 万辆](#item-tech-news-10) ⭐️ 7.0/10
11. [NIST 将加快淘汰易受量子攻击的加密标准](#item-tech-news-11) ⭐️ 7.0/10

**财经新闻**
1. [特朗普签署 BAAJA 法案，加快美国能源项目审批](#item-finance-news-1) ⭐️ 9.0/10
2. [黄仁勋称英伟达在华芯片销售分成最终定为 25%](#item-finance-news-2) ⭐️ 9.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Anthropic 与 OpenAI 称发现部分加密数学弱点](https://www.anthropic.com/news/joint-statement-cryptography) ⭐️ 8.0/10

Anthropic 与 OpenAI 在一份联合声明中称，两家实验室的研究人员在测试未发布模型时，分别发现了保护互联网的部分密码学存在弱点；这些弱点位于底层数学中，一直存在，并非新引入。声明表示，这些发现不影响 NIST 的后量子标准，也不构成对公众的即时威胁，但没有列出具体受影响的算法或给出技术细节。两家实验室还呼吁加快向后量子密码学迁移，并称这些弱点与 Anthropic 近期的格密码论文无关。

hackernews · aghuang · 12月5日 17:22 · [社区讨论](https://news.ycombinator.com/item?id=50775641)

**「背景」** 两家公司声明中支持的，是美国政府于 2026 年 12 月 2 日由白宫、ONCD、NSA 与 CISA 联合发布的同类声明。据 CISA 介绍，总统已在当年 6 月签署第 14412 号行政命令（“Securing the Nation Against Advanced Cryptographic Attacks”），以加快向抗量子密码迁移。NIST 的抗量子标准建立在与 RSA、椭圆曲线不同的数学原理之上，因此本次发现的底层数学弱点并不影响这些标准。

**「影响」** 在具体受影响算法和参数未披露前，依赖现有公钥密码系统的组织难以做针对性风险评估；声明给出的明确行动是加快向后量子密码学迁移。由于声明称 NIST 后量子标准不受影响，已有迁移计划的团队可继续推进，但仍无法判断哪些现有部署需要优先排查。

**「社区讨论」** Hacker News 评论中最具体的猜测是，新算法可能把 N 位椭圆曲线密钥的安全强度从 N/2 位降到 N/3 位，而 RSA 不受影响；评论者明确将其标为传闻而非已证实结论。围绕保密的争论则集中在：一方认为防御方需要细节来做风险管理，另一方引用 djb 的说法称，攻破常见 NIST 曲线可用公开方法证明而不必公开攻击细节。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities">Joint Statement on Recent Advances in Cryptographic and ...</a></li>
<li><a href="https://www.whitehouse.gov/briefings-statements/2026/12/joint-statement-on-recent-advances-in-cryptographic-and-cybersecurity-capabilities/">Joint Statement on Recent Advances in Cryptographic and ...</a></li>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/">Joint Statement from ONCD, NSA, and CISA on Recent Advances ...</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#security`, `#AI labs`, `#responsible disclosure`, `#elliptic-curve cryptography`

---

<a id="item-tech-news-2"></a>
### [P-256 疑似被削弱，社区争论影响范围](https://www.int08h.com/post/how-cooked-are-your-keys/) ⭐️ 8.0/10

一篇 Hacker News 讨论文章提出 P-256 可能已“基本被攻破”，但现有材料没有给出攻击方法、复现结果或独立确认，因此不能视为已证实的实用破解。评论者主要争论这是否只是针对 256 位 ECC 的有限削弱，以及在 P-384 和 RSA 2048 尚未被判定受影响的情况下应如何解读。文章标题使用“probably”，社区反应也建立在证据仍在积累的判断上。

hackernews · int08h · 12月5日 17:37 · [社区讨论](https://news.ycombinator.com/item?id=50775795)

**「背景」** P-256 是 NIST 标准化的 256 位椭圆曲线，广泛用于 TLS 等协议和硬件密钥，其安全性依赖椭圆曲线离散对数问题的难度，这与 RSA 依赖的大整数分解是两类不同的问题。int08h 原文列出的时间线显示，这轮讨论起于 11 月 30 日前后关于“OpenAI 告诫研究者远离破解密码学的数学”的报道，12 月 2 日 Matthew Prince 和 12 月 3 日 Bruce Schneier 的表态又进一步放大了争论；postquantum.com 的梳理还提到今年秋季出现的次指数级椭圆曲线预印本，以及美国机构 12 月 2 日的声明。

**「社区讨论」** 评论者围绕这是否只是“小范围削弱”展开争论：一位评论者认为，若 P-384 与 RSA 2048 仍安全，则更像针对 ECC-256 的有限突破；另一位则推测，这可能是尚需中间优化才能实用的理论攻击。还有人提醒“先收集、后解密”的风险，称今天经 HTTPS 传输的 API 密钥等秘密未来可能被还原，但这些都属于社区判断，而非已确认结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bitsight.com/blog/is-nist-p-256-elliptic-curve-broken">Is NIST P-256 Broken? Security Risks and What Comes Next ...</a></li>
<li><a href="https://www.int08h.com/post/how-cooked-are-your-keys/">Yes, P-256 is probably cooked - int08h</a></li>
<li><a href="https://postquantum.com/post-quantum/p256-break-incident-response/">Cryptographic Incident Response for a P-256 Break</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#P-256`, `#elliptic-curve cryptography`, `#security`, `#Hacker News`

---

<a id="item-tech-news-3"></a>
### [Android 18 首个测试版发布，计划双周更新](https://developer.android.com/blog/posts/the-first-beta-of-android-18) ⭐️ 8.0/10

Google 发布了 Android 18 首个测试版，已为后台服务引入按进程设置的内存软上限，将无锁消息队列扩展到所有应用，并在照片选择器中加入相机入口。Google 计划大约每两周推送一次测试版更新，目标是在 2027 年 2 月达到平台稳定阶段，届时敲定 SDK 和 NDK 接口。路线图显示，正式版计划于 2027 年第二季度发布。

telegram · zaihuapd · 12月5日 04:32

**「背景」** Android 测试版通常先经历开发者预览，再进入 Beta；平台稳定阶段意味着面向开发者的系统接口已基本定稿。此次路线图把平台稳定定在 2027 年 2 月，并明确届时敲定 SDK 和 NDK 接口，正式版则计划于 2027 年第二季度发布。

**「影响」** 对开发者而言，SDK 和 NDK 接口要到 2027 年 2 月平台稳定阶段才敲定，当前测试版可用于提前验证后台服务的内存行为和照片选择器的相机入口，但不宜按最终接口定稿。

**标签**: `#Android 18`, `#mobile development`, `#beta releases`, `#platform APIs`, `#memory management`

---

<a id="item-tech-news-4"></a>
### [台积电亚利桑那第五座晶圆厂动工，规划 1.4 纳米级制程](https://apnews.com/article/trump-tsmc-arizona-jensen-huang-nvidia-66ca03be56e2b6c5606e1bb82b4d3b06) ⭐️ 8.0/10

台积电 12 月 4 日在亚利桑那州凤凰城为第五座晶圆厂（Fab 5）举行动土仪式，该厂计划导入 1.4 纳米级等先进制程，以扩大美国本土高端芯片产能。美国总统特朗普与台积电董事长魏哲家出席；特朗普在致辞中两度称台积电在美总投资为 3650 亿美元，台积电随后澄清总投资额仍为 2650 亿美元。新厂位于台积电 900 英亩的凤凰城南校区，报道未披露量产时间表。

telegram · zaihuapd · 12月5日 07:53

**「背景」** 台积电已在凤凰城推进多座晶圆厂，第五座延续其把更先进制程放到美国园区的布局。1.4 纳米级属于计划导入的制程世代，但目前公开报道只给出动工和选址信息，未说明投产日期、产能规模或首批客户。

**「影响」** 对关注美国先进芯片供给的人来说，这一项目把亚利桑那园区的规划从既有产能进一步延伸到 1.4 纳米级；但动工不等于量产，实际供给增量取决于后续建设和设备导入。引用项目投资规模时，应以台积电澄清的 2650 亿美元为准，而不是致辞中的 3650 亿美元。

**标签**: `#TSMC`, `#semiconductor manufacturing`, `#advanced process nodes`, `#Arizona`, `#US chip policy`

---

<a id="item-tech-news-5"></a>
### [英特尔确认多代酷睿超线程勘误且暂无修复方案](https://www.notebookcheck.net/Intel-finds-Hyper-Threading-bug-affecting-multiple-Core-CPU-generations-but-has-no-fix-for-it.1468434.0.html) ⭐️ 8.0/10

英特尔在处理器规格更新勘误文档中新增 ADL095、RPL081 和 MTL085 三条勘误，确认第 12 代酷睿、第 13/14 代酷睿、初代酷睿 Ultra 以及部分酷睿 Ultra 200U 系列存在超线程硬件问题。报道称，开启超线程后，在特定微架构条件下，同一物理核心上的一个逻辑线程可能延迟另一逻辑线程的指令执行。英特尔尚未披露具体触发指令和实际性能损耗幅度，目前将该勘误标记为“无修复方案”，仅表示主板固件可能提供一定缓解。

telegram · zaihuapd · 12月5日 11:23

**「背景」** 超线程使一个物理核心以两个逻辑线程运行，并共享部分执行资源，因此“一个逻辑线程延迟另一个”的勘误要在开启超线程时才会出现。英特尔把这类硬件问题记录在处理器规格更新文档中，并以 ADL095、RPL081、MTL085 等编号分别对应 Alder Lake、Raptor Lake/Raptor Lake Refresh 与 Meteor Lake 平台。

**「影响」** 对仍在使用第 12/13/14 代酷睿、Meteor Lake 初代酷睿 Ultra 及部分酷睿 Ultra 200U 平台的运维和开发团队来说，这项勘误目前没有修复方案，英特尔仅表示主板固件或许能提供一定缓解，因此眼下实际可做的动作是跟进主板厂商的固件更新。由于英特尔未披露触发指令和性能损耗幅度，团队暂时无法判断自家工作负载是否会触发该问题；外部报道也指出，该缺陷的实际影响仍不明确。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://finance.biggo.com/news/2a41d32f-3a92-44ec-b035-f08650020053">Intel Flags Hyper-Threading Flaw Across Four CPU Generations ...</a></li>
<li><a href="https://www.technobezz.com/news/intel-hyper-threading-bug-core-generations">Intel Hyper-Threading Bug Affects Multiple Core Generations ...</a></li>
<li><a href="https://www.technobezz.com/news/intel-hyper-threading-bug-core-generations">Intel Hyper-Threading Bug Affects Multiple Core Generations ...</a></li>
<li><a href="https://finance.biggo.com/news/2a41d32f-3a92-44ec-b035-f08650020053">Intel Flags Hyper-Threading Flaw Across Four CPU Generations ...</a></li>
<li><a href="https://mezha.net/eng/news/mezha-f949932b5c3ca4a7ff897776_intel_documents_hyper-threading/">Intel documents Hyper-Threading bug across multiple Core CPU ...</a></li>

</ul>
</details>

**标签**: `#Intel`, `#CPU勘误`, `#超线程`, `#硬件缺陷`, `#酷睿Ultra`

---

<a id="item-tech-news-6"></a>
### [OpenSSH 默认密钥生成改为 ECDSA P-384](https://github.com/openssh/openssh-portable/commit/5b63da24d393ec5f08ec4371e09b692fc86587a8) ⭐️ 7.0/10

OpenSSH 的一个提交将生成新密钥时的默认类型改为 ECDSA NIST P-384，影响之后使用 OpenSSH 生成密钥的用户和管理员。这是源码提交层面的默认值变更；所给材料未说明它进入哪个发行版本、何时发布，也未说明是否已默认启用。讨论中还提到后续提交加入 composite ML-DSA 87 / ECDSA P-384 支持，但同样缺少发布与默认状态信息。

hackernews · throw0101d · 12月5日 12:51 · [社区讨论](https://news.ycombinator.com/item?id=50772977)

**「背景」** 在本轮改动之前，ssh-keygen 在用户未指定算法时默认生成 Ed25519 密钥；此次提交只改变默认值，仍可通过 -t ed25519 显式生成 Ed25519 密钥。该提交同时把 ECDSA 的默认位数从 256 位提高到 384 位，也就是说，新的默认组合是 ECDSA P-384，而不是此前更常见的 Ed25519 默认值。

**「影响」** 对需要轮换或新生成密钥的运维者，采用该默认值后生成的新密钥需要先在旧服务器和客户端上验证兼容性；评论者建议备份现有密钥、逐个测试最旧的发行版服务器，并保留 authorized\_keys 中的旧条目直到新密钥验证通过。

**「社区讨论」** 评论者 cyphar 质疑为何不转向 Curve448，认为其安全余量更大（224 位对 192 位）且参数选择更透明，但指出其标准支持不足；throw0101d 则指出紧随其后的提交加入 composite ML-DSA 87 / ECDSA P-384 支持。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://techaiwire.com/articles/openssh-ssh-keygen-default-ecdsa-p384-ed25519/">OpenSSH ssh-keygen default key: Ed25519 to ECDSA P-384</a></li>
<li><a href="https://www.inyourgeek.com/en/articles/2026-12-05-openssh-ssh-keygen-troque-ed25519-contre-ecdsa-384-bits">OpenSSH: ssh-keygen swaps Ed25519 for 384-bit ECDSA as its ...</a></li>
<li><a href="https://www.pk-sharma.com/briefing/openssh-switches-default-ssh-keygen-key-type-to-ecdsa-p384">OpenSSH commit switches the default ssh-keygen key to ECDSA P ...</a></li>

</ul>
</details>

**标签**: `#OpenSSH`, `#cryptography`, `#ECDSA P-384`, `#security defaults`, `#post-quantum cryptography`

---

<a id="item-tech-news-7"></a>
### [DKIM 规范发布与 Debian OpenSSL 漏洞的时间错位](https://dreamstation.systems/personal/dkimdebian.html) ⭐️ 7.0/10

这篇回顾文章把 DKIM 的引入时点与 Debian OpenSSL 漏洞 CVE-2008-0166 联系起来：该漏洞于 2006 年引入、2008 年被发现并修复，而 DKIM 规范 RFC 4871 于 2007 年发布，因此当时在受影响 Debian 系统上生成的弱密钥在修复多年后仍可能被用于 DKIM。文章讨论的是历史弱密钥的长期暴露，而不是一个新的 DKIM 协议漏洞。badkeys 作者 Hanno Böck 在评论中表示，他 2024 年已公开指出这一问题，并称最新扫描仍发现相当数量受影响主机。

hackernews · robinpie · 12月5日 19:12 · [社区讨论](https://news.ycombinator.com/item?id=50776787)

**「背景」** CVE-2008-0166 源于 Debian 和 Ubuntu 对 OpenSSL 的补丁，该补丁使随机数生成器失效，实际上只剩进程 ID 作为随机源，因此生成的私钥可被预测。这一问题在 2008 年被发现；badkeys 项目后来还发现，它也会影响 ECDSA 密钥（2022 年）。

**「实际影响」** 对仍在使用 2008 年 Debian OpenSSL 漏洞版本所生成 DKIM 密钥的邮件域，私钥可被推导，攻击者能为这些域生成通过 DKIM 验证的邮件；2026 年 8 月对近 1000 万个 DKIM 密钥的扫描仍发现 1,302 个此类密钥。运营者应重新生成并轮换密钥、从 DNS 删除旧公钥记录，验证方在过渡期也应把已知弱密钥视为不可信，否则旧记录会继续让伪造邮件通过验证。

**「社区讨论」** Hanno Böck 的评论将问题归因于 DKIM 规范发布与 Debian 漏洞期重合，并强调 2024 年披露后仍能扫描到大量受影响主机；这属于作者自述的扫描结果。另有邮件运维者回忆，因部分 DNS 服务商无法接受超过 255 字符的 TXT 记录值，曾长期使用 1024 位 DKIM 密钥，直到评论者所说的今年才改为 2048 位；也有评论者主张规范应直接忽略弱密钥。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://badkeys.info/docs/debian.html">Debian OpenSSL bug (CVE-2008-0166) - badkeys</a></li>
<li><a href="https://github.com/badkeys/debianopenssl">GitHub - badkeys/debianopenssl: Private keys vulnerable to ...</a></li>
<li><a href="https://badkeys.info/">badkeys</a></li>
<li><a href="https://pankeit.com/en/blog/2026-09-15/debian-bug-still-signs-email">A 2008 Debian Bug Still Signs Corporate Email | Panke</a></li>
<li><a href="https://badkeys.info/docs/debian.html">Debian OpenSSL bug (CVE-2008-0166) - badkeys</a></li>

</ul>
</details>

**标签**: `#DKIM`, `#email security`, `#CVE-2008-0166`, `#Debian OpenSSL`, `#cryptographic keys`

---

<a id="item-tech-news-8"></a>
### [ESLint 维护者回应为何不用 Rust 重写](https://github.com/eslint/eslint/discussions/21626) ⭐️ 7.0/10

ESLint 维护者在 GitHub Discussion 中回应了“为什么不用 Rust 重写 ESLint”的反复提问，说明项目没有把 Rust 重写作为当前方案。该帖是解释性讨论，不是新版本、路线图或性能基准，因此没有公布重写时间表、迁移计划或可量化的性能收益。对 ESLint 用户和贡献者来说，现有 JavaScript 工具链仍是短期现实，讨论的焦点转向性能取舍和 Oxlint 等 Rust 替代方案。

hackernews · ksec · 12月5日 13:19 · [社区讨论](https://news.ycombinator.com/item?id=50773224)

**「背景」** ESLint 是 JavaScript 项目常用的 lint 工具，而“用 Rust 重写”是近年来针对 JavaScript 工具链性能问题反复出现的提议。GitHub 讨论中有人进一步追问：如果 Rust 重写后的 ESLint 已不再是原来的 ESLint，为什么不另起一个新项目；Hacker News 上的讨论则把问题归结为“ESLint 为什么不能更快”，而不是直接把 Rust 视为唯一答案。

**「影响」** 如果团队因 ESLint 在大代码库上的速度或内存占用而考虑迁移，社区评论提到的 Oxlint 是基于 Oxc 的 Rust 高性能替代方案；但讨论没有给出官方迁移建议或规则兼容性结论，采用前需自行验证。

**「社区讨论」** Rust 项目成员 JoshTriplett 认为，用户不应反复要求维护者用 Rust 重写项目，除非是朋友、同事或付费支持关系；另有评论者批评“性能够用即可”的说法，认为更快本身就有价值，并称 ESLint 在大代码库和 CI 中速度慢、内存占用高。david\_p 还提到基于 Oxc 的 Oxlint 可作为替代方案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/eslint/eslint/discussions/21626">Why not rewrite ESLint in Rust ? · eslint eslint · Discussion # 21626</a></li>
<li><a href="https://news.ycombinator.com/item?id=50773224">Why not rewrite ESLint in Rust ? | Hacker News</a></li>

</ul>
</details>

**标签**: `#ESLint`, `#Rust`, `#JavaScript tooling`, `#open source`, `#performance`

---

<a id="item-tech-news-9"></a>
### [智能体记忆设计的“苦涩教训”](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory) ⭐️ 7.0/10

一篇题为《The bitter lesson for agent memory》的博客文章讨论了 LLM 智能体记忆系统的设计教训，涉及朴素记忆方案为何容易失效、记忆的适用范围与时效性，以及知识整理是否需要人工介入。该文在 Hacker News 上引发实践者讨论，评论者结合编码智能体的使用经验，交流了旧记忆被错误泛化、记忆写入缺乏审核等具体问题。现有信息没有显示文章发布新工具或给出可独立验证的基准结果，内容属于架构与实践层面的技术评论。

hackernews · tosh · 12月6日 00:06 · [社区讨论](https://news.ycombinator.com/item?id=50779419)

**「背景」** 这篇博客借用 Sutton 的“苦涩教训”：与其手工设计专门的记忆架构，不如让智能体直接对自己的不可变事件日志做全文检索（FTS5）和 SQL 查询。文章称，这种通用做法在主要记忆基准上匹配或超过专用记忆系统，并能随模型能力提升而扩展；所谓“dreaming”式维基主要帮助较弱模型。作者还提出，可从事件日志派生缓存和索引，以兼顾检索效率。

**「影响」** 对为编码智能体加入持久记忆的开发者，评论中反复出现的风险是：未标注适用范围和时效的旧信息会被智能体当作长期规则，从而在后续任务中造成错误约束；应对方式是在写入前做分类、审核和冲突处理，而不是把所有交互直接塞进长期记忆。

**「社区讨论」** 多位评论者不看好“把所有内容直接写入长期记忆”的做法，但在替代方案上并不一致：一种经验是只用带日期的目录做离线召回，另一种则主张建立声明分类、本体和人工审核流程来消解冲突。也有评论者提醒，智能体可能绕过有缺陷的工作流仍完成任务，使开发者难以发现记忆设计本身的问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://rdltr.app/@eddie/76250-the-bitter-lesson-for-agent-memory-hatchery">The bitter lesson for agent memory - Hatchery · RDLTR</a></li>
<li><a href="https://listedarticles.com/articles/the-bitter-lesson-for-agent-memory">The bitter lesson for agent memory - Listed Articles</a></li>

</ul>
</details>

**标签**: `#agent memory`, `#LLM agents`, `#context engineering`, `#knowledge management`, `#AI architecture`

---

<a id="item-tech-news-10"></a>
### [马斯克承认特斯拉 HW3 芯片缺陷，涉及约 400 万辆](https://electrek.co/2026/12/04/musk-admits-tesla-hw3-chip-defect-millions/?utm_source=chatgpt.com) ⭐️ 7.0/10

据 Electrek 报道，马斯克在特斯拉年度股东大会上承认，约 400 万辆搭载 HW3 的车辆存在硬件缺陷：芯片网络控制器的第三方设计问题使有效内存带宽仅约为 AI4 的 1/8，低于原计划的约 1/3。特斯拉曾承诺 HW3 车型具备实现完全自动驾驶所需的硬件，但马斯克此前已表示 HW3 无法支持无监督 FSD。马斯克还表示，已购买 FSD 的 HW3 车主在购买 HW4 新车时可转移 FSD 并获得购车折扣，但相关细则尚未公布。

telegram · zaihuapd · 12月5日 09:48

**「背景」** HW3 是特斯拉在 AI4 之前部署的 FSD 车载计算机，特斯拉曾以“硬件已具备、能力靠 OTA 软件解锁”的说法向车主销售 FSD，而 HW3 与 AI4 之间的性能差距一直是这套承诺的关键。据 Not a Tesla App 报道，特斯拉原本只预期 HW3 比 AI4 慢约 3 倍，此次股东大会披露的内存带宽问题，解释了 HW3 为何长期跟不上 FSD 的进度要求。

**「影响」** 对已购买 FSD 的 HW3 车主而言，目前公开的补救路径是换购 HW4 新车后转移 FSD 并获得折扣，但具体条件尚未公布；对于其余受影响车辆将如何处理，来源没有说明。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.notateslaapp.com/news/5139/musk-reveals-hw3-bug-that-crippled-performance-whats-next-for-hw3-fsd-owners">Musk Reveals HW3 Bug That Crippled ... - Not a Tesla App</a></li>

</ul>
</details>

**标签**: `#Tesla HW3`, `#autonomous driving`, `#hardware defect`, `#FSD`, `#AI hardware`

---

<a id="item-tech-news-11"></a>
### [NIST 将加快淘汰易受量子攻击的加密标准](https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security) ⭐️ 7.0/10

NIST 于 12 月 3 日表示，将很快发布修订后的时间表，以加快淘汰易受量子攻击的现行加密标准。这是一项计划中的调整：NIST 尚未公布新时间表的发布日期，也未给出新的淘汰截止点。NIST 还称，在评估 Anthropic 报告的研究结果后，仍对其后量子密码标准的安全性有信心，并呼吁各机构加快向后量子密码迁移，优先处理高风险和关键应用及系统。

telegram · zaihuapd · 12月5日 14:16

**「背景」** NIST 此前已发布三套后量子密码标准，称这些标准经过严格的国际流程制定、现已可供实施，并建议在量子计算机威胁现行加密之前启动迁移。

**「影响」** 对仍依赖现行加密标准的机构而言，迁移工作的优先级需要提前，尤其是高风险和关键应用及系统；但在修订时间表发布前，具体截止日期和合规要求仍不确定。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nist.gov/pqc">Post-quantum cryptography | NIST</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#NIST`, `#encryption standards`, `#migration`, `#cybersecurity`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [特朗普签署 BAAJA 法案，加快美国能源项目审批](https://www.cnbc.com/2026/12/05/baaja-permitting-law-energy-data-centers.html) ⭐️ 9.0/10

美国总统特朗普周四签署《两党美国可负担性与就业法案》（BAAJA），这是数十年来最全面的联邦审批制度改革，旨在通过重塑环境审查、限制政府撤销已发许可、缩短起诉期限来加快能源和基础设施项目建设。白宫称该法将使普通家庭每年电费减少 178 至 251 美元，而荣鼎咨询（Rhodium Group）的估算则低得多，认为到 2040 年每年只减少 50 至 78 美元。

rss · CNBC Finance · 12月5日 16:58

**「背景」** BAAJA 于 11 月 19 日在参议院以 62 票对 33 票通过，12 月 1 日获众议院通过，12 月 3 日签署成法，是数十年来最全面的联邦许可改革。

**「对数据中心的影响」** 该法要求数据中心为专门服务其用电需求而建设的电力基础设施承担全部成本，意味着大型数据中心运营商将自行负担更多并网与输电费用，而非将其分摊给其他用户。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://bipartisanpolicy.org/explainer/explaining-the-senate-permitting-bill-the-bipartisan-american-affordability-and-jobs-act/">Explaining the Senate Permitting Bill, the Bipartisan American ...</a></li>
<li><a href="https://www.heinrich.senate.gov/newsroom/press-releases/new-data-heinrichs-bipartisan-american-affordability-and-jobs-act-will-hold-data-centers-accountable-lower-electricity-bills-by-50-78-annually-save-54-billion-in-health-related-costs-and-lead-to-cleaner-air-and-healthier-communities">NEW DATA: Heinrich’s Bipartisan American... | Senator Martin ...</a></li>

</ul>
</details>

**标签**: `#permitting reform`, `#US energy policy`, `#infrastructure`, `#electric grid`, `#critical minerals`

---

<a id="item-finance-news-2"></a>
### [黄仁勋称英伟达在华芯片销售分成最终定为 25%](https://www.theinformation.com/briefings/huang-says-trump-asked-50-nvidia-china-chip-sales) ⭐️ 9.0/10

英伟达 CEO 黄仁勋在 12 月 1 日美国国会闭门听证中称，特朗普最初要求从英伟达在华芯片销售中抽取 50%分成，他提出 15%作为还价，最终双方同意为 25%；众议院两个委员会于 12 月 4 日晚公布了这份听证记录。

telegram · zaihuapd · 12月5日 07:04

**「背景」** 黄仁勋在同一场听证中还称，美国政府此前已取得英特尔 10%的股份，但没有向英伟达索要股份；相关 253 页记录由美国众议院两个委员会于 12 月 4 日公布。

**「影响」** 若按此比例执行，英伟达每 100 美元的在华芯片销售收入需向美国政府上缴 25 美元，直接压缩其中国业务利润空间；英伟达与 AMD 此前在 8 月同意的分成比例为 15%（tool-2-2），而采购这些芯片的中国企业可能承担更高成本（tool-2-3）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-05/nvidia-s-huang-asserted-lack-of-knowledge-about-megaspeed-chips">Nvidia’s Huang Vague on Megaspeed and Affairs, Transcript ...</a></li>
<li><a href="https://www.cnbc.com/2025/12/08/trump-nvidia-h200-sales-china.html">Trump: Nvidia can sell H200 AI chips to China if U.S. gets 25 ...</a></li>
<li><a href="https://finance-monthly.com/nvidia-h200-china-export-fee/">Nvidia H200 China Exports Face 25% US Fee - finance-monthly.com</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#China chip sales`, `#US export policy`, `#semiconductor industry`, `#Trump administration`

---