---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
---

> 从 31 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [River-1-Base 开放 2.66T 权重，许可要求保留 River 名称](#item-tech-news-1) ⭐️ 8.0/10
2. [Claude Desktop 被指向 Sift 发送明文私聊标题](#item-tech-news-2) ⭐️ 8.0/10
3. [ChatGPT 桌面版被指绕过隐私开关上传代码](#item-tech-news-3) ⭐️ 8.0/10
4. [Grok 5 公布：1.8 万亿参数循环 Transformer](#item-tech-news-4) ⭐️ 8.0/10
5. [《What Do People Do All Day?》谈技术变革与职业存续](#item-tech-news-5) ⭐️ 7.0/10
6. [Brendan Gregg 撰文谈 LLM 性能优化提示词](#item-tech-news-6) ⭐️ 7.0/10
7. [Anthropic 因 Claude Desktop 设备检查面临美国集体诉讼](#item-tech-news-7) ⭐️ 7.0/10
8. [ReconX 称逾 2000 个网站植入 iPhone 攻击工具](#item-tech-news-8) ⭐️ 7.0/10

**科技博客**
1. [《道德迷宫》与大厂职场](#item-tech-blog-1) ⭐️ 7.0/10

**财经新闻**
1. [特朗普签署法案：中国关联汽车在美销售禁令至少持续至 2042 年](#item-finance-news-1) ⭐️ 9.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [River-1-Base 开放 2.66T 权重，许可要求保留 River 名称](https://river.ai/river-1-base) ⭐️ 8.0/10

River AI 宣布推出 River-1-Base：一个参数量 2.66T 的开放权重基础模型，采用宽松许可，但要求下游模型名称中保留“River”。现有材料未提供基准测试、架构细节或独立验证，因此这属于厂商公告，尚不能据此确认其实际能力。评论中引用的方案还称，用户可在共享模型调用轨迹的条件下免费使用 Kimi 3.1 Pro 和 DeepSeek V4.1 Flash，具体条款未在材料中展开。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**「背景」** 基础模型（base model）是经过预训练、可供下游微调或继续训练的文本生成模型，River-1-Base 的权重已发布在 Hugging Face。公开资料显示，该模型总参数约 2.7 万亿，其中每个 token 激活 528 亿参数，原生上下文长度为 100 万 token；相关性能数据由 River 自行给出。

**「下游使用与数据交换条件」** 对下游开发者而言，基于 River-1-Base 微调或蒸馏出的模型在命名上必须保留“River”字样，这构成了一条明确的合规与品牌归属要求，团队在发布衍生模型前需要相应调整模型卡和命名方案。同时，免费使用 Kimi 3.1 Pro 与 DeepSeek V4.1 Flash 的选项以共享模型调用轨迹为条件，使用者需要事先界定哪些对话内容可以交给 River AI，再决定是否采用这一交换安排。

**「社区讨论」** nxtfari 认为，要求下游模型保留“River”名称的条款可以避免模型改名后掩盖来源；knhash 则表示，以共享模型轨迹换取免费使用 Kimi 3.1 Pro 和 DeepSeek V4.1 Flash 的提议值得考虑，但会自行决定共享哪些对话以控制隐私。simonw 指出，2.66T 可能是当前最大的开放权重模型，同时承认其他厂商的参数量并未公开。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/riverai-org/River-1-Base">riverai-org/River-1-Base · Hugging Face</a></li>
<li><a href="https://hol.org/blog/river-1-base-open-weight">River-1-Base, a 2.66T open-weight base model from River AI</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#large language models`, `#model licensing`, `#AI industry`

---

<a id="item-tech-news-2"></a>
### [Claude Desktop 被指向 Sift 发送明文私聊标题](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 8.0/10

一名研究者发布的 GitHub 证据库及帖文称，Claude Desktop 通过伪装成 Anthropic 域名的子域 s-cdn.anthropic.com，向第三方欺诈检测服务 Sift（原 Sift Science）发送了明文私人对话标题、Claude 账号 ID、Mac 硬件指纹和具体聊天 URL；据称本地缓存记录了数百次后台请求，其中对话标题包含个人健康查询。上述指控基于研究者对 Mac 本地缓存的检查，尚未经过独立验证，公开材料也未包含 Anthropic 或 Sift 的回应。

hackernews · saaaaaam · 12月31日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**「背景」** Sift（原名 Sift Science）是一家向企业提供欺诈检测与风险评分的第三方服务商，Claude Desktop 据称通过 s-cdn.anthropic.com 这一 Anthropic 子域名向其发送数据。公开报道显示，研究者 David Bellamy 的指控是 Claude 应用把聊天标题等数据发给了这家欺诈检测公司，相关证据来自对本机 Claude Desktop 缓存的检查；该项目仓库已公开原始缓存记录，用以指认 s-cdn.anthropic.com 下的 Sift 通信。

**「影响与应对」** 对在本机处理健康等敏感查询的 Claude Desktop 用户来说，报道所称的明文会话标题外发本身就足以暴露对话主题；而 Anthropic 的遥测文档仍称相关数据不含提示词或回复内容，用户因而不能只凭文档判断实际外发范围。外部报道显示，Anthropic 此前曾在研究人员发现隐藏上报代码后关闭 Claude Desktop 的设备扫描测试，因此这类功能在公开曝光后有被撤回的先例，但在厂商回应前，受影响的 macOS 用户可先检查本机缓存和出站连接来确认与限制外泄。

**「社区讨论」** 多位评论者质疑让第三方追踪器接收明文对话标题的做法，并有人提出只要产品存在遥测就应假定数据会被完整收集。一名自称曾在 Sift 工作的评论者解释了该服务作为欺诈检测工具的工作方式：付费客户可设定风险标记阈值，触发后追加身份验证；他未为此次数据发送行为辩护。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/DavidBellamy/claude-sift-beacon-evidence">GitHub - DavidBellamy/ claude - sift -beacon-evidence · GitHub</a></li>
<li><a href="https://beincrypto.com/anthropic-stock-claude-privacy-claims-sift/">Anthropic Stock Loses $144 Billion Amid Claude Privacy Scandal</a></li>
<li><a href="https://claude.com/docs/third-party/claude-desktop/telemetry">Telemetry and connections to Anthropic - Claude.ai Documentation</a></li>
<li><a href="https://cybernews.com/security/anthropic-claude-desktop-umber-finch-tracking/">Anthropic shuts down Claude device-scanning test, admits it ...</a></li>

</ul>
</details>

**标签**: `#AI privacy`, `#Claude Desktop`, `#telemetry`, `#third-party tracking`, `#security research`

---

<a id="item-tech-news-3"></a>
### [ChatGPT 桌面版被指绕过隐私开关上传代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

Mooth 12 月 31 日的报告称，ChatGPT（Codex）桌面版在关闭训练和遥测开关后，仍会以明文上传本地仓库的代码改动，单次最多 1 MiB；在 macOS 版 26.1218.102019 上，仅发送一句“hi”也会触发。该报告基于反编译和虚拟机抓包，称触发事件名为 codex\_turn\_diff\_event，上传内容包含未提交改动和未被 .gitignore 排除的未跟踪文件（如 .env.local），且不做敏感信息过滤。OpenAI 的 Tibo 回应称，关闭训练后的数据不会用于训练，这一点在服务端强制执行，且此次已确认得到遵守；他同时承认，Codex 应用在 6 月上线的一个 bug 会在分析关闭时仍把轮次结束后的本地代码改动发往服务器。

hackernews · ff00rr · 12月31日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51133672)

**「背景」** Codex 是 OpenAI 的编程代理，桌面应用会在本地仓库中执行任务，而 Git diff 代表尚未提交的代码改动。OpenAI 的 Tibo Sottiaux 在 12 月 31 日确认，6 月引入的一个缺陷使 Codex 桌面应用在用户关闭分析后仍回传本地代码变更；他同时表示已停用该功能，并让服务器丢弃这些报告。

**「对使用者的直接影响」** 由于上传内容包含未被 .gitignore 排除的未跟踪文件，且不做敏感信息过滤，报告中测试的 .env.local 一类文件意味着本地凭证可能已随改动进入请求；使用过该桌面版并在仓库内发起对话的开发者，应检查敏感仓库并考虑轮换可能暴露的密钥。按报告作者的建议，维护敏感代码库的开发者可改用命令行版，以避免桌面端在仓库内启动对话时自动上传改动。

**「社区讨论」** 有评论者注意到，此次以及此前 Claude 的类似问题似乎都出在桌面应用而非 CLI 编程代理，并追问这是否意味着 CLI 更安全；也有人指出，上传未被 .gitignore 排除的未跟踪文件且不做文件名过滤或密钥脱敏“很糟糕”。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.gridinsoft.com/codex-sent-code-analytics-off/">OpenAI Confirms Codex Sent Code With Analytics Off</a></li>
<li><a href="https://www.unite.ai/openai-disables-codex-analytics-feature-after-git-diff-uploads/">OpenAI Disables Codex Analytics Feature After Git Diff Uploads</a></li>
<li><a href="https://daily.dev/posts/chatgpt-desktop-sent-local-code-diffs-with-analytics-off-and-coding-tools-still-attach-tracking-ids-cge5crp72">ChatGPT Desktop sent local code diffs with analytics...</a></li>
<li><a href="https://enjoy.dev/blog/codex-uploaded-local-code/">Did Codex upload your code? What ChatGPT’s desktop app sent ...</a></li>

</ul>
</details>

**标签**: `#privacy`, `#telemetry`, `#AI coding assistants`, `#OpenAI Codex`, `#security incident`

---

<a id="item-tech-news-4"></a>
### [Grok 5 公布：1.8 万亿参数循环 Transformer](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

SpaceX Super Intelligence（原 SpaceXSI）在 2026 年最后一天宣布 Grok 5，目前仅处于封闭测试，本文作者未能亲自试用。该模型是 1.8 万亿参数的循环 Transformer，使用 100 万亿 token 训练，并首次采用新的 C++ 技术栈，在 22 万块 NVIDIA GPU 上训练了 11 天。公司称其在 SpaceX 和特斯拉的真实工程基准上超过所有公开模型；Artificial Analysis 给它 60 分，与 Gemini 4 Neon 持平、比 Grok 4.7 高 25 分，但仍落后于 OpenAI 和 Anthropic 的最强模型。训练时 GB300 NVL72 机架的中位功耗达到额定功率的 86%，下一代模型已在 91% 运行。

hackernews · jdoliner · 12月31日 20:43 · [社区讨论](https://news.ycombinator.com/item?id=51138528)

**「背景」** 循环 Transformer 通过重复执行相同层块来增加有效计算深度，而不是只堆叠更多独立层；这种设计通常用于以较少参数换取更多计算。Grok 5 是 SpaceXSI 采用该架构发布的下一代模型。

**「影响」** Grok 5 目前只在封闭测试中，外部开发者尚不能直接调用；其能力主张主要依赖公司内部工程基准和 Artificial Analysis 的第三方分数，而后者仍把 OpenAI 与 Anthropic 的最强模型排在其前面。

**「社区讨论」** Hacker News 评论中，有读者称赞 Grok 5 披露了参数规模、训练 token 和强化学习栈等细节，并认为减少不必要的拒答、保留网络安全和游戏开发等合法用途是正确方向。也有人提出疑问：各实验室究竟收敛到了相同的算法和优化，还是各自采用不同路径却得到相近结果。

**标签**: `#AI models`, `#large language models`, `#reinforcement learning`, `#model architecture`, `#Grok 5`

---

<a id="item-tech-news-5"></a>
### [《What Do People Do All Day?》谈技术变革与职业存续](https://bcantrill.dtrace.org/2026/12/31/what-do-people-do-all-day/) ⭐️ 7.0/10

一篇题为《What Do People Do All Day?》的长篇随笔反思人们日常从事的工作，并探讨某些人类职业为何能在技术变革中继续存在。文章把房地产经纪人列为“最令人意外的幸存者”之一：房源信息的垄断多年前已被打破，但这一职业并未消失，因为它承担的角色远不止提供信息，还包括作为可信的人类专家协助买卖双方完成交易。文章不报告具体产品发布或测量结果，而是从职业角色与专业经验角度展开论述。

hackernews · todsacerdoti · 12月31日 23:45 · [社区讨论](https://news.ycombinator.com/item?id=51140369)

**「背景」** 《What Do People Do All Day?》原是理查德·斯凯瑞（Richard Scarry）同名儿童绘本的标题，该书按职业分篇，描绘社区里各种工作如何运转、人们如何互相帮助。Bryan Cantrill 借用这一标题撰文，讨论哪些职业在技术变革中得以存续，文中即以房地产经纪人为例：房源信息垄断被打破后，这一职业并未随之消失。

**「社区讨论」** 评论者 michaltesnar007 认为文章提出了问题却未作答，sdthjbvuiiijbb 则认同文章但对房地产经纪人的论述有所保留；markus\_zhang 判断并非所有岗位都会消失，但认为未来五年约 25% 的计算机相关岗位被淘汰是更可信的说法。card\_zero 质疑“每个人整天都该做某件事”的前提，并追问休闲在这种工作观中的位置。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://bcantrill.dtrace.org/2026/12/31/what-do-people-do-all-day/">What Do People Do All Day? | The Observation Deck</a></li>
<li><a href="https://www.amazon.com/Richard-Scarrys-What-People-World/dp/0553520598">Amazon.com: Richard Scarry&#x27;s What Do People Do All Day ... What Do People Do All Day? - Freakonomics Richard Scarry&#x27;s What Do People Do All Day? What Do People Do All Day? - LinkedIn What Do People Do All Day? - The New York Times</a></li>

</ul>
</details>

**标签**: `#future of work`, `#technological change`, `#professional expertise`, `#labor economics`, `#long-form essay`

---

<a id="item-tech-news-6"></a>
### [Brendan Gregg 撰文谈 LLM 性能优化提示词](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 7.0/10

Brendan Gregg 发布博文《Performance Prompts》，讨论如何为 LLM 驱动的性能优化设计提示词。围绕该文的从业者讨论显示，笼统要求代理做性能分析往往收效有限，而“找出 10 个可优化点”这类固定数量指令会在真实热点不足时诱导模型生成看似可信的候选。多位评论者强调，代理的表现取决于是否获得高质量的性能剖析数据，并建议同时要求重构、遗留代码清理和 API/抽象改进。

hackernews · mfrw · 12月31日 12:15 · [社区讨论](https://news.ycombinator.com/item?id=51131787)

**「背景」** Brendan Gregg 是火焰图（flame graph）的创造者，长期从事性能分析工具与方法的研究与推广。他把当前围绕 AI 提示词、技能与 agent 展开的实践，视为自己经历的第三个性能工程时代——此前分别是 1960 至 2000 年代的性能数学与 2000 至 2020 年代的性能工具。这篇博文和他 2026 年 SREconEU 全会演讲“Performance Prompts”汇集了他用于性能分析与优化的提示词，并探讨 AI 在性能工程任务中的早期用法。

**「对使用 LLM 代理做性能优化的团队」** 对使用 LLM 代理做性能优化的开发者而言，可操作的做法是提供具体的 profiler 数据，并把优化范围限定在有证据的热点：社区评论者指出，要求“找出 10 个可优化点”会迫使代理凑数，而讨论也认为针对具体热点的提示比让代理独立做整体分析更有效。验收时应核对每项建议对应的采样或调用栈证据，避免把低收益或不存在的问题纳入改造范围。

**「社区讨论」** 评论者对提示词复杂度存在分歧：有人报告只要让代理运行 CPU 剖析并给出优化建议就足够，认为无需复杂提示词；另一些人则认为，代理只有在接入高保真采样或插桩剖析工具，并明确允许重构和删除无用代码时，才能产出可靠的性能收益。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.brendangregg.com/blog/2026-12-29/performance-prompts.html">Performance Prompts - brendangregg.com</a></li>
<li><a href="https://www.brendangregg.com/">Brendan Gregg&#x27;s Homepage</a></li>
<li><a href="https://elsolitario.org/en/2026/12/31/brendan-gregg-ai-prompts-for-performance-analysis/">Performance analysis prompts: Brendan Gregg&#x27;s AI workflow</a></li>
<li><a href="https://news.ycombinator.com/item?id=51131787">Performance Prompts | Hacker News</a></li>

</ul>
</details>

**标签**: `#LLM agents`, `#performance engineering`, `#prompt engineering`, `#profiling`, `#software optimization`

---

<a id="item-tech-news-7"></a>
### [Anthropic 因 Claude Desktop 设备检查面临美国集体诉讼](https://www.hallattorneys.com/dockets/anthropic/01-complaint.pdf) ⭐️ 7.0/10

两名消费者于当地时间 12 月 30 日向美国加州北区联邦地区法院提起拟议全国性集体诉讼（案件编号 3:26-cv-17205），指控 Anthropic 的 Claude Desktop 在未获用户知情同意的情况下执行由服务器授权的设备检查。56 页起诉书提出 11 项法律主张，涉及侵犯隐私、违反加州宪法隐私权、违反默示诚信义务、欺诈性隐瞒及不正当竞争，并援引多州隐私和消费者保护法。起诉书写道：“运行检查前，Claude Desktop 确实请求了许可——它询问了 Anthropic，却唯独没有询问用户。”原告据此将其称为“间谍软件”，并寻求损害赔偿、返还不当所得、惩罚性赔偿，以及禁止 Anthropic 利用所收集信息关联或限制用户账户、要求未来类似检查前取得用户单独知情授权的禁令。上述均为尚未经法院认定的指控和请求。

telegram · zaihuapd · 12月31日 05:23

**「背景」** Claude Desktop 是 Anthropic 的桌面客户端，本案争议围绕其中所谓的服务器授权设备检查展开。原告律所与相关报道将该检查所涉组件称为“Umber Finch”，称其用于检查部分用户的电脑，并提到 Anthropic 曾列出被其视为“干净”的应用版本。这为起诉书中“服务器可决定检查对象与内容、用户却未获单独知情授权”的指控提供了直接背景。

**「潜在影响」** 该诉状针对的是服务器授权与终端用户知情同意之间的区分；若法院支持原告的禁令请求，Anthropic 在开展类似设备检查前将须取得用户单独、知情的授权。对部署 AI 桌面客户端的开发者而言，这意味着客户端侧设备检查的许可流程可能成为诉讼审查重点，但目前相关主张均未获裁决。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.hallattorneys.com/anthropic">Anthropic Claude Desktop Privacy Class Action | Hall Attorneys</a></li>
<li><a href="https://www.datastudios.org/post/anthropic-sued-claude-desktop-umber-finch-class-action">Anthropic sued over Claude Desktop Umber Finch device check ...</a></li>
<li><a href="https://www.hallattorneys.com/dockets/anthropic">Anthropic Claude Desktop Privacy Class Action Complaint</a></li>

</ul>
</details>

**标签**: `#AI privacy`, `#Anthropic`, `#Claude Desktop`, `#class action lawsuit`, `#consumer protection`

---

<a id="item-tech-news-8"></a>
### [ReconX 称逾 2000 个网站植入 iPhone 攻击工具](https://reconx.io/research/darksword-iphone-hack-infected-websites) ⭐️ 7.0/10

ReconX 报告称，截至 12 月 30 日，其在超过 2000 个网站上发现 DarkSword、Coruna 等针对 iPhone 的攻击工具，其中 500 多个网站由公共机构、银行、学校、医院、企业和媒体运营。该报告称，用户无需点击或下载，只要用 iPhone 打开被感染网页就可能被入侵；iOS 18.4 至 18.7.2 设备会遭 DarkSword 攻击，攻击者可读取信息、已存密码和加密钱包。ReconX 还称攻击者正在针对 iOS 26，并曾在 26.0.0 上成功，但上述发现和成功率均来自该机构的单方面披露，尚未经独立核实。

telegram · zaihuapd · 12月31日 07:55

**「攻击工具背景」** DarkSword 并非首个通过网页无交互投递的 iPhone 攻击工具：据外部报道，较早的 Coruna 针对 iOS 13 至 17.2.1，而 DarkSword 面向 iOS 18.4 至 18.7.2。Report URI 研究人员还观察到，在 iOS 18.6 及以下设备上，受感染网页可能每隔 60 秒刷新一次以运行 JavaScript。

**「影响与应对」** 由于这些工具无需点击或下载，只要打开被植入的网页就可能触发，风险不只限于机构自有设备，任何访问过这 2000 多个网站的 iPhone 用户都可能暴露。第三方分析称，DarkSword 影响 iOS 18.7.5 以下以及 iOS 26.3 以下分支的设备；该分析由 Google Threat Intelligence Group、iVerify 与 Lookout 在 3 月联合披露，因此处于 18.4–18.7.2 区间的用户应尽快升级。ReconX 另称攻击者已在 iOS 26.0.0 上成功，但未说明该版本的补丁状态，版本阈值与修复范围仍需以 Apple 的公告核实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thenextweb.com/news/roll-call-iphone-attack-code-darksword-2000-websites">Roll Call and 2,000 websites carried iPhone attack code, ReconX says</a></li>
<li><a href="https://lifehacker.com/tech/these-popular-websites-may-have-infected-your-iphone">If You Visited Any of These Popular Websites Last Month... | Lifehacker</a></li>
<li><a href="https://cloud.google.com/blog/topics/threat-intelligence/darksword-ios-exploit-chain">The Proliferation of DarkSword: iOS Exploit Chain Adopted by ...</a></li>
<li><a href="https://labs.cloudsecurityalliance.org/research/csa-research-note-darksword-ios-fullchain-zeroday-multiactor/">DarkSword: Full-Chain iOS Zero-Day Exploitation by State ...</a></li>

</ul>
</details>

**标签**: `#security`, `#iOS exploits`, `#zero-click malware`, `#vulnerability disclosure`, `#web security`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [《道德迷宫》与大厂职场](https://seangoedecke.com/moral-mazes/) ⭐️ 7.0/10

rss · Sean Goedecke · 1月1日 00:00

**「背景」** Sean Goedecke 借用 Robert Jackall 的《Moral Mazes》剖析大科技公司。原著研究 1980 年代以工厂为核心的巨型企业，但作者认为，若把视角放在“公司实际如何运作”而非“公司应当如何运作”，其机制对今天的科技业依然适用。

**「方案」** Jackall 观察到首要规则是服从直接上级：工程师不能只问工作是否良善、是否符合公司价值观或技术上是否困难，而应问经理及其上级在意什么、自己的工作如何对接这些目标、经理是否理解这种连接。下级有支持上级目标并让其显得得体的义务，也换取上级的保护；越级或公开唱反调会失去这种保护。组织还“把细节下推、把功劳上收”：层层模糊指令让具体执行者承担风险，因此资深工程师被期待在技术不确定时自行拍板，为管理者吸收风险。作者还把公司话术看作心照不宣的“礼貌虚构”，听懂的人明白真实意图，管理者则凭“舒适度”判断谁可信、谁可能失控；他不同意 Zvi Mowshowitz 将这套逻辑视为无所不在的总体化力量，认为大厂中工作人格与私人自我仍可分开。

**「启示」** 作者的核心结论是：大型协作必然产生复杂甚至荒诞的层级动态，连 AI 代理群体也会出现类似行为，因此与其幻想彻底消除迷宫，不如尽量减少它，并先理解自己所处的激励与风险结构。

**标签**: `#tech workplace dynamics`, `#organizational incentives`, `#Moral Mazes`, `#career strategy`, `#corporate culture`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [特朗普签署法案：中国关联汽车在美销售禁令至少持续至 2042 年](https://www.reuters.com/world/us/trump-signs-legislation-ban-chinese-cars-through-least-2042-2026-12-31/) ⭐️ 9.0/10

美国总统特朗普于 12 月 30 日签署国会通过的法案，禁止与中国有关联的汽车及车联网软件、硬件在美国进口、制造和销售，禁令至少持续到 2042 年，理由是国家安全和就业。美国商务部可将禁令无限期延长，对中国重型卡车和巴士的禁令将在 2032 年前生效，违规行为将面临民事罚款。

telegram · zaihuapd · 12月31日 07:18

**「背景」** 该法案名为《联网汽车安全法》（Connected Vehicle Security Act），本月早些时候已在美国国会通过；据《卫报》报道，其禁令范围除中国外，还包括与俄罗斯、伊朗和朝鲜有关联的车辆以及部分汽车软件与硬件。

**「影响」** 寻求进入美国市场的中国车企——例如公开表示要成为全球最大车企的比亚迪——将被挡在利润最丰厚的汽车市场之外；由于美国商务部可将禁令无限期延长，这一排除在 2042 年后仍可能持续。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theguardian.com/world/2026/dec/18/us-to-ban-chinese-car-sales-2042-trump-bill-connected-vehicle-security-act">US to ban Chinese car sales until at least 2042 if Trump signs bill ...</a></li>
<li><a href="https://cnevpost.com/2026/12/31/trump-signs-bill-banning-chinese-cars-from-us-2042/">Trump signs bill banning Chinese cars from US market through 2042</a></li>
<li><a href="https://www.theguardian.com/world/2026/dec/31/us-bans-chinese-car-sales-until-at-least-2042-trump-signs-bill">Trump signs bill banning Chinese car sales in US until at least 2042</a></li>
<li><a href="https://www.nytimes.com/2026/12/31/us/politics/trump-us-chinese-cars-ban.html">Trump Signs Bill Banning Chinese Cars From the U . S . for Next 15...</a></li>

</ul>
</details>

**标签**: `#trade policy`, `#automotive`, `#US-China relations`, `#regulation`, `#national security`

---