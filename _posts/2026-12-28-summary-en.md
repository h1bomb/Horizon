---
layout: default
title: "Horizon Summary: 2026-12-28 (EN)"
date: 2026-12-28
lang: en
---

> From 29 items, 6 important content pieces were selected

---

**Technology News**
1. [Asahi Linux 7.4 report details Apple Silicon reverse-engineering work](#item-tech-news-1) ⭐️ 8.0/10
2. [Trump declines to sign chip export bill but lets it become law](#item-tech-news-2) ⭐️ 8.0/10
3. [Collision Attacks Reach 38 Steps of Reduced-Round SHA-512](#item-tech-news-3) ⭐️ 7.0/10
4. [Nvidia AI chips use 6–9% of global EUV capacity](#item-tech-news-4) ⭐️ 7.0/10
5. [SK Hynix Starts Early Mass Production of 8-Layer 32 GB HBM4E](#item-tech-news-5) ⭐️ 7.0/10

**Financial News**
1. [China&\#x27;s Industrial Profits Up 14.8% in First 11 Months of 2026](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Asahi Linux 7.4 report details Apple Silicon reverse-engineering work](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 8.0/10

Asahi Linux has published its 7.4 progress report, an incremental update focused on reverse-engineering and driver work for Apple Silicon hardware. According to community discussion of the report, its technical sections include a detailed breakdown of Apple&\#x27;s trackpad and Taptic Engine and an account of audio sample-rate handling. The supplied material does not include the report itself, so no specific new hardware support or availability changes can be verified.

hackernews · hjun1052 · Dec 27, 10:13 · [Discussion](https://news.ycombinator.com/item?id=51072336)

**「Context」** Asahi Linux is a community project that reverse-engineers Apple Silicon hardware and upstreams Linux drivers for Macs, a platform Apple does not document for general-purpose OS support. The project publishes progress reports aligned with kernel releases; its Linux 7.4 report says upstreaming continued with patches sent to kernel mailing lists and further changes still in the pipeline.

**「Impact」** For people running Linux on Apple Silicon, the report indicates continued low-level work on input and audio support, but Touch ID remains a gap that at least one commenter cites as a reason to delay installation.

**「Community discussion」** Commenters praised the depth of the write-up, singling out its Taptic Engine explanation and audio sample-rate section as unusually detailed reverse-engineering work. One user said they use Asahi on an M1 Pro with NixOS but will wait to install it on another machine until Touch ID is supported, while another asked how Asahi compares with other Linux-on-Apple-Silicon projects.

<details><summary>References</summary>
<ul>
<li><a href="https://asahilinux.org/2026/12/progress-report-7-4/">Progress Report : Linux 7 . 4 - Asahi Linux</a></li>

</ul>
</details>

**Tags**: `#Asahi Linux`, `#Linux`, `#Apple Silicon`, `#reverse engineering`, `#open source`

---

<a id="item-tech-news-2"></a>
### [Trump declines to sign chip export bill but lets it become law](https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d) ⭐️ 8.0/10

President Trump said he will not sign the 2026 Export Control Modernization Act, calling it unnecessary and harmful to U.S.-China relations, but said he will not veto it, allowing the bill to become law automatically on Jan. 1, 2027, according to a Telegram summary of an AP News report. The bill would codify AI-chip export limits—including total-processing-performance and DRAM-bandwidth thresholds that bar Nvidia Blackwell-class chips—and add chip location-verification requirements, a Commerce Department rule within 60 days to license remote cloud access by entities in countries of concern, and restrictions barring foundries from diverting U.S.-bound capacity to China or shipping more than 50% of a controlled chip model to China and Macau relative to U.S. deliveries. It would also extend controls to allied semiconductor equipment and maintenance, require allied alignment within 150 days with up to 90 more, exempt Samsung and SK Hynix China memory fabs while still requiring annual equipment licenses, cover unauthorized AI model distillation, and raise civil penalties to $1.2 million or four times the transaction value from $300,000, with 15-day congressional notice before licenses are approved. The EU Commission and Dutch government objected to the extraterritorial provisions, and the supplied summary is inconsistent on the date, citing only Jan. 1 in the headline and Jan. 1, 2027 in the text.

telegram · zaihuapd · Dec 28, 01:01

**「Background」** U.S. restrictions on advanced AI chip exports to China had largely rested on Commerce Department regulations, giving the executive branch room to adjust them without new legislation. The Export Controls Modernization Act of 2026 bundles three chip-focused bills and would write those limits into federal statute, adding congressional oversight and restrictions on high-end chipmaking tools.

**「Compliance impact」** Semiconductor equipment vendors and fabs will need to rework compliance around case-by-case licensing: ASML and Tokyo Electron would need licenses to service already-installed tools, and Samsung’s and SK Hynix’s exempted China memory fabs would still need annual equipment permits. Allied governments face a 150-day alignment deadline, extendable by 90 days, after which the U.S. Commerce Department is directed to broaden extraterritorial controls.

<details><summary>References</summary>
<ul>
<li><a href="https://thehill.com/homenews/administration/6303235-trump-refuses-sign-export-controll-bill/">Trump says he will not sign AI chip export bill - The Hill</a></li>

</ul>
</details>

**Tags**: `#semiconductor export controls`, `#AI chips`, `#Nvidia`, `#US-China tech policy`, `#semiconductor supply chain`

---

<a id="item-tech-news-3"></a>
### [Collision Attacks Reach 38 Steps of Reduced-Round SHA-512](https://eprint.iacr.org/2026/3595) ⭐️ 7.0/10

New research extends practical collision attacks on reduced-round SHA-512 to 38 of the algorithm&\#x27;s 80 steps, with the cost of a 38-step collision reported at 2^53.58 compressions \(about 1,479 V100-hours\), down from 2^99. The methods reportedly also apply to reduced-round SHA-256 at 38–39 steps. Full SHA-512 remains unbroken, so this is a cryptanalytic advance against a weakened variant rather than a practical attack on the standard algorithm.

hackernews · quantumauditlab · Dec 27, 11:10 · [Discussion](https://news.ycombinator.com/item?id=51072633)

**「Reduced-round SHA-512」** Collision resistance for SHA-512 is evaluated on step-reduced variants to gauge the remaining security margin. Before this work, practical standard-IV collisions reached 36 steps, while 37-, 38-, and 39-step attacks remained theoretical at costs of 2^75.2, 2^99.0, and about 2^101 compressions, respectively; the new paper moves the practical boundary to 38 steps.

**「Impact」** Users and developers relying on full SHA-512 or SHA-256 have no immediate action to take, because the attacks do not reach the standards&\#x27; full round counts. The result is relevant for evaluating the security margins of reduced-round designs and for tracking how quickly attacks on weakened variants are improving.

**「Community Discussion」** Commenters stressed that 38 of 80 steps is still far from breaking full SHA-512, with one noting that existing attacks already cover 57 rounds. Another highlighted a sharp cost cliff: moving from 38 to 39 steps raises the reported work from 2^53.58 to 2^93.01, while a commenter said the 38-step cost has fallen from 2^99 within the past year and that the methods reportedly extend to SHA-256 at 38–39 steps.

<details><summary>References</summary>
<ul>
<li><a href="https://eprint.iacr.org/2026/3595">New Collision Attacks on SHA-512 - eprint.iacr.org</a></li>
<li><a href="https://quantumauditlab.com/en/articles/sha-512-38-step-collision-attack-explained/">SHA-512 38-Step Collision Attack: Is SHA-512 Broken?</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#SHA-512`, `#collision attacks`, `#reduced-round cryptanalysis`, `#security`

---

<a id="item-tech-news-4"></a>
### [Nvidia AI chips use 6–9% of global EUV capacity](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 7.0/10

Epoch AI estimates that Nvidia&\#x27;s AI chips use 6–9% of worldwide extreme ultraviolet \(EUV\) lithography capacity, up from 1% in 2023. The figure highlights semiconductor manufacturing capacity as a growing constraint on AI compute scaling.

hackernews · acossta · Dec 27, 13:29 · [Discussion](https://news.ycombinator.com/item?id=51073598)

**「Background」** EUV lithography is the leading-edge patterning step for advanced logic and memory, and its capacity is constrained by the limited number of exposure tools and the time each wafer spends in them. ASML&\#x27;s next-generation High-Numerical-Aperture EUV system, shipped to Intel in 2023 and capable of printing 2nm chips, illustrates how capital-intensive and concentrated that tool base is.

**「Impact」** If Nvidia&\#x27;s chips absorb 6–9% of global EUV capacity, additional AI accelerator production must compete for the remaining lithography capacity, making EUV allocation a concrete supply-planning constraint alongside chip design and memory supply.

**「Community discussion」** Commenters focused on supply concentration: one called ASML&\#x27;s position as the sole EUV supplier a vulnerable single point of failure, while another claimed that 50% of EUV capacity goes to high-bandwidth memory for AI data centers and argued that this creates an asymmetrical advantage over startups.

<details><summary>References</summary>
<ul>
<li><a href="https://www.thegatewaypundit.com/2026/12/nvidias-ai-chips-are-made-most-complex-machine/">Incredible Technology: Nvidia ’s AI Chips Are Made By...</a></li>

</ul>
</details>

**Tags**: `#EUV lithography`, `#semiconductors`, `#Nvidia`, `#AI hardware`, `#supply chain`

---

<a id="item-tech-news-5"></a>
### [SK Hynix Starts Early Mass Production of 8-Layer 32 GB HBM4E](https://www.bloomberg.com/news/articles/2026-12-27/sk-hynix-starts-mass-output-of-hbm4e-early-amid-samsung-rivalry) ⭐️ 7.0/10

SK Hynix announced on December 27 that it has completed development of HBM4E and begun mass production ahead of schedule, starting with an 8-layer 32 GB stack built from eight vertically stacked 32 Gb DRAM dies. The product uses sixth-generation 10nm-class DRAM, a 12nm base die, and Advanced MR-MUF packaging, with per-pin speeds above 16 Gbps and more than 20% better energy efficiency than HBM4. The company began sampling a 12-layer 48 GB version in June, and Bloomberg reports the early production comes amid intensifying competition with Samsung Electronics.

telegram · zaihuapd · Dec 27, 06:06

**「背景」** HBM4E 是 SK 海力士对 HBM4 的进一步迭代，每引脚速度超过 16 Gbps，能效比 HBM4 提升逾 20%。该公司此前已在 6 月开始送样 12 层 48 GB 版本；此次提前量产先落在容量较低的八层 32 GB 堆叠上，该版本使用八颗 32 Gb DRAM 裸片，并基于第六代 10 纳米级 DRAM 工艺、12 纳米基底芯片和 Advanced MR-MUF 封装。

**「Supply Impact」** Memory customers and AI accelerator makers such as Nvidia can now source an 8-layer, 32 GB HBM4E stack ahead of Samsung, which was reported to be planning a March production start, giving SK Hynix an early supply lead in next-generation HBM. The 12-layer, 48 GB configuration that SK Hynix began sampling in June is not the first version entering mass production.

<details><summary>References</summary>
<ul>
<li><a href="https://finance.yahoo.com/technology/articles/sk-hynix-begun-mass-production-193702112.html?fr=sycsrp_catchall">SK Hynix Has Begun Mass Production of HBM4E, Before Samsung’s ...</a></li>
<li><a href="https://www.reuters.com/world/asia-pacific/sk-hynix-starts-hbm4e-chip-production-samsung-rivalry-intensifies-2026-12-27/">SK Hynix starts HBM4E chip production as Samsung rivalry ...</a></li>

</ul>
</details>

**Tags**: `#HBM4E`, `#SK Hynix`, `#AI memory`, `#semiconductor manufacturing`, `#memory packaging`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China&\#x27;s Industrial Profits Up 14.8% in First 11 Months of 2026](https://www.peopleapp.com/column/30053859878-500007847075) ⭐️ 7.0/10

China&\#x27;s National Bureau of Statistics said industrial profits rose 14.8% from a year earlier in the first 11 months of 2026 to 7.45 trillion yuan \(about $1.12 trillion\), with profits at electronic equipment manufacturers up 103.1%, which the bureau attributed to continued demand for AI-related equipment. In November alone, industrial profits grew 4.9% year over year.

telegram · zaihuapd · Dec 27, 04:27

**「背景」** 工业利润增速在10月曾加快至20.1%，为5月以来最快，受AI相关电子产品和能源价格上涨提振（IndexBox）。因此，11月4.9%的同比增幅意味着增速放缓至三个月低点（Yahoo Finance）。

<details><summary>References</summary>
<ul>
<li><a href="https://finance.yahoo.com/economy/articles/chinas-industrial-profit-growth-slows-024207349.html">China &#x27;s industrial profit growth slows to 3-month low in November as...</a></li>
<li><a href="https://www.indexbox.io/blog/china-industrial-profits-accelerate-on-ai-and-energy-prices/">China Industrial Profits Accelerate on AI and Energy... - IndexBox</a></li>

</ul>
</details>

**Tags**: `#China economy`, `#industrial profits`, `#electronic equipment`, `#AI hardware demand`, `#macroeconomic data`

---