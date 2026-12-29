---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

> 从 35 条内容中筛选出 12 条重要资讯。

---

**科技新闻**
1. [OpenSSH 10.7：大量安全修复并初步回应经典密码学风险](#item-tech-news-1) ⭐️ 8.0/10
2. [CCC 演讲：破解 Starlink 用户终端](#item-tech-news-2) ⭐️ 8.0/10
3. [Ansible Galaxy 官方仓库被曝遭入侵，下载内容需校验](#item-tech-news-3) ⭐️ 8.0/10
4. [Cacti 严重漏洞：特定 nginx 配置下可免登录创建管理员账户](#item-tech-news-4) ⭐️ 8.0/10
5. [Linux man-pages 项目因缺乏资金停止维护](#item-tech-news-5) ⭐️ 7.0/10
6. [莫里斯蠕虫原始源码 38 年后据称寻回](#item-tech-news-6) ⭐️ 7.0/10
7. [Claymation：Three.js 浏览器黏土定格动画工具](#item-tech-news-7) ⭐️ 7.0/10
8. [中国发现针对 Windows AI 开发环境的挖矿窃密木马](#item-tech-news-8) ⭐️ 7.0/10
9. [中国首部人工智能法草案提请全国人大常委会初次审议](#item-tech-news-9) ⭐️ 7.0/10

**科技博客**
1. [vLLM-Omni 零日支持 482B MoE 扩散模型 MAGI-2](#item-tech-blog-1) ⭐️ 8.0/10
2. [vime v0.4.0：RL 训练与权重同步的系统优化](#item-tech-blog-2) ⭐️ 7.0/10

**财经新闻**
1. [CNBC 年终盘点：2026 年市场在 AI、伊朗战争与加息中波动](#item-finance-news-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenSSH 10.7：大量安全修复并初步回应经典密码学风险](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 发布。发布说明称，此次包含数量空前的缺陷修复，其中部分具有安全影响；在 10.6 到 10.7 之间的约 2.5 个月里，提交的变更数量超过了 2025 年全年。该版本也是 OpenSSH 项目对经典密码学日益增长的不确定性作出的初步回应，尤其针对有限域密码学和 256 位素数域椭圆曲线密码学，但现有材料没有说明完整的迁移方案或是否已经完成。

hackernews · hellcow · 12月28日 13:41 · [社区讨论](https://news.ycombinator.com/item?id=51087429)

**「背景」** 椭圆曲线密码学（ECC）是一种基于有限域上椭圆曲线代数结构的公钥密码方法，而 OpenSSH 的密钥交换与认证涉及有限域密码学和 256 位素数域上的 ECC。OpenSSH 10.7 的发布说明将该版本定位为项目对传统密码学——尤其是有限域密码学和 256 位素数域 ECC——不确定性上升的初步回应。

**「部署影响」** 运行 OpenSSH 的服务器与客户端应尽快升级到 10.7 并核对相关安全修复，因为发布说明称此次修复数量空前且部分具有安全影响，10.6 到 10.7 之间 2.5 个月的提交量已超过 2025 年全年。该版本同时是项目对经典密码学（尤其是素域 256 位有限域与椭圆曲线）不确定性担忧的初步回应，说明仍只提供传统算法的主机后续可能面临兼容性调整；OpenSSH 自 10.1 起就会对未提供 mlkem768x25519-sha256 等后量子密钥协商算法的服务器给出警告，管理员可据此检查服务端配置。评论者还提到该版本在这一层放弃了压缩，依赖此行为的部署在升级前应先验证。

**「社区讨论」** 有评论者欢迎在该层移除压缩，认为这更符合关注点分离，也减少了由此带来的密码学风险。另有评论者提到 Ubuntu 24.04 提供早期后量子预览 PPA，其中 openssh-pq 目前为 10.6p2，并询问在更多场景转回 ECDSA 后，nonce 重用和系统随机数初始化是否仍需明确的运维指引。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Elliptic-curve_cryptography">Elliptic - curve cryptography - Wikipedia</a></li>
<li><a href="https://www.openssh.org/txt/release-10.7">openssh .org/txt/ release - 10 . 7</a></li>
<li><a href="https://www.openssh.org/pq.html">OpenSSH: Post-Quantum Cryptography</a></li>

</ul>
</details>

**标签**: `#OpenSSH`, `#security fixes`, `#post-quantum cryptography`, `#elliptic curve cryptography`, `#open source`

---

<a id="item-tech-news-2"></a>
### [CCC 演讲：破解 Starlink 用户终端](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 8.0/10

在 CCC 大会上，一场题为《A SpaceX Odyssey: Hacking the Starlink User Terminal》的演讲介绍了针对 SpaceX Starlink 用户终端的安全研究。社区评论称，研究人员报告漏洞后，SpaceX 在同一天修复了 TFTP 守护进程，并支付 10 万美元、邀请两名学生前往雷德蒙德，以 PAC、MDWE 和 seccomp 加固其余软件栈。上述厂商响应细节来自评论者转述，现有演讲元数据并未独立确认。

hackernews · ersinesen · 12月28日 13:07 · [社区讨论](https://news.ycombinator.com/item?id=51086990)

**「背景」** Starlink 用户终端（俗称 Dish）是接入卫星星座的入口，SpaceX 因此为其设置了多层防护，包括用签名固件实现 Secure Boot，以防未授权软件加载。此次 CCC 演讲讨论的正是如何在这一防护体系下攻破该终端。

**「暴露条件与加固重点」** 外部技术简报指出，相关利用需要攻击者先获得对 Starlink 用户终端的直接网络访问，例如通过以太网或处于旁路模式的路由器；因此受影响用户应避免将终端接口暴露给不受信网络，并关注厂商对 TFTP 等服务的修复与加固。社区评论称 SpaceX 当天修复了 TFTP 守护进程并推进 PAC、MDWE、seccomp 加固，但该说法仍应以官方公告或演讲录像核实。

**「社区讨论」** 有评论者称赞 SpaceX 的响应速度，并将其与多数 IoT 和路由器厂商拖延数月才回复的做法对比；另一人则质疑为何向 SpaceX 而非乌克兰方面披露。还有评论者指出，演讲视频约 34:30 处提到 SpaceX 在同一个日历日内修复了 TFTP 守护进程。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://media.ccc.de/v/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal">A SpaceX Odyssey : Hacking the Starlink User Terminal</a></li>
<li><a href="https://gerfalk.com/briefs/hacking-the-starlink-user-terminal/">Hacking the Starlink User Terminal · Gerfalk</a></li>

</ul>
</details>

**标签**: `#security research`, `#hardware hacking`, `#Starlink`, `#vulnerability disclosure`, `#embedded security`

---

<a id="item-tech-news-3"></a>
### [Ansible Galaxy 官方仓库被曝遭入侵，下载内容需校验](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

据 lava.security 的博文报告，Ansible 的官方 Galaxy 仓库发生重大入侵，攻击发生于 12 月 7 日。博文建议，自该日起直接或经由镜像、缓存下载过 collections 的组织校验内容完整性。目前公开材料未说明受影响包的数量、攻击路径或官方确认的完整范围，因此事件的实际规模和受影响资产仍不明确。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**「背景」** Ansible Galaxy 是 Ansible 生态的官方仓库，用户、CI/CD 流水线和内部镜像通常从中获取 collections 与 roles。LAVA 的公告称入侵发生在 2026 年 12 月 7 日，并建议排查此后通过直连、镜像、缓存或代理下载的内容。

**「影响与应对」** 对于自 12 月 7 日以来直接或经镜像、缓存获取 Ansible 集合与角色的组织，直接影响是必须核验已安装内容的完整性、版本与来源，而不能仅凭注册表的信任状态判断安全；Galaxy 下线也意味着依赖在线拉取的安装与发布流程需暂时改用离线副本或可用的本地缓存。

**「社区讨论」** 有评论者引用报告称，自 12 月 7 日以来从 Galaxy 直接或经镜像、缓存下载过 collections 的组织应校验完整性，并在 Ansible 论坛交叉发布了检查已安装 collections 与 roles 及其版本、路径、来源和日期的指引。另有评论者认为包管理器仓库当前风险最高，也有人建议把自托管服务收回 VPN 以缩小暴露面；这些属于社区建议而非已确认事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>
<li><a href="https://www.stephane-robert.info/en/post/ansible-galaxy-compromised/">Ansible Galaxy breach: what we know and how to check your ...</a></li>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible’s Official Registry | LAVA</a></li>
<li><a href="https://insight.tmcnet.com/insight/security-incident-keeps-ansible-galaxy-offline-delays-releases-698822">Security Incident Keeps Ansible Galaxy Offline, Delays ...</a></li>

</ul>
</details>

**标签**: `#supply-chain security`, `#Ansible Galaxy`, `#open-source security`, `#package registries`, `#incident response`

---

<a id="item-tech-news-4"></a>
### [Cacti 严重漏洞：特定 nginx 配置下可免登录创建管理员账户](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

Cacti 网络监控工具被曝出一处严重漏洞：当 nginx 未先检查文件是否存在便将请求交给 PHP-FPM 时，攻击者无需登录即可创建永久性的管理员账户。公告将该漏洞编号列为 1.2.0 至 1.2.31，CVSS 评分 9.8，目前尚无修复版本，且概念验证代码已经公开；漏洞以 GHSA-qpc4-4j9q-wc9g 跟踪，暂无 CVE 编号。研究人员称已在实验室复现，并发现三种配置可阻止攻击，目前没有确认的在野攻击。

telegram · zaihuapd · 12月28日 13:57

**「背景」** Cacti 是开源网络监控平台，其 Web 管理界面可通过 nginx 将 PHP 请求转交给 PHP-FPM 运行。GitHub 安全公告 GHSA-qpc4-4j9q-wc9g 指出，当 nginx 未先检查目标文件是否存在就直接把请求交给 PHP-FPM 时，未登录用户便可能借此创建管理员账户；该问题仅在这一部署配置下成立。

**「影响与缓解」** 受影响且采用此类 nginx 与 PHP-FPM 配置的运维人员应在修复发布前限制访问，为处理 PHP 请求的 location 添加文件是否存在检查，或设置 cgi.fix\_pathinfo=0。公告还建议审查现有 Cacti 账户与 SNMP 字符串，因为该漏洞可被用于创建持久化管理员账户。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://privatebyte.com/blog/cacti-ghsa-qpc4-4j9q-wc9g-nginx-php-fpm-auth-bypass-fix">Cacti GHSA-qpc4-4j9q-wc9g (CVSS 9.8): Nginx Bypass Fix</a></li>
<li><a href="https://github.com/Cacti/cacti/security/advisories/GHSA-qpc4-4j9q-wc9g">Cacti 1.2.31 and develop: a stranger without a login creates ...</a></li>

</ul>
</details>

**标签**: `#security-vulnerability`, `#Cacti`, `#nginx`, `#PHP-FPM`, `#CVSS-9.8`

---

<a id="item-tech-news-5"></a>
### [Linux man-pages 项目因缺乏资金停止维护](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 7.0/10

据报道，Linux man-pages 项目因缺乏资金已不再有人维护，这套 Linux 系统中常用的核心手册页将失去持续更新。由于没有可直接核验的原始邮件正文，具体停更时间、影响范围及后续接替安排尚不明确；依赖 man 页查阅系统调用、接口和配置语义的开发者，可能需要面对文档滞后于内核与用户态变化的风险。

hackernews · LawnGnome · 12月28日 20:16 · [社区讨论](https://news.ycombinator.com/item?id=51093501)

**「背景」** Linux man-pages 是 Linux 系统接口的核心文档集合。社区讨论提到，Michael Kerrisk 曾在 2004 至 2021 年长期维护该项目，之后才交接给继任者。近两年，Alejandro Colomar 依靠企业赞助协议维护 man-pages 和 shadow 项目；相关报道显示，赞助方已从五家降至三家，资金已不足以覆盖这项工作。

**「影响」** 依赖手册页开发系统软件或排查内核行为的用户和发行版维护者，今后可能面对与当前内核版本不一致的文档，需要更多依赖上游源码、邮件列表和发行版自行维护的补丁；现有材料也未显示明确的接替维护者或新的资金安排。

**「社区讨论」** 评论者怀念 Michael Kerrisk 在 2004 至 2021 年担任维护者期间的高质量编辑，并认为继任者退出是重大损失。也有评论称文档写作岗位正受到 AI 冲击，而实际使用 Claude 生成文档的开发者表示，结果需要大量人工指导，且质量参差。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://technewsreel.com/software-and-development/linux-man-pages-maintenance-suspended-indefinitely-over-funding-shortfall">Linux man-pages maintenance suspended indefinitely over ...</a></li>
<li><a href="https://www.startuphub.ai/ai-news/technology/2026/man-pages-dies-of-a-funding-model-not-neglect">Man-pages dies of a funding model, not neglect | StartupHub.ai</a></li>

</ul>
</details>

**标签**: `#Linux`, `#open source`, `#documentation`, `#software maintenance`, `#funding`

---

<a id="item-tech-news-6"></a>
### [莫里斯蠕虫原始源码 38 年后据称寻回](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 7.0/10

据 Stratosphere IPS 的一篇博文，莫里斯蠕虫（Morris Worm）的原始源代码在 38 年后被找回，面向希望研究早期互联网恶意软件及数字存档的读者。该文将此事描述为一次历史溯源与保存行动，但现有材料并未独立证实代码的完整性和最初的保管链。社区讨论进一步追问作者是否联系过罗伯特·T·莫里斯（Robert T. Morris），以及为何档案来源不能公开。

hackernews · WaluigiBSOD · 12月28日 22:13 · [社区讨论](https://news.ycombinator.com/item?id=51095312)

**「背景」** 莫里斯蠕虫是 1988 年 11 月 2 日出现的自复制程序，感染运行 4.2 和 4.3 版 Berkeley UNIX 的 VAX 计算机与 SUN-3 工作站，是早期互联网蠕虫事件的代表。制造该蠕虫的罗伯特·莫里斯后来成为首名依据美国《计算机欺诈与滥用法》被定罪的人。

**「影响」** 对研究 1988 年蠕虫传播机制及早期安全事件响应的研究者而言，若这份源码可核验并可供查阅，它将提供直接的一手材料；但关于来源、完整性和授权的争议意味着，使用前仍需审查存档条目及其授权说明。

**「社区讨论」** 有评论者指出，原文列出 30 多名与蠕虫分析相关的人，却明显没有罗伯特·T·莫里斯，因而质疑作者是否联系过他，并追问为何不能披露档案来源；也有人询问是否向相关三字母缩写机构提交过《信息自由法》（FOIA）申请。另有评论者贴出了 Internet Archive 上的源码发布条目，供读者自行核对。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Morris_worm">Morris worm - Wikipedia</a></li>
<li><a href="https://alumni.cornell.edu/cornellians/morris-worm/">The ‘ Morris Worm ’: A Notorious Chapter of the Internet ’s Infancy...</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#malware history`, `#source code preservation`, `#Morris Worm`, `#internet history`

---

<a id="item-tech-news-7"></a>
### [Claymation：Three.js 浏览器黏土定格动画工具](https://github.com/fournarin/claymation) ⭐️ 7.0/10

开源项目 Claymation 提供一个基于 Three.js 的浏览器工具，用于制作黏土定格动画风格的逐帧动画。该项目在 Hacker News 上获得 720 分和 121 条评论，被描述为面向创意编程和网页图形开发者的制作工具，而非新发布的行业标准或研究成果。

hackernews · \_doctor\_love · 12月28日 16:52 · [社区讨论](https://news.ycombinator.com/item?id=51090336)

**「背景」** 黏土动画（claymation，也称橡皮泥动画）是定格动画的一种形式，靠逐帧摆弄可塑黏土并拍摄、再连续播放来产生运动效果。按该项目的页面说明，它以每秒十二个姿态的节奏逐帧生成画面；社区评论中“画面太完美、缺少手工各帧之间的材质差异”的反馈，正是针对这种逐帧风格与传统手工黏土动画之间的差别。

**「影响」** 对于想尝试定格动画的网页开发者和爱好者，Claymation 提供了一条在浏览器内绘制和预览的路径；社区评论中的家长反馈称孩子可以直接上手使用。来源未提供受支持的浏览器、导出格式或性能数据，实际制作流程和兼容性仍需查阅项目文档。

**「社区讨论」** 有评论者称其黏土绘制界面的用户体验“非常令人愉悦”，并提到孩子很喜欢使用，之后还去玩了真实黏土；另一位评论者则认为动画过于完美，更像黏土风格的定格动画，缺少真人逐帧操作带来的材质差异，因此略显“诡异”。技术讨论中，pmorita 指出 recipe.js 的表面痕迹调用 pair\(p\[2\], 0\)，在以 24 位打包 x/y 坐标的格式中每个采样浪费了 12 位。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Claymation">Claymation - Wikipedia</a></li>
<li><a href="https://github.com/fournarin/claymation">GitHub - fournarin / claymation : Draw something and it comes alive in...</a></li>

</ul>
</details>

**标签**: `#Three.js`, `#WebGL`, `#creative coding`, `#open source`, `#stop-motion animation`

---

<a id="item-tech-news-8"></a>
### [中国发现针对 Windows AI 开发环境的挖矿窃密木马](https://www.chinanews.com.cn/gn/2026/12-28/10755870.shtml) ⭐️ 7.0/10

中国国家计算机病毒应急处理中心（CVERC）等机构近日通报，境内发现一款针对 Windows 平台人工智能开发环境的木马病毒。该病毒伪装成 Windows 系统服务长期驻留后台，通过延时休眠、反调试等手段规避检测，并调用 CPU 和 GPU 算力挖矿，可运行 7 款挖矿程序、覆盖 30 余个币种。该病毒还会窃取 Claude Code、Cursor IDE 等 AI 编程助手，以及 Telegram、Discord 等即时通信软件和 18 款浏览器中保存的登录凭据。目前公开报道只转述了该机构的技术分析要点，未提供 IoC（入侵指标）或清除指引。

telegram · zaihuapd · 12月28日 06:00

**「背景」** AI 编程助手通常把登录凭据保存在本地，一旦开发机被入侵，这些凭据就会和浏览器、即时通信软件中保存的密码一样，成为窃取目标；而伪装成 Windows 系统服务并配合延时休眠、反调试，是恶意软件在后台长期驻留、规避排查的常见手法。此次预警由国家计算机病毒应急处理中心与计算机病毒防治技术国家工程实验室依托国家计算机病毒协同分析平台对外发布。

**「影响」** 对于在 Windows 上使用 Claude Code、Cursor IDE 等 AI 编程助手的开发者，保存在这些工具及 18 款浏览器中的账号凭据是该木马窃取的目标，其失窃可能导致敏感信息泄露与算力被盗用。由于通报描述的是病毒行为特征而非具体样本指标，用户暂时无法仅凭该通报自查是否已被感染，需要依赖终端安全软件或厂商后续通告。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cverc.org.cn/head/zhaiyao/news20261228-fhxmmbd.htm">信息安全摘要 - cverc.org.cn</a></li>
<li><a href="https://cn.chinadaily.com.cn/a/202612/28/WS6b31f9c9e4b0e14252fd38fd.html">我国境内发现针对人工智能开发环境的木马病毒 - 中国日报网</a></li>

</ul>
</details>

**标签**: `#malware-security`, `#AI-coding-assistants`, `#credential-theft`, `#cryptomining`, `#Windows`

---

<a id="item-tech-news-9"></a>
### [中国首部人工智能法草案提请全国人大常委会初次审议](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 7.0/10

《中华人民共和国人工智能法（草案）》12 月 28 日提请十四届全国人大常委会第二十六次会议初次审议，这是中国首部人工智能领域综合性法律。草案共 6 章 81 条，就人工智能发展、治理和国际合作等作出规定，并为各行业应用发展预留制度空间。草案明确统筹发展和安全，要求建立人工智能协调机制，构建覆盖全生命周期的安全风险防治体系，并建立分级分类治理机制和动态适应的监管体系；对不履行安全义务、导致安全风险或严重后果的行为，草案也明确了法律责任。目前草案仅进入初次审议阶段，条文细节、具体义务和通过时间尚未公布。

telegram · zaihuapd · 12月28日 08:18

**「立法背景」** 据俄卫星通讯社中文网报道，人工智能法被定位为中国人工智能领域的基础性、综合性立法，此次由十四届全国人大常委会第二十六次会议进行初次审议。

**「对企业的现实影响」** 由于草案仅处于全国人大常委会初次审议阶段，尚未通过或生效，其规定的分级分类治理、全生命周期安全风险防治以及不履行安全义务的法律责任目前均不构成企业需要立即遵守的合规义务。新华社报道将该法定位为人工智能领域“基础性、综合性”立法，并强调“自主创新、应用牵引、生态协同、开放共赢”的取向，这意味着后续审议中具体的安全义务、风险分级门槛和施行时间仍可能调整，相关企业应以正式通过后的文本为准安排合规准备。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://sputniknews.cn/20261228/1074846501.html">中 国 人 工 智 能 法 草 案 首 次 提请 全 国 人 大常委会 审 议 - 2026年12月28...</a></li>
<li><a href="https://news.cctv.cn/2026/12/28/ARTIHRWoQyO0oz5pe6TTRxUA261228.shtml">人工智能法草案提请全国人大常委会会议初次审议</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#China`, `#AI governance`, `#policy`, `#legislation`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM-Omni 零日支持 482B MoE 扩散模型 MAGI-2](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** Sand.ai 的 MAGI-2 是 482.26B 参数的扩散 Transformer，同时生成视频与立体声，其中 463.86B 为路由专家；36 个 MoE 层的 BF16 专家权重合计 864 GiB，单卡显然放不下。vLLM-Omni 的零日支持重点解决专家切分、精度以及显存与延迟之间的权衡问题。

**「方案」** 模型中间 36 层采用多头隐式 MoE：16 个路由头各自从 256 个专家中选 8 个，每个 token 激活 128/4,096 个专家。vLLM-Omni 按路由头切分专家，配合 8 路 Ulysses，每个 worker 持有 2 个头共 512 个专家，并把 all-to-all 放在专家选择之前和归约之后，使每 token 每头每方向只需传输一个 512 维向量。在 B300 上，FlashInfer BF16 峰值显存为 173.42 GiB，MXFP8 为 114.73 GiB，NVFP4 为 89.41 GiB（降幅 48.4%），而同一个 10 秒 café 请求耗时都落在 111–114 秒之间；作者说明每种配置只测一次，并不认为 1.78 秒的提升可复现，且 NVFP4 的平均 RGB 误差（0–255）为 7.23，音频与口型质量未做评估。注意力侧的 Sol-Attn 在 93,795 token 合成输入上于 RTX PRO 6000 与 RTX 5090 分别取得 3.55× 与 3.31× 单算子加速；Ascend 950 上则使用 MindIE-SD 的 EagleQBSA 块稀疏注意力与融合 MHMoE。

**「启示」** 作者认为，专家切分、量化与块稀疏注意力的组合让 482B 级 MoE 扩散模型能在有限 GPU 上实用化；但作者同时强调这些加速选项都会改变输出，需按场景权衡。

**标签**: `#MoE diffusion`, `#expert parallelism`, `#quantization`, `#inference performance`, `#GPU memory`

---

<a id="item-tech-blog-2"></a>
### [vime v0.4.0：RL 训练与权重同步的系统优化](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 7.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** 在 vLLM 上做强化学习训练时，rollout 与策略更新需要并行；集群扩大后单 worker 调度成为瓶颈，每次更新后的全量权重同步与 KV 缓存清空代价高昂，训练端和 rollout 端的概率偏差也难以排查。

**「方案」** vime v0.4.0 将请求调度、打分和样本过滤分散到 Ray 节点，由全局调度器组装训练批次；PipelineRL 在权重同步时暂停解码并保留 KV 缓存，避免长响应重算前缀。作者在 2×16 NPU 上运行 Qwen3.5-35B-A3B 的 GRPO，单步 rollout 从 451.65 秒降至 383.24 秒（−15.15%），端到端吞吐提升 19.22%。

权重同步接入 vLLM 原生 Weight Transfer 框架，以 HTTP 协调、独立传输引擎搬运张量；稀疏增量方案用快照逐位比较，只发送变化值和索引。Qwen3-30B-A3B 的三次更新平均负载从 56.87 GiB 降至 0.38 GiB（−99.33%），同步时间从 31.63 秒降至 12.58 秒（−60.2%），并与完整 checkpoint 验证输出一致；当前未启用打包，作者认为仍有优化空间。

在线投机解码让 DSpark 和 EAGLE3 草稿模型利用 Actor 旧 logprob 阶段的特征持续训练并热更新至推理引擎。8 GPU 的 30 轮 GRPO 测试中，DSpark 把 rollout 从 93.1 秒降至 46.0 秒（2.02×），完整步时从 178.3 秒降至 147.0 秒（1.21×）；在线更新相对冻结草稿的接受率优势随训练扩大。

此外，Weight Checker 校验首次同步、Trace Replay 定位概率分歧，并加入请求续跑、引擎恢复与 checkpoint 回滚；加速器接口扩展至 Ascend NPU 和 AMD ROCm。

**「启示」** 作者认为，异步调度、稀疏增量同步与在线草稿适应共同缓解了 RL 训练中的吞吐瓶颈、同步开销和训练-rollout 偏差；统一的加速器接口让同一套工作流可跨硬件复用，而稀疏同步打包等仍是后续优化方向。

**标签**: `#RL training systems`, `#vLLM`, `#speculative decoding`, `#weight synchronization`, `#distributed inference`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [CNBC 年终盘点：2026 年市场在 AI、伊朗战争与加息中波动](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html) ⭐️ 8.0/10

CNBC 在 12 月 28 日的年终回顾中指出，2026 年华尔街围绕人工智能投资、伊朗战争和利率上升剧烈波动：标普 500 指数从 3 月低点上涨超过 20%，于 10 月 6 日收于 7,818.93 点的纪录高位，随后在 11 月明显下跌。

rss · CNBC Finance · 12月28日 17:31

**「背景」** 这一年货币政策转向收紧：美联储在 9 月实施自 2023 年以来的首次加息，并在 12 月再次加息，将基准利率区间上调至 4.00%至 4.25%，原因是通胀仍高于 2%的目标。

**「影响」** 伊朗战争令全球重要石油运输通道霍尔木兹海峡的航运量自开战至 12 月 20 日下降近 96%，美国汽油均价在圣诞前夜为每加仑 3.35 美元，仍比一年前高 50 美分（AAA 数据），意味着驾车家庭面临更高的燃油成本。

**标签**: `#US equities`, `#AI investment`, `#Federal Reserve`, `#Oil shock`, `#Bitcoin`

---