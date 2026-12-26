---
layout: default
title: "Horizon Summary: 2026-12-26 (EN)"
date: 2026-12-26
lang: en
---

> From 30 items, 4 important content pieces were selected

---

**Technology News**
1. [vLLM v0.36.0 Adds FP8-KV Attention, NVFP4 Cache and New Models](#item-tech-news-1) ⭐️ 8.0/10
2. [Freenet 1.0 ships as Rust and WebAssembly rewrite](#item-tech-news-2) ⭐️ 8.0/10
3. [Google reports backdoor in Debian anacron package versions 2.3-46 to 2.3-53](#item-tech-news-3) ⭐️ 8.0/10
4. [Backdoor disguised as Nix update service reported on NixOS laptop](#item-tech-news-4) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [vLLM v0.36.0 Adds FP8-KV Attention, NVFP4 Cache and New Models](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 8.0/10

vLLM v0.36.0 is now available, comprising 1,055 commits from 427 contributors \(107 new\) and adding model, hardware, and inference-path support across NVIDIA, AMD ROCm, Intel XPU, and CPU backends. The release adds Qwen4 MoE, Amazon-FMR Ergo, Molmo3, SigLIP2 NaFlex, and other text, multimodal, audio, and embedding models, plus native FP8-KV attention on Hopper SM90 via FlashAttention 4, an NVFP4 KV cache for full attention paired with FP8 for sliding-window layers, and a new \`--attention-backend CAKE\` option. It also expands the Rust frontend with Anthropic \`/v1/messages\` and \`/v1/responses/render\` support and ships CUDA 13.2 wheels and Docker images as the default, alongside ROCm 10.1, XPU, and CPU artifacts; the release notes report throughput gains such as 11.8–12.0% end-to-end for GLM-5.3-Flash specialized decode on Hopper.

github · khluu · Dec 25, 10:21

**「Background」** vLLM is an open-source inference engine for serving large language models, with backends for NVIDIA GPUs, AMD ROCm, Intel XPU, and CPU. During autoregressive decoding, the KV cache retains attention keys and values for previously processed tokens so they do not need to be recomputed at each step. The attention and KV-cache work in this release concerns how those cached tensors are stored, accessed, and optimized across different hardware backends.

**「Impact」** Operators running Hopper SM90 deployments can now select native FP8-KV attention through FlashAttention 4 and pair an NVFP4 KV cache on full-attention layers with FP8 on sliding-window layers, but these precision paths are hardware- and backend-specific and should be validated against the chosen model and attention configuration before upgrading.

**Tags**: `#vLLM`, `#LLM inference`, `#KV cache`, `#multimodal`, `#open source`

---

<a id="item-tech-news-2"></a>
### [Freenet 1.0 ships as Rust and WebAssembly rewrite](https://freenet.org/about/news/freenet-1-0/) ⭐️ 8.0/10

Freenet 1.0 is a major release of the decentralized peer-to-peer platform, now implemented as a Rust rewrite with a WebAssembly-based contract platform. It continues the Locutus line rather than the earlier Java-based Freenet, which was renamed Hyphanet, and is aimed at existing users and developers writing WebAssembly contracts for the platform.

hackernews · theanonymousone · Dec 25, 18:01 · [Discussion](https://news.ycombinator.com/item?id=51052051)

**「Background」** Freenet&\#x27;s design centers on contracts—WebAssembly modules that define an application&\#x27;s public state and the merge semantics used to reconcile replicas—while deliberately avoiding a single consistency model or a requirement for global consensus. The 1.0 release follows years of architectural rewrites, with the platform built around WebAssembly contracts and delegates.

**「Impact」** For macOS users evaluating Freenet 1.0, service cleanup is a concrete operational concern: one commenter reported that \`freenet service uninstall\` and quitting the app did not stop the node, and that root-owned symlinks had to be removed manually.

**「Community discussion」** Commenters debated whether Freenet provides a meaningful anonymity advantage over the conventional internet, while a WebAssembly developer praised the platform&\#x27;s foundation but criticized host-specific ABIs as an obstacle to portable toolchains. Another commenter clarified that today&\#x27;s Freenet is the Locutus Rust rewrite, distinct from the earlier Java project renamed Hyphanet.

<details><summary>References</summary>
<ul>
<li><a href="https://daily.steinslab.io/en/events/2026-12-26-freenet-1-0-decentralized-network/">Freenet 1.0 Released: A New Take on Decentralized Networks</a></li>
<li><a href="https://freenet.org/pdf/freenet-whitepaper.pdf">Freenet A Peer-to-Peer Platform for Real-Time Decentralized ...</a></li>

</ul>
</details>

**Tags**: `#freenet`, `#peer-to-peer`, `#decentralization`, `#rust`, `#webassembly`

---

<a id="item-tech-news-3"></a>
### [Google reports backdoor in Debian anacron package versions 2.3-46 to 2.3-53](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

Google&\#x27;s security team says it found a backdoor in Debian&\#x27;s anacron package affecting versions 2.3-46 through 2.3-53, allowing an attacker to run a specific 4 KB payload with root privileges. According to the report, the backdoor has been present since December 2025 and is hidden in a bug-fix change; the payload&\#x27;s contents are unknown and it is suspected of loading additional code. The team says it verified the backdoor locally and notified Debian on December 23. No fix or mitigation is described in the report, and Debian&\#x27;s confirmation or response is not stated.

telegram · zaihuapd · Dec 25, 04:40

**「Context」** Anacron is a Linux time-based job scheduler used for periodic tasks on systems that are not running continuously; because its jobs operate with elevated privileges, a tampered package can become a privilege-escalation path. Debian subsequently accepted anacron 2.3-53.1 into unstable on 24 December 2026, according to a package-tracker update cited in coverage of the disclosure.

**「Impact」** Because a typical system-wide anacron configuration runs with root privileges, CVE-2026-159651 gives a local attacker with limited access a path to execute arbitrary code as administrator on affected Debian systems and derivatives such as Ubuntu and Kali Linux \(tool-3-1, tool-3-2, tool-3-3\). Administrators of those distributions should check their anacron package version and apply fixed builds once their vendor publishes them.

<details><summary>References</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html">Google Uncovers Linux Backdoor Hidden in Anacron Package ...</a></li>
<li><a href="https://trustlist.uk/security-advisories/debian-anacron-backdoor-versions-2-3-46-to-2-3-53-fixed-2-3-53-1">Debian&#x27;s anacron carried a hidden root backdoor for a year ...</a></li>
<li><a href="https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html">Google Uncovers Linux Backdoor Hidden in Anacron Package...</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/">Google finds year-old Anacron backdoor affecting Debian , Ubuntu...</a></li>
<li><a href="https://www.tenable.com/blog/cve-2026-159651-frequently-asked-questions-about-the-anacron-supply-chain-backdoor">CVE - 2026 -159651: anacron backdoor FAQ ( Debian , Kali...) | Tenable</a></li>

</ul>
</details>

**Tags**: `#supply-chain-security`, `#Debian`, `#Linux-security`, `#backdoor`, `#root-privilege-escalation`

---

<a id="item-tech-news-4"></a>
### [Backdoor disguised as Nix update service reported on NixOS laptop](https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793) ⭐️ 7.0/10

A user on the NixOS forum reports finding a backdoor disguised as a Nix update service on a NixOS laptop, prompting analysis of whether the compromise is specific to NixOS. No verified details about the attack vector or scope beyond that laptop are provided. Commenters caution that the reported statically linked Go binary is not NixOS-specific and could have arrived through a generic install script or an npm/PyPI package.

hackernews · aendruk · Dec 25, 14:59 · [Discussion](https://news.ycombinator.com/item?id=51050196)

**「Background」** NixOS normally manages software declaratively through Nix expressions, with binaries fetched from signature-checked substituters such as the default nixos.org cache. That model explains the thread’s central question: whether the reported “nix-update” service arrived through Nix itself or through an ordinary third-party install path, since commenters noted the statically linked Go binary was not NixOS-specific.

**「Impact」** The report does not establish that official Nix channels were compromised; for NixOS users, the practical security question raised in the thread is how to constrain execution of binaries that come from outside the Nix store.

**「Community discussion」** Commenters pushed back on treating the incident as a NixOS security failure: wint3rmute suggested the static Go binary could infect any Linux system and asked whether non-Nix-store binary execution could be disabled. cromka blamed widespread \`curl \| sh\` install practices, while tescreal speculated that a dubious agent proxy might be involved.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.devsecopsguides.com/p/nix-package-management-the-attacker">Nix Package Management: The Attacker vs Defender Battlefield</a></li>

</ul>
</details>

**Tags**: `#security`, `#supply-chain`, `#nixos`, `#linux`, `#malware-analysis`

---