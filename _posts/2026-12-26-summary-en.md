---
layout: default
title: "Horizon Summary: 2026-12-26 (EN)"
date: 2026-12-26
lang: en
---

> From 30 items, 5 important content pieces were selected

---

**Technology News**
1. [Google reports backdoor in Debian anacron package enabling root code execution](#item-tech-news-1) ⭐️ 8.0/10
2. [vLLM v0.36.0 adds Hopper FP8-KV, NVFP4 cache, CAKE attention](#item-tech-news-2) ⭐️ 7.0/10
3. [Freenet 1.0: Rust and WebAssembly Rewrite](#item-tech-news-3) ⭐️ 7.0/10
4. [The Grug Brained Developer essay revisited on Hacker News](#item-tech-news-4) ⭐️ 7.0/10
5. [Japan Digital Agency: Unauthorized Access May Expose Data of 300,000 People](#item-tech-news-5) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Google reports backdoor in Debian anacron package enabling root code execution](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

Google&\#x27;s security team says it found a backdoor in Debian&\#x27;s anacron package affecting versions 2.3-46 through 2.3-53, hidden inside code presented as a bug fix. According to the report, the implant has been present since December 2025 and lets an attacker run a specific 4 KB payload with root privileges; the payload&\#x27;s contents are unknown, and the team speculates it is used to load further code. The team says it verified the backdoor locally and notified Debian on December 23. Because this account comes from a brief secondhand summary of the oss-security post, the payload, the injection mechanism, and the affected Debian suites are not specified.

telegram · zaihuapd · Dec 25, 04:40

**「Background」** Anacron is a cron-like job scheduler for systems that are not running continuously, making it a standard component in many Debian-based installations. The issue is tracked as CVE-2026-159651; Tenable notes that Debian stable and Ubuntu LTS are not affected, while BleepingComputer&\#x27;s coverage lists Ubuntu and Kali Linux among the affected distributions.

**「Impact and remediation」** Administrators running affected builds should treat the host as potentially compromised, since the backdoor executes payloads as root, and upgrade to anacron 2.3-53.1, which Debian maintainer Salvatore Bonaccorso said reverted the introduced code. Scope is wider than a single Debian archive: per the CVE record and accompanying reporting, the affected versions \(including Ubuntu&\#x27;s 2.3-50ubuntu1\) also shipped with Ubuntu 26.10 Desktop at its October 15, 2026 release and reached Debian testing and Kali Linux.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/">Google finds year-old Anacron backdoor affecting Debian , Ubuntu...</a></li>
<li><a href="https://www.tenable.com/blog/cve-2026-159651-frequently-asked-questions-about-the-anacron-supply-chain-backdoor">CVE-2026-159651: anacron backdoor FAQ ( Debian , Kali...) | Tenable</a></li>
<li><a href="https://computingforgeeks.com/anacron-backdoor-debian-check-fix/">Anacron Backdoor CVE-2026-159651: Check Debian, Ubuntu and ...</a></li>
<li><a href="https://www.tenable.com/blog/cve-2026-159651-frequently-asked-questions-about-the-anacron-supply-chain-backdoor">CVE-2026-159651: anacron backdoor FAQ (Debian, Kali, Ubuntu ...</a></li>
<li><a href="https://brandefense.io/security-news/anacron-package-backdoor-debian-response/">anacron package backdoor: Debian Fix and Scope - Brandefense</a></li>

</ul>
</details>

**Tags**: `#supply-chain security`, `#Debian`, `#anacron`, `#backdoor`, `#Linux security`

---

<a id="item-tech-news-2"></a>
### [vLLM v0.36.0 adds Hopper FP8-KV, NVFP4 cache, CAKE attention](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 7.0/10

vLLM released v0.36.0, a 1,055-commit release from 427 contributors that adds native FP8-KV attention on Hopper SM90 through FlashAttention 4, an NVFP4 KV cache for full-attention layers paired with FP8 for sliding-window layers, and a new \`--attention-backend CAKE\` option using FlashInfer Cake FMHA. It also adds an Intel XPU \`XPU\_ATTN\` backend and Extensible KV Cache, NVIDIA and AMD ROCm performance work, and new model integrations including Qwen4 MoE, Molmo3, Cohere Transcribe 2.0, and SigLIP2 NaFlex embeddings. The release ships CUDA 13.2 wheels on PyPI, ROCm 10.1 and XPU wheels from separate indexes, and CUDA, ROCm, CPU, and XPU Docker images.

github · khluu · Dec 25, 10:21

**「Context」** vLLM is an open-source inference engine for serving large language models, where the key-value cache stores attention state from prior tokens and can become a dominant consumer of accelerator memory during long-context or high-batch serving. Attention backends determine which KV-cache layouts and precisions a given GPU can execute efficiently, so support for formats such as FP8 and NVFP4 is tied to specific backend and hardware implementations.

**「Deployment impact」** Hopper SM90 users can select native FP8-KV attention and the CAKE backend through engine options, while operators on other accelerators must choose matching artifacts: ROCm 10.1 builds use PyTorch 2.14, and XPU now uses a unified wheel index without \`--find-links\`. Upgrading deployments should select the CUDA 13.2, ROCm 10.1, or XPU package or image rather than assuming one artifact covers all accelerators.

**Tags**: `#vLLM`, `#LLM inference`, `#KV cache`, `#open source`, `#release notes`

---

<a id="item-tech-news-3"></a>
### [Freenet 1.0: Rust and WebAssembly Rewrite](https://freenet.org/about/news/freenet-1-0/) ⭐️ 7.0/10

The Freenet project has published a 1.0 release page, described in the supplied item as a major release of its decentralized networking project; no release notes or announcement text were included, so shipped capabilities and compatibility are unspecified. Hacker News commenters identify the 1.0 line as a Rust rewrite of Ian Clarke&\#x27;s original Freenet, whose older Java implementation was renamed Hyphanet, and describe it as a WebAssembly-based platform. The supplied discussion does not establish whether the release provides strong anonymity.

hackernews · theanonymousone · Dec 25, 18:01 · [Discussion](https://news.ycombinator.com/item?id=51052051)

**「Background」** The name Freenet now refers to a second-generation project: in 2023 Ian Clarke launched a from-scratch Rust redesign that positioned Freenet as a decentralized application platform rather than a file-sharing network. The original Java Freenet was spun off as Hyphanet, while the newer Locutus project was rebranded Freenet after more than a year of debate, so the 1.0 release belongs to the newer codebase rather than the older network.

**「Impact」** One macOS commenter reported that \`freenet service uninstall\` and closing the Mac app left Freenet running, and that removal required manually deleting root-owned symlinks; users evaluating the release should account for cleanup and privilege implications.

**「Community Discussion」** hn\_submit argued that without strong anonymity Freenet has essentially no unique selling point versus the conventional internet. spankalee praised the WebAssembly-based platform but criticized the lack of a shared ABI across Wasm hosts, saying this makes toolchain support harder.

<details><summary>References</summary>
<ul>
<li><a href="https://freenet.org/about/people/ian-clarke/">Ian Clarke | Freenet</a></li>
<li><a href="https://freenet.org/about/history/">Freenet&#x27;s History</a></li>

</ul>
</details>

**Tags**: `#Freenet`, `#peer-to-peer`, `#privacy`, `#Rust`, `#WebAssembly`

---

<a id="item-tech-news-4"></a>
### [The Grug Brained Developer essay revisited on Hacker News](https://grugbrain.dev/) ⭐️ 7.0/10

The Grug Brained Developer, a 2022 essay advocating simplicity and explicit code as defenses against complexity, is being revisited in a Hacker News discussion. The essay is aimed at working programmers, urging them to avoid unnecessary abstraction and favor straightforward implementations. The discussion adds a notable counterpoint: spaghetti code can also result from too little abstraction rather than too much.

hackernews · tosh · Dec 25, 13:35 · [Discussion](https://news.ycombinator.com/item?id=51049398)

**「Background」** The Grug Brained Developer is a humorous web essay published in 2022 in the voice of a fictional caveman programmer who says he has &quot;program many long year&quot; and remains &quot;mostly still confused,&quot; collecting his lessons into a short, digestible page aimed at younger developers. Its premise is that complexity is the enemy of software, and that the advice is delivered through a joke format rather than a formal argument.

**「Community discussion」** Commenters broadly endorsed the essay&\#x27;s simplicity message, with one calling it the first thing junior programmers should read, while vnorilo argued that spaghetti codebases often reflect too little abstraction and architecture, not too much. Another commenter, sean\_the\_geek, emphasized the expression complexity principle and asked juniors to consider whoever will maintain their code five years later.

<details><summary>References</summary>
<ul>
<li><a href="https://grugbrain.dev/">The Grug Brained Developer</a></li>
<li><a href="https://isaacadjei.me/consumed/articles/the-grug-brained-developer">Consumed | The Grug Brained Developer | Isaac Adjei</a></li>

</ul>
</details>

**Tags**: `#software-engineering`, `#code-complexity`, `#programming-practices`, `#developer-education`, `#hacker-news`

---

<a id="item-tech-news-5"></a>
### [Japan Digital Agency: Unauthorized Access May Expose Data of 300,000 People](https://www.digital.go.jp/press/20261225_01) ⭐️ 7.0/10

Japan’s Digital Agency says its Mynaportal online application system and incorporation one-stop service were accessed without authorization, potentially exposing names, addresses, and other personal data belonging to about 300,000 people. The possible exposure includes My Number identifiers for roughly 9,000 people and account numbers for about 11,000, the agency said on December 25. It detected the anomaly on December 19 and suspended the affected services that day; no secondary damage has been confirmed, and the agency aims to restore the services as early as possible in January. The figures may change as the investigation continues.

telegram · zaihuapd · Dec 25, 09:10

**「Background」** Mynaportal is the Digital Agency&\#x27;s online window for administrative procedures, used to access services such as electronic applications and the one-stop incorporation service for businesses. According to Japanese press reports, the two systems affected were reachable through Mynaportal, and Digital Minister Furukawa described the possible exposure as around 300,000 people&\#x27;s personal information, including roughly 9,000 My Number identifiers.

**「Impact」** The two government services remain unavailable while the agency investigates, so users cannot complete applications through Mynaportal or the incorporation one-stop service until the targeted early-January restoration. The approximately 9,000 people whose My Number identifiers and 11,000 whose account numbers may have been exposed need to watch for possible misuse of those identifiers.

<details><summary>References</summary>
<ul>
<li><a href="https://news.web.nhk/newsweb/na/nd-20261225de97443">マイナポータル不正アクセス 約30万人分 情報漏えいか | NHKニュース</a></li>
<li><a href="https://www.itmedia.co.jp/enterprise/articles/2612/25/news090.html">マイナポータル関連システムに不正アクセス、約30万人分漏えいか 中断...</a></li>

</ul>
</details>

**Tags**: `#网络安全`, `#数据泄露`, `#日本`, `#政府系统`, `#数字身份`

---