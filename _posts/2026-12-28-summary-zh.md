---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

> 从 29 条内容中筛选出 6 条重要资讯。

---

**科技新闻**
1. [SK 海力士提前量产 HBM4E，八层 32 GB 版本先行](#item-tech-news-1) ⭐️ 8.0/10
2. [特朗普拒签不否决，美芯片出口管制法案将自动成法](#item-tech-news-2) ⭐️ 8.0/10
3. [Asahi Linux 7.4 报告：触控板触觉与音频采样率](#item-tech-news-3) ⭐️ 7.0/10
4. [Epoch AI 估英伟达 AI 芯片占全球 EUV 产能 6%–9%](#item-tech-news-4) ⭐️ 7.0/10
5. [OpenAI 称 AI 已证明 BSD 猜想更强形式，尚待验证](#item-tech-news-5) ⭐️ 7.0/10

**财经新闻**
1. [前 11 月工业企业利润同比增长 14.8%](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [SK 海力士提前量产 HBM4E，八层 32 GB 版本先行](https://www.bloomberg.com/news/articles/2026-12-27/sk-hynix-starts-mass-output-of-hbm4e-early-amid-samsung-rivalry) ⭐️ 8.0/10

SK 海力士 12 月 27 日宣布完成下一代 AI 用 DRAM“HBM4E”开发，并比原计划提前启动量产，先行投产八层 32 GB 版本，由 8 颗 32 Gb DRAM 裸片垂直堆叠。该产品采用第六代 10 纳米级工艺 DRAM、12 纳米基底芯片和 Advanced MR-MUF 封装。SK 海力士称，其每引脚速度超过 16 Gbps，能效较 HBM4 提升逾 20%。此前，该公司已于 6 月开始 12 层 48 GB 版本送样；彭博称，此次提前量产正值其与三星电子的竞争加剧。

telegram · zaihuapd · 12月27日 06:06

**「背景」** 高带宽内存（HBM）通过垂直堆叠多颗 DRAM 裸片，并配合基底芯片与先进封装，为 AI 计算提供高带宽和低功耗的数据通路。SK 海力士的 HBM4E 是 HBM4 的下一代产品；按该公司说法，6 月已开始 12 层 48 GB 版本送样，而此次先行量产的是八层 32 GB 版本。

**「影响与限制」** 此次率先量产的规格是八层 32 GB 堆叠；12 层 48 GB 版本虽已开始送样，但公告未将其列入此次量产范围，因此需要更高容量 HBM4E 堆叠的 AI 芯片设计暂时只能依赖样片。

**标签**: `#HBM4E`, `#SK Hynix`, `#AI memory`, `#semiconductors`, `#DRAM`

---

<a id="item-tech-news-2"></a>
### [特朗普拒签不否决，美芯片出口管制法案将自动成法](https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d) ⭐️ 8.0/10

美国总统特朗普拒绝签署《2026 年出口管制现代化法案》，但表示不会行使否决权，该法案将于 2027 年 1 月 1 日自动生效。据 AP 报道，法案把总处理性能（TPP）、DRAM 带宽等芯片性能门槛从行政规则写入联邦法律，明确限制英伟达 Blackwell 级别等顶级 AI 芯片对华出口，使未来放松管制须经国会修法。法案还要求受控芯片配备位置验证等安全机制，要求商务部在 60 天内就受关注国家实体远程访问境外美制受控 AI 算力出台许可证规则，并禁止代工产能转用于对华出口、规定同型号受控芯片对华及澳门累计出货量不得超过其在美国境内交付量的 50%。此外，法案将管制延伸至阿斯麦、东京威力科创等盟友设备及已售设备维护，要求盟友在 150 天内（最多延长 90 天）对齐出口管制，将“模型蒸馏”纳入打击范围，并把单次违规民事罚款上限从 30 万美元提高至 120 万美元或交易金额的 4 倍、增设批准许可证前提前 15 天向国会提交副本的要求；欧盟委员会和荷兰政府已对域外管辖条款表示反对。

telegram · zaihuapd · 12月28日 01:01

**「背景」** 此前美国对华先进芯片出口限制多依据商务部的行政规章（出口管理条例）实施，具体性能门槛与管制范围由行政部门通过规则调整，总统在收紧或放松上都拥有较大裁量空间。据美联社与 CNBC 报道，《出口管制现代化法案》（Export Controls Modernization Act）将在特朗普不签字的情况下于 1 月 1 日自动成法，把相关限制从行政规则上升为联邦法律。

**「影响：逐笔许可与维护许可挤压厂商在华业务」** 法案生效后，出口商不能再依赖通用许可批量出货：每笔出货都需申请许可；受控型号对华及澳门的累计出货量被限制为不超过其在美国境内交付量的 50%，这直接约束了英伟达等厂商的出货安排。芯片制造设备的既有维护与技术服务也被纳入许可制：据 CNBC 报道，总部位于欧洲的 ASML 因美国收紧对华 AI 芯片销售的立法而被卷入其中。据《韩国时报》报道，三星电子与 SK 海力士面临的维持中国业务压力加大；CEPA 的分析同时指出，当前版本对非中国企业在中国境内既有的晶圆厂（主要是三星与 SK 海力士）给予豁免。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d">Trump won&#x27;t sign chips export control bill but it will become ...</a></li>
<li><a href="https://www.cnbc.com/2026/12/27/trump-chip-export-control-bill.html">Trump to let export-control bill become law without his signature</a></li>
<li><a href="https://www.politico.com/news/2026/12/27/trump-now-says-he-will-not-sign-bill-restricting-chip-exports-01228192">Trump now says he will not sign bill restricting chip exports</a></li>
<li><a href="https://www.koreatimes.co.kr/business/tech-science/20261222/samsung-sk-hynix-face-tougher-fight-to-sustain-china-operations">Samsung, SK hynix face tougher fight to sustain China ...</a></li>
<li><a href="https://cepa.org/article/lighting-the-match-us-export-controls-squeeze-allies/">Lighting the MATCH: US Export Controls Squeeze Allies</a></li>
<li><a href="https://www.cnbc.com/2026/12/23/asml-ai-chip-export-bill-china.html">ASML caught in crossfire of AI chip export bill, vows to push ...</a></li>

</ul>
</details>

**标签**: `#export controls`, `#AI chips`, `#semiconductors`, `#U.S. policy`, `#Nvidia`

---

<a id="item-tech-news-3"></a>
### [Asahi Linux 7.4 报告：触控板触觉与音频采样率](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 7.0/10

Asahi Linux 项目发布 7.4 进展报告，记录其持续进行的 Apple Silicon 逆向工程工作。报告详细介绍了触控板触觉反馈（Taptic Engine）和音频采样率处理等技术议题。该报告是阶段性技术更新，并未被描述为新驱动已交付或兼容性已完成的公告。

hackernews · hjun1052 · 12月27日 10:13 · [社区讨论](https://news.ycombinator.com/item?id=51072336)

**「背景」** Apple Silicon Mac 的触控板在 Linux 下由 hid-magicmouse 驱动处理，但此前该驱动不会把掌根接触作为“手掌”上报给 libinput，导致掌根被当成手指并引发误点击；Force Touch 的按压反馈则需要单独实现对 Taptic Engine 的支持。Asahi Linux 的 Linux 7.4 进度报告涉及的触控板修正，正是针对这两项既有驱动行为。

**「影响」** 对在 Apple Silicon 上开发或使用 Linux 的群体而言，报告中对触控板和音频子系统的拆解可作为后续驱动实现的参考，但不应把这份进展报告视为这些功能已经可用或兼容性已经完成的证据。

**「社区讨论」** 多名评论者称赞报告的技术深度，尤其提到对 Taptic Engine 触控板触觉反馈和音频采样率处理的逆向细节。一名用户表示在 M1 Pro 上使用 NixOS 时更偏好 Asahi，另一名用户则表示在 Touch ID 支持前不会安装；也有人追问其他 ARM Mac Linux 项目的支持与许可情况。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://shattered.io/asahi-linux-7-4-palm-rejection-kvm-apple-m3-trackpad-dec-27/">Asahi Linux 7.4 Fixes Palm Rejection, Adds M3 KVM</a></li>
<li><a href="https://linuxvox.com/news/asahi-linux-palm-rejection-fix/">Asahi Linux Palm Rejection Fix: Update Your MacBook</a></li>

</ul>
</details>

**标签**: `#Linux`, `#Apple Silicon`, `#reverse engineering`, `#hardware`, `#open source`

---

<a id="item-tech-news-4"></a>
### [Epoch AI 估英伟达 AI 芯片占全球 EUV 产能 6%–9%](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 7.0/10

Epoch AI 估算，英伟达 AI 芯片目前消耗全球极紫外（EUV）光刻产能的 6%–9%，高于 2023 年的 1%。这是分析性估算，而非厂商披露或独立实测，显示 AI 加速器对先进制程制造能力的占用正在上升。

hackernews · acossta · 12月27日 13:29 · [社区讨论](https://news.ycombinator.com/item?id=51073598)

**「背景」** 极紫外（EUV）光刻使用波长约 13.5 纳米的极紫外光在晶圆上刻蚀出最先进的电路特征，是生产领先制程逻辑芯片与先进存储芯片的关键环节，而 ASML 是这类光刻设备的唯一供应商。Epoch AI 的估算以 2023 年 Nvidia AI 芯片约占全球 EUV 产能 1% 为对比基准，得出当前这一比例为 6–9%；该数字属于第三方分析估算，并非厂商披露的产能数据。

**「影响」** 如果该估算成立，AI 加速器已成为领先制程产能中不可忽视的占用者，其他依赖相同 EUV 产能的芯片设计方可能面临更紧的排产和成本压力，需要把 AI 芯片需求纳入产能规划。

**「社区讨论」** 评论区对产能结构提出不同关注：有评论者称约一半 EUV 产能用于高带宽内存制造，并担忧资本密集的 AI 硬件挤占创业者可用的通用硬件；也有人质疑其余大部分产能的用途，并指出 EUV 设备集中于单一荷兰供应商带来的供应链脆弱性。这些均为评论者观点，并非已核实事实。

**标签**: `#AI hardware`, `#semiconductors`, `#EUV lithography`, `#supply chain`, `#Nvidia`

---

<a id="item-tech-news-5"></a>
### [OpenAI 称 AI 已证明 BSD 猜想更强形式，尚待验证](https://the-decoder.com/openai-says-its-ai-has-now-solved-the-stronger-version-of-a-millennium-prize-problem/) ⭐️ 7.0/10

OpenAI 称其内部 AI 已证明伯奇和斯温纳顿-戴尔猜想（BSD 猜想）的更强形式；该猜想是七大千禧年大奖难题之一。相关结果已发布在 GitHub 上，距 12 月 19 日提出较弱形式的证明仅隔 6 天。据报道，这两份证明仍需独立审查和验证；据称该模型在过程中提出了两个新数学理论，其中一个理论单独横跨 4 篇配套长文。伦敦数学教授 Abhishek Saha 评论称，这显示出类似递归自我改进的迹象，但该评论是对所公布材料的判断，并不构成对证明的验证。

telegram · zaihuapd · 12月27日 13:53

**「背景」** 伯奇和斯温纳顿-戴尔猜想（BSD 猜想）是七大千禧年大奖难题之一，涉及椭圆曲线与阿贝尔簇；其更强形式除包含涉及曲线秩的等式外，还包括对首项系数的精确公式。此次声明是同一路线上的后续：据该报道，OpenAI 在 12 月 19 日刚提出较弱形式的证明，6 天后又发布了更强形式的证明，两份证明均尚待独立审查。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cryptobriefing.com/openai-ai-birch-swinnerton-dyer-stronger-proof/">OpenAI says its AI proved the stronger Birch and Swinnerton-Dyer...</a></li>

</ul>
</details>

**标签**: `#AI for mathematics`, `#BSD conjecture`, `#OpenAI`, `#proof verification`, `#research claims`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [前 11 月工业企业利润同比增长 14.8%](https://www.peopleapp.com/column/30053859878-500007847075) ⭐️ 7.0/10

国家统计局 12 月 27 日公布，2026 年前 11 个月中国工业企业利润同比增长 14.8%，总额达 7.45 万亿元人民币；其中电子设备制造利润同比增长 103.1%，统计局称这受人工智能相关设备需求带动。11 月当月工业企业利润同比增长 4.9%。

telegram · zaihuapd · 12月27日 04:27

**「背景」** 国家统计局解读称，1—11 月电子行业利润同比增长 1.0 倍，拉动全部规模以上工业企业利润增长 10.0 个百分点。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.stats.gov.cn/sj/sjjd/202612/t20261227_1966159.html">国家统计局工业司首席统计师于卫宁解读2026年1—11月份工业企业利润数...</a></li>

</ul>
</details>

**标签**: `#China economy`, `#industrial profits`, `#macroeconomic data`, `#electronics and AI hardware`, `#National Bureau of Statistics`

---