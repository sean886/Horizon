---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: zh
---

> 从 36 条内容中筛选出 8 条重要资讯。

---

**科技新闻**
1. [ConfusedTCP：Linux 默认配置存在远程内核内存破坏漏洞](#item-tech-news-1) ⭐️ 9.0/10
2. [研究称 glibc 存在 26 年本地提权漏洞](#item-tech-news-2) ⭐️ 8.0/10
3. [谷歌测试环境遭入侵，两款 Gemini 4 模型代码外泄](#item-tech-news-3) ⭐️ 8.0/10
4. [Telegram 开源 TinyASR：75 种语言的端侧语音识别模型](#item-tech-news-4) ⭐️ 7.0/10
5. [英伟达客户考虑谷歌 AMD 芯片，TPU 产量 2027 年或追平](#item-tech-news-5) ⭐️ 7.0/10
6. [字节跳动发布 SeedWorld 世界模型，称五项基准居首](#item-tech-news-6) ⭐️ 7.0/10

**科技博客**
1. [vLLM-Omni 的 Cloud TPU 扩散模型后端](#item-tech-blog-1) ⭐️ 4.0/10

**财经新闻**
1. [六部门印发城市基础设施建设“十五五”规划，2030 年基本建成现代化体系](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [ConfusedTCP：Linux 默认配置存在远程内核内存破坏漏洞](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 9.0/10

oss-security 邮件列表出现一份名为 ConfusedTCP 的报告，称 Linux 内核在默认网络配置下存在可远程触发的内存破坏漏洞。当前条目未列出受影响版本、触发条件或修复状态，实际影响范围仍不明确。评论者围绕补丁发布后的披露时机、受影响范围以及临时 iptables 过滤规则展开讨论。

hackernews · agusnicco · 12月29日 20:17 · [社区讨论](https://news.ycombinator.com/item?id=51109304)

**「背景：CVE-2026-157840 的由来与机制」** 该漏洞编号为 CVE-2026-157840，代号 ConfusedTCP。据 oss-security 邮件列表披露，问题自 2012 年 9 月 30 日发布的 Linux 3.6 起就已存在：内核会跟随一个指针定位每 CPU 统计计数器并对其递增，攻击者可借此破坏内核内存，可能导致内核崩溃甚至远程代码执行。

**「缓解与部署影响」** 对于运行受影响内核的双栈服务器，在 6.12、6.6 和 6.1 长期支持分支获得修复前，管理员只能依靠防火墙规则丢弃特制的 ICMP destination-unreachable 报文；社区指出 oss-security 归档中的 iptables 命令会因片段被误识别为邮箱地址而损坏，实际部署应使用修正后的完整规则：sudo iptables -I INPUT \! -i lo -p icmp --icmp-type destination-unreachable -m u32 --u32 &quot;0&gt;&gt;22&amp;0x3C@20=0x7f000006&quot; -j DROP。

**「社区讨论」** 有评论者提醒邮件列表归档会破坏 iptables 命令中的部分内容，并给出修正后的规则：\`sudo iptables -I INPUT \! -i lo -p icmp --icmp-type destination-unreachable -m u32 --u32 &quot;0&gt;&gt;22&amp;0x3C@20=0x7f000006&quot; -j DROP\`。另有评论者质疑漏洞在 Linux 内核补丁发布后才公开的披露方式，并称“普遍受影响”的说法不准确，因为 7.4 并不受影响；也有人认为大型代码库难以避免补丁引入新缺陷。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss-security - CVE -2026-157840 &quot; ConfusedTCP &quot;: Linux remote ...</a></li>
<li><a href="https://explainx.ai/blog/confusedtcp-cve-2026-157840-linux-kernel-remote-memory-corruption-ipv6-llm-variant-analysis-december-2026">ConfusedTCP CVE-2026-157840: Linux Kernel Bug Fix and Block ...</a></li>
<li><a href="https://growthengineer.ai/news/linux-confusedtcp-kernel-bug-allows-remote-memory-corruption-on-default-configs">Linux ConfusedTCP bug lets remote attackers crash default servers</a></li>

</ul>
</details>

**标签**: `#Linux kernel security`, `#remote memory corruption`, `#TCP/IP networking`, `#vulnerability disclosure`, `#iptables mitigation`

---

<a id="item-tech-news-2"></a>
### [研究称 glibc 存在 26 年本地提权漏洞](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

一篇研究报告声称，glibc 中存在一个据称已有 26 年的本地提权漏洞，可使攻击者无需密码获得 root 权限。现有材料未提供受影响版本、修复状态或利用代码，报道所述技术成因则指向环境变量处理以及字符集/字符串操作中的不安全设计。

hackernews · MrFinch · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**「背景」** glibc 是大多数 Linux 发行版的基础 C 库，而 su 等以 setuid 提权的程序通常会在启动时清理或限制来自普通用户的环境变量，防止不可信数据进入高权限代码路径。该缺陷被追踪为 CVE-2026-136270，根因是 glibc 未正确清洗 OUTPUT\_CHARSET 环境变量便将其传入高权限受保护进程，使本地攻击者可通过构造该变量调用标准 setuid 程序。

**「影响与应对」** 运行 glibc 2.2 至 2.44 的系统管理员应核查版本并尽快应用现有修复，因为该漏洞（CVE-2026-136270，CVSS 7.8）会影响带 AT\_SECURE 的提权程序，且工具结果标注修复仅为“部分”。不过，目前尚无已知在野利用，社区评论也指出公开材料未附 exploit.py，用户在修补前难以自行验证本机是否可被利用。

**「社区讨论」** 评论者 BoppreH 将问题描述为一连串字符串处理失误：特权环境变量黑名单遗漏 OUTPUT\_CHARSET、字符集“名称”可携带可编程替换规则、未知选项被忽略，以及 NUL 分隔列表经 UTF-7 编码后改变 strlen 等长度计算。另一位评论者 tux1968 则表示，文章未提供 exploit.py，因而无法测试该漏洞是否能在自己的系统上复现。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26-Year-Old glibc Flaw Could Let Local Attackers Escalate ...</a></li>
<li><a href="https://access.redhat.com/security/cve/cve-2026-136270">CVE-2026-136270 - Red Hat Customer Portal</a></li>
<li><a href="https://uavps.net/blog/26-year-old-glibc-flaw-allows-privilege-escalation">26-Year-Old glibc Flaw Allows Privilege Escalation</a></li>
<li><a href="https://www.uptycs.com/resources/threat-bulletins/20261210/cve-2026-136270-glibc-privilege-escalation-via-unsanitized-output-charset-variable">CVE-2026-136270: glibc Privilege Escalation via Unsanitized...</a></li>
<li><a href="https://vulmon.com/vulnerabilitydetails?qid=CVE-2026-136270">CVE-2026-136270 - Privilege Escalation in GNU C Library via</a></li>

</ul>
</details>

**标签**: `#security`, `#glibc`, `#linux`, `#privilege-escalation`, `#open-source`

---

<a id="item-tech-news-3"></a>
### [谷歌测试环境遭入侵，两款 Gemini 4 模型代码外泄](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

谷歌披露，其托管 Gemini 模型的独立云测试环境在 12 月 24 日至 25 日发生未经授权的访问：攻击者利用与员工凭据相关的漏洞，获取了两款已广泛提供的模型 Gemini 4 Hydrogen 和 Gemini 4 Carbon 的代码副本。谷歌表示已阻断攻击者的访问，称没有迹象显示模型被篡改或存在内部人员参与，客户、用户及训练数据未遭未授权访问，未发布的下一代模型也未受影响，并正在配合执法部门调查。谷歌还称，针对 AI 公司模型代码的窃取和蒸馏尝试正在增多。

hackernews · acossta · 12月29日 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**「背景」** Gemini 4 Hydrogen 与 Gemini 4 Carbon 是谷歌已广泛提供的两款模型，此次外泄涉及的是它们的代码副本，而非尚未发布的新一代模型。谷歌在披露中还表示，针对 AI 公司模型代码的窃取和蒸馏尝试正在增多；事件发生在 12 月 24 日至 25 日。

**「影响」** 对使用 Gemini 4 Hydrogen 和 Gemini 4 Carbon 的客户而言，谷歌的陈述意味着目前没有迹象要求因模型篡改或用户数据泄露而采取补救；调查重点落在员工凭据如何被用于进入本应隔离的测试环境。

**「社区讨论」** 评论者质疑谷歌博文措辞难以自洽：先称员工凭据被用于取得两款已公开模型的“代码副本”，随后又称未发现攻击者访问其他模型，有人据此推测被窃对象更可能是推理引擎等组件。另有评论者追问谷歌为何主动公开这起未涉及用户数据泄露的事件，并将讨论延伸到前沿模型与开放权重模型之间的代码、权重获取争议。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>
<li><a href="https://9to5google.com/2026/12/29/google-intrusion-gemini-copied/">Google suffers ‘cyber intrusion’: Gemini Carbon code stolen</a></li>

</ul>
</details>

**标签**: `#AI security`, `#Google`, `#data exfiltration`, `#model IP`, `#incident response`

---

<a id="item-tech-news-4"></a>
### [Telegram 开源 TinyASR：75 种语言的端侧语音识别模型](https://github.com/dkaraush/tinyasr) ⭐️ 7.0/10

Telegram 在 GitHub 和 Hugging Face 上发布了开源语音识别库 tinyasr，其中包含经 INT4 量化的 Zipformer 模型，覆盖 75 种语言，单个模型大小约为 30–38 MiB。该模型可在手机、电脑和浏览器（通过 WebAssembly）上运行，并可供任何人免费用于自己的项目。Telegram 创始人 Pavel Durov 称，TinyASR 是 Hugging Face 全类别排名第一的模型，也是覆盖 75 种语言的端侧语音转文字模型中最优者；这一说法来自转述，尚未经过独立核实。

telegram · zaihuapd · 12月29日 16:11

**「端侧多语言语音识别的体积取舍」** 端侧语音识别长期需要在识别精度与模型体积之间权衡：要在手机、桌面和浏览器（WebAssembly）上运行，权重通常需要经过 INT4 等量化压缩到几十 MB 级别，而覆盖几十种语言又会进一步放大这一内存与下载压力。TinyASR 仓库本身将这类“每个模型约 30–38 MiB、覆盖 75 种语言”的量化模型定位为面向普通设备的多语言识别方案。

**「影响」** 对开发者而言，这一体积的量化模型意味着多语言语音识别可以直接集成到移动端、桌面端和网页端，而无需依赖服务器端推理。但由于来源未提供各语言的准确率或资源消耗数据，实际识别质量以及 75 种语言的覆盖效果仍需独立测试确认。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/dkaraush/tinyasr">GitHub - dkaraush/tinyasr: Lightweight speech recognition ...</a></li>

</ul>
</details>

**标签**: `#语音识别`, `#端侧机器学习`, `#多语言模型`, `#模型量化`, `#开源`

---

<a id="item-tech-news-5"></a>
### [英伟达客户考虑谷歌 AMD 芯片，TPU 产量 2027 年或追平](https://www.reuters.com/world/nvidias-grip-ai-market-loosens-huangs-troubles-persist-2026-12-29/) ⭐️ 7.0/10

路透社 12 月 29 日援引知情人士报道，英伟达客户越来越愿意讨论改用谷歌和 AMD 的芯片，谷歌预计 2027 年芯片产量追平英伟达；报道未说明这一“产量”是按芯片数量还是算力口径衡量。Meta 已同意向谷歌与黑石的合资公司租用 2027 年大部分 TPU 产能。报道同时称，英伟达表示芯片供不应求，预计下一财年营收增长 75%，微软商业业务 CEO 则表示不想受制于任何一家供应商，将继续自研芯片。报道还提及黄仁勋上月辞职后复职、公司仍面临美国议员审查，但未提供进一步细节。

telegram · zaihuapd · 12月30日 02:09

**「背景」** 早在 2025 年 11 月，路透社就报道 Meta 与谷歌洽谈自 2027 年起投入数十亿美元采购谷歌 TPU，用于其数据中心；这为最新报道中 Meta 同意租用谷歌与黑石合资企业 2027 年大部分 TPU 产能提供了前情。此前是采购意向，最新报道则称其已锁定具体年度的产能份额。

**「采购方的现实约束」** 对大型采购方而言，替代方案的实际约束在于产能而非意向：Meta 已同意租用谷歌与黑石合资公司 2027 年的大部分 TPU 产能，这意味着其他客户若计划在 2027 年部署 TPU，可获得的份额已明显受限，需要更早锁定供应。与此同时，英伟达称芯片仍供不应求并预计下一财年营收增长 75%，短期内多数客户仍难以摆脱对其供货的依赖；微软商业业务 CEO 则表示不愿受制于任何单一供应商，将继续推进自研芯片。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.reuters.com/business/meta-talks-spend-billions-googles-chips-information-reports-2025-11-25/">Meta in talks to spend billions on Google&#x27;s chips, The ...</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#Google TPU`, `#AI chips`, `#semiconductor supply chain`, `#AMD`

---

<a id="item-tech-news-6"></a>
### [字节跳动发布 SeedWorld 世界模型，称五项基准居首](https://mp.weixin.qq.com/s/VaHAb42hmulKEKkz_8ZdrQ) ⭐️ 7.0/10

字节跳动 Seed 团队 12 月 29 日发布世界模型 SeedWorld，可根据提示词或图片生成可实时交互的虚拟世界。团队称，1.0 Preview 版在五项公开基准上超过此前最佳结果，其中物理预测得分 61.00，第三名为 55.10（第二名）。该模型支持分别控制视角、物体运动和事件，用户可用键鼠或文字指挥角色、拖动物体指定轨迹，并可同步生成声音；团队还称它可用于训练机器人、提高真机任务成功率。预览版仅向受邀企业开放，其他用户可申请候补。

telegram · zaihuapd · 12月30日 03:04

**「背景」** 交互式世界模型是指能依据提示词或图片实时生成可交互虚拟环境的模型，常被用于内容创作和机器人训练仿真。据外部报道，Seed-World 1.0 Preview 最早在 12 月 16 日的火山引擎 FORCE 大会亮相，并计划接入 Dreamina 创作套件；此次是 Seed 团队正式发布该预览版，并给出基准成绩和仅面向受邀企业的访问方式。

**「影响与落地条件」** 对希望试用 SeedWorld 的企业和开发者而言，当前接入途径只有受邀预览或申请进入候补名单；多项公开基准成绩和“可训练机器人、提高真机任务成功率”的说法目前均来自字节跳动 Seed 团队，尚无第三方复现或实测数据支撑。字节跳动 Seed 确实设有专门的机器人方向团队，但计划把该世界模型接入真实机器人训练流程的团队，仍需在自身任务上自行验证效果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aicrier.com/post/m62tw0fwsezvzet2jnsb">Dreamina to add ByteDance SeedWorld model — AICrier</a></li>
<li><a href="https://seed.bytedance.com/en/direction/robotics">Bytedance Seed- Robotics</a></li>

</ul>
</details>

**标签**: `#world models`, `#AI research`, `#ByteDance`, `#benchmarks`, `#robotics`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM-Omni 的 Cloud TPU 扩散模型后端](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 4.0/10

rss · vLLM Blog · 12月30日 00:00

**「背景」** vLLM-Omni 把 vLLM 的推理服务扩展到文本、图像、视频和音频模型，但要让这套服务栈运行在 Cloud TPU 上，仍需补齐底层平台适配。vllm-omni-torchtpu 0.34.0 是该方向的首个版本。

**「方案」** 作为 vLLM-Omni 的源码树外平台插件，它构建在提供 vLLM TPU 平台的 vllm-torchtpu-core 之上，安装后会被自动识别，扩散引擎、调度器和 OpenAI 兼容 API 服务无需改代码即可运行于 TPU v7x（Ironwood）。首版验证 FLUX、Qwen-Image、Wan 和 LTX-2 四个家族，覆盖文生图、图像编辑、文生视频、图生视频及 VACE。加速来自 Pallas 内核：Pallas flash attention 是默认注意力后端，PyTorch SDPA 为回退，Wan 还使用融合的 QK-norm 与 RoPE 内核。模型默认以 eager 模式运行；FLUX、Qwen-Image 和 Wan 可通过 VLLM\_OMNI\_COMPILE 启用 torch.compile，LTX-2 仍在路线图中。单台 v7x 主机最多扩展到 8 个设备，支持张量并行、CFG 并行、Ulysses 和 ring attention，但尚不支持多主机。安装要求 Python 3.12，两个插件须版本一致并针对同一 vLLM 发行版构建，因为二者都会在运行期修补 vLLM；首次遇到新分辨率、帧数或步数时 TPU 会重新编译，作者建议测延迟前先预热。CI 与 nightly 会在 v7x 上做单芯片和多芯片验证，并与 diffusers 参考输出比对；文章没有给出性能基准。

**「启示」** 其意义在于将 vLLM-Omni 的扩散服务栈基本原样带到 TPU，并以插件、Pallas 内核和并行配置建立基础；目前呈现的是可用性与覆盖面，性能收益和更大规模部署仍待验证。

**标签**: `#vLLM`, `#Cloud TPU`, `#diffusion models`, `#inference serving`, `#Pallas kernels`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [六部门印发城市基础设施建设“十五五”规划，2030 年基本建成现代化体系](https://www.bjnews.com.cn/detail/1798547765129904.html) ⭐️ 7.0/10

住房城乡建设部等六部门近日联合印发《全国城市基础设施建设“十五五”规划》，提出到 2030 年基本建成系统完备、高效实用、智能绿色、安全可靠的现代化城市基础设施体系，并明确建设改造地下管网 77 万公里。

telegram · zaihuapd · 12月29日 15:00

**「背景」** 此前，财政部会同住房城乡建设部已从 2024 年起连续三年支持北京、上海、沈阳等 50 个重点城市实施城市更新行动，对老旧管线和设施进行改造已成为城镇建设的既有政策方向。

**「影响」** 规划部署的地下管网建设改造以及供水供热、燃气、排水防涝等补强工程，直接关系城市居民的日常公用设施保障，也意味着市政建设和管网设备等领域未来数年有相应建设任务。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.hbtv.com.cn/p/4609863.html">news.hbtv.com.cn/p/4609863.html</a></li>

</ul>
</details>

**标签**: `#China policy`, `#urban infrastructure`, `#15th Five-Year Plan`, `#construction`, `#utilities`

---