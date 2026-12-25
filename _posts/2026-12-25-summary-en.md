---
layout: default
title: "Horizon Summary: 2026-12-25 (EN)"
date: 2026-12-25
lang: en
---

> From 31 items, 6 important content pieces were selected

---

**Technology News**
1. [An Arm Hackintosh runs AMD RDNA3 GPU with custom Metal driver](#item-tech-news-1) ⭐️ 8.0/10
2. [Zero-click AirDrop exploit chain combines TLS bug and iOS PDF flaw](#item-tech-news-2) ⭐️ 8.0/10
3. [Dutch court reportedly orders Meta to halt smart glasses sales](#item-tech-news-3) ⭐️ 7.0/10
4. [Backdoor reported in upstream anacron 2.3-46 through 2.3-53](#item-tech-news-4) ⭐️ 7.0/10
5. [Tencent Hunyuan open-sources Hy4.1 flash with 1M-token context](#item-tech-news-5) ⭐️ 7.0/10

**Financial News**
1. [Reuters: Dreame shelves Hong Kong IPO and turns to JD.com after state funding tightens](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [An Arm Hackintosh runs AMD RDNA3 GPU with custom Metal driver](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 8.0/10

Jeff Geerling documented an Arm-based Hackintosh that runs an AMD RDNA3 GPU through a custom Metal driver, enabling macOS graphics acceleration on hardware Apple does not support. The supplied material describes the project at a high level and provides no performance figures, compatibility list, or distribution details.

hackernews · trollied · Dec 24, 15:42 · [Discussion](https://news.ycombinator.com/item?id=51039008)

**「Background」** Hackintoshes traditionally ran macOS on x86 PCs, but Apple&\#x27;s move to Apple Silicon and eventual removal of Intel support led many to assume the practice was dead. This project builds on Pectin and Project Malum, which Jeff Geerling says he has been working with to bring up macOS 27 on a System76 Thelio Astra, including Xcode and iPhone simulator support.

**「Impact」** Because Metal does not provide a public specification for GPU driver authors, as commenter steelbrain noted, anyone evaluating this setup would need independent conformance testing, such as the metal2vulkan suite he offered, to check driver behavior.

**「Community discussion」** Commenters focused on verification and persistence: steelbrain said Metal is complicated and lacks specs for driver authors, and suggested running the driver against his metal2vulkan conformance suite. Meanwhile, matthewfcarlson and orthogonal\_cube reported that Hackintosh efforts have survived Apple’s move to Arm and the end of Intel support, though orthogonal\_cube said the approach may now be more expensive.

<details><summary>References</summary>
<ul>
<li><a href="https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/">An Arm Hackintosh with a Metal driver for AMD RDNA3 GPUs</a></li>
<li><a href="https://news.lavx.hu/article/126-cores-and-amd-rdna3-metal-driver-push-arm-hackintosh-past-m4-pro">126 cores and AMD RDNA3 Metal driver push Arm Hackintosh past ...</a></li>

</ul>
</details>

**Tags**: `#hackintosh`, `#ARM`, `#AMD RDNA3`, `#Metal`, `#GPU drivers`

---

<a id="item-tech-news-2"></a>
### [Zero-click AirDrop exploit chain combines TLS bug and iOS PDF flaw](https://calif.io/research/airdrop) ⭐️ 8.0/10

A security research write-up presents a full zero-click AirDrop exploit chain that combines a TLS vulnerability with a flaw in an iOS PDF viewer. The supplied material does not identify the affected iOS versions, the specific TLS implementation, or any patch or mitigation status, so the chain should be treated as reported research rather than an independently verified or patched issue.

hackernews · tech234a · Dec 24, 21:42 · [Discussion](https://news.ycombinator.com/item?id=51043148)

**「How the chain starts」** The exploit begins with CVE-2026-114015, a certificate-parsing flaw in Apple&\#x27;s libboringssl TLS implementation that Calif researchers reached through AirDrop, then pivots to a separate iOS PDF viewer vulnerability. Calif describes the result as a five-link zero-click chain and also documents a second attack that uses stolen device credentials.

**「Exposure and user-side mitigation」** Because the chain is described as zero-click, a device&\#x27;s exposure depends on AirDrop being discoverable to the attacker rather than on any action by the recipient, and the available excerpt gives no affected iOS versions or fix status to check against. Users who want to reduce exposure while vendor detail is missing can restrict AirDrop to contacts only or turn it off. The AirDrop attack path itself is not new: Project Zero previously chained an AWDL exploit with BLE brute-forcing into a zero-click AirDrop demonstration in 2020, so proximity-based vectors have needed repeated hardening.

**「Community Discussion」** Commenters questioned why iOS is repeatedly susceptible to this class of PDF-viewer exploit and whether the viewer or its library is sandboxed, while another noted that such PDF flaws are not unique to iOS and called combining them with the AirDrop exploit particularly severe.

<details><summary>References</summary>
<ul>
<li><a href="https://calif.io/research/airdrop">AirDrop Me If You Can - calif.io</a></li>
<li><a href="https://daily.dev/posts/a-full-0-click-airdrop-chain-from-a-tls-bug-cwbvfauar">A full 0-click AirDrop chain from a TLS bug - daily.dev</a></li>
<li><a href="https://projectzero.google/2020/12/an-ios-zero-click-radio-proximity.html">An iOS zero - click radio proximity exploit odyssey - Project Zero</a></li>

</ul>
</details>

**Tags**: `#security research`, `#iOS`, `#AirDrop`, `#TLS`, `#exploit chain`

---

<a id="item-tech-news-3"></a>
### [Dutch court reportedly orders Meta to halt smart glasses sales](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 7.0/10

A Dutch court has reportedly ordered Meta to stop selling its smart glasses in the Netherlands, according to a Reuters report. The order is limited to the Dutch market, and the available account does not specify its duration or whether Meta will appeal. The report frames the order amid privacy and surveillance concerns about wearable cameras.

hackernews · jacquesm · Dec 24, 11:23 · [Discussion](https://news.ycombinator.com/item?id=51036098)

**「Background」** Meta&\#x27;s smart glasses are camera-equipped eyewear sold under the Ray-Ban brand, and the model uses a small LED indicator to signal recording — a design central to the dispute, because bystanders must first suspect that ordinary-looking glasses are not ordinary. The case was brought in kort geding \(summary proceedings\) before the Amsterdam court, which is how a sales ban can take effect before a full trial on the merits.

**「Impact」** Dutch buyers cannot purchase Meta&\#x27;s Ray-Ban or Oakley smart glasses in the Netherlands while the order stands, and Meta is separately barred from processing recordings of people in the Netherlands for AI model training. Meta maintains that the glasses meet GDPR and include privacy safeguards, creating a direct conflict between its stated compliance position and the court&\#x27;s restrictions.

**「Community discussion」** One commenter highlighted the court&\#x27;s reasoning that bystanders would have to determine whether ordinary-looking glasses were recording them, while another argued that storefront cameras and phones in shirt pockets already film people routinely, making the treatment of smart glasses inconsistent. Another commenter said Dutch law already criminalizes secretly filming strangers or recording audio in public, and noted that eyewear company Luxottica was also sued but attracted little attention.

<details><summary>References</summary>
<ul>
<li><a href="https://www.politico.com/news/2026/12/24/dutch-court-bans-sales-of-meta-smartglasses">Dutch court bans sales of Meta smartglasses - POLITICO</a></li>
<li><a href="https://edition.cnn.com/2026/12/24/europe/dutch-court-meta-smart-glasses-intl">Dutch court orders Meta to stop selling smart glasses over privacy ...</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/24/netherlands-dutch-court-bans-meta-smart-glasses-sales-privacy-concerns">Dutch court bans sale of Meta smart glasses over personal privacy ...</a></li>
<li><a href="https://www.bbc.com/news/articles/cqdrrd642v36o">Sale of Meta smart glasses banned in Netherlands</a></li>

</ul>
</details>

**Tags**: `#smart glasses`, `#privacy`, `#tech policy`, `#Meta`, `#wearables`

---

<a id="item-tech-news-4"></a>
### [Backdoor reported in upstream anacron 2.3-46 through 2.3-53](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 7.0/10

A public oss-security report says upstream anacron has contained a backdoor since December 2025, affecting versions 2.3-46 through 2.3-53. Debian stable is unaffected because trixie ships 2.3-43, but Ubuntu 26.10 and Kali Linux shipped the affected package; commenters add that Debian testing/sid and Ubuntu 27.04 daily builds also carry it. The supplied report has no primary technical detail, while commenters describe the implant as involving a payload read from /tmp, multiple moving parts, and local privilege escalation requiring write access to /tmp.

hackernews · amlweems · Dec 24, 19:48 · [Discussion](https://news.ycombinator.com/item?id=51041924)

**「Background」** Anacron is a scheduler for periodic jobs on systems that are not always powered on, and it is commonly installed as part of desktop and laptop package sets. The affected code appeared in upstream versions 2.3-46 through 2.3-53—newer than Debian stable&\#x27;s 2.3-43 but shipped in Ubuntu 26.10 \(as 2.3-50ubuntu1\) and Kali—and is documented as CVE-2026-159651.

**「Affected systems」** On systems running the affected anacron releases, the backdoor is reported to execute by default as root and can be triggered by a user able to create a /tmp file matching a specific SHA-256 hash, turning a local file-write capability into root code execution. Administrators on Ubuntu 26.10, which ships 2.3-50ubuntu1, should check their anacron version and remove the affected package; builds outside the 2.3-46 through 2.3-53 range, including Debian stable&\#x27;s older versions, are not affected by this backdoor.

**「Community Discussion」** Commenters questioned why a large change to an old, stable package was merged and why a supply-chain compromise would be limited to local privilege escalation that requires an attacker to write to /tmp. One commenter reported testing a harmless payload in a VM and finding that anacron appends mail headers, growing the file to roughly 4,300 bytes, so a check for 4,096-byte files in /tmp would miss an executed payload.

<details><summary>References</summary>
<ul>
<li><a href="https://app.opencve.io/cve/CVE-2026-159651">CVE-2026-159651 - Vulnerability Details - OpenCVE</a></li>
<li><a href="https://www.rapid7.com/db/vulnerabilities/cve-2026-159651/">CVE-2026-159651: itzur Anacron: anacron 2.3-46 through 2.3-53 ...</a></li>
<li><a href="https://securityonline.info/anacron-backdoor-debian-ubuntu/">Anacron Backdoor in Debian and Ubuntu Can Run Code as Root</a></li>
<li><a href="https://www.rapid7.com/db/vulnerabilities/cve-2026-159651/">CVE-2026-159651: itzur Anacron: anacron 2.3-46 ... - Rapid7</a></li>
<li><a href="https://github.com/advisories/GHSA-c8jf-mr46-qv4x">anacron 2.3-46 through 2.3-53, including 2.3-50ubuntu1 in ...</a></li>

</ul>
</details>

**Tags**: `#supply-chain-security`, `#open-source-security`, `#anacron`, `#linux-distributions`, `#backdoor`

---

<a id="item-tech-news-5"></a>
### [Tencent Hunyuan open-sources Hy4.1 flash with 1M-token context](https://mp.weixin.qq.com/s?src=11&amp;amp;timestamp=1798096080&amp;amp;ver=7167) ⭐️ 7.0/10

Tencent&\#x27;s Hunyuan team released and open-sourced Hy4.1 flash on December 24, an MoE model with 220 billion total parameters and 12 billion active per token. It supports image-text input and a 1-million-token context window, and Tencent reports a 74.9% success rate on OSWorld 2.1, 6.8 percentage points above Hy4 flash. Pricing remains the same as Hy4 flash. The flagship Hy4 was also updated to reduce overthinking and token use, with its price unchanged.

telegram · zaihuapd · Dec 24, 07:34

**「Previous Hy4 flash baseline」** Hy4.1 flash follows Tencent Hunyuan&\#x27;s earlier Hy4 flash model in the Hy series. Hy4 flash already used a 220B-total-parameter MoE design with 64B Engram parameters, 12B active parameters per token, native text-and-image input, and a 1M-token context window, so Hy4.1 flash targets improved office, front-end, and computer-operation performance on the same architecture and pricing baseline.

**「Impact」** Teams already using Hy4 flash can move to the new model at unchanged pricing, while the open weights on Hugging Face allow developers to evaluate it directly. The stated computer-use and office gains rely on Tencent&\#x27;s own benchmark results rather than independent testing.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/Tencent-Hunyuan/Hy4.1-flash">GitHub - Tencent-Hunyuan/Hy4.1-flash</a></li>
<li><a href="https://github.com/Tencent-Hunyuan/Hy4-flash">GitHub - Tencent-Hunyuan/Hy4-flash</a></li>

</ul>
</details>

**Tags**: `#open-source LLM`, `#Tensor Hunyuan`, `#MoE`, `#computer-use agents`, `#long context`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Reuters: Dreame shelves Hong Kong IPO and turns to JD.com after state funding tightens](https://www.reuters.com/business/retail-consumer/how-chinas-dreame-went-2-billion-state-pledges-bailout-2026-12-24) ⭐️ 7.0/10

Reuters, citing about 20 people, reported that Dreame has shelved its planned 2027 Hong Kong IPO, previously valued at about 70 billion yuan, and turned to JD.com for a bailout after local state-fund approvals tightened. The report said local governments had committed 14.2 billion yuan to 23 of 29 funds linked to its Sky Factory, while internal software showed its workforce fell by about 10,000 to 13,000 over four months.

telegram · zaihuapd · Dec 24, 10:17

**「Background」** Dreame, best known for robot vacuums, built its rapid expansion on 14.2 billion yuan in local-government funding pledges channelled through its venture arm Sky Factory, according to a Reuters review of corporate records. After local fund approvals tightened in June, that funding pipeline stalled, debts were called in, and the company — according to Reuters — is now turning to e-commerce group JD for a rescue.

<details><summary>References</summary>
<ul>
<li><a href="https://www.investing.com/news/economy-news/exclusivehow-chinas-dreame-went-from-2-billion-in-state-pledges-to-bailout-5103721">Exclusive-How China’s Dreame went from $ 2 billion in state pledges ...</a></li>
<li><a href="https://3dnews.ru/1153071/dreame-pitalas-stat-tehnogigantom-no-okazalas-na-poroge-bankrotstva-teper-eyo-pitaetsya-spasti-jdcom">Dreame пыталась стать техногигантом, но оказалась на пороге...</a></li>

</ul>
</details>

**Tags**: `#追觅`, `#地方国资`, `#IPO`, `#企业纾困`, `#裁员`

---