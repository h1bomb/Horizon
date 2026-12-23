---
layout: default
title: "Horizon Summary: 2026-12-23 (EN)"
date: 2026-12-23
lang: en
---

> From 41 items, 10 important content pieces were selected

---

**Technology News**
1. [SGLang v1.0.1 adds model support and PyTorch 2.15](#item-tech-news-1) ⭐️ 8.0/10
2. [Samba patches CVSS 9.8 unauthenticated memory-disclosure flaw](#item-tech-news-2) ⭐️ 8.0/10
3. [OpenWrt 25.12.7 fixes 13-year-old uhttpd root command flaw](#item-tech-news-3) ⭐️ 8.0/10
4. [Mistral Launches Discovery, a Frontier-AI Program for Scientists](#item-tech-news-4) ⭐️ 7.0/10
5. [Aurora Beta Brings Linux to Apple Silicon M1–M6](#item-tech-news-5) ⭐️ 7.0/10
6. [Anthropic&\#x27;s crypto-notes: Claude&\#x27;s cryptographic lower-bound attempts](#item-tech-news-6) ⭐️ 7.0/10
7. [Git 2.98 speeds large-repo pushes and adds history squash](#item-tech-news-7) ⭐️ 7.0/10
8. [MiniMax partners with four Chinese EDA firms; M4 completes million-gate design](#item-tech-news-8) ⭐️ 7.0/10

**Financial News**
1. [US Congress passes &\#x27;Death Bets Act&\#x27; barring prediction markets from bets on death and war](#item-finance-news-1) ⭐️ 7.0/10
2. [S&amp;P cuts Nvidia&\#x27;s long-term credit rating to AA- with negative outlook](#item-finance-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [SGLang v1.0.1 adds model support and PyTorch 2.15](https://github.com/sgl-project/sglang/releases/tag/v1.0.1) ⭐️ 8.0/10

SGLang v1.0.1 has been released with 2,256 pull requests from 485 contributors, adding support for models including Qwen4-35B-A3B, Mistral-Large-4, Nemotron 3.5, and diffusion and VLA models. The release moves SGLang to PyTorch 2.15 for CUDA 13.4 and adds capabilities including \`--training-free-loop\` for re-running middle layers without retraining, \`nvfp4\_online\` quantization for dense models, and direct loading of community GGUF and ComfyUI FP8 files for image and video models. The release notes also report benchmark gains—for example, 1.8x–2.2x throughput for Muse Spark Open on 8x H200 in multi-turn agent workloads—but these are vendor claims rather than independently measured results.

github · Fridge003 · Dec 22, 05:08

**「Background」** SGLang is an open-source inference and serving framework covering LLM, VLM, diffusion, VLA, and reranking models. Version 1.0.1 changes the runtime baseline to PyTorch 2.15 for CUDA 13.4 and splits Docker images by platform and release channel, so users upgrading from earlier layouts need to adjust their install or pull commands.

**「Impact」** Operators upgrading must install with \`--prerelease=allow\` and the PyTorch cu134 extra index, and they must update scripts for the revised Docker Hub layout: AMD images moved to \`lmsysorg/sglang-rocm\`, Intel GPU images to \`lmsysorg/sglang-xpu\`, and CPU images to \`lmsysorg/sglang-cpu\`, while nightly builds are now published in separate \`-nightly\` repositories.

**Tags**: `#LLM inference`, `#open source`, `#model support`, `#release notes`, `#AI infrastructure`

---

<a id="item-tech-news-2"></a>
### [Samba patches CVSS 9.8 unauthenticated memory-disclosure flaw](https://www.samba.org/samba/security/CVE-2026-125632.html) ⭐️ 8.0/10

Samba released versions 4.25.4, 4.24.11, and 4.23.15 to fix CVE-2026-125632, a CVSS 9.8 vulnerability affecting all releases since 3.4.0. An unauthenticated attacker can read up to 8 KiB of server memory per request, potentially exposing password hashes and enabling domain-controller compromise. Samba warns that passwords leaked before patching remain valid, so administrators who suspect compromise should change affected passwords; setting “restrict anonymous = 2” only blocks anonymous attacks, not other unauthenticated attack paths described by the advisory.

telegram · zaihuapd · Dec 22, 06:31

**「RPC service context」** The flaw lies in Samba&\#x27;s svcctl RPC service, specifically its QueryServiceStatusEx handler. Since Samba 4.16.0, svcctl has been served by the rpcd\_classic process, which runs as root and handles multiple RPC services and clients concurrently, so a memory-disclosure bug in that service can expose sensitive server memory to remote callers.

**「Required action」** Administrators should upgrade to Samba 4.25.4, 4.24.11, or 4.23.15 and rotate potentially exposed passwords, because credentials stolen before patching remain valid; domain controllers and servers reachable from untrusted networks warrant priority. Setting \`restrict anonymous = 2\` only blocks anonymous exploitation and is not a substitute for patching, while the vulnerable svcctl \`QueryServiceStatusEx\` call lets a client choose a reply buffer of up to 8192 bytes.

<details><summary>References</summary>
<ul>
<li><a href="https://www.samba.org/samba/security/CVE-2026-125632.html">Samba - Security Announcement Archive</a></li>
<li><a href="https://metascan.ru/blog/cve-2026-125632-samba-rpc">CVE - 2026 - 125632 — раскрытие памяти Samba через... | METASCAN</a></li>
<li><a href="https://www.samba.org/samba/security/CVE-2026-125632.html">Samba - Security Announcement Archive</a></li>
<li><a href="https://metascan.ru/blog/cve-2026-125632-samba-rpc">CVE - 2026 - 125632 — раскрытие памяти Samba через... | METASCAN</a></li>

</ul>
</details>

**Tags**: `#Samba`, `#security vulnerability`, `#CVE-2026-125632`, `#credential theft`, `#domain controller`

---

<a id="item-tech-news-3"></a>
### [OpenWrt 25.12.7 fixes 13-year-old uhttpd root command flaw](https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html) ⭐️ 8.0/10

OpenWrt released version 25.12.7, fixing a CVSS 9.8 vulnerability in uhttpd that lets anyone who can reach the router&\#x27;s web interface execute commands as root without logging in. The project said the affected code dates back to 2013 and that all versions with uhttpd-mod-ubus are affected. The default firewall does not expose the service to the internet, so an attacker must be on a network that can reach the web interface, and root execution was demonstrated only on one build; OpenWrt 24.10 is no longer supported and has no dedicated fix.

telegram · zaihuapd · Dec 22, 11:40

**「Background」** uhttpd is the OpenWrt web server that serves LuCI, the router administration interface, and LuCI communicates through the ubus JSON-RPC endpoint at /ubus. The 25.12.7 release notes identify the flaw as heap corruption in that endpoint’s list method and note the reporter demonstrated root command execution on 25.12.6; the oss-security announcement adds that the release also fixes vulnerabilities in components including dnsmasq, odhcpd, busybox, hostapd, and procd.

**「Impact」** Administrators running builds with uhttpd-mod-ubus should upgrade to 25.12.7; those on the unsupported 24.10 branch have no dedicated patch and must otherwise limit access to the web interface. Because exploitation requires network reachability, keeping the service off untrusted networks and restricting management access are the practical mitigations.

<details><summary>References</summary>
<ul>
<li><a href="https://openwrt.org/releases/25.12/notes-25.12.7">[ OpenWrt Wiki] OpenWrt 25 . 12 . 7 - Service Release - 21. December...</a></li>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/21/1">oss-security - OpenWRT : uhttpd pre-auth RCE etc. prior to 25 . 12 . 7</a></li>

</ul>
</details>

**Tags**: `#OpenWrt`, `#security vulnerability`, `#routers`, `#uhttpd`, `#remote code execution`

---

<a id="item-tech-news-4"></a>
### [Mistral Launches Discovery, a Frontier-AI Program for Scientists](https://mistral.ai/news/mistral-discovery/) ⭐️ 7.0/10

Mistral announced Mistral Discovery, a frontier-AI-for-science initiative with academic and industry partners; a commenter quoting the announcement names CNRS, INRIA, universities, CERN, ASML and Samsung. The stated approach is to lay the groundwork for new research tools across science and industry while letting partners&\#x27; hardest problems feed back into Mistral&\#x27;s research. The supplied material gives no model specifications, benchmarks, access terms or timeline, so the announcement&\#x27;s concrete deliverables remain unclear.

hackernews · notfried · Dec 22, 15:58 · [Discussion](https://news.ycombinator.com/item?id=51008586)

**「Background」** Comparable science-focused frontier-model programs already exist: OpenAI&\#x27;s Voyager gives selected companies and researchers access to new AI capabilities for longstanding problems, launched alongside the GPT-Ada model \[tool-3-1\]\[tool-3-3\]. Mistral Discovery is framed as a research team advancing scientific discovery through open, sovereign, frontier models \[tool-2-1\].

**「Community reaction」** Commenters compared Discovery with OpenAI&\#x27;s Voyager program, with one calling the main difference public perception and trust and saying it remains to be seen how either effort pans out. Others praised Mistral&\#x27;s position as an open\(ish\)-weight alternative outside the US and Chinese camps, and reported favorable impressions of a &quot;new nano release&quot; while anticipating larger Mistral 5 models.

<details><summary>References</summary>
<ul>
<li><a href="https://mistral.ai/news/mistral-discovery/">Mistral Discovery : Open Science Research Team | Mistral</a></li>
<li><a href="https://openai.com/index/voyager/">Introducing OpenAI Voyager | OpenAI</a></li>
<li><a href="https://www.testingcatalog.com/openai-launches-voyager-program-with-new-gpt-ada-model/">OpenAI launches Voyager program with new GPT-Ada model</a></li>

</ul>
</details>

**Tags**: `#Mistral AI`, `#AI for Science`, `#Open-Weight LLMs`, `#Research Partnerships`, `#Small Language Models`

---

<a id="item-tech-news-5"></a>
### [Aurora Beta Brings Linux to Apple Silicon M1–M6](https://aurorasilicon.org/) ⭐️ 7.0/10

Aurora has announced a beta release that it presents as bringing Linux support to Apple Silicon Macs spanning M1 through M6. The supplied materials contain no technical details beyond that scope; early commenters report largely daily-driver-ready use on several M1, M4, and M5 machines, while one M6 Mac Mini user describes the experience as workable but not painless and improving quickly.

hackernews · jgoyvaerts · Dec 22, 13:38 · [Discussion](https://news.ycombinator.com/item?id=51006486)

**「Background」** The Aurora Silicon project supplies Linux installers and adapts the kernel and drivers for Apple Silicon Mac hardware, including display, speakers, and Wi-Fi support. Its public beta is built on the Asahi Linux project and installs Linux alongside macOS without a virtual machine, providing the native installation path behind the expanded M1–M6 support.

**「Impact」** For Mac owners who want Linux, the beta makes several M1–M5 machines plausible daily-driver candidates, but the thread&\#x27;s reports are anecdotal and point to model-specific caveats, including weaker M3 gaming performance and a less-than-painless M6 Mac Mini setup.

**「Community discussion」** Commenters disagree over the Omarchy base: one says they will not touch anything based on Omarchy and will wait for forks with M5 support, while another credits Omarchy with raising hardware-support expectations for Linux ARM and criticizes Asahi Linux for disallowing LLM-written code.

<details><summary>References</summary>
<ul>
<li><a href="https://aurorasilicon.org/">Aurora Silicon | Linux and Windows on Apple Silicon</a></li>
<li><a href="https://www.macrumors.com/2026/12/22/linux-beta-supports-macbook-neo-and-m6/">New Linux Beta Supports MacBook Neo and M 6 Macs - MacRumors</a></li>

</ul>
</details>

**Tags**: `#Linux`, `#Apple Silicon`, `#open source`, `#hardware support`, `#beta release`

---

<a id="item-tech-news-6"></a>
### [Anthropic&\#x27;s crypto-notes: Claude&\#x27;s cryptographic lower-bound attempts](https://github.com/anthropics/crypto-notes) ⭐️ 7.0/10

Anthropic&\#x27;s crypto-notes repository collects Claude&\#x27;s attempts to establish verifiable lower bounds for cryptographic functions. The notes include a theorem stating that for some c &gt; 0 and all large n, there is a public-key encryption scheme that takes n gates to use and more than n\(log n\)^c gates to break. The repository explicitly acknowledges that this example is too weak for cryptography, making it a research note rather than a practical encryption scheme.

hackernews · madars · Dec 22, 19:56 · [Discussion](https://news.ycombinator.com/item?id=51012335)

**「Context」** Cryptographic schemes rest on unproven assumptions: current constructions lack verified lower bounds showing that breaking them requires a given amount of computational work. The repository describes its contents as rough notes and working ideas presented &quot;as is&quot; without warranty, and external reports say Anthropic published 222 Claude-authored notes on Dec. 22, 2026 without an accompanying announcement or blog post.

**「Impact」** Because the demonstrated bound is acknowledged as too weak for cryptography, practitioners should not cite it as a security guarantee or rely on it to justify a deployed public-key encryption scheme.

**「Community discussion」** Commenters focused on making the notes navigable: madars said the included index was bare and used Gemini to build a searchable full-text index, while alexcarterhq shared a summary of 187 of 221 notes labeled &quot;6.3 Astra.&quot; Another commenter asked whether Claude refuses to summarize the material, with no answer shown.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/anthropics/crypto-notes">GitHub - anthropics/ crypto - notes · GitHub</a></li>
<li><a href="https://news.bitcoin.com/market-updates/anthropics-claude-ignites-bitcoin-and-zcash-rally-with-quantum-research/">Anthropic ’s Claude Ignites Bitcoin and Zcash Rally With Quantum...</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#AI research`, `#Claude`, `#formal verification`, `#lower bounds`

---

<a id="item-tech-news-7"></a>
### [Git 2.98 speeds large-repo pushes and adds history squash](https://blog.github.com/open-source/git/highlights-from-git-2-98/) ⭐️ 7.0/10

Git 2.98 is out with faster pushes to large repositories, better performance for repositories that share objects through alternates, and a new squash subcommand in git history. The release contains 707 non-merge commits. The version number jumps from 2.56.1 to 2.98 to signal that Git 3.0 is approaching: under the current plan, 3.0 will follow 2.99 and make SHA-256 and reftable the defaults for new repositories, while building from source will require Rust; no release date has been set.

telegram · zaihuapd · Dec 22, 05:53

**「Background」** Git&\#x27;s 2.x line has usually advanced by single minor versions, so the leap from 2.56.1 to 2.98 is intended to signal that the next milestone is 3.0 rather than another routine 2.x update. A CIT Forum summary of the release reports 707 non-merge commits from 161 contributors and dates it to December 21.

**「Impact」** Users working with large repositories or sharing objects through alternates get the performance improvements in 2.98, while organizations that build Git from source should account for the planned Rust requirement when preparing for 3.0, even though no date is set.

<details><summary>References</summary>
<ul>
<li><a href="https://citforum.ru/news/49708/">Git 2 . 98 ускорил push в крупных репозиториях и добавил git ...</a></li>

</ul>
</details>

**Tags**: `#Git`, `#release`, `#open source`, `#performance`, `#SHA-256`

---

<a id="item-tech-news-8"></a>
### [MiniMax partners with four Chinese EDA firms; M4 completes million-gate design](https://mp.weixin.qq.com/s/L3OVsCe4ocYAH7yqVM5isg) ⭐️ 7.0/10

MiniMax said on December 22 that it has formed strategic partnerships with four Chinese EDA vendors—Huada Jiutian \(华大九天\), Empyrean Technology \(概伦电子\), Hongxin Weina \(鸿芯微纳\), and Xpeedic \(芯和半导体\)—covering chip-design agents, analog and digital design, and packaging. The company also claimed that its M4 model, invoking seven domestic EDA tools, completed the full flow for a million-gate accelerator from RTL to a 55 nm layout and passed FPGA verification. MiniMax has not taped out or signed off the design in silicon, and the announcement provides few technical details or independent validation.

telegram · zaihuapd · Dec 22, 10:15

**「Background」** EDA covers the chain from RTL design and synthesis through place-and-route to physical layout, and in normal production a complete flow still requires foundry tapeout and signoff; FPGA validation can test logic behavior but does not substitute for that step. ITHome&\#x27;s report on the same announcement gives the accelerator&\#x27;s reported design parameters: a 55 nm CMOS implementation with about 4.275 million logic gates and a 12.05 mm² layout, verified on two FPGA platforms using 49.2 million test vectors.

**「Validation gap」** Design organizations should treat the result as a pre-silicon demonstration rather than a production-ready flow until silicon signoff and independent benchmarks are available; MiniMax did not disclose general availability, the model&\#x27;s specific contribution to the flow, or comparisons with conventional EDA methods.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ithome.com/1/045/673.htm">MiniMax 与四家 国 产 EDA ...</a></li>

</ul>
</details>

**Tags**: `#AI for EDA`, `#芯片设计自动化`, `#大模型应用`, `#国产EDA`, `#半导体`

---

## Financial News

<a id="item-finance-news-1"></a>
### [US Congress passes &\#x27;Death Bets Act&\#x27; barring prediction markets from bets on death and war](https://www.bbc.co.uk/news/articles/c6y88941pj2vo) ⭐️ 7.0/10

The US Congress passed the &quot;Death Bets Act&quot; on December 21, barring federally regulated prediction markets such as Kalshi and Polymarket from offering contracts on death, terrorism, assassination, war and US military action. The ban applies to firms overseen by the Commodity Futures Trading Commission \(CFTC\), which already had authority to halt bets deemed contrary to the public interest.

telegram · zaihuapd · Dec 22, 10:32

**「Background」** The Senate passed its version of the bill on Nov. 19 by voice vote, before the Dec. 21 passage reported by the BBC. Existing law already lets the CFTC block contracts deemed contrary to the public interest, and the new measure would explicitly bar contracts on terrorism, assassination, war and US military action.

**「Impact」** The platforms named, Kalshi and Polymarket — both regulated by the CFTC — would have to stop offering contracts on death, terrorism, assassination, war and US military operations, and the bill now goes to President Trump for signature.

<details><summary>References</summary>
<ul>
<li><a href="https://next100xgems.io/news/death-bets-act-senate-s4035-kalshi-polymarket-what-it-bans">Senate passes DEATH BETS Act : bars war and death contracts</a></li>
<li><a href="https://cointelegraph.com/news/us-congress-passes-bill-to-ban-prediction-market-bets-war-death">US Congress Approves DEATH BETS Act Targeting Prediction ...</a></li>

</ul>
</details>

**Tags**: `#prediction markets`, `#regulation`, `#CFTC`, `#US Congress`, `#Kalshi/Polymarket`

---

<a id="item-finance-news-2"></a>
### [S&amp;P cuts Nvidia&\#x27;s long-term credit rating to AA- with negative outlook](https://www.spglobal.com/ratings/en/regulatory/article/-/view/type/HTML/id/3679945) ⭐️ 7.0/10

On Dec. 22, S&amp;P Global Ratings cut Nvidia&\#x27;s long-term issuer credit rating by one notch, from AA to AA-, and assigned a negative outlook, citing material weaknesses in internal controls, insufficient executive oversight and ongoing investigations. S&amp;P said Nvidia&\#x27;s business and financial fundamentals remain strong, but that potential export-control violations carry a credit downside risk; Nvidia shares closed down 4.6% the same day.

telegram · zaihuapd · Dec 23, 01:43

**「Background」** S&amp;P&\#x27;s AA rating sits in its second-highest band, below only AAA, and AA- remains a high investment-grade rating one notch lower; a negative outlook means a further downgrade is possible. Nvidia had already faced federal and state investigations into export compliance, management conduct and internal controls, according to Investing.com.

**「Who is affected」** Holders of Nvidia debt and the company&\#x27;s future borrowing face greater credit risk, since S&amp;P said a further downgrade is possible if the investigations show serious damage to its reputation or business prospects.

<details><summary>References</summary>
<ul>
<li><a href="https://www.investing.com/news/stock-market-news/sp-downgrades-nvidia-by-one-notch-amid-governance-concerns-export-scrutiny-5100827">S &amp; P downgrades Nvidia by one notch amid governance concerns...</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#credit rating`, `#S&amp;P Global`, `#corporate governance`, `#export controls`

---