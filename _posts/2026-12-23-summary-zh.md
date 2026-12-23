---
layout: default
title: "Horizon Summary: 2026-12-23 (ZH)"
date: 2026-12-23
lang: zh
---

> 从 41 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [SGLang 发布 v1.0.1：扩展模型支持并升级 PyTorch 2.15](#item-tech-news-1) ⭐️ 8.0/10
2. [Samba 修复 CVSS 9.8 匿名内存泄露漏洞](#item-tech-news-2) ⭐️ 8.0/10
3. [OpenWrt 25.12.7 修复 uhttpd 未登录 root 命令执行漏洞](#item-tech-news-3) ⭐️ 8.0/10
4. [堪萨斯州失业保险系统遭 AI 网络攻击 州长宣布紧急状态](#item-tech-news-4) ⭐️ 8.0/10
5. [Blood：自托管编程语言项目发布](#item-tech-news-5) ⭐️ 7.0/10
6. [Aurora Silicon 发布 M1–M6 Linux Beta 版](#item-tech-news-6) ⭐️ 7.0/10
7. [Anthropic 公开 crypto-notes 密码学研究笔记仓库](#item-tech-news-7) ⭐️ 7.0/10
8. [Git 2.98 发布：改善大仓库推送，并跳号为 3.0 铺路](#item-tech-news-8) ⭐️ 7.0/10
9. [SemiAnalysis：内蒙古数据中心承诺容量约 34GW，已交付约 4GW](#item-tech-news-9) ⭐️ 7.0/10

**财经新闻**
1. [标普下调英伟达长期信用评级至 AA-，展望为负面](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [SGLang 发布 v1.0.1：扩展模型支持并升级 PyTorch 2.15](https://github.com/sgl-project/sglang/releases/tag/v1.0.1) ⭐️ 8.0/10

SGLang 发布 v1.0.1，包含来自 485 名贡献者的 2,256 个 PR，新增对 Qwen4-35B-A3B、Mistral-Large-4、Tencent Hy4、NVIDIA Nemotron 3.5 系列以及多款扩散和 VLA 模型的支持。该版本要求 PyTorch 2.15 和 CUDA 13.4，并提供无需重训、可在推理时重复执行中间层的 \`--training-free-loop\`，以及可在 dense 模型上直接将 BF16 或 FP8 检查点以 NVFP4 运行的 \`--quantization nvfp4\_online\` 等特性。发布说明列出的吞吐和速度提升来自特定模型、硬件与负载，属于项目自报结果。

github · Fridge003 · 12月22日 05:08

**「背景」** SGLang 是开源的大模型推理服务框架。此前，其 Docker Hub 仓库将 nightly 构建与正式版本混放在一起；从 1.0.1 起，各平台改用独立仓库，使用户升级时需切换到对应平台的新镜像地址。

**「升级影响」** 升级现有部署时，需要改用 CUDA 13.4 的 PyTorch 2.15 构建，并通过 \`--extra-index-url https://download.pytorch.org/whl/cu134\` 安装。Docker Hub 镜像也按平台拆分：AMD 用户需改用 \`lmsysorg/sglang-rocm\`，NVIDIA 保持 \`lmsysorg/sglang\`，nightly 构建则移至独立的 \`lmsysorg/sglang-nightly\` 和 \`lmsysorg/sglang-rocm-nightly\` 仓库。

**标签**: `#LLM inference`, `#model serving`, `#open source`, `#release notes`, `#SGLang`

---

<a id="item-tech-news-2"></a>
### [Samba 修复 CVSS 9.8 匿名内存泄露漏洞](https://www.samba.org/samba/security/CVE-2026-125632.html) ⭐️ 8.0/10

Samba 发布了 4.25.4、4.24.11 和 4.23.15 版本，修复影响 3.4.0 以来所有版本的漏洞 CVE-2026-125632，其 CVSS 评分为 9.8。未认证攻击者每次请求最多可读取 8 KiB 服务器内存，从而可能窃取密码哈希并进一步接管域控制器。公告指出，设置“restrict anonymous = 2”只能阻止匿名攻击，属于部分缓解措施；已泄露的密码在更新后仍然有效，疑似遭攻击的管理员应更换相关密码。

telegram · zaihuapd · 12月22日 06:31

**「背景」** 该漏洞位于 Samba 的 RPC 服务接口：自 Samba 4.16.0 起，svcctl 接口由以 root 权限运行、同时服务多个客户端的 rpcd\_classic 进程提供。匿名客户端可通过 svcctl 的 QueryServiceStatusEx 调用读取最多 8 KiB 的服务器内存。

**「影响与处置」** 受影响的部署需要升级到已修复版本，并且不能仅依赖“restrict anonymous = 2”这一部分缓解措施，因为该设置只阻止匿名攻击，不会使已泄露的密码哈希失效。对于可能已遭攻击的环境，管理员还需轮换相关密码，否则更新后泄露的凭据仍可能继续有效。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.samba.org/samba/security/CVE-2026-125632.html">Samba - Security Announcement Archive</a></li>
<li><a href="https://1275.ru/vulnerability/samba-zakryla-15-uyazvimostey-dve-kriticheskie-zahvat-domena-i-kod-na-servere_62563">Samba закрыла 15 уязвимостей, две критические - захват домена...</a></li>

</ul>
</details>

**标签**: `#security-vulnerability`, `#samba`, `#cve`, `#open-source`, `#patch-management`

---

<a id="item-tech-news-3"></a>
### [OpenWrt 25.12.7 修复 uhttpd 未登录 root 命令执行漏洞](https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html) ⭐️ 8.0/10

OpenWrt 本周发布 25.12.7，修复 uhttpd 中一个 CVSS 评分为 9.8 的漏洞：能够访问路由器网页界面的人无需登录即可用 root 身份执行命令。项目称相关代码可追溯到 2013 年，凡带有 uhttpd-mod-ubus 的版本均受影响。默认防火墙不允许从互联网访问该服务，因此攻击者必须位于能够访问网页界面的网络中；目前 root 命令执行只在一个构建上得到演示。24.10 系列已停止支持，没有专门的修复版本。

telegram · zaihuapd · 12月22日 11:40

**「背景」** 根据 OpenWrt 25.12.7 服务发布说明，该问题被描述为 LuCI 使用的 ubus JSON-RPC 端点（/ubus）中 list 方法存在堆损坏；发布说明称尚未分配 CVE，报告者已在 25.12.6 上演示了以 root 身份执行命令。oss-security 邮件列表的公告指出，同一版本还修复了 dnsmasq、odhcpd、busybox、hostapd、procd 等其他组件中的漏洞。

**「影响」** 运行受影响版本的用户应升级到 25.12.7；仍在 24.10 上的部署不会获得针对该漏洞的专门修复，需要迁移到 25.12 分支或限制网页界面的可达范围。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openwrt.org/releases/25.12/notes-25.12.7">[ OpenWrt Wiki] OpenWrt 25 . 12 . 7 - Service Release - 21. December...</a></li>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/21/1">oss-security - OpenWRT : uhttpd pre-auth RCE etc. prior to 25 . 12 . 7</a></li>

</ul>
</details>

**标签**: `#OpenWrt`, `#security vulnerability`, `#uhttpd`, `#router firmware`, `#remote code execution`

---

<a id="item-tech-news-4"></a>
### [堪萨斯州失业保险系统遭 AI 网络攻击 州长宣布紧急状态](https://content.govdelivery.com/attachments/KSOG/2026/12/21/file_attachments/3905562/EO%2026-08%20KDOL%20Cyberattack%20Response%20Executed.pdf) ⭐️ 8.0/10

美国堪萨斯州州长劳拉·凯利 12 月 21 日宣布该州进入灾难紧急状态，并签署行政令临时放宽失业金补报期限，以应对一场被州政府称为 AI 相关的网络攻击。州劳工部称，此次攻击迫使失业保险系统下线，2018 年 7 月 1 日至 2026 年 12 月 9 日期间申领者的社会安全号码和银行账户等信息可能外泄。州政府表示攻击已得到控制，但系统全面恢复时间尚未确定；行政令还称，30 多个州的失业保险系统受到此类攻击影响。

telegram · zaihuapd · 12月22日 12:01

**「背景」** 堪萨斯州劳工部（KDOL）负责该州失业保险的申领认证与发放，其系统被迫下线后，申领人无法正常提交或认证失业金申请。州长因此宣布灾难紧急状态并签署行政令，临时放宽失业金补报期限，以在系统全面恢复前减少申领中断；州劳工部称攻击已得到控制，但全面恢复时间尚未确定。

**「影响与应对」** 行政令为系统下线期间失业金申报提供临时期限宽限，但上述时间段内的申领者仍面临社会安全号码和银行账户信息可能外泄的风险，需关注后续通知并留意身份与账户异常。

**标签**: `#AI cyberattack`, `#critical infrastructure`, `#data breach`, `#government systems`, `#cybersecurity`

---

<a id="item-tech-news-5"></a>
### [Blood：自托管编程语言项目发布](https://github.com/anomalyco/blood) ⭐️ 7.0/10

Blood 是一个新的自托管编程语言项目，已在 GitHub 发布并在 Hacker News 上引发讨论。随附材料未说明其版本、语法或标准库等细节，但评论者肯定它已包含多项新语言所需特性，并认为项目推进程度较高。有评论者指出，自举 Blood 需要信任一个 49MB 的二进制文件，建议补充从 C 等语言构建的引导路径。

hackernews · closetheloopdev · 12月22日 20:37 · [社区讨论](https://news.ycombinator.com/item?id=51013015)

**「背景」** Blood 是一个系统编程语言项目，其仓库将该语言定位为具备零 unsafe 代码、类型化 effect、所有权与值语义的基础设施语言，可编译为原生代码与 WebAssembly，并提供用 Blood 自身编写的自举编译器。所谓自举（self-hosting），即编译器由该语言本身实现，因此构建新版本时需要先有一个可运行的既有编译器，这也是本次讨论中引导流程成为关注点的原因。

**「影响」** 对希望试用、贡献或审计 Blood 编译器的开发者来说，在项目提供可审查的引导构建路径之前，需要先把该 49MB 预编译二进制纳入信任基础；这会直接影响源码构建与独立验证流程。

**「社区讨论」** 有评论者表示，原本对“氛围编程”语言感到疲劳，但在阅读文档和仓库后，对 Blood 的特性选择与推进程度转为正面评价。另有评论者提出更长远的问题：如果语言语义朝更方便 AI 表达的方向演进，人类应如何在环路中参与验证与设计。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://gitnova.dev/en/r/anomalyco/blood">anomalyco / blood : A systems programming language with... | GitNova</a></li>
<li><a href="https://github.com/anomalyco/blood">GitHub - anomalyco / blood : A stupidly fast language for building...</a></li>

</ul>
</details>

**标签**: `#programming languages`, `#compilers`, `#self-hosting`, `#open source`, `#bootstrapping`

---

<a id="item-tech-news-6"></a>
### [Aurora Silicon 发布 M1–M6 Linux Beta 版](https://aurorasilicon.org/) ⭐️ 7.0/10

Aurora Silicon 发布 Beta 版，为搭载 Apple Silicon M1 至 M6 的 Mac 提供 Linux 支持。该版本仍处于测试阶段，现有材料未披露内核版本、驱动覆盖范围或具体兼容机型等细节。社区评论者报告称，此前已在 M1 Air、M4 Air 和 M5 Max MacBook Pro 上运行 alpha 版本数月并可日常使用；另有 M6 Mac Mini 用户称使用 1 至 2 周并非毫无波折，但问题修复速度很快。

hackernews · jgoyvaerts · 12月22日 13:38 · [社区讨论](https://news.ycombinator.com/item?id=51006486)

**「背景」** 在 Apple Silicon Mac 上运行 Linux 需要项目方提供发行版安装器，并适配内核及显示、音频、Wi‑Fi 等驱动；Aurora Silicon 的站点称其正是围绕这些组件开展工作。AppleInsider 报道，该项目此次公开测试版可运行在大多数 M1 至 M6 Mac 上，而社区讨论中已有用户将其与 Asahi Linux 等现有方案比较。

**「影响」** 希望继续使用 Mac 硬件但避开 macOS 的用户现在可以试用这一 Beta 版，但需要将其视为测试版，并在显示输出或 GPU 等依赖较深的场景中准备遇到仍有待修补的问题。

**「社区讨论」** 有评论者称在 M1 Air、M4 Air 和 M5 Max MacBook Pro 上运行 alpha 版本数月，认为当前已可日常使用，但 M3 机型在游戏方面仍有优化空间；另一位 M6 Mac Mini 用户则表示安装和使用并非完全顺利，只是修复推进很快。反对意见集中在项目据称以 Omarchy 为基础：有评论者表示不愿使用这一基础，也有人认为 Asahi Linux 因拒绝 LLM 生成代码而正在落后。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aurorasilicon.org/">Aurora Silicon | Linux and Windows on Apple Silicon</a></li>
<li><a href="https://appleinsider.com/articles/26/12/22/aurora-silicon-beta-brings-linux-to-every-apple-silicon-generation">Aurora Silicon beta brings Linux to all Apple Silicon variants</a></li>
<li><a href="https://news.ycombinator.com/item?id=51006486">Linux on Apple Silicon M 1 - M 6 | Hacker News</a></li>

</ul>
</details>

**标签**: `#Linux`, `#Apple Silicon`, `#Aurora Silicon`, `#hardware support`, `#beta`

---

<a id="item-tech-news-7"></a>
### [Anthropic 公开 crypto-notes 密码学研究笔记仓库](https://github.com/anthropics/crypto-notes) ⭐️ 7.0/10

Anthropic 在 GitHub 上的 crypto-notes 仓库收录了大量密码学研究笔记，其中包括 Claude 尝试为密码学函数建立可验证下界的工作。评论中引用的一则定理称，存在 c&gt;0，使对足够大的 n，有一种公钥加密方案使用需 n 个门、破解需超过 n\(log n\)^c 个门；但评论同时指出，两者仅相差 log\(n\)^c 因子，这一强度对实际密码学而言仍太弱。仓库自带的 Markdown 索引较为简陋，社区成员已另行制作可检索的索引与摘要版本。

hackernews · madars · 12月22日 19:56 · [社区讨论](https://news.ycombinator.com/item?id=51012335)

**「背景：可验证下界与密码学研究笔记」** 该仓库收录的是与密码学研究相关的粗略笔记和阶段性想法，其中包括 Claude 尝试为密码函数寻找可验证下界的工作。密码学方案通常依赖“破解所需计算量远高于正常使用”这一类假设，但相关下界大多缺少可验证证明；评论中引用的示例只给出 n 与 n\(log n\)^c 之间的差距，尚不足以支撑实际密码应用。据外部报道，这批由 Claude 撰写的 222 篇笔记于 2026 年 12 月 22 日发布，且没有配套的官方公告或博客文章。

**「影响」** 对密码学研究者而言，该下界与实用安全性之间仍有 log\(n\)^c 的差距，因此这批笔记更适合作为可验证下界问题的研究记录，而不是现有密码方案安全性的依据。由于仓库自带索引信息有限，想要按关键词或全文查找笔记的使用者需要借助社区提供的第三方索引。

**「社区讨论」** samuelknight 引用的定理说明了可验证下界的思路，但他也指出其强度对实际密码学太弱；madars 表示仓库自带的索引 Markdown 很简陋，因此用 Gemini 另建了含全文的检索索引。alexcarterhq 也用 6.3 Astra 为 221 篇笔记中的 187 篇生成了摘要。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/anthropics/crypto-notes">GitHub - anthropics/ crypto - notes · GitHub</a></li>
<li><a href="https://news.bitcoin.com/market-updates/anthropics-claude-ignites-bitcoin-and-zcash-rally-with-quantum-research/">Anthropic ’s Claude Ignites Bitcoin and Zcash Rally With Quantum...</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#AI-assisted research`, `#Claude`, `#theoretical computer science`, `#open source`

---

<a id="item-tech-news-8"></a>
### [Git 2.98 发布：改善大仓库推送，并跳号为 3.0 铺路](https://blog.github.com/open-source/git/highlights-from-git-2-98/) ⭐️ 7.0/10

Git 2.98 已发布，包含 707 个非合并提交，重点改善向大型仓库推送以及通过 alternates 共享对象时的性能，并在 git history 中新增 squash 子命令。版本号从 2.56.1 直接跳至 2.98，用来提示 Git 3.0 临近；按现有计划，2.99 之后将推出 3.0，新仓库默认采用 SHA-256 和 reftable，从源码构建需要 Rust，但发布时间尚未确定。这些 3.0 变化仍是计划，并非 2.98 已实现的能力。

telegram · zaihuapd · 12月22日 05:53

**「背景」** Git 的 2.x 系列一直以递增的小版本号发布功能更新，而项目规划中的 Git 3.0 将让新仓库默认采用 SHA-256 哈希和 reftable 引用存储，并把 Rust 作为从源码构建的前置条件。按照目前的安排，2.99 之后才会发布 3.0，因此这次把版本号从 2.56.1 直接推到 2.98，是为了让版本序列在数字上逼近下一个大版本。Git 维护者 Junio Hamano 已宣布 2.98.0 发布，LWN 的报道提到该版本包含 161 人的贡献，其中 83 人是首次贡献者。

**「影响」** 使用大型仓库或 alternates 的团队可在 2.98 中直接获得推送和共享对象访问性能的改善；从源码构建 Git 的运维人员应把 Rust 工具链纳入未来 3.0 的迁移准备，但目前尚未实施这一要求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.github.com/open-source/git/highlights-from-git-2-98/">Highlights from Git 2 . 98 - The GitHub Blog</a></li>
<li><a href="https://lwn.net/Articles/1115628/">Git 2 . 98 .0 released [LWN.net]</a></li>

</ul>
</details>

**标签**: `#Git`, `#version control`, `#open source`, `#release`, `#performance`

---

<a id="item-tech-news-9"></a>
### [SemiAnalysis：内蒙古数据中心承诺容量约 34GW，已交付约 4GW](https://newsletter.semianalysis.com/p/chinas-west-texas-inside-inner-mongolias) ⭐️ 7.0/10

SemiAnalysis 报告估算，截至 11 月，内蒙古数据中心承诺容量约 34GW，其中乌兰察布约 25GW；全区已交付和在建设施的容量各约 4GW，并预计在运容量将在 2026 年至 2028 年间增至三倍。报告指出，当地发电量充足，但电力难以输送到园区，电力输送是扩张的主要瓶颈，预计 2027 年供电偏紧。在建的专用电力设施按规划可支撑 7.6GW 负载，仍不足以覆盖全部承诺容量。

telegram · zaihuapd · 12月22日 13:43

**「背景：承诺容量与实际交付」** SemiAnalysis 的估算来自其“中国数据中心模型”的自下而上统计，其口径把已拿到土地和电力指标、进入规划阶段的项目也计入“承诺容量”，因此承诺容量与本摘要所说的“已交付/在建”容量并不是同一量级的概念。作为对照，该机构此前估算乌兰察布在 2025 年的承诺容量约为 10GW，而截至 2026 年 11 月已升至约 25GW，其中仅约 2GW 建成、约 1.3GW 实际运行——同一地区的规划容量与实际可用算力之间存在明显落差。

**「影响」** 对于计划在内蒙古部署算力的运营商和租户而言，承诺或规划中的 34GW 并不等同于可立即使用的容量；如果专用电力设施只能支撑 7.6GW，项目上线进度将取决于电网接入和输电设施的建设进度，2027 年前后可能出现供电偏紧。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aiweekly.co/alerts/inner-mongolia-delivered-4gw-of-34gw-ai-datacenter-pipeline">Inner Mongolia Delivered 4GW of 34GW AI Datacenter Pipeline</a></li>
<li><a href="https://runtimewire.com/article/semianalysis-counts-about-4gw-of-inner-mongolia-s-estimated-34gw-data-center">SemiAnalysis counts about 4GW of Inner Mongolia’s estimated ...</a></li>

</ul>
</details>

**标签**: `#AI infrastructure`, `#data centers`, `#energy`, `#China`, `#SemiAnalysis`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [标普下调英伟达长期信用评级至 AA-，展望为负面](https://www.spglobal.com/ratings/en/regulatory/article/-/view/type/HTML/id/3679945) ⭐️ 7.0/10

标普全球评级 12 月 22 日将英伟达长期发行人信用评级从 AA 下调一档至 AA-，展望为负面，理由包括内部控制重大缺陷、高管监督不足和持续进行的调查。标普称，英伟达业务和财务基本面依然强劲，但潜在的出口管制违规和相关调查带来了信用下行风险；如果调查结果显示公司声誉或业务前景严重受损，评级可能再次下调。

telegram · zaihuapd · 12月23日 01:43

**「背景」** 11 月 25 日，标普已将英伟达的 AA 发行人信用评级及高级无抵押债券评级列入“负面观察名单”，即提示未来可能下调；此次降级正是这一观察的后续结果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.spglobal.com/ratings/en/regulatory/article/-/view/type/HTML/id/3667832">NVIDIA Corp. &#x27;AA&#x27; Ratings Placed On CreditWatch N | S&amp;P ...</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#credit rating`, `#corporate governance`, `#export controls`, `#S&amp;P Global Ratings`

---