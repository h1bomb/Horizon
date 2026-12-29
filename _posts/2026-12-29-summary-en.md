---
layout: default
title: "Horizon Summary: 2026-12-29 (EN)"
date: 2026-12-29
lang: en
---

> From 35 items, 14 important content pieces were selected

---

**Technology News**
1. [OpenSSH 10.7 fixes many security bugs, starts post-quantum response](#item-tech-news-1) ⭐️ 9.0/10
2. [Linux man-pages project halts maintenance over lack of funding](#item-tech-news-2) ⭐️ 8.0/10
3. [China&\#x27;s first AI law draft submitted for NPC review](#item-tech-news-3) ⭐️ 8.0/10
4. [Ansible Galaxy Registry Breached; Verify Downloads Since December 7](#item-tech-news-4) ⭐️ 7.0/10
5. [Morris Worm’s Original Source Code Recovered After 38 Years](#item-tech-news-5) ⭐️ 7.0/10
6. [Starlink Terminal Hack Talk Reports Same-Day SpaceX Fix](#item-tech-news-6) ⭐️ 7.0/10
7. [Open-source browser claymation tool built on Three.js](#item-tech-news-7) ⭐️ 7.0/10
8. [China Reports Windows Trojan Targeting AI Development Environments](#item-tech-news-8) ⭐️ 7.0/10
9. [Critical Cacti Flaw Allows Unauthenticated Admin Creation Under Specific nginx Configs](#item-tech-news-9) ⭐️ 7.0/10
10. [Google prototypes Rust rewrite of Chrome&\#x27;s top interface](#item-tech-news-10) ⭐️ 7.0/10
11. [Moore Threads announces KUAE 3.0 100,000-GPU cluster for 10T+ parameter training](#item-tech-news-11) ⭐️ 7.0/10

**Technology Blog**
1. [MAGI-2 Day-0 Support in vLLM-Omni: Serving a 482B MoE Diffusion Model](#item-tech-blog-1) ⭐️ 7.0/10
2. [vime v0.4.0: Faster, Reliable RL Training](#item-tech-blog-2) ⭐️ 7.0/10

**Financial News**
1. [CNBC&\#x27;s 2026 in six charts: record S&amp;P 500, a correction, and two Fed rate hikes](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenSSH 10.7 fixes many security bugs, starts post-quantum response](https://www.openssh.org/releasenotes.html) ⭐️ 9.0/10

OpenSSH 10.7 has been released with an &quot;unprecedented&quot; number of bug fixes, some with security impact, and with the project&\#x27;s initial response to growing uncertainty about classical cryptography—especially finite-field and elliptic-curve cryptography in 256-bit prime fields. The release notes say that in the 2.5 months between OpenSSH 10.6 and 10.7, more changes were committed than in all of 2025. The supplied excerpt does not list the individual fixes or the specific cryptographic changes.

hackernews · hellcow · Dec 28, 13:41 · [Discussion](https://news.ycombinator.com/item?id=51087429)

**「Background」** OpenSSH 10.7 follows version 10.6 and is presented by the project as its first response to growing uncertainty around classical Finite Field and 256-bit prime-field elliptic-curve cryptography. Post-quantum cryptography is the broader effort to develop algorithms intended to remain secure against quantum attacks, providing the context for that shift.

**「Impact」** Administrators should treat OpenSSH 10.7 as a security-relevant upgrade rather than a routine update, because the release explicitly says some fixes have security impact. The excerpt does not identify which vulnerabilities or configurations are affected, so prioritizing the update requires checking the full release notes.

**「Community discussion」** One commenter welcomed the move away from compression at this layer as overdue, arguing it violated separation of concerns and had cryptographic downsides, while another linked Ubuntu 24.04 LTS post-quantum preview PPAs that include an openssh-pq package at 10.6p2. Others asked whether a move back to ECDSA would revive nonce-reuse concerns and what non-obvious operational guidance—such as ensuring VMs use virtio-rng—would apply, and whether a minimal modern-only OpenSSH subset exists for small deployments.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post - quantum cryptography - Wikipedia</a></li>
<li><a href="https://www.openssh.org/txt/release-10.7">openssh .org/txt/ release - 10 . 7</a></li>

</ul>
</details>

**Tags**: `#OpenSSH`, `#security`, `#post-quantum cryptography`, `#cryptography`, `#software release`

---

<a id="item-tech-news-2"></a>
### [Linux man-pages project halts maintenance over lack of funding](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 8.0/10

The Linux man-pages project has stopped being maintained because of a lack of funding, according to a mailing-list announcement posted to LWN. The project provides the canonical documentation for Linux kernel and userspace interfaces such as system calls and procfs. The supplied material does not specify a replacement maintainer, handover plan, or timeline for the pages becoming out of date.

hackernews · LawnGnome · Dec 28, 20:16 · [Discussion](https://news.ycombinator.com/item?id=51093501)

**「Project history」** The Linux man-pages project documents kernel and userspace interfaces such as system calls and procfs; Michael Kerrisk maintained it from 2004 to 2021 before handing it over. By September 2024, a Linux kernel mailing-list thread quoted Alejandro Colomar as saying he had maintained the project voluntarily for the previous four years.

**「Impact」** Developers and users who rely on the pages as reference documentation will no longer receive updates covering new or changed kernel and userspace interfaces, increasing the risk that the documentation drifts from current kernel behavior. Until a successor arrangement appears, they will need to cross-check interface details against the kernel source or other maintained documentation.

**「Community discussion」** Commenters debated whether AI can replace professional documentation work: one argued that technical writers have been hit hard by AI-related layoffs, while another reported that a Claude-assisted documentation project produced useful material mixed with errors and required substantial human guidance. Commenters also noted that Michael Kerrisk maintained the project from 2004 to 2021 before handing it over, and described the latest halt as a major loss.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51093501">Linux man - pages are no longer maintained due to lack of funding</a></li>
<li><a href="https://lkml.org/lkml/2024/9/6/1217">LKML: &quot; Michael Kerrisk (man7.org)&quot;: Re: Linux man - pages project ...</a></li>

</ul>
</details>

**Tags**: `#linux`, `#documentation`, `#open source`, `#maintenance funding`, `#kernel`

---

<a id="item-tech-news-3"></a>
### [China&\#x27;s first AI law draft submitted for NPC review](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

China&\#x27;s draft Artificial Intelligence Law was submitted on December 28 for first review by the Standing Committee of the 14th National People&\#x27;s Congress at its 26th session. The draft has 6 chapters and 81 articles, covering AI development, governance, and international cooperation while leaving institutional room for AI applications across industries. It calls for a coordination mechanism, a safety-risk prevention system covering the full lifecycle, tiered and classified governance, and a dynamically adaptive regulatory system. The draft also specifies legal liability for failing to fulfill safety obligations that cause safety risks or serious consequences. As this was only a first reading of a summary, article-level details have not yet been released.

telegram · zaihuapd · Dec 28, 08:18

**「背景」** According to Xinhua reports cited by Chinese outlets, the draft is positioned as China&\#x27;s foundational, comprehensive legislation for AI, framed around domestic governance needs and global governance capacity-building as well as the principles of self-reliant innovation, application-driven development, ecosystem coordination and openness. Because Dec. 28 marked only the initial deliberation \(初次审议\) at the NPC Standing Committee session, the text still has to go through further review and revision before any adoption.

**「Impact」** The draft&\#x27;s tiered and classified governance plus lifecycle safety obligations indicate that Chinese AI developers and deployers could face risk-based compliance requirements and legal liability, though the specific obligations depend on the final text after further review.

<details><summary>References</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20261228A07VOY00">我国人工智能法草案提请初次审议：共6章81条_腾讯新闻</a></li>
<li><a href="https://news.cctv.com/2026/12/28/ARTIHRWoQyO0oz5pe6TTRxUA261228.shtml">人工智能法草案提请全国人大常委会会议初次审议</a></li>

</ul>
</details>

**Tags**: `#AI regulation`, `#China AI law`, `#AI governance`, `#AI safety`, `#policy`

---

<a id="item-tech-news-4"></a>
### [Ansible Galaxy Registry Breached; Verify Downloads Since December 7](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 7.0/10

Ansible Galaxy, the official registry for Ansible collections and roles, suffered a major breach, with the attack dated to December 7, 2026. Organizations that downloaded collections from Galaxy since then, whether directly or through a mirror or cache, should verify the integrity of those artifacts. The supplied material does not describe the attack mechanism or the full scope of affected packages.

hackernews · geerlingguy · Dec 28, 17:00 · [Discussion](https://news.ycombinator.com/item?id=51090466)

**「About Ansible Galaxy」** Ansible Galaxy is the official registry for Ansible collections and roles, the reusable automation content that users download and incorporate into their environments. Lava&\#x27;s advisory states that on December 26, 2026, it discovered an attacker had exploited a zero-day vulnerability to compromise Galaxy&\#x27;s production infrastructure, raising the risk that malicious updates could be distributed through trusted collections.

**「Action required for affected downloads」** Organizations that downloaded collections from Ansible Galaxy since December 7—directly or through CI/CD pipelines, internal artifact repositories, mirrors, or proxies—should identify those copies and verify their integrity, rather than assuming only the public registry needs checking. Role and collection inventories should include versions, paths, and sources so cached or automatically fetched content can be traced.

**「Defensive Guidance」** One commenter cross-posted a guide on checking which collections and roles are installed along with their versions, paths, sources, and dates, after a previous comment with code snippets was lost. Another commenter warned that package-manager repositories are currently at highest risk, while a third said the incident prompted them to reduce publicly exposed self-hosted services and use a VPN.

<details><summary>References</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>
<li><a href="https://news.ycombinator.com/item?id=51079983">Ansible Galaxy down over 24 hours, no ETA for recovery | Hacker News</a></li>

</ul>
</details>

**Tags**: `#supply chain security`, `#Ansible`, `#open source`, `#security incident`, `#DevOps`

---

<a id="item-tech-news-5"></a>
### [Morris Worm’s Original Source Code Recovered After 38 Years](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 7.0/10

A detailed Stratosphere IPS account describes recovering the Morris Worm’s original source code 38 years after the 1988 incident. The effort is retrospective source-code archaeology rather than a new capability or an independently verified finding. The supplied discussion raises unanswered questions about who held the recovered code, whether worm author Robert Morris was contacted, and how its chain of custody was established.

hackernews · WaluigiBSOD · Dec 28, 22:13 · [Discussion](https://news.ycombinator.com/item?id=51095312)

**「Background」** The Morris Worm was a self-replicating program dated November 2, 1988, that affected VAX computers and SUN-3 workstations running 4.2 and 4.3 Berkeley UNIX. Its original source code had remained unavailable for decades, making this recovery a matter of source-code archaeology rather than a new malware capability.

**「Impact」** Security historians and malware researchers can examine the recovered code for insight into how the 1988 worm was built, but the unresolved provenance questions mean it should be treated as an archival copy rather than an authenticated reference until custody is documented.

**「Community Discussion」** Commenters concentrated on provenance and attribution: one noted that the article’s list of more than 30 people involved in analyzing the worm conspicuously omits Robert Morris and asked whether the author contacted him, while others asked about FOIA requests and who held the archives the author used, given the stated lack of authorization to identify them. Another commenter posted an Internet Archive link to a Morris Worm source-code release.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Morris_worm">Morris worm - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#cybersecurity history`, `#Morris Worm`, `#source code recovery`, `#malware history`, `#internet history`

---

<a id="item-tech-news-6"></a>
### [Starlink Terminal Hack Talk Reports Same-Day SpaceX Fix](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 7.0/10

A 40C3 conference talk documents security research into the Starlink user terminal, with community reports that SpaceX fixed the reported TFTP daemon issue on the same calendar day and later hardened the stack with PAC, MDWE, and seccomp. The supplied item is mainly a link to the talk and its discussion rather than a full technical write-up, so the exploit chain and mitigation details are not independently documented here. Commenters also report a $100,000 payout and that SpaceX flew two students to Redmond to assist with hardening.

hackernews · ersinesen · Dec 28, 13:07 · [Discussion](https://news.ycombinator.com/item?id=51086990)

**「Background」** The research targets the Starlink user terminal, the customer-premises equipment that connects a subscriber site to the satellite network. The discussion identifies the reported flaw as involving a TFTP daemon, a network service that can expose an attack surface when reachable on an embedded device.

**「Community Discussion」** Commenters report that SpaceX fixed the TFTP daemon on the same calendar day as the report, with one adding that it paid $100,000 and flew two students to Redmond to harden the stack with PAC, MDWE, and seccomp. Another commenter asks why the researchers told SpaceX rather than the Ukrainians, while a separate comment points readers to the recording link in the talk description.

**Tags**: `#security research`, `#Starlink`, `#embedded systems`, `#firmware hardening`, `#responsible disclosure`

---

<a id="item-tech-news-7"></a>
### [Open-source browser claymation tool built on Three.js](https://github.com/fournarin/claymation) ⭐️ 7.0/10

Claymation with Three.js is an open-source, browser-based tool for making claymation-style animation, built on Three.js and hosted on GitHub, where it was flagged on Hacker News on December 28, 2026. The project targets an accessible creative workflow rather than a professional animation pipeline. Commenters responded enthusiastically — the item drew 720 points and 121 comments — and the thread included a concrete technical note that in recipe.js, surface marks call pair\(p\[2\], 0\), wasting 12 bits per sample in a format that packs x/y coordinates into 24-bit pairs. Because no project documentation was supplied, the exact rendering approach and feature set beyond the Three.js foundation are not established here.

hackernews · \_doctor\_love · Dec 28, 16:52 · [Discussion](https://news.ycombinator.com/item?id=51090336)

**「Background」** Claymation is an open-source stop-motion clay kit for Three.js, distributed as an agent skill that sculpts scenes from soft shapes, adds thumb marks and tabletop lighting, and animates at 12 poses per second with slight frame-to-frame surface movement. The project is described as free and open source and is intended for stop-motion scenes, loops, web pages, and games.

**「Practical consequence」** As a browser-based, open-source tool, it can be tried without installing anything, and one commenter reported children using it unprompted and then moving on to play with physical clay. For contributors, the reported recipe.js packing issue — 12 wasted bits per surface-mark sample — is a specific, checkable optimization target in the animation format.

**「What commenters said」** Several commenters praised the drawing interface: bensyverson called its UX &\#x27;nothing short of delightful&\#x27; even setting aside AI and coding assistants, and amadeusw described it as non-violent fun that led their kids to real clay. AntonyGarand offered the main critique, arguing the results read as stop-motion in a claymation style rather than true claymation because frames look too perfect and lack the material variation a human would introduce, while MisterTea recounted capturing single frames with a 1990s Creative Video Spigot card as an earlier way to achieve the same effect.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/fournarin/claymation">GitHub - fournarin/claymation: Draw something and it comes ...</a></li>
<li><a href="https://github.com/fournarin/claymation/tree/main">GitHub - fournarin/claymation: An agent skill that makes stop ...</a></li>
<li><a href="https://fournarin.github.io/claymation/">claymation: draw something and it comes alive in clay</a></li>

</ul>
</details>

**Tags**: `#three.js`, `#web graphics`, `#creative tools`, `#stop-motion animation`, `#open source`

---

<a id="item-tech-news-8"></a>
### [China Reports Windows Trojan Targeting AI Development Environments](https://www.chinanews.com.cn/gn/2026/12-28/10755870.shtml) ⭐️ 7.0/10

China&\#x27;s National Computer Virus Emergency Response Center \(CVERC\) and other agencies reported that malware has been found in China targeting Windows-based AI development environments. The trojan masquerades as a Windows system service, uses delayed sleep and anti-debugging techniques to evade detection, and can run seven mining programs across more than 30 cryptocurrencies while consuming CPU and GPU resources. It also steals saved login credentials from AI coding assistants including Claude Code and Cursor IDE, messaging apps such as Telegram and Discord, and 18 browsers, raising the risk of sensitive-information leaks and financial loss. The report is a news summary citing CVERC&\#x27;s technical analysis rather than an independently verified technical study.

telegram · zaihuapd · Dec 28, 06:00

**「Background」** AI coding assistants such as Claude Code and Cursor IDE, along with browsers and messaging clients, keep saved login credentials on the local machine, so a trojan that persists in the background can harvest those stored credentials without needing to break into the AI services themselves. Cryptojacking malware also increasingly looks for hosts with substantial CPU and GPU capacity, which AI development workstations typically provide.

**「Impact」** For developers running AI coding assistants on Windows, a compromise can expose credentials stored in Claude Code, Cursor IDE, Telegram, Discord, and 18 browsers, so affected users should rotate those credentials rather than only removing the mining component. The malware&\#x27;s abuse of CPU and GPU resources can also degrade build or inference performance and add host operating costs.

**Tags**: `#cybersecurity`, `#malware`, `#AI developer tools`, `#credential theft`, `#cryptojacking`

---

<a id="item-tech-news-9"></a>
### [Critical Cacti Flaw Allows Unauthenticated Admin Creation Under Specific nginx Configs](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 7.0/10

Cacti versions 1.2.0 through 1.2.31 are affected by a critical vulnerability, rated CVSS 9.8 and tracked as GHSA-qpc4-4j9q-wc9g, that lets an attacker create a persistent administrator account without authentication. Exploitation depends on an nginx configuration that passes requests to PHP-FPM without first checking whether the requested file exists; researchers reproduced the flaw in a lab and said three configurations block the attack. No fixed release is available yet, no CVE identifier has been assigned, and there are no confirmed in-the-wild attacks, but public proof-of-concept code is already circulating. Recommended mitigations include restricting access to the affected interface, adding a file-existence check to the PHP location block \(or setting cgi.fix\_pathinfo=0\), and auditing existing accounts and SNMP strings for signs of compromise.

telegram · zaihuapd · Dec 28, 13:57

**「Background」** Cacti is a web-based network monitoring application that can be deployed behind nginx and PHP-FPM. The bypass condition arises when nginx forwards PHP requests to PHP-FPM without first checking that the requested file exists; the Cacti advisory tracks this issue as GHSA-qpc4-4j9q-wc9g, and recommended mitigations focus on adding a file-existence check for PHP locations or setting cgi.fix\_pathinfo=0.

**「Impact」** Because no fixed release exists, operators running Cacti 1.2.0–1.2.31 behind nginx/PHP-FPM must either restrict access to the interface or change nginx to check that a requested file exists before handing it to PHP-FPM \(or set cgi.fix\_pathinfo=0\), since the source reports three configurations that block the bypass. With proof-of-concept code already public and the issue tracked as GHSA-qpc4-4j9q-wc9g with no CVE assigned, the advisory also recommends auditing administrator accounts and SNMP strings for unauthorized entries rather than relying on web-server rules alone.

<details><summary>References</summary>
<ul>
<li><a href="https://ethiack.com/info-hub/cve-explained/ghsa-qpc4-4j9q-wc9g">GHSA-qpc4-4j9q-wc9g (Cacti authentication bypass) explained</a></li>
<li><a href="https://github.com/Cacti/cacti/security/advisories/GHSA-qpc4-4j9q-wc9g">Cacti 1.2.31 and develop: a stranger without a login creates ...</a></li>
<li><a href="https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html">Critical Cacti Flaw Lets Attackers Create Admin Accounts Without...</a></li>

</ul>
</details>

**Tags**: `#security vulnerability`, `#Cacti`, `#nginx`, `#PHP-FPM`, `#privilege escalation`

---

<a id="item-tech-news-10"></a>
### [Google prototypes Rust rewrite of Chrome&\#x27;s top interface](https://www.windowslatest.com/2026/12/29/google-engineers-are-rebuilding-chromes-tabs-address-bar-and-toolbar-in-rust-for-windows-11-and-mac-as-google-weighs-rust-against-a-web-based-ui/) ⭐️ 7.0/10

Google engineers have posted two independent, unmerged Chromium prototypes that rewrite Chrome&\#x27;s tabs, address bar, and toolbar in Rust for Windows, macOS, Linux, and ChromeOS, with one submitted on December 18. The toolbar prototype is disabled by default, and Google is separately exploring an HTML, CSS, and TypeScript implementation of the top-level interface. Early tests reportedly show the new tab page taking about 13 to 14 milliseconds longer to appear at startup; the prototypes do not involve Blink or V8, and no product direction has been confirmed.

telegram · zaihuapd · Dec 29, 01:11

**「Background」** Chromium development happens in public code review, which is where the two independent Rust prototypes surfaced before any merge into the browser. Chrome&\#x27;s top UI — tabs, address bar and toolbar — is a separate layer from the rendering engine Blink and the JavaScript engine V8, and the prototypes leave both untouched. Alongside the Rust effort, Google is also evaluating an HTML, CSS and TypeScript implementation of that same top-level interface, so the two approaches are being compared rather than one having been chosen.

**「Impact」** Because both prototypes remain unmerged and the toolbar prototype is disabled by default, Chrome users will see no behavior change yet. For Chromium developers, the reported 13–14 ms new-tab startup slowdown in early testing is the key tradeoff to resolve before a Rust-based top UI could move beyond experimentation.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ondevice-tools.com/articles/chrome-rust-rewrite-toolbar-tabs/">Chrome Rust rewrite: toolbar and tabs tested</a></li>
<li><a href="https://windowsforum.com/news/google-tests-rust-and-webui-for-chromes-toolbar-rust-prototype-starts-slower-on-linux.458902/">Google Tests Rust and WebUI for Chrome’s Toolbar; Rust ...</a></li>

</ul>
</details>

**Tags**: `#Rust`, `#Chrome`, `#Chromium`, `#Browser UI`, `#Performance`

---

<a id="item-tech-news-11"></a>
### [Moore Threads announces KUAE 3.0 100,000-GPU cluster for 10T+ parameter training](https://tech.ifeng.com/c/8zFKuWqdsfW) ⭐️ 7.0/10

At its MUSA Developer Conference on December 29, 2026, Moore Threads announced KUAE 3.0, a 100,000-card supercomputing cluster that it says can support AI training for models above 10 trillion parameters. The vendor lists 240 EFLOPS of AI compute, 25 PB of system memory, 350 PB of storage, a liquid-cooled single-supernode design, more than 95% claimed operational stability, and 185 MW system power. Moore Threads also released a training suite that includes the KUAE Insight diagnostic tool and the SimuMax performance simulator and supports common reinforcement-learning frameworks. No independent benchmarks, delivery schedule, or customer deployments were disclosed.

telegram · zaihuapd · Dec 29, 04:22

**「Background」** Moore Threads&\#x27; KUAE line began in December 2023, when it introduced KUAE in Beijing as a domestic thousand-card platform for billion-parameter model training built on its full-function GPUs. In November 2026 the company released KUAE Training Suite v2.2.0, packaging large-cluster operating experience into standardized tools for ten-thousand-card, trillion-parameter training. KUAE 3.0 scales the same stack to a 100,000-card design whose 10-trillion-parameter support remains a vendor claim rather than a measured result.

**「Impact」** Organizations evaluating the cluster will need independent performance and stability validation before using figures such as 240 EFLOPS and 185 MW as planning assumptions. The bundled KUAE Insight and SimuMax tools address a practical issue at this scale: diagnosing training failures and tuning performance across a very large cluster.

<details><summary>References</summary>
<ul>
<li><a href="https://baike.baidu.com/item/KUAE%EF%BC%88%E5%A4%B8%E5%A8%A5%EF%BC%89%E6%99%BA%E7%AE%97%E4%B8%AD%E5%BF%83/63862920">KUAE（夸娥）智算中心 - 百度百科</a></li>
<li><a href="https://finance.eastmoney.com/a/202611243938306420.html">摩尔线程发布新版本夸娥AI训练套件，国产算力支撑万卡万亿大模型工业...</a></li>

</ul>
</details>

**Tags**: `#AI infrastructure`, `#GPU clusters`, `#Moore Threads`, `#large-scale training`, `#MUSA ecosystem`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [MAGI-2 Day-0 Support in vLLM-Omni: Serving a 482B MoE Diffusion Model](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 7.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** vLLM-Omni added day-0 support for Sand.ai’s MAGI-2, a 482B-parameter diffusion transformer that denoises video and stereo audio jointly; 463.86B parameters are routed experts, so memory and communication dominate serving.

**「Solution」** The team shards the 36 MoE layers by routing head: each token uses 16 independent top-8 routers over 256-expert banks, and with eight-way Ulysses each GPU owns two heads and all 512 experts. Projecting before expert selection and reducing after a second all-to-all limits each exchange to one 512-value vector per head per token per direction—the local tensor moves from \[T/8,16,512\] to \[T,2,512\]—so eight active experts per head do not enlarge the payload; FlashInfer then batches GEMMs by expert with FP32 accumulation. On eight B300s, BF16-to-NVFP4 routed experts cut peak PyTorch allocation from 173.42 to 89.41 GiB \(48.4%\) while one 16-step run went from 113.36 to 111.58 s and RGB error rose from 1.44 to 7.23; MXFP8 landed at 114.73 GiB and 2.37 error, and audio and lip-sync were not scored. On B200, 22 resident layers cut transfer 43.6% but shortened the 40-layer step only 0.9% while adding 608.7 ms of initial copy. Sol-Attn reports up to 3.55× operator-level attention speedup while keeping audio, text and reference blocks dense, but the authors flag single-run timings and confounded GPU-count comparisons.

**「Takeaway」** Head-sharded MHL-MoE with fixed-size per-head all-to-all exchanges can make a 482B joint video-audio diffusion model serveable, with routed-expert quantization buying roughly half the peak memory; the authors’ evidence supports memory savings more strongly than speedups and leaves audio quality unresolved.

**Tags**: `#MoE inference`, `#diffusion models`, `#quantization NVFP4/MXFP8`, `#all-to-all communication`, `#weight offloading`

---

<a id="item-tech-blog-2"></a>
### [vime v0.4.0: Faster, Reliable RL Training](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 7.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** As reinforcement-learning policies evolve, rollout engines must continually receive updated weights. When training and generation overlap, long responses can span multiple weight updates and force recomputation, while growing clusters make request scheduling and weight synchronization bottlenecks.

**「Solution」** vime v0.4.0 introduces distributed fully async rollout: Ray workers schedule, score, and filter samples in parallel while a global scheduler assembles training batches. With PipelineRL, vLLM pauses decoding during weight synchronization and retains request state and KV cache, allowing generation to resume without recomputing the prefix. On 2×16 NPUs with Qwen3.5-35B-A3B, the team reports rollout time per step fell 15.15% \(451.65 s to 383.24 s\) and end-to-end throughput rose 19.22%. For disaggregated deployments, sparse delta synchronization snapshots Megatron weight shards after the initial sync, compares them bit for bit, and transfers only changed values and indices. On Qwen3-30B-A3B, this reduced average payload by 99.33% \(56.87 GiB to 0.38 GiB\) and synchronization time by 60.2% \(31.63 s to 12.58 s\), with tests confirming identical tokens and log probabilities to a full checkpoint. Online DSpark and EAGLE3 draft models adapt as the policy changes, yielding a reported 2.02× rollout speedup and 1.21× full-step speedup for DSpark. For reliability, Weight Checker zeros target weights before the first sync so stale values cannot hide a missed transfer, then compares checksums; Trace Replay and recovery features help diagnose train-rollout mismatches and resume interrupted jobs. Native Ascend NPU support and ROCm fixes broaden hardware coverage.

**「Takeaway」** The authors argue that efficient RL training depends as much on scheduling, synchronization, and consistency diagnostics as on model throughput, and that a common accelerator interface can bring the same workflow to NVIDIA, Ascend, and AMD hardware.

**Tags**: `#RL training`, `#distributed systems`, `#speculative decoding`, `#weight synchronization`, `#benchmarking`

---

## Financial News

<a id="item-finance-news-1"></a>
### [CNBC&\#x27;s 2026 in six charts: record S&amp;P 500, a correction, and two Fed rate hikes](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html) ⭐️ 7.0/10

CNBC&\#x27;s year-end review of 2026 markets describes an S&amp;P 500 that climbed to a record closing high of 7,818.93 on Oct. 6 before falling into a correction in November, as enthusiasm for AI stocks cooled and Nvidia slid 24% for the year through Dec. 24. The review also notes the Federal Reserve raised its benchmark overnight lending rate twice after Kevin Warsh became chair, ending the year at a range of 4.00% to 4.25%.

rss · CNBC Finance · Dec 28, 17:31

**「Background」** The September increase was the Fed&\#x27;s first rate hike since 2023, reversing the easing that preceded it; Chairman Kevin Warsh, who took over in May, said at the December meeting that &quot;inflation is too high, and it&\#x27;s our job to bring it down.&quot;

**「Impact」** The Fed&\#x27;s hikes mean higher borrowing costs for U.S. households and businesses, while the Iran war&\#x27;s disruption to oil shipping lifted gasoline to $3.35 a gallon by Christmas Eve, still 50 cents above a year earlier, according to AAA.

<details><summary>References</summary>
<ul>
<li><a href="https://www.reuters.com/business/fed-poised-unveil-rate-hike-updated-policymaker-projections-2026-12-09/">Fed raises rates, sees more hikes coming; Warsh says ...</a></li>

</ul>
</details>

**Tags**: `#markets`, `#AI`, `#Federal Reserve`, `#oil`, `#Nvidia`

---