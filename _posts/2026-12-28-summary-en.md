---
layout: default
title: "Horizon Summary: 2026-12-28 (EN)"
date: 2026-12-28
lang: en
---

> From 29 items, 6 important content pieces were selected

---

**Technology News**
1. [SK Hynix Starts Early HBM4E Mass Production With 8-Layer 32 GB](#item-tech-news-1) ⭐️ 8.0/10
2. [Trump won&\#x27;t sign &\#x27;2026 Export Control Modernization Act&\#x27; but lets it take effect](#item-tech-news-2) ⭐️ 8.0/10
3. [Asahi Linux&\#x27;s 7.4 report details Apple Silicon trackpad and audio work](#item-tech-news-3) ⭐️ 7.0/10
4. [Nvidia&\#x27;s AI chips estimated to use 6–9% of global EUV capacity](#item-tech-news-4) ⭐️ 7.0/10
5. [OpenAI claims AI proved stronger form of BSD conjecture](#item-tech-news-5) ⭐️ 7.0/10

**Financial News**
1. [China&\#x27;s Industrial Profits Rise 14.8% in First 11 Months as Electronics Profits Double](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [SK Hynix Starts Early HBM4E Mass Production With 8-Layer 32 GB](https://www.bloomberg.com/news/articles/2026-12-27/sk-hynix-starts-mass-output-of-hbm4e-early-amid-samsung-rivalry) ⭐️ 8.0/10

SK Hynix said on December 27 that it has completed development of HBM4E, its next-generation AI DRAM, and started mass production ahead of its original schedule, with an 8-layer 32 GB version going first. That stack combines eight vertically stacked 32 Gb DRAM dies built on a sixth-generation 10nm-class process with a 12nm base die and Advanced MR-MUF packaging. SK Hynix claims per-pin speeds above 16 Gbps and more than 20% better energy efficiency than HBM4 — figures the company has not backed with independent measurements. A 12-layer 48 GB version has been sampling since June, but no volume timing for that configuration was disclosed; Bloomberg framed the early launch as part of intensifying competition with Samsung Electronics.

telegram · zaihuapd · Dec 27, 06:06

**「Background」** HBM4E is the successor to HBM4, the high-bandwidth DRAM used alongside AI accelerators, and is built by vertically stacking DRAM dies. SK Hynix had already begun sampling a 12-layer 48 GB HBM4E version in June, ahead of the 8-layer 32 GB version now entering mass production.

**「Impact」** Because the first volume HBM4E product is the 8-layer 32 GB stack, accelerator and system designers who need the higher-capacity 12-layer 48 GB version, which has been sampling since June, face an undisclosed wait for volume availability. The stated &gt;16 Gbps per-pin speed and &gt;20% efficiency gain are vendor claims that customers would need to confirm during their own qualification of the part.

**Tags**: `#HBM4E`, `#SK Hynix`, `#AI memory`, `#semiconductors`, `#DRAM`

---

<a id="item-tech-news-2"></a>
### [Trump won&\#x27;t sign &\#x27;2026 Export Control Modernization Act&\#x27; but lets it take effect](https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d) ⭐️ 8.0/10

President Trump said he would not sign the 2026 Export Control Modernization Act, calling it &quot;unnecessary&quot; and harmful to U.S.-China relations, but he also declined to veto it, so the bill becomes law automatically on January 1. \(The report&\#x27;s headline says January 1 while its text specifies January 1, 2027.\) The reported law would move restrictions on advanced AI chips from Commerce Department rules into statute, encoding performance thresholds such as total processing performance and DRAM bandwidth and banning exports of Nvidia Blackwell-class chips to China, which would require an act of Congress to loosen. It also reportedly adds chip location-verification requirements, directs a final rule within 60 days to license remote cloud access to controlled U.S. AI chips, ends blanket foundry licenses, caps cumulative China and Macau shipments at 50% of U.S. deliveries, extends licensing to maintenance of critical equipment such as ASML lithography machines, requires allies to align within 150 days \(extendable by 90\), targets unauthorized AI model distillation, and raises maximum civil penalties from $300,000 to $1.2 million or four times the transaction value. The item comes via a Telegram aggregator summarizing an AP report, so the specific provisions should be treated as reported rather than independently verified.

telegram · zaihuapd · Dec 28, 01:01

**「Background」** Until now, U.S. restrictions on advanced AI chip exports to China have largely rested on Commerce Department administrative rules, which the executive branch could loosen without new legislation. The Export Controls Modernization Act instead writes specific performance thresholds such as total processing performance and DRAM bandwidth into federal statute, so any relaxation would require Congress to amend the law.

**「Impact」** ASML and other equipment makers face licensing requirements to service already-sold tools, while Samsung and SK hynix must operate their China fabs under an annual permit process for specified equipment despite the law&\#x27;s exemption for existing non-Chinese-owned fabs. Those conditions take effect with the law on January 1, 2027, so affected operators should plan procurement and maintenance around license approvals rather than assume the exemption removes U.S. control.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/27/trump-chip-export-control-bill.html">Trump to let export-control bill become law without his signature</a></li>
<li><a href="https://www.koreatimes.co.kr/business/tech-science/20261222/samsung-sk-hynix-face-tougher-fight-to-sustain-china-operations">Samsung, SK hynix face tougher fight to sustain China ...</a></li>
<li><a href="https://www.cnbc.com/2026/12/23/asml-ai-chip-export-bill-china.html">ASML caught in crossfire of AI chip export bill, vows to push ...</a></li>

</ul>
</details>

**Tags**: `#export controls`, `#AI chips`, `#semiconductors`, `#U.S. policy`, `#Nvidia`

---

<a id="item-tech-news-3"></a>
### [Asahi Linux&\#x27;s 7.4 report details Apple Silicon trackpad and audio work](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 7.0/10

Asahi Linux&\#x27;s 7.4 progress report documents ongoing reverse-engineering work aimed at improving Linux support on Apple Silicon Macs. The update covers technical work on trackpad haptics and audio sample-rate handling, and is presented as an incremental progress report rather than a major functional milestone.

hackernews · hjun1052 · Dec 27, 10:13 · [Discussion](https://news.ycombinator.com/item?id=51072336)

**「Background」** Asahi Linux develops the kernel and driver work needed to run Linux on Apple Silicon Macs, where components such as the trackpad, Taptic Engine, and audio hardware lack public documentation and have to be reverse-engineered. The 7.4 report lands after a period in which palm rejection was broken because firmware defaults did not report palm contacts to libinput, the library that converts touchpad input into pointer movement and clicks, and while the project has been building a Taptic Engine driver as a step toward Force Touch support \(tool-1-3, tool-1-2\).

**「Impact」** A practical compatibility gap remains for some users: one commenter says they are holding off installing Asahi Linux until Touch ID is supported, making biometric login a deciding factor for adoption.

**「Community Discussion」** Commenters praised the report&\#x27;s technical depth, with one calling its Taptic Engine trackpad breakdown the furthest they had seen and another highlighting the sample-rate reverse engineering. A separate commenter questioned how Asahi compares with other Linux-on-ARM-Mac projects, while another said they prefer it for NixOS on an M1 Pro but are waiting for Touch ID support.

<details><summary>References</summary>
<ul>
<li><a href="https://shattered.io/asahi-linux-7-4-palm-rejection-kvm-apple-m3-trackpad-dec-27/">Asahi Linux 7.4 Fixes Palm Rejection, Adds M3 KVM</a></li>
<li><a href="https://linuxvox.com/news/asahi-linux-palm-rejection-fix/">Asahi Linux Palm Rejection Fix: Update Your MacBook</a></li>

</ul>
</details>

**Tags**: `#Linux`, `#Apple Silicon`, `#reverse engineering`, `#hardware`, `#open source`

---

<a id="item-tech-news-4"></a>
### [Nvidia&\#x27;s AI chips estimated to use 6–9% of global EUV capacity](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 7.0/10

Epoch AI estimates that Nvidia&\#x27;s AI chips now account for 6–9% of global extreme-ultraviolet \(EUV\) lithography capacity, up from 1% in 2023. The figure is an analytical estimate rather than a measured production disclosure, and it covers Nvidia&\#x27;s AI chips specifically rather than all AI hardware.

hackernews · acossta · Dec 27, 13:29 · [Discussion](https://news.ycombinator.com/item?id=51073598)

**「Why EUV capacity is the bottleneck」** EUV lithography is the extreme-ultraviolet patterning step needed to print the finest features on leading-edge logic and memory dies, and ASML is the only supplier of EUV scanners, so the world&\#x27;s installed EUV capacity sets a hard ceiling on how much leading-edge silicon can be produced in a given period. Tracking what fraction of that capacity goes to a particular product family therefore indicates how much of the industry&\#x27;s most constrained manufacturing resource is being allocated to it.

**「Impact」** For chipmakers and AI infrastructure planners, the estimate makes Nvidia&\#x27;s accelerator output a material user of scarce EUV capacity, so planned growth in AI-chip production would require more lithography capacity or higher EUV productivity.

**「Community Discussion」** Commenters focused on supply-chain concentration: one called it a vulnerable spot that a single Dutch company supplies the equipment, while another claimed that 50% of EUV capacity is used for HBM and argued that the concentration is worrying for startups dependent on commodity hardware. A third commenter asked what accounts for the remaining capacity.

**Tags**: `#AI hardware`, `#semiconductors`, `#EUV lithography`, `#supply chain`, `#Nvidia`

---

<a id="item-tech-news-5"></a>
### [OpenAI claims AI proved stronger form of BSD conjecture](https://the-decoder.com/openai-says-its-ai-has-now-solved-the-stronger-version-of-a-millennium-prize-problem/) ⭐️ 7.0/10

OpenAI says its internal AI has proved a stronger form of the Birch and Swinnerton-Dyer conjecture, one of the seven Millennium Prize problems, and posted the proof on GitHub six days after claiming a weaker-form proof on December 19. The model also proposed two new mathematical theories, one of which spans four companion papers. Both proofs still require independent review and verification.

telegram · zaihuapd · Dec 27, 13:53

**「Background」** The Birch and Swinnerton-Dyer conjecture is one of the seven Millennium Prize Problems and concerns elliptic curves and abelian varieties; its stronger form asserts both an equality involving the curve&\#x27;s rank and a precise formula for the leading coefficient. According to the source report, OpenAI&\#x27;s claim comes six days after it posted a proof of a weaker form on 19 December.

<details><summary>References</summary>
<ul>
<li><a href="https://cryptobriefing.com/openai-ai-birch-swinnerton-dyer-stronger-proof/">OpenAI says its AI proved the stronger Birch and Swinnerton-Dyer...</a></li>

</ul>
</details>

**Tags**: `#AI for mathematics`, `#BSD conjecture`, `#OpenAI`, `#proof verification`, `#research claims`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China&\#x27;s Industrial Profits Rise 14.8% in First 11 Months as Electronics Profits Double](https://www.peopleapp.com/column/30053859878-500007847075) ⭐️ 7.0/10

China&\#x27;s National Bureau of Statistics reported that industrial enterprise profits rose 14.8% year-on-year in the first 11 months of 2026 to 7.45 trillion yuan, with profits at electronics equipment makers up 103.1%; the bureau linked the growth to continued demand for AI-related equipment. In November alone, industrial profits were 4.9% higher than a year earlier.

telegram · zaihuapd · Dec 27, 04:27

**「背景」** 国家统计局工业司首席统计师于卫宁在解读中表示，电子行业利润同比增长1.0倍（即翻倍），拉动全部规模以上工业企业利润增长10.0个百分点，并提到算力芯片、智能终端、自动化制造及基础材料等环节的需求持续释放。

<details><summary>References</summary>
<ul>
<li><a href="https://www.stats.gov.cn/sj/sjjd/202612/t20261227_1966159.html">国家统计局工业司首席统计师于卫宁解读2026年1—11月份工业企业利润数...</a></li>

</ul>
</details>

**Tags**: `#China economy`, `#industrial profits`, `#macroeconomic data`, `#electronics and AI hardware`, `#National Bureau of Statistics`

---