---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: zh
---

> 从 35 条内容中筛选出 13 条重要资讯。

---

**科技新闻**
1. [40C3 演讲：终端模拟器可借转义序列与响应延迟被识别](#item-tech-news-1) ⭐️ 8.0/10
2. [美五机构呼吁加速后量子迁移，NIST 定 2027 年底禁用](#item-tech-news-2) ⭐️ 8.0/10
3. [解读 USB-C 隐藏复杂度与互操作故障](#item-tech-news-3) ⭐️ 7.0/10
4. [Ladybird 浏览器引擎发布 Windows Alpha](#item-tech-news-4) ⭐️ 7.0/10
5. [密码学邮件列表讨论安全设计中的“主角综合征”](#item-tech-news-5) ⭐️ 7.0/10
6. [Qwen 发布 Qwen-Image-3.5 图像生成与编辑模型](#item-tech-news-6) ⭐️ 7.0/10
7. [小米发布 Xiaomi-Robotics-2 具身模型，宣称可连续自主作业 20 小时](#item-tech-news-7) ⭐️ 7.0/10
8. [SpaceX 被指用 Anthropic 模型训练 Grok，相关访问被切断](#item-tech-news-8) ⭐️ 7.0/10
9. [开源工具 nv-uefi-unlocker 可解锁 RTX 40 系屏蔽核心](#item-tech-news-9) ⭐️ 7.0/10

**财经新闻**
1. [美联储 12 月会议纪要：官员预计将进一步加息，部分对更大幅度持开放态度](#item-finance-news-1) ⭐️ 9.0/10
2. [市场监管总局发布外卖补贴规范十条](#item-finance-news-2) ⭐️ 8.0/10
3. [工信部与市场监管总局赴比亚迪、赛力斯等企业督导优化账期管理](#item-finance-news-3) ⭐️ 7.0/10
4. [报道称三星寻求对苹果涨价 30%，一季度移动 DRAM 合约价或最高上涨 21%](#item-finance-news-4) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [40C3 演讲：终端模拟器可借转义序列与响应延迟被识别](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 8.0/10

在 40C3 的一场演讲中，演讲者探讨了终端模拟器如何通过精心构造的转义序列响应、Unicode 字符宽度差异和响应延迟被识别与指纹化，并讨论了随之而来的隐私影响。由于不同实现对转义查询的回复、宽度测量和延迟各有特征，即使终端不主动自报名称，也可能被区分出来。这是一场技术分享，目前没有确认相关指纹识别代码已公开发布；有观众询问源码是否会提供。

hackernews · ryan-c · 12月30日 13:37 · [社区讨论](https://news.ycombinator.com/item?id=51118740)

**「背景」** ANSI 转义序列是一种带内信令标准，用于控制终端的光标位置、颜色和字体样式等选项，终端模拟器在收到特定查询时也会作出响应。40C3 的这场演讲正是借助这些响应、Unicode 字符宽度测量的差异以及响应延迟，分析终端模拟器如何被识别和指纹化。

**「影响」** 对希望隐藏客户端环境的用户而言，仅关闭终端自报名称并不足以消除这些差异；对依赖自动探测终端能力的 TUI 开发者而言，Unicode 宽度测量和响应延迟既可能造成误判，也会泄露环境信息。需要匿名性的场景应把终端响应特征纳入威胁模型，而能力探测应保留用户确认或手动选择的余地。

**「社区讨论」** 有观众报告自己多年来用 ttyscan 的 Unicode 宽度测量和 Cursor Position Report 自动响应延迟来识别终端，并认为延迟特征尤其明显；另一位观众则称自己使用 9term 和 Acme，通过普通文本区域与 /bin/sh 交互而不使用终端模拟器，以此说明自己不会泄露这类信息。也有评论认为自动探测 256 位或 24 位 ANSI 逃逸序列的启发式既不可靠也不可取，并质疑其隐私侵犯；还有观众称赞“客户端泄露”演示并询问指纹代码是否公开。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/ANSI_escape_code">ANSI escape code - Wikipedia</a></li>

</ul>
</details>

**标签**: `#terminal-emulators`, `#fingerprinting`, `#privacy`, `#security`, `#escape-sequences`

---

<a id="item-tech-news-2"></a>
### [美五机构呼吁加速后量子迁移，NIST 定 2027 年底禁用](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) ⭐️ 8.0/10

美国国家安全局等五家政府机构于 12 月 30 日发布联合声明，呼吁加快迁往后量子密码，并将 DSA、已弃用的 Diffie-Hellman 组和配对密码列为最脆弱、需立即缓解的算法。同日，NIST 更新指南，将小于 384 位的椭圆曲线算法（包括 P-256、Ed25519 等广泛部署的算法）列为已弃用，并规定 2027 年 12 月 31 日后禁用。指南还称，RSA 等算法在 2028 年底后弃用，2032 年底后拟全面禁用；这是迁移时间表和标准指导，而非新密码算法已经部署。

telegram · zaihuapd · 12月31日 01:54

**「背景」** 美国国家安全局已于 2026 年 12 月 2 日向国家保密系统（NSS）的所有者、运营者和供应商发出建议，要求立即加速向后量子密码迁移，并称推动因素并非量子计算机已经出现（tool-1-3）。12 月 30 日的五机构联合声明是在该建议之后发布的后续行动，NIST 同日把迁移要求具体化为对椭圆曲线算法的弃用与禁用时间表（tool-1-2）。

**「影响」** 仍在使用 P-256、Ed25519 或更小椭圆曲线的组织，需要把 2027 年 12 月 31 日视为迁移截止点，并在更换算法时同步检查证书、协议配置和依赖库的兼容性；仅升级到 P-384 只能延后到 2028 年底后的弃用阶段，不能替代后量子迁移。

**「社区讨论」** 有评论者认为，对 P-384 及以上曲线给出到 2028 年底的弃用时间表在当前节奏下仍然过慢；另一名评论者则猜测，推动加速的可能是针对 256 位椭圆曲线的经典攻击，而非量子计算进展。这些说法都是个人判断或猜测，来源未予证实；也有用户希望得到 SSH 密钥和 JWT 当下应采用的算法建议。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/">USG Follow-Up Joint Statement on Post - Quantum Cryptography</a></li>
<li><a href="https://stateofsurveillance.org/news/nsa-post-quantum-cryptography-advisory-harvest-now-decrypt-later-2026/">NSA Post - Quantum Advisory: Adversaries Are Collecting Encrypted...</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#NIST`, `#cryptography standards`, `#cybersecurity policy`, `#software migration`

---

<a id="item-tech-news-3"></a>
### [解读 USB-C 隐藏复杂度与互操作故障](https://chuck.is/usb-c/) ⭐️ 7.0/10

这篇技术解析并未发布新的规范或硬件，而是说明 USB-C 的隐性复杂度如何导致互操作故障：线缆能力、Power Delivery 合规性，以及缺少明确故障指示的静默失败。文章和讨论尤其关注非合规电阻让廉价 USB-C 设备无法从符合规范的 PD 充电器取电等问题。社区还补充了 whatcable（macOS）以及 usbeehive/usbee（Linux）等线缆诊断工具，但现有材料主要来自用户经验，而非系统测量。

hackernews · speckx · 12月30日 17:21 · [社区讨论](https://news.ycombinator.com/item?id=51121362)

**「背景」** USB-C 供电需要设备端在 CC 线上提供下拉电阻，合规的 USB-C 充电器在检测到这些电阻之前不会输出供电，因此缺少电阻的设备往往只能用 USB-A 转 USB-C 线缆充电。这类不合规设计并非新问题：2019 年 Raspberry Pi 4 就曾因 USB-C 电路缺陷被曝出无法与部分带 e-mark 芯片的线缆正常配合供电。

**「影响」** 使用廉价 USB-C 充电设备或希望精简线缆的用户可能遇到设备无法从合规 PD 充电器取电的问题，而且故障未必能明确指出是线缆、端口还是设备的问题。评论中给出的临时规避方案是携带短 USB-A 转 USB-C 线，改用充电器上的 USB-A 端口。

**「社区讨论」** 评论者对 USB-C 的取舍意见不一：有人抱怨它把明显的物理不兼容换成了难以定位的静默失败，也有人认为逐件确认后就能真正统一到 USB-C，并简化充电器和线缆配置。多条评论推荐用 whatcable（macOS）及 usbeehive/usbee（Linux）检查已插入线缆的能力，并提到非合规电阻造成的充电兼容问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://plugable.com/blogs/news/understanding-usb-c-charging-issues">Why Some USB - C Cables Won &#x27; t Charge Your Device (and the Fix)</a></li>
<li><a href="https://arstechnica.com/gadgets/2019/07/raspberry-pi-4-uses-incorrect-usb-c-design-wont-work-with-some-chargers/">Raspberry Pi admits to faulty USB - C design on the Pi 4 - Ars Technica</a></li>

</ul>
</details>

**标签**: `#USB-C`, `#hardware standards`, `#USB Power Delivery`, `#cable diagnostics`, `#interoperability`

---

<a id="item-tech-news-4"></a>
### [Ladybird 浏览器引擎发布 Windows Alpha](https://ladybird.org/posts/windows-alpha/) ⭐️ 7.0/10

独立开发的浏览器引擎 Ladybird 已发布 Windows Alpha 版本，为 Windows 用户提供早期测试。该项目强调从零实现并走非 Chromium 路线；当前仍是 Alpha，不能视为成熟或稳定版本。社区讨论主要围绕其作为可嵌入渲染引擎的潜力、性能与内存占用，以及扩展支持情况。

hackernews · frabjoused · 12月30日 16:50 · [社区讨论](https://news.ycombinator.com/item?id=51120999)

**「背景」** Ladybird 是从零编写的独立开源浏览器引擎，由 501\(c\)\(3\) 非营利组织支持，此前其 alpha 版已面向 macOS 和 Linux 提供。它不基于 Blink、Gecko 或 WebKit，而是使用自有的 LibWeb、LibJS 和 LibWasm。此次推出的 Windows alpha 是原生构建，起始版本为 2026.53.0，与 macOS/Linux 共用同一引擎，并通过 Direct3D 绘制页面、由 GPU 解码视频以及在沙箱中运行网页内容。

**「对嵌入场景的影响」** 对需要在 Windows 应用中嵌入网页内容的开发者来说，这个 alpha 版提供了 Chromium 与 WebKit 之外的一个可试用渲染后端——评论中已有开发者把 Ladybird 用作终端图形框架的运行后端。不过它仍是早期 alpha：评论者实测空白启动约占 112MB 内存，打开 5–6 个重负载站点时升至约 1.5GB，关闭后回落到约 180MB，且有人报告在 macOS 上重度 canvas 与 WASM 场景比 Chrome 略慢，因此更适合先在小范围、非关键场景做验证，而不是直接替换现有引擎。

**「社区讨论」** 有评论者认为 Ladybird 是少见的适合嵌入的非 Chromium 引擎，并称已将其用作终端图形框架的渲染后端；也有人报告在 macOS 上重度 Canvas 或 WASM 场景比 Chrome 稍慢，但仍肯定其从零实现的工作。另有用户给出个人实测：空载约 112 MB、打开多个重站点约 1.5 GB，关闭后内存迅速回落，并称首次启动未观察到出站请求；还有评论提到可通过 Firefox 格式的 uBlock Origin 扩展实现内容拦截。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ladybird.org/">Ladybird is a truly independent web browser , backed by a non-profit.</a></li>
<li><a href="https://ladybird.org/posts/windows-alpha/">Ladybird is now available for Windows - Ladybird</a></li>
<li><a href="https://windowsforum.com/news/ladybird-browser-alpha-launches-for-macos-and-linux-windows-support-and-security-caveats.453833/">Ladybird Browser Alpha Launches for macOS and Linux: Windows ...</a></li>

</ul>
</details>

**标签**: `#browser engines`, `#Ladybird`, `#open source`, `#Windows`, `#web platform`

---

<a id="item-tech-news-5"></a>
### [密码学邮件列表讨论安全设计中的“主角综合征”](https://www.metzdowd.com/pipermail/cryptography/2026-December/039869.html) ⭐️ 7.0/10

Hacker News 上讨论的一篇密码学邮件列表文章批评安全领域存在“主角综合征”，即把攻击者当作设计中的唯一主角。由于提供的材料中没有原文，只能从标题和评论看出其论点引发了关于对抗性威胁模型与实际可用性如何取舍的争论。评论者提出了若干具体例子：安全靠隐匿虽然常被轻视，但对价值不高的目标往往够用；DKIM 大量密钥非常弱却未见有人真正攻击。另一些人则反驳说，密码学通常只在没有更好手段时才被采用，因此天然要求按最强对手设计。

hackernews · upofadown · 12月30日 21:55 · [社区讨论](https://news.ycombinator.com/item?id=51125003)

**「背景」** 安全工程中的威胁模型用于界定需要保护的资产、假设的对手及其能力；“主角综合征”批评的是一种设计倾向，即默认攻击者会专门围绕某个系统或用户投入资源。此次 metzdowd 密码学邮件列表的帖子及 Hacker News 讨论围绕这一假设与实用性之间的张力展开，有 Hacker News 评论认为，平台往往按最低共同标准统一设定安全姿态，而不提供因人而异的选择。

**「对实践的影响」** 评论中的具体抱怨指出，把每一种微小攻击路径都当作必须防住的威胁，代价会落到真实使用体验上——例如极短的会话 cookie 有效期、强制而非可选的 2FA、苛刻的密码规则，以及被限制性证明机制约束的通行密钥（passkey）方案。因此对工程团队而言，明确“防谁”的威胁模型与安全机制本身同等重要。

**「社区讨论」** 评论者 swatcoder 认为，推崇最坏情况对手的论证与“安全靠隐匿”的朴素主张有相似之处：对大多数人所保护的大多数东西，低级防护就足以挡开随手试探者，而真正高价值的资产并不占多数。brians 则从另一角度辩护说，密码学只在别无选择时使用，所以它更像设计飞机黑匣子，天然筛选出“最后一搏、战胜一切对手”的心态。RadiozRadioz 认为这是整个安全行业的通病，并以通行密钥的证明机制为例；woodruffw 则引用 Matt Green 关于 DKIM 真实地缘政治影响的博客文章，指出 DKIM 的非否认性只是附带产生的意外属性。以上均为评论者观点，并非已确立的事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51125003">Cryptography &#x27; s Main - Character - Syndrome Problem | Hacker News</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#security-engineering`, `#usable-security`, `#threat-modeling`

---

<a id="item-tech-news-6"></a>
### [Qwen 发布 Qwen-Image-3.5 图像生成与编辑模型](https://x.com/Alibaba_Qwen/status/2138184689110405281) ⭐️ 7.0/10

Qwen 于 12 月 30 日发布图像生成与编辑模型 Qwen-Image-3.5，支持文生图、图生图和多轮编辑。官方称该模型在经历 100 轮以上编辑后仍保持像素级一致，可参考最多 10 张图片，并原生输出 RGBA 透明图像、支持数十种语言的文字渲染。API 定价为每张输入 0.008 美元（1K 与 2K 同价），输出 1K 每张 0.012 美元、2K 每张 0.024 美元。上述能力均为 Qwen 官方说法，消息经其社交媒体帖文和聚合频道传出，目前没有第三方评测或完整技术文档可供核实。

telegram · zaihuapd · 12月30日 09:56

**「背景」** 多轮图像编辑要求模型在反复修改中保持未改动区域不变，参考图数量则决定模型能同时接收多少张素材进行风格或内容融合。透明背景过去通常需要在生成后另行抠图，而原生 RGBA 输出意味着模型可以直接生成带 alpha 通道的图像。

**「对开发者的实际影响」** 对 AI 应用开发者来说，原生 RGBA 输出可直接生成带透明通道的素材，省去单独的抠图或后处理步骤；而按张计费的定价意味着 2K 输出（0.024 美元/张）是 1K（0.012 美元/张）的两倍，分辨率选择会直接翻倍单图成本。需要注意，“100 轮以上编辑仍保持像素级一致”属于官方宣称，尚无独立评测验证；阿里云 Model Studio 的模型文档页面称该版本相较前代模型推理速度明显更快、视觉一致性有所改善。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.qwencloud.com/models/qwen-image-3.5?region=ap-southeast-1">Qwen - Image - 3 . 5 - QwenCloud</a></li>
<li><a href="https://www.alibabacloud.com/help/en/model-studio/qwen-image-3-5">qwen - image - 3 . 5 - Alibaba Cloud Documentation Center</a></li>

</ul>
</details>

**标签**: `#image generation`, `#multimodal AI`, `#Qwen`, `#model release`, `#API pricing`

---

<a id="item-tech-news-7"></a>
### [小米发布 Xiaomi-Robotics-2 具身模型，宣称可连续自主作业 20 小时](https://t.cj.sina.com.cn/articles/view/5953466493/162dab07d06101j00g) ⭐️ 7.0/10

小米发布具身模型 Xiaomi-Robotics-2，称其为国内首个“真实场景开箱即用”的具身模型，并在 48 项开放任务评测中取得 78.1% 的平均任务进度和 54.2% 的成功率。小米表示，在汽车工厂拆料箱工位，该模型驱动两台机器人连续 20 小时自主作业，共折叠 3,294 个料箱。公司还称，该模型用五分之一微调数据即可达到上一代使用全量数据的表现，并计划开源模型及提供 API 服务；上述结果均为厂商自报，模型和 API 尚未公布发布日期。

telegram · zaihuapd · 12月30日 11:40

**「前代模型基础」** 小米的上一代具身模型 Xiaomi-Robotics-1 以 10 万小时无本体（UMI）轨迹进行预训练，覆盖 1,700 多个场景，涵盖家庭、商业场所、工业现场和户外空间。此次发布的 Xiaomi-Robotics-2 属于该产品线的后续版本。

**「使用影响」** 对计划评估该模型的开发者而言，模型和 API 尚未发布，且 20 小时作业只在小米汽车工厂的特定工位得到验证；在获得可访问版本和独立测试结果前，不宜把厂商指标直接用于跨场景部署判断。

<details><summary>参考链接</summary>
<ul>
<li><a href="http://robotics.xiaomi.com/xiaomi-robotics-1.html">Robotics @ XIAOMI</a></li>

</ul>
</details>

**标签**: `#embodied AI`, `#robotics`, `#Xiaomi`, `#open source`, `#manufacturing automation`

---

<a id="item-tech-news-8"></a>
### [SpaceX 被指用 Anthropic 模型训练 Grok，相关访问被切断](https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html) ⭐️ 7.0/10

据 Telegram 用户转述《纽约时报》援引知情人士的报道，马斯克旗下 SpaceX 的工程师曾使用 Anthropic 的 AI 模型训练 Grok 聊天机器人。Anthropic 高管得知后向 SpaceX 提出异议，SpaceX 随即切断员工对 Anthropic 模型的访问，并叫停一个涉及数百名员工的 Grok 训练项目。同一时期，特斯拉工程师的访问也被切断，几天后特斯拉和部分 SpaceX 工程师恢复访问，但参与 Grok 训练的人员被永久切断。该说法目前来自匿名消息源和二手转述，两家公司均未公开确认，报道也未说明这些模型具体如何被用于训练，以及该项目是否已永久终止。

telegram · zaihuapd · 12月30日 15:59

**「背景：模型蒸馏与报道来源」** 模型蒸馏一般指利用一个已训练模型的输出来训练另一个模型；ZeroHedge 将 SpaceX 被指的做法描述为疑似蒸馏，并指出《纽约时报》在报道前约三周曾起诉 SpaceX。Anthropic 涉事模型为 Claude，但目前公开信息主要来自匿名知情人士，报道未披露具体技术细节。

**「实际影响」** 报道中的直接影响是，参与 Grok 训练的 SpaceX 工程师被永久切断对 Anthropic 模型的访问。这显示第三方前沿模型的访问权限可能因用途争议被供应商迅速收回，依赖外部模型开展训练或实验的团队需先确认其用途是否符合供应商条款，并准备在无预警下切换方案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html">How Elon Musk Copied Anthropic ’s A.I. and Got Caught - The New ...</a></li>
<li><a href="https://finance.yahoo.com/technology/article/spacex-stopped-using-anthropics-ai-to-train-grok-after-getting-caught-nyt-reports-164029343.html">SpaceX stopped using Anthropic &#x27;s AI to train Grok after getting...</a></li>
<li><a href="https://www.zerohedge.com/technology/spacex-accused-training-grok-claude-self-policing-report">&#x27;To Be Clear, I Cut Them Off &#x27;: Musk Slams NYT After... | ZeroHedge</a></li>

</ul>
</details>

**标签**: `#AI industry`, `#model access`, `#AI training`, `#Anthropic`, `#SpaceX`

---

<a id="item-tech-news-9"></a>
### [开源工具 nv-uefi-unlocker 可解锁 RTX 40 系屏蔽核心](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

GitHub 上的开源工具 nv-uefi-unlocker 声称可在启动的 UEFI 阶段修改临时寄存器，唤醒 RTX 40 系显卡中被软屏蔽的计算单元，无需改卡或刷写 VBIOS，断电后即恢复原厂状态。根据该来源转述的社区实测，RTX 4050 移动版核心数增加约 20% 至 3072 个、跑分提升 13%，RTX 4080 可解锁至追平 4080 Super，RTX 4090 核心数增至 16896 个。报道同时指出，这些结果尚未经独立验证，工具无法绕过物理熔断，显存规格不变，且需调整安全启动设置，因此主要面向愿意承担固件与安全风险的硬核玩家。

telegram · zaihuapd · 12月31日 00:00

**「背景」** NVIDIA 的 RTX 40 系显卡通常使用同一颗 GPU 芯片，并通过屏蔽部分计算单元来区分型号，例如 RTX 4080 与 RTX 4080 Super 同为 AD103，前者启用 76 个核心块，后者启用全部 80 个。在此之前，社区已有针对 Turing 架构的 KohakUnlock（启动钩子形式）以及 RTX 3080 的 UEFI 解锁实验，nv-uefi-unlocker 属于这一 UEFI 预驱动解锁路线的延续。

**「安全启动与固件信任取舍」** 由于解锁在 UEFI 阶段完成，使用者必须先处理 Secure Boot：要么关闭安全启动，要么在提供“Select a UEFI file as trusted for execution”选项的 Insyde 固件中，把该 .efi 文件加入固件自带的可信列表——项目 FAQ 注明这条路径仅有一台机器的报告、未获复现。也就是说，想开核就必须在固件层面放宽启动链信任，同时接受显存规格和物理熔断限制照旧。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/physicsdolphin/nv-uefi-unlocker">GitHub - physicsdolphin/ nv - uefi - unlocker : UEFI pre-driver NVIDIA...</a></li>
<li><a href="https://www.tomshardware.com/pc-components/gpus/free-tool-unlocks-disabled-cuda-cores-on-rtx-40-series-gpus-without-a-vbios-flash-rtx-4080-hits-rtx-4080-super-core-count-while-rtx-4050-laptop-gains-20-percent-more-cores">Free tool unlocks disabled CUDA cores on RTX ... | Tom &#x27; s Hardware</a></li>
<li><a href="https://github.com/physicsdolphin/nv-uefi-unlocker/blob/main/docs/faq.en.md">nv - uefi - unlocker /docs/faq.en.md at main...</a></li>

</ul>
</details>

**标签**: `#GPU modding`, `#NVIDIA RTX 40`, `#UEFI firmware`, `#open-source tools`, `#hardware security`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美联储 12 月会议纪要：官员预计将进一步加息，部分对更大幅度持开放态度](https://www.cnbc.com/2026/12/30/fed-officials-see-more-rate-hikes-ahead-with-some-open-to-bigger-moves-minutes-show.html) ⭐️ 9.0/10

美联储 12 月 8 日至 9 日会议纪要显示，几乎所有与会官员都判断，在其基准情景下，进一步上调联邦基金利率目标区间可能是合适的；部分官员认为，若通胀未朝 2%目标取得令人信服的进展，50 个基点的更大加息幅度也可能合适。该次会议已一致批准加息 25 个基点，将利率区间提高至 4%-4.25%，而反映官员利率预测的“点阵图”指向 2027 年至少再加息两次。

rss · CNBC Finance · 12月30日 19:43

**「背景」** 12 月 8 日至 9 日的会议上，美联储已将联邦基金利率目标区间上调至 4%–4.25%，并把被视为既不刺激也不抑制经济增长的“中性利率”长期预估值上调至 3.4%，高于 9 月的 3.2%和一年前的 3.0%。

**「潜在影响」** 部分与会官员指出，要使通胀及时回到 2%的目标，政策立场可能需要足够限制性，而这可能伴随劳动力市场一定程度的走软。

<details><summary>参考链接</summary>
<ul>
<li>Fed officials see more rate hikes ahead, with some open to bigger moves, minutes show</li>
<li>FOMC Minutes, December 8-9, 2026</li>
<li>Fed Minutes: ‘Almost All’ See More Hikes, but They Don’t Say When</li>

</ul>
</details>

**标签**: `#Federal Reserve`, `#monetary policy`, `#interest rates`, `#inflation`, `#FOMC`

---

<a id="item-finance-news-2"></a>
### [市场监管总局发布外卖补贴规范十条](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 8.0/10

市场监管总局 12 月 30 日发布《外卖平台补贴行为规范十条》，规定平台不得强制或变相强制商家参加补贴活动，也不得要求商家和外卖骑手承担补贴成本。规范还要求平台开展补贴须至少提前 7 日公开补贴金额、类型和起止时间，并不得以长期、大额补贴排除、限制竞争。

telegram · zaihuapd · 12月30日 12:53

**「背景」** 市场监管总局此前已就《外卖平台补贴行为规范十条》公开征求意见，称平台反复加码补贴造成行业非理性竞争，需要规范平台补贴行为。自 2025 年初京东以“全年免佣金”招募商家开始，各平台在补贴上的投入持续升级。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cbgc.scol.com.cn/news/7681452">市 场 监 管 总 局 就《 外 卖 平 台 补 贴 行 为 规 范 十 条 》公开征求意见|川观新闻</a></li>
<li><a href="https://news.qq.com/rain/a/20260617A078WE00">市 场 监 管 总 局 就《 外 卖 平 台 补 贴 行 为 规 范 十 条 》公开征求意见_腾讯新闻</a></li>
<li><a href="https://news.youth.cn/sh/202505/t20250514_15998736.htm">news.youth.cn/sh/202505/t20250514_15998736.htm</a></li>

</ul>
</details>

**标签**: `#Regulation`, `#Food Delivery`, `#Platform Economy`, `#Competition Policy`, `#China`

---

<a id="item-finance-news-3"></a>
### [工信部与市场监管总局赴比亚迪、赛力斯等企业督导优化账期管理](https://www.cls.cn/detail/2577259) ⭐️ 7.0/10

工信部会同市场监管总局近期组织专家赴比亚迪、赛力斯、上汽集团、欣旺达、中创新航等企业，现场督导调研货款支付方式、管理机制和实际付款周期，督促其落实《保障中小企业款项支付条例》并及时支付供应商账款。工信部称下一步将会同有关部门建立监督检查机制，按“企业报送、专班核查、专家评议、公开发布”的思路，常态化开展汽车和动力电池企业账款支付情况调研评估。

telegram · zaihuapd · 12月30日 10:01

**「背景」** 修订后的《保障中小企业款项支付条例》自 2025 年 6 月 1 日起施行，要求大型企业原则上在交货后 60 日内向中小企业付款；条例落地后，比亚迪、广汽、吉利等车企于 2025 年 6 月宣布将账期缩短至 60 日。

**「影响」** 对汽车和动力电池产业链上的中小供应商而言，常态化核查与公开披露将检验比亚迪等企业此前“供应商账期不超过 60 天”的承诺能否落实，进而影响其回款速度。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20250611A04LGS00">供应商苦“ 账 期 ”久矣！ 广 汽 /比亚迪/吉利等集体宣布缩短至 60 ...</a></li>
<li><a href="https://www2.rismon.com.cn/report261126/">中 国《 中 小 企 业 款 项 支 付 保 障 条 例 》 修 订 与 信 用管理要点 - 利墨上海</a></li>
<li>对供应商账期不超过60天，这些车企带头了</li>
<li>多家汽车企业宣布将供应商支付账期统一至60天内-新华网</li>

</ul>
</details>

**标签**: `#China regulation`, `#auto industry`, `#battery supply chain`, `#payment terms`, `#SME suppliers`

---

<a id="item-finance-news-4"></a>
### [报道称三星寻求对苹果涨价 30%，一季度移动 DRAM 合约价或最高上涨 21%](https://en.sedaily.com/article/20132686) ⭐️ 7.0/10

《首尔经济日报》报道称，受产能转向 HBM 与服务器 DDR5 影响，2027 年第一季度移动 DRAM 合约价预计环比最高上涨 21%，其中 LPDDR4X 4GB 上涨 21%、LPDDR5X 12GB 上涨 13%；报道并称三星向苹果提出约 30%的涨价要求，苹果已接受。该报道为单一来源且尚未获独立确认。

telegram · zaihuapd · 12月31日 00:47

**「背景」** 存储芯片厂商正把先进产能优先转向用于人工智能服务器的 HBM（高带宽内存）与服务器 DDR5，从而压缩了手机移动 DRAM 的供应空间。据 TrendForce 数据，2026 年第二季度移动 DRAM 价格曾环比大涨 83%，显示涨势已持续数季。

**「影响」** 若涨价落地，智能手机等设备制造商的移动 DRAM 采购成本将上升，而报道所称的通用 NAND 供应过剩可能压低部分闪存价格，令不同存储产品价格走势分化。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://explainx.ai/blog/mobile-dram-price-surge-ai-smartphone-shortage-2026">Mobile DRAM prices surge 83% in Q2 2026 as AI data | explainx.ai Blog</a></li>
<li><a href="https://shattered.io/ram-prices-climb-nand-flash-falls-20-percent-memory-market-split/">RAM Prices Still Climb as NAND Falls 20%</a></li>

</ul>
</details>

**标签**: `#DRAM pricing`, `#memory chips`, `#Samsung`, `#Apple`, `#semiconductor supply chain`

---