---
layout: default
title: "Horizon Summary: 2026-12-18 (ZH)"
date: 2026-12-18
lang: zh
---

> 从 42 条内容中筛选出 15 条重要资讯。

---

**科技新闻**
1. [PHP CVE-2026-128988：旧式字符集可绕过 shell 转义导致命令注入](#item-tech-news-1) ⭐️ 8.0/10
2. [Anthropic 的 Claude Conjectures 资助验证 AI 科学猜想](#item-tech-news-2) ⭐️ 8.0/10
3. [Linux kTLS“Dirty Wrap”本地提权漏洞公开利用代码](#item-tech-news-3) ⭐️ 8.0/10
4. [Mistral 发布 Mistral 5 Nano 与 Flash 模型](#item-tech-news-4) ⭐️ 7.0/10
5. [Go 1.28 发布候选版：新增 vetfiles 与复合字面量语法](#item-tech-news-5) ⭐️ 7.0/10
6. [Magnolia 在欧洲推出免费后量子 CA](#item-tech-news-6) ⭐️ 7.0/10
7. [OpenCode Rune v2.6.0 改用原生 Rust 桌面与 Web 栈](#item-tech-news-7) ⭐️ 7.0/10
8. [1Password 自动填充被指泄露姓名、邮箱及部分卡号](#item-tech-news-8) ⭐️ 7.0/10
9. [Keycloak 被曝认证绕过与账户接管漏洞](#item-tech-news-9) ⭐️ 7.0/10
10. [欧盟因成瘾性设计对 TikTok 罚款 19.1 亿欧元](#item-tech-news-10) ⭐️ 7.0/10
11. [AMD 披露 Radeon vBIOS 漏洞，RX 5000/6000 无固件修复](#item-tech-news-11) ⭐️ 7.0/10

**科技博客**
1. [怀念旧互联网，其实是在怀念青春](#item-tech-blog-1) ⭐️ 4.0/10

**财经新闻**
1. [涉“幽灵外卖” 快手被罚没 4.17 亿元](#item-finance-news-1) ⭐️ 8.0/10
2. [美参议院通过涉网联汽车法案 拟禁中国车企整车输美至 2042 年](#item-finance-news-2) ⭐️ 7.0/10
3. [全球碳计划预测中国 2026 年碳排放下降 0.9%](#item-finance-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [PHP CVE-2026-128988：旧式字符集可绕过 shell 转义导致命令注入](https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp) ⭐️ 8.0/10

PHP 项目发布安全公告，披露 CVE-2026-128988：旧式字符集（legacy charsets）可绕过 shell 转义并导致命令注入。该问题影响使用 PHP shell 转义功能的场景，但现有材料未给出受影响版本、修复版本、触发条件或利用细节，具体范围仍需查阅公告全文。对仍依赖旧式字符集或非 UTF-8 环境执行命令的部署，这是需要优先核查的命令执行风险。

hackernews · petecooper · 12月17日 14:22 · [社区讨论](https://news.ycombinator.com/item?id=50936130)

**「背景」** PHP 的 escapeshellcmd\(\)、escapeshellarg\(\) 以及 mail\(\) 第五个参数的转义处理会调用 php\_mblen\(\)，并依据进程的 LC\_CTYPE 区域设置判断每个输入字符的长度；当区域设置将输入识别为多字节字符时，PHP 会先复制该字符的全部字节再继续检查 shell 语法。在使用 GBK、GB18030、Big5、Shift\_JIS 等传统多字节字符集时，这种依赖 locale 的字符边界判断正是转义绕过得以成立的前提。

**「影响」** 依赖旧式字符集的系统应确认所用 PHP 版本是否已包含针对该公告的修复；若无法立即升级，应避免让不可信输入进入依赖 shell 转义的命令执行路径。

**「社区讨论」** 有评论者解释，非 UTF-8 区域设置之所以在 2026 年仍存在，是因为一些旧应用会直接操作 CJK 字符串，向它们传入 UTF-8 可能导致乱码或崩溃；另一名用户报告更新 6 台服务器约用 5 分钟，并认为 LLM 在更快发现漏洞的同时也让修补更快。还有评论者猜测该漏洞由多名互不相关的报告者发现、可能受益于模型辅助，但这只是未经证实的推测。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp">Shell escaping bypass with legacy charsets can lead to command ...</a></li>
<li><a href="https://vulners.com/cve/CVE-2026-128988">CVE - 2026 - 128988 - vulnerability database | Vulners.com</a></li>
<li><a href="https://news.resiliencesecurities.com/cve/CVE-2026-128988">CVE - 2026 - 128988 : Shell escaping bypass ... | Resilience Intel</a></li>

</ul>
</details>

**标签**: `#PHP`, `#CVE`, `#command injection`, `#shell escaping`, `#legacy charsets`

---

<a id="item-tech-news-2"></a>
### [Anthropic 的 Claude Conjectures 资助验证 AI 科学猜想](https://www.anthropic.com/conjectures) ⭐️ 8.0/10

Anthropic 的 Claude Conjectures 项目展示了 Claude 生成的科学猜想，并设有面向学术研究人员的资助，用于对这些猜想开展实验验证。评论中引用的项目条款显示，每项猜想对应 12 万美元现金和 10 万美元 Claude 额度，使具备湿实验能力的研究团队成为直接参与方。当前材料没有给出猜想数量、实验验证结果或同行评审状态，因此只能确认项目提出了“AI 生成假设、学术团队验证”的安排，不能据此认定已取得科学突破。

hackernews · acossta · 12月17日 17:05 · [社区讨论](https://news.ycombinator.com/item?id=50938868)

**「背景：从数据挖掘到湿实验验证」** 这类 AI 科研产出的关键环节不在模型本身，而在把候选假设交给具备湿实验能力的团队检验：据路透社报道，Anthropic 的分子生物学团队在约两个月内用数千个 Claude 智能体挖掘公开基因组数据，将数万条线索收窄为数百个候选项目，并以每个入选项目 12 万美元现金（含最多 2 万美元间接费用）外加 10 万美元 Claude 额度的形式资助验证工作。

**「验证成本与资助用途」** 按社区评论引述的资助条款，每项猜想提供 12 万美元现金与 10 万美元 Claude 额度；对需要湿实验验证的团队来说，这笔钱主要会花在实验耗材和验证流程上，因为当前自驱动实验室虽能自动化重复实验，却仍受高成本实验轮次和低价值实验筛选的制约（见 tool-3-1、tool-3-3）。这意味资助的实际门槛在于下游验证能力，而不仅是 Claude 能否提出可操作的新想法。

**「社区讨论」** 评论争论集中在验证能力与资助激励上：有评论者指出，数据中心无法替代生物学实验，瓶颈会落在实验合作与湿实验耗材上。也有评论担心资助机制可能把验证变成面向制药企业的“学术展示厅”，并质疑每个猜想 12 万美元现金加 10 万美元 Claude 额度是否足以覆盖湿实验成本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/conjectures">Introducing Claude Conjectures \ Anthropic</a></li>
<li><a href="https://tech.yahoo.com/ai/claude/articles/anthropic-offers-scientists-100-million-182036747.html">Anthropic offers scientists up to $100 million in grants to ...</a></li>
<li><a href="https://arxiv.org/abs/2607.04508">[2607.04508] Compressing the Validation Bottleneck: An ...</a></li>
<li><a href="https://arxiv.org/html/2607.04508v1">Compressing the Validation Bottleneck: An Agentic Self ...</a></li>

</ul>
</details>

**标签**: `#AI for science`, `#scientific discovery`, `#Claude`, `#research funding`, `#AI-generated hypotheses`

---

<a id="item-tech-news-3"></a>
### [Linux kTLS“Dirty Wrap”本地提权漏洞公开利用代码](https://thehackernews.com/2026/12/new-linux-dirty-wrap-exploit-lets.html?hl=zh-CN&amp;amp;m=1) ⭐️ 8.0/10

安全研究员 Juan Agustin Niccolini 已公开 Linux 内核 kTLS 子系统漏洞“Dirty Wrap”（CVE-2026-145930）的利用代码。该漏洞可让本地普通用户修改页缓存中的只读文件并提权至 root，已在 6 个主要发行版系列的默认配置下验证成功。漏洞影响 Linux v4.20 至 v7.4-rc6 的未修复版本及部分向后移植内核（如 RHEL 8.10），涉及 RHEL/AlmaLinux/Rocky/Oracle/CloudLinux 8-10、Debian 12/13 和 Ubuntu 24.04；RHEL/CentOS 6、7 不受影响，Ubuntu 26.04 因默认限制加载 tls 模块通常难以利用。该漏洞不能直接远程利用，但需要本机代码执行权限和已加载的 tls 模块；若宿主机加载该模块，还存在从默认 Docker 容器逃逸的风险。

telegram · zaihuapd · 12月17日 03:32

**「背景知识：什么是 kTLS」** kTLS 是 Linux 内核提供的 TLS 卸载机制：程序为某个 TCP 套接字启用 kTLS 并把加密密钥交给内核，此后由内核而非用户态库完成 TLS 加解密（据漏洞发现者 Juan Agustin Niccolini 的技术说明和 oss-security 的披露）。因为该子系统直接在内核中搬运文件页缓存与套接字数据，其实现缺陷才会导致普通用户能改写只读文件的页缓存；这一利用路径还要求攻击者已在本机执行任意代码，且内核已加载 tls 模块。

**「影响」** 对于运行默认 Docker 且宿主机已加载 tls 模块的环境，容器内获得代码执行权限的攻击者可借此逃逸到宿主机，影响不再限于单个容器。运维人员需要优先处理满足上述前提的受影响系统，或在补丁到位前评估限制 tls 模块加载。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/16/3">oss-security - CVE - 2026 - 145930 &quot; Dirty Wrap &quot;: Linux privilege...</a></li>
<li><a href="https://agus.red/DirtyWrap">Dirty Wrap : any user becomes root through kTLS</a></li>

</ul>
</details>

**标签**: `#Linux 内核`, `#kTLS`, `#本地提权`, `#CVE-2026-145930`, `#容器逃逸`

---

<a id="item-tech-news-4"></a>
### [Mistral 发布 Mistral 5 Nano 与 Flash 模型](https://mistral.ai/news/mistral-5/) ⭐️ 7.0/10

Mistral 发布了 Mistral 5 Nano 与 Flash 两款新模型，但随附材料没有官方正文，具体参数规模、上下文长度、定价及可用范围均未说明。当前可核实的信息主要来自型号名称，有关性能、部署条件和性价比的说法均出自社区评论。

hackernews · terramex · 12月17日 18:33 · [社区讨论](https://news.ycombinator.com/item?id=50940325)

**「背景」** Mistral 在 Hugging Face 的官方组织页将 Mistral 5（又称 NemoChonks）定位为兼顾性能、速度和成本的 Pareto 前沿通用模型系列，而这一轮讨论的核心是参数效率：小模型能否以更低成本接近更大模型的表现。社区讨论还把这一代与 Mistral Large 4 等上一代模型对比，认为其在参数效率上有明显进步，但是否已追平同价位竞品仍存在分歧。

**「开发与成本影响」** 对准备试用的开发团队而言，Mistral 5 Flash 目前以 Preview 形式提供，每百万输入 token 收费 0.21 美元、缓存输入 0.025 美元、输出 0.60 美元，可据此估算单位调用成本。比较时应按单任务总成本而非仅按输出单价：有评论者指出，竞品 gpt-6.2-sol 的输出单价虽高约 16.7 倍，但因完成同一基准所需输出 token 少约 65%，在最高推理强度下每项任务只贵约 22%。

**「社区讨论」** 有评论者称 Nano 在 AA 网络安全指数上得到 64 分，认为其速度和成本适合在每次提交时运行安全扫描，并可在 DGX Spark 或 Strix Halo 上以 5 位或 6 位量化本地运行；另一名测试者称 Flash 在其数据分析测试中答对 41/43，表现优于同价位竞品。也有人指出，按 Artificial Analysis 的统计，Mistral 5 的参数效率虽有明显进步，但因输出 token 消耗更高，整体仍未达到帕累托前沿。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/mistralai">Org profile for Mistral on Hugging Face, the AI community building the...</a></li>
<li>Mistral 5. Nano and Flash</li>

</ul>
</details>

**标签**: `#LLM release`, `#Mistral AI`, `#parameter efficiency`, `#benchmarking`, `#AI industry`

---

<a id="item-tech-news-5"></a>
### [Go 1.28 发布候选版：新增 vetfiles 与复合字面量语法](https://go.dev/doc/go1.28) ⭐️ 7.0/10

Go 1.28 已进入发布候选版（RC）阶段，面向计划升级的 Go 开发者带来一批语言与工具链变更。本版新增 vetfiles，可将分析器打包进库中一并分发；同时引入新的复合字面量写法，例如 \`var origin Point = \{\}\` 等价于 \`Point\{\}\`，\`var ptr \*Point = \{1, 2\}\` 等价于 \`&amp;Point\{1, 2\}\`。工具链方面，\`cmd/gofmt\` 和 \`go fmt\` 不再把文档注释中的 ASCII 引号序列（单引号对与双反引号）改写为 Unicode 引号。目前发布的是候选版，而非正式版本。

hackernews · typical182 · 12月17日 17:08 · [社区讨论](https://news.ycombinator.com/item?id=50938897)

**「背景」** 复合字面量（composite literal）用于构造结构体、数组、切片和映射值，传统写法必须先写出类型名，例如 Point\{1, 2\}。Go 仓库早在 2015 年的提案 issue \#12854 中就讨论过在类型可推断时省略类型名；Go 1.28 的发布说明现已将其列为可用特性，允许省去重复的复合字面量类型。

**「影响」** 对库作者而言，vetfiles 允许将自定义分析器随库分发，而不必让使用者为每个小检查额外安装独立二进制并重复运行类型检查等步骤，从而使 go/analysis 检查更容易随库复用。另一方面，依赖文档注释自动改写行为的项目需要注意，cmd/gofmt 和 go fmt 不再把 ASCII 引号序列（如 \`&\#x27;&\#x27;\`、\`\` \`\` \`\`）转换为 Unicode 引号，升级到 Go 1.28 后可能出现格式化结果差异。

**「社区讨论」** 有评论者认为 vetfiles 填补了库可用性的一大缺口：过去很少有人愿意为少量检查在构建流程中额外增加一个二进制程序和重复的类型检查步骤，如今分析器可随库共享。另一名评论者则把新的复合字面量写法比作 C++ 初始化语法的复杂化，并对其风格表示担忧。

<details><summary>参考链接</summary>
<ul>
<li>Go 1.28 Release Notes - The Go Programming Language</li>
<li>spec: type inferred composite literals · Issue #12854 · golang/go - GitHub</li>
<li><a href="https://www.good.box/horizon/2026-12-18-2">Go 1.28 候选版发布：vetfiles 与 gofmt 调整 · goodBOX</a></li>
<li><a href="https://go.dev/doc/go1.28">Go 1.28 Release Notes - The Go Programming Language</a></li>

</ul>
</details>

**标签**: `#Go`, `#programming languages`, `#static analysis`, `#tooling`, `#release`

---

<a id="item-tech-news-6"></a>
### [Magnolia 在欧洲推出免费后量子 CA](https://blog.magnolia-ca.eu/hello/) ⭐️ 7.0/10

Magnolia 宣布推出一个在欧洲运营的免费后量子证书颁发机构（CA）。公告面向需要后量子证书的运营者，但现有材料没有说明其采用的签名算法、是否已进入主流浏览器信任库，或是否支持 ACME 等签发接口。

hackernews · toomuchtodo · 12月17日 20:30 · [社区讨论](https://news.ycombinator.com/item?id=50942178)

**「背景」** 传统 HTTPS 信任依赖证书颁发机构（CA）的签名，而后量子证书方案正试图用抗量子签名替换现有算法；Merkle Tree Certificates（MTC）把大批证书批量打包进哈希树，使发布与获取证书的方式随之改变。谷歌在 2 月 27 日的博客中宣布了 Chrome 推动 HTTPS 证书抗量子的相关计划。Magnolia 由 Geomys 在欧洲运营，并宣称其签发的证书永久免费。

**「社区讨论」** 有评论者分享了 Merkle Tree Certificates（MTC）的入门讲解，并追问证书被批量写入树后，ACME 客户端是否必须轮询直到发布下一个树头；另一名评论者希望 Magnolia 向 ccTLD 运营商签发中间证书，以分散签发负载并增强主权与韧性。也有评论提醒，“后量子”通常只表示尚无公开披露的攻击，而非已证明量子计算无法取得优势。

<details><summary>参考链接</summary>
<ul>
<li>Magnolia, a free post-quantum CA operated in Europe</li>
<li>Cultivating a robust and efficient quantum-safe HTTPS - Google Blog</li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#certificate authorities`, `#Merkle Tree Certificates`, `#ACME`, `#digital sovereignty`

---

<a id="item-tech-news-7"></a>
### [OpenCode Rune v2.6.0 改用原生 Rust 桌面与 Web 栈](https://opencode.ai/changelog/v2.6.0) ⭐️ 7.0/10

OpenCode 的 Rune v2.6.0 已改用原生 Rust 桌面与 Web 技术栈，不再依赖 Electron，主要影响其桌面客户端用户。社区成员引用的相关 PR 数据显示，在 Windows 热启动测试中，首帧绘制从 556 ms 降至 38.1 ms，输入就绪从 597 ms 降至 40.0 ms，约快 15 倍。该数据针对热启动，且由社区从 PR 整理，不能外推为冷启动、其他平台或整体内存占用的结论。

hackernews · wondersky · 12月17日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=50936753)

**「背景」** OpenCode Rune 是 OpenCode 以 Rust 从零重写的原生桌面客户端，取代此前的 Electron 桌面栈，并运行在 Rune 上。项目方宣称该版本最高可快 100 倍，在 Windows 任务管理器中 CPU 和 GPU 内存分别低至约 40 MB 和 90 MB，体积最多缩小 40%。这些仍是项目方公布的数据。

**「影响」** 对桌面用户而言，这些热启动数据意味着启动后界面显示和输入接收会更快；但该指标不覆盖冷启动或所有平台。对维护者而言，转向 Rust 也把更多成本转移到本地构建环节，讨论中已有开发者报告编译慢和磁盘占用高，需要更充足的缓存与构建资源。

**「社区讨论」** 有评论者表示未找到能支持“100 倍加速”的数据，能查到的最佳结果是约 15 倍的热启动对比，并认为这一幅度较合理。也有评论者欢迎桌面工具重新重视内存占用，认为这类工具没有必要内置浏览器引擎；另有 Rust 开发者肯定其运行效率，但指出编译慢和磁盘占用高是实际痛点。

<details><summary>参考链接</summary>
<ul>
<li>OpenCode drops Electron for a Rust desktop app it says is up to 100x faster | MLQ.ai</li>
<li>All New Native Rust Desktop App for the OpenCode Coding Agent - YouTube</li>

</ul>
</details>

**标签**: `#Electron migration`, `#Rust desktop apps`, `#startup performance`, `#memory efficiency`, `#developer tools`

---

<a id="item-tech-news-8"></a>
### [1Password 自动填充被指泄露姓名、邮箱及部分卡号](https://www.terra.security/blog/1leak-1password-autofill-leak) ⭐️ 7.0/10

Terra Security 的一份报告称，1Password 的浏览器自动填充可能泄露用户的姓名、电子邮箱和部分银行卡号，但不包括完整凭据。该披露在 Hacker News 引发讨论，焦点是密码管理器作为浏览器扩展运行的安全边界；有评论指出其演示页面只在 Chromium 系浏览器中检查，其他浏览器是否受影响仍不明确。

hackernews · mkmk · 12月17日 17:43 · [社区讨论](https://news.ycombinator.com/item?id=50939439)

**「自动填充的扩展机制」** 密码管理器的网页自动填充通常由浏览器扩展把已保存字段和候选菜单注入当前页面，因此扩展界面会与被访问网页共享同一页面上下文；在保险库解锁期间，扩展还需保持可响应，才能向页面表单提供这些候选信息。

**「影响」** 该披露的直接影响是姓名、邮箱和部分卡号等身份与支付信息的隐私暴露，而非完整密码或凭据外泄；在浏览器适用范围明确前，非 Chromium 用户无法仅凭现有演示确认自身是否受影响。

**「社区讨论」** Hacker News 评论多主张停用密码管理器浏览器扩展、改用原生自动填充，并把风险归因于将完整管理器放入扩展；也有人认为这更像浏览器安全模型的失败，而非 1Password 独有问题。另有评论提到 Manifest V2 淘汰可能迫使 1Password 将更多逻辑移入扩展，并质疑该问题是否适用于所有浏览器，因为演示页只检查 Chromium 系浏览器。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.terra.security/blog/1leak-1password-autofill-leak">1 Password Autofill Leaked Name , Email &amp; Card Digits</a></li>

</ul>
</details>

**标签**: `#security`, `#password-managers`, `#browser-extensions`, `#autofill`, `#privacy`

---

<a id="item-tech-news-9"></a>
### [Keycloak 被曝认证绕过与账户接管漏洞](https://nvd.nist.gov/vuln/detail/cve-2026-127227) ⭐️ 7.0/10

社区提交的条目称，开源身份提供商 Keycloak 存在一处认证绕过与账户接管漏洞，但当前提供的材料未给出受影响版本、修复版本或利用条件，实际影响范围仍待核实。评论中有人称该问题涉及 Passkey 和联邦登录，并可能影响非 Red Hat 发行版，使已登录用户能够切换到他人账户；这些说法属于社区讨论，尚无附带证据佐证。对于使用 Keycloak 提供单点登录或身份联合服务的组织，在官方技术细节明确前，尚无法据现有信息判断自身是否受影响或确定应升级到哪个版本。

hackernews · mahmoudimus · 12月17日 20:44 · [社区讨论](https://news.ycombinator.com/item?id=50942394)

**「背景」** Keycloak 是广泛使用的开源身份与访问管理软件，常作为单点登录和身份提供方，为应用签发登录会话。此次披露的漏洞被描述为认证绕过并可能导致账户接管，因此升级路径以及通行密钥、联邦登录等认证机制是否受影响成为关注重点；但所给材料未说明具体受影响版本或触发条件。

**「影响与应对」** 该漏洞影响使用身份代理（identity brokering）的 Keycloak 部署：据公开分析，攻击者无需目标用户的密码或多因素认证即可登录为任意本地用户，包括 realm 管理员，因此对将其作为统一认证入口的组织而言，这是需要优先处置的问题。管理员应核对公告确认自身版本是否受影响并升级到修复版本，同时为升级期间身份服务可能的不可用预留窗口。

**「社区讨论：升级风险与攻击面」** 有用户报告，从较旧版本升级到最新版时，大型 EVENT\_ENTITY 表可能因新增索引而长时间锁住数据库，导致 Keycloak 不可用，因此建议不需要事件记录时先清空该表并设置合理的过期时间。另有用户认为，近期接连出现的 Keycloak 安全问题增加了其推广难度，庞大的功能集也扩大了潜在攻击面；同时有人指出，如果只在内网使用，账户切换问题没有对外暴露那么严重，但若确实影响 Apple、Google 等联邦登录及非 Red Hat 版本，其严重性应不止 9.6。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.ostorlab.co/keycloak-broker-account-takeover-cve-2026-127227.html">Keycloak Identity Brokering Account Takeover ( CVE - 2026 - 127227 )</a></li>
<li><a href="https://github.com/keycloak/keycloak/issues/56244">[ CVE - 2026 - 127227 ] Account takeover in 26.8.2: post-broker login flag...</a></li>

</ul>
</details>

**标签**: `#security vulnerability`, `#authentication`, `#Keycloak`, `#open source`, `#identity management`

---

<a id="item-tech-news-10"></a>
### [欧盟因成瘾性设计对 TikTok 罚款 19.1 亿欧元](https://digital-strategy.ec.europa.eu/en/news/commission-fines-tiktok-eur191-billion-breaching-digital-services-act?hl=zh-CN) ⭐️ 7.0/10

12 月 17 日，欧盟委员会依据《数字服务法案》（DSA）对 TikTok 处以 19.1 亿欧元罚款，称这是该法案生效以来的最高纪录。欧委会认定，TikTok 的无限滚动、自动播放和个性化推荐等“成瘾性设计”对用户尤其是未成年人的身心健康构成严重风险，而平台未采取充分缓解措施，因此要求其最迟于 2027 年 5 月底前提交整改计划，内容包括禁用成瘾功能、增设休息提醒等。TikTok 强烈反对该决定，称其基于政治原因而非客观证据，并表示将向欧盟法院提起上诉。

telegram · zaihuapd · 12月17日 14:32

**「背景」** 《数字服务法案》要求被认定为超大型在线平台的服务评估并缓解系统性风险，其中第 34 条涉及风险评估，第 35 条涉及风险缓解。欧盟委员会此次认定 TikTok 分别违反这两条，并按第 34 条罚款 3.17 亿欧元、按第 35 条罚款 15.9 亿欧元。

**「对 TikTok 与同类推荐流设计的影响」** 对 TikTok 而言，这一决定直接指向产品层面的改动：在欧委会列出的整改计划要求中，该公司须在 2027 年 5 月底前提交具体方案，内容涉及关闭无限滚动、自动播放等被认定为“成瘾性”的功能，并加入休息提醒。由于该罚款金额创下 DSA 纪录，且被定性为“成瘾性设计的有害影响”，其他依赖无限滚动与个性化推荐的信息流产品也可能被要求提供类似的儿童保护与缓解措施。不过 TikTok 已表示将向欧盟法院上诉，其产品设计义务的最终范围和执行时点仍未确定。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://digital-strategy.ec.europa.eu/en/news/commission-fines-tiktok-eur191-billion-breaching-digital-services-act">Commission fines TikTok € 1 . 91 billion for breaching the Digital ...</a></li>
<li><a href="https://www.euronews.com/2026/12/17/eu-fines-tiktok-191-billion-and-orders-overhaul-of-addictive-features">EU fines TikTok € 1 . 91 billion and orders overhaul of addictive features</a></li>
<li><a href="https://www.rte.ie/news/europe/2026/1217/1603233-tiktok-fine/">TikTok fined €1.91bn by EU over harmful, addictive design</a></li>
<li><a href="https://ceo.com.pl/en/tiktok-eu-dsa-fine-app-design-91195/">EU fines TikTok €1.91 billion over addictive design</a></li>
<li><a href="https://thenextweb.com/news/eu-tiktok-dsa-fine-addictive-design">EU fines TikTok €1.91B for addictive design and orders app changes</a></li>

</ul>
</details>

**标签**: `#EU DSA`, `#TikTok`, `#platform regulation`, `#recommendation algorithms`, `#tech policy`

---

<a id="item-tech-news-11"></a>
### [AMD 披露 Radeon vBIOS 漏洞，RX 5000/6000 无固件修复](https://news.qq.com/rain/a/20261216A07S9B00) ⭐️ 7.0/10

AMD 于 2026 年 12 月 8 日发布两份安全公告，披露 Radeon 显卡 vBIOS 及其他固件的漏洞，其中最严重的 CVE-2023-20502 在 CVSS 4.0 下评分为 8.5 分。AMD 表示，RX 5000 和 RX 6000 系列因硬件限制无法更新固件，因此没有修复计划；RX 7000 系列已有修复固件，RX 9000 系列不受影响。公告指出，这些漏洞主要需要本地访问权限才能触发。

telegram · zaihuapd · 12月17日 15:02

**「背景」** vBIOS 是存放在显卡上的固件，负责在系统启动及操作系统加载驱动之前初始化 GPU，因此其中缺陷无法通过普通驱动更新消除。据外部报道，此次最严重的 CVE-2023-20502 涉及显卡的视频引导加载程序，可让拥有特权的攻击者执行越界内存读写。

**「影响」** 仍在使用 RX 5000 或 RX 6000 系列的用户无法通过厂商固件更新消除相关漏洞，只能依靠限制本地访问权限等措施降低风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.guru3d.com/story/amd-radeon-vbios-security-flaws-leave-rx-5000-and-rx-6000-owners-without-fixes/">AMD Radeon vBIOS Security Flaws Leave RX 5000 and RX 6000 ...</a></li>
<li><a href="https://www.pcgamer.com/hardware/graphics-cards/generations-of-amd-radeon-gpus-have-a-potentially-nasty-vbios-vulnerability-but-only-a-handful-of-cards-will-actually-get-a-fix-for-it/">Generations of AMD Radeon GPUs have a potentially nasty vBIOS ...</a></li>

</ul>
</details>

**标签**: `#AMD`, `#Radeon`, `#vBIOS vulnerability`, `#GPU security`, `#CVE-2023-20502`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [怀念旧互联网，其实是在怀念青春](https://seangoedecke.com/the-internet-didnt-get-worse-you-just-got-old/) ⭐️ 4.0/10

rss · Sean Goedecke · 12月18日 00:00

**「背景」** xkcd 漫画《Internet Friends》掀起了一波对 2005 年前互联网的怀旧：那时人们泡在论坛和 IRC 里，在百页长帖和圈内梗中结交朋友、发现新事物。文章追问，这种“旧互联网更好”的感觉究竟来自媒介本身，还是来自回忆者的人生阶段。

**「方案」** 作者以自己在 2000 年代的成长经历说明，当年的兴奋、可投入大量闲暇、对冷门典故和圈内梗的痴迷，更像是青少年的特质，而非旧互联网的独有属性。人们怀念的叙事总是“第一段恋情”“仍保持联系的小圈子”“第一次接触新思想”，这些体验每一代人都会通过当时的平台获得：从 phpBB 和 IRC，到 Reddit 和 YouTube，再到 Discord 和 Twitch。怀旧的危险在于美化真正糟糕的部分：那个时代在网上说“互联网上没有女孩”既是流行语也是自我实现的预言，小众社区孕育了以羞辱他人为乐的“蔑视文化”，而把关在保持社区小众的同时也把许多人挡在门外。作者指出，想要那种匿名、有圈内梗、靠严格亚文化把关的小众社区，它并未消失，例如自 2003 年延续至今的 4chan，但多数人不想承受伴随而来的倒退文化，且别处讨论质量更好。今天要找到没有算法信息流的小众空间也比过去更容易，如 Discord、小型 subreddit 和 Bluesky；作者自己不再常做这些，是因为生活兴趣变了，而非门槛变高。

**「启示」** 作者结论是，我们真正失去的不是旧互联网，而是作为青少年第一次遇见朋友、恋人和新观念的机会；与其哀叹“失去了什么”，不如培养孩童般的好奇心，而不是去建造某种 PGP 签名、密码学信任的社交平台。

**标签**: `#internet-history`, `#online-communities`, `#digital-culture`, `#nostalgia`, `#moderation`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [涉“幽灵外卖” 快手被罚没 4.17 亿元](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=3951529932942218615) ⭐️ 8.0/10

市场监管总局通报，快手平台因未依法履行对 3740 家入网餐饮店铺的资质审查义务，被罚没款共计 4.17 亿元，并被责令暂停新增网络餐饮外卖店铺业务 3 个月。平台法定代表人和食品安全总监另因未全面履行食品安全管理职责，被罚款合计 327.29 万元；涉案店铺已全部下架。

telegram · zaihuapd · 12月17日 10:30

**「背景」** “幽灵外卖”指以虚假或借用资质在平台上线、实际缺乏合规门店或违规转单的餐饮店铺。据 21 财经报道，市场监管总局接到北京市市场监管局的报告后于 2025 年 8 月展开调查，并于 2026 年 4 月就同类问题对拼多多、美团、京东、饿了么、抖音、淘宝、天猫等 7 家平台开出合计 35.97 亿元罚单。

**「直接影响」** 暂停新增网络餐饮店铺 3 个月将限制快手吸纳新商户；市场监管总局还表示将深化网络餐饮食品安全专项治理，网络餐饮平台的资质审查将面临更严格检查。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://m.21jingji.com/article/20260418/herald/2e423590904b561b18afbe5cfcfd6713.html">天天315｜一个蛋糕为何引出7大 平 台 35.97亿元 罚 单 - 21财经</a></li>

</ul>
</details>

**标签**: `#regulatory enforcement`, `#Kuaishou`, `#food delivery`, `#food safety`, `#platform regulation`

---

<a id="item-finance-news-2"></a>
### [美参议院通过涉网联汽车法案 拟禁中国车企整车输美至 2042 年](https://m.thepaper.cn/newsDetail_forward_34721527?hl=zh-CN) ⭐️ 7.0/10

美国参议院于 12 月 16 日一致通过《2026 年网联汽车安全法案》修正版，拟禁止中国、俄罗斯、伊朗和朝鲜车企的整车在美国进口、销售或制造至至少 2042 年，并对网联汽车通信软硬件分阶段设限。修正版将中资持股适用门槛设为 2029 年前 25%、2030 年起 20%；该法案已退回众议院重新表决，须经总统签署方能成法。中国外交部发言人郭嘉昆 12 月 17 日回应称，中方敦促美方停止泛化国家安全概念、停止将经贸问题政治化，并表示将坚决维护中国企业正当合法权益。

telegram · zaihuapd · 12月17日 07:50

**「背景」** 该法案编号 H.R.8730，美国参议院于 12 月 16 日晚以无人反对的一致同意方式通过修正版；由于参议院改动了文本，法案需退回众议院重新表决，之后交总统签署才能成为法律。

**「影响」** 若法案经众议院重新表决并获总统签署生效，中国车企的整车将基本无法进入美国市场至至少 2042 年；已有报道称福特申请网联车禁令豁免，显示美国本土车企和新款网联车型的销售也可能受到波及。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20261217A0A87A00">美参议院通过《2026年联网汽车安全法案》，禁止关联中国等联网车辆入...</a></li>
<li><a href="https://k.sina.com.cn/article_6678802396_18e166fdc0010209qc.html">禁 令 反噬自家 车 企 ？ 福特申请 网 联 车 禁 令 豁免-新浪 汽 车</a></li>

</ul>
</details>

**标签**: `#trade policy`, `#China-US relations`, `#automotive industry`, `#connected vehicles`, `#regulation`

---

<a id="item-finance-news-3"></a>
### [全球碳计划预测中国 2026 年碳排放下降 0.9%](https://www.reuters.com/sustainability/cop/chinas-carbon-emissions-set-first-fall-decade-early-peak-looks-likelier-2026-12-17/) ⭐️ 7.0/10

全球碳计划预测，2026 年中国化石二氧化碳排放量将下降 0.9%至 123 亿吨，若实现将是 2016 年以来首次年度下降。该机构称，风电、光伏和电动车扩张以及石油消费减少是主要推动力，但这一数字仍是预测。

telegram · zaihuapd · 12月17日 08:26

**「背景」** 全球碳计划的数据显示，中国碳排放此前已连续两年小幅增长，2026 年的预测下降若成真，将是 2016 年以来的首次年度回落；该机构同时预测，2026 年全球化石燃料二氧化碳排放量下降 0.4%。

**「影响」** 若这一预测成真，中国的风电、光伏与电动车扩张据国际能源署估计将基本覆盖新增用电需求，这意味着煤电出力增长空间收窄，直接影响煤炭生产商与燃煤发电企业的需求预期。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.sciencedaily.com/releases/2026/12/261208005303.htm">Global fossil fuel emissions are finally falling , but... | ScienceDaily</a></li>
<li><a href="https://globalcarbonbudget.org/">Global Carbon Budget | Home</a></li>
<li><a href="https://iea.blob.core.windows.net/assets/6b2fd954-2017-408e-bf08-952fdd62118a/Electricity2024-Analysisandforecastto2026.pdf">Electricity 2024 - Analysis and forecast to 2026</a></li>

</ul>
</details>

**标签**: `#China emissions`, `#carbon forecasting`, `#energy transition`, `#coal`, `#renewables and EVs`

---