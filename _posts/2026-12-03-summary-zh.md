---
layout: default
title: "Horizon Summary: 2026-12-03 (ZH)"
date: 2026-12-03
lang: zh
---

> 从 39 条内容中筛选出 15 条重要资讯。

---

**科技新闻**
1. [Prelude 9B 以 Apache 2.0 开放完整训练资产](#item-tech-news-1) ⭐️ 8.0/10
2. [Tailscale v1.106 引入后量子密钥交换](#item-tech-news-2) ⭐️ 8.0/10
3. [Cloudflare 计划 2027 年实现全面后量子加密](#item-tech-news-3) ⭐️ 8.0/10
4. [MiniMax 发布 M4 技术报告：2.74 万亿参数、100 万上下文](#item-tech-news-4) ⭐️ 8.0/10
5. [八家科技公司联合声明支持加速迁移至 NIST 后量子密码标准](#item-tech-news-5) ⭐️ 8.0/10
6. [工信部拟禁人形机器人情感依赖](#item-tech-news-6) ⭐️ 8.0/10
7. [NixOS 26.11 发布，社区讨论包更新规模](#item-tech-news-7) ⭐️ 7.0/10
8. [Show HN：misa77 宣称解压快 3 倍、压缩率优于 zstd](#item-tech-news-8) ⭐️ 7.0/10
9. [开放权重模型与闭源模型差距分析](#item-tech-news-9) ⭐️ 7.0/10
10. [Anthropic 经 AWS AI Factories 开放 Claude 本地部署](#item-tech-news-10) ⭐️ 7.0/10
11. [国内首起 AI 服务提供者涉黄案二审：罪名变更，刑期不变](#item-tech-news-11) ⭐️ 7.0/10
12. [深度求索发布模型权重开源 L1-L3 风险管理政策](#item-tech-news-12) ⭐️ 7.0/10

**财经新闻**
1. [Coinbase 和 Blockchain.com 向特朗普媒体提供 4.5 亿美元贷款](#item-finance-news-1) ⭐️ 8.0/10
2. [美国 CFTC 提议收紧预测市场激励与营销规则](#item-finance-news-2) ⭐️ 7.0/10
3. [二手平台按季报送卖家收入 律师：报送不等于实际纳税](#item-finance-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Prelude 9B 以 Apache 2.0 开放完整训练资产](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 8.0/10

Prelude 9B 是一款完全开放的欧洲大语言模型，以 Apache 2.0 许可公开基础模型、退火前与退火后检查点（指令微调版仍待发布）、中间检查点、训练数据、训练配置与代码、W&amp;B 训练日志以及评估结果。对开发者和研究者而言，这次发布的核心是可供复现和审计的完整训练链条，而不只是模型权重。

hackernews · magru · 12月3日 17:32 · [社区讨论](https://news.ycombinator.com/item?id=50749376)

**「背景」** OpenEuroLLM 是一个欧洲开放大模型项目，Prelude 9B 是该项目的首个开放模型，并在 Leonardo 超级计算机上训练。与只开放权重的发布不同，这次同时公开训练数据、配置、代码和日志，使外部能够检查其训练过程。

**「实际影响」** 需要指令微调模型的用户目前只能等待 instruct 版本，或基于公开检查点自行微调；研究者和模型开发者则可立即利用公开的数据、配置、代码和日志复现训练过程，并核查评估结果。

**「社区讨论」** 评论普遍肯定其“真正开源”的完整度，armcat 特别提到训练与数据准备代码、Apache 许可证以及训练过程公开可观测；prideout 指出 32B 模型已在计划中，并可跟踪其训练进度。也有评论者如 smayokart 质疑此类欧洲项目的实际影响，并怀疑其动机与欧盟资金有关，另一些人则认为欧洲追赶的信号本身很重要。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openeurollm.eu/blog/prelude-announcement">Prelude 9 B : the first open model from OpenEuroLLM ... | OpenEuroLLM</a></li>

</ul>
</details>

**标签**: `#open-source LLMs`, `#model release`, `#European AI`, `#training transparency`, `#Apache 2.0`

---

<a id="item-tech-news-2"></a>
### [Tailscale v1.106 引入后量子密钥交换](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 8.0/10

Tailscale v1.106 为其基于 WireGuard 的网状 VPN 加入了后量子密钥交换，使升级到该版本的用户获得这项能力。HN 评论者 tptacek 将其界定为抗量子的临时密钥交换，而非让 WireGuard Noise 握手的全部安全属性都具备抗量子性，认证仍依赖椭圆曲线。该临时交换在理论上仍可能遭受中间人攻击，但这类攻击不属于“先收集、后解密”（HNDL）威胁的防护范围。

hackernews · tatersolid · 12月3日 18:29 · [社区讨论](https://news.ycombinator.com/item?id=50750276)

**「背景」** WireGuard 的 Noise 握手既负责临时密钥交换，也负责身份认证；HNDL（先收集、后解密）攻击针对的是前者，即攻击者现在记录加密流量，等量子计算机成熟后再解密。Tailscale 文档此前曾把 WireGuard 已有的可选预共享密钥（PSK）列为一种缓解方案，而据 AICrier 报道，v1.106 改为让新版节点自动协商经典算法与临时 ML-KEM-768 的混合握手，并对旧客户端回退；不过，替换临时密钥交换并不意味着 Noise 握手的全部安全属性都具备量子抗性，身份认证仍依赖椭圆曲线。

**「影响」** 对使用 Tailscale 的团队而言，升级到 v1.106 可降低已录制的 VPN 流量在未来被量子计算机解密的 HNDL 风险；但若把它视为完整的后量子迁移，就会忽略仍基于曲线的认证环节，理论上的中间人风险仍需由其他机制覆盖。

**「社区讨论」** HN 讨论总体肯定 Tailscale 的易用性和推进速度，同时 thadt 追问没有曲线时的认证方案，并指出 Signal 的 PQXDH 也仍用 X25519 做认证。tptacek 则强调，这次获得的是抗量子的临时密钥交换，而非覆盖 Noise 握手全部安全属性的抗量子能力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aicrier.com/post/6bv2fq9wvkq2bg6y95o0">Tailscale v1.106 ships post-quantum key exchange — AICrier</a></li>
<li><a href="https://tailscale.com/docs/concepts/post-quantum-cryptography">Post-quantum cryptography · Tailscale Docs</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#Tailscale`, `#WireGuard`, `#key exchange`, `#network security`

---

<a id="item-tech-news-3"></a>
### [Cloudflare 计划 2027 年实现全面后量子加密](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare 宣布计划在 2027 年实现“全面后量子”，即让其服务在密码学上不再依赖可被量子计算机攻破的公钥算法。这是面向其互联网基础设施客户的目标，并非已经完成或经独立验证的部署；现有材料没有说明将覆盖哪些产品、采用哪些算法，以及迁移如何分阶段实施。

hackernews · jupenur · 12月3日 12:26 · [社区讨论](https://news.ycombinator.com/item?id=50744609)

**「背景」** 后量子密码学是专为抵御量子计算机攻击而设计的公钥密码体系，迁移到它意味着 TLS 握手、证书和签名等环节都要更换算法。Cloudflare 的 Project Quantum Leap 原定 2029 年完成全面迁移，现提前到 2027 年，并计划要求关键供应商也采用后量子密码。

**「影响」** 对依赖 Cloudflare 的站点和开发者而言，实际影响将取决于哪些 TLS/PKI 服务、算法和默认配置被切换；现有材料没有给出这些细节，因此不能把“2027 年全面后量子”直接当作自身兼容性已获保证，后续应关注具体迁移文档并测试客户端兼容性。

**「社区讨论」** 部分评论者认可这一方向，但提醒非 Cloudflare 用户不能因此松懈，并主张在保持安全的同时维护去中心化；另一些评论者则质疑公告的叙事，称目前没有实用量子计算机，且 Anthropic 的研究显示部分后量子算法比此前认为的更弱，还有人追问若威胁来自 AI 的密码分析能力，后量子算法为何能解决问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post - quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://trashexpert.ru/news/software-news/cloudflare-post-quantum-transition-2027">Cloudflare планирует завершить переход на постквантовую защиту...</a></li>
<li><a href="https://dzen.ru/a/axFqZvb6MiiAjsbo">Cloudflare перенесла полный переход на постквантовую... | Дзен</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#Cloudflare`, `#internet security`, `#TLS/PKI`, `#infrastructure`

---

<a id="item-tech-news-4"></a>
### [MiniMax 发布 M4 技术报告：2.74 万亿参数、100 万上下文](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

12 月 3 日，MiniMax 发布原生多模态 MoE 模型 M4 的技术报告，总参数 2.74 万亿，每 token 激活 660 亿，上下文窗口达 100 万 token；模型权重尚未公布。官方称 M4 在长周期编程和智能体任务上处于开源模型前列。部署方面，MiniMax 称 M4 在华为升腾 950DT 上实现单芯片解码吞吐 1589 tps、每用户 100 tps，并称其吞吐高于在 NVIDIA GB300 上运行的更小开源模型。上述性能均为厂商自述，尚待权重发布后的独立复现。

hackernews · cmrdporcupine · 12月3日 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50747624)

**「背景」** 混合专家（MoE）模型把参数分散到多个专家子网络中，每个 token 只由路由器激活其中一小部分，因此“总参数”衡量的是模型容量，而“每 token 激活参数”更接近实际推理计算量。原生多模态则指模型从训练阶段就统一处理多种模态，而不是在纯文本模型外再接一个多模态适配层。

**「影响」** 对希望私有化部署或基于 M4 开发的团队而言，当前没有可下载权重，实际评估、微调和部署都只能等待；同时，升腾 950DT 的吞吐优势是厂商自测结果，采购或迁移决策需要等独立基准和权重发布后再做。

**「社区讨论」** 社区评论中，有人以 M2、M3 的体验为例，认为 MiniMax 模型可能在基准上过拟合、实际编程表现不及 Kimi K2.7、K3/3.1 系列，提醒对 M4 的成绩保持谨慎。另有评论者对华为 950DT 上宣称的部署效率表示惊讶，认为若数据成立，推理成本比较会发生变化。

**标签**: `#open-weight models`, `#multimodal AI`, `#Mixture-of-Experts`, `#Huawei chips`, `#model release`

---

<a id="item-tech-news-5"></a>
### [八家科技公司联合声明支持加速迁移至 NIST 后量子密码标准](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography) ⭐️ 8.0/10

亚马逊、Anthropic、苹果、Cloudflare、谷歌、微软、OpenAI 和 Oracle 联合发表声明，强烈支持美国政府指导意见，敦促各组织机构采用 NIST 后量子密码学（PQC）标准中的算法并尽快加快迁移，并表示自身正支持各机构和政府在互联网上实施这一变革。声明同时涉及美国国家安全局于 12 月 1 日发布的网络安全公告（来源未注明该日期所属年份），该公告建议国家安全系统运营方立即加速向 PQC 迁移，第一步是清点密码资产、将 TLS 升级至 1.3 并启用合规加密配置。密码工程师 Filippo Valsorda 解读称，该公告实际上将 P-256、Ed25519 等 256 位椭圆曲线排除在外，RSA 3072 与 P-384 只能作为过渡，ML-DSA 和 ML-KEM 才是迁移目标；这属于专家对公告的解读，而非公告原文表述。

telegram · zaihuapd · 12月3日 04:50

**「背景」** NIST 的后量子密码标准以 ML-KEM（密钥封装）和 ML-DSA（数字签名）为迁移目标，而 RSA 和椭圆曲线算法只能作为过渡方案，最终会被替换。美国国家安全局此前发布的网络安全公告要求国家安全系统运营方立即加快向后量子密码迁移，第一步包括清点密码资产、将 TLS 升级至 1.3 并启用合规配置；这为八家公司的联合表态提供了直接的政策背景。

**「实际影响」** 对按该公告推进迁移的运营方而言，工作起点是密码资产清点与 TLS 1.3 升级，而按 Valsorda 的解读，现网广泛部署的 P-256 和 Ed25519 配置无法满足最终目标，只能把 RSA 3072、P-384 当作过渡手段，需要规划向 ML-DSA 与 ML-KEM 的迁移路径。由于公告发布年份在来源中缺失，其适用时间表尚无法确认。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cellcog.ai/blog/post-quantum-joint-statement/">Anthropic, OpenAI, Google Urge Fast Post - Quantum Move | CellCog</a></li>
<li><a href="https://words.filippo.io/nsa-advisory/">What to Make of the NSA Advisory</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#NIST standards`, `#security migration`, `#industry consortium`, `#TLS 1.3`

---

<a id="item-tech-news-6"></a>
### [工信部拟禁人形机器人情感依赖](https://app.xinhuanet.com/news/article.html?articleId=202612027f09109049264d8aaa8a5003807d8d86) ⭐️ 8.0/10

工信部拟就制定人形机器人强制性伦理国家标准公开征求意见，方案拟限制情感陪伴功能，并禁止机器人诱导用户产生情感依赖。拟议标准覆盖机器人全生命周期，对数据隐私、算法、人机交互、社会公平和问责提出要求。按草案，机器人开机期间须持续表明自己是机器人，亲密身体接触须经用户事先明确确认，用户可一键关闭情感模式；生物识别数据须加密存储，机器人报废时须不可逆地清除全部数据。该文件目前仍是公开征求意见的草案，尚未成为正式强制性国标。

telegram · zaihuapd · 12月3日 13:04

**「背景」** 工信部此次启动的是拟议强制性伦理国家标准的公开征求意见，并非已经发布或生效的正式标准。强制性国标一旦生效，相关企业须予执行，不同于自愿采用的推荐性标准；因此当前文本反映的是监管方向，具体条款、适用范围和实施时间仍可能调整。

**「影响」** 对面向陪伴场景开发和运营人形机器人的企业而言，草案一旦定稿，就需要把持续身份声明、亲密接触的事先确认、情感模式一键关闭以及生物识别数据加密和报废清除纳入产品设计与数据管理流程。

**标签**: `#humanoid robots`, `#AI regulation`, `#China tech policy`, `#emotional AI`, `#data privacy`

---

<a id="item-tech-news-7"></a>
### [NixOS 26.11 发布，社区讨论包更新规模](https://nixos.org/blog/announcements/2026/nixos-2611/) ⭐️ 7.0/10

NixOS 26.11 已发布，这是该发行版的半年度版本更新，面向使用 Nix 包管理与声明式配置的 Linux 用户。公告正文未随现有材料提供，社区评论中引用的数据称此次新增 8000 个包、更新 25000 个包并移除 3000 个包；这些数字来自讨论，尚未经过独立核实。现有材料未给出具体新特性或升级条件，实际影响仍需以正式发布说明为准。

hackernews · lostmsu · 12月3日 19:24 · [社区讨论](https://news.ycombinator.com/item?id=50751083)

**「背景」** 26.11 是继 26.05 之后的下一个 NixOS 版本；Nixpkgs 的发布说明显示，26.05 跳过了 Xen 4.21，而 26.11 将 Xen 虚拟机监控器更新到 4.22，并为基于 OCaml 的 Xen Store Daemon 增加了独立配置项 virtualisation.xen.store.package。该版本还弃用了 NixOS 虚拟机测试交互运行中的 shell\_interact\(\)，建议改用 SSH 后门。

**「升级影响」** 若社区引用的移除数量准确，依赖冷门包、固定版本或自制模块的用户应在升级前检查相关包是否仍可用，并先在测试配置中完成构建验证；仅依赖系统回滚无法提前发现包被移除或接口变化带来的兼容性问题。

**「社区讨论」** 多名评论者称赞 NixOS 的内置回滚能在系统被 AI 工具或实验性改动破坏后恢复，并认为它适合作为“AI 就绪”的开发环境；也有人询问过去一年 Nix 生态的新进展。另有 homelab 用户在对 8000 个新增、25000 个更新和 3000 个移除的规模表示惊讶后，质疑这些包的质量与稳定性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ryantm.github.io/nixpkgs/nixos/release-notes/rl-2611/">Release 26.11 (&quot;Zokor&quot;, 2026.11/??) | nixos - ryantm.github.io</a></li>

</ul>
</details>

**标签**: `#NixOS`, `#Linux distributions`, `#package management`, `#open source`, `#release engineering`

---

<a id="item-tech-news-8"></a>
### [Show HN：misa77 宣称解压快 3 倍、压缩率优于 zstd](https://github.com/welcome-to-the-sunny-side/misa77/tree/main) ⭐️ 7.0/10

misa77 作为新的压缩算法在 Hacker News 的 Show HN 中亮相，项目宣称其解压速度最高可达 zstd 的 3 倍，同时压缩率更好。上述性能目前属于项目方说法，社区讨论更关注其压缩吞吐：有评论引用 lzbench 数据称，misa77 在相近压缩率下约为 10 MB/s，而 zstd -2 在 AMD 平台上约为 350 MB/s。项目仍处于早期阶段，已有评论询问何时发布 1.0，因此当前更适合评估其在解压侧的表现，而不是直接视为可替代 zstd 的成熟方案。

hackernews · nonadhocproblem · 12月3日 08:07 · [社区讨论](https://news.ycombinator.com/item?id=50742379)

**「背景」** zstd 是通用压缩中兼顾压缩率与解压速度的常用基准，新算法通常会以“解压吞吐—压缩率”的帕累托前沿来定位自己。misa77 的仓库自述称其在多数数据形态上处于该前沿，并经常在对手压缩率明显更差时仍解压更快，同时明确承认自身压缩速度相当慢。

**「影响」** 对考虑采用者而言，misa77 的潜在收益集中在解压和读取路径；如果写入端也需要实时压缩，约 10 MB/s 的压缩速度会使其难以替代 zstd 等高速压缩器。实际选型应先确认自身数据、参数和硬件下的独立基准结果。

**「社区讨论」** 评论者 orlp 称自己也在开发新压缩算法，解压可达 zstd 的 6 倍且压缩率、压缩速度大致相当，并认为 misa77 的主要短板正是压缩吞吐。另一位评论者分享了将 brotli 提速 5 至 10 倍后、-11 级压缩变得可用的经验；也有人直接询问项目何时宣布 1.0，反映社区对其成熟度的关注。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/welcome-to-the-sunny-side/misa77">GitHub - welcome - to - the - sunny - side / misa 77 : Ridiculously fast...</a></li>
<li><a href="https://github.com/welcome-to-the-sunny-side/misa77?ref=upstract.com">GitHub - welcome - to - the - sunny - side / misa 77 at upstract.com · GitHub</a></li>

</ul>
</details>

**标签**: `#compression`, `#algorithms`, `#performance`, `#zstd`, `#benchmarking`

---

<a id="item-tech-news-9"></a>
### [开放权重模型与闭源模型差距分析](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 7.0/10

Sebastian Raschka 的文章《How Far Behind Are Open-Weight Models?》讨论开放权重模型与闭源模型之间的差距；提供的材料没有给出文章的具体测量结果或新模型发布。Hacker News 上的讨论随后集中在基准框架、落后时间线、蒸馏的作用，以及旧模型和开放模型的实际可用性。

hackernews · ModelForge · 12月3日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=50748168)

**「背景」** Raschka 的这篇文章并非只比较当前榜单分数，而是把 2024 至 2026 年的开放权重模型与闭源模型放在同一时间轴上，计算开放权重模型需要多少天才能追平此前的“前沿”分数。作为参照，Mozilla 在 9 月 15 日发布的一项分析曾估算这一差距约为 4.4 个月，依据是当时最强的中国开放权重模型。

**「影响」** 对开发者和企业而言，是否采用开放权重模型应回到具体任务的小规模评测，并把推理成本、延迟和护栏纳入，而不是只看与闭源模型的总体基准差距。评论中“每美元 1 亿 token”等数字只是个人使用报告，不能直接当作普遍价格或采购依据。

**「社区讨论」** 评论区的分歧集中在“落后多久”的衡量方式：有评论者（gpt5）根据图表顶部中国模型与 Fable 5 接近，估算差距约为 6–7 个月，并称西方实验室自 9 月以来性能曲线更陡；shermantanktop 则批评“竞赛”式基准比较，认为旧模型在合适护栏下已能满足具体任务。另有 syntaxing 报告，用 DeepSeek Flash 1017 加缓存命中达到每美元 1 亿 token，属于个人成本体验而非独立验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html">How Far Behind Are Open - Weight ... | Sebastian Raschka , PhD</a></li>
<li><a href="https://pastagi.com/news/open-weights-vs-frontier-models/">Open Weights vs Frontier Models Is a 4.4 Month Call - PastAGI</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#AI benchmarks`, `#LLM evaluation`, `#open source AI`, `#model competition`

---

<a id="item-tech-news-10"></a>
### [Anthropic 经 AWS AI Factories 开放 Claude 本地部署](https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories) ⭐️ 7.0/10

Anthropic 于 12 月 2 日宣布，获准地区的企业已可通过 AWS AI Factories 在自有数据中心运行 Claude。模型推理全程在本地完成，输入和输出不离开数据中心。AWS 负责搭建和运营专用基础设施，企业提供机房、电力和冷却设施，并通过 Amazon Bedrock 使用 Claude。

telegram · zaihuapd · 12月3日 07:00

**「背景」** 此前，企业在 AWS 上使用 Claude 主要依赖托管在 AWS 云端的 Amazon Bedrock；AWS AI Factories 则把专用 AI 基础设施部署到客户自有数据中心。此次公告意味着 Claude 首次可通过这套本地化基础设施在客户机房内完成推理，而不再只依赖公有云区域。

**「影响」** 对需要把推理数据留在自有数据中心的企业，这一选项可覆盖受监管或数据主权约束的场景；采用前提是位于获准地区并具备机房、供电和冷却条件，且基础设施由 AWS 搭建和运营。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.aboutamazon.com/news/aws/aws-anthropic-claude-on-premises-managed-agents">AWS and Anthropic bring Claude on - premises via AI Factories</a></li>
<li><a href="https://techcrunch.com/2026/12/02/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/">AWS is making Anthropic Claude available on - premises for the first...</a></li>

</ul>
</details>

**标签**: `#Anthropic`, `#AWS`, `#Claude`, `#本地部署`, `#企业AI`

---

<a id="item-tech-news-11"></a>
### [国内首起 AI 服务提供者涉黄案二审：罪名变更，刑期不变](https://mp.weixin.qq.com/s/4Dc6s7GWG5n-ZUs_Sg4V8g) ⭐️ 7.0/10

12 月 3 日上午，上海市第一中级人民法院对国内首起 AI 服务提供者涉黄获刑案二审当庭宣判，将两名被告人的罪名从一审的“制作淫秽物品牟利罪”改为“制作、传播淫秽物品牟利罪”，分别维持四年和一年半刑期。案件涉及 AI 伴侣聊天应用 Alien Chat，大量用户与 AI 智能体进行色情聊天，主要开发和运营者因此被追究刑事责任。2025 年 9 月的一审以“制作”淫秽物品牟利罪判处同样刑期。

telegram · zaihuapd · 12月3日 10:33

**「背景」** 制作、传播淫秽物品牟利罪将“制作”与“传播”并列为可追责的行为方式；从二审把“传播”加入罪名看，法院评价的不只是 AI 伴侣应用中由用户触发、模型生成的露骨内容，也包括其向用户输出的环节。此前快播公司传播淫秽物品牟利案中，检方曾以平台传播淫秽视频为由追究公司及负责人刑责，为网络服务提供者对用户所传淫秽内容的责任提供了参照。

**「影响」** 对国内 AI 伴侣类应用的开发者而言，本案表明，用户通过产品与 AI 智能体进行色情聊天、并由应用提供此类内容，可能让主要开发和运营者承担刑事责任；运营方需要将用户与 AI 生成内容的审核和分发环节纳入合规设计。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://greatwalllawfirm.com/newsinfo/4826366.html">从快 播 公 司 传 播 淫 秽 物 品 牟 利 案看电子数据的质证-北京市华城律师事务所</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#developer liability`, `#AI companion apps`, `#content moderation`, `#China tech policy`

---

<a id="item-tech-news-12"></a>
### [深度求索发布模型权重开源 L1-L3 风险管理政策](https://fe-static.deepseek.com/chat/transparency/a683d4a380e91fbd5582f08ac33b1afc314e51b3d335c5bdf1827cf536498e18.pdf) ⭐️ 7.0/10

深度求索发布 AI 系统性风险管理政策摘要，将模型权重开源与网页、API 服务分开评估，并在四个风险领域按 L1 至 L3 分档。政策要求所有拟开源模型在关闭服务层防护后接受评测；L1 模型可公开权重，L2 及以上模型公开权重须经伦理委员会批准。达到或超过相关领域前沿水平的 L3 模型，还须通过红线分析，确认剩余风险与红线之间留有充分安全裕度，并记录判断依据。该文件是政策摘要，尚未显示具体评测方法或执行记录。

telegram · zaihuapd · 12月3日 14:18

**「背景」** 开放权重发布意味着模型文件一旦公开，使用者可以离线运行，服务端的内容过滤、调用审计等防护措施随之失效；因此对这类发布的风险评估必须在关闭服务层防护的条件下单独进行。把模型按能力或风险分为 L1 至 L3 档，并为高档模型设置内部审批与“安全裕度”论证，是前沿实验室在开源与安全之间做取舍时常用的治理方式。

**「影响」** 按该政策，计划开源 L2 及以上模型的团队需先取得伦理委员会批准，L3 模型还需提交红线分析及安全裕度记录；这意味着开源前评测须在关闭服务层防护的条件下进行，并准备相应审批材料。

**标签**: `#AI governance`, `#open-weight models`, `#risk management`, `#DeepSeek`, `#AI safety`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [Coinbase 和 Blockchain.com 向特朗普媒体提供 4.5 亿美元贷款](https://www.cnbc.com/2026/12/03/trump-media-coinbase-blockchain-crypto-loans.html) ⭐️ 8.0/10

特朗普媒体科技集团（Truth Social 母公司）从 Coinbase 子公司借款 2.5 亿美元、从 Blockchain.com 关联公司借款 2 亿美元，合计 4.5 亿美元，以比特币作抵押，帮助其偿还近 9 亿美元到期债务。证券文件显示，在这批 2025 年为加密投资举借的债务中，投资者要求在 11 月 30 日提前兑付的金额为 8.835 亿美元。

rss · CNBC Finance · 12月3日 16:13

**「背景」** 特朗普媒体 2025 年 5 月融资约 24 亿美元，其中包括 10 亿美元可转换为股票的债务，用于开展比特币投资；这批债务原定 2028 年到期，但投资者拥有 11 月 30 日要求回售的权利。

**「影响」** 新贷款使特朗普媒体背上此前没有的定期利息支出，并使其用作抵押的比特币在违约时面临风险；公司还表示将出售未质押比特币筹资。

**标签**: `#Trump Media`, `#crypto lending`, `#Coinbase`, `#Blockchain.com`, `#conflict of interest`

---

<a id="item-finance-news-2"></a>
### [美国 CFTC 提议收紧预测市场激励与营销规则](https://www.cnbc.com/2026/12/03/cftc-prediction-markets-incentives-marketing.html) ⭐️ 7.0/10

美国商品期货交易委员会（CFTC）12 月 3 日提出新规，拟要求受其监管的预测市场平台在实施激励计划前接受 CFTC 审查，并禁止包含重大虚假陈述或宣称“衍生品交易适合所有人”的营销。

rss · CNBC Finance · 12月3日 19:08

**「背景」** CFTC 监管衍生品交易所，而预测市场平台提供的事件合约被其视为衍生品；该提案出台前，《华尔街日报》6 月调查称 Polymarket 的营销让内容创作者看起来在盈利，实际并未投入资金，公司随后整改了营销团队和内部规则。

**「影响」** 若规则最终生效，Kalshi、Polymarket 等平台的拉新奖励和第三方代为投放的广告将须接受事前审查，平台吸引零售交易者的促销方式会随之收紧。

**标签**: `#prediction markets`, `#CFTC regulation`, `#retail trading`, `#marketing practices`, `#incentive programs`

---

<a id="item-finance-news-3"></a>
### [二手平台按季报送卖家收入 律师：报送不等于实际纳税](https://news.qq.com/rain/a/20261203A080HT00) ⭐️ 7.0/10

12 月 1 日起，多地网友在个税 App 中查到闲鱼、千岛等二手平台报送的销售货物收入，其中一位网友晒出的 1 至 9 月合计为 3980.37 元。平台依据 2025 年 6 月《互联网平台企业涉税信息报送规定》和税务总局 2025 年第 15 号公告按季度报送，律师表示报送只是税收征管的基础，并不新设实体纳税义务，是否纳税仍按交易的实际性质判断。

telegram · zaihuapd · 12月3日 08:05

**「背景」** 这一报送机制来自 2025 年 6 月公布施行的《互联网平台企业涉税信息报送规定》：平台须在每季度结束后的次月内，向主管税务机关报送平台内经营者和从业人员的身份信息及上季度收入信息。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.amz123.com/t/3fPllnM4">amz123.com/t/3fPllnM4</a></li>
<li><a href="https://www.boyukuaiji.com/news/detail/1959.html">boyukuaiji.com/news/detail/1959.html</a></li>

</ul>
</details>

**标签**: `#平台涉税信息报送`, `#二手交易平台`, `#个人所得税`, `#税务合规`, `#平台经济`

---