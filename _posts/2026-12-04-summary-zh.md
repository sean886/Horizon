---
layout: default
title: "Horizon Summary: 2026-12-04 (ZH)"
date: 2026-12-04
lang: zh
---

> 从 48 条内容中筛选出 17 条重要资讯。

---

**科技新闻**
1. [Cloudflare 计划 2027 年全面后量子化](#item-tech-news-1) ⭐️ 8.0/10
2. [Tailscale v1.106 引入后量子密钥交换](#item-tech-news-2) ⭐️ 8.0/10
3. [Raschka 分析开源权重模型与闭源模型的性能差距](#item-tech-news-3) ⭐️ 8.0/10
4. [Qwen4-35B-A3B 开源：百万上下文与 30 亿激活参数](#item-tech-news-4) ⭐️ 8.0/10
5. [Chrome 计划 2027 年停止信任 ECDSA P-256 CA 密钥](#item-tech-news-5) ⭐️ 8.0/10
6. [Trainium3 登陆 InferenceX，亚马逊拟对外销售自研芯片](#item-tech-news-6) ⭐️ 8.0/10
7. [MiniMax M4 技术报告：2.74 万亿参数与 100 万上下文](#item-tech-news-7) ⭐️ 8.0/10
8. [以太坊量子紧急硬分叉提案引发可行性质疑](#item-tech-news-8) ⭐️ 7.0/10
9. [Superlogical 的 AI 终端 Rex 向所有人开放](#item-tech-news-9) ⭐️ 7.0/10
10. [黄仁勋出席美参议院听证 芯片出口政策受关注](#item-tech-news-10) ⭐️ 7.0/10
11. [Prelude 9B 以 Apache 2.0 公开训练全流程](#item-tech-news-11) ⭐️ 7.0/10
12. [谷歌搜索全球推送 Gemini 4 Neon](#item-tech-news-12) ⭐️ 7.0/10

**科技博客**
1. [vLLM 首日支持 Qwen4-35B-A3B：小激活 MoE 的显存与开销优化](#item-tech-blog-1) ⭐️ 8.0/10
2. [AI 数学并不依赖暴力搜索](#item-tech-blog-2) ⭐️ 5.0/10

**财经新闻**
1. [加密货币政治捐助者向特朗普媒体提供 4.5 亿美元贷款](#item-finance-news-1) ⭐️ 8.0/10
2. [CFTC 提议收紧预测市场激励与营销规则](#item-finance-news-2) ⭐️ 7.0/10
3. [特朗普签署法案放宽美国电力设施监管](#item-finance-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Cloudflare 计划 2027 年全面后量子化](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare 计划在 2027 年实现全面后量子化，让其服务转向后量子密码。现有材料只呈现了公司的计划，未提供已完成迁移、独立验证结果或具体分阶段与兼容性安排。对依赖 Cloudflare 的网站和项目而言，后续需要关注迁移范围、客户端兼容性以及是否覆盖所有相关服务。

hackernews · jupenur · 12月3日 12:26 · [社区讨论](https://news.ycombinator.com/item?id=50744609)

**「背景」** 后量子密码学（PQC）指为抵御量子计算机攻击而设计的密码方案；Cloudflare 表示，该公司已推动这一方向近十年。Cloudflare 将这项计划称为 Project Quantum Leap，并把“全面后量子”的目标时间从 2029 年提前到 2027 年，理由是 AI 加速研究使迁移更加紧迫。

**「迁移影响」** 对使用 Cloudflare 边缘网络和 TLS 证书的站点而言，全面后量子迁移的截止时间已从 2029 年提前到 2027 年，且届时 TLS 证书将改用抗量子的 Merkle Tree Certificates；依赖现有证书链、握手协商或旧客户端的应用需要提前验证兼容性，否则可能在切换后遇到连接或证书校验问题。

**「社区讨论」** 评论区的态度并不一致：有评论者提醒对密码标准化过程中的政治与安全风险保持警惕，也有人质疑后量子算法并非针对 AI 密码分析设计，因而对“后量子”能否解决当前威胁存疑。另有评论者认为，Cloudflare 的推进不应让不依赖它的开发者放松自身的安全与去中心化工作。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post-quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://explainx.ai/blog/cloudflare-project-quantum-leap-fully-post-quantum-2027-december-2026">Cloudflare Project Quantum Leap: Fully Post-Quantum by 2027</a></li>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post-quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/cyber-security/cloudflare-accelerates-full-shift-to-post-quantum-encryption-amid-ai-driven-cracking-fears-tls-certificates-to-be-replaced-with-quantum-safe-merkle-tree-certificates-in-2027">Cloudflare accelerates full shift to post-quantum encryption ...</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#Cloudflare`, `#internet security`, `#cryptography`, `#infrastructure`

---

<a id="item-tech-news-2"></a>
### [Tailscale v1.106 引入后量子密钥交换](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 8.0/10

Tailscale v1.106 引入后量子密钥交换，用于保护经其隧道传输的流量，目标是降低“先收集、后解密”攻击的风险。该功能面向使用 Tailscale 建立连接的用户和运维者；目前公开信息只说明密钥交换环节的改动，并未声称整个 Noise 握手或隧道外的数据都获得同等后量子保护。

hackernews · tatersolid · 12月3日 18:29 · [社区讨论](https://news.ycombinator.com/item?id=50750276)

**「背景」** “先收集、后解密”攻击指对手现在录制加密流量，等量子计算机足够强后再解密，因此需要让握手本身具备后量子安全性。Tailscale 在标准 WireGuard 之上叠加一次临时的 ML-KEM-768 密钥协商，并且只有在隧道两端都运行 v1.106 或更高版本时才会启用这一混合握手。

**「影响：保护范围限于隧道内密钥交换」** 对通过 Tailscale 隧道传输敏感数据的组织，v1.106 的量子抗性密钥交换可降低“先收集、后解密”风险，但保护范围仅限隧道内的临时密钥交换；隧道两端应用、隧道外链路和静态数据仍需另行防护。社区讨论还指出，这并不使 WireGuard/Noise 握手的全部安全属性都具备量子抗性。

**「社区讨论」** tptacek 在讨论中指出，这项改动提供的是抗量子的临时密钥交换，并不覆盖 WireGuard Noise 握手的所有安全属性；该交换理论上仍可被中间人攻击，但中间人不在 HNDL 威胁模型内。gz5 则补充了实际用途：可以用 Tailscale 把尚未支持后量子加密的应用和基础设施纳入隧道，从而在隧道内获得针对“先收集、后解密”的缓解，但隧道外环节和静态数据仍需另行处理。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.technobezz.com/news/tailscale-adds-post-quantum-key-exchange">Tailscale v1.106 Adds Post-Quantum Key Exchange Between ...</a></li>
<li><a href="https://daily.dev/posts/post-quantum-key-exchange-in-tailscale-v1-106-02odwhknp">Post-quantum key exchange in Tailscale v1.106 - daily.dev</a></li>
<li><a href="https://tailscale.com/blog/pqc-key-exchange">Post - quantum key exchange in Tailscale v1.106</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#Tailscale`, `#WireGuard`, `#network security`, `#VPN`

---

<a id="item-tech-news-3"></a>
### [Raschka 分析开源权重模型与闭源模型的性能差距](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 8.0/10

Sebastian Raschka 发表了一篇分析，比较开源权重模型与闭源模型的能力差距，面向需要选型的开发者和 AI 从业者。文章属于解释性对比，并未发布新模型或新的独立测量结果；从可获得的摘要看，文章没有给出可核验的具体基准分数或版本对比，因此无法确认差距的确切月数。Hacker News 的讨论随后集中在基准测试能否代表实际任务表现，以及开源模型在算力和信息不对称下为何仍能保持接近。

hackernews · ModelForge · 12月3日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=50748168)

**「背景」** Raschka 的这项比较把 2024 至 2026 年的开源权重模型与闭源 LLM 放在同一时间轴上，按天计算开源模型追平此前前沿分数所需的时间；这正是理解“落后多久”这一问题的测量基础。

**「社区讨论」** 评论区对差距大小和基准可信度存在分歧：有评论者按图表估算，顶尖中国模型与某闭源版本约差 6–7 个月；也有人认为基准分数会被“刷榜”扭曲，实际任务中较旧的模型配合护栏已经够用。另有用户报告，使用 DeepSeek Flash 1017 加缓存可将成本降至每美元 1 亿 tokens、每月约 7 美元，并称已半年未为前沿模型付费。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html">How Far Behind Are Open - Weight ... | Sebastian Raschka , PhD</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#AI benchmarks`, `#LLM competition`, `#open source AI`, `#model evaluation`

---

<a id="item-tech-news-4"></a>
### [Qwen4-35B-A3B 开源：百万上下文与 30 亿激活参数](https://huggingface.co/Qwen/Qwen4-35B-A3B) ⭐️ 8.0/10

千问团队于 12 月 4 日在魔搭社区和 Hugging Face 开源了 Qwen4-35B-A3B 的模型权重，开发者可按 Apache 2.0 协议免费下载、部署并商用。该模型为原生多模态混合专家架构，支持百万词元上下文，每次推理激活 30 亿个参数；团队称量化版本可在单张显卡上运行。社区成员引用的 Artificial Analysis 数据显示，其 AA Intelligence Index v5.0.2 得分为 25，低于 Mistral Large 4 的 26 和 Qwen3.8-Flash-Next 的 28。

hackernews · Philpax · 12月4日 02:12 · [社区讨论](https://news.ycombinator.com/item?id=50755448)

**「背景」** 混合专家（MoE）模型由多个专家子网络组成，推理时只激活其中一部分参数，因此“总参数”和“每次激活参数”是两个不同指标；Qwen4-35B-A3B 的名称即对应约 350 亿总参数、约 30 亿激活参数。该模型以 Apache 2.0 协议开放权重，并支持百万词元上下文和原生多模态输入，这使它可以直接用于本地部署与商用。

**「影响」** 对希望本地或私有部署的开发者，Apache 2.0 许可和官方所称的单卡量化运行降低了试用与商用门槛；但社区实测提到，它在复杂任务指令遵循和工具调用上仍落后于 Qwen3.8-Flash-Next，选型时需按实际负载验证。

**「社区讨论」** 社区反馈分成两路：有用户报告在 RTX 6000 96GB 上以 NVFP4 和 DFlash2 跑到 438 t/s（4 路、100 万上下文），认为编码表现不错，但复杂任务的提示遵循仍不及 Qwen3.8-Flash-Next；也有人称其图像转 HTML 是首个能还原页面“S”曲线的本地模型，不过即使做到了效果也有限，且工具调用欠佳。另有评论看好这一尺寸形成微调生态，Unsloth 已提供 GGUF 量化权重及选择图表。

**标签**: `#Qwen4`, `#LLM release`, `#open-weight models`, `#local inference`, `#Artificial Analysis benchmarks`

---

<a id="item-tech-news-5"></a>
### [Chrome 计划 2027 年停止信任 ECDSA P-256 CA 密钥](https://blog.google/security/keeping-https-connections-safe-in-chrome/) ⭐️ 8.0/10

Chrome 安全团队 12 月 3 日宣布，计划自 2027 年 3 月 15 日起停止信任使用 ECDSA P-256（secp256r1）密钥的 CA；证书链依赖这些 CA 的网站必须更换证书，否则访问时会看到全屏警告。该措施目前是公布的计划，并非已经生效的信任策略。同日 Mozilla 表示，因美国国安局建议尽快迁移到后量子密码，Firefox 将调整密钥共享配置：在无法使用混合后量子方案时优先选择 P-384 而不是 P-256。

hackernews · arwt · 12月4日 05:16 · [社区讨论](https://news.ycombinator.com/item?id=50756729)

**「背景」** ECDSA P-256（secp256r1）是当前 HTTPS 证书链中常见的 CA 密钥类型之一，Chrome 此次计划停止信任的是证书链上的这类 CA 密钥，而非末端站点证书。Google 表示其推进后量子密码（PQC）已有十余年，并正加快迁移；同日 Mozilla 说明 Firefox 会优先使用混合后量子密钥交换 X25519MLKEM768，无法使用时优先 P-384 而非 P-256。

**「对站点与 CA 的直接影响」** 对于证书链锚定在使用 ECDSA P-256 密钥的 CA 下的网站，2027 年 3 月 15 日之后在 Chrome 中会触发全屏警告页，因此运营方需要在截止日期前更换证书，并确认中间证书不再依赖 P-256 CA 密钥；CA 则需提前签发替代证书并公布迁移时间表。与此同时，Mozilla 表示 Firefox 在无法使用混合后量子方案时会优先选择 P-384 而非 P-256，因此需要同时兼容这两款浏览器的运维方，应确认所选曲线和两条信任路径都能正常工作。

**「社区讨论」** 有评论者把该政策与 Bruce Schneier 转述的“ECC P-256 已被攻破”传闻联系起来，认为这指向 ECC 安全性被实质性削弱，但该说法没有给出技术细节，属于未经证实的推测。另有读者追问，为何浏览器倾向采用 X25519MLKEM768 而非 SecP384r1MLKEM1024 混合方案，以及限制是否仅针对 secp256r1 而不包括 secp256k1。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/security/keeping-https-connections-safe-in-chrome/">Keeping HTTPS Connections Safe in Chrome - The Keyword</a></li>
<li><a href="https://thehackernews.com/2026/12/google-chrome-to-distrust-p-256-ca-keys.html">Google Chrome to Distrust P-256 CA Keys in March 2027 Amid ...</a></li>
<li><a href="https://blog.mozilla.org/en/mozilla/post-quantum-transition/">Accelerating Mozilla&#x27;s post-quantum cryptography transition</a></li>
<li><a href="https://www.ghacks.net/2026/12/03/firefox-speeds-up-post-quantum-plans-after-nsa-and-tech-giants-warn-about-ai-code-breaking/">Firefox Speeds Up Post-Quantum Plans After NSA and Tech ...</a></li>

</ul>
</details>

**标签**: `#TLS/HTTPS`, `#ECDSA P-256`, `#post-quantum cryptography`, `#Chrome`, `#PKI`

---

<a id="item-tech-news-6"></a>
### [Trainium3 登陆 InferenceX，亚马逊拟对外销售自研芯片](https://newsletter.semianalysis.com/p/the-everything-store-now-sells-annapurna) ⭐️ 8.0/10

SemiAnalysis 在 Re:Invent 2026 后称，亚马逊 Trainium3 已进入 InferenceX 基准，并在每美元性能上优于 GB300；这是该机构的基准与微基准分析结果，并非独立第三方统一测试。文章还披露亚马逊推出基于 SRAM 的低延迟解码芯片 Trainium3SR，并预告 Trainium4、Graviton5 以及系统与网络架构的更多细节。亚马逊 CEO Andy Jassy 已在 2026 年第三季度财报电话会上表示，Trainium3 将于明年对外销售，不再只通过 AWS 租用。这一计划与 2025 年 12 月的重组直接相关：Annapurna 被置于 Peter DeSantis 领导的独立组织，直接向 Jassy 汇报，并拥有 AWS 之外的独立损益。

rss · Semianalysis · 12月4日 04:01

**「背景」** 在 2025 年 12 月的重组中，Amazon 将内部芯片团队 Annapurna 划归 Peter DeSantis 领导的独立组织，直接向 CEO Andy Jassy 汇报，而不是向 AWS CEO Matt Garman 汇报，使其拥有独立于 AWS 的损益。SemiAnalysis 此前在 Trainium2 深度分析中判断 Amazon 正朝着在芯片、系统和编译框架层面具备竞争力的自研 AI 芯片前进，并在一年后把 Trainium3 称为“Amazon Basics TPU”。

**「影响」** 若按该时间表推进，亚马逊将从 AWS 的芯片租用方变成商用芯片供应商，客户可在 GB300 之外评估 Trainium3；但 SemiAnalysis 的性价比优势目前只是其自身的基准结论，实际采购还需考察软件栈、系统集成与供货。

**标签**: `#Amazon Trainium`, `#AI accelerators`, `#custom silicon`, `#hardware benchmarking`, `#semiconductor analysis`

---

<a id="item-tech-news-7"></a>
### [MiniMax M4 技术报告：2.74 万亿参数与 100 万上下文](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax 于 12 月 3 日发布 M4 技术报告，称这是总参数 2.74 万亿、每 token 激活 660 亿的原生多模态 MoE 模型，上下文窗口达 100 万 token；模型权重尚未公布。官方还称 M4 在长周期编程和智能体任务上居开源模型前列，并在华为升腾 950DT 上实现单芯片解码吞吐 1589 tps、每用户 100 tps，高于在 GB300 上运行的更小开源模型。上述性能均为厂商说法，尚待独立验证。

telegram · zaihuapd · 12月3日 15:09

**「背景」** 混合专家（MoE）架构把大量参数分散到多个专家子网络，每个 token 只路由其中少数几个，因此“总参数 2.74 万亿、每 token 激活 660 亿”说明模型容量与单次推理计算量之间存在巨大差距；这也是 M4 能在单芯片上宣称高解码吞吐的前提。MiniMax 官方博客与 GitHub 仓库都把 M4 描述为“开放权重”的原生多模态模型，并公布了 100 万 token 上下文规格，但目前公开的可核验材料只有技术报告本身，权重尚未发布。

**「部署影响」** 对希望自托管或基于升腾 950DT 规划容量的团队来说，目前既拿不到 M4 权重，也无法复现“单芯片 1589 tps、每用户 100 tps”的厂商数据；升腾 950DT 按华为公布的时间表在 2026 年第四季度出货，短期只能等待权重和独立基准。评估时应把 M4 与 Kimi K3.1 的跨硬件对比视为厂商声明，先在自身的长上下文和智能体负载上验证，再决定是否迁移。

**「社区讨论」** 有评论者引用官方博客称，M4 在升腾 950DT 上以每用户 100 tps 输出时，吞吐达到在 GB300 上运行 Kimi K3.1 的 3 倍，并强调 950DT 的 HBM 容量和算力分别只有 GB300 的 50% 和 13%；这一说法目前仍属厂商宣称。另有用户根据 M2、M3 的使用经验提醒其可能过度拟合基准测试、实际编程表现不及 Kimi K2.7/K3.1，建议对 M4 的实际能力保持谨慎。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M 4 : The Intelligence Frontier Under Compute Constraints...</a></li>
<li><a href="https://github.com/MiniMax-AI/MiniMax-M4">GitHub - MiniMax -AI/ MiniMax - M 4 · GitHub</a></li>
<li><a href="https://www.spheron.network/blog/huawei-ascend-950-vs-nvidia-b300-b200-llm-inference-2026/">Huawei Ascend 950 vs NVIDIA B300 and B200 for LLM Inference:</a></li>

</ul>
</details>

**标签**: `#MiniMax M4`, `#MoE`, `#multimodal AI`, `#long context`, `#Huawei Ascend`

---

<a id="item-tech-news-8"></a>
### [以太坊量子紧急硬分叉提案引发可行性质疑](https://ethresear.ch/t/how-to-hard-fork-to-save-most-users-funds-in-a-quantum-emergency/18901) ⭐️ 7.0/10

ethresear.ch 上的一项研究提案讨论：若发生大规模量子攻击，以太坊如何通过硬分叉保住多数用户资金。讨论中的思路包括在确认出现大规模盗币后回滚相关区块，但该提案目前只是研究设想，并非已实施升级，也没有可验证的部署时间表。其关键假设是量子计算机能由已暴露的公钥反推私钥，因此有过交易的地址尤其脆弱。

hackernews · olaird25 · 12月3日 20:15 · [社区讨论](https://news.ycombinator.com/item?id=50751763)

**「背景」** 该提案于 2024 年 3 月在 ethresear.ch 发布，讨论以太坊在量子紧急情况下如何通过硬分叉保住多数用户资金。其后续讨论提出的目标是让以太坊接入后量子签名方案，同时保持与现有 ECDSA 的向后兼容。

**「影响」** 按该提案执行硬分叉恢复时，风险分层取决于地址是否已暴露公钥：以太坊外部账户只有在从未发起过交易时公钥才保持隐藏，一旦转过账，公钥就已公开，这类地址在量子攻击下最先受影响（tool-3-2）。对用户而言，实际动作是先确认自己哪些地址发过交易，并把这些资产迁往新的抗量子方案，而不是等分叉发生；对在以太坊上发行稳定币或代币化资产的团队，管理密钥同样是单点风险，需要提前规划抗量子密钥迁移（tool-3-3）。

**「社区讨论」** 评论者 Animats 认为，以太坊早期曾为 DAO 事件回滚，但如今追溯取消交易更难：资金可能已转移到链外，且众多依赖以太坊的代币会被一并回滚并可能提起诉讼。AnotherGoodName 则围绕公钥暴露提问：地址静止时公钥虽经哈希隐藏，但一笔交易会公开公钥，量子突破后可据此推导私钥；a\_ba 还质疑为何加密资产比传统银行体系更容易受到量子威胁冲击。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ethresear.ch/t/how-to-hard-fork-to-save-most-users-funds-in-a-quantum-emergency/18901">How to hard-fork to save most users&#x27; funds in a quantum emergency</a></li>
<li><a href="https://ethresear.ch/t/how-to-hard-fork-to-save-most-users-funds-in-a-quantum-emergency/18901?page=2">How to hard-fork to save most users&#x27; funds in a quantum emergency</a></li>
<li><a href="https://dev.to/extropy/the-quantum-event-horizon-cryptographic-vulnerabilities-in-the-ethereum-network-23a9">The Quantum Event Horizon: Cryptographic Vulnerabilities in ...</a></li>
<li><a href="https://postquantum.com/quantum-threat-crypto/ethereum-quantum-vulnerabilities/">Ethereum&#x27;s Five Quantum Vulnerabilities</a></li>

</ul>
</details>

**标签**: `#quantum computing`, `#ethereum`, `#blockchain security`, `#hard fork`, `#cryptocurrency`

---

<a id="item-tech-news-9"></a>
### [Superlogical 的 AI 终端 Rex 向所有人开放](https://www.superlogical.com/updates/rex-available-to-everyone) ⭐️ 7.0/10

Superlogical 宣布，其面向 AI 代理和多代理终端工作流的 Rex 已向所有人开放；这是一次可用性发布，并未披露技术细节。联合创始人 Mitchell Hashimoto 在 Hacker News 讨论中参与答疑。对已经使用 Claude Code、Codex、tmux 或 SSH 的开发者来说，Rex 相比现有工具的具体优势仍不够清楚，评论中也有人担心运行闭源终端带来的信任风险。

hackernews · kylebarron · 12月3日 17:20 · [社区讨论](https://news.ycombinator.com/item?id=50749139)

**「背景」** Rex 是 Mitchell Hashimoto 在 HashiCorp 之后创立的 Superlogical 推出的首款产品，定位为面向 AI 编码代理的终端和多路复用器，提供 macOS、Windows 客户端，以及可运行在 Linux 和 FreeBSD 上的服务端。它不自带 AI 聊天助手，而是通过 OSC 7501 协议让 Rex 窗格中的程序上报空闲、工作、完成、阻塞或出错等状态。

**「影响」** 对已经在 Claude Code、Codex、OpenCode 或 Pi 中运行 AI agent 的开发者，Rex 的 \`rex skill setup\` 会安装 Rex skill 和会话钩子，使 agent 能够开标签页、拆分窗格、读取终端屏幕内容并直接输入；这意味着采用前需要把终端控制权限和闭源信任边界纳入评估——Rex 是 Superlogical 的专有终端，虽然与开源 Ghostty 共用 libghostty 引擎。

**「社区讨论」** 有评论者表示，安装后仍不明白 Rex 解决了什么问题，并追问它相对 Ghostty、Claude Code、Codex、tmux 和 SSH 的差异；另一位已使用约一周的早期用户则希望看到熟练用户的操作演示。也有评论者明确表示不愿在闭源终端中输入所有内容，认为这构成显著信任风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://terminaltrove.com/terminals/rex-terminal/">Rex by Superlogical - Terminal and Multiplexer</a></li>
<li><a href="https://www.mindstudio.ai/blog/rex-terminal-mitchell-hashimoto">Rex : Mitchell Hashimoto &#x27;s New Terminal Built for AI Coding Agents</a></li>
<li><a href="https://news.sulat.com/2026/11/18/rex-superlogical-deep-dive/">Rex deep dive: how Superlogical ’s terminal ... - Sulat AI &amp; Tech News</a></li>
<li><a href="https://terminaltrove.com/terminals/rex-terminal/">Rex by Superlogical - Terminal and Multiplexer</a></li>

</ul>
</details>

**标签**: `#AI coding agents`, `#developer tools`, `#terminals`, `#product launch`, `#open source`

---

<a id="item-tech-news-10"></a>
### [黄仁勋出席美参议院听证 芯片出口政策受关注](https://www.politico.com/news/2026/12/03/jensen-huang-senate-testimony-01192031) ⭐️ 7.0/10

Nvidia 首席执行官黄仁勋于 12 月 3 日出席美国参议院委员会听证，听证涉及 AI 芯片出口政策。Politico 将他的表现描述为“defiant”（对抗姿态），但所给材料没有提供证词原文或完整听证记录，因此他是否作出新的政策承诺、议员提出了哪些具体要求，均无法从现有信息确认。当前可核实的是这次露面及其引发的定性争议，而不是一项已宣布或已生效的出口管制变化。

hackernews · JumpCrisscross · 12月3日 23:09 · [社区讨论](https://news.ycombinator.com/item?id=50753804)

**「背景」** 美国对先进 AI 芯片的对华出口设有管制，而 Nvidia 芯片流入中国的问题正是这场听证会的焦点。Huang 在作证时承认，含有其先进 AI 芯片的计算机被走私到中国，但表示公司并未知情允许受限技术售往中国；Nvidia 还新设了首席合规官职位，其职责范围“远超”出口管制监督。

**「合规收紧」** 黄仁勋在听证会上提出加强英伟达合规体系，包括新设首席合规官、设立董事会国家安全与出口管制委员会，并部署用于追踪芯片流向的技术。对使用英伟达芯片的客户和合作伙伴而言，这意味着更严格的最终用途、出口管制和芯片位置核查，相关采购与部署流程可能因此增加合规审查环节。

**「社区讨论」** 多名自称看完整场听证的评论者反驳“defiant”的定性，认为黄仁勋更像是在认真倾听或刻意克制，也有人称其表现准备不足；这些是观众评价，并非对听证记录的独立核实。另有评论者批评该标题带有倾向性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.aljazeera.com/news/2026/12/3/nvidia-ceo-jensen-huang-testifies-before-us-senate-key-takeaways">Nvidia CEO Jensen Huang testifies before US Senate ... | Al Jazeera</a></li>
<li><a href="https://www.cnbc.com/2026/12/03/jensen-huang-senate-testimony-takeaways.html">Jensen Huang hearing takeaways: Nvidia CEO grilled by Senate</a></li>
<li><a href="https://www.aljazeera.com/news/2026/12/3/nvidia-ceo-jensen-huang-testifies-before-us-senate-key-takeaways">Nvidia CEO Jensen Huang testifies before US Senate ... | Al Jazeera</a></li>
<li><a href="https://www.cnbc.com/2026/12/03/jensen-huang-senate-testimony-takeaways.html">Jensen Huang hearing takeaways: Nvidia CEO grilled by Senate</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#AI chips`, `#export controls`, `#US Senate`, `#semiconductor policy`

---

<a id="item-tech-news-11"></a>
### [Prelude 9B 以 Apache 2.0 公开训练全流程](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 7.0/10

Prelude 9B 以 Apache 2.0 发布，公开基础模型、退火前与退火后检查点（instruct 版尚未发布）、中间检查点、训练数据、训练配置与代码、W&amp;B 训练日志及评测结果。发布信息称这是一次完全开放的欧洲 LLM 发布，并提供公开的训练可观测性；对希望复现、审查或基于该模型继续开发的开发者和研究者有直接价值。现有材料没有显示其性能有突破性表现，社区提到的后续 32B 模型和公开训练进度页面也表明更大规模版本仍在推进中。

hackernews · magru · 12月3日 17:32 · [社区讨论](https://news.ycombinator.com/item?id=50749376)

**「背景」** OpenEuroLLM 是欧洲推动开放多语言大模型的合作项目，Prelude 9B 是该项目的首个模型，定位为实验性的 9B 密集基础模型。按项目说明，它提供中间检查点与训练资源；此次发布的是基础模型，而非经过指令微调或对齐的助手模型。

**「对开发者的影响」** 开发者可直接在 Apache 2.0 许可下复用 Prelude 9B 的基础模型、退火前后及中间检查点、训练数据和代码，用于复现实验或继续微调；公开的 W&amp;B 日志与评测结果也让外部能够核查训练过程，而不必只依赖发布方结论。项目方还获得 EuroHPC 在 LUMI、Leonardo、Jupiter 和 MareNostrum5 上超过 1000 万 GPU 小时的战略算力，这为持续公开训练和后续版本迭代提供了资源基础。

**「社区讨论」** 评论肯定其 Apache 2.0 许可和训练透明度，认为这是少见的真正开源模型；也有评论质疑此类欧洲项目的实际影响力，担心主要动机是获取欧盟资金，并希望后续推出视觉模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openeurollm.eu/prelude">Prelude 9B | OpenEuroLLM</a></li>
<li><a href="https://explainx.ai/blog/openeurollm-prelude-9b-training-data-code-apache-december-2026">OpenEuroLLM Prelude 9B: Full Training Data and Code Under ...</a></li>
<li><a href="https://openeurollm.eu/blog/strategic-access-EuroHPC-OpenEuroLLM">OpenEuroLLM</a></li>

</ul>
</details>

**标签**: `#open-source LLM`, `#model release`, `#Europe AI`, `#training transparency`, `#Apache 2.0`

---

<a id="item-tech-news-12"></a>
### [谷歌搜索全球推送 Gemini 4 Neon](https://x.com/Google/status/2128672364518887798) ⭐️ 7.0/10

据该条目，谷歌于 12 月 4 日宣布，在搜索的 AI 模式中面向全球 Google AI Pro 和 Ultra 订阅用户推送 Gemini 4 Neon；用户可在模型下拉菜单中选择该模型，用于处理较复杂、需要多步分析的问题。该信息来自一条简短转帖，未提供模型参数、基准测试、分阶段可用范围或独立验证，因此推送规模和实际能力仍不明确。

telegram · zaihuapd · 12月4日 05:52

**「背景」** Gemini 4 Neon 并非首次亮相：Google 在 11 月 18 日的博客中表示，该模型当时已开始在 Gemini API、Google AI Studio、面向企业的 Gemini、Google Antigravity 以及 Gemini 应用中向 Pro 和 Ultra 订阅用户推送。此次变化是把同一模型接入搜索的 AI 模式，并允许订阅用户从模型下拉菜单中选择它来处理较复杂、多步分析的问题。

**「对订阅用户的影响」** 对全球 Google AI Pro 和 Ultra 订阅用户而言，实际变化是需要在 AI 模式的模型下拉菜单中自行选择 Gemini 4 Neon，才能用它处理需要多步分析的问题；来源未说明默认模型是否随之改变。第三方 API 平台 Kie.ai 已提供该模型的 API 接入，并标注其支持 1M token 上下文，这意味着同一模型也可在搜索之外以编程方式调用；但 BenchLM 显示该模型目前仅有 31 条可展示的评测记录、尚无完整基准覆盖，因此它在搜索场景中的实际提升仍缺乏独立测量。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/">Introducing Gemini 4 Neon - The Keyword</a></li>
<li><a href="https://benchlm.ai/models/gemini-4-neon">Gemini 4 Neon Benchmarks , Pricing &amp; Speed (November 2026)</a></li>
<li><a href="https://kie.ai/gemini-4-neon">Gemini 4 Neon API: 1M-Token Context Model | Kie.ai</a></li>

</ul>
</details>

**标签**: `#Google Gemini`, `#Google Search`, `#AI Mode`, `#model rollout`, `#subscription AI`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM 首日支持 Qwen4-35B-A3B：小激活 MoE 的显存与开销优化](https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b) ⭐️ 8.0/10

rss · vLLM Blog · 12月4日 00:00

**「背景」** Qwen 发布 Qwen4 系列首个开源模型 Qwen4-35B-A3B：35B 总参数、3B 激活的多模态 MoE，另有 20B 参数的 N-gram 嵌入表和 2B 的 MTP 模块，原生 1M token 上下文。要在单卡上装下模型加完整 1M 上下文、并做到发布当天即可服务，显存占用与每步固定开销是主要障碍。

**「方案」** vLLM 当天在 NVIDIA Blackwell/Hopper、AMD MI350X/MI355X 和阿里平头哥镇武 PPU 上支持该模型。模型 40 层组成 10 个块，每块三层 Gated DeltaNet 加一层 Qwen 稀疏注意力（QSA），后接 256 专家 top-8 MoE；只有 10 个 QSA 层保留 KV 缓存，且使用模型训练时已适配的 NVFP4，比 BF16 小 3.6 倍，再配合 DeltaNet 的固定状态，把 1M 上下文压到 8 GiB（若 40 层全用 BF16 全注意力则需 80 GiB）。20B 的 N-gram 表放在锁页主机内存，在上一层计算时通过旁路流按需取行，于是 FP8 权重 39.7 GB 加 20.5 GB 表即可单卡运行。作者强调 3B 激活让解码步极短（B300 上单请求约 4 ms），所以优化都针对周边开销：MTP 第 2、3 步改为在 GPU 上原地更新索引元数据，合并为一次 CUDA 图重放；采样内核把词表切分到多个 SM，避免 4 token 的验证步只用到 148 个 SM 中的 4 个；并用 PDL 重叠门控残差与 DeltaNet 链上的短依赖内核。实测 B300+FP8 单请求 514 tok/s、P50 TPOT 1.91 ms、TTFT 46 ms，4 并发时每请求 336 tok/s。RL 方面，开启 VLLM\_BATCH\_INVARIANT=1 后，GB200 上 rollout 与 Megatron-LM（mLite）训练的 logprob 逐位一致（10 步 DAPO 共 682,536 bit 零不一致，关闭时为 97.8% token 发散），代价是 rollout 吞吐降至标准模式的 92.7%（6,322 tok/s）。

**「启示」** 作者认为，对激活参数很小的 MoE，需要同时做架构感知的显存布局（NVFP4 KV 缓存 + 主机端嵌入表）和针对 CPU、内核启动与采样开销的工程优化，1M 上下文单卡服务与 day-0 的训练-推理位级一致才成为可能；而这类收益必须连同吞吐折损一起衡量。

**标签**: `#vLLM`, `#Qwen4`, `#MoE inference`, `#batch invariance`, `#NVFP4 KV cache`

---

<a id="item-tech-blog-2"></a>
### [AI 数学并不依赖暴力搜索](https://seangoedecke.com/ai-mathematics-does-not-rely-on-brute-force/) ⭐️ 5.0/10

rss · Sean Goedecke · 12月4日 00:00

**「背景」** 常见看法把 AI 的“创造力”归因于暴力搜索：生成海量候选，再由 Lean 等验证器筛选；在数学中就是猜数百万条证明并碰巧通过检查。作者认为现有证据不支持这种解释。

**「方案」** 作者承认多数过程不公开、证据多为二手陈述，但认为公开线索指向“先自然语言推理，后 Lean 形式化”。OpenAI 八月成果先找到证明并整理成稿，之后才形式化；十月 ETH 反例在 10 月 16 日以自然语言发现、17 日形式化；Buzzard 称五月 Unit Distance 反例由另一团队一周后才形式化，其同事也用 Sol 得到反例、再用 Fable 做 Lean；Anthropic 的黎曼猜想下界工作同样先非正式完成，公开子代理记录没有 Lean 代码而满是自然语言推理。作者也承认 AlphaProof 走形式化搜索、Aristotle 混合两种路线，但它们不是头条成果的主导方式。对于“LLM 只是组合已有思想”，他认为这至多算广义暴力，更像人类数学家而非穷举证明器，且目前尚无全新数学思想。他最后猜测，人们偏爱暴力解释，是为了维持“AI 不可能有创造性洞见”的信念，把突破说成抄袭、无意义或碰巧通过 Lean 检查。

**「启示」** 作者的核心结论是，当前 AI 数学突破主要来自类人的自然语言推理与后续验证，而非候选证明的暴力搜索；暴力叙事更多是在回避 AI 已展现创造性推理这一可能性。

**标签**: `#AI mathematics`, `#Lean formalization`, `#LLM reasoning`, `#brute force search`, `#AI creativity`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [加密货币政治捐助者向特朗普媒体提供 4.5 亿美元贷款](https://www.cnbc.com/2026/12/03/trump-media-coinbase-blockchain-crypto-loans.html) ⭐️ 8.0/10

曾资助 2026 年中期选举的 Coinbase 和 Blockchain.com 向特朗普媒体科技集团提供合计 4.5 亿美元贷款，后者在一份证券文件中披露，这笔以比特币作抵押的融资用于偿还 8.835 亿美元的到期债务。

rss · CNBC Finance · 12月3日 16:13

**「背景」** 特朗普媒体 2025 年 5 月融资约 24 亿美元以建立比特币储备，其中包括 10 亿美元可转换为股票的债务；该债务原定 2028 年到期，但投资者可在 11 月 30 日要求提前赎回，当时比特币价格较公司 9 月底估值时低近 30%。

**「影响」** 两家加密货币政治捐助方由此成为特朗普媒体的债权人，而特朗普媒体将承担此前没有的定期利息支出（Blockchain.com 贷款年利率 8.15%，Coinbase 贷款利率随美联储基准利率浮动），部分比特币抵押品在违约时可能被处置。

**标签**: `#Trump Media`, `#Coinbase`, `#Blockchain.com`, `#crypto lending`, `#political donations`

---

<a id="item-finance-news-2"></a>
### [CFTC 提议收紧预测市场激励与营销规则](https://www.cnbc.com/2026/12/03/cftc-prediction-markets-incentives-marketing.html) ⭐️ 7.0/10

美国商品期货交易委员会（CFTC）12 月 3 日提出新规草案，拟限制预测市场交易所的误导性营销，并要求激励计划在实施前接受该机构审查；目前规则仅进入公开征求意见阶段，尚未生效。

rss · CNBC Finance · 12月3日 19:08

**「背景」** 预测市场让用户就事件结果买卖合约，CFTC 将其视为衍生品并主张专属监管权，而多个州认为体育类合约属于博彩。现行交易所激励计划只需自我认证，新规拟改为实施前由 CFTC 审查。

**「影响」** 若最终落地，Kalshi、Polymarket 等平台须在实施激励计划前获得 CFTC 审查，并对第三方代其投放的广告负责，合规成本和活动上线节奏可能受到影响。

**标签**: `#prediction markets`, `#CFTC regulation`, `#retail trading`, `#marketing practices`, `#incentive programs`

---

<a id="item-finance-news-3"></a>
### [特朗普签署法案放宽美国电力设施监管](https://www.whitehouse.gov/fact-sheets/2026/12/fact-sheet-president-trump-signs-bipartisan-american-affordability-and-jobs-act-into-law/) ⭐️ 7.0/10

美国总统特朗普签署《两党减负与就业法案》，放宽发电站、输电网和管道建设的许可与环境审查，并规定数据中心运营商承担全部输电费用；特朗普称此举将帮助美国赶上中国。

telegram · zaihuapd · 12月4日 01:20

**「背景」** 这项《两党减负与就业法案》于 2026 年 9 月 30 日提出，核心是改革联邦许可与输电流程，并在电价上涨之际加入电费保护条款；特朗普于 12 月 3 日签署。

**「影响」** 数据中心运营商须承担全部输电费用，这将直接推高大型计算设施的用电成本，并改变其与电网扩建成本的负担方式。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://bipartisanpolicy.org/explainer/explaining-the-affordability-in-the-bipartisan-american-affordability-and-jobs-act/">Explaining the “ Affordability ” in the Bipartisan American ...</a></li>
<li><a href="https://www.aljazeera.com/news/2026/12/3/trump-signs-permitting-bill-for-development-despite-environment-concerns">Trump signs permitting bill for development despite... | Al Jazeera</a></li>
<li><a href="https://www.whitecase.com/insight-alert/senate-permitting-bill-bolsters-data-center-provisions-moves-full-vote">Senate permitting bill bolsters data center provisions, moves ...</a></li>

</ul>
</details>

**标签**: `#US energy policy`, `#permitting reform`, `#power infrastructure`, `#data centers`, `#environmental regulation`

---