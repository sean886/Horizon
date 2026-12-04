---
layout: default
title: "Horizon Summary: 2026-12-04 (EN)"
date: 2026-12-04
lang: en
---

> From 48 items, 17 important content pieces were selected

---

**Technology News**
1. [Cloudflare targets fully post-quantum infrastructure by 2027](#item-tech-news-1) ⭐️ 8.0/10
2. [Tailscale v1.106 adds post-quantum key exchange](#item-tech-news-2) ⭐️ 8.0/10
3. [Sebastian Raschka&\#x27;s analysis of the open-weight vs. closed model gap](#item-tech-news-3) ⭐️ 8.0/10
4. [Qwen4-35B-A3B Open Weights Released Under Apache 2.0](#item-tech-news-4) ⭐️ 8.0/10
5. [Chrome plans to stop trusting ECDSA P-256 CA keys in 2027](#item-tech-news-5) ⭐️ 8.0/10
6. [SemiAnalysis reports Trainium3 performance-per-dollar edge over GB300](#item-tech-news-6) ⭐️ 8.0/10
7. [MiniMax M4 technical report: 2.74T-parameter multimodal MoE with 1M context](#item-tech-news-7) ⭐️ 8.0/10
8. [Ethereum quantum-emergency hard-fork proposal draws scrutiny](#item-tech-news-8) ⭐️ 7.0/10
9. [Superlogical&\#x27;s Rex AI-agent terminal reaches general availability](#item-tech-news-9) ⭐️ 7.0/10
10. [Jensen Huang Senate Testimony Draws Dispute Over &\#x27;Defiant&\#x27; Framing](#item-tech-news-10) ⭐️ 7.0/10
11. [Prelude 9B Open European LLM Releases Training Artifacts](#item-tech-news-11) ⭐️ 7.0/10
12. [Google begins global rollout of Gemini 4 Neon in Search AI Mode](#item-tech-news-12) ⭐️ 7.0/10

**Technology Blog**
1. [vLLM&\#x27;s Day-0 Serving Recipe for Qwen4-35B-A3B](#item-tech-blog-1) ⭐️ 8.0/10
2. [AI Mathematics Reasons in Natural Language, Not Brute Force](#item-tech-blog-2) ⭐️ 5.0/10

**Financial News**
1. [Trump Media Borrows $450 Million From Coinbase and Blockchain.com](#item-finance-news-1) ⭐️ 8.0/10
2. [CFTC Proposes Rules on Prediction-Market Marketing and Incentive Programs](#item-finance-news-2) ⭐️ 7.0/10
3. [特朗普签署法案放宽美国电力设施监管](#item-finance-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Cloudflare targets fully post-quantum infrastructure by 2027](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare says it intends to make its network and services fully post-quantum by 2027, laid out in a blog post titled &quot;Project Quantum Leap.&quot; The plan is an announced target rather than a shipped or independently measured capability: the available material does not specify which post-quantum algorithms Cloudflare will deploy, which products or customer-facing services are covered first, or how legacy RSA and elliptic-curve cryptography will be phased out. Commenters on the announcement noted that no concrete migration schedule beyond the 2027 endpoint was provided, and Cloudflare&\#x27;s own CEO was quoted as saying that anything relying on RSA or elliptic-curve cryptography should be assumed compromised.

hackernews · jupenur · Dec 3, 12:26 · [Discussion](https://news.ycombinator.com/item?id=50744609)

**「Earlier target and deadline shift」** Cloudflare has spent nearly a decade pushing post-quantum cryptography across the industry, and its earlier public target was full post-quantum support by 2029. The company says AI-accelerated cryptanalysis research has made the migration more urgent, prompting it to move that deadline up to 2027.

**「Impact」** Cloudflare has moved its full post-quantum deadline forward from 2029 to 2027, giving sites and applications on its network less time to prepare. Tom&\#x27;s Hardware reports that the 2027 phase will replace TLS certificates with quantum-safe Merkle Tree Certificates, so teams that pin certificates or validate specific TLS certificate types should test compatibility before rollout.

**「Community discussion」** Several commenters questioned the framing rather than the goal: one pointed to a critique of NSA and IETF standardization influence to argue for skepticism about weakened cryptography, while another asked why post-quantum systems — designed against Shor&\#x27;s algorithm — would help if the actual threat is AI-driven cryptanalysis. Others argued the announcement should not become a marketing point and that people who do not use Cloudflare need to pursue their own migration and keep decentralization compatible with security.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post-quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post-quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/cyber-security/cloudflare-accelerates-full-shift-to-post-quantum-encryption-amid-ai-driven-cracking-fears-tls-certificates-to-be-replaced-with-quantum-safe-merkle-tree-certificates-in-2027">Cloudflare accelerates full shift to post-quantum encryption ...</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#Cloudflare`, `#internet security`, `#cryptography`, `#infrastructure`

---

<a id="item-tech-news-2"></a>
### [Tailscale v1.106 adds post-quantum key exchange](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 8.0/10

Tailscale v1.106 adds post-quantum key exchange to its mesh VPN, aiming to protect traffic tunneled between Tailscale nodes against harvest-now-decrypt-later attacks. The release covers a quantum-resistant ephemeral key exchange, not every security property of WireGuard&\#x27;s Noise handshake, and the benefit is limited to traffic inside the Tailscale tunnel. Data at rest and network segments outside the tunnel still require separate protection.

hackernews · tatersolid · Dec 3, 18:29 · [Discussion](https://news.ycombinator.com/item?id=50750276)

**「Background」** Tailscale tunnels run over WireGuard, whose standard handshake uses classical key exchange and is not designed to resist a future quantum computer. The relevant threat is “harvest now, decrypt later”: an adversary records encrypted traffic today and waits for quantum hardware capable of decrypting it.

**「Scope of protection」** The mitigation applies to the ephemeral key exchange protecting traffic inside the tunnel, so organizations that need harvest-now-decrypt-later cover for tunneled data must be running v1.106. It is not full post-quantum security for the connection: Tailscale&\#x27;s documentation states its WireGuard implementation is not post-quantum secure and that users cannot configure pre-shared keys manually, so protection stops at the key exchange rather than covering every property of the handshake.

**「Community discussion」** Commenter tptacek framed the change as useful but partial: the ephemeral exchange is theoretically MITM-vulnerable, though MITM falls outside the HNDL threat model. gz5 described the practical case of tunneling a non-PQC-ready app across non-PQC-ready infrastructure, while warning that segments outside the tunnel and data at rest still need separate handling.

<details><summary>References</summary>
<ul>
<li><a href="https://tailscale.com/blog/pqc-key-exchange">Post-quantum key exchange in Tailscale v1.106</a></li>
<li><a href="https://daily.dev/posts/post-quantum-key-exchange-in-tailscale-v1-106-02odwhknp">Post-quantum key exchange in Tailscale v1.106 - daily.dev</a></li>
<li><a href="https://tailscale.com/blog/pqc-key-exchange">Post - quantum key exchange in Tailscale v1.106</a></li>
<li><a href="https://tailscale.com/docs/concepts/post-quantum-cryptography">Post - quantum cryptography · Tailscale Docs</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#Tailscale`, `#WireGuard`, `#network security`, `#VPN`

---

<a id="item-tech-news-3"></a>
### [Sebastian Raschka&\#x27;s analysis of the open-weight vs. closed model gap](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 8.0/10

Sebastian Raschka published a December 3 analysis asking how far behind open-weight language models are compared with closed frontier models, framing the gap through benchmark-score comparisons. The post is an interpretive comparison rather than a new model release or an independent evaluation, and the supplied material does not include its specific measurements. The accompanying Hacker News thread focused less on the article&\#x27;s numbers than on whether benchmark scores are a useful proxy for practical model utility.

hackernews · ModelForge · Dec 3, 16:22 · [Discussion](https://news.ycombinator.com/item?id=50748168)

**「Background」** Raschka&\#x27;s analysis measures the open-weight/proprietary gap in days: how long open-weight models took to reach scores earlier set by frontier proprietary models between 2024 and 2026. That method makes benchmark scores the yardstick for &quot;behind,&quot; so the result depends on which evaluations are used. A separate post from the same author traces how US and Chinese open-weight models have built on each other&\#x27;s architecture ideas from 2021 to 2026.

**「Impact」** Organizations comparing open-weight and closed models for deployment should validate candidates on their own tasks rather than relying on the aggregate gap, because the analysis compares benchmark scores and commenters disputed whether those scores track practical utility.

**「Community discussion」** Commenters split between practical utility and measurement: shermantanktop argued the &quot;race&quot; framing produces unproductive benchmark comparisons because older models can be adequate with the right guardrails, while DCKing called benchmarks &quot;pretty much useless&quot; because models optimize for them. gpt5 disputed the article&\#x27;s implied gap, estimating from its chart that the top Chinese model is 6–7 months behind, and syntaxing reported running DeepSeek Flash 1017 on a US provider for about 100 million tokens per dollar with cache hits.

<details><summary>References</summary>
<ul>
<li><a href="https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html">How Far Behind Are Open - Weight ... | Sebastian Raschka , PhD</a></li>
<li><a href="https://sebastianraschka.com/">Sebastian Raschka , LLM Research... | Sebastian Raschka , PhD</a></li>

</ul>
</details>

**Tags**: `#open-weight models`, `#AI benchmarks`, `#LLM competition`, `#open source AI`, `#model evaluation`

---

<a id="item-tech-news-4"></a>
### [Qwen4-35B-A3B Open Weights Released Under Apache 2.0](https://huggingface.co/Qwen/Qwen4-35B-A3B) ⭐️ 8.0/10

The Qwen team has released the weights for Qwen4-35B-A3B on Hugging Face and ModelScope under Apache 2.0, allowing free download, deployment, and commercial use. The model is natively multimodal, uses a mixture-of-experts architecture, supports a 1M-token context window, and activates 3B parameters per inference; the team says a quantized version can run on a single GPU. On Artificial Analysis&\#x27;s Intelligence Index v5.0.2, it scores 25, below Mistral Large 4 at 26 and Qwen3.8-Flash-Next at 28.

hackernews · Philpax · Dec 4, 02:12 · [Discussion](https://news.ycombinator.com/item?id=50755448)

**「Background」** The “A3B” label describes a mixture-of-experts model with 35 billion total parameters but roughly 3 billion activated per token, a design intended to reduce inference cost while retaining a larger parameter pool. Qwen released the weights under Apache 2.0 and says quantized versions can run on a single GPU, which is the basis for the local-inference comparisons in the discussion.

**「Impact」** Developers can self-host a commercially usable multimodal model and test Unsloth&\#x27;s GGUF quantizations on a single high-memory GPU, but should benchmark prompt adherence on complex tasks before treating it as a replacement for higher-scoring models such as Qwen3.8-Flash-Next.

**「Community discussion」** Commenters reported roughly 100–438 tokens/s in local tests depending on GPU, precision, and batching, and several praised its coding and image-to-HTML output for a local model. Others said it still trails Qwen3.8-Flash-Next in prompt adherence on complex tasks, while noting that its size and license could support a finetuning ecosystem like the one around Qwen3.8-27B.

**Tags**: `#Qwen4`, `#LLM release`, `#open-weight models`, `#local inference`, `#Artificial Analysis benchmarks`

---

<a id="item-tech-news-5"></a>
### [Chrome plans to stop trusting ECDSA P-256 CA keys in 2027](https://blog.google/security/keeping-https-connections-safe-in-chrome/) ⭐️ 8.0/10

Google&\#x27;s Chrome security team has announced that Chrome intends to stop trusting certification-authority keys that use ECDSA P-256 \(secp256r1\) starting March 15, 2027. Sites whose certificate chains depend on such CA keys will need replacement certificates or chains, or Chrome will show a full-screen warning page. Mozilla also said Firefox will change its key-share configuration in response to NSA advice to migrate to post-quantum cryptography, preferring P-384 over P-256 when a hybrid post-quantum option is unavailable.

hackernews · arwt · Dec 4, 05:16 · [Discussion](https://news.ycombinator.com/item?id=50756729)

**「Context: P-256 CA keys and the PQC shift」** ECDSA P-256 \(secp256r1\) is a widely deployed CA key type, so Chrome&\#x27;s planned distrust targets certificate chains that rely on such a CA key, not just leaf certificates. The move comes amid a broader post-quantum migration: Google says Chrome has been advancing PQC across the web for over a decade and is accelerating the shift, while Mozilla&\#x27;s concurrent post says Firefox will keep preferring hybrid X25519MLKEM768 and, when that is unavailable, promote P-384 ahead of X25519 and P-256.

**「Certificate migration deadline」** Certificate authorities and site operators whose certificate chains depend on ECDSA P-256 CA keys must move to a trusted replacement and reissue affected certificates before March 15, 2027; otherwise Chrome plans to show visitors a full-screen warning. Because the change targets CA keys, operators need to check the issuing chain rather than only the leaf certificate.

**「Community discussion」** Commenters read the policy as evidence of a material weakening of ECC, with one citing a secondhand Bruce Schneier note that P-256 had been &quot;broken&quot; without details; that claim remains unconfirmed in the supplied material. Others asked why browsers are converging on hybrid X25519MLKEM768 rather than a P-384/ML-KEM-1024 hybrid, and whether secp256k1 is affected as well as secp256r1.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/security/keeping-https-connections-safe-in-chrome/">Keeping HTTPS Connections Safe in Chrome - The Keyword</a></li>
<li><a href="https://thehackernews.com/2026/12/google-chrome-to-distrust-p-256-ca-keys.html">Google Chrome to Distrust P-256 CA Keys in March 2027 Amid ...</a></li>
<li><a href="https://blog.mozilla.org/en/mozilla/post-quantum-transition/">Accelerating Mozilla&#x27;s post-quantum cryptography transition</a></li>
<li><a href="https://www.ghacks.net/2026/12/03/firefox-speeds-up-post-quantum-plans-after-nsa-and-tech-giants-warn-about-ai-code-breaking/">Firefox Speeds Up Post-Quantum Plans After NSA and Tech ...</a></li>

</ul>
</details>

**Tags**: `#TLS/HTTPS`, `#ECDSA P-256`, `#post-quantum cryptography`, `#Chrome`, `#PKI`

---

<a id="item-tech-news-6"></a>
### [SemiAnalysis reports Trainium3 performance-per-dollar edge over GB300](https://newsletter.semianalysis.com/p/the-everything-store-now-sells-annapurna) ⭐️ 8.0/10

SemiAnalysis reports that Amazon&\#x27;s Trainium3 is now on InferenceX and, in its benchmarks, delivers better performance per dollar than Nvidia&\#x27;s GB300; the publication says its own micro-benchmarks support Annapurna&\#x27;s ML-first design approach. At Re:Invent 2026, Amazon also introduced Trainium3SR, an SRAM-based low-latency decode chip, and released Amazon Ergo, a 1.1-trillion-parameter mixture-of-experts model with 55 billion active parameters. CEO Andy Jassy said on the Q3 2026 earnings call that Amazon will sell Trainium3 externally next year, a push the article ties to Annapurna&\#x27;s December 2025 move into a separate organization under Peter DeSantis that reports directly to Jassy.

rss · Semianalysis · Dec 4, 04:01

**「Background」** Annapurna is Amazon&\#x27;s internal silicon group. In December 2025, Amazon placed it under a separate organization led by Peter DeSantis that reports directly to CEO Andy Jassy rather than AWS CEO Matt Garman, giving it a distinct P&amp;L outside AWS. That structure is the backdrop for Amazon&\#x27;s plan, confirmed on its Q3 2026 earnings call, to sell Trainium3 externally.

**「Impact」** Developers and infrastructure buyers considering Trainium3 outside AWS still lack the details needed to plan a purchase: Amazon has said only that external sales will happen next year, and the article gives no pricing, SKU configuration, or customer commitments. Until those are published, the InferenceX performance-per-dollar result is best treated as a source-specific benchmark rather than a procurement guarantee.

**Tags**: `#Amazon Trainium`, `#AI accelerators`, `#custom silicon`, `#hardware benchmarking`, `#semiconductor analysis`

---

<a id="item-tech-news-7"></a>
### [MiniMax M4 technical report: 2.74T-parameter multimodal MoE with 1M context](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax published a technical report on December 3 for M4, a native multimodal mixture-of-experts model with 2.74 trillion total parameters, 66 billion activated per token, and a 1 million-token context window. The company claims M4 ranks among the top open-source models on long-horizon coding and agent tasks, and says it reaches 1,589 tokens per second in single-chip decoding and 100 tokens per second per user on Huawei&\#x27;s Ascend 950DT, higher than smaller open-source models running on GB300. Model weights have not been released, and the throughput and benchmark claims have not been independently verified.

telegram · zaihuapd · Dec 3, 15:09

**「Understanding the architecture」** MiniMax M4 uses a mixture-of-experts design: the technical report lists 2.74 trillion total parameters but only 66 billion activated per token, so the total describes model capacity while the active count is the figure that drives serving cost. Its 1-million-token context window refers to how much text the model can process in a single pass, a specification relevant to long coding and agent sessions.

**「Verification gap for M4 deployments」** Developers cannot yet self-host or independently reproduce M4’s results because the weights are unpublished, so evaluations of the claimed 1,589 tps single-chip decode throughput must rely on vendor figures or third-party access. Teams considering Ascend 950DT serving should also note that external 2026 analysis projected a narrower 1.3×–1.7× decode throughput gap between Ascend 950DT and GB300 than headline comparisons suggest.

**「Community discussion」** Commenters highlighted MiniMax&\#x27;s claim that M4 on Huawei&\#x27;s 950DT delivers 3× the throughput of Kimi K3.1 on GB300 despite lower HBM capacity and compute, with one calling the cost efficiency striking. Another commenter cautioned that M2 and M3 were heavily overfit to benchmarks in their experience and said M4 should be evaluated cautiously in real-world use.

<details><summary>References</summary>
<ul>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M 4 : The Intelligence Frontier Under Compute Constraints...</a></li>
<li><a href="https://github.com/MiniMax-AI/MiniMax-M4">GitHub - MiniMax -AI/ MiniMax - M 4 · GitHub</a></li>
<li><a href="https://thebuildout.ai/intel/ee18753c-c023-45ea-8c2a-182386fc9da4">Huawei Ascend SuperPOD performance gap against Nvidia GB300 ...</a></li>

</ul>
</details>

**Tags**: `#MiniMax M4`, `#MoE`, `#multimodal AI`, `#long context`, `#Huawei Ascend`

---

<a id="item-tech-news-8"></a>
### [Ethereum quantum-emergency hard-fork proposal draws scrutiny](https://ethresear.ch/t/how-to-hard-fork-to-save-most-users-funds-in-a-quantum-emergency/18901) ⭐️ 7.0/10

An ethresear.ch research post proposes an Ethereum hard fork intended to preserve most user funds during a large-scale quantum attack; it is a recovery design, not a shipped or scheduled protocol change. The proposal centers on reverting blocks after large-scale theft becomes evident, and the surrounding debate questions whether such a retroactive rescue remains practical. The available material does not provide an implementation, activation date, or compatibility details.

hackernews · olaird25 · Dec 3, 20:15 · [Discussion](https://news.ycombinator.com/item?id=50751763)

**「Background」** Ethereum transactions rely on ECDSA: an address is a hash of a public key, but spending from it reveals the full public key on-chain, so a cryptographically relevant quantum computer could derive the private key for any exposed account. The ethresear.ch proposal behind this discussion was posted in March 2024 and argues that hard-fork infrastructure could in principle be built in advance, while aiming to add a post-quantum signature scheme that remains backward compatible with ECDSA. The current Hacker News thread revisits that 2024 design rather than reporting a new deployment.

**「Exposure persists for active accounts」** For Ethereum holders, the fork-based recovery cannot undo prior key exposure: any account that has sent a transaction has already revealed its public key on-chain, while only addresses that have never transacted remain quantum-safe at rest. Those users would need to move funds to never-used addresses or post-quantum schemes before an attack, and issuers of stablecoins or tokenized assets on Ethereum face the same exposure through their admin keys.

**「Community discussion」** Commenters challenged the rollback approach: Animats cited Ethereum&\#x27;s early DAO reversal but argued that a retroactive cancellation would be harder now because the funds could be elsewhere, beyond that blockchain&\#x27;s reach, and predicted that dependent cryptocurrencies would also be reverted and would sue. AnotherGoodName asked whether public-key exposure from ordinary transactions makes the threat more immediate than the hashed-at-rest model suggests.

<details><summary>References</summary>
<ul>
<li><a href="https://ethresear.ch/t/how-to-hard-fork-to-save-most-users-funds-in-a-quantum-emergency/18901">How to hard-fork to save most users&#x27; funds in a quantum emergency</a></li>
<li><a href="https://ethresear.ch/t/how-to-hard-fork-to-save-most-users-funds-in-a-quantum-emergency/18901?page=2">How to hard-fork to save most users&#x27; funds in a quantum emergency</a></li>
<li><a href="https://dev.to/extropy/the-quantum-event-horizon-cryptographic-vulnerabilities-in-the-ethereum-network-23a9">The Quantum Event Horizon: Cryptographic Vulnerabilities in ...</a></li>
<li><a href="https://postquantum.com/quantum-threat-crypto/ethereum-quantum-vulnerabilities/">Ethereum&#x27;s Five Quantum Vulnerabilities</a></li>

</ul>
</details>

**Tags**: `#quantum computing`, `#ethereum`, `#blockchain security`, `#hard fork`, `#cryptocurrency`

---

<a id="item-tech-news-9"></a>
### [Superlogical&\#x27;s Rex AI-agent terminal reaches general availability](https://www.superlogical.com/updates/rex-available-to-everyone) ⭐️ 7.0/10

Superlogical&\#x27;s Rex, an AI-agent-oriented terminal tool, is now generally available to everyone, according to the company&\#x27;s update. The supplied announcement is an availability notice rather than a technical deep dive, and Superlogical co-founder Mitchell Hashimoto joined the Hacker News thread to gather and answer frequently asked questions.

hackernews · kylebarron · Dec 3, 17:20 · [Discussion](https://news.ycombinator.com/item?id=50749139)

**「Background」** Rex is the first product from Superlogical, the company Mitchell Hashimoto founded after HashiCorp, and it is built as a terminal multiplexer rather than a bundled AI chat client. Instead, it defines OSC 7501, a small protocol that lets any program inside a Rex pane report whether it is idle, working, done, blocked, or errored. It also provides a Rex Data protocol for transferring files between devices without ssh, rsync, or ftp.

**「Agent setup path and licensing caveat」** Developers who want their existing coding agents to drive Rex can run \`rex skill setup\`, which installs a Rex skill into Claude Code, Codex, OpenCode and Pi along with session hooks for the agents that support them; an agent can then open tabs, split panes, read what is on a terminal&\#x27;s screen and type into it. Because Rex shares Ghostty&\#x27;s libghostty engine but is itself a proprietary terminal, teams with policies against closed-source tools will have to weigh that before standardizing on it.

**「Community discussion」** Commenters largely pressed Superlogical on Rex&\#x27;s concrete value: one user who runs Ghostty daily for Claude Code, Codex, and similar tools asked what Rex solves beyond that setup, SSH, desktop apps, and browser-based LLM control, while another said a week of use left them wanting a demo of effective multi-agent, parallel workflows. A separate trust concern focused on running a closed-source terminal that sees everything typed; Hashimoto responded to FAQs in the thread.

<details><summary>References</summary>
<ul>
<li><a href="https://terminaltrove.com/terminals/rex-terminal/">Rex by Superlogical - Terminal and Multiplexer</a></li>
<li><a href="https://www.mindstudio.ai/blog/rex-terminal-mitchell-hashimoto">Rex : Mitchell Hashimoto &#x27;s New Terminal Built for AI Coding Agents</a></li>
<li><a href="https://news.sulat.com/2026/11/18/rex-superlogical-deep-dive/">Rex deep dive: how Superlogical ’s terminal ... - Sulat AI &amp; Tech News</a></li>
<li><a href="https://news.sulat.com/2026/11/18/rex-superlogical-deep-dive/">Rex deep dive: how Superlogical ’s terminal ... - Sulat AI &amp; Tech News</a></li>
<li><a href="https://terminaltrove.com/terminals/rex-terminal/">Rex by Superlogical - Terminal and Multiplexer</a></li>

</ul>
</details>

**Tags**: `#AI coding agents`, `#developer tools`, `#terminals`, `#product launch`, `#open source`

---

<a id="item-tech-news-10"></a>
### [Jensen Huang Senate Testimony Draws Dispute Over &\#x27;Defiant&\#x27; Framing](https://www.politico.com/news/2026/12/03/jensen-huang-senate-testimony-01192031) ⭐️ 7.0/10

Nvidia CEO Jensen Huang appeared before a US Senate committee on Dec. 3, 2026, in a hearing focused on chip export policy. The available material does not include the article body, a transcript, or any committee action, so Huang’s specific statements and whether the hearing changed export-control rules cannot be verified. Politico’s headline characterized his approach as “defiant,” a framing several commenters rejected.

hackernews · JumpCrisscross · Dec 3, 23:09 · [Discussion](https://news.ycombinator.com/item?id=50753804)

**「Background」** US export controls restrict sales of Nvidia’s most advanced AI chips to China, and the Senate hearing focused on allegations that restricted hardware had been diverted there anyway. Huang acknowledged that computers containing Nvidia’s advanced chips were smuggled into China but maintained that the company did not knowingly allow restricted technology to be sold there; Nvidia also pointed to a newly created chief compliance officer role. Senator Elizabeth Warren accused Huang of lying about the affair and suggested the Trump administration had turned a blind eye to issues at Nvidia.

**「Tighter compliance scrutiny for Nvidia customers」** Nvidia’s customers should expect closer export-compliance monitoring: at the hearing, Huang outlined a new chief compliance officer role that he said would extend “well beyond” export controls, a board committee focused on national security and export controls, and technology intended to help track its chips. These are announced company measures, not an independent finding that chip diversion has stopped, so procurement and deployment teams may need to document end users and locations more carefully.

**「Community Discussion」** Commenters who say they watched the hearing disputed the “defiant” description, with some calling Huang unprepared and others describing him as earnestly listening or deliberately contained; one called the headline “egregious title editorializing.” Separate comments raised unverified claims about chip smuggling and presidential intervention, which the supplied material does not substantiate.

<details><summary>References</summary>
<ul>
<li><a href="https://www.aljazeera.com/news/2026/12/3/nvidia-ceo-jensen-huang-testifies-before-us-senate-key-takeaways">Nvidia CEO Jensen Huang testifies before US Senate ... | Al Jazeera</a></li>
<li><a href="https://www.cnbc.com/2026/12/03/jensen-huang-senate-testimony-takeaways.html">Jensen Huang hearing takeaways: Nvidia CEO grilled by Senate</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/03/jensen-huang-testimony-nvidia-china">Jensen Huang accused of having ‘sold out’ US during tense Senate ...</a></li>
<li><a href="https://www.aljazeera.com/news/2026/12/3/nvidia-ceo-jensen-huang-testifies-before-us-senate-key-takeaways">Nvidia CEO Jensen Huang testifies before US Senate ... | Al Jazeera</a></li>
<li><a href="https://www.cnbc.com/2026/12/03/jensen-huang-senate-testimony-takeaways.html">Jensen Huang hearing takeaways: Nvidia CEO grilled by Senate</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#AI chips`, `#export controls`, `#US Senate`, `#semiconductor policy`

---

<a id="item-tech-news-11"></a>
### [Prelude 9B Open European LLM Releases Training Artifacts](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 7.0/10

Prelude 9B, a 9-billion-parameter European LLM, has been released under Apache 2.0 with the base model, pre- and post-anneal and intermediate checkpoints, training data, configuration and code, W&amp;B training logs, and evaluation results, giving developers artifacts intended to support inspection and reproduction. An instruct checkpoint is still pending.

hackernews · magru · Dec 3, 17:32 · [Discussion](https://news.ycombinator.com/item?id=50749376)

**「Background」** Prelude is OpenEuroLLM&\#x27;s first open model and its experimental 9B multilingual dense base model. It was trained on the Leonardo supercomputer on about 10 trillion tokens and is not instruction-tuned or aligned, so it is a base model rather than a finished assistant.

**「Impact」** Because the release centers on base and intermediate checkpoints and the instruct checkpoint is still pending, developers who need a ready-to-deploy chat model cannot use Prelude 9B as-is. They would need to fine-tune the released checkpoints or wait for the instruct release.

**「Community discussion」** Commenters welcomed the full artifact release and public observability, with one noting that a 32B model is next and can be tracked publicly. Others questioned whether publicly funded European efforts of this kind will have limited impact or are driven mainly by access to European funding.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openeurollm.eu/prelude">Prelude 9B | OpenEuroLLM</a></li>
<li><a href="https://openeurollm.eu/blog/prelude-announcement">Prelude 9B: the first open model from OpenEuroLLM</a></li>
<li><a href="https://explainx.ai/blog/openeurollm-prelude-9b-training-data-code-apache-december-2026">OpenEuroLLM Prelude 9B: Full Training Data and Code Under ...</a></li>

</ul>
</details>

**Tags**: `#open-source LLM`, `#model release`, `#Europe AI`, `#training transparency`, `#Apache 2.0`

---

<a id="item-tech-news-12"></a>
### [Google begins global rollout of Gemini 4 Neon in Search AI Mode](https://x.com/Google/status/2128672364518887798) ⭐️ 7.0/10

Google announced on December 4 that it is rolling Gemini 4 Neon into AI Mode in Search for Google AI Pro and Ultra subscribers worldwide. Subscribers can choose the model from a dropdown menu and use it for more complex questions that require multi-step analysis. The announcement comes as a short social post with no benchmarks, parameter details, or independent confirmation of the model&\#x27;s capabilities, so the performance claims remain vendor statements rather than verified results.

telegram · zaihuapd · Dec 4, 05:52

**「Earlier availability」** Gemini 4 Neon first became available on November 18, 2026, through the Gemini API in Google AI Studio, Gemini for business, Google Antigravity, and the Gemini app for paid Google AI Pro and Ultra subscribers, according to Google&\#x27;s announcement. The Search AI Mode expansion extends that subscription-tier access into Google Search, where Pro and Ultra users can select the model from a dropdown for multi-step queries.

**「Subscriber access」** Google&\#x27;s announcement says Google AI Pro and Ultra subscribers worldwide can now select Gemini 4 Neon in Search&\#x27;s AI Mode model dropdown for complex, multi-step queries; free Search users are excluded. Neon sits between the flagship Carbon and lightweight Hydrogen in the Gemini 4 family, so subscribers should check the model selector when they need the top tier rather than the middle one.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/">Introducing Gemini 4 Neon - The Keyword</a></li>
<li><a href="https://singularity.kiwi/gemini-4-neon-release-2026/">Google&#x27;s Gemini 4 Neon fills the middle of the... | Singularity.Kiwi</a></li>

</ul>
</details>

**Tags**: `#Google Gemini`, `#Google Search`, `#AI Mode`, `#model rollout`, `#subscription AI`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [vLLM&\#x27;s Day-0 Serving Recipe for Qwen4-35B-A3B](https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b) ⭐️ 8.0/10

rss · vLLM Blog · Dec 4, 00:00

**「Background」** Qwen released Qwen4-35B-A3B, the first open model in its Qwen4 line: a multimodal mixture-of-experts with 35B total but only 3B active parameters, a 20B N-gram embedding table, a 2B multi-token-prediction \(MTP\) module, and a native 1M-token context. The vLLM team set out to support it on day 0 across NVIDIA Blackwell/Hopper, AMD MI350X/MI355X and Alibaba T-Head PPUs, where the difficulty is that a 3B active footprint makes everything around the matrix math a first-order latency cost, while the long context strains GPU memory.

**「Solution」** The team&\#x27;s approach is architecture-aware serving rather than a generic kernel path. Only 10 of the 40 layers use Qwen Sparse Attention and need a KV cache; the 30 Gated DeltaNet layers carry a fixed-size state. Because the model is trained for an NVFP4 KV cache, vLLM serves it in NVFP4 \(3.6x smaller than BF16\), bringing a 1M-token context to 8 GiB instead of roughly 80 GiB of BF16 full attention. The 20.5 GB FP8 N-gram table lives in pinned host memory and is gathered over a side stream while the preceding layer runs. To attack per-step overhead, vLLM updates MTP indexer metadata in place on the GPU so draft steps 2 and 3 replay as one CUDA graph, splits each token&\#x27;s vocabulary across programs so top-k/top-p sampling uses more than a handful of SMs, and overlaps dependent decode kernels with programmatic dependent launch. On one B300 with the FP8 checkpoint, this yields 514 output tokens/s and 1.91 ms P50 TPOT for a single request. The authors also report zero-mismatch RL: with batch invariance enabled on GB200, rollout and Megatron-LM training produced 0 / 682,536 bit mismatches over 10 DAPO steps versus 97.8% token divergence without it, at 92.7% of standard rollout throughput \(89.2% at concurrency 64\).

**「Takeaway」** As active-parameter counts shrink, serving performance and training-inference agreement depend as much on launch gaps, sampling and bookkeeping as on raw matmul throughput. The authors show bitwise-stable RL rollout is attainable alongside production features, at a measured but modest throughput cost.

**Tags**: `#vLLM`, `#Qwen4`, `#MoE inference`, `#batch invariance`, `#NVFP4 KV cache`

---

<a id="item-tech-blog-2"></a>
### [AI Mathematics Reasons in Natural Language, Not Brute Force](https://seangoedecke.com/ai-mathematics-does-not-rely-on-brute-force/) ⭐️ 5.0/10

rss · Sean Goedecke · Dec 4, 00:00

**「Background」** A popular explanation for the recent surge of AI-generated mathematical results is that models guess at millions of candidate proofs and use Lean, a programming language for formalizing and machine-checking proofs, as a filter until one passes. If that were true, an AI proving the Riemann Hypothesis would be no more creative than a GPU finding a Bitcoin hash. Sean Goedecke argues this picture is wrong.

**「Solution」** Goedecke concedes that evidence is limited because most work happens inside labs, but he reads the public record as pointing decisively toward human-like natural-language reasoning followed by later formalization. OpenAI described its August proofs as found first, written into manuscripts with human help, and only then formalized in Lean; had Lean driven discovery, formalization would have come first. OpenAI&\#x27;s October drop says the ETH disproof was discovered in natural language on October 16 and formalized the next day, with a local smoothing proof similarly formalized a day after discovery. Kevin Buzzard reports being told the May Unit Distance disproof was not formalized in Lean at the time, and that a colleague who found a key counterexample with Sol had to turn to Fable for formalization. Anthropic&\#x27;s Riemann lower-bound work was reportedly done informally and formalized afterward, and its released subagent transcript contains no Lean code but abundant natural-language reasoning. Goedecke acknowledges brute-force efforts exist—DeepMind&\#x27;s AlphaProof and Harmonic&\#x27;s Aristotle, which mixes formal search with natural language—but says they are not dominant and are not behind the headline results. He also notes a weaker sense in which LLM proofs &quot;brute force&quot; by trying many human-style reasoning paths, and that AI has not yet produced fundamentally new mathematical ideas.

**「Takeaway」** Goedecke concludes that LLMs combine existing mathematical ideas the way human mathematicians do, not the way brute-force solvers do; the brute-force story, he speculates, persists because it protects the belief that AI cannot have genuine creative insight.

**Tags**: `#AI mathematics`, `#Lean formalization`, `#LLM reasoning`, `#brute force search`, `#AI creativity`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Trump Media Borrows $450 Million From Coinbase and Blockchain.com](https://www.cnbc.com/2026/12/03/trump-media-coinbase-blockchain-crypto-loans.html) ⭐️ 8.0/10

Trump Media &amp; Technology Group, the parent of Truth Social, borrowed $450 million from Coinbase and Blockchain.com—both major 2026 midterm political donors—pledging bitcoin as collateral to help meet a nearly $900 million debt repayment deadline, according to a securities filing.

rss · CNBC Finance · Dec 3, 16:13

**「Background」** The Nov. 30 deadline covered $883.5 million of debt that could convert into stock, raised in 2025 to finance Trump Media’s bitcoin purchases.

**「Impact」** The new loans add regular interest payments for Trump Media—Blockchain.com’s carries an 8.15% annual rate—and put pledged bitcoin at risk if the company defaults.

**Tags**: `#Trump Media`, `#Coinbase`, `#Blockchain.com`, `#crypto lending`, `#political donations`

---

<a id="item-finance-news-2"></a>
### [CFTC Proposes Rules on Prediction-Market Marketing and Incentive Programs](https://www.cnbc.com/2026/12/03/cftc-prediction-markets-incentives-marketing.html) ⭐️ 7.0/10

The Commodity Futures Trading Commission on Thursday proposed rules that would require its regulated exchanges, including prediction-market platforms such as Kalshi and Polymarket, to obtain agency review of incentive programs before launch and would bar marketing containing material falsehoods. The proposal is not final and is now open for public comment.

rss · CNBC Finance · Dec 3, 19:08

**「Background」** Incentive and reward programs at these exchanges previously needed only self-certification by the exchange itself, and the CFTC said existing rules are likely insufficient given rising retail participation and marketing that may mislead the public.

**「Impact」** If finalized, retail traders would see fewer promotions the agency considers disproportionate, such as payouts structured to offset losses or guarantee profits, while platforms would need CFTC clearance before rolling out new rewards.

**Tags**: `#prediction markets`, `#CFTC regulation`, `#retail trading`, `#marketing practices`, `#incentive programs`

---

<a id="item-finance-news-3"></a>
### [特朗普签署法案放宽美国电力设施监管](https://www.whitehouse.gov/fact-sheets/2026/12/fact-sheet-president-trump-signs-bipartisan-american-affordability-and-jobs-act-into-law/) ⭐️ 7.0/10

美国总统特朗普签署《两党减负与就业法案》，放宽发电站、输电网和管道等电力基础设施的建设与维护监管，缩短环境审查与许可时间，并原则上禁止后续政府干预已获批项目。该法案同时要求数据中心运营商承担全部输电费用；特朗普称此举将让美国赶上中国，环保组织则批评这是过去60年来环境保护的最大倒退。

telegram · zaihuapd · Dec 4, 01:20

**「Background」** The bill passed the Senate before Trump signed it on Dec. 3, 2026. It was drafted as a package to speed permitting while adding ratepayer protections amid rising electricity costs.

**「Impact」** Data-center operators must bear all transmission costs under the law, making grid expansion a direct expense for large computing facilities; a Senate estimate for the earlier bill projected $55 billion in such charges over 10 years.

<details><summary>References</summary>
<ul>
<li><a href="https://bipartisanpolicy.org/explainer/explaining-the-affordability-in-the-bipartisan-american-affordability-and-jobs-act/">Explaining the “ Affordability ” in the Bipartisan American ...</a></li>
<li><a href="https://www.aljazeera.com/news/2026/12/3/trump-signs-permitting-bill-for-development-despite-environment-concerns">Trump signs permitting bill for development despite... | Al Jazeera</a></li>
<li><a href="https://thinkpattern.ai/story/sy_e53c0da9b88f">Senate Passes Bipartisan Energy Permitting Reform Act</a></li>
<li><a href="https://www.techtarget.com/news/data-center-operators-might-pay-55-billion-under-senate-bill/873521/">Data center operators might pay $55 billion under Senate bill</a></li>
<li><a href="https://www.whitecase.com/insight-alert/senate-permitting-bill-bolsters-data-center-provisions-moves-full-vote">Senate permitting bill bolsters data center provisions, moves ...</a></li>

</ul>
</details>

**Tags**: `#US energy policy`, `#permitting reform`, `#power infrastructure`, `#data centers`, `#environmental regulation`

---