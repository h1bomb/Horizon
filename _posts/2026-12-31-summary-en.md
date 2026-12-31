---
layout: default
title: "Horizon Summary: 2026-12-31 (EN)"
date: 2026-12-31
lang: en
---

> From 35 items, 14 important content pieces were selected

---

**Technology News**
1. [Five US agencies urge faster post-quantum migration, NIST sets 2027 ban](#item-tech-news-1) ⭐️ 8.0/10
2. [NIST Crypto Transition Page Draws Discussion of Post-Quantum Timelines and RSA/ECC Deprecation](#item-tech-news-2) ⭐️ 7.0/10
3. [Down the USB-C Rabbit Hole: Cable and Charging Complexity](#item-tech-news-3) ⭐️ 7.0/10
4. [Essay Argues Cryptography Culture Overapplies Crypto and Harms Usability](#item-tech-news-4) ⭐️ 7.0/10
5. [Ladybird independent browser engine ships Windows alpha](#item-tech-news-5) ⭐️ 7.0/10
6. [Terminal emulators fingerprinted via crafted escape sequences and timing](#item-tech-news-6) ⭐️ 7.0/10
7. [Xiaomi Releases Xiaomi-Robotics-2 With Claims of 20-Hour Factory Operation](#item-tech-news-7) ⭐️ 7.0/10
8. [China Sets First Mandatory L2 Driving Assistance Standard for 2027](#item-tech-news-8) ⭐️ 7.0/10
9. [SpaceX Reportedly Used Anthropic Models to Train Grok, Prompting Access Cutoff](#item-tech-news-9) ⭐️ 7.0/10
10. [Open-source UEFI tool reportedly unlocks disabled RTX 40-series CUDA cores](#item-tech-news-10) ⭐️ 7.0/10

**Financial News**
1. [Fed Minutes Signal More Rate Hikes Ahead, Some Open to Larger Moves](#item-finance-news-1) ⭐️ 9.0/10
2. [China&\#x27;s Market Regulator Issues Ten Rules Curbing Food Delivery Subsidy Practices](#item-finance-news-2) ⭐️ 8.0/10
3. [China&\#x27;s Industry and Market Regulators Review Payment Terms at BYD, Seres and Other Suppliers](#item-finance-news-3) ⭐️ 7.0/10
4. [三星据报向苹果提出移动 DRAM 涨价约 30%](#item-finance-news-4) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Five US agencies urge faster post-quantum migration, NIST sets 2027 ban](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) ⭐️ 8.0/10

Five U.S. government agencies, including the NSA, issued a joint statement on December 30 urging accelerated migration to post-quantum cryptography, while NIST updated its guidance the same day. The guidance says elliptic-curve algorithms smaller than 384 bits are deprecated now and prohibited after December 31, 2027; it names DSA, deprecated Diffie-Hellman groups, pairing-based cryptography, P-256 and Ed25519, with the first three described as most vulnerable and requiring immediate mitigation. It also says RSA and other algorithms will be deprecated after the end of 2028 and are planned to be fully prohibited after the end of 2032.

telegram · zaihuapd · Dec 31, 01:54

**「Background」** The Dec. 30 notice is explicitly a follow-up to an earlier U.S. government joint statement on post-quantum cryptography, according to the NSA release and contemporaneous coverage. That earlier statement set out the government’s initial determination, while this follow-up adds more specific algorithm classes and the 2027 and later prohibition dates.

**「Migration impact」** Organizations following the guidance will need to inventory P-256 and Ed25519 uses in certificates, code signing, and device identities and plan replacements before the Dec. 31, 2027 prohibition. Because NIST&\#x27;s transition guidance identifies HSMs and TPMs as key-storage and cryptographic-processing dependencies, devices with fixed algorithm support may require firmware updates or hardware replacement.

**「Community discussion」** Hacker News commenters disagreed over whether the statement was a rehash: one said it adds much more specific guidance at the level of algorithm classes and individual algorithms, while another called it the same announcement with greater urgency. A separate commenter questioned how the changes would affect FIPS encryption requirements under NIST 800-171 and CMMC 2.0.

<details><summary>References</summary>
<ul>
<li>US Government Issues Accelerated Post Quantum Migration Plans</li>
<li>USG Follow-Up Joint Statement on Post-Quantum Cryptography &gt; National Security Agency/Central Security Service &gt; Press Release View</li>
<li><a href="https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf">Transition to Post - Quantum Cryptography Standards</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#NIST`, `#cybersecurity policy`, `#cryptographic migration`, `#software engineering`

---

<a id="item-tech-news-2"></a>
### [NIST Crypto Transition Page Draws Discussion of Post-Quantum Timelines and RSA/ECC Deprecation](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 7.0/10

NIST&\#x27;s Cryptographic Algorithm Transitions project page collects guidance on moving from RSA and elliptic-curve cryptography to post-quantum algorithms. Hacker News commenters focused on the migration timelines, with one citing a deprecation after December 31, 2028 for RSA and elliptic-curve cryptography on P-384 and larger curves, and another describing new, aggressive deadlines to become fully post-quantum rather than merely moving to larger curves. Commenters also said the page offered little new detail beyond guidance from the previous month, and the item provides no independent confirmation of the specific timeline.

hackernews · jacobedawson · Dec 30, 22:47 · [Discussion](https://news.ycombinator.com/item?id=51125724)

**「Context」** Post-quantum migration means moving systems off public-key algorithms whose security would be broken by a sufficiently capable quantum computer. NIST’s transition project gathers its migration and deprecation timelines in one place; the current page states that after December 31, 2028, other quantum-vulnerable public-key algorithms such as RSA and elliptic-curve cryptography on P-384 and larger curves are deprecated.

**「Impact」** Organizations planning long-lived SSH keys, certificates, or JWTs should treat the commenter-cited December 31, 2028 deprecation of RSA and ECC on P-384 and larger curves as a migration checkpoint, but the discussion does not establish which post-quantum algorithms NIST recommends for those specific uses.

**「Community Discussion」** Several commenters questioned the timeline: one called a 2028 deprecation date too distant for fast-moving cryptographic risk, while another speculated that a more concrete NIST announcement would come in mid-January and that the current page adds little beyond last month&\#x27;s guidance. A separate participant asked for concrete SSH-key and JWT recommendations, and one speculated that a classical attack on 256-bit elliptic curves—not quantum computing—was driving the transition; those are opinions rather than confirmed facts.

<details><summary>References</summary>
<ul>
<li>Transition Timelines - Cryptographic Algorithm Transitions | CSRC | CSRC</li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#NIST standards`, `#cybersecurity`, `#cryptographic migration`, `#RSA/ECC deprecation`

---

<a id="item-tech-news-3"></a>
### [Down the USB-C Rabbit Hole: Cable and Charging Complexity](https://chuck.is/usb-c/) ⭐️ 7.0/10

A technical deep-dive titled “Down the USB-C rabbit hole” explores the hidden complexity of USB-C cable capabilities and noncompliant charging behavior. No article text was supplied with the item, so its specific tests and conclusions are not available here; the accompanying community thread focuses on diagnostic tools and workarounds for devices that fail to charge as expected.

hackernews · speckx · Dec 30, 17:21 · [Discussion](https://news.ycombinator.com/item?id=51121362)

**「CC-pin detection」** A USB-C power source relies on the cable&\#x27;s Configuration Channel \(CC\) pins to detect a connected device before supplying power. Devices that lack the required 5.1 kΩ pull-down resistors on those pins may receive no power from a compliant USB-C-to-USB-C charger, while a USB-A-to-USB-C cable can still work because the USB-A port supplies 5 V without that negotiation.

**「Impact」** Commenters report that users trying to standardize on USB-C may still need a USB-A-to-USB-C cable as a fallback for devices that will not charge from PD-compliant chargers, and they point to macOS and Linux tools for identifying a cable’s actual capabilities after it is plugged in.

**「Community discussion」** Commenters disagree about whether USB-C has delivered on its promise: one argues that complexity was pushed “one level deeper,” replacing obvious physical incompatibility with silent failures, while another reports that many inexpensive USB-C devices will not charge from PD-compliant chargers because of resistor configuration and recommends carrying a short USB-A-to-USB-C cable as a workaround. Others highlight diagnostic tools such as whatcable for macOS and usbeehive/usbee for Linux, and ask whether a public compliance registry exists.

<details><summary>References</summary>
<ul>
<li><a href="https://plugable.com/blogs/news/understanding-usb-c-charging-issues">Why Some USB-C Cables Won&#x27;t Charge Your Device (and the Fix)</a></li>
<li><a href="https://blog.adafruit.com/2025/03/12/usb-c-fixer-for-missing-cc-pins/">USB-C “Fixer” for Missing CC Pins - Adafruit Industries USB-C Power Delivery Explained: Voltages, CC Pins &amp; 5.1k USB C CC Resistor Fixer Case - cdn-learn.adafruit.com USB Type-C Pinout: Why Are 5.1KΩ Pull-Down Resistors Needed? All About USB-C: Resistors And Emarkers - Hackaday</a></li>

</ul>
</details>

**Tags**: `#USB-C`, `#hardware standards`, `#power delivery`, `#cables`, `#technical deep-dive`

---

<a id="item-tech-news-4"></a>
### [Essay Argues Cryptography Culture Overapplies Crypto and Harms Usability](https://www.metzdowd.com/pipermail/cryptography/2026-December/039869.html) ⭐️ 7.0/10

A cryptography mailing-list essay argues that security engineering tends to over-apply cryptography and prioritize theoretical threat models over usability, prompting broad debate on Hacker News. The supplied account presents the piece as opinion critique rather than a new technical capability, protocol change, or measured result. Only the essay&\#x27;s title and a brief analysis summary were provided, so its specific examples and evidence could not be independently checked.

hackernews · upofadown · Dec 30, 21:55 · [Discussion](https://news.ycombinator.com/item?id=51125003)

**「Background」** Cryptography is the practice of securing communication or data against adversarial behavior, and security engineering typically begins by defining a threat model: the specific adversary and attack the design must withstand. The essay was posted to the metzdowd.com Cryptography Mailing List, a long-running forum for cryptographic design and policy debate, and its argument is that practitioners often apply cryptographic mechanisms to threats that are theoretically interesting but unlikely or low-value in practice, at the cost of usability.

**「Community Discussion」** Commenters disputed the premise from several angles: some argued that weak, obscurity-like security is often adequate against opportunistic attackers, while others said cryptography is a last-resort tool whose practitioners adopt a beats-all-comers threat model. A recurring complaint was that measures such as short session expiries, enforced 2FA, complex password rules, and restrictive passkey attestation sacrifice usability for narrow attack vectors; another commenter cited weak DKIM keys as evidence that deployed cryptographic checks may go unattacked when they protect little of value.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Cryptography">Cryptography - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#security usability`, `#threat modeling`, `#passkeys`, `#community discussion`

---

<a id="item-tech-news-5"></a>
### [Ladybird independent browser engine ships Windows alpha](https://ladybird.org/posts/windows-alpha/) ⭐️ 7.0/10

Ladybird, an independent open-source browser engine, has published an alpha build for Windows, extending the project&\#x27;s platform support to a second major desktop operating system alongside its previous targets. The announcement post carries few technical specifics — no minimum Windows version, download details, or list of known limitations — and the release is explicitly an alpha, so it is not yet a dependable daily browser. The project&\#x27;s stated positioning, as echoed in the thread, is a from-scratch engine without default search deals or other user monetization.

hackernews · frabjoused · Dec 30, 16:50 · [Discussion](https://news.ycombinator.com/item?id=51120999)

**「Background」** Ladybird is an open-source browser engine developed by the nonprofit Ladybird Browser Initiative and licensed under the BSD 2-Clause License. Before this release, its alpha builds were available for macOS and Linux; the Windows alpha starts with version 2026.53.0.

**「Impact」** Windows users can now run Ladybird&\#x27;s alpha natively, giving developers seeking a non-Chromium renderer a cross-platform target for early embedding tests. Because the project still labels these builds alpha, it is not yet a drop-in replacement for production browsing or embedding.

**「Community discussion」** Commenters praised Ladybird&\#x27;s suitability for embedding — one developer reported using it as a render backend in a terminal graphics framework, citing its small runtime, APIs, and license, and predicted non-Chromium Electron/Tauri-style shells built on it — while others described first-hand trials, apparently on macOS rather than Windows, finding some canvas-heavy sites and a WebAssembly instrument slightly slower than Chrome but memory dropping back promptly after heavy tabs were closed. Several noted that the browser made no outbound requests on first launch and that Firefox-signed uBlock Origin builds can be installed, though these are individual user reports rather than benchmarks or vendor claims.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Ladybird_%28web_browser%29">Ladybird (web browser ) - Wikipedia</a></li>
<li><a href="https://ladybird.org/posts/windows-alpha/">Ladybird is now available for Windows - Ladybird</a></li>
<li><a href="https://ladybird.org/">Ladybird is a truly independent web browser , backed by a non -profit.</a></li>

</ul>
</details>

**Tags**: `#browser-engines`, `#open-source`, `#Ladybird`, `#Windows`, `#web-platform`

---

<a id="item-tech-news-6"></a>
### [Terminal emulators fingerprinted via crafted escape sequences and timing](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

A conference talk examines how terminal emulators can be fingerprinted and induced to leak information through carefully crafted escape sequences and timing side channels. The exposure is concentrated in terminal and TUI security rather than broad industry change. Community discussion adds related terminal-identification techniques, including Unicode width measurements and cursor-position report latency.

hackernews · ryan-c · Dec 30, 13:37 · [Discussion](https://news.ycombinator.com/item?id=51118740)

**「Terminal escape-sequence history」** Terminal escape sequences have a long history of security problems: PK Safe ANSI blocked keyboard-remapping attacks in the 1990s, and HD Moore&\#x27;s 2003 paper documented command injection through window-title answerbacks. Modern terminal emulators inherit decades of compatibility behavior, including answerback sequences that can report terminal identity and other state, which this talk probes for information leaks rather than code execution.

**「Impact」** For terminal and TUI developers, the practical concern is that an application able to send escape sequences may be able to probe the emulator&\#x27;s identity or environment, so defenses must account for query responses and their timing rather than only visible output.

**「Community discussion」** One commenter describes years of work on terminal identification using Unicode width measurements and the latency of automatic cursor-position reports, and another asks whether the talk&\#x27;s fingerprinting code will be released. A further commenter argues that automatic detection of color or escape-sequence support is unreliable and undesirable, favoring explicit user choice instead.

<details><summary>References</summary>
<ul>
<li><a href="https://events.ccc.de/congress/2026/hub/event/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color/">[40c3] Fingerprinting the Terminally Online: Lies, Damned ...</a></li>
<li><a href="https://zeli.app/story/51118740">Your Terminal Emulator Can Leak · 49 HN comments | Zeli</a></li>

</ul>
</details>

**Tags**: `#terminal emulators`, `#fingerprinting`, `#security`, `#privacy`, `#escape sequences`

---

<a id="item-tech-news-7"></a>
### [Xiaomi Releases Xiaomi-Robotics-2 With Claims of 20-Hour Factory Operation](https://t.cj.sina.com.cn/articles/view/5953466493/162dab07d06101j00g) ⭐️ 7.0/10

Xiaomi announced Xiaomi-Robotics-2, an embodied AI model it calls China&\#x27;s first &quot;out-of-the-box&quot; model for real-world scenarios, claiming 78.1% average task progress and 54.2% success across 48 open-task benchmarks. At its car factory&\#x27;s bin-unpacking station, the model drove two robots for 20 continuous hours and folded 3,294 bins, according to Xiaomi. The company also claimed that fine-tuning with one-fifth of the data matched the previous generation trained on the full dataset, and said it plans to open-source the model and offer an API. These are vendor claims without published technical detail or independent verification.

telegram · zaihuapd · Dec 30, 11:40

**「Background」** Xiaomi positions Xiaomi-Robotics-2 as a successor to an earlier generation of its embodied model; the company claims the new version matches the previous generation&\#x27;s full-data fine-tuning performance using only one-fifth of the fine-tuning data. The reported results come from Xiaomi&\#x27;s own evaluation on the 48-task Loco-Mani Arena benchmark, and the company says it plans to open-source the model and provide an API, so the results have not yet been independently reproduced.

**「Impact」** Because no technical details or independent results are provided, robotics teams evaluating the model cannot yet validate the benchmark or 20-hour factory claims and would need to reproduce them, while the open-source release and API remain announced plans rather than available capabilities.

<details><summary>References</summary>
<ul>
<li>国内首个“真实场景开箱即用”的具身模型：小米发布 Xiaomi-Robotics-2，汽车产线连续打工 20 小时，还能自己叠衣服_游戏新闻_17173.com中国游戏门户站</li>
<li>国内首个“真实场景开箱即用”的具身模型：小米发布 Xiaomi-Robotics-2，汽车产线连续打工 20 小时，还能自己叠衣服 · 资讯</li>

</ul>
</details>

**Tags**: `#embodied AI`, `#robotics`, `#Xiaomi`, `#model release`, `#manufacturing automation`

---

<a id="item-tech-news-8"></a>
### [China Sets First Mandatory L2 Driving Assistance Standard for 2027](https://www.cs.com.cn/ssgs/cj2020/2026/12/30/detail_2026123010062992.html) ⭐️ 7.0/10

China&\#x27;s State Administration for Market Regulation announced on December 30 that the mandatory national standard GB 47955—2026, “Safety Requirements for Combined Driving Assistance Systems of Intelligent Connected Vehicles,” will take effect on January 1, 2027. It is the country&\#x27;s first mandatory national standard for L2 combined driving assistance and divides functions into three categories: basic single-lane, basic multi-lane, and navigation driving assistance. The standard specifies requirements for driver-state monitoring, human-machine interaction, and the boundary of responsibility between driver and system, and its test scenarios include typical Chinese road situations such as construction-zone recognition and response and roundabout passage. It also sets data-recording requirements.

telegram · zaihuapd · Dec 30, 13:38

**「Background」** The standard was not newly drafted in December: MIIT organized and centralized GB 47955—2026, which SAMR and the Standardization Administration approved and released on June 27, 2026, with implementation planned for January 1, 2027. Reporting on the release said newly type-approved models must comply from that date, while already-approved models in production have until January 1, 2028, and accident-data-recording requirements are deferred by one year.

**「Impact」** Automakers offering L2 combined driving assistance functions in China will need their systems to meet the standard&\#x27;s requirements—including driver-state monitoring, human-machine interaction, specified test scenarios, and data recording—when it becomes effective on January 1, 2027.

<details><summary>References</summary>
<ul>
<li><a href="https://www.miit.gov.cn/jgsj/zbys/qcgy/art/2026/art_7bcb480b0db5432f8542157a9fc12841.html">《智能网联汽车 组合驾驶辅助系统安全要求》强制性国家标准正式发布</a></li>
<li><a href="https://news.qq.com/rain/a/20260701A07LSK00">GB 47955-2026正式发布！我国首部L2组合驾驶辅助系统强制性国家标准来...</a></li>

</ul>
</details>

**Tags**: `#autonomous driving`, `#safety standards`, `#automotive software`, `#China regulation`, `#L2 ADAS`

---

<a id="item-tech-news-9"></a>
### [SpaceX Reportedly Used Anthropic Models to Train Grok, Prompting Access Cutoff](https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html) ⭐️ 7.0/10

According to a New York Times report relayed via Telegram, SpaceX engineers secretly used Anthropic AI models to train the Grok chatbot, prompting Anthropic executives to object. SpaceX then cut off employee access to Anthropic models and paused a Grok training project involving hundreds of employees, with Tesla engineers&\#x27; access also cut off at the same time. Days later, Tesla&\#x27;s access and that of some SpaceX engineers was restored, but SpaceX staff involved in Grok training were permanently cut off, the report says; the account is secondhand and does not specify which models were used.

telegram · zaihuapd · Dec 30, 15:59

**「Context」** The Anthropic models at issue are Claude, a commercial AI system; training one model using another is commonly called distillation, the characterization ZeroHedge attached to the Times report. Bloomberg reported that Musk said SpaceX and Anthropic had resolved their differences over access to Anthropic&\#x27;s models while disputing the Times account.

**「Enforcement and terms-of-use risk」** Anthropic&\#x27;s usage policy bars using its model outputs to train AI models without prior authorization, and its terms of service and business terms prohibit using the services to build or train competing models. For organizations running model-development programs, the practical consequence is that access can be revoked at the account level: per the report, SpaceX permanently cut off the engineers involved in Grok training while restoring access for others, including Tesla, within days. Teams planning any training work that touches Anthropic outputs should secure written authorization beforehand rather than assume API access permits it.

<details><summary>References</summary>
<ul>
<li><a href="https://www.zerohedge.com/technology/spacex-accused-training-grok-claude-self-policing-report">&#x27;To Be Clear, I Cut Them Off &#x27;: Musk Slams NYT After... | ZeroHedge</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-30/spacex-and-tesla-lose-anthropic-access-after-covertly-lifting-models-nyt">Elon Musk Says SpaceX ’s Anthropic Access Restored... - Bloomberg</a></li>
<li><a href="https://infro.io/blog/distillation-terms-of-service-model-outputs">Can you train on AI outputs? What provider terms say</a></li>
<li><a href="https://smartscope.blog/en/blog/claude-training-ai-models-under-anthropics-terms-service-2026/">Claude: Training AI Models Under Anthropic &#x27;s Terms of Service and...</a></li>
<li><a href="https://www.linkedin.com/pulse/license-distill-law-distillation-where-anthropic-goes-sabina-beleuz-s8cse">License to Distill: The Law of Distillation and Where Anthropic Goes...</a></li>

</ul>
</details>

**Tags**: `#Anthropic`, `#Grok`, `#AI training`, `#model access`, `#AI policy`

---

<a id="item-tech-news-10"></a>
### [Open-source UEFI tool reportedly unlocks disabled RTX 40-series CUDA cores](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

An open-source UEFI tool, nv-uefi-unlocker, reportedly enables disabled CUDA cores on several RTX 40-series GPUs by modifying temporary registers during UEFI startup, without hardware modification or a VBIOS flash. Community tests cited by the report claim a 20% core-count increase on the RTX 4050 mobile to 3,072 cores and a 13% benchmark gain, an RTX 4080 configuration matching the 4080 Super, and 16,896 cores on the RTX 4090. The tool cannot bypass physical fusing, leaves VRAM unchanged, and requires changing Secure Boot settings; the source recommends it only for advanced hardware enthusiasts. The report says power cycling restores the factory state.

telegram · zaihuapd · Dec 31, 00:00

**「Background」** NVIDIA&\#x27;s cut-down GeForce models ship with some compute units disabled, and re-enabling them has traditionally involved VBIOS flashing or hardware modification. The nv-uefi-unlocker instead runs as a UEFI pre-driver payload that modifies GPU state before the Windows or Linux driver loads, without flashing the VBIOS, according to its GitHub release notes and independent coverage.

**「Impact」** Affected users can test higher compute-core counts without permanently modifying the card, but they must change Secure Boot settings and rerun the UEFI-stage modification after a power cycle because the change is temporary. The gains remain limited to unlocked compute units: unchanged memory specifications and physically fused-off resources prevent the modification from fully replicating a higher-tier card.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/physicsdolphin/nv-uefi-unlocker/releases">Releases · physicsdolphin/nv-uefi-unlocker · GitHub</a></li>
<li><a href="https://innovative-production.jp/en/news/nv-uefi-unlocker-rtx40-cuda-cores-4080-super-4050-guide">nv-uefi-unlocker Re-Enables RTX 40 CUDA Cores Without Flashing</a></li>

</ul>
</details>

**Tags**: `#GPU modding`, `#UEFI`, `#NVIDIA RTX 40`, `#open source hardware`, `#performance unlocking`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Fed Minutes Signal More Rate Hikes Ahead, Some Open to Larger Moves](https://www.cnbc.com/2026/12/30/fed-officials-see-more-rate-hikes-ahead-with-some-open-to-bigger-moves-minutes-show.html) ⭐️ 9.0/10

Minutes from the Federal Reserve&\#x27;s Dec. 8-9 meeting showed almost all officials expected further interest rate increases under their baseline outlooks, with a couple saying a 50-basis-point move had some merit and could become appropriate if inflation failed to show convincing progress toward 2%. The committee&\#x27;s estimate of the neutral rate — the level that neither restricts nor boosts growth — was raised to 3.4%, up 0.2 percentage point from September, as officials described inflation as broad-based and said progress toward the 2% target had stalled.

rss · CNBC Finance · Dec 30, 19:43

**「Background」** The minutes describe the Fed&\#x27;s Dec. 8-9 meeting, at which officials unanimously raised the benchmark federal funds rate by a quarter percentage point — the second such hike of 2026 — to a range of 4%-4.25%.

**「Who faces higher costs」** Households and businesses carrying variable-rate debt, such as credit cards and adjustable-rate loans, face further increases in borrowing costs, with markets pricing roughly 80% odds of another quarter-point Fed hike in January on top of the December move to 4%-4.25%.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/09/fed-rate-decision-december-2026-live-updates.html">Fed interest rate decision December 2026: Live updates - CNBC</a></li>
<li><a href="https://www.mexc.com/learn/article/january-2027-fed-rate-hike-odds">January 2027 Fed Rate Hike : What the 80% Odds Leave Out</a></li>

</ul>
</details>

**Tags**: `#Federal Reserve`, `#monetary policy`, `#interest rates`, `#inflation`, `#FOMC minutes`

---

<a id="item-finance-news-2"></a>
### [China&\#x27;s Market Regulator Issues Ten Rules Curbing Food Delivery Subsidy Practices](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 8.0/10

China&\#x27;s State Administration for Market Regulation published ten rules on December 30 barring food delivery platforms from forcing merchants or riders to join subsidy promotions or bear their costs. Platforms must publicly disclose subsidy terms — amount, type and start and end dates — at least seven days in advance, and the regulator said long-term, large-scale subsidies used to exclude competition are prohibited.

telegram · zaihuapd · Dec 30, 12:53

**「Background」** The rules finalize a draft the regulator issued for public comment on June 17, 2026, with feedback open until July 17, after it said subsidy wars had driven &quot;irrational competition&quot; in the sector. Meituan, Taobao Shangou and JD.com&\#x27;s delivery businesses publicly backed the draft, which was drawn up under China&\#x27;s anti-monopoly, anti-unfair-competition, pricing and e-commerce laws.

**「Impact」** The rules shift the cost of delivery promotions back onto the platforms, so restaurant owners and riders can refuse to fund discounts while platform operators must either absorb the subsidy costs themselves or scale back the large promotional campaigns the regulator says hurt merchants, riders and consumers.

<details><summary>References</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20260617A09B2100">news.qq.com/rain/a/20260617A09B2100</a></li>
<li><a href="https://news.dayoo.com/society/202606/17/140000_54971031.htm">news.dayoo.com/society/202606/17/140000_54971031.htm</a></li>
<li><a href="https://paper.people.com.cn/rmrb/pc/content/202606/18/content_30163765.html">我国将 规 范 外 卖 平 台 补 贴 行 为</a></li>
<li><a href="https://www.cnfin.com/gs-lb/detail/20261230/4516045_1.html">市场监管总局关于发布外卖平台补贴行为规范十条的公告 - 中国金融信息...</a></li>
<li><a href="https://news.qq.com/rain/a/20261230A0HXSH00">外卖补贴“十条”落地！平台不得强制商家骑手承担补贴成本</a></li>

</ul>
</details>

**Tags**: `#regulation`, `#China`, `#food delivery`, `#platform economy`, `#competition policy`

---

<a id="item-finance-news-3"></a>
### [China&\#x27;s Industry and Market Regulators Review Payment Terms at BYD, Seres and Other Suppliers](https://www.cls.cn/detail/2577259) ⭐️ 7.0/10

China&\#x27;s Ministry of Industry and Information Technology \(MIIT\) and the State Administration for Market Regulation sent third-party experts to conduct on-site reviews of payment terms at BYD, Seres, SAIC, Sunwoda and CALB, which are expected to cover payment methods, management mechanisms and actual payment cycles. MIIT said it will next establish a supervision and inspection mechanism with other departments to normalize oversight of accounts payable, assessing payment practices at automakers and power battery companies through company reporting, task-force verification, expert evaluation and public disclosure.

telegram · zaihuapd · Dec 30, 10:01

**「Background」** The reviews are meant to enforce China&\#x27;s Regulations on Ensuring Payments to Small and Medium-sized Enterprises, revised in March 2025, which require large companies to pay SME suppliers within 60 days of delivery unless a contract sets a different, reasonable term.

**「Who is affected」** Suppliers selling parts and materials to BYD, Seres, SAIC and the battery makers are the group directly affected, since the time it takes to be paid decides how much cash they must tie up in inventory and production.

<details><summary>References</summary>
<ul>
<li>保障中小企业款项支付条例【2025-03-17】</li>
<li>保障中小企业款项支付条例（中华人民共和国国务院令 第802号）</li>
<li>保障中小企业款项支付条例 --时政--人民网</li>
<li><a href="https://finance.sina.com.cn/tech/digi/2025-08-12/doc-infksqyi8991902.shtml">央视曝光 车 企 承诺 60 ...</a></li>

</ul>
</details>

**Tags**: `#China auto industry`, `#supply chain payments`, `#regulatory oversight`, `#SME financing`, `#battery sector`

---

<a id="item-finance-news-4"></a>
### [三星据报向苹果提出移动 DRAM 涨价约 30%](https://en.sedaily.com/article/20132686) ⭐️ 7.0/10

据《首尔经济日报》报道，三星已向苹果提出将移动 DRAM 价格上调约 30%，苹果据悉已接受这一要求。该报道还预计，2027 年第一季度移动 DRAM 合约价环比最高涨 21%（其中 LPDDR4X 4GB 涨 21%、LPDDR5X 12GB 涨 13%），而同期 NAND 闪存价格下跌，UFS 3.1 256GB 跌 8%、eMMC 5.1 16GB 跌 16%。

telegram · zaihuapd · Dec 31, 00:47

**「Background」** Memory makers have been shifting production capacity toward high-bandwidth memory \(HBM\) and server DDR5 chips used in AI data centers, which has tightened the supply of mobile DRAM. According to ETNews, Samsung had already raised DRAM prices by roughly 100% in the first quarter, 30% in the second and 20% in the third.

**「Impact」** Smartphone and other device makers that buy mobile DRAM — Apple reportedly among them — face higher memory costs, because suppliers are shifting capacity toward AI-related HBM and server DDR5 chips, while buyers of general-purpose NAND are seeing the opposite trend of oversupply.

<details><summary>References</summary>
<ul>
<li><a href="https://www.trendforce.com/news/2026/12/08/news-samsung-reportedly-raises-4q-dram-prices-by-around-20-qoq-with-hbm-and-server-dram-leading-gains/">[News] Samsung Reportedly Raises 4Q DRAM Prices by Around 20...</a></li>
<li><a href="https://www.trendforce.com/presscenter/news/20260730-13158.html">Diverging Memory Market Outlook in 2027 as DRAM Supply ...</a></li>
<li><a href="https://www.trendforce.com/research/download/RP260727PO">Global Memory Supply-Demand Divergence: Analyzing 2027 DRAM ...</a></li>

</ul>
</details>

**Tags**: `#mobile DRAM`, `#memory pricing`, `#Samsung`, `#Apple`, `#NAND`

---