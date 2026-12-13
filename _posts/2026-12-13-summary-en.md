---
layout: default
title: "Horizon Summary: 2026-12-13 (EN)"
date: 2026-12-13
lang: en
---

> From 25 items, 6 important content pieces were selected

---

**Technology News**
1. [OpenAI math preprint claims abc conjecture proof with Lean formalization](#item-tech-news-1) ⭐️ 9.0/10
2. [MediaTek Wi-Fi AP driver flaws enable WPA2/WPA3 bypass](#item-tech-news-2) ⭐️ 8.0/10
3. [Home Assistant releases critical security update 2026.12.2](#item-tech-news-3) ⭐️ 8.0/10
4. [Mozilla: SECOM Issued 1.01 Million Certificates With Predictable Serial Numbers](#item-tech-news-4) ⭐️ 8.0/10
5. [GPU image matching targets reused figures in Alzheimer&\#x27;s papers](#item-tech-news-5) ⭐️ 7.0/10

**Technology Blog**
1. [Why Software Bugs Are Socially Constructed](#item-tech-blog-1) ⭐️ 6.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenAI math preprint claims abc conjecture proof with Lean formalization](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 9.0/10

OpenAI&\#x27;s math repository has posted a preprint dated December 11, 2026 that claims a proof of the abc conjecture, along with Lean formalizations. Commenters report that the Lean development totals roughly 100,000 lines — about 27,000 for abc and 70,000 for transcendence work — excluding mathlib, and point to related claims in the same batch about the extended Riemann Hypothesis and Schanuel&\#x27;s conjecture. These remain preprint and commenter claims; no peer review or independent verification is presented in the supplied material.

hackernews · asdfologist · Dec 12, 18:11 · [Discussion](https://news.ycombinator.com/item?id=50867875)

**「The conjecture and its Lean proof」** The abc conjecture concerns coprime positive integers a, b, c with a + b = c, and asserts that c is bounded — up to a constant depending on ε — by rad\(abc\)^\(1+ε\), where rad is the product of the distinct primes dividing abc; the preprint&\#x27;s README says it gives an explicit bound of this form and, for rational ε, an algorithm to compute the least such bound. The claimed argument is accompanied by a machine-checkable Lean formalization, and Wikipedia&\#x27;s entry on the conjecture records that this formalization was compiled by Andrew Sutherland but had not been verified by the mathematical community as of December 2026.

**「Verification burden shifts to the Lean code」** The practical consequence is that independent checking has to happen in the Lean development, not the PDF: a commenter reports the accompanying formalization totals roughly 100,000 lines excluding mathlib, about 27,000 lines for the abc material and 70,000 for the transcendence work, so anyone assessing the claim must build that project against its pinned toolchain and audit it for unproved assumptions or axioms. Because the preprint has not been peer reviewed, that formalization is what checkers can actually act on, and it follows the same Lean-based route as Alpöge&\#x27;s formal Riemann hypothesis proof released on 20 November 2026 \[tool-3-1\]\[tool-3-2\].

**「Community discussion」** Commenters highlighted what they described as two distinct Riemann Hypothesis proofs within three weeks, saying the OpenAI batch appears to include an Extended Riemann Hypothesis result separate from Levent Alpöge&\#x27;s earlier GRH proof. One also quoted a note that Alpöge and a colleague used Claude on related Lean problem statements, while another questioned why Alpöge pre-announced results without releasing them.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Abc_conjecture">abc conjecture - Wikipedia</a></li>
<li><a href="https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/README.md">math /preprints /The-abc-conjecture-December-11-2026</a></li>
<li><a href="https://en.wikipedia.org/wiki/Alp%C3%B6ge&#x27;s_proof_of_the_Riemann_hypothesis">Alpöge&#x27;s proof of the Riemann hypothesis - Wikipedia</a></li>
<li><a href="https://www.nytimes.com/2026/11/20/science/anthropic-ai-math-riemann-hypothesis.html">Anthropic Mathematician Claims to Solve Riemann Hypothesis ...</a></li>

</ul>
</details>

**Tags**: `#mathematics`, `#AI-for-math`, `#Lean-formal-verification`, `#number-theory`, `#OpenAI`

---

<a id="item-tech-news-2"></a>
### [MediaTek Wi-Fi AP driver flaws enable WPA2/WPA3 bypass](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 8.0/10

Security researcher Mohammed al-Ramadany reported on December 12 that flaws in MediaTek&\#x27;s mt\_wifi access-point driver allow joining WPA2 or WPA3 networks without a password, demonstrated on a GL.iNet GL-MT6000 router. He also claims the flaws can be used to recover WPA3 session keys or trigger a router reboot before authentication. Firmware he checked had not been fixed, and the report does not identify affected driver versions or a vendor patch timeline.

hackernews · throwaway887228 · Dec 12, 17:42 · [Discussion](https://news.ycombinator.com/item?id=50867581)

**「Background」** WPA3 relies on SAE \(Simultaneous Authentication of Equals\), the handshake meant to keep an attacker from recovering a Wi-Fi password from captured authentication traffic. The reported MediaTek mt\_wifi flaws undermine that model in two ways: one path reuses a stale SAE login associated with an earlier WPA3 client&\#x27;s MAC address, while another completes WPA2/WPA3 authentication after 32 to 40 guesses and then obtains a DHCP lease. The researcher said he tested the attack over the air against a GL.iNet GL-MT6000 running firmware 4.11.4 with mt\_wifi 7.6.7.1.

**「Impact」** For owners of GL-MT6000 and other APs built on the affected mt\_wifi driver, the reported pre-authentication bypass means a WPA2/WPA3 passphrase is not a sufficient defense until MediaTek or the router vendor ships fixed firmware. No patch is identified in the report for the firmware the researcher checked.

**「Community discussion」** Commenters linked the disclosure to similar router-side flaws, citing a Broadcom Wi-Fi stack issue described as an unauthenticated wireless remote-code flaw that received no CVE, and an older WPS bypass that worked even when WPS was disabled. Others emphasized MediaTek&\#x27;s prevalence in APs and OpenWrt hardware, while one GL-MT6000 owner reported separate SSH exposure on the same model.

<details><summary>References</summary>
<ul>
<li>oss-security - MediaTek mt_wifi AP driver: WPA2/WPA3 authentication bypass, SAE key recovery, pre-auth DoS, and more</li>
<li>Researcher discloses MediaTek mt_wifi driver flaws enabling WPA2/WPA3 bypass and SAE key recovery — The Factum</li>

</ul>
</details>

**Tags**: `#security`, `#Wi-Fi`, `#MediaTek`, `#WPA3`, `#vulnerability`

---

<a id="item-tech-news-3"></a>
### [Home Assistant releases critical security update 2026.12.2](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/) ⭐️ 8.0/10

Home Assistant published a critical security update, version 2026.12.2, on December 11, 2026, for users of its open-source home automation platform. The supplied post does not describe the vulnerability, list affected configurations, or state whether all installations are affected; it links to an LWN article and a Trail of Bits post titled “Unpatched critical vulnerabilities in orjson.” Community discussion connects the release to that orjson report, but the supplied source does not confirm the relationship.

hackernews · coryalthoff · Dec 12, 17:04 · [Discussion](https://news.ycombinator.com/item?id=50867211)

**「Background」** Home Assistant&\#x27;s critical release follows the December 10, 2026 disclosure by Trail of Bits and OpenAI researchers of unpatched critical vulnerabilities in orjson, a Python JSON library; the reported flaws could enable code execution and JSON cache poisoning, and both teams independently demonstrated code execution in tests. Commenters on the item linked the Home Assistant update to that disclosure, and the researchers offered migration options including meteorjson.

**「Upgrade requirement」** Home Assistant 2026.12.2 replaces unpatched orjson with meteorjson to close a remote authentication bypass; users on 2026.12.1 or older have Nabu Casa Link remote access disabled until they upgrade, though it can be temporarily re-enabled. Administrators should update to 2026.12.2 or later.

**「Community discussion」** One commenter reported losing all device names after upgrading from 2026.9 on Docker with an external config directory and suspected the naming migration did not cover that setup; another praised Home Assistant’s backup-and-upgrade flow, and a third said WireGuard-only access likely limited exposure.

<details><summary>References</summary>
<ul>
<li><a href="https://cybersecuritynews.com/python-json-library-orjson-flaws/">Critical Python JSON Library orjson Flaws Let Hackers Execute ...</a></li>
<li><a href="https://blog.trailofbits.com/2026/">2026 - The Trail of Bits Blog</a></li>
<li><a href="https://www.home-assistant.io/blog/2026/12/02/release-202612/">2026 . 12 : Under cover 🪟 - Home Assistant</a></li>
<li><a href="https://www.smarterhome.guru/story/home-assistant-2026-12-2-fixes-orjson-flaws-link-remote-access-off-for-older-versions">Home Assistant 2026 . 12 . 2 : orjson fix, Link cut-off - SmarterHome.guru</a></li>
<li><a href="https://lwn.net/Articles/1113166/">A critical Home Assistant bug [LWN.net]</a></li>

</ul>
</details>

**Tags**: `#Home Assistant`, `#security vulnerability`, `#open source`, `#orjson`, `#home automation`

---

<a id="item-tech-news-4"></a>
### [Mozilla: SECOM Issued 1.01 Million Certificates With Predictable Serial Numbers](https://bugzilla.mozilla.org/show_bug.cgi?id=2096366) ⭐️ 8.0/10

Mozilla disclosed that Japan-based CA SECOM Trust Systems issued about 1.01 million certificates whose serial numbers were generated from startup-time seeds, making them insufficiently random and reproducible. Mozilla reported the issue in Bugzilla on October 30, 2026, after a third-party researcher found it; SECOM replaced the generator and removed the time-dependent seed on November 5, so certificates issued afterward are unaffected. As of November 30, 143,179 of the affected certificates were still valid.

telegram · zaihuapd · Dec 12, 13:39

**「Background」** Certificate serial numbers are included in the signed certificate and are expected to be unique and hard to predict, because browsers and relying parties use a CA’s issuance discipline as part of trust decisions. If a CA seeds its serial-number generator with process startup time, values can become reproducible across restarts; Mozilla’s bug tracks that kind of CA compliance issue.

**「Remediation gap for existing certificates」** The Nov. 5 generator fix is prospective: certificates already issued keep their predictable serial numbers. Holders of the 143,179 affected certificates still valid as of Nov. 30 therefore need to determine whether their certificates are in the affected set and plan reissuance, rather than assuming SECOM&\#x27;s code change remediated them.

<details><summary>References</summary>
<ul>
<li><a href="https://bugzilla.mozilla.org/show_bug.cgi?id=2096366">2096366 - SECOM: Predictable subscriber certificate serial ...</a></li>

</ul>
</details>

**Tags**: `#CA security`, `#certificate issuance`, `#Mozilla`, `#SECOM`, `#security incident`

---

<a id="item-tech-news-5"></a>
### [GPU image matching targets reused figures in Alzheimer&\#x27;s papers](https://science.caseyhandmer.com/alzheimers/) ⭐️ 7.0/10

Casey Handmer&\#x27;s write-up describes a GPU-powered image-matching pipeline for finding reused figures across Alzheimer&\#x27;s research papers, including matches that survive cropping, rescaling, rotation, mirroring, recoloring, and contrast inversion. The described comparison was limited to image regions from the same researcher&\#x27;s papers, and commenters highlighted that it reportedly cost under $100 and took a few days on one GPU. The discussion frames such matches as screening leads for journals and institutions rather than proof of misconduct.

hackernews · momentmaker · Dec 12, 21:44 · [Discussion](https://news.ycombinator.com/item?id=50870018)

**「Background」** Scrutiny of image reuse in Alzheimer&\#x27;s research predates this project: a six-month Science investigation reported strong support for suspicions of image manipulation in Sylvain Lesné&\#x27;s amyloid work \(tool-2-2\). Horizon&\#x27;s earlier digest also reported that GPU-based matching flagged a repeated panel in 59% of random papers and 60% of image-retracted papers, while noting that legitimate repeats such as zooms and shared controls are common \(tool-2-1\).

**「Screening reach vs. missing figure files」** For journals and integrity reviewers, the reported cost — under $100 and a few days on a single GPU, as discussed in the thread — puts corpus-wide figure comparison within reach of one person, which is why commenters ask why submissions are not screened routinely. The practical constraint is the input data: a commenter notes that retracted papers lose their figure files and many NIH author manuscripts never had them, so retrospective screening depends on files that often no longer exist. Current editorial guidance treats automated figure comparison as one step that still requires human review and author queries before any misconduct finding.

**「Community discussion」** A commenter identifying as an Alzheimer&\#x27;s researcher disputed the claim that a few falsified papers steered the field down the amyloid path, arguing that amyloid&\#x27;s role is among the most replicated findings in medicine. Others asked why journals do not run low-cost image screening on every submission and whether matching could be extended beyond a single author&\#x27;s papers.

<details><summary>References</summary>
<ul>
<li>I found dozens of re-used images in Alzheimer&#x27;s papers</li>
<li>Potential fabrication in research images threatens key theory of Alzheimer’s disease | Science | AAAS</li>
<li><a href="https://scholarlypublishingdaily.com/image-integrity-screening-workflow/">Image Integrity Screening: 7 Essential Journal Checks</a></li>

</ul>
</details>

**Tags**: `#image forensics`, `#Alzheimer&\#x27;s research`, `#scientific integrity`, `#computer vision`, `#GPU computing`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Why Software Bugs Are Socially Constructed](https://seangoedecke.com/software-bugs-are-socially-constructed/) ⭐️ 6.0/10

rss · Sean Goedecke · Dec 13, 00:00

**「Background」** Bug triage often treats a bug as an objective property of code, but Sean Goedecke argues that bugs are not brute facts like speed or memory usage. Instead, a bug is a claim about the relationship between a program and the people who use and maintain it.

**「Solution」** Goedecke illustrates this with an onboarding flow he made “smart” by hiding stages users could not interact with. Users reported the missing settings as an intermittent visual bug, so the team reverted the change, effectively fixing a feature that users had reclassified as a bug. He also argues that an unimplemented capability can be a bug from the user’s perspective, meaning every program starts out buggy relative to what users want. Who defines a bug depends on scale: for small projects the developer decides, for larger ones users decide, and in large companies owners decide. “It’s not a bug, it’s a feature” rarely convinces users, and companies may prioritize important customers over free users. Goedecke concedes that users are not monolithic and can have conflicting needs. Obvious crashes still count as bugs, but only because people agree they are. Therefore bug-free code is impossible: it would require developers, bosses, and users to agree perfectly, which is a human coordination problem rather than a property of the program.

**「Takeaway」** Goedecke concludes that eliminating obvious defects is worthwhile, but bug reports will never disappear. Understanding bugs as social agreements helps engineers avoid self-blame and keeps expectations reasonable for how superhuman AI agents might change software development.

**Tags**: `#software engineering`, `#bug triage`, `#product management`, `#user expectations`, `#engineering culture`

---