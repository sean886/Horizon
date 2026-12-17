---
layout: default
title: "Horizon Summary: 2026-12-17 (ZH)"
date: 2026-12-17
lang: zh
---

> 从 40 条内容中筛选出 9 条重要资讯。

---

**科技新闻**
1. [iOS 摄像头权限绕过漏洞 CVE-2026-86990 已修复](#item-tech-news-1) ⭐️ 8.0/10
2. [美国四州总检察长起诉多家 AI 公司](#item-tech-news-2) ⭐️ 8.0/10
3. [Oracle XML DB 修复潜伏 24 年的 Oracle24Shell 漏洞](#item-tech-news-3) ⭐️ 8.0/10
4. [吉林大学两团队观测到 270K 以上氢基超导](#item-tech-news-4) ⭐️ 8.0/10
5. [AI 解题能力挑战问题解决研究](#item-tech-news-5) ⭐️ 7.0/10
6. [Redis 确认遭入侵：26 个客户数据库的 8.4 MB 备份被窃取](#item-tech-news-6) ⭐️ 7.0/10
7. [谷歌推出 Gemini Titanium 网络安全防御模型](#item-tech-news-7) ⭐️ 7.0/10
8. [谷歌发布 Gemini Live 1 与 Gemini Live Duplex 1](#item-tech-news-8) ⭐️ 7.0/10
9. [小米论文入选 IEDM 2026：U6G 低压 GaN 功放](#item-tech-news-9) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [iOS 摄像头权限绕过漏洞 CVE-2026-86990 已修复](https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/) ⭐️ 8.0/10

一则安全披露称，在 iOS 上点击“不允许”后，应用仍可能访问摄像头，漏洞编号为 CVE-2026-86990；该问题的修复已随 Apple 各平台更新发布。现有材料未给出漏洞的具体触发方式或完整受影响范围，因此无法据此确认哪些设备或系统版本仍然暴露。

hackernews · MrFinch · 12月16日 19:19 · [社区讨论](https://news.ycombinator.com/item?id=50924548)

**「背景」** 在 iOS 中，应用访问摄像头通常需要用户授权，使用期间屏幕会显示绿点提示。Apple 在 2026 年 11 月的 Security Research 文章中介绍，Secure Exclaves 被用于保护 iPhone 18 Pro、iPhone 18 Pro Max 和 iPhone Duo 的相机与麦克风屏幕指示器；该文章仅将这些机型列为采用这一指示器保护机制的设备。

**「影响」** 依赖“不允许”提示来阻止摄像头访问的用户应安装 Apple 已发布的修复更新；在修复部署前，单次拒绝授权不足以可靠阻断访问。

**「社区讨论」** 评论中，一位自称曾任职于 Apple FaceTime 团队的参与者称，摄像头绿灯的显示权限曾由使用摄像头的应用掌握，并称给 Camera 设置使用时限后绿灯仍会出现；另一位评论者则称目前似乎只有 iPhone 18 和 Duo 通过 Secure Enclave 强制该指示灯，这些说法尚未在给定材料中得到独立验证。另有评论者引述原文列出 2026 年 10 月 26 日发布的修复版本（iOS/iPadOS 27.2、26.7.2、18.7.11，macOS 27.2、26.7.2，visionOS 27.2），并认为这些版本应更醒目；也有用户报告点击“不允许”后仍被打开 Amazon 应用。

<details><summary>参考链接</summary>
<ul>
<li>Secure Exclaves and Ambient Sensing - Apple Security Research</li>
<li>How Apple&#x27;s Secure Exclaves protect your camera and mic</li>
<li>Apple Reveals How Secure Exclaves Shield Camera and Microphone Data | Tech Bytes</li>

</ul>
</details>

**标签**: `#iOS security`, `#camera permissions`, `#privacy`, `#CVE`, `#Apple platforms`

---

<a id="item-tech-news-2"></a>
### [美国四州总检察长起诉多家 AI 公司](https://www.cnbc.com/2026/12/16/four-states-sue-anthropic-openai-meta-spacex-over-safety-concerns.html) ⭐️ 8.0/10

美国罗德岛、肯塔基、新墨西哥、新罕布什尔四州总检察长周三在罗德岛联邦地区法院起诉 Anthropic、OpenAI、Meta、SpaceX、Alphabet，以及阿里巴巴、DeepSeek、月之暗面、智谱等中美 AI 公司，指控它们竞相开发更先进模型，却未妥善处理既有安全问题。四州请求法院强制独立安全监管、认定公司须为模型造成的损害担责并保护举报人。他们还申请初步禁令，要求在美国公司“证明其系统足够安全”前，禁止其训练或发布前沿模型。目前诉讼结果尚不明确。

telegram · zaihuapd · 12月16日 15:33

**「背景」** 在现行做法下，前沿模型的安全评估在很大程度上由开发企业自行完成，监管争议的焦点也因此落在是否应在训练和发布前引入独立审查。四州总检察长在诉状中主张，企业不能充当自己的安全检查员，竞争压力也不能成为忽视既有安全问题的理由。

**「影响」** 若法院批准初步禁令，Anthropic、OpenAI、Meta、SpaceX 和 Alphabet 在证明其系统足够安全前，将面临前沿模型训练或发布被暂停的风险；四州的请求同时要求法院介入模型损害责任和举报人保护问题。

**标签**: `#AI regulation`, `#litigation`, `#AI safety`, `#frontier models`, `#policy`

---

<a id="item-tech-news-3"></a>
### [Oracle XML DB 修复潜伏 24 年的 Oracle24Shell 漏洞](https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html) ⭐️ 8.0/10

Oracle 在 12 月关键补丁更新中修复了 Oracle XML DB 组件的高危漏洞 CVE-2026-127507（代号 Oracle24Shell），该漏洞潜伏约 24 年，CVSS 评分为 9.8。漏洞源于解析 HTTP 认证头时的整数下溢导致的越界写，未认证攻击者可经网络在服务器上执行系统命令；除常规 Web 接口外，还可通过默认 1521 端口的数据库监听器触发，并且不会留下常规登录失败审计记录。受影响版本包括 19.3 至 19.32、21.3 至 21.24 以及 23.4.0 至 23.26.3（含 Free 版）；Oracle 要求 19c 和 23ai 分别升级到 19.33、23.26.4 及以上，21c 需安装 12 月补丁。目前暂未发现明确在野利用，但已有技术分析和第三方利用代码流出。

telegram · zaihuapd · 12月16日 16:25

**「背景」** Oracle XML DB 是 Oracle Database 内置的 XML 数据存储与 HTTP 访问组件，相关接口可随数据库暴露；1521 端口则是数据库监听器的默认端口。这意味着该漏洞不仅影响专门开放 Web 接口的部署，也可能影响仅暴露默认监听器的数据库实例。

**「影响与处置」** 管理员需要尽快升级到修复版本，因为攻击无需认证且不会留下常规登录失败记录，仅靠此类日志难以发现攻击尝试；同时建议将 1521 端口的访问范围收紧到必要主机。已停止支持的 9.2、10.2 等老版本存在同源底层缺陷且不再获得常规补丁，只能升级到受支持版本或严格限制网络访问。

**标签**: `#Oracle Database`, `#vulnerability`, `#CVE-2026-127507`, `#remote code execution`, `#security patch`

---

<a id="item-tech-news-4"></a>
### [吉林大学两团队观测到 270K 以上氢基超导](https://www.xinhuanet.com/20261217/2eee38d54bd64f7abce21375099ad03b/c.html?hl=zh-CN) ⭐️ 8.0/10

吉林大学物理学院刘广韬和黄晓丽两个团队分别独立在高压氢基超导材料中观测到 270K 及以上的超导转变，两篇论文同期发表于《自然》。刘广韬团队依据马琰铭院士的设计思路和刘寒雨教授的理论预测，在高压下制备出笼型富氢化合物 LaSc₂H₂₄，并在十余组样品中重复观测到 270K 以上超导转变。黄晓丽团队则证实立方结构 La-Sc-H 体系在高压下也可实现 270K 及以上超导转变，并通过氢氘同位素替换使转变温度降低约 72K，以验证氢原子振动的关键作用。

telegram · zaihuapd · 12月17日 00:46

**「研究背景」** 氢基超导材料通常需要在极端高压下才能稳定，其超导转变温度与氢原子的晶格振动密切相关，因此氢氘同位素替换常被用来检验氢振动是否参与超导配对。此前，马琰铭团队提出设计思路，刘寒雨团队完成理论预测，为在高压下制备笼型富氢化合物 LaSc₂H₂₄ 提供了候选结构。

**「应用约束」** 两项结果均在高压条件下获得，因此这类材料距离常压器件应用仍受压力条件限制；氢氘同位素替换实验为后续探索更高温超导材料提供了调节氢原子振动的筛选思路。

**标签**: `#Superconductivity`, `#Materials Science`, `#High-Pressure Physics`, `#Research Breakthrough`, `#Nature`

---

<a id="item-tech-news-5"></a>
### [AI 解题能力挑战问题解决研究](https://www.fast.ai/posts/2026-12-09-problem-finding/) ⭐️ 7.0/10

这篇 fast.ai 分析文章认为，AI 解决表述明确、边界清晰问题的能力，正在挑战数十年来关于有效解题的研究与教学假设。文章强调，识别正确的问题仍是人类持续承担的角色，并据此讨论软件工程、设计教育及研究方法。该文是观点与分析，并未发布新模型、产品或实测结果。

hackernews · eigenBasis · 12月16日 16:23 · [社区讨论](https://news.ycombinator.com/item?id=50921804)

**「背景：问题发现研究」** 文章所讨论的“先找对问题”在研究中早有渊源：Getzels 曾考察艺术领域的问题发现（problem finding），而他与 Csikszentmihalyi 的纵向研究《The Creative Vision》于 1976 年出版。这一研究传统把“发现问题”作为独立于解题的环节加以考察，为理解当前关于 AI 与问题解决的争论提供了概念背景。

**「对实践者的影响」** 对软件与 AI 从业者而言，文章提示使用 AI 时要把更多精力放在问题定义、约束澄清和假设验证上，而不能预设模型会自行找出正确问题。

**「社区讨论」** 评论区的关键争论之一是文章标题是否准确：gavmor 认为正文实际在说现有 AI 的构建和使用方式忽视了数十年研究，而非 AI 推翻了这些研究。iainmerrick 和 here\_to\_learn 则从使用经验出发，认为 AI 在人类指导下能处理复杂软件问题，但不应期待它完全自主识别问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.jstor.org/stable/3331755">PROBLEM FINDING IN ART, by Jacob W. Getzels - JSTOR</a></li>
<li><a href="https://archive.org/details/creativevisionlo0000getz">The creative vision : a longitudinal study of problem finding ...</a></li>

</ul>
</details>

**标签**: `#AI`, `#problem solving`, `#software engineering`, `#research methodology`, `#design education`

---

<a id="item-tech-news-6"></a>
### [Redis 确认遭入侵：26 个客户数据库的 8.4 MB 备份被窃取](https://redis.io/blog/security-incident-redis-development-systems-122026/) ⭐️ 7.0/10

Redis 确认发生安全入侵，26 个客户数据库的备份被窃取，共计 8.4 MB。Redis 在其博客中披露了这一事件，公开信息主要集中在被窃数据量和受影响数据库数量上。该披露面向使用 Redis 的客户和运维人员，属于已确认的数据外泄事件，而非假设性风险。

hackernews · wondersky · 12月16日 18:45 · [社区讨论](https://news.ycombinator.com/item?id=50923985)

**「事件背景」** Horizon 此前的摘要曾报道，攻击者使用被入侵的访问密钥，从通过第三方服务购买的 26 个入门级 Redis 数据库中取走了 8.4 MB 备份数据；同一报道还提到，Redis 两名工程师的 GitHub 账户被劫持，攻击针对 Linux 软件包签名密钥。

**「影响」** 受影响客户应确认自身是否属于这 26 个数据库，并根据备份包含的数据类型评估是否需要采取凭据轮换或进一步通知等措施。

**「社区讨论」** 有评论者提出，访问令牌除了区分读写和限制有效期，还可以按预计读取的数据量设置上限，避免为获取少量数据而获得下载全部历史的权限，但也承认实现更复杂。另有评论认为 Redis 的披露在清晰度和透明度上值得肯定，并将其与 HashiCorp（IBM）作对比。

<details><summary>参考链接</summary>
<ul>
<li>Two Redis Engineers&#x27; GitHub Accounts Hijacked in Attack Targeting Linux Package-Signing Key</li>

</ul>
</details>

**标签**: `#security breach`, `#Redis`, `#cloud security`, `#data exfiltration`, `#incident disclosure`

---

<a id="item-tech-news-7"></a>
### [谷歌推出 Gemini Titanium 网络安全防御模型](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) ⭐️ 7.0/10

谷歌宣布推出 Gemini Titanium，并将其定位为面向网络安全防御的前沿模型。现有材料未提供可核验的技术规格、基准测试结果、开放范围或具体访问条件，因此其实际能力与可用性仍不明确。

hackernews · acossta · 12月16日 16:03 · [社区讨论](https://news.ycombinator.com/item?id=50921547)

**「受限的准入范围」** Gemini Titanium 是谷歌首个专门面向网络防御的前沿模型，用途包括漏洞发现、修补和红队测试。谷歌将访问权限限定在经批准的关键基础设施运营商、盟友政府以及获授权的红队和安全研究人员，并通过其收购的网络安全公司向客户提供部分能力。

**「影响」** 该模型采用受控访问、面向受信任客户，意味着中小团队和个人开发者可能无法直接使用，需先确认资格或审查流程，或评估通用模型是否足以完成基础安全审计。Google 宣称其在 Gray Swan 间接提示注入基准 1.0 上达到 0.0% 攻击成功率，但该结果仅覆盖这一基准，部署前仍需针对自身应用独立验证。

**「社区讨论」** HN 评论者主要质疑这类网络安全模型的受限访问模式：有人指出，将逆向工程视为比渗透测试更危险令人费解，因为快速分析恶意脚本和执行文件对防御者很重要；也有人担心申请审核机制让小型团队和非企业开发者难以使用。多位评论者追问谁属于“可信客户”，并认为安全模型不应只面向大型机构、执法或情报部门。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/">Introducing Gemini Titanium for frontier cyber defense</a></li>
<li><a href="https://www.cnbc.com/2026/12/16/google-gemini-titanium-cybersecurity-ai-wiz.html">Google unveils Gemini Titanium cybersecurity AI model - CNBC</a></li>
<li><a href="https://techcrunch.com/2026/12/16/google-launches-titanium-its-first-dedicated-frontier-cyber-model/">Google launches Titanium, its first dedicated frontier cyber ...</a></li>
<li>Introducing Gemini Titanium for frontier cyber defense</li>
<li>Introducing Gemini Titanium for frontier cyber defense</li>

</ul>
</details>

**标签**: `#AI`, `#cybersecurity`, `#Google Gemini`, `#model access policy`, `#LLM`

---

<a id="item-tech-news-8"></a>
### [谷歌发布 Gemini Live 1 与 Gemini Live Duplex 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) ⭐️ 7.0/10

谷歌发布 Gemini Live 1 与 Gemini Live Duplex 1，扩展其面向实时语音代理的模型和开发者 API。Duplex 通过 Live Interactions API（模型 ID 为 gemini-live-duplex-1）提供 WebRTC 和 WebSocket 接入，支持异步工具调用与 Google Search grounding，并可在 Google AI Studio 中试用；谷歌称 Gemini Live 1（gemini-live-1）可用于升级 Google AI Studio 和 Gemini API 中的生产级语音代理，并面向全球部署。谷歌还提供开发者文档、完整模型对比指南和定价信息。有早期用户报告，Duplex 在 AI Studio 中对话数分钟后，音频开始落后于始终更新的文字转录。

hackernews · acossta · 12月16日 20:07 · [社区讨论](https://news.ycombinator.com/item?id=50925298)

**「从轮流对话到全双工」** 按谷歌的说明，Gemini Live Duplex 1 与 Gemini Live 1 建立在同一套低延迟音视频对话基础之上，其中 Duplex 1 是谷歌首个可在视觉场景下同时看、听、说的全双工模型（\`tool-1-1\`）。据 The New Stack 报道，开发者可通过 Live Interactions API 使用 Duplex 1，并借助 WebRTC 和 WebSocket 支撑其实时视频能力（\`tool-1-2\`）。这使实时语音代理从顺序轮流式的问答，转向可以边说边听、边看的交互方式。

**「影响」** 团队若要升级既有生产语音代理，可评估 Gemini Live 1；需要双工交互、异步工具调用或搜索支撑的新项目则需评估 Duplex API。但在把 Duplex 用于长时对话前，应先确认音频延迟是 AI Studio 界面问题还是模型本身问题，以免把延迟带入生产语音链路。

**「社区反馈」** 有用户称，在 AI Studio 用 Duplex 进行短对话时，几分钟后音频开始延迟，屏幕转录却始终最新，导致听到的内容落后于自己正在回应的文字，并希望这是界面而非模型问题；另一名用户报告，在不戴耳机、使用 USB 麦克风和电脑扬声器时，Gemini Live 1 会与自身声音形成反馈，虽然识别出了问题却无法隔离自己的声音。也有用户简短表示 Gemini Live 1 试用效果不错，但这些单次体验不足以构成一致结论。

<details><summary>参考链接</summary>
<ul>
<li>Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1</li>
<li>Google&#x27;s Gemini Live Duplex 1 can listen, watch, and talk at the same time - The New Stack</li>

</ul>
</details>

**标签**: `#Gemini`, `#voice agents`, `#real-time audio`, `#API`, `#Google AI`

---

<a id="item-tech-news-9"></a>
### [小米论文入选 IEDM 2026：U6G 低压 GaN 功放](https://card.weibo.com/article/m/show/id/2309405376796341698849) ⭐️ 7.0/10

12 月 16 日，据小米技术披露，小米手机部联合苏州能讯高能半导体、香港科技大学的论文入选第 72 届国际电子器件大会（IEDM 2026），这是该团队继去年首次亮相后连续第二年入选。论文报道了一款覆盖 U6G 候选频段（6.425–7.125 GHz）的宽带低压氮化镓（GaN）射频功放芯片，在 10V 供电与连续波测试下实现 57% 功率附加效率与 39 dBm 饱和输出功率。研究针对传统 GaN 功放电压较高、难以适配手机供电的问题，但这一成果仍处于早期芯片研究阶段，并非已部署的产品。

telegram · zaihuapd · 12月16日 13:37

**「背景」** GaN 功放通常需要较高供电电压，与手机电池及射频前端的供电条件不匹配，因此要在终端落地，必须先解决低压 GaN 器件与电路设计的问题；U6G（6.425–7.125 GHz）是 6G 的候选频段之一。据 IEDM 2026 的论文信息，该工作基于 0.1-μm Y 栅 GaN HEMT 工艺制作了两级单片微波集成电路功放，覆盖 n104 频段，典型线性增益为 27 dB。小米射频团队此前曾在去年的 IEDM 上首次亮相，今年是连续第二年有论文入选。

**「验证条件」** 对手机射频前端而言，该功放芯片能否实际采用，还取决于它在调制信号和终端集成条件下的表现；目前公布的 10V 供电、连续波测试数据，尚不足以说明其量产可行性。

<details><summary>参考链接</summary>
<ul>
<li>Extending low voltage GaN PAs for 6GHz handsets - Compound Semiconductor News</li>
<li>IEEE IEDM 2026 | 19-2 | 0.1-μm Y-gate Low-voltage GaN HEMT and MMIC PA with PC1.5-required Power Rating and Record-high PAE of 57% for U6G Handset Applications</li>
<li>小米在5G-A及6G取得重要突破，论文入选全球半导体与电子器件领域顶会IEDM 2026_凤凰网</li>

</ul>
</details>

**标签**: `#6G`, `#GaN RF`, `#power amplifier`, `#IEDM`, `#Xiaomi`

---