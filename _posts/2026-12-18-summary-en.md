---
layout: default
title: "Horizon Summary: 2026-12-18 (EN)"
date: 2026-12-18
lang: en
---

> From 42 items, 15 important content pieces were selected

---

**Technology News**
1. [Mistral 5 Nano and Flash released with efficiency, benchmark claims](#item-tech-news-1) ⭐️ 8.0/10
2. [Go 1.28 Release Candidate Arrives With vetfiles and gofmt Changes](#item-tech-news-2) ⭐️ 8.0/10
3. [Keycloak authentication bypass and account takeover flaw reported](#item-tech-news-3) ⭐️ 8.0/10
4. [Public exploit released for Linux kTLS &\#x27;Dirty Wrap&\#x27; root flaw](#item-tech-news-4) ⭐️ 8.0/10
5. [Magnolia Introduces a Free European Post-Quantum Certificate Authority](#item-tech-news-5) ⭐️ 7.0/10
6. [Hacker News Debates Anthropic&\#x27;s Claude Conjectures and Validation Costs](#item-tech-news-6) ⭐️ 7.0/10
7. [opencode v2.6.0 introduces native Rune desktop and web clients](#item-tech-news-7) ⭐️ 7.0/10
8. [1Password autofill reportedly leaked names, emails, and partial card numbers](#item-tech-news-8) ⭐️ 7.0/10
9. [PHP advisory: shell-escaping command injection via legacy charsets](#item-tech-news-9) ⭐️ 7.0/10
10. [AMD discloses Radeon vBIOS flaws; RX 5000 and RX 6000 get no fix](#item-tech-news-10) ⭐️ 7.0/10

**Technology Blog**
1. [Nostalgia for the Old Internet Is Really Nostalgia for Being Young](#item-tech-blog-1) ⭐️ 4.0/10

**Financial News**
1. [EU Fines TikTok €1.91 Billion Over Addictive Design](#item-finance-news-1) ⭐️ 9.0/10
2. [市场监管总局对快手罚没4.17亿元，责令暂停新增外卖店铺3个月](#item-finance-news-2) ⭐️ 8.0/10
3. [美参议院通过法案拟禁中国车企输美至2042年](#item-finance-news-3) ⭐️ 7.0/10
4. [Global Carbon Project forecasts China&\#x27;s emissions to fall 0.9% in 2026](#item-finance-news-4) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Mistral 5 Nano and Flash released with efficiency, benchmark claims](https://mistral.ai/news/mistral-5/) ⭐️ 8.0/10

Mistral has released Mistral 5 Nano and Flash, models commenters place in a cheaper, efficiency-focused tier. They report that Flash scored 41/43 on a data-analytics exam and landed on a commenter&\#x27;s Pareto frontier for its price class, while Nano scored 64 on the AA cyber index and can run locally at 5- or 6-bit quantization on hardware such as a DGX Spark or Strix Halo. Those results come from commenter-run tests and benchmark claims rather than independent verification, although commenters broadly describe the release as a large generational gain in parameter efficiency.

hackernews · terramex · Dec 17, 18:33 · [Discussion](https://news.ycombinator.com/item?id=50940325)

**「Background」** Mistral&\#x27;s previous generation, including Mistral Large 4, was seen as trailing rivals in the same price class, so the Mistral 5 series is being evaluated for how much of that gap it closes. The new line is an open-weight family jointly pretrained with NVIDIA, with Nano positioned as the cheaper tier — roughly 2.0× below Flash on a typical 3:1 input/output token mix, according to ModelBank&\#x27;s comparison — while Flash is the model most benchmark comparisons target.

**「Impact」** Because Mistral 5 Nano and Flash ship as open-weight models with a 1M-token context, teams with low-cost, always-on workloads can self-host them rather than pay API rates. A commenter reports running Nano at 5-bit or 6-bit quantization on modest single-machine hardware for per-commit security scanning, though how much that quantization erodes its Cyber Index score remains unverified.

**「Community discussion」** Commenters agreed on the improvement but split on how competitive Mistral now is: one argued Flash belongs on the Pareto frontier for its price class, while another said the parameter-efficiency breakthrough still leaves Mistral far from the frontier. The latter cited Artificial Analysis figures that gpt-6.2-sol uses about 65% fewer output tokens and, at maximum reasoning, costs only 22% more per benchmark despite charging 16.7 times as much per output token; these are individual assessments, not a consensus.

<details><summary>References</summary>
<ul>
<li><a href="https://plotly.com/blog/mistral-5-flash-plotly-data-analytics-bench/">Mistral 5 Flash Benchmark Results for Data Analysis - Plotly</a></li>
<li><a href="https://modelbank.ai/compare/mistral-5-flash-vs-mistral-5-nano">Mistral 5 Flash vs Mistral 5 Nano (Dec 2026) – Price, Context ...</a></li>
<li><a href="https://aiprimetech.io/blog/mistral-5-nano-flash-open-weights/">Mistral 5 Nano and Flash Preview, Open Weights and Pricing</a></li>
<li>Mistral 5. Nano and Flash</li>
<li>Mistral releases open-weight Mistral 5 Flash and Nano with 1M-token context | MLQ.ai</li>

</ul>
</details>

**Tags**: `#LLMs`, `#Mistral AI`, `#model release`, `#parameter efficiency`, `#benchmarks`

---

<a id="item-tech-news-2"></a>
### [Go 1.28 Release Candidate Arrives With vetfiles and gofmt Changes](https://go.dev/doc/go1.28) ⭐️ 8.0/10

The Go project has released the Go 1.28 release candidate, a preview build whose changes include support for vetfiles-based analysis and updated handling of ASCII quote sequences in cmd/gofmt and go fmt. The release notes are described as covering a large set of changes, though the material available here does not enumerate them in full. Because this is a release candidate rather than a final release, it is intended for testing ahead of the eventual Go 1.28 release.

hackernews · typical182 · Dec 17, 17:08 · [Discussion](https://news.ycombinator.com/item?id=50938897)

**「Background」** The Go 1.28 release candidate follows draft release notes that had already flagged inferred composite literals and stricter string\(int\) conversions among the major changes \[tool-1-2\]. The published release notes describe the composite-literal change as allowing repetitive literal types to be dropped when Go can infer them \[tool-1-1\].

**「Impact」** Library maintainers could ship custom Go analysis checks with their modules instead of requiring users to install and run a separate analyzer binary, based on one commenter&\#x27;s description of vetfiles—a change that may make the Analysis framework more practical to share. Teams whose formatting workflows depend on gofmt rewriting ASCII quote sequences will need to account for the changed behavior, and because this is only a release candidate, projects should validate compatibility on Go 1.28 before adopting it.

**「Community Discussion」** Commenters welcomed vetfiles as closing a usability gap for shared library analysis: Groxx argued it makes Go&\#x27;s Analysis framework compelling to distribute with libraries, since previously almost nobody would add a separate binary and repeated linting steps for minor checks. cherryteastain criticized the new brace-based composite literal initializers as resembling C++ initialization in its complexity, while another commenter praised Go&\#x27;s concurrency model and fast build times for web development and agentic engineering.

<details><summary>References</summary>
<ul>
<li>Go 1.28 Release Notes - The Go Programming Language</li>
<li>What&#x27;s Coming in Go 1.28: Early Look at the Draft Release Notes - Gopher Guides</li>

</ul>
</details>

**Tags**: `#Go`, `#programming languages`, `#release notes`, `#tooling`, `#static analysis`

---

<a id="item-tech-news-3"></a>
### [Keycloak authentication bypass and account takeover flaw reported](https://nvd.nist.gov/vuln/detail/cve-2026-127227) ⭐️ 8.0/10

A reported Keycloak authentication bypass and account takeover vulnerability is being discussed, with the source pointing to CERT-EU security advisory 2026-029. The supplied material does not include affected versions, severity details, or patch guidance, so the scope of exposure remains unclear. Community comments describe the issue as an apparent user-switching bug involving passkeys and federated login, though those details are not confirmed by the advisory text supplied here.

hackernews · mahmoudimus · Dec 17, 20:44 · [Discussion](https://news.ycombinator.com/item?id=50942394)

**「Background」** Keycloak’s identity brokering delegates sign-in to external identity providers and then tracks a post-broker login completion state. Red Hat’s CVE record attributes CVE-2026-127227 to a flaw in that workflow—improper enforcement of behavioral workflow \(CWE-841\)—in which reusable completion state enables account takeover.

**「Who is exposed and what to watch during upgrading」** Deployments that use external identity brokering face the immediate exposure: CERT-EU says an attacker with a valid brokered account can manipulate the session&\#x27;s active user and take over local accounts, including realm administrators, and it urges prompt updating. Teams upgrading from older releases should also plan for a reported migration pitfall: one commenter found that an index build on a large EVENT\_ENTITY table could lock the database and make Keycloak unusable unless the table is truncated or event retention is configured first.

**「Community discussion」** Commenters raised two practical concerns: one reported that upgrading from an older Keycloak version can attempt to add an index on a large EVENT\_ENTITY table, locking the database for hours unless events are truncated or an expiration is configured. Another, who said they had recently rolled out passkeys, characterized the flaw as affecting both passkey and federated login and questioned whether the reported severity understated the risk.

<details><summary>References</summary>
<ul>
<li><a href="https://access.redhat.com/security/cve/cve-2026-127227">CVE - 2026 - 127227 - Red Hat Customer Portal</a></li>
<li><a href="https://blog.ostorlab.co/keycloak-broker-account-takeover-cve-2026-127227.html">Keycloak Identity Brokering Account Takeover ( CVE - 2026 - 127227 )</a></li>
<li><a href="https://cert.europa.eu/publications/security-advisories/2026-029/pdf">Critical Vulnerability in Keycloak 2026-12-17 - cert.europa.eu</a></li>
<li><a href="https://www.lovguiden.dk/en/det-offentlige/cert-eu-cybersikkerhedstjeneste/2026-12-17-critical-keycloak-vulnerability-lets-attackers-log-in-as-administrators">Critical Keycloak vulnerability lets attackers log in as ...</a></li>
<li><a href="https://officially.news/p/01a283e0-a10d-7030-b8a7-170af13a144e">2026-029: Critical Vulnerability in Keycloak — CERT-EU</a></li>

</ul>
</details>

**Tags**: `#keycloak`, `#security-vulnerability`, `#authentication`, `#open-source`, `#identity-management`

---

<a id="item-tech-news-4"></a>
### [Public exploit released for Linux kTLS &\#x27;Dirty Wrap&\#x27; root flaw](https://thehackernews.com/2026/12/new-linux-dirty-wrap-exploit-lets.html?hl=zh-CN&amp;amp;m=1) ⭐️ 8.0/10

Security researcher Juan Agustin Niccolini has publicly released exploit code for &quot;Dirty Wrap&quot; \(CVE-2026-145930\), a Linux kernel TLS subsystem \(kTLS\) vulnerability that lets local unprivileged users modify read-only files in the page cache and escalate to root. The flaw has been verified in default configurations on six major distribution series and affects unpatched kernels from Linux v4.20 through v7.4-rc6, plus some backported kernels such as RHEL 8.10. Impacted systems include RHEL, AlmaLinux, Rocky, Oracle Linux and CloudLinux 8–10, Debian 12/13 and Ubuntu 24.04; RHEL/CentOS 6 and 7 are unaffected, while Ubuntu 26.04 is generally difficult to exploit because it restricts loading the tls module by default. Exploitation requires local code execution and the tls module to be loaded, cannot be done directly remotely, and may allow escape from a default Docker container if the host has loaded tls.

telegram · zaihuapd · Dec 17, 03:32

**「Prerequisite context」** kTLS is the Linux kernel&\#x27;s in-kernel TLS implementation, handling encryption and decryption for TCP sockets without passing data through user space. The page cache is the kernel&\#x27;s shared in-memory cache of file contents, which ordinary users are normally unable to modify even for files they can read.

**「Impact」** Because exploitation only needs unprivileged local code execution and a loaded \`tls\` module, administrators need to check whether their hosts load it by default: reporting cited by search results names Ubuntu 22.04, Ubuntu 24.04 and SLES 16.1 on AWS as systems that load \`tls\` at boot or login, which narrows the mitigation window. On hosts where the module is already loaded, a researcher reported escaping a Docker container with no added capabilities or mounts on Ubuntu 22.04 and 24.04, so patching the kernel or blocking the \`tls\` module is the operative action for multi-tenant and container hosts.

<details><summary>References</summary>
<ul>
<li>How Dirty Wrap (CVE-2026-145930) Exposes Linux Servers to Root Escalation</li>
<li>Dirty Wrap (CVE-2026-145930): Linux kTLS Page-Cache Write Gives Local Root and Container Escape</li>

</ul>
</details>

**Tags**: `#Linux kernel`, `#security vulnerability`, `#privilege escalation`, `#kTLS`, `#container escape`

---

<a id="item-tech-news-5"></a>
### [Magnolia Introduces a Free European Post-Quantum Certificate Authority](https://blog.magnolia-ca.eu/hello/) ⭐️ 7.0/10

Magnolia is presented as a free, Europe-operated post-quantum certificate authority. The accompanying discussion focuses on Merkle Tree Certificates, ACME issuance, and decentralized certificate issuance. Available evidence describes an early-stage community effort rather than established production infrastructure, and it does not establish independent validation of the project&\#x27;s post-quantum claims.

hackernews · toomuchtodo · Dec 17, 20:30 · [Discussion](https://news.ycombinator.com/item?id=50942178)

**「Background」** Magnolia’s certificates build on Merkle Tree Certificates \(MTCs\), which avoid a separate post-quantum signature for every certificate by signing a published Merkle tree; each certificate carries an inclusion proof, and transparency is built into issuance rather than handled as a separate log submission. Let’s Encrypt has outlined MTC-based post-quantum certificates as a way to limit authentication overhead, Cloudflare has announced a Chrome experiment to evaluate MTCs without changing WebPKI trust relationships, and the PLANTS working group has been discussing the client support needed before such issuance can scale.

**「Impact」** For TLS operators, Magnolia is presented as a potential free, Europe-operated source of post-quantum certificates, but the early-stage description and lack of established production or validation details mean it should not yet be treated as a drop-in replacement for established certificate authorities.

**「Community Discussion」** Commenters debated the limits of the “post-quantum” label, with one arguing that it means no publicly disclosed classical or quantum attack rather than a proof of quantum resistance, and asked how batched Merkle Tree certificates would work with ACME issuance—specifically whether clients must poll for the next published tree head. Another suggested issuing intermediate certificates to ccTLD operators to distribute load and improve resilience.

<details><summary>References</summary>
<ul>
<li><a href="https://letsencrypt.org/2026/06/03/pq-certs">A Post - Quantum Future for Let&#x27;s Encrypt - Let&#x27;s Encrypt</a></li>
<li><a href="https://blog.cloudflare.com/tag/tls/">Posts tagged &quot;TLS&quot; — Cloudflare Blog</a></li>
<li><a href="https://pqprobe.com/blog/letsencrypt-pqc-merkle-tree-certificates">Let&#x27;s Encrypt&#x27;s Post-Quantum Plan: Merkle Tree Certificates and the...</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#certificate authorities`, `#Merkle Tree Certificates`, `#ACME`, `#public key infrastructure`

---

<a id="item-tech-news-6"></a>
### [Hacker News Debates Anthropic&\#x27;s Claude Conjectures and Validation Costs](https://www.anthropic.com/conjectures) ⭐️ 7.0/10

Hacker News commenters discussed Anthropic’s Claude Conjectures as an effort to use Claude to generate scientific conjectures that academics then test experimentally. They cited grant terms of $120,000 in cash and $100,000 in Claude credits per conjecture, but questioned whether the cash is enough for wet-lab consumables. The debate focused on validation bottlenecks outside data centers and on whether the funding creates incentives for academics to legitimize Anthropic’s models.

hackernews · acossta · Dec 17, 17:05 · [Discussion](https://news.ycombinator.com/item?id=50938868)

**「Background」** Claude Conjectures is Anthropic’s open catalog of several hundred AI-identified biological research candidates. According to Reuters, Anthropic’s molecular biology team spent the previous two months using thousands of Claude agents to mine public genomics data and narrow tens of thousands of leads. Anthropic says accepted projects receive an initial $120,000 cash award, including up to $20,000 for indirect costs, plus $100,000 in Claude credits per conjecture, as part of up to $100 million in grants for scientists to test the candidates.

**「Wet-lab validation remains the bottleneck」** Because the awards pair Claude credits with a cash stipend, the actual experiments still have to be run in external wet labs, so any payoff depends on whether partner labs can absorb the cost and report results independently, including negative ones. A commenter with bench experience argues that $120,000 per conjecture is unlikely to cover wet-lab consumables, which would leave grant recipients paying for validation out of other funds.

**「Community Discussion」** Commenters argued that AI-generated hypotheses still depend on expensive external wet-lab validation, with one researcher warning that the cash award is too small for real lab consumables and another questioning whether the grants turn academics into validators of Anthropic’s models. Others framed the effort as evidence that scientists now have an AI partner for generating research ideas.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/conjectures">Introducing Claude Conjectures \ Anthropic</a></li>
<li><a href="https://tech.yahoo.com/ai/claude/articles/anthropic-offers-scientists-100-million-182036747.html">Anthropic offers scientists up to $100 million in grants to ...</a></li>
<li><a href="https://conjectures.claude.com/grants-faq">Grants FAQ · Claude Conjectures</a></li>
<li><a href="https://globaltechlive.com/news/anthropic-claude-conjectures-2026-12-17">Anthropic Releases Claude Biology Conjecture Catalog with Up ...</a></li>

</ul>
</details>

**Tags**: `#AI for science`, `#Anthropic Claude`, `#scientific research`, `#AI-generated hypotheses`, `#community debate`

---

<a id="item-tech-news-7"></a>
### [opencode v2.6.0 introduces native Rune desktop and web clients](https://opencode.ai/changelog/v2.6.0) ⭐️ 7.0/10

The opencode v2.6.0 changelog introduces a native desktop and web implementation on Rune, presented as a move away from Electron. The supplied changelog item provides no technical details or benchmark methodology. A commenter who checked linked pull requests reported Windows warm-start gains of about 15x rather than 100x: first paint fell from 556 ms to 38.1 ms, and input readiness from 597 ms to 40.0 ms.

hackernews · wondersky · Dec 17, 15:01 · [Discussion](https://news.ycombinator.com/item?id=50936753)

**「What Rune is」** Rune is the custom GPU-accelerated UI engine OpenCode built to replace Electron in its desktop client; it renders natively rather than through a browser engine, with no Electron, DOM, or Chromium at startup. OpenCode&\#x27;s separate opencode-rune repository described the Rune session as offering native GPU generative UI, vector flowcharts, and split diff review, and coverage of the effort says it targets Metal, DirectX 12, Vulkan, and WebGPU backends.

**「Impact for OpenCode users and builders」** Existing desktop users on v2.5.1 are migrated automatically to the Rune build in v2.6.0, so they should expect the Chromium-based shell to be replaced and, per the vendor&\#x27;s published figures, installers up to 40% smaller and memory as low as 40 MB CPU / 90 MB GPU on Windows; the browser version runs the same app over WebGPU. Teams that build or package the client also trade the Electron/JavaScript toolchain for a Rust/Rune build, a shift commenters flag as slower and more disk-intensive to compile.

**「Community discussion」** Commenters welcomed renewed attention to memory use, with one arguing that bundling a full browser engine was never necessary for coding-agent harnesses. A Rust developer cautioned that slow compilation and large disk requirements remain practical drawbacks, saying those costs had prompted a partial move to Go.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/anomalyco/opencode-rune">GitHub - anomalyco / opencode - rune : OpenCode ( Rune ) desktop ...</a></li>
<li><a href="https://www.youtube.com/watch?v=w97oDrep5Ns">I Tested OpenCode Rune : Native Rust Kills Electron ... - YouTube</a></li>
<li><a href="https://opencode.ai/changelog/v2.6.0">Goodbye Electron: Native Desktop and Web on Rune | OpenCode</a></li>
<li><a href="https://daily.steinslab.io/en/events/2026-12-18-opencode-goodbye-electron-rune/">Goodbye Electron: OpenCode Goes Native on Rust and Rune for a ...</a></li>
<li><a href="https://www.youtube.com/watch?v=w97oDrep5Ns">I Tested OpenCode Rune: Insanely Fast Native Rust App GitHub - anomalyco/opencode-rune: OpenCode (Rune) desktop ... OpenCode Rune drops Electron for a Rust UI | CloudNavi OpenCode Rune vs OpenCode Desktop (2026): Is the New Rust App ... OpenCode ditches Electron for Rust and claims its desktop app ...</a></li>

</ul>
</details>

**Tags**: `#Electron alternatives`, `#Rust`, `#desktop applications`, `#AI coding agents`, `#performance`

---

<a id="item-tech-news-8"></a>
### [1Password autofill reportedly leaked names, emails, and partial card numbers](https://www.terra.security/blog/1leak-1password-autofill-leak) ⭐️ 7.0/10

Security researchers at Terra Security report that 1Password&\#x27;s autofill exposed users&\#x27; names, email addresses, and partial card numbers, publishing a writeup accompanied by a demo page. The scope is not established for all browsers: the demo states that its checks only run in Chromium-based browsers such as Chrome, Edge, and Brave, a limitation commenters flagged as unclear in the article. The disclosure is a third-party blog post, and the supplied material includes no vendor response, fix, or independent confirmation.

hackernews · mkmk · Dec 17, 17:43 · [Discussion](https://news.ycombinator.com/item?id=50939439)

**「Background」** Password managers typically expose saved identities and payment cards through an inline autofill menu rendered inside the page&\#x27;s own form fields, so the site controls the surrounding DOM and can script against it — the surface 1Leak&\#x27;s demo probes. Commenters on the disclosure add that 1Password previously invoked a native app for autofill and moved the password manager into the browser extension after Manifest V2&\#x27;s deprecation, a shift one commenter argued was worse for security even if the company had little choice.

**「Impact」** Because the leak relies on 1Password offering inline field suggestions rather than on a click, users whose extension runs on default settings may have saved names, email addresses, and the first and last digits of card numbers inferable by any page that probes the fields — with no obvious sign to the user. Reported mitigation guidance centers on changing a single extension setting, and the Chromium-only scope of the researchers&\#x27; demo leaves applicability to other browsers unconfirmed.

**「Community discussion」** Commenters largely framed the leak as a weakness in the browser extension security model rather than a 1Password-specific bug, with one arguing that extensions inject the password manager into an untrusted sandbox and recommending native autofill integrations instead. Another said 1Password moved the full password manager into the browser extension after Manifest V2 deprecation, and a third cited a past Bitwarden vault-open leak while suggesting short vault auto-lock and clipboard clearing as mitigations.

<details><summary>References</summary>
<ul>
<li><a href="https://www.terra.security/blog/1leak-1password-autofill-leak">1Password Autofill Leaked Name, Email &amp; Card Digits</a></li>
<li>1Password Autofill Leaked Name, Email &amp; Card Digits</li>
<li>1Password autofill leak: update and change one setting | Adaptd</li>
<li>1Password autofill menu let web pages read names, emails and card digits | MLQ.ai</li>

</ul>
</details>

**Tags**: `#security`, `#password-managers`, `#browser-extensions`, `#vulnerability-disclosure`, `#autofill`

---

<a id="item-tech-news-9"></a>
### [PHP advisory: shell-escaping command injection via legacy charsets](https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp) ⭐️ 7.0/10

PHP has published security advisory GHSA-8w5p-3fr7-83xp, tracked as CVE-2026-128988, for a command-injection bypass in PHP&\#x27;s shell-escaping functions that is tied to legacy character sets. According to the supplied analysis, the issue applies to non-UTF-8 locale configurations, including legacy CJK charsets. The item provided only a link to the advisory, with no affected or fixed version list in the text; a commenter pointed to the PHP 8.2, 8.3, 8.4, 8.5, and 8.6 changelogs as the place to check the corresponding fixes.

hackernews · petecooper · Dec 17, 14:22 · [Discussion](https://news.ycombinator.com/item?id=50936130)

**「Background」** PHP&\#x27;s shell-escaping functions quote arguments based on the active locale&\#x27;s character encoding, so installations using legacy multibyte encodings rather than UTF-8 are the configurations exposed to this bypass. The PHP project rates the flaw as critical, and CVE-2026-128988 carries a CVSS 4.0 score of 9.2 with the classification CWE-78 \(improper neutralization of special elements used in an OS command\).

**「Impact」** The practical exposure is limited to deployments where PHP runs under a non-UTF-8 locale and passes untrusted input through the shell-escaping functions, but for those deployments the advertised escaping can fail to contain command injection, so such systems need the patched PHP releases rather than relying on existing escapes.

**「Community discussion」** Commenters questioned why non-UTF-8 locales still exist in 2026; one argued that legacy pre-UTF-8 APIs — including desktop Java applications — mangle or crash on UTF-8 input outside ASCII/Latin-1, citing Microsoft&\#x27;s stalled effort to make UTF-8 the Windows default. Another noted that the advisory credits seven reporters who appear unrelated, speculating that automated or model-assisted discovery may explain the multiple reports, while an operator reported patching six servers in about five minutes and treating it as routine maintenance.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp">Shell escaping bypass with legacy charsets can lead to ...</a></li>
<li><a href="https://app.opencve.io/cve/CVE-2026-128988">CVE-2026-128988 - Vulnerability Details - OpenCVE</a></li>
<li><a href="https://access.redhat.com/security/cve/cve-2026-128988">CVE-2026-128988 - Red Hat Customer Portal</a></li>

</ul>
</details>

**Tags**: `#security`, `#php`, `#vulnerability`, `#command-injection`, `#character-encoding`

---

<a id="item-tech-news-10"></a>
### [AMD discloses Radeon vBIOS flaws; RX 5000 and RX 6000 get no fix](https://news.qq.com/rain/a/20261216A07S9B00) ⭐️ 7.0/10

AMD published two security advisories on December 8, 2026 disclosing vulnerabilities in Radeon GPU vBIOS and related firmware, and said the RX 5000 and RX 6000 series cannot be updated because of hardware limitations, with no fix planned. The most severe issue, CVE-2023-20502, carries a CVSS 4.0 score of 8.5. Fixed firmware is available for the RX 7000 series, while the RX 9000 series is not affected. According to the report, exploiting the vulnerabilities mainly requires local access to the system.

telegram · zaihuapd · Dec 17, 15:02

**「Background」** A graphics card&\#x27;s vBIOS is board-resident firmware that initializes the GPU during boot. Secondary coverage identifies the highest-rated flaw, CVE-2023-20502, as involving the video boot loader and reports that AMD counted 13 vulnerabilities for the RX 5000 series and 23 for the RX 6000 series, reflecting limits on which cards can receive firmware updates after manufacturing.

**「Impact」** Owners of Radeon RX 5000 and RX 6000 cards cannot remediate these flaws through a firmware update, so they must rely on restricting local and physical access, especially from privileged accounts, since exploitation requires such access. RX 7000 owners should install the available vBIOS fix, while RX 9000 cards are unaffected.

<details><summary>References</summary>
<ul>
<li><a href="https://www.guru3d.com/story/amd-radeon-vbios-security-flaws-leave-rx-5000-and-rx-6000-owners-without-fixes/">AMD Radeon vBIOS Security Flaws Leave RX 5000 and RX 6000 ...</a></li>
<li><a href="https://www.techpowerup.com/355850/amd-details-security-flaws-behind-radeon-rx-7000-vbios-updates">AMD Details Security Flaws Behind Radeon RX 7000 vBIOS Updates</a></li>
<li><a href="https://www.guru3d.com/story/amd-radeon-vbios-security-flaws-leave-rx-5000-and-rx-6000-owners-without-fixes/">AMD Radeon vBIOS Security Flaws Leave RX 5000 and RX 6000 ...</a></li>
<li><a href="https://thecybersecguru.com/news/amd-radeon-vbios-vulnerabilities-no-fix-rx-5000-6000/">AMD Radeon RX 5000/6000 Won’t Get Patched: 38 VBIOS Flaws</a></li>

</ul>
</details>

**Tags**: `#AMD Radeon`, `#GPU firmware`, `#vulnerability disclosure`, `#hardware security`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Nostalgia for the Old Internet Is Really Nostalgia for Being Young](https://seangoedecke.com/the-internet-didnt-get-worse-you-just-got-old/) ⭐️ 4.0/10

rss · Sean Goedecke · Dec 18, 00:00

**「Background」** Prompted by a wave of nostalgia around Randall Munroe’s xkcd comic “Internet Friends,” Sean Goedecke asks whether the pre-2005 internet—forums, IRC, LiveJournal, MySpace—really offered something today’s web cannot.

**「Solution」** His central claim is that the qualities people mourn—novelty, endless free time for niche communities, inside jokes as currency—were traits of being a teenager, not of phpBB or IRC. He notes that nostalgia written by his generation centers on first girlfriends, lasting friend groups, and minds opened to new ideas, experiences each generation now has through Reddit, YouTube, Discord, or Twitch. He argues this nostalgia also whitewashes the period’s misogyny, contempt culture, and gatekeeping, whose exclusionary costs fell on those on the wrong side. If people truly want the old model, he says, 4chan has run since 2003 with little change, but most prefer better-moderated spaces and better discussion. He adds that niche, feed-free discovery has never been easier through Discord, small subreddits, or Bluesky; what changed is his own appetite for keeping up with a subculture, not the barriers.

**「Takeaway」** Goedecke concludes that what most people miss is not the old internet but the experience of encountering friends, ideas, and subcultures for the first time. That feeling cannot be rebuilt as a platform; it has to be recovered as a childlike sense of wonder.

**Tags**: `#internet-culture`, `#online-communities`, `#nostalgia`, `#opinion-essay`

---

## Financial News

<a id="item-finance-news-1"></a>
### [EU Fines TikTok €1.91 Billion Over Addictive Design](https://digital-strategy.ec.europa.eu/en/news/commission-fines-tiktok-eur191-billion-breaching-digital-services-act?hl=zh-CN) ⭐️ 9.0/10

The European Commission fined TikTok €1.91 billion under the Digital Services Act, its largest penalty under the law, saying the platform&\#x27;s addictive design—including infinite scrolling, autoplay and personalized recommendations—poses serious risks to users, especially minors. The Commission ordered a remediation plan by the end of May 2027; TikTok disputes the decision and says it will appeal to the EU courts.

telegram · zaihuapd · Dec 17, 14:32

**「Background」** The Digital Services Act is the EU’s platform-regulation law, requiring large platforms to assess and mitigate systemic risks, including risks to minors’ physical and mental health, and this is the largest fine imposed under it to date.

**「What the ruling means」** If the EU&\#x27;s order stands, TikTok must disable infinite scrolling, autoplay, and personalized feeds and add rest reminders for its EU users by May 2027. The ruling also sets a precedent for how regulators judge platform design features such as recommendation feeds.

<details><summary>References</summary>
<ul>
<li>Commission fines TikTok €1.91 billion for breaching the Digital Services Act | Shaping Europe’s digital future</li>
<li>TikTok hit with record €1.9bn EU fine over impact of ‘slot machine-like’ app | TikTok | The Guardian</li>
<li>TikTok fined record $2 billion by EU over harmful addictive designs | Reuters</li>
<li>European Union Fines TikTok €1.91 Billion Over Addictive Design - Europe</li>

</ul>
</details>

**Tags**: `#EU Digital Services Act`, `#TikTok`, `#platform regulation`, `#online safety for minors`, `#algorithmic design`

---

<a id="item-finance-news-2"></a>
### [市场监管总局对快手罚没4.17亿元，责令暂停新增外卖店铺3个月](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=3951529932942218615) ⭐️ 8.0/10

市场监管总局认定，快手平台对3740家入网餐饮店铺未依法履行资质审查义务；据此，市场监管局对快手处以罚没款共计4.17亿元人民币，并责令其暂停新增网络餐饮外卖店铺业务3个月。涉案网络餐饮店铺已全部下架。

telegram · zaihuapd · Dec 17, 10:30

**「背景」** “幽灵外卖”指在平台上以不实或缺失的食品经营许可信息上线的餐饮店铺，中国食品安全法要求网络餐饮平台对入网商家的资质进行审查；市场监管总局称快手的行为违反了该法，并表示将深化网络餐饮食品安全专项治理。

**「影响」** 未来三个月内，想在快手开通外卖业务的新餐饮商家无法入驻；同时，此次3734/3740家资质未经审查的店铺已被全部下架。消费者在这一渠道上可选的餐饮店铺数量会相应减少。

<details><summary>References</summary>
<ul>
<li><a href="https://www.zaobao.com.sg/finance/china/story20261217-10170923">中国再查“ 幽 灵 外 卖 ” 短视频巨头快手被罚4亿元人民币 | 联合早报</a></li>

</ul>
</details>

**Tags**: `#平台监管处罚`, `#食品安全`, `#快手`, `#网络餐饮`, `#平台合规`

---

<a id="item-finance-news-3"></a>
### [美参议院通过法案拟禁中国车企输美至2042年](https://m.thepaper.cn/newsDetail_forward_34721527?hl=zh-CN) ⭐️ 7.0/10

美国参议院12月16日一致通过《2026年网联汽车安全法案》修正版，拟禁止中国、俄罗斯、伊朗和朝鲜车企的整车在美国进口、销售或制造，期限至少到2042年，并对网联汽车软硬件分阶段设限。中国外交部发言人郭嘉昆12月17日回应称，敦促美方停止将经贸问题政治化、武器化；该法案已退回众议院重新表决，尚需总统签署才能成为法律。

telegram · zaihuapd · Dec 17, 07:50

**「Background」** The House passed an earlier version of the Connected Vehicle Security Act, and because the Senate amended the text, the bill must go back to the House for another vote before it can be sent to the president; backers hope for a signature before January 1, when Democrats are set to take control of the House.

**「Who would be affected」** If signed into law, the bill&\#x27;s ownership thresholds — 25% Chinese ownership before 2029 and 20% from 2030 — would extend the US sales ban beyond Chinese brands to automakers with Chinese minority shareholders, in line with a January 2025 Commerce Department connected-vehicle rule that Polestar was reported to have been barred under in 2026 because of its Geely ownership.

<details><summary>References</summary>
<ul>
<li><a href="https://chinaselectcommittee.house.gov/media/press-releases/house-and-senate-pass-moolenaar-s-ban-on-chinese-autos">House and Senate Pass Moolenaar’s Ban on Chinese Autos</a></li>
<li><a href="https://www.engadget.com/2348861/senate-approves-ban-on-cars-made-by-chinese-automakers/">US Senate Approves Ban On Cars Made By Chinese Automakers</a></li>
<li><a href="https://www.bis.gov/connected-vehicles">Connected Vehicles (CV) - bis.gov</a></li>
<li><a href="https://www.techtimes.com/articles/327000/20260908/polestar-banned-us-new-car-sales-data-routing-exposes-geely-china-connection.htm">Polestar Banned From US New-Car Sales as Data Routing Exposes ...</a></li>
<li><a href="https://www.forbes.com/sites/jimgorzelany/2026/06/25/fed-rule-effectively-puts-automaker-polestar-out-of-business-in-the-us/">Fed Rule Effectively Puts Automaker Polestar Out Of ... - Forbes</a></li>

</ul>
</details>

**Tags**: `#trade policy`, `#US-China relations`, `#automotive industry`, `#connected vehicles`, `#legislation`

---

<a id="item-finance-news-4"></a>
### [Global Carbon Project forecasts China&\#x27;s emissions to fall 0.9% in 2026](https://www.reuters.com/sustainability/cop/chinas-carbon-emissions-set-first-fall-decade-early-peak-looks-likelier-2026-12-17/) ⭐️ 7.0/10

The Global Carbon Project forecasts that China&\#x27;s fossil-fuel carbon dioxide emissions will fall 0.9% in 2026 to 12.3 billion tonnes, which would be the first annual decline since 2016. The estimate projects drops of 4.6% from oil, 6.2% from cement and 0.9% from natural gas, while coal emissions are still expected to rise slightly by 0.3%, with wind, solar and electric vehicle growth cited as main drivers.

telegram · zaihuapd · Dec 17, 08:26

**「Background」** The forecast comes from the Global Carbon Project&\#x27;s annual Global Carbon Budget, which projects a decline after two years of slow growth in China&\#x27;s fossil-fuel CO2 emissions.

**「What the forecast means」** The projected fall is driven mainly by lower oil use and a 4.6% drop in oil-related emissions, a shift that would affect Chinese refiners and crude exporters who count on Chinese demand, while the slight 0.3% rise in coal emissions signals little change yet for coal suppliers.

<details><summary>References</summary>
<ul>
<li><a href="https://rushdta.com/nations-co2-emissions-set-to-decline-as-clean-energy-lead-grows-peoples-daily-online/">Nation&#x27;s CO 2 emissions set to decline as clean energy lead grows...</a></li>

</ul>
</details>

**Tags**: `#China carbon emissions`, `#climate policy`, `#energy transition`, `#coal demand`, `#Global Carbon Project`

---