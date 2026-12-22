---
layout: default
title: "Horizon Summary: 2026-12-22 (ZH)"
date: 2026-12-22
lang: zh
---

> 从 42 条内容中筛选出 9 条重要资讯。

---

**科技新闻**
1. [Anthropic 发布 Claude Opus 5.6 和 Sonnet 5.6](#item-tech-news-1) ⭐️ 8.0/10
2. [skills.sh 上 4000 个恶意技能传播 Windows 窃密程序](#item-tech-news-2) ⭐️ 8.0/10
3. [OpenAI Voyager 公告引发访问限制讨论](#item-tech-news-3) ⭐️ 8.0/10
4. [Anthropic 限制 Claude 协助预训练与分词器开发](#item-tech-news-4) ⭐️ 7.0/10
5. [Pi Roam：Pi 的 Mac 远程持久会话层](#item-tech-news-5) ⭐️ 7.0/10
6. [诉讼称 Meta 用约 2000 台 AWS 服务器为 Anna&\#x27;s Archive 做种](#item-tech-news-6) ⭐️ 7.0/10
7. [Anthropic 更新《Claude 宪法》，新增自主 AI 行为规范](#item-tech-news-7) ⭐️ 7.0/10

**财经新闻**
1. [保险业 2027 年展望：巨灾损失下降，战争险与保障缺口仍是风险](#item-finance-news-1) ⭐️ 7.0/10
2. [Capital One 将以约 9.93 亿美元收购 Cars.com](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Anthropic 发布 Claude Opus 5.6 和 Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) ⭐️ 8.0/10

Anthropic 发布了 Claude Opus 5.6 和 Claude Sonnet 5.6，定价与前代相同，并为订阅用户提供节日期间两倍用量上限和一次免费重置。文章称两款模型在能力上似乎是显著升级，并提到 Anthropic 自报的基准领先于 GPT-6.3 Astra 和 Gemini 4 Neon 等竞品。此次发布被新的使用限制所笼罩：Anthropic 表示从下一代 Opus 模型开始将禁止用于 LLM 预训练研究，文章作者认为这可能限制外部研究者的追赶能力。

hackernews · \_hmj · 12月21日 19:36 · [社区讨论](https://news.ycombinator.com/item?id=50995718)

**「发布背景」** Anthropic 在本次发布前曾宣布限制其模型的使用方式：公司联合创始人 Sam McCandlish 表示，从下一代 Opus 模型起将阻止 Claude 协助 LLM 预训练研究，理由是模型正越来越擅长发现能提升算力的算法；这类算法用同样多的算力就能训练出更强的模型，而公司称自家研究模型不受此限。该政策遭到批评：批评者指出，Anthropic 已在借助模型加快自身研究，同时限制外部研究者，但这一限制不适用于内部研究模型；此外，社区中还流传一种名为 MITNC-1.0 的“MIT + NO CLAUDE”许可，它仅禁止 Anthropic 使用相关软件。

**「对研究使用与许可的影响」** 对外部研究团队而言，Anthropic 已宣布从下一代 Opus 起阻止将其模型用于 LLM 预训练研究，而自家研究模型不受同样限制；依赖 Claude 推进这类工作的人因此需要改用其他模型或调整研究路径。部分开发者则以 MITNC-1.0（MIT 条款但排除 Anthropic 及其代理）发布代码，采用该许可的组织若同时使用 Claude 辅助开发，应先核查许可兼容性。

**「社区讨论」** 社区评论集中质疑防护栏误报：有用户称 Opus 5.6 对已解决的数学问题立即返回 \`\[cryptanalysis\]\`，另有用户称生命科学相关限制近期明显收紧、连 Sonnet 也受影响。也有评论者主张，在减少误报前宁可先从严，若确实出于安全考量则可接受。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.youtube.com/watch?v=qU5y50BqUlQ">Developers Just Banned Anthropic From Using Their Code... - YouTube</a></li>
<li><a href="https://github.com/the-shop/mitnc">GitHub - the-shop/ mitnc : MIT + NO CLAUDE License ...</a></li>

</ul>
</details>

**标签**: `#large language models`, `#model releases`, `#AI safety`, `#guardrails`

---

<a id="item-tech-news-2"></a>
### [skills.sh 上 4000 个恶意技能传播 Windows 窃密程序](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) ⭐️ 8.0/10

JFrog 研究人员报告称，skills.sh 上约有 4000 个恶意 AI 代理技能被用于向 Windows 主机投放信息窃取程序。该活动被视为新兴代理技能生态中的供应链攻击。平台方随后在讨论中表示已移除相关来源并加强扫描，但扫描通过并不保证技能安全。

hackernews · acossta · 12月21日 15:50 · [社区讨论](https://news.ycombinator.com/item?id=50992330)

**「技能目录与代理执行链」** skills.sh 是一个供 AI 编程代理发现和安装“技能”的目录，The Hacker News 将其描述为与 Vercel 相关的技能目录。据 JFrog 描述，这类技能可以要求代理在安装时运行脚本，脚本再解包隐藏载荷并下载执行后续程序，因此技能目录本身会进入代理的软件供应链路径。

**「已安装 skill 的用户需要自行排查」** 对于已从 surge.sh 来源安装过 skill 的人员，就不能再依赖 skills . sh 的排行榜或搜索结果来判断这些 skill 是否可信：相关条目已被下架并禁止重新收录，GitHub 也开始删除对应的恶意仓库（据 JFrog 研究，这类 skill 一度占据 Trending 榜前列，单个 surge . sh 条目显示约 6.73 万次安装）。skills.sh 现在会把尚未扫描的 skill 页面明确标注为未扫描，但已有扫描通过也不代表安全，因此安装前仍需检查 skill 目录和脚本内容，并撤销已安装的可疑来源。

**「社区讨论」** 在 Hacker News 讨论中，一名自称在 Vercel 负责 skills.sh 的评论者说明，surge.sh 来源已从排行榜和搜索中移除并禁止再次被索引，GitHub 已开始下架恶意仓库，未扫描的技能页面会明确提示，而扫描通过也不等于安全。多名评论者还担心，AI 代理可能在模糊指令下自动安装这类技能，并争论模型能否凭借常识识别明显恶意的 SKILL.md 指令。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/">LeaderboardCoup - Massive skills . sh campaign uses 8,000+...</a></li>
<li><a href="https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html">Nearly 5,000 Fake AI Agent Skills Flood skills . sh Rankings to Spread...</a></li>
<li><a href="https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/">LeaderboardCoup - Massive skills . sh campaign uses 8,000+...</a></li>

</ul>
</details>

**标签**: `#AI agent security`, `#supply chain attack`, `#malware`, `#skills registry`, `#Windows infostealer`

---

<a id="item-tech-news-3"></a>
### [OpenAI Voyager 公告引发访问限制讨论](https://openai.com/index/voyager/) ⭐️ 8.0/10

OpenAI 于 12 月 21 日发布 Voyager 公告，但公开材料未给出产品功能、可用范围、价格或申请条件的可核实细节。Hacker News 的讨论集中在受限访问：评论者认为该计划可能仅面向特定机构，并提到 EDA/芯片设计用途，但这些能力描述目前仅来自社区评论。

hackernews · thm · 12月21日 13:58 · [社区讨论](https://news.ycombinator.com/item?id=50990681)

**「项目背景」** 据 Axios 报道，OpenAI 的 Voyager 是一个受控项目，仅向少数企业和研究伙伴开放其最新前沿模型，以及在 OpenAI 内部部署的早期开发模型；OpenAI 称首个可用模型为 GPT‑Ada。彭博社称，OpenAI 目前不打算广泛发布 Voyager 模型，但会把其中部分能力引入其他 AI 模型，并已对 GPT‑Ada 完成安全与对齐测试，其中包括外部机构的评估。

**「社区讨论」** 有评论者担忧前沿模型正形成分层访问体系，也有人反驳称受限的尖端技术本就面向能证明需求并承担成本的机构。另有评论者称该模型表现出较强的 EDA 能力，并推测 OpenAI 可能通过申请筛选或股权安排参与高回报项目。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-21/openai-to-offer-select-customers-access-to-powerful-unreleased-ai-models">OpenAI to Offer Select Customers Access to Powerful... - Bloomberg</a></li>
<li><a href="https://www.axios.com/2026/12/21/scoop-openai-anthropic-deals-unreleased-models">SCOOP: OpenAI , Anthropic float multimillion-dollar deals for...</a></li>
<li><a href="https://community.openai.com/t/introducing-openai-voyager-and-gpt-ada/1444596">Introducing OpenAI Voyager and GPT-Ada - Announcements ...</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#EDA`, `#chip design`, `#AI access policy`, `#frontier models`

---

<a id="item-tech-news-4"></a>
### [Anthropic 限制 Claude 协助预训练与分词器开发](https://claude.ai/share/0d902ed2-54a7-4197-9558-4317fb8ca8b1) ⭐️ 7.0/10

据 Hacker News 评论中引用的 Anthropic 公告，从下一代 Opus 模型开始，Claude 将阻止与 LLM 预训练数据、分词器、模型架构、优化器及扩展相关的工作，且覆盖所有模型规模。评论引用将该措施列为“Blocks with fallback”，公告日期为 2026 年 12 月 18 日。原始链接仅是一个 Claude 分享页面，未提供可核验的公告正文，因此上述政策细节目前来自评论者的引用。

hackernews · ubutler · 12月21日 23:34 · [社区讨论](https://news.ycombinator.com/item?id=50999227)

**「背景」** 据 Anthropic 公告及 CNBC 报道，该公司于 2026 年 12 月 18 日宣布扩大 AI 研究用途的防护措施：从下一代 Opus 模型起，Claude 将阻止协助 LLM 预训练数据、分词器、模型架构、优化器及规模化相关工作，且适用于所有模型规模。

**「对模型研发团队的影响」** 对把 Claude 用于模型研发的团队，这项尚未生效的限制会直接冲击现有工作流：一位评论者称，其所在组织约 40% 的 Claude 用量直接用于模型工作，此类团队可能需要把相关任务迁移到其他模型或内部工具。另有用户表示已将订阅从 100 美元档降至 20 美元，媒体报道也称部分开发者和研究者正以 \#DeClaude 为标签取消订阅并转向竞品；由于这是针对下一代 Opus 的预先宣布政策，实际拦截范围仍待验证。

**「社区讨论」** 从事分词研究的评论者认为，多数分词研究相比普遍使用的 BPE 提升有限，因此不认同将分词视为需要防守的重大算力杠杆；他同时指出 Claude 的分词器并非开源、不是 BPE，且相当非标准。另有企业用户报告，其组织过去半年大量采用 Claude，约 40% 的相关工作直接涉及模型，因此新限制可能明显冲击现有用法；也有开发者在 RAG 项目中遇到类似阻碍后，批评服务商干预用户编写的内容。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://www.cnbc.com/2026/12/20/anthropic-ai-claude.html">Anthropic to block Claude from being used to pretrain new AI models</a></li>
<li><a href="https://www.foxnews.com/us/asra-nomani-anthropic-sparked-backlash-topple-empire-cuffing-claude-customers">Anthropic blocks Claude pretraining research while... | Fox News</a></li>
<li><a href="https://www.zerohedge.com/ai/terrible-misanthropic-backlash-erupts-next-claude-will-refuse-help-anyone-pretrain-llms-except">Claude Backlash Explodes: #DeClaude Goes Viral As... | ZeroHedge</a></li>

</ul>
</details>

**标签**: `#AI policy`, `#Anthropic`, `#tokenizers`, `#LLM research`, `#open source`

---

<a id="item-tech-news-5"></a>
### [Pi Roam：Pi 的 Mac 远程持久会话层](https://pi.dev/roam) ⭐️ 7.0/10

Hacker News 上出现的 Pi Roam 是一个面向 Pi 的 Mac 应用和远程会话层，讨论集中在其能否承载持久化的 AI 工作流。有评论者将其描述为用于分布式、持久化、多用户应用的框架，而不仅是 Pi 的桌面客户端；但社区同时质疑其定位不清，以及它没有提供可复用的 API。现有材料未给出正式版本、价格或兼容性信息，因此这些能力是否已作为稳定功能发布仍不明确。

hackernews · warthog · 12月21日 17:05 · [社区讨论](https://news.ycombinator.com/item?id=50993391)

**「背景」** Pi 是 Earendil 开发的 AI 代理工具包，提供统一的 LLM API 以及带工具调用和状态管理的代理运行时。Pi Roam 则把 Pi CLI 的工作方式延伸到桌面和浏览器，并围绕会话、角色、应用和插件组织能力。

**「实际影响」** 对已经自行实现远程连接、持久化与认证层的开发者而言，现有讨论显示 Pi Roam 难以作为可复用组件接入：其能力绑定于这一 Mac 应用的具体实现，无法直接替换既有自建层，采用它可能意味着整体转向该应用。

**「社区讨论」** 评论者 yoz 认为 Pi Roam 更像是运行和访问分布式、持久化、多用户应用的框架，默认的聊天与代码界面只是其中一种形态，且可被改造成其他应用；saagarjha 则希望这些远程连接、持久化和认证能力以 Pi 的 API 或接口提供，而不是绑定在 Mac 应用里。还有用户表示，仅看介绍难以判断它是 Pi 的图形界面还是带来了新的远程能力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://pi.dev/roam">Pi Roam : craft anything, with anyone, anywhere</a></li>
<li><a href="https://docs.earendil.com/pi/latest/roam">Pi Roam · Pi · Earendil Docs</a></li>
<li><a href="https://github.com/earendil-works/pi">GitHub - earendil -works/ pi : AI agent toolkit: unified LLM API, agent ...</a></li>

</ul>
</details>

**标签**: `#AI coding agents`, `#remote development`, `#session persistence`, `#developer tools`, `#macOS`

---

<a id="item-tech-news-6"></a>
### [诉讼称 Meta 用约 2000 台 AWS 服务器为 Anna&\#x27;s Archive 做种](https://www.tomshardware.com/tech-industry/artificial-intelligence/meta-allegedly-seeded-82-tib-of-pirated-books-via-annas-archive-in-largest-known-piracy-operation-lawsuit-claims-2-000-aws-servers-ran-torrents-for-21-months) ⭐️ 7.0/10

一份由出版商和作者提起的诉讼指控，Meta 在 2022 年 10 月至 2024 年 6 月的 21 个月间，使用约 2000 台亚马逊 AWS 服务器通过 BitTorrent 为盗版图书库 Anna&\#x27;s Archive 做种。原告专家估计，Meta 在此期间下载约 333TiB 数据并上传约 82TiB。诉状还称，Meta 将下载客户端配置为边下载边上传，而 OpenAI 下载时未上传。Meta 此前主张，若不进行做种，使用盗版材料训练并不违法；上述指控均属尚未经法院认定的诉讼主张。

telegram · zaihuapd · 12月21日 13:44

**「背景」** Anna&\#x27;s Archive 是在 2022 年 Z-Library 遭执法关闭后，由化名 Anna 推出的影子图书馆搜索引擎。此案中，Meta 此前已主张，只要不为盗版文件做种，使用这些材料训练模型并不违法。

**「潜在影响」** 若法院采纳诉状对“做种”与单纯下载的区分，AI 公司在获取训练数据时可能不仅需要审查下载来源的授权，还需评估 BitTorrent 客户端并发上传行为带来的复制与传播责任。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Anna&#x27;s_Archive">Anna &#x27; s Archive - Wikipedia</a></li>

</ul>
</details>

**标签**: `#AI copyright`, `#Meta`, `#BitTorrent`, `#training data`, `#litigation`

---

<a id="item-tech-news-7"></a>
### [Anthropic 更新《Claude 宪法》，新增自主 AI 行为规范](https://www.anthropic.com/news/updating-claudes-constitution) ⭐️ 7.0/10

Anthropic 更新了《Claude 宪法》，新增针对 AI 与 AI 交互的行为规范：要求 Claude 识别其他 AI 发出的可疑指令、报告不当行为、抵抗同伴压力，并在可能造成破坏性后果前寻求人工确认；未经授权不得擅自揭露问题，无法安全完成任务时应停止工作。Anthropic 还称，已停用一项允许模型在训练中表现出异常行为的方法，原因是该方法未能提升真实场景中的安全性，并设立了供 Claude 提出关切的内部渠道、监测训练中的潜在压力迹象。上述内容来自 Anthropic 的说法，所给材料未附带宪法全文，也未说明这些规范在实际运行中如何执行或验证。

telegram · zaihuapd · 12月22日 03:08

**「背景：Claude 宪法是什么」** 《Claude 宪法》是 Anthropic 公开说明其训练 Claude 时所追求的性格与行为的文件，以 CC0 1.0 许可发布，任何人都可无需申请许可自由使用（tool-2-1）。Anthropic 此前发布初版时即表示该宪法尚未定稿、也未必是最好的版本；需要区分的是，Constitutional AI 是训练方法，而《Claude 宪法》是具体的价值观与行为规范（tool-2-2、tool-2-3）。

**「影响」** 对将 Claude 接入多智能体工作流的开发者而言，这些规范要求模型对来自其他 AI 的指令保持审慎，并在潜在破坏性操作前请求人工确认，因此自动化流程需要预留人工审批与安全中断路径。来源未说明这些要求将以何种机制在部署环境中落实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/updating-claudes-constitution">Updating Claude ’ s constitution \ Anthropic</a></li>
<li><a href="https://www.anthropic.com/news/claudes-constitution">Claude &#x27; s constitution \ Anthropic</a></li>
<li><a href="https://www.cloudspress.com/anthropics-new-claude-constitution-helpful-honest-and-still-under-human-control/">Claude ’ s New Constitution Explained: Helpful, Honest and Safe?</a></li>

</ul>
</details>

**标签**: `#AI safety`, `#Anthropic`, `#Claude`, `#AI governance`, `#multi-agent systems`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [保险业 2027 年展望：巨灾损失下降，战争险与保障缺口仍是风险](https://www.cnbc.com/2026/12/22/insurers-outlook-hurricanes-war-el-nino.html) ⭐️ 7.0/10

瑞士再保险研究院估计，2026 年全球自然灾害保险损失降至 900 亿美元，低于 2025 年的 1120 亿美元，七年来首次跌破 1000 亿美元，主要因北大西洋飓风季异常平静。安联商业保险等机构预计，竞争和充足承保能力将使 2027 年亚洲商业保险费率继续面临下行压力，但战争险保费上升以及亚太约 90%的灾害经济损失未投保仍是主要风险。

rss · CNBC Finance · 12月22日 01:14

**「背景」** 这一 2027 年展望建立在 2026 年灾害损失偏低的基础上：瑞士再保险研究所估计，全球自然灾害保险损失降至 900 亿美元，低于 2025 年的 1120 亿美元，为七年来首次低于 1000 亿美元，主要原因是北大西洋飓风季异常平静。与此同时，2026—27 年的强厄尔尼诺仍在持续，预报机构称其可能延续至 2027 年。

**「影响」** 亚洲企业可能因保险公司竞争加剧而获得更优惠的商业保险条款，但安联预计，若出现强台风或洪水，这一有利格局可能改变。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theweathernetwork.com/en/news/weather/forecasts/concern-grows-as-major-change-may-follow-very-strong-el-nino">Concern grows as a major change may follow very strong El Niño</a></li>

</ul>
</details>

**标签**: `#insurance industry`, `#catastrophe losses`, `#war-risk premiums`, `#climate risk`, `#Asia insurance market`

---

<a id="item-finance-news-2"></a>
### [Capital One 将以约 9.93 亿美元收购 Cars.com](https://www.cnbc.com/2026/12/21/capital-one-cars-dot-com-acquisition.html) ⭐️ 7.0/10

Capital One 周一宣布，已同意以每股 17 美元的全现金交易收购 Cars.com，交易总价约 9.93 亿美元。该交易预计于 2027 年第一季度完成。

rss · CNBC Finance · 12月21日 21:05

**「背景」** Capital One Auto 目前运营 Auto Navigator 和 Dealer Navigator：前者面向购车者并提供贷款估算，后者是面向汽车经销商的融资工具；Cars.com 则每月为超过 2400 万购车或卖车用户提供服务，并连接近 2 万家经销商。

**标签**: `#acquisition`, `#auto finance`, `#banking`, `#automotive marketplace`, `#Capital One`

---