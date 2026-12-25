---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

> 从 31 条内容中筛选出 7 条重要资讯。

---

**科技新闻**
1. [零点击 AirDrop 攻击链串联 TLS 与 iOS PDF 漏洞](#item-tech-news-1) ⭐️ 8.0/10
2. [黄仁勋称英伟达将转型为前沿 AI 模型公司](#item-tech-news-2) ⭐️ 8.0/10
3. [上游 anacron 被植入后门，影响 2.3-46 至 2.3-53](#item-tech-news-3) ⭐️ 7.0/10
4. [荷兰法院下令 Meta 停售智能眼镜](#item-tech-news-4) ⭐️ 7.0/10
5. [Arm Hackintosh 搭配定制 AMD RDNA3 Metal 驱动](#item-tech-news-5) ⭐️ 7.0/10
6. [腾讯混元开源 Hy4.1 flash，强化办公与电脑操作](#item-tech-news-6) ⭐️ 7.0/10

**财经新闻**
1. [路透社：追觅搁置 2027 年赴港 IPO，地方国资承诺 142 亿元后转向京东纾困](#item-finance-news-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [零点击 AirDrop 攻击链串联 TLS 与 iOS PDF 漏洞](https://calif.io/research/airdrop) ⭐️ 8.0/10

一份技术披露描述了一条针对 iOS AirDrop 的零点击攻击链，通过把 TLS 漏洞与 iOS PDF 查看器缺陷结合，据称可完成远程触发、沙箱逃逸并伪造身份。该材料属于漏洞研究披露，而不是已确认的在野利用或苹果修复公告。现有信息未给出受影响的 iOS 版本范围、漏洞编号或修补状态。

hackernews · tech234a · 12月24日 21:42 · [社区讨论](https://news.ycombinator.com/item?id=51043148)

**「背景」** AirDrop 的接收流程涉及 TLS 证书与验证记录检查；Calif 公布的研究把这一环节的缺陷与 iOS PDF 查看器问题串联，形成零点击攻击链，并另列一条利用被盗设备凭据的攻击路径。第三方报道将该 TLS 环节指向 iOS 27.3 上的 CVE-2026-114015，但当前条目未附原始披露内容，具体版本和漏洞编号仍应以研究全文为准。

**「对锁定模式的依赖受到削弱」** Lockdown Mode 的防护预期会因此降低：讨论中提到，开启 Lockdown Mode 后 AirDrop 不会自动接收文件，而是先询问用户；但伪造身份仍然有效，文件请求可伪装成来自用户自己的设备或联系人。据媒体报道，Calif 已在开启 Lockdown Mode 的 iPhone 18 Pro 上演示了通过恶意 AirDrop PDF 越狱，而且越狱在 iOS 27.2 更新后仍然存在；这说明仅靠“不自动接收文件”不足以拦截此类攻击，用户仍需对任何 AirDrop 请求保持警惕。上述结果来自研究者的演示，尚未见独立复现。

**「社区讨论」** 评论者质疑 iOS 的 PDF 查看器为何反复出现此类问题、是否应置于沙箱中，并有人认为 AirDrop 与 PDF 漏洞的组合尤其危险。另有评论者追问披露者是否就其所称的三个关键 iOS 漏洞（包括沙箱逃逸）通知 Apple，并引述称 Lockdown Mode 会阻止自动接收文件，但无法阻止伪造身份。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://calif.io/research/airdrop">AirDrop Me If You Can - calif.io</a></li>
<li><a href="https://www.startuphub.ai/ai-news/artificial-intelligence/2026/calif-builds-a-0-click-airdrop-chain-on-ios-27-3">Calif builds a 0-click AirDrop chain on iOS 27.3 - startuphub.ai</a></li>
<li><a href="https://www.gadgetreview.com/apples-lockdown-mode-was-supposed-to-protect-iphones-hackers-found-a-way-around-it">Apple&#x27;s Lockdown Mode Was Supposed to Protect iPhones ...</a></li>
<li><a href="https://tech.yahoo.com/cybersecurity/articles/hackers-jailbreak-iphone-lockdown-mode-134700574.html">Hackers Jailbreak iPhone In Lockdown Mode - Here&#x27;s Why This ...</a></li>
<li><a href="https://andro-news.com/en/iphone-18-pro-in-lockdown-mode-jailbroken-via-a-single-airdrop-pdf-file-surviving-ios-27-2-update/">iPhone 18 Pro in Lockdown Mode Jailbroken via a Single ...</a></li>

</ul>
</details>

**标签**: `#iOS security`, `#AirDrop`, `#zero-click exploits`, `#TLS`, `#vulnerability research`

---

<a id="item-tech-news-2"></a>
### [黄仁勋称英伟达将转型为前沿 AI 模型公司](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) ⭐️ 8.0/10

据报道，英伟达首席执行官黄仁勋表示，公司将转型为前沿 AI 模型公司。他同时称，在存在终端用途疑问的场景，英伟达将不再直接出售芯片，而是“租用”产品，并在整个供应链中保留技术所有权。目前提供的材料没有给出模型能力、发布时间或客户名单等细节，因此这仍是战略表态，而非已交付的产品。

hackernews · theanonymousone · 12月24日 11:33 · [社区讨论](https://news.ycombinator.com/item?id=51036170)

**「背景」** 英伟达长期向外部 AI 模型开发商供应 GPU，而黄仁勋此前把“前沿”定位放在物理 AI、机器人和生物学上，同一报道称他现在将语言模型也纳入目标，这使公司可能从芯片供应商变成其客户的模型竞争对手。另据《卫报》报道，美国出口管制生效后，许多先进 AI 芯片订单无法完成，二手市场出现供应过剩，为黄仁勋关于芯片追踪和“只租不卖”的讨论提供了政策与市场背景。

**「影响」** 对采购方而言，硬件即服务意味着部分芯片从买断改为租用，且英伟达在供应链中保留技术所有权；同时，模型公司需面对芯片供应商进入同一前沿模型市场的潜在竞争。

**「社区讨论」** 评论者对英伟达同时做模型和卖算力看法不一：有人认为这会加剧 OpenAI、Anthropic 面临的竞争，也有人担心英伟达与现有客户正面冲突，并以 3dfx 的例子和客户自研 GPU、ASIC 的可能说明风险。另有评论认为，工厂机器人等场景因延迟、断网安全和连续性要求更倾向本地推理，而吸引顶尖模型训练人才是英伟达成为前沿模型公司的最大障碍。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda">Huang : Nvidia Will Now Be a Frontier AI Model Company</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/23/cancelled-nvidia-orders-spark-glut-in-secondhand-ai-chip-market">Cancelled Nvidia orders spark glut in secondhand AI chip market</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#frontier AI models`, `#AI industry strategy`, `#hardware-as-a-service`, `#robotics`

---

<a id="item-tech-news-3"></a>
### [上游 anacron 被植入后门，影响 2.3-46 至 2.3-53](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 7.0/10

上游 anacron 自 2025 年 12 月起被植入后门，影响 2.3-46 至 2.3-53 版本。Ubuntu 26.10 和 Kali Linux 均发布了受影响包，而 Debian 稳定版不受影响，trixie 仅有 2.3-43；Debian 用户若不在 testing 或 sid，则不受影响。该后门包含多个组件，并从 /tmp 读取载荷，因此攻击者至少需要具备写入文件的能力。

hackernews · amlweems · 12月24日 19:48 · [社区讨论](https://news.ycombinator.com/item?id=51041924)

**「背景」** anacron 是 cron 的一种变体，用于补跑系统休眠或关机期间错过的定时任务；在桌面和笔记本环境中，它常作为 task-desktop、task-laptop 等默认任务集的依赖被安装。

**「影响与排查」** 运行受影响版本的 Ubuntu 26.10、Kali Linux 或 Debian testing/sid 系统需要升级或排查。有评论者报告，后门会在载荷文件被 anacron 处理后追加邮件头，使文件大小发生变化，因此仅按 4096 字节大小搜索 /tmp 可能漏报。

**「社区讨论」** 有评论者质疑，为何一个老牌稳定软件包会合并这种没有实际价值的大改动，并猜测攻击者为何只实现本地提权。另有评论者报告，在虚拟机测试中 anacron 会向载荷文件添加邮件头，使其大小变为约 4300 字节，导致基于 4096 字节的检测失效。

**标签**: `#security`, `#supply-chain`, `#open-source`, `#linux`, `#backdoor`

---

<a id="item-tech-news-4"></a>
### [荷兰法院下令 Meta 停售智能眼镜](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 7.0/10

荷兰一家法院已下令 Meta 停止在荷兰销售其智能眼镜，直接影响当地消费者和 Meta 在该国的销售业务。裁决理由是旁观者无法可靠判断自己是否正被拍摄：他们必须分辨普通眼镜与 Meta 眼镜，并查看是否有 LED 灯才能确认拍摄状态。现有材料未说明该命令的生效期限、是否可上诉，以及是否涉及其他欧盟市场。

hackernews · jacquesm · 12月24日 11:23 · [社区讨论](https://news.ycombinator.com/item?id=51036098)

**「背景」** Meta 的智能眼镜把摄像头集成在普通眼镜外形中，面向消费者销售，围绕它的核心争议是旁观者能否判断对方是否正在拍摄。荷兰法院此次命令直接针对的是这类可穿戴摄像设备的销售。

**「影响」** 在荷兰，该命令会阻止相关带摄像头智能眼镜的销售，荷兰消费者将无法购买；若 Meta 希望继续在该市场销售，还需要解决旁观者辨认拍摄状态的问题，例如提高 LED 指示灯的可见性。

**「社区讨论」** 有评论者援引荷兰刑法第 139a–b 和 441b 条，认为秘密拍摄陌生人本就违法，因此问题不在于法律是否缺位；也有人反问，商店监控和藏在口袋里的手机摄像头同样常见，为何只限制智能眼镜。另有评论称，诉讼还涉及眼镜厂商 Luxottica，而 Meta 眼镜使用的是 Ray-Ban 品牌。

**标签**: `#smart glasses`, `#privacy`, `#Meta`, `#regulation`, `#Netherlands`

---

<a id="item-tech-news-5"></a>
### [Arm Hackintosh 搭配定制 AMD RDNA3 Metal 驱动](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 7.0/10

Jeff Geerling 记录了一台基于 Arm 非 Apple 硬件的 Hackintosh，并为其中的 AMD RDNA3 GPU 编写了定制 Metal 驱动。由于 Metal 没有向驱动开发者提供公开规范，这项工作技术难度很高；公开信息尚未表明该驱动已完成全面兼容性验证，也未说明其他人能否直接复用。

hackernews · trollied · 12月24日 15:42 · [社区讨论](https://news.ycombinator.com/item?id=51039008)

**「背景」** 在非 Apple 的 Arm 硬件上启动 macOS 并支持第三方 GPU，通常需要在系统兼容层与图形驱动两方面补齐支持。Jeff Geerling 的这套方案依托 Pectin 和 Project Malum 推进 macOS 运行，并引入新的 Windfall Metal 驱动，使 System76 Thelio Astra 上的 AMD RX 6700 XT 能在 macOS 中工作。

**「兼容性影响」** 对想在这类 Arm Hackintosh 上使用 AMD RDNA3 显卡的开发者而言，主要障碍是驱动兼容性：Metal 缺少公开驱动规范，因此定制驱动需要在 macOS 图形栈中逐项验证，仅凭一次成功构建不能推断它能普遍可用。

**「社区讨论」** 评论者 steelbrain 指出 Metal 对 GPU 驱动作者而言非常复杂且没有规范，并建议用其 metal2vulkan 项目中的合规测试套件验证该驱动；另一名长期关注者则认为，M1 芯片和 Intel 支持退场让 Hackintosh 更难维持，成本也可能更高。这些说法属于个人观点或经验，并非已验证结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/">An Arm Hackintosh with a Metal driver for AMD RDNA3 GPUs</a></li>
<li><a href="https://news.lavx.hu/article/126-cores-and-amd-rdna3-metal-driver-push-arm-hackintosh-past-m4-pro">126 cores and AMD RDNA3 Metal driver push Arm Hackintosh past ...</a></li>

</ul>
</details>

**标签**: `#hackintosh`, `#metal`, `#amd-rdna3`, `#gpu-drivers`, `#arm`

---

<a id="item-tech-news-6"></a>
### [腾讯混元开源 Hy4.1 flash，强化办公与电脑操作](https://mp.weixin.qq.com/s?src=11&amp;amp;timestamp=1798096080&amp;amp;ver=7167) ⭐️ 7.0/10

腾讯 Hy 团队于 12 月 24 日发布并开源 Hy4.1 flash，重点提升办公、前端开发和电脑操作能力。该模型采用总参数 2200 亿、每个 token 仅激活 120 亿的 MoE 架构，支持图文输入和 100 万 token 上下文。官方数据显示，其在 OSWorld 2.1 上的任务成功率为 74.9%，较 Hy4 flash 提升 6.8 个百分点，定价与 Hy4 flash 持平；旗舰 Hy4 同步更新，官方称其减少了过度思考、更省 token，价格不变。上述性能与效率数据均来自腾讯方面，尚缺少独立验证。

telegram · zaihuapd · 12月24日 07:34

**「背景」** 混合专家（MoE）架构会把模型参数拆分为多个专家，每个 token 只激活其中一部分，因此可在总参数规模较大时降低单次推理的计算开销。Hy4.1 flash 采用 2200 亿总参数、120 亿激活参数，延续了这种稀疏激活路线，并支持图文输入和 100 万 token 上下文。

**「对开发者的影响」** 对需要电脑操作智能体的团队，Hy4.1 flash 在定价与 Hy4 flash 持平的情况下，官方报告的 OSWorld 2.1 任务成功率提高了 6.8 个百分点，可在不增加调用单价的前提下评估替换旧版。该基准为腾讯自报、尚无独立复现；若采用开源自托管，则需按 220B 总参数规模核算显存与部署成本，12B 激活参数并不代表部署门槛。

**标签**: `#开源大模型`, `#混合专家模型`, `#多模态`, `#电脑操作智能体`, `#腾讯混元`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [路透社：追觅搁置 2027 年赴港 IPO，地方国资承诺 142 亿元后转向京东纾困](https://www.reuters.com/business/retail-consumer/how-chinas-dreame-went-2-billion-state-pledges-bailout-2026-12-24) ⭐️ 8.0/10

路透社援引约 20 名知情人士报道，追觅已搁置原计划 2027 年的香港 IPO（前轮估值约 700 亿元），其关联的 29 只基金中有 23 只获地方政府参投，累计承诺出资 142 亿元。报道称，地方基金审批收紧后，追觅关停卫星、造车和航空业务，员工人数约四个月内减少 1 万人至 1.3 万人，并转向京东寻求纾困。

telegram · zaihuapd · 12月24日 10:17

**「背景」** 追觅的扩张长期依赖地方国资。据腾讯新闻 2026 年 5 月报道，其一只基金的股东为追觅系与绍兴三家国资平台，双方分别持股 55%和 45%，该基金首期注册资本为 30 亿元。2026 年 6 月，地方基金审批收紧后，这条资金渠道随即受阻。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20260512A02Y8M00">追觅科技的2025：地方国资的百亿投入，回报几何？_腾讯新闻</a></li>

</ul>
</details>

**标签**: `#China tech`, `#corporate restructuring`, `#local government funds`, `#layoffs`, `#IPO`

---