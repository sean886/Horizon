---
layout: default
title: "Horizon Summary: 2026-12-26 (ZH)"
date: 2026-12-26
lang: zh
---

> 从 30 条内容中筛选出 4 条重要资讯。

---

**科技新闻**
1. [vLLM v0.36.0 发布：新增 FP8-KV 注意力与 NVFP4 KV 缓存](#item-tech-news-1) ⭐️ 8.0/10
2. [Freenet 1.0 发布：Rust/WASM 重写去中心化平台](#item-tech-news-2) ⭐️ 8.0/10
3. [谷歌称 Debian anacron 软件包存在后门](#item-tech-news-3) ⭐️ 8.0/10
4. [NixOS 用户报告发现伪装成更新服务的后门](#item-tech-news-4) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [vLLM v0.36.0 发布：新增 FP8-KV 注意力与 NVFP4 KV 缓存](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 8.0/10

vLLM 发布 v0.36.0，本次版本汇总了 427 名贡献者提交的 1,055 个提交，其中 107 人为新贡献者。该版本在 Hopper SM90 上通过 FlashAttention 4 提供原生 FP8-KV 注意力，新增采用 NVFP4 的全注意力层 KV 缓存（滑动窗口层仍用 FP8），并开放 \`--attention-backend CAKE\`（FlashInfer Cake FMHA）；模型方面支持 NVIDIA、AMD ROCm 与 Intel XPU 上的 Qwen4 MoE，以及 Molmo3 多模态模型和 SigLIP2 NaFlex 嵌入模型。Rust 前端新增 Anthropic 风格的 \`/v1/messages\` 与 \`/v1/messages/render\` 路径（含分离式 P/D 转发）和 beam search，ROCm 10.1 镜像升级到 PyTorch 2.14。当前默认交付 CUDA 13.2 的 Docker 镜像（Python 3.14）与 \`cp311-abi3\` wheel，另提供 ROCm、XPU 与 CPU 镜像；发布说明中给出的吞吐提升（例如 GLM-5.3-Flash 在 Hopper 上的专用解码带来 11.8–12.0% 端到端吞吐提升）来自项目自身报告，未附带独立测量。

github · khluu · 12月25日 10:21

**「背景」** vLLM 是面向大语言模型的高吞吐推理引擎，注意力实现、KV cache 数据格式和投机解码是决定其推理效率的关键组件。此前相关路径依赖逐次前向反量化或旧版 \`gptq\_gemm\`/\`ExllamaLinearKernel\` 等实现，本版则改用 Humming 内核，并把 FP8、NVFP4 等低精度方案进一步引入注意力和 KV cache 路径。

**「对部署方的影响」** 部署方启用 NVFP4 KV 缓存时，需要按层类型分别配置：全注意力层使用 NVFP4，滑动窗口层使用 FP8；而 \`--attention-backend CAKE\` 属于需要显式指定的后端选项，\`--release-weight-page-cache\` 也是新增的显式开关。原先走 \`gptq\_gemm\` 或 \`ExllamaLinearKernel\` 的量化线性层路径被 Humming WNA16 线性层取代。ROCm 用户需要同步到 ROCm 10.1 镜像才能获得本轮 AITER、amd-kernels 与 DeepEP 的更新。

**标签**: `#vLLM`, `#LLM inference`, `#KV cache`, `#multimodal`, `#open source`

---

<a id="item-tech-news-2"></a>
### [Freenet 1.0 发布：Rust/WASM 重写去中心化平台](https://freenet.org/about/news/freenet-1-0/) ⭐️ 8.0/10

Freenet 1.0 已发布，这是长期运行的点对点去中心化平台的 Rust 与 WebAssembly 重写版本，并提供基于 WebAssembly 的合约平台。社区评论指出，该项目原名 Locutus，与早期用 Java 实现的 Freenet 不是同一代码库；旧项目已更名为 Hyphanet。对开发者和原用户而言，需要先区分这两个名称相近的项目，而其实际采用情况和长期影响仍不确定。

hackernews · theanonymousone · 12月25日 18:01 · [社区讨论](https://news.ycombinator.com/item?id=51052051)

**「背景」** 当前发布的 Freenet 1.0 并非早期同名的 Java 项目：社区讨论指出，原 Freenet 后来更名为 Hyphanet，而新项目曾名 Locutus，随后改用 Freenet 名称，并由 Ian Clarke 于 2026 年 12 月 25 日发布 1.0。该项目以 WebAssembly 合约（contract）为核心抽象，合约既定义应用的公开状态，也定义副本的合并语义，从而支持无需服务器的实时去中心化应用。

**「影响」** 对原 Freenet 用户和希望迁移的开发者来说，一个直接的兼容性关注点是名称与代码库已经分叉：旧 Java 项目现在叫 Hyphanet，而 Freenet 1.0 属于原 Locutus 的 Rust 实现，查找文档、客户端和升级路径时需要按目标项目核对。

**「社区讨论」** 有评论者认为，若 Freenet 不能提供强匿名性，它相对现有互联网就缺乏核心卖点；也有人指出多数 Wasm 平台各自定义 ABI，增加了工具链适配难度。另有用户报告，运行 \`freenet service uninstall\` 并关闭 macOS 应用后服务仍在运行，还留下需手动删除的属主为 root 的符号链接，认为当前版本过于侵入。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://freenet.org/about/news/freenet-1-0/">Freenet 1.0 | Freenet</a></li>
<li><a href="https://freenet.org/pdf/freenet-whitepaper.pdf">Freenet A Peer-to-Peer Platform for Real-Time Decentralized ...</a></li>

</ul>
</details>

**标签**: `#freenet`, `#peer-to-peer`, `#decentralization`, `#rust`, `#webassembly`

---

<a id="item-tech-news-3"></a>
### [谷歌称 Debian anacron 软件包存在后门](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

谷歌安全团队称，Debian 的 anacron 软件包 2.3-46 至 2.3-53 版本被植入后门，攻击者可借此以 root 权限运行一个 4 KB 的载荷。该团队称后门自 2025 年 12 月起存在，隐藏在一项错误修复代码中；载荷内容未知，推测用于加载更多代码。团队表示已在本地验证后门可用，并于 12 月 23 日通报 Debian；目前该发现尚无独立确认。

telegram · zaihuapd · 12月25日 04:40

**「背景」** anacron 是 Linux 上的定时任务调度工具。此次被植入后门的软件包版本可让攻击者以 root 权限执行载荷，因此 anacron 软件包的完整性直接关系到系统权限边界。Google 安全研究员 Charlie Schaezlein 在 oss-security 披露，这一改动可追溯至 2025 年 12 月，并影响 Debian、Ubuntu、Kali 等发行版；Debian 软件包跟踪信息显示，修复版本 2.3-53.1 已进入 unstable。

**「影响与处置」** 由于 anacron 在系统级配置下通常以 root 权限运行，按 Canonical 的说法，本地攻击者可能利用这一后门以管理员身份执行任意代码，从而把有限的本地访问权限提升为 root；Tenable 也指出，该后门（编号 CVE-2026-159651）只能以 root 身份运行一个特定载荷，其效果受这一载荷限制。影响范围并不限于 Debian 本体：报道显示 Ubuntu、Kali Linux 等继承了该软件包的下游发行版同样中招，因此使用 2.3-46 至 2.3-53 版本 anacron 的管理员应当核对版本并尽快更新至修复版本，同时在补丁到位前收紧对受影响主机的本地访问。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/">Google finds year-old Anacron backdoor affecting Debian ...</a></li>
<li><a href="https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html">Google Uncovers Linux Backdoor Hidden in Anacron Package ...</a></li>
<li><a href="https://trustlist.uk/security-advisories/debian-anacron-backdoor-versions-2-3-46-to-2-3-53-fixed-2-3-53-1">Debian&#x27;s anacron carried a hidden root backdoor for a year ...</a></li>
<li><a href="https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html">Google Uncovers Linux Backdoor Hidden in Anacron Package...</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/">Google finds year-old Anacron backdoor affecting Debian , Ubuntu...</a></li>
<li><a href="https://www.tenable.com/blog/cve-2026-159651-frequently-asked-questions-about-the-anacron-supply-chain-backdoor">CVE - 2026 -159651: anacron backdoor FAQ ( Debian , Kali...) | Tenable</a></li>

</ul>
</details>

**标签**: `#supply-chain-security`, `#Debian`, `#Linux-security`, `#backdoor`, `#root-privilege-escalation`

---

<a id="item-tech-news-4"></a>
### [NixOS 用户报告发现伪装成更新服务的后门](https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793) ⭐️ 7.0/10

一名用户在 NixOS 论坛帖子中称，在一台 NixOS 笔记本上发现了一个伪装成 Nix 更新服务的后门。目前公开信息仅限这起单机报告，攻击入口、传播方式及影响范围均未得到验证。

hackernews · aendruk · 12月25日 14:59 · [社区讨论](https://news.ycombinator.com/item?id=51050196)

**「背景」** 在 NixOS 的设计中，系统软件主要由 /nix/store 中经签名验证的构建产物提供，二进制缓存（substituter）的信任与签名校验因此成为这一模型的关键环节；有安全分析指出，若配置改用 HTTP 拉取缓存或设置 \`require-sigs = false\`，缓存中的二进制就可能变成木马载体（据 DevSecOps 指南 2025 年 12 月的分析）。在此之前，2026 年 9 月已有研究者展示用手工篡改的 GNU strip 对 NixOS 安装器中几乎所有二进制植入后门，说明 NixOS 的构建链本身也被视为供应链攻击的目标。

**「社区讨论」** 评论者指出，据称涉及的静态链接 Go 二进制并非 NixOS 专用，若经 npm、PyPI 或安装脚本分发，同样可能感染其他 Linux 系统，因此质疑将事件直接归咎于 NixOS。另有评论批评 curl \| sh 安装方式的普及，并讨论是否应限制执行非 nix-store 来源的二进制文件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://dev.to/techaiwire/a-tampered-strip-binary-can-backdoor-all-of-nixos-5h5k">A tampered strip binary can backdoor all of NixOS</a></li>
<li><a href="https://blog.devsecopsguides.com/p/nix-package-management-the-attacker">Nix Package Management: The Attacker vs Defender Battlefield</a></li>

</ul>
</details>

**标签**: `#security`, `#supply-chain`, `#nixos`, `#linux`, `#malware-analysis`

---