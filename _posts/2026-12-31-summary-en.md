---
layout: default
title: "Horizon Summary: 2026-12-31 (EN)"
date: 2026-12-31
lang: en
---

> From 35 items, 13 important content pieces were selected

---

**Technology News**
1. [40C3 Talk Explores Fingerprinting Terminal Emulators](#item-tech-news-1) ⭐️ 8.0/10
2. [Five U.S. Agencies Urge Faster Post-Quantum Migration, NIST Sets 2027 Cutoff](#item-tech-news-2) ⭐️ 8.0/10
3. [Down the USB-C rabbit hole](#item-tech-news-3) ⭐️ 7.0/10
4. [Ladybird browser engine publishes Windows alpha build](#item-tech-news-4) ⭐️ 7.0/10
5. [Cryptography&\#x27;s Main-Character-Syndrome Problem Sparks Threat-Model Debate](#item-tech-news-5) ⭐️ 7.0/10
6. [Qwen releases Qwen-Image-3.5 image generation and editing model](#item-tech-news-6) ⭐️ 7.0/10
7. [Xiaomi Unveils Xiaomi-Robotics-2, Claiming 20-Hour Autonomous Factory Operation](#item-tech-news-7) ⭐️ 7.0/10
8. [SpaceX Allegedly Used Anthropic Models to Train Grok, Access Cut](#item-tech-news-8) ⭐️ 7.0/10
9. [Open-Source UEFI Tool Reportedly Unlocks Disabled Cores on RTX 40 GPUs](#item-tech-news-9) ⭐️ 7.0/10

**Financial News**
1. [Fed minutes signal more rate hikes ahead, with some officials open to 50-basis-point moves](#item-finance-news-1) ⭐️ 9.0/10
2. [China Regulator Sets Ten Rules for Food-Delivery Subsidies](#item-finance-news-2) ⭐️ 8.0/10
3. [中国工信部与市场监管总局赴比亚迪、赛力斯等企业督导优化账期管理](#item-finance-news-3) ⭐️ 7.0/10
4. [Report: Samsung Seeks 30% Mobile DRAM Price Increase From Apple](#item-finance-news-4) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [40C3 Talk Explores Fingerprinting Terminal Emulators](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 8.0/10

A 40C3 conference talk examines how terminal emulators can be identified through their responses to crafted escape sequences, differences in Unicode character-width handling, and timing side channels such as response latency. It highlights the privacy implications of these techniques for terminal users and for software that probes a terminal to detect its capabilities.

hackernews · ryan-c · Dec 30, 13:37 · [Discussion](https://news.ycombinator.com/item?id=51118740)

**「Background」** ANSI escape sequences are an in-band signaling standard used to control cursor location, color, font styling, and other options in terminal emulators. Because those sequences are interpreted inside a live terminal session and can trigger responses, differences in terminal implementations can be observed by the program running in that session, which is the basis for the talk’s fingerprinting techniques.

**「Impact」** Users of terminal software cannot assume that capability detection is privacy-neutral: the same escape-sequence probes used to detect features or Unicode behavior can also reveal which emulator is running.

**「Community Discussion」** Commenters with direct experience reported that Unicode-width measurements and cursor-position-report latency are effective identifiers, while another argued that automatic detection heuristics are unreliable and intrusive and that programs should instead display sample output and ask the user what they see. One commenter said their 9term/Acme setup avoids terminal-emulator fingerprinting by using a plain text area connected to /bin/sh over standard streams.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/ANSI_escape_code">ANSI escape code - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#terminal-emulators`, `#fingerprinting`, `#privacy`, `#security`, `#escape-sequences`

---

<a id="item-tech-news-2"></a>
### [Five U.S. Agencies Urge Faster Post-Quantum Migration, NIST Sets 2027 Cutoff](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) ⭐️ 8.0/10

Five U.S. government agencies, including the NSA, issued a joint statement on Dec. 30 urging accelerated migration to post-quantum cryptography, and NIST updated its guidance the same day. The guidance deprecates elliptic-curve algorithms below 384 bits immediately and prohibits them after Dec. 31, 2027, listing P-256 and Ed25519 among the affected ECC algorithms. It identifies DSA, deprecated Diffie-Hellman groups, and pairing-based cryptography as the most vulnerable and requiring immediate mitigation. RSA and other algorithms are scheduled for deprecation after the end of 2028 and proposed for full prohibition after the end of 2032.

telegram · zaihuapd · Dec 31, 01:54

**「Background」** The December 30 joint statement is framed as a follow-up: NSA had already issued a December 2, 2026 advisory telling owners and operators of National Security Systems to &quot;immediately accelerate the transition to post-quantum cryptography,&quot; with the stated concern being adversaries collecting encrypted data rather than an available quantum computer. On the standards side, NIST&\#x27;s Cryptographic Algorithm Transitions guidance already lists elliptic-curve cryptography on curves smaller than 384 bits — including P-256 and Ed25519 — as deprecated and recommends migrating off them now, a position the new statement extends into a hard prohibition date.

**「Impact」** Security and engineering teams using P-256 or Ed25519 will need to inventory and replace affected dependencies before the Dec. 31, 2027 cutoff, while deployments still relying on DSA, deprecated Diffie-Hellman groups, or pairing-based cryptography are urged to mitigate immediately.

**「Community Discussion」** Commenters questioned whether the 2028 and 2032 timelines are too slow for a fast-moving risk, while others speculated that the aggressive ECC deadlines signal a more concrete announcement in mid-January or a non-quantum break. One commenter noted that the notable change is a push toward fully post-quantum algorithms, not merely larger curves.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/">USG Follow-Up Joint Statement on Post - Quantum Cryptography</a></li>
<li><a href="https://stateofsurveillance.org/news/nsa-post-quantum-cryptography-advisory-harvest-now-decrypt-later-2026/">NSA Post - Quantum Advisory: Adversaries Are Collecting Encrypted...</a></li>
<li><a href="https://csrc.nist.gov/projects/crypto-transitions">Cryptographic Algorithm Transitions | CSRC</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#NIST`, `#cryptography standards`, `#cybersecurity policy`, `#software migration`

---

<a id="item-tech-news-3"></a>
### [Down the USB-C rabbit hole](https://chuck.is/usb-c/) ⭐️ 7.0/10

A new technical explainer, “Down the USB-C rabbit hole,” examines why USB-C cables and devices can fail to interoperate despite using the same connector. It focuses on hidden cable capabilities, USB Power Delivery compliance problems, and silent failure modes that leave users unsure whether the cable, port, or device is at fault.

hackernews · speckx · Dec 30, 17:21 · [Discussion](https://news.ycombinator.com/item?id=51121362)

**「The CC resistor and e-marker rules behind USB-C failures」** USB-C charging depends on the configuration channel: a sink device is expected to present pull-down resistors so a compliant source can detect it and supply power, and the absence of them is why some USB-C devices charge only from the older USB-A-to-USB-C arrangement. Fully featured cables carry an e-marker chip that negotiates power levels, data rates, and accessory modes, and non-compliant designs can fail selectively depending on which charger and cable are paired — the problem Raspberry Pi 4 ran into in 2019 when its USB-C port was found not to work with some e-marked cables.

**「Impact」** Users who find that a USB-C device will not charge from a compliant USB Power Delivery charger should not assume the charger is faulty: commenters reported that such failures can stem from device-side resistor configuration, with a USB-A-to-USB-C cable and USB-A port suggested as a workaround.

**「Community discussion」** Commenters disagreed on whether USB-C has delivered meaningful simplification: one argued that it pushes the complexity of a box of bespoke cables one level deeper and replaces obvious physical incompatibility with silent failures, while another said careful research now makes it possible to standardize on USB-C. Others pointed to diagnostic tools for checking cable capabilities—whatcable on macOS and usbeehive/usbee on Linux—and one asked whether a part-number registry exists for checking compliance.

<details><summary>References</summary>
<ul>
<li><a href="https://plugable.com/blogs/news/understanding-usb-c-charging-issues">Why Some USB - C Cables Won &#x27; t Charge Your Device (and the Fix)</a></li>
<li><a href="https://arstechnica.com/gadgets/2019/07/raspberry-pi-4-uses-incorrect-usb-c-design-wont-work-with-some-chargers/">Raspberry Pi admits to faulty USB - C design on the Pi 4 - Ars Technica</a></li>

</ul>
</details>

**Tags**: `#USB-C`, `#hardware standards`, `#USB Power Delivery`, `#cable diagnostics`, `#interoperability`

---

<a id="item-tech-news-4"></a>
### [Ladybird browser engine publishes Windows alpha build](https://ladybird.org/posts/windows-alpha/) ⭐️ 7.0/10

Ladybird, an independent browser engine written from scratch, has published a Windows alpha build. Windows users and developers can now try the engine, which is being presented as an early alpha rather than a mature release. The announcement has drawn developer interest in Ladybird as an open-source, non-Chromium alternative, though specific Windows compatibility requirements and feature details are not available here.

hackernews · frabjoused · Dec 30, 16:50 · [Discussion](https://news.ycombinator.com/item?id=51120999)

**「Background」** Ladybird is an open-source browser engine built from scratch — including its own rendering, JavaScript, and WebAssembly components \(LibWeb, LibJS, and LibWasm\) — and is backed by a 501\(c\)\(3\) non-profit rather than search deals or other monetization. Its alpha builds had previously been offered for macOS and Linux, with reporting in November 2026 describing those downloads alongside the engine&\#x27;s architectural independence from Blink, Gecko, and WebKit.

**「Developer impact」** Developers seeking a non-Chromium engine to embed now have a Windows build to evaluate, but early community reports—including slower canvas-heavy sites and roughly 50–100 ms extra WebAssembly latency on macOS—suggest performance-sensitive workloads still need benchmarking against Chrome.

**「Community discussion」** Commenters highlighted Ladybird&\#x27;s potential as an embeddable non-Chromium engine, with one developer reporting use as a render backend and another saying uBlock Origin appears usable through a signed Firefox XPI. Others shared early memory measurements ranging from 112 MB on an empty start to roughly 1.5 GB with several heavy sites, noting that memory dropped after tabs were closed, while a macOS tester reported some canvas and WebAssembly workloads running slower than in Chrome.

<details><summary>References</summary>
<ul>
<li><a href="https://ladybird.org/">Ladybird is a truly independent web browser , backed by a non-profit.</a></li>
<li><a href="https://windowsforum.com/news/ladybird-browser-alpha-launches-for-macos-and-linux-windows-support-and-security-caveats.453833/">Ladybird Browser Alpha Launches for macOS and Linux: Windows ...</a></li>

</ul>
</details>

**Tags**: `#browser engines`, `#Ladybird`, `#open source`, `#Windows`, `#web platform`

---

<a id="item-tech-news-5"></a>
### [Cryptography&\#x27;s Main-Character-Syndrome Problem Sparks Threat-Model Debate](https://www.metzdowd.com/pipermail/cryptography/2026-December/039869.html) ⭐️ 7.0/10

A post on the metzdowd.com cryptography mailing list, titled “Cryptography&\#x27;s Main-Character-Syndrome Problem,” critiques what the item calls security&\#x27;s “main-character syndrome” and prompted debate among security practitioners on Hacker News. The discussion concerns adversarial threat models versus practical usability, not a new cryptographic technique or product. No mailing-list text was supplied, so the post&\#x27;s specific claims and examples could not be verified from the available material.

hackernews · upofadown · Dec 30, 21:55 · [Discussion](https://news.ycombinator.com/item?id=51125003)

**「Context」** The item’s “main-character syndrome” critique is conceptual, not a release or incident, so its relevant context is the security-design tradeoff between assuming a determined, capable adversary and preserving everyday usability. The accompanying Hacker News thread sharpens that into a platform-design question: whether users should be able to choose their security posture rather than being given one default for everyone.

**「Community Discussion」** Commenters disputed whether adversarial threat models justify usability costs: one compared the argument to security through obscurity, saying naive security keeps out opportunistic attackers while most protected assets are not valuable enough to attract skilled ones, while another said cryptography is used only when no better option exists and selects for a “last-ditch beats-all-comers” mindset. Others cited security-driven UX harms such as short session-cookie expiries, enforced 2FA, stringent password rules and passkey attestation.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51125003">Cryptography &#x27; s Main - Character - Syndrome Problem | Hacker News</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#security-engineering`, `#usable-security`, `#threat-modeling`

---

<a id="item-tech-news-6"></a>
### [Qwen releases Qwen-Image-3.5 image generation and editing model](https://x.com/Alibaba_Qwen/status/2138184689110405281) ⭐️ 7.0/10

Qwen released Qwen-Image-3.5, an image generation and editing model that supports text-to-image, image-to-image, and multi-turn editing, and can reference up to 10 images at once. According to Qwen&\#x27;s announcement, the model maintains pixel-level consistency across more than 100 editing rounds, natively outputs RGBA transparent images, and renders text in dozens of languages. API pricing is per image: input costs $0.008 at both 1K and 2K, while output costs $0.012 per 1K image and $0.024 per 2K image.

telegram · zaihuapd · Dec 30, 09:56

**「Why multi-turn image editing matters」** Image-editing models take an existing image plus a text instruction, whereas text-to-image models generate from a prompt alone. Multi-turn editing applies successive instructions to the same image, so preserving unchanged pixels across turns is the key constraint for iterative workflows; native RGBA output additionally provides an alpha channel for transparency and compositing.

**「Impact for Developers」** Teams evaluating Qwen-Image-3.5 should model API costs per output resolution: at $0.008 per input image and $0.012 per 1K or $0.024 per 2K output, a 2K generation costs twice its 1K counterpart while 1K and 2K input references are priced the same. Its native RGBA output and up-to-10 reference images can remove separate background-removal steps and multi-image composition workarounds, and the claimed pixel-level consistency across 100-plus edit rounds matters for iterative editing pipelines, though that consistency figure remains a vendor claim rather than a measured result.

<details><summary>References</summary>
<ul>
<li><a href="https://www.qwencloud.com/models/qwen-image-3.5?region=ap-southeast-1">Qwen - Image - 3 . 5 - QwenCloud</a></li>
<li><a href="https://www.alibabacloud.com/help/en/model-studio/qwen-image-3-5">qwen - image - 3 . 5 - Alibaba Cloud Documentation Center</a></li>

</ul>
</details>

**Tags**: `#image generation`, `#multimodal AI`, `#Qwen`, `#model release`, `#API pricing`

---

<a id="item-tech-news-7"></a>
### [Xiaomi Unveils Xiaomi-Robotics-2, Claiming 20-Hour Autonomous Factory Operation](https://t.cj.sina.com.cn/articles/view/5953466493/162dab07d06101j00g) ⭐️ 7.0/10

Xiaomi announced Xiaomi-Robotics-2, an embodied model it describes as China&\#x27;s first &quot;out-of-the-box&quot; model for real-world scenarios. According to Xiaomi, the model achieved 78.1% average task progress and 54.2% success across 48 open-task evaluations; at a Xiaomi EV factory bin-unpacking station, it drove two robots for 20 hours of autonomous operation and folded 3,294 bins. Xiaomi also claims that one-fifth of the fine-tuning data used by the previous generation is enough to match its performance, and says it plans to open-source the model and offer an API. These results are vendor-reported and are not independently verified in the supplied source.

telegram · zaihuapd · Dec 30, 11:40

**「Prior generation and data baseline」** The new model follows Xiaomi-Robotics-1, which Xiaomi&\#x27;s robotics site says was pre-trained on 100,000 hours of embodiment-free UMI trajectories spanning more than 1,700 scenarios, including households, commercial premises, industrial sites, and outdoor spaces. Xiaomi&\#x27;s claim that Robotics-2 reaches the previous generation&\#x27;s performance with one-fifth of the fine-tuning data is therefore a comparison against that Robotics-1 baseline, though the company has not disclosed the absolute data volumes involved.

**「Impact」** Teams interested in evaluating Xiaomi-Robotics-2 will need to wait for the planned open-source release or API; the source gives no availability date, licensing terms, or hardware requirements, so compatibility and deployment costs cannot yet be assessed.

<details><summary>References</summary>
<ul>
<li><a href="http://robotics.xiaomi.com/xiaomi-robotics-1.html">Robotics @ XIAOMI</a></li>

</ul>
</details>

**Tags**: `#embodied AI`, `#robotics`, `#Xiaomi`, `#open source`, `#manufacturing automation`

---

<a id="item-tech-news-8"></a>
### [SpaceX Allegedly Used Anthropic Models to Train Grok, Access Cut](https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html) ⭐️ 7.0/10

According to a Telegram post citing The New York Times and unnamed people familiar with the matter, SpaceX engineers secretly used Anthropic AI models to train the Grok chatbot. After Anthropic executives objected, SpaceX reportedly cut employees&\#x27; access to Anthropic models and paused the Grok training project, which involved hundreds of employees; Tesla engineers&\#x27; access was also cut around the same time. Days later, Tesla and some SpaceX engineers had access restored, but those involved in Grok training were reportedly permanently cut off. The account is secondhand and does not name the Anthropic models involved or provide independent confirmation.

telegram · zaihuapd · Dec 30, 15:59

**「Distillation context」** Coverage of the report describes the alleged approach as apparent distillation—using a rival model’s outputs to help train another system. In this case, ZeroHedge characterizes the New York Times account as SpaceX engineers using Anthropic’s Claude to train Grok.

<details><summary>References</summary>
<ul>
<li><a href="https://www.zerohedge.com/technology/spacex-accused-training-grok-claude-self-policing-report">&#x27;To Be Clear, I Cut Them Off &#x27;: Musk Slams NYT After... | ZeroHedge</a></li>

</ul>
</details>

**Tags**: `#AI industry`, `#model access`, `#AI training`, `#Anthropic`, `#SpaceX`

---

<a id="item-tech-news-9"></a>
### [Open-Source UEFI Tool Reportedly Unlocks Disabled Cores on RTX 40 GPUs](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

An open-source UEFI utility called nv-uefi-unlocker reportedly unlocks soft-disabled compute units on several RTX 40-series GPUs by modifying temporary registers during UEFI boot, without hardware changes or VBIOS flashing. According to community test claims in the secondary report, an RTX 4050 mobile GPU gains 20% more cores, reaching 3072 and a 13% benchmark increase, while an RTX 4080 is said to match an RTX 4080 Super and an RTX 4090 reaches 16896 cores. The result reverts when power is removed, but the tool cannot bypass physical fuses and does not change memory specifications. It requires adjusting Secure Boot settings and is recommended only for hardcore enthusiasts, with the gains resting on community test claims rather than independent verification.

telegram · zaihuapd · Dec 31, 00:00

**「Background」** NVIDIA creates cut-down GPU models by disabling core blocks on otherwise shared silicon; the RTX 4080 and RTX 4080 Super, for example, both use the AD103 chip, but the Super exposes all 80 core blocks while the 4080 exposes only 76. Such fused-off or soft-disabled units are the target of this class of unlocking tools, which aim to re-enable them without a VBIOS flash.

**「Deployment constraints for users」** Using the tool requires adjusting Secure Boot so the UEFI payload can run; the project&\#x27;s FAQ describes firmware-side options such as an Insyde page that lets the user mark a named .efi file as trusted, a route it says was seen on one machine and not reproduced. Because the unlock works by changing temporary registers in the UEFI pre-driver stage and reverts on power loss, it must be reapplied at every boot, and physical fuse limits plus unchanged memory specifications cap what any unlocked core counts can deliver.

<details><summary>References</summary>
<ul>
<li><a href="https://www.tomshardware.com/pc-components/gpus/free-tool-unlocks-disabled-cuda-cores-on-rtx-40-series-gpus-without-a-vbios-flash-rtx-4080-hits-rtx-4080-super-core-count-while-rtx-4050-laptop-gains-20-percent-more-cores">Free tool unlocks disabled CUDA cores on RTX ... | Tom &#x27; s Hardware</a></li>
<li><a href="https://github.com/physicsdolphin/nv-uefi-unlocker/blob/main/docs/faq.en.md">nv - uefi - unlocker /docs/faq.en.md at main...</a></li>
<li><a href="https://github.com/physicsdolphin/nv-uefi-unlocker">GitHub - physicsdolphin/ nv - uefi - unlocker : UEFI pre-driver NVIDIA...</a></li>

</ul>
</details>

**Tags**: `#GPU modding`, `#NVIDIA RTX 40`, `#UEFI firmware`, `#open-source tools`, `#hardware security`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Fed minutes signal more rate hikes ahead, with some officials open to 50-basis-point moves](https://www.cnbc.com/2026/12/30/fed-officials-see-more-rate-hikes-ahead-with-some-open-to-bigger-moves-minutes-show.html) ⭐️ 9.0/10

Minutes of the Federal Reserve&\#x27;s Dec. 8-9 meeting, released Wednesday, showed almost all officials judged further increases in the federal funds rate &quot;would likely be appropriate&quot; under their baseline outlooks, and a couple saw merit in a 50-basis-point move before agreeing to the 25-basis-point hike that lifted the target range to 4%-4.25%. The meeting&\#x27;s projections pointed to at least two more increases in 2027, and policymakers raised their collective estimate of the neutral rate — the level that neither restricts nor boosts growth — to 3.4%, 0.2 percentage point above September&\#x27;s forecast and 0.4 point above a year earlier.

rss · CNBC Finance · Dec 30, 19:43

**「Background」** The December decision lifted the Fed&\#x27;s benchmark overnight rate to a range of 4%-4.25%, and the committee&\#x27;s median projection for the longer-run neutral rate — the level that neither speeds nor slows growth — had already risen to 3.2% in September from 3.0% a year earlier. Inflation has run above the Fed&\#x27;s 2% target for nearly six years.

**「Impact」** Markets are pricing a high probability of another quarter-point increase at the Fed&\#x27;s Jan. 26-27 meeting, which would feed through to higher costs on debt tied to the federal funds rate, such as credit cards and home equity lines, for households and businesses.

<details><summary>References</summary>
<ul>
<li>Fed Minutes: ‘Almost All’ See More Hikes, but They Don’t Say When</li>

</ul>
</details>

**Tags**: `#Federal Reserve`, `#monetary policy`, `#interest rates`, `#inflation`, `#FOMC`

---

<a id="item-finance-news-2"></a>
### [China Regulator Sets Ten Rules for Food-Delivery Subsidies](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 8.0/10

China&\#x27;s State Administration for Market Regulation issued ten rules on December 30 barring food-delivery platforms from forcing merchants or riders to bear subsidy costs. Platforms must also publicly disclose subsidy terms—including amount, type, and start and end dates—at least seven days in advance, and the rules prohibit long-term, large-scale subsidies that exclude or restrict competition.

telegram · zaihuapd · Dec 30, 12:53

**「Background」** The ten rules finalize a draft that the State Administration for Market Regulation released for public comment earlier in 2026, with the regulator saying the practice of platforms &quot;competing on subsidies, prices and traffic control&quot; needed to be curbed. They follow a 2025 price war in food delivery, opened when JD.com began recruiting restaurants with commission-free terms in February 2025 and escalated by Meituan and rival platforms, which pledged in August 2025 to resist disorderly competition.

**「Impact」** The rules directly constrain food-delivery platforms&\#x27; promotional spending and give merchants and riders an explicit basis to refuse taking part in or funding subsidy campaigns.

<details><summary>References</summary>
<ul>
<li><a href="https://cbgc.scol.com.cn/news/7681452">市 场 监 管 总 局 就《 外 卖 平 台 补 贴 行 为 规 范 十 条 》公开征求意见|川观新闻</a></li>
<li><a href="https://news.qq.com/rain/a/20260617A078WE00">市 场 监 管 总 局 就《 外 卖 平 台 补 贴 行 为 规 范 十 条 》公开征求意见_腾讯新闻</a></li>
<li><a href="https://news.youth.cn/sh/202505/t20250514_15998736.htm">news.youth.cn/sh/202505/t20250514_15998736.htm</a></li>
<li><a href="https://www.21jingji.com/article/20250801/herald/4eb4817d594195ea878dea5934820efa.html">21jingji.com/article/20250801/herald/4eb4817d594195ea878dea...</a></li>

</ul>
</details>

**Tags**: `#Regulation`, `#Food Delivery`, `#Platform Economy`, `#Competition Policy`, `#China`

---

<a id="item-finance-news-3"></a>
### [中国工信部与市场监管总局赴比亚迪、赛力斯等企业督导优化账期管理](https://www.cls.cn/detail/2577259) ⭐️ 7.0/10

中国工业和信息化部会同市场监管总局近期组织第三方机构专家，赴比亚迪、赛力斯、上汽集团、欣旺达、中创新航等企业现场开展优化账期管理督导调研，检查其货款支付方式、管理机制和实际付款周期，督促落实《保障中小企业款项支付条例》并及时支付供应商账款。工信部表示，下一步将建立监督检查机制，按“企业报送、专班核查、专家评议、公开发布”的思路常态化开展汽车和动力电池企业账款支付情况调研评估；报道未披露具体账期数据或处罚措施。

telegram · zaihuapd · Dec 30, 10:01

**「Background」** A revised regulation on payments to small and medium-sized enterprises took effect on June 1, 2025, requiring large companies in principle to pay smaller suppliers within 60 days of delivery, and several major Chinese automakers announced in June 2025 that they would shorten their payment terms to 60 days.

**「Who is affected」** Small and mid-sized suppliers to automakers and battery makers are the main group affected: with payment practices now subject to regular review and public disclosure, they gain an official benchmark to cite when pressing for payment, following pledges by major Chinese automakers in June 2025 to settle supplier bills within 60 days.

<details><summary>References</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20250611A04LGS00">供应商苦“ 账 期 ”久矣！ 广 汽 /比亚迪/吉利等集体宣布缩短至 60 ...</a></li>
<li><a href="https://www2.rismon.com.cn/report261126/">中 国《 中 小 企 业 款 项 支 付 保 障 条 例 》 修 订 与 信 用管理要点 - 利墨上海</a></li>
<li>对供应商账期不超过60天，这些车企带头了</li>
<li>多家汽车企业宣布将供应商支付账期统一至60天内-新华网</li>
<li>多家车企承诺：对供应商账期不超60天！_中国江苏网</li>

</ul>
</details>

**Tags**: `#China regulation`, `#auto industry`, `#battery supply chain`, `#payment terms`, `#SME suppliers`

---

<a id="item-finance-news-4"></a>
### [Report: Samsung Seeks 30% Mobile DRAM Price Increase From Apple](https://en.sedaily.com/article/20132686) ⭐️ 7.0/10

The Seoul Economic Daily reported that first-quarter 2027 mobile DRAM contract prices could rise by as much as 21% from the prior quarter, with LPDDR4X 4GB up 21% and LPDDR5X 12GB up 13%, as capacity shifts toward HBM and server DDR5. The report said Samsung sought an approximately 30% increase from Apple, which Apple is said to have accepted, while commodity NAND prices showed signs of oversupply.

telegram · zaihuapd · Dec 31, 00:47

**「Background」** Memory makers have been steering advanced production capacity toward HBM — high-bandwidth memory used in AI chips — and server DDR5, tightening mobile DRAM supply; TrendForce&\#x27;s May pricing survey had already shown LPDDR5X contract prices up 78–83% quarter-on-quarter in Q2 2026.

**「Impact」** If the reported increases hold, device makers buying mobile DRAM would face higher component costs, while buyers of commodity NAND flash would see some relief as those prices decline.

<details><summary>References</summary>
<ul>
<li><a href="https://explainx.ai/blog/mobile-dram-price-surge-ai-smartphone-shortage-2026">Mobile DRAM prices surge 83% in Q2 2026 as AI data | explainx.ai Blog</a></li>
<li><a href="https://shattered.io/ram-prices-climb-nand-flash-falls-20-percent-memory-market-split/">RAM Prices Still Climb as NAND Falls 20%</a></li>

</ul>
</details>

**Tags**: `#DRAM pricing`, `#memory chips`, `#Samsung`, `#Apple`, `#semiconductor supply chain`

---