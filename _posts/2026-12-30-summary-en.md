---
layout: default
title: "Horizon Summary: 2026-12-30 (EN)"
date: 2026-12-30
lang: en
---

> From 36 items, 8 important content pieces were selected

---

**Technology News**
1. [ConfusedTCP: Reported remote Linux kernel memory corruption on default configurations](#item-tech-news-1) ⭐️ 9.0/10
2. [Reported 26-year-old glibc flaw enables passwordless root access](#item-tech-news-2) ⭐️ 8.0/10
3. [Google discloses theft of Gemini model code from testing environment](#item-tech-news-3) ⭐️ 8.0/10
4. [Telegram open-sources TinyASR speech recognition for 75 languages](#item-tech-news-4) ⭐️ 7.0/10
5. [Nvidia Customers Weigh Google, AMD Alternatives as TPU Output Nears Parity](#item-tech-news-5) ⭐️ 7.0/10
6. [ByteDance releases SeedWorld world model, claims top scores on five public benchmarks](#item-tech-news-6) ⭐️ 7.0/10

**Technology Blog**
1. [Cloud TPU backend brings image and video generation to vLLM-Omni](#item-tech-blog-1) ⭐️ 4.0/10

**Financial News**
1. [China sets 2030 target for modern urban infrastructure](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [ConfusedTCP: Reported remote Linux kernel memory corruption on default configurations](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 9.0/10

A newly reported flaw called ConfusedTCP is described as enabling remote Linux kernel memory corruption under default networking configurations, according to an oss-security mailing-list post. The report is drawing security-community attention, but the supplied material contains no primary writeup text, so the affected versions, trigger conditions, and patch status cannot be verified here.

hackernews · agusnicco · Dec 29, 20:17 · [Discussion](https://news.ycombinator.com/item?id=51109304)

**「Origins in Linux 3.6」** The flaw reported as CVE-2026-157840, nicknamed ConfusedTCP, is not a regression from a recent kernel release: the oss-security advisory states that remote kernel memory corruption became possible in Linux 3.6 \(2012-09-30\), so the affected networking path has been present for more than a decade. The mechanism the advisory describes is the kernel following a pointer to a per-CPU statistics counter and incrementing it, which is what turns a remote packet into kernel memory corruption and, potentially, a panic or remote code execution.

**「Mitigation gap」** Administrators of dual-stack servers on affected kernels face a practical gap: as of December 29, the 6.12, 6.6, and 6.1 long-term branches had no fix, leaving a firewall rule as the available mitigation. A commenter also noted that the mitigation command was mangled in the mailing-list archive and provided a corrected iptables rule, so operators should verify the rule text before applying it.

**「Community discussion」** Commenters questioned why the report appeared after a Linux kernel patch and debated its scope, with one noting that the writeup says version 7.4 is not affected. Another commenter warned that the mailing-list archive had mangled the suggested iptables mitigation and supplied a corrected rule: \`sudo iptables -I INPUT \! -i lo -p icmp --icmp-type destination-unreachable -m u32 --u32 &quot;0&gt;&gt;22&amp;0x3C@20=0x7f000006&quot; -j DROP\`.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss-security - CVE -2026-157840 &quot; ConfusedTCP &quot;: Linux remote ...</a></li>
<li><a href="https://growthengineer.ai/news/linux-confusedtcp-kernel-bug-allows-remote-memory-corruption-on-default-configs">Linux ConfusedTCP bug lets remote attackers crash default servers</a></li>

</ul>
</details>

**Tags**: `#Linux kernel security`, `#remote memory corruption`, `#TCP/IP networking`, `#vulnerability disclosure`, `#iptables mitigation`

---

<a id="item-tech-news-2"></a>
### [Reported 26-year-old glibc flaw enables passwordless root access](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

A newly published report describes a 26-year-old glibc local privilege-escalation flaw that it says can give attackers root access without a password. The analysis focuses on unsafe string and charset handling, but the supplied material does not identify affected versions, a fix, or a public exploit.

hackernews · MrFinch · Dec 29, 20:01 · [Discussion](https://news.ycombinator.com/item?id=51109070)

**「How glibc handles the environment for setuid programs」** Setuid programs such as \`su\` inherit the caller&\#x27;s environment, so glibc is supposed to sanitize it before running with elevated privileges — historically by blacklisting privileged variable names. The reported flaw, tracked as CVE-2026-136270, is that \`OUTPUT\_CHARSET\` was not on that list: its value reaches glibc&\#x27;s charset handling, which accepts programmable substitution rules and ignores unknown options, giving attackers a place to smuggle bytes \(commenters also point to UTF-7 encoding NUL as \`+AA\` to skew \`strlen\` computations\). Search results from early December 2026 describe the flaw as affecting standard set-user-ID binaries, with fixes available for Ubuntu and Debian.

**「Who is affected」** Systems running affected glibc versions, reported as 2.2 through 2.44, could allow a local attacker to exploit a crafted OUTPUT\_CHARSET value in privileged AT\_SECURE programs. Administrators should apply distribution updates as they become available, because the reported fix is only partial.

**「Community discussion」** BoppreH argues the issue stems from unnecessary string operations, pointing to a privileged environment-variable blacklist that missed OUTPUT\_CHARSET and charset/UTF-7 handling that can alter length calculations. tux1968 notes that the article did not include the referenced exploit.py, so readers could not test whether the flaw works.

<details><summary>References</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26-Year-Old glibc Flaw Could Let Local Attackers Escalate ...</a></li>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://access.redhat.com/security/cve/cve-2026-136270">CVE-2026-136270 - Red Hat Customer Portal</a></li>
<li><a href="https://uavps.net/blog/26-year-old-glibc-flaw-allows-privilege-escalation">26-Year-Old glibc Flaw Allows Privilege Escalation</a></li>
<li><a href="https://www.uptycs.com/resources/threat-bulletins/20261210/cve-2026-136270-glibc-privilege-escalation-via-unsanitized-output-charset-variable">CVE-2026-136270: glibc Privilege Escalation via Unsanitized...</a></li>

</ul>
</details>

**Tags**: `#security`, `#glibc`, `#linux`, `#privilege-escalation`, `#open-source`

---

<a id="item-tech-news-3"></a>
### [Google discloses theft of Gemini model code from testing environment](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

Google disclosed that attackers used an employee-credential-related weakness to access an isolated cloud testing environment on Dec. 24–25 and obtain code copies for Gemini 4 Hydrogen and Gemini 4 Carbon, two widely available models. Google says it has blocked access, sees no indication of model tampering or insider involvement, and reports no unauthorized access to customer, user, or training data or to unreleased next-generation models. The company is cooperating with law enforcement and says theft and distillation attempts targeting AI model code are increasing.

hackernews · acossta · Dec 29, 14:16 · [Discussion](https://news.ycombinator.com/item?id=51104011)

**「Background」** Google&\#x27;s disclosure describes the breach as occurring in a separate cloud testing environment that hosts Gemini models, rather than in the production systems serving them, with an attacker exploiting a vulnerability involving an employee credential to obtain copies of code for two already widely released models, Gemini 4 Hydrogen and Gemini 4 Carbon, on December 24–25, 2026. Google says it found no signs of model tampering, insider involvement, or unauthorized access to customer, user, or training data, and that unreleased next-generation models were not touched. The company adds that it is seeing continuing growth in attempts to steal or distill AI model code.

**「Impact」** Google&\#x27;s disclosure places the confirmed loss in proprietary model code rather than customer or training data, and says unreleased models were untouched. It does not describe any service interruption or customer remediation; the stated response is to block access and cooperate with law enforcement.

**「Community Discussion」** Commenters found the disclosure hard to parse, focusing on Google&\#x27;s wording about “copies of code” from two available models versus its statement that no other models were accessed; one speculated that the stolen material was an inference engine rather than model weights. Others questioned why Google publicized an incident with no reported user-data impact and debated open-weight labs&\#x27; access to frontier models, with one commenter arguing that models trained on internet data should be free.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>
<li><a href="https://9to5google.com/2026/12/29/google-intrusion-gemini-copied/">Google suffers ‘cyber intrusion’: Gemini Carbon code stolen</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/29/google-says-hackers-stole-code-linked-to-gemini-ai-models-over-christmas">Cyber-attackers steal code linked to Google ’s Gemini AI models</a></li>

</ul>
</details>

**Tags**: `#AI security`, `#Google`, `#data exfiltration`, `#model IP`, `#incident response`

---

<a id="item-tech-news-4"></a>
### [Telegram open-sources TinyASR speech recognition for 75 languages](https://github.com/dkaraush/tinyasr) ⭐️ 7.0/10

Telegram has published TinyASR, an open-source speech recognition library on GitHub and Hugging Face. It includes INT4-quantized Zipformer models covering 75 languages, with each model about 30–38 MiB. According to Telegram founder Pavel Durov, the models run on phones, computers, and in browsers via WebAssembly and can be used free of charge in other projects. Durov&\#x27;s claim that TinyASR ranks first across all categories on Hugging Face was not independently verified in the supplied material.

telegram · zaihuapd · Dec 29, 16:11

**「Quantization behind TinyASR&\#x27;s small footprint」** TinyASR is built on a Zipformer speech-recognition architecture and ships as INT4-quantized models, meaning weights are stored at 4-bit precision rather than the 16- or 32-bit precision used by full-precision models. This compression is what keeps each model in the roughly 30–38 MiB range while targeting mobile, desktop, and browser \(WebAssembly\) execution.

**「Impact」** Developers can use the 30–38 MiB quantized models to add multilingual speech recognition to mobile, desktop, and WebAssembly applications without relying on a server-side transcription service, though the reported ranking claim still requires independent verification.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/dkaraush/tinyasr">GitHub - dkaraush/tinyasr: Lightweight speech recognition ...</a></li>

</ul>
</details>

**Tags**: `#语音识别`, `#端侧机器学习`, `#多语言模型`, `#模型量化`, `#开源`

---

<a id="item-tech-news-5"></a>
### [Nvidia Customers Weigh Google, AMD Alternatives as TPU Output Nears Parity](https://www.reuters.com/world/nvidias-grip-ai-market-loosens-huangs-troubles-persist-2026-12-29/) ⭐️ 7.0/10

Reuters reported on Dec. 29, citing people familiar with the matter, that Nvidia customers are increasingly willing to discuss switching to Google and AMD AI chips, with Google projected to match Nvidia&\#x27;s chip output in 2027. Meta has agreed to lease most of the 2027 TPU capacity from a Google-Blackstone joint venture; the report did not specify whether the output comparison is based on unit volumes or compute. Nvidia says its chips remain in short supply and expects 75% revenue growth next fiscal year, suggesting limited near-term financial impact, while Microsoft&\#x27;s commercial business CEO said the company does not want to depend on any single supplier and will continue developing in-house chips. The report also said Jensen Huang resigned last month and returned, and that Nvidia still faces scrutiny from U.S. lawmakers.

telegram · zaihuapd · Dec 30, 02:09

**「Background」** Reuters reported in November 2025 that Meta was in talks to spend billions of dollars on Google TPUs for data centers beginning in 2027, an earlier sign that large AI buyers were exploring alternatives to Nvidia. That option matters technically because Nvidia&\#x27;s proprietary CUDA platform has historically made it difficult to run workloads on rival accelerators, though TrendForce&\#x27;s report on the Reuters story notes that AI-assisted software development is making it easier for customers to reduce their reliance on CUDA.

**「Impact」** For AI infrastructure planners, the practical change is procurement leverage rather than immediate supply relief: Nvidia says its chips remain in short supply, while Meta has already agreed to lease most of the Google-Blackstone joint venture&\#x27;s 2027 TPU capacity. Organizations planning large 2027 deployments should therefore evaluate and reserve TPU or AMD allocations early instead of assuming Nvidia supply will loosen.

<details><summary>References</summary>
<ul>
<li><a href="https://www.trendforce.com/news/2026/12/30/news-google-closes-in-on-nvidia-with-2027-tpu-production-reportedly-to-match-the-chip-giants-ai-gpu-volumes/">[News] Google Closes In on NVIDIA, with 2027 TPU Production ...</a></li>
<li><a href="https://www.reuters.com/business/meta-talks-spend-billions-googles-chips-information-reports-2025-11-25/">Meta in talks to spend billions on Google&#x27;s chips, The ...</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#Google TPU`, `#AI chips`, `#semiconductor supply chain`, `#AMD`

---

<a id="item-tech-news-6"></a>
### [ByteDance releases SeedWorld world model, claims top scores on five public benchmarks](https://mp.weixin.qq.com/s/VaHAb42hmulKEKkz_8ZdrQ) ⭐️ 7.0/10

ByteDance&\#x27;s Seed team released SeedWorld on December 29, an interactive world model that generates real-time virtual environments from prompts or images. The team claims the 1.0 Preview version surpasses previous best results on five public benchmarks, citing a physics prediction score of 61.00 against a second-place 55.10. Users can separately control camera viewpoint, object motion, and events via keyboard, mouse, or text, drag objects onto specified trajectories, and get synchronized audio; the team also claims it can train robots and improve real-robot task success rates. Access is limited to invited enterprises, with other users able to join a waitlist—and the benchmark figures and robotics claims remain vendor-reported and independently unverified.

telegram · zaihuapd · Dec 30, 03:04

**「Earlier unveiling」** SeedWorld was first shown on December 16 at ByteDance&\#x27;s Volcano Engine FORCE conference as a real-time interactive world model, before the December 29 Seed-World 1.0 Preview covered by the source item. AICrier also reported that the model is planned for ByteDance&\#x27;s Dreamina creative suite, while the source item describes only invite-only enterprise access and a waitlist.

**「Impact」** Robotics teams outside ByteDance cannot yet evaluate SeedWorld directly: the 1.0 Preview is limited to invited enterprises, with other users placed on a waitlist. Organizations considering it for robot training should also treat the five benchmark-leading scores and the claimed real-robot success gains as vendor-reported until independent results or usage details are available.

<details><summary>References</summary>
<ul>
<li><a href="https://aicrier.com/post/m62tw0fwsezvzet2jnsb">Dreamina to add ByteDance SeedWorld model — AICrier</a></li>

</ul>
</details>

**Tags**: `#world models`, `#AI research`, `#ByteDance`, `#benchmarks`, `#robotics`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Cloud TPU backend brings image and video generation to vLLM-Omni](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 4.0/10

rss · vLLM Blog · Dec 30, 00:00

**「Background」** vLLM-Omni extends vLLM to omni-modality serving across text, image, video, and audio, but its diffusion pipelines needed a Cloud TPU path that preserved model coverage. The authors present this plugin as the first step toward that goal, building on the earlier vllm-torchtpu work.

**「Solution」** Released as vllm-omni-torchtpu 0.34.0, the out-of-tree platform plugin sits atop vllm-torchtpu-core and lets vLLM-Omni&\#x27;s diffusion engine, workers, schedulers, and OpenAI-compatible server run unmodified on TPU v7x \(Ironwood\). The initial release covers FLUX, Qwen-Image, Wan, and LTX-2 for image and video generation, with a model table distinguishing PR-CI and nightly validation; outputs are checked against diffusers references. TPU-specific work includes default Pallas flash attention with a PyTorch SDPA fallback and a fused QK-norm and RoPE kernel for Wan. Models run eagerly by default, with torch.compile opt-in for FLUX, Qwen-Image, and Wan and planned for LTX-2. Serving can scale to eight v7x devices on one host using tensor, CFG, Ulysses sequence, and ring-attention parallelism, though multi-host serving is not yet supported. The post also notes that TPU recompiles at each new resolution, frame count, or step count, recommending a warm-up request before latency measurement; it reports no benchmark results or quantitative speedups.

**「Takeaway」** The release establishes a working TPU execution path for vLLM-Omni&\#x27;s diffusion stack and a validation baseline, while leaving performance evidence, multi-host scaling, and broader model and feature coverage for subsequent work.

**Tags**: `#vLLM`, `#Cloud TPU`, `#diffusion models`, `#inference serving`, `#Pallas kernels`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China sets 2030 target for modern urban infrastructure](https://www.bjnews.com.cn/detail/1798547765129904.html) ⭐️ 7.0/10

China’s housing ministry and five other government departments issued the 15th Five-Year Plan for urban infrastructure, targeting a basically complete modern urban infrastructure system by 2030, including building or renovating 770,000 kilometers of underground pipe networks.

telegram · zaihuapd · Dec 29, 15:00

**「背景」** 该规划属于中国五年规划体系的一部分，由中央部委设定全国性目标、地方随后落实；2024年起，财政部会同住房城乡建设部已连续三年支持北京、上海、沈阳等50个重点城市实施城市更新行动。

<details><summary>References</summary>
<ul>
<li><a href="https://news.hbtv.com.cn/p/4609863.html">news.hbtv.com.cn/p/4609863.html</a></li>

</ul>
</details>

**Tags**: `#China policy`, `#urban infrastructure`, `#15th Five-Year Plan`, `#construction`, `#utilities`

---