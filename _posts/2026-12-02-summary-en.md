---
layout: default
title: "Horizon Summary: 2026-12-02 (EN)"
date: 2026-12-02
lang: en
---

> From 42 items, 15 important content pieces were selected

---

**Technology News**
1. [Astral&\#x27;s ty 1.0 ships with production recommendation](#item-tech-news-1) ⭐️ 8.0/10
2. [AT Protocol Spaces public beta adds private group data sharing](#item-tech-news-2) ⭐️ 8.0/10
3. [Tencent, Alibaba, ByteDance shift Nvidia budgets to domestic chips](#item-tech-news-3) ⭐️ 8.0/10
4. [NSA Urges Immediate Transition to Post-Quantum Cryptography](#item-tech-news-4) ⭐️ 7.0/10
5. [Simon Willison argues code-driven AI illustrations are more useful than image models for business assets](#item-tech-news-5) ⭐️ 7.0/10
6. [DeepMind introduces CellGemma for cancer therapy discovery](#item-tech-news-6) ⭐️ 7.0/10
7. [TinyGo 0.45.0 released; submission lacks release-note details](#item-tech-news-7) ⭐️ 7.0/10
8. [Recovering credentials from an ISP-provided router](#item-tech-news-8) ⭐️ 7.0/10
9. [Datasette 1.0a46 adds streaming large CSV imports in the browser](#item-tech-news-9) ⭐️ 7.0/10
10. [Microsoft sees November Outlook outage cutting revenue growth by 1–2 points](#item-tech-news-10) ⭐️ 7.0/10
11. [CAS institute reports domestic-record 1 Tbps laser downlink](#item-tech-news-11) ⭐️ 7.0/10
12. [Xiaomi unveils Robotics-U1 multi-view embodied data model](#item-tech-news-12) ⭐️ 7.0/10

**Financial News**
1. [Warren Buffett, Berkshire Hathaway&\#x27;s longtime leader, dies at 96](#item-finance-news-1) ⭐️ 8.0/10
2. [Nvidia&\#x27;s Huang returns as CEO, spotlighting U.S.-China AI talent race](#item-finance-news-2) ⭐️ 8.0/10
3. [China to Require Export Licenses for Large Humanoid Robots](#item-finance-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Astral&\#x27;s ty 1.0 ships with production recommendation](https://simonwillison.net/2026/Dec/1/ty/) ⭐️ 8.0/10

Astral&\#x27;s Python type checker ty has reached 1.0, and Astral now recommends it for production use. Astral says ty is the default and most widely deployed type checker at OpenAI, covering millions of lines of critical Python, and that migrating internally produced a median 24x speedup and a 73% reduction in peak memory usage. The release also includes built-in Django support when the django-types package is installed.

rss · Simon Willison · Dec 1, 21:53

**「Background」** Python type checkers statically analyze type annotations and flag inconsistencies before code runs. Astral&\#x27;s ty is one such checker, and its 1.0 release is the first version the vendor explicitly recommends for production. For Django projects, ty&\#x27;s built-in support also requires the separate django-types package to be installed.

**「Impact」** Python teams adopting ty for Django projects must install the separate django-types package to use its built-in Django support.

**Tags**: `#python`, `#type-checking`, `#developer-tools`, `#astral`, `#openai`

---

<a id="item-tech-news-2"></a>
### [AT Protocol Spaces public beta adds private group data sharing](https://simonwillison.net/2026/Dec/1/at-protocol-spaces/) ⭐️ 8.0/10

The AT Protocol Spaces public beta is now live, adding a way to publish private data and share it with selected groups rather than the entire public network. Data stays on a user&\#x27;s Personal Data Server \(PDS\)—including the popular free Bluesky-hosted bsky.social—and a &quot;space&quot; acts as a group whose members are granted permission to read that data from the PDS. The AT Protocol team frames Spaces as a platform for developers to build on rather than an end-user feature, and the item provides few details on the underlying access-control or encryption mechanism.

rss · Simon Willison · Dec 1, 20:48

**「Background」** AT Protocol is the open protocol behind Bluesky, with each user&\#x27;s data stored on a Personal Data Server \(PDS\). Its original model made published records public and widely mirrored across the network, so private and group-only sharing were not part of the base design.

**「What changes for builders」** Because the source describes Spaces as a platform to build on rather than an end-user feature, the immediate effect falls on developers: an app that needs non-public data can now attach private records to a space on a user&\#x27;s existing PDS, including the free bsky.social host, instead of relying on the public-only model where published data is mirrored across the network. Apps must therefore handle space membership and read permissions themselves, and this remains a public beta.

**「Community discussion」** Commenters on Hacker News welcomed the beta, with one saying they had used the Spaces alpha to build simple apps for a friend group and another pointing to an AT Protocol visual guide. A separate commenter argued that private repository support on tangled.org would remove one of the last barriers to adopting that service, while another asked why the design does not instead encrypt data client-side and store the encrypted archive on any server.

**Tags**: `#AT Protocol`, `#Bluesky`, `#decentralized social`, `#privacy`, `#protocol design`

---

<a id="item-tech-news-3"></a>
### [Tencent, Alibaba, ByteDance shift Nvidia budgets to domestic chips](https://www.reuters.com/business/retail-consumer/tencent-alibaba-bytedance-shift-nvidia-budgets-domestic-chips-after-us-curbs-2026-12-02/) ⭐️ 8.0/10

Tencent, Alibaba, and ByteDance are reported to be moving part of their 2027 Nvidia chip and compute budgets to Chinese suppliers after the US tightened restrictions on renting high-end compute in overseas data centers. Tencent had planned to spend at least RMB 30 billion on Nvidia chips next year and may redirect up to half of that budget domestically, leaning more on Huawei and Enflame; Alibaba is increasing use of its in-house T-Head chips, while ByteDance is expanding in-house work while continuing to buy from Huawei and Cambricon. The shift is constrained by tighter advanced-node foundry access and limited domestic expansion, and the report says Tencent&\#x27;s total spending is expected to fall while Alibaba may lower its 20 GW data-center target.

telegram · zaihuapd · Dec 2, 05:34

**「Background」** The reported shift follows a widening of US export controls: restrictions that once focused on direct sales of advanced AI chips to China now also cover Chinese firms&\#x27; use of high-end compute rented in overseas data centers. That change affects how Chinese cloud providers can plan around Nvidia hardware and has pushed them to qualify domestic chips as substitutes.

**「Impact」** The near-term effect is a capacity gap: Huawei, Enflame, Cambricon, and in-house designs may not replace the displaced Nvidia volumes quickly enough because advanced-node foundry access and domestic expansion remain constrained, so the companies&\#x27; 2027 AI compute buildout may come in below earlier plans.

**Tags**: `#AI infrastructure`, `#semiconductors`, `#Nvidia`, `#China tech`, `#supply chain`

---

<a id="item-tech-news-4"></a>
### [NSA Urges Immediate Transition to Post-Quantum Cryptography](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) ⭐️ 7.0/10

The NSA has issued an advisory urging organizations to begin an immediate transition to post-quantum cryptography. The supplied material does not provide algorithm-specific deadlines or technical details, and it does not present the guidance as confirmation that RSA or ECDSA is already broken. The advisory is a policy signal to start migration planning rather than a report of a completed attack.

hackernews · intunderflow · Dec 2, 15:52 · [Discussion](https://news.ycombinator.com/item?id=50730738)

**「Background」** NSA&\#x27;s post-quantum guidance builds on its Commercial National Security Algorithm Suite 2.0 \(CNSA 2.0\), a roadmap for phasing out quantum-vulnerable RSA and elliptic-curve cryptography and migrating National Security Systems to post-quantum cryptographic standards.

**「Impact」** For security and infrastructure teams, the actionable consequence is to inventory systems that depend on classical public-key cryptography and begin planning migration; the supplied material does not establish a compliance deadline or a demonstrated break.

**「Community Discussion」** Commenters read the NSA&\#x27;s wording as a call to prioritize transition rather than a warning that RSA/ECDSA is currently broken; one quoted a separate release saying recent advances do not present an immediate and widespread threat. Another pointed to store-now-decrypt-later as the main rationale, while a third noted that CNSA 2.0 still permits AES-256, SHA-384, and SHA-512 and deprecates older algorithms.

<details><summary>References</summary>
<ul>
<li><a href="https://postquantum.com/industry-news-post-quantum/?_page=14">Quantum Industry News - PostQuantum - Marin Ivezic</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#cybersecurity policy`, `#NSA`, `#cryptography`, `#quantum computing`

---

<a id="item-tech-news-5"></a>
### [Simon Willison argues code-driven AI illustrations are more useful than image models for business assets](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/) ⭐️ 7.0/10

Simon Willison argues that code-driven AI illustrations are more useful than image-model output for business design assets because the results remain editable. In a Hacker News comment, Willison said his point was that Anthropic offers no text-to-image model—despite OpenAI&\#x27;s ChatGPT Images and Gemini&\#x27;s Nano Banana—and is not hurt because regular Claude is good enough at generating visual design assets from code for business customers. The claim is an argument about tool fit, not an independently measured quality comparison.

hackernews · gmays · Dec 2, 01:56 · [Discussion](https://news.ycombinator.com/item?id=50724017)

**「Background」** Code-driven illustration means having a language model write SVG, HTML/CSS, or a script for a 3D tool such as Blender or FreeCAD, so the asset can be rendered from editable, parameterized source instead of sampled as pixels. That contrasts with dedicated image models, whose raster output can be harder to revise precisely—the trade-off at issue in the post and comment thread.

**「Impact」** For teams that need to revise assets, the practical advantage is that LLM-generated code can be edited and parameterized directly, rather than treated as a fixed image. The trade-off is that this workflow requires handling generated code and does not by itself establish that the visual result meets a given quality bar.

**「Community Discussion」** Commenters disputed whether editability makes up for quality: jjcm, a former Figma designer building an image-model-based UI tool, argued the output can be editable but still not good enough, while bambax said code generation is especially satisfying for 3D and parametric work such as Blender or FreeCAD scripts. Another commenter reported ChatGPT successfully driving Darktable to create masks and configure filters, and Willison clarified that his focus was Anthropic&\#x27;s decision not to offer a text-to-image model at all.

**Tags**: `#AI code generation`, `#visual design`, `#image models`, `#LLM tooling`, `#Anthropic Claude`

---

<a id="item-tech-news-6"></a>
### [DeepMind introduces CellGemma for cancer therapy discovery](https://deepmind.google/models/gemma/cellgemma/) ⭐️ 7.0/10

DeepMind has introduced CellGemma, a specialized Gemma model aimed at helping cancer researchers accelerate discovery of new therapies. The supplied item provides no model size, training data, benchmark results, licensing, or availability details, so the claimed acceleration is not independently demonstrated in the available material. The release is therefore best treated as an announced AI-for-science capability, not a validated therapeutic advance.

hackernews · estebandalelr · Dec 2, 08:41 · [Discussion](https://news.ycombinator.com/item?id=50726701)

**「Model lineage and design」** CellGemma belongs to Google DeepMind&\#x27;s Gemma family of open models; this version is built on the Gemma 4 E4B architecture. DeepMind describes it as a single, lightweight model intended to run across lab environments without requiring large cloud computing clusters.

**「Community discussion」** Commenters were split between enthusiasm for DeepMind’s AI-for-science push and methodological skepticism. One reader who said they had read the paper argued that many comparison models fail to beat a mean-shift baseline and that CellGemma receives mean-expression context, making its apparent advantage over baselines less convincing; another commenter questioned whether high-level cell modeling rests on too many assumptions about cellular behavior.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/">CellGemma : Predicting cell responses to help accelerate cancer ...</a></li>

</ul>
</details>

**Tags**: `#AI for science`, `#drug discovery`, `#LLM`, `#Gemma`, `#computational biology`

---

<a id="item-tech-news-7"></a>
### [TinyGo 0.45.0 released; submission lacks release-note details](https://github.com/tinygo-org/tinygo/releases/tag/v0.45.0) ⭐️ 7.0/10

TinyGo 0.45.0, the newest version of the alternative Go compiler and runtime, has been published, but the submission carries no release notes, so the specific changes, fixes, and target updates in this version cannot be confirmed from the supplied material. A contributor commenting on the release says work on macOS and JavaScript/WebAssembly support landed over the summer and that Bubble Tea compatibility was merged shortly before the comment. Other commenters describe using TinyGo for Raspberry Pi Pico projects and report no blocking problems beyond slow map operations.

hackernews · iaaan · Dec 2, 03:49 · [Discussion](https://news.ycombinator.com/item?id=50724771)

**「Context: an LLVM-based Go toolchain」** TinyGo is an alternative Go compiler and runtime built on LLVM, aimed at microcontrollers and WebAssembly rather than the standard Go toolchain&\#x27;s server and desktop targets. The 0.45.0 release notes describe it as the project&\#x27;s biggest release so far, with more than 560 commits to the main repository since 0.44.0, and note that TinyGo now requires Go 1.26 or newer.

**「Impact」** Because this item documents no changelog, teams pinning TinyGo for embedded or WebAssembly builds should check the project&\#x27;s own 0.45 announcement before upgrading, particularly if they depend on macOS host tooling or JS/WASM output that contributors say changed recently.

**「Community discussion」** Commenters report practical success with TinyGo on Raspberry Pi Pico boards, with one describing it as &quot;way saner&quot; than C-based Pico projects, while another flags map operations as slow enough to require performance-sacrificing workarounds. One commenter suggests a clearer way to mark a project as TinyGo-specific, such as a .tgo file extension or a directive in go.mod.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/tinygo-org/tinygo/releases/tag/v0.45.0">Release 0 . 45 . 0 · tinygo -org/ tinygo · GitHub</a></li>

</ul>
</details>

**Tags**: `#TinyGo`, `#Go compiler`, `#embedded systems`, `#WebAssembly`, `#open source`

---

<a id="item-tech-news-8"></a>
### [Recovering credentials from an ISP-provided router](https://xetera.dev/article/finding-your-isp-routers-credentials) ⭐️ 7.0/10

For users who want administrative access to an ISP-supplied router, a technical article explains how to recover its credentials. The piece is presented as a practical walkthrough rather than a vendor announcement or vulnerability disclosure; because no article text was supplied, the specific router models, firmware versions, and commands cannot be verified. The Hacker News thread adds user reports about replacing ISP hardware, including firmware extraction and GPON ONT alternatives.

hackernews · 8organicbits · Dec 2, 00:08 · [Discussion](https://news.ycombinator.com/item?id=50723105)

**「Background」** Many ISP-supplied routers authenticate to the provider&\#x27;s network with credentials or certificates that are embedded in firmware or provisioned remotely, rather than exposed in the router&\#x27;s admin interface. That matters when a user wants to replace the ISP device with their own router or ONT hardware: the ISP login material may first need to be recovered from the supplied equipment.

**「Impact」** For network owners, the practical consequence is that replacing an ISP router may require recovering authentication material from the carrier device, not just plugging in new hardware; the thread’s Pace 8256AC example shows firmware extraction can be part of that path.

**「Community discussion」** Commenters offered mixed paths around ISP hardware: one said their ISP encourages customer-owned routers, while another pointed to programmable ONT sticks for GPON as a way to bypass the ISP’s ONT. Others noted that Fritzboxes include built-in packet capture and that a prior ISP did not hide the information needed to use your own router.

**Tags**: `#router security`, `#firmware reverse engineering`, `#ISP hardware`, `#networking`, `#embedded systems`

---

<a id="item-tech-news-9"></a>
### [Datasette 1.0a46 adds streaming large CSV imports in the browser](https://simonwillison.net/2026/Dec/1/large-csv-imports-in-datasette-datasette-advent-day-1/) ⭐️ 7.0/10

Datasette 1.0a46, an alpha release, adds browser-based streaming import for large CSV and TSV files. The upload tool parses files in the browser and sends rows to Datasette&\#x27;s insert API in batches, and maintainer Simon Willison demonstrated importing 26,000 iNaturalist rows in a few seconds. The feature is the first entry in a daily Datasette Advent video series running through Christmas.

rss · Simon Willison · Dec 1, 23:59

**「Background」** Datasette is an open-source tool for publishing and exploring SQLite databases, and its browser upload interface writes imported rows through a server-side insert API. Version 1.0 is still in alpha, so 1.0a46 is a pre-release; the new import path moves CSV/TSV parsing into the browser and submits rows in batches rather than as one large upload.

**「Impact」** Datasette users who need to import large CSV or TSV files through the browser must run the 1.0a46 alpha; teams staying on stable releases will not have this path yet.

**Tags**: `#Datasette`, `#CSV imports`, `#open source`, `#data tooling`, `#browser streaming`

---

<a id="item-tech-news-10"></a>
### [Microsoft sees November Outlook outage cutting revenue growth by 1–2 points](https://www.cnbc.com/2026/12/01/microsoft-outlook-outage-revenue-impact.html) ⭐️ 7.0/10

Microsoft’s commercial business CEO said on Dec. 1 that a nearly day-long Outlook outage in November is expected to reduce Microsoft 365 commercial cloud revenue growth by 1 to 2 percentage points year over year. CNBC reported that the disruption could cost close to $500 million, and Microsoft shares fell 2% that day. The executive said users in Europe and Asia were hit harder and that Microsoft will bear the applicable costs under its service-level agreements.

telegram · zaihuapd · Dec 2, 07:30

**「Earlier incident」** The outage Microsoft was accounting for was the Microsoft 365 disruption of Nov. 12–13, 2026, which affected Outlook, Teams and Copilot for roughly 30 hours, according to coverage at the time. As of Nov. 13, Microsoft had not published a final root-cause report; the incident was tracked as EX1550543/MO1550821, and customers were pointed to SLA-credit procedures.

**「SLA credits and growth drag」** Because Microsoft said it will bear the costs under its service-level agreements, commercial Microsoft 365 customers affected by the outage — particularly in Europe and Asia, which Artoff said were hit harder — may be able to claim SLA credits. The company also guided that the incident will shave 1 to 2 percentage points off year-over-year Microsoft 365 commercial cloud revenue growth.

<details><summary>References</summary>
<ul>
<li><a href="https://twinlikee.com/en/blog/microsoft-365-outlook-outage-november-2026/">Microsoft 365 Outlook Outage Nov 12, 2026 : What Happened</a></li>
<li><a href="https://mean.ceo/tpost/microsoft-365-outage">Microsoft 365 Outage : What Happened and What to Do Now</a></li>
<li><a href="https://lazyadmin.nl/office-365/microsoft-365-outage-november-2026/">Microsoft 365 Outage - Current Status and SLA Credits — LazyAdmin</a></li>

</ul>
</details>

**Tags**: `#Microsoft Outlook`, `#service outage`, `#cloud reliability`, `#Microsoft 365`, `#business impact`

---

<a id="item-tech-news-11"></a>
### [CAS institute reports domestic-record 1 Tbps laser downlink](https://www.ithome.com/1/035/627.htm) ⭐️ 7.0/10

The Chinese Academy of Sciences&\#x27; Aerospace Information Research Institute said it completed a laser-communication experiment at the Miyun station of China&\#x27;s remote-sensing satellite ground station network, reaching a maximum downlink rate of 1 Tbps and claiming a domestic speed record. The institute, working with several other organizations, reported hour-level stable zero-error transmission with efficiency above 95% despite strong atmospheric turbulence. It presented the result as a technical option for remote-sensing satellites and 6G satellite networks. The figures come from the institute&\#x27;s account as reported by IT Home; the item provides no independent measurement or peer-reviewed detail.

telegram · zaihuapd · Dec 2, 10:40

**「Background」** Satellite-to-ground laser links can carry far more data than conventional radio links, but atmospheric turbulence degrades the optical signal. Tbps-class satellite-ground laser communication had no mature engineering solution and was an active research target before this experiment, according to the source report.

**「Impact」** The reported hour-level, zero-error run under strong turbulence supports the feasibility of 1 Tbps-class satellite downlinks, but it was an experiment at one ground station, not an operational service. Organizations considering such links therefore still lack evidence on performance at other sites or under other conditions.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ithome.com/1/035/627.htm">面向 6G 卫星网络，我国完成 Tbps ...</a></li>

</ul>
</details>

**Tags**: `#laser communication`, `#satellite networks`, `#6G`, `#optical communications`, `#China research`

---

<a id="item-tech-news-12"></a>
### [Xiaomi unveils Robotics-U1 multi-view embodied data model](https://card.weibo.com/article/m/show/id/2309405371737000247323) ⭐️ 7.0/10

Xiaomi announced Xiaomi-Robotics-U1 on December 2, a single embodied model that generates and edits multi-view robot data across five operations: transfer, replace, add, remove, and move. Xiaomi says the model ranked highest on its own evaluation set for overall score, instruction following, and multi-view consistency. It also claims that training Xiaomi-Robotics-1 on edited data, with only 1–8 hours of real demonstrations per task, raised average success on five tasks in unseen environments from 11.1% to 82.2%; no paper, benchmark details, or independent verification was provided.

telegram · zaihuapd · Dec 2, 11:42

**「Why multi-view synthesis is useful for robot learning」** Robot policies like Xiaomi-Robotics-1 learn manipulation tasks from real demonstrations, but each task in this evaluation was covered by only 1–8 hours of real demonstrations, leaving little variation in scenes, objects and camera viewpoints. Xiaomi-Robotics-U1 addresses this by generating and editing multiple camera views of a scene in one model, so altered versions of existing demonstrations can serve as extra training data while remaining consistent across views — a property that matters because the policy consumes several camera views at once. The reported unseen-environment success-rate gain is Xiaomi&\#x27;s own figure from its self-built evaluation set.

**「Impact」** For robotics developers, the claimed gain makes synthetic multi-view editing a candidate way to augment scarce real demonstrations, but the item provides no paper, benchmark specification, code, or independent verification, so teams cannot yet reproduce the result or judge compatibility with their own robot setups.

**Tags**: `#embodied AI`, `#robotics`, `#multi-view generation`, `#data augmentation`, `#Xiaomi`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Warren Buffett, Berkshire Hathaway&\#x27;s longtime leader, dies at 96](https://www.cnbc.com/2026/12/01/warren-buffett-dies-at-age-96.html) ⭐️ 8.0/10

Warren Buffett, Berkshire Hathaway&\#x27;s former chairman and CEO, died Tuesday at age 96, the company announced. He had already handed the CEO role to Greg Abel at the end of 2025 and the chairmanship to his son Howard in September, leaving Berkshire — valued at $1.2 trillion at Tuesday&\#x27;s close — under new leadership.

rss · CNBC Finance · Dec 2, 01:10

**「Background」** Buffett built Berkshire from a struggling textile maker into a conglomerate and produced a nearly 20% compounded annual return over six decades, almost double that of the S&amp;P 500.

**Tags**: `#Warren Buffett`, `#Berkshire Hathaway`, `#obituary`, `#investing`, `#corporate leadership`

---

<a id="item-finance-news-2"></a>
### [Nvidia&\#x27;s Huang returns as CEO, spotlighting U.S.-China AI talent race](https://www.cnbc.com/2026/11/25/jensen-huang-nvidia-ai-talent-race.html) ⭐️ 8.0/10

Jensen Huang returned as Nvidia CEO on Nov. 23 after resigning Nov. 12 amid reports of an affair with a woman U.S. intelligence reportedly believes has Chinese intelligence links. The episode drew attention to the U.S.-China AI race beyond chips: China surpassed the U.S. in share of global AI talent over a three-year period, according to Carnegie Endowment research.

rss · CNBC Finance · Dec 2, 13:21

**「Background」** Jensen Huang resigned as Nvidia&\#x27;s chief executive on Nov. 12 after reports that he had an affair with an executive who reported to him and with a woman U.S. officials had identified as a Chinese spy; he returned to the role on Nov. 23. The episode played out against four years of U.S. restrictions on China&\#x27;s access to advanced Nvidia chips, which Washington frames as a national-security matter.

**「Impact」** Recruiters and analysts say U.S. AI firms face higher hiring costs—engineers in the U.S. earn two to three times as much as their Chinese counterparts—while Chinese companies are aggressively recruiting, with job-switchers able to get 25% to 30% pay increases.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nytimes.com/2026/11/12/technology/nvidia-jensen-huang.html">Jensen Huang Resigns From Nvidia After Affairs - The New York...</a></li>
<li><a href="https://www.theguardian.com/world/2026/dec/02/how-china-smuggles-in-banned-ai-chips-nvidia-us-export-controls">Smuggling, leasing and stockpiling: how China sneaks in banned AI ...</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#US-China tech rivalry`, `#AI talent`, `#semiconductors`, `#executive leadership`

---

<a id="item-finance-news-3"></a>
### [China to Require Export Licenses for Large Humanoid Robots](https://www.cnbc.com/2026/12/01/china-humanoid-robot-export-controls.html) ⭐️ 7.0/10

China will require export licenses starting Dec. 29 for humanoid robots weighing at least 80 kilograms with a battery or 65 kilograms without one, along with certain related software and technology, citing national security.

rss · CNBC Finance · Dec 2, 13:11

**「Background」** The licensing requirement follows earlier Chinese tech-export rules and U.S. Federal Communications Commission import restrictions on advanced robots; Counterpoint analyst Shaochen Wang said it is not a blanket ban and that compliant license applications will continue to be approved.

**「Impact」** Chinese humanoid-robot makers such as Unitree and UBTech could face higher compliance costs, and supply-chain diversification may accelerate, according to Counterpoint&\#x27;s Shaochen Wang.

**Tags**: `#export controls`, `#China`, `#humanoid robots`, `#trade policy`, `#technology supply chain`

---