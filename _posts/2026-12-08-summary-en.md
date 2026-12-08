---
layout: default
title: "Horizon Summary: 2026-12-08 (EN)"
date: 2026-12-08
lang: en
---

> From 40 items, 13 important content pieces were selected

---

**Technology News**
1. [Unprivileged Linux users can hijack TCP ports on kernels since 4.11](#item-tech-news-1) ⭐️ 8.0/10
2. [Zero-day RCE found in Zoom&\#x27;s custom video codec](#item-tech-news-2) ⭐️ 8.0/10
3. [TeamViewer Patches CVSS 10.0 Client RCE Vulnerability Chain](#item-tech-news-3) ⭐️ 8.0/10
4. [Report describes 21-year-old Linux kernel IPv6 firewall bypass flaw](#item-tech-news-4) ⭐️ 7.0/10
5. [Field Workers Are Vibe-Coding Their Own Internal Tools](#item-tech-news-5) ⭐️ 7.0/10
6. [Blog Post Argues GitHub Needs Collective Moderation Primitives](#item-tech-news-6) ⭐️ 7.0/10
7. [GitHub opens Copilot Fusion model routing to all plans](#item-tech-news-7) ⭐️ 7.0/10
8. [NVIDIA, Microsoft, OpenAI and Notion Form AI Agent Interoperability Alliance](#item-tech-news-8) ⭐️ 7.0/10
9. [Anthropic trial: Claude Code adds 14% more social-science projects, no paper increase](#item-tech-news-9) ⭐️ 7.0/10
10. [UK to ban under-16s from major social media from May 2027](#item-tech-news-10) ⭐️ 7.0/10
11. [Microsoft releases Sico-GUI Android agent models built on Qwen 3.5](#item-tech-news-11) ⭐️ 7.0/10

**Financial News**
1. [Fed Expected to Raise Rates to 4%–4.25% as Inflation Stays Above Target](#item-finance-news-1) ⭐️ 7.0/10
2. [Tesla Ends Talks Over Potential SpaceX Business Combination](#item-finance-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Unprivileged Linux users can hijack TCP ports on kernels since 4.11](https://www.openwall.com/lists/oss-security/2026/12/07/3) ⭐️ 8.0/10

A writeup linked from an oss-security post describes a Linux TCP port-hijacking flaw, present since kernel 4.11, that lets an unprivileged local user take over a port a legitimate service believes it owns. The issue requires local access rather than being remotely reachable, and the item names no CVE or fixed kernel version. Exposure is conditional: commenters reading the writeup say systems are not vulnerable where the legitimate service also listens on IPv6 or where the port is below 1024, since binding privileged ports requires extra capability. One commenter reports having already updated to a fixed kernel whose changelog entry for the bug is very terse.

hackernews · acossta · Dec 7, 21:06 · [Discussion](https://news.ycombinator.com/item?id=50800677)

**「Binding behavior behind the bug」** Linux resolves TCP \`bind\(\)\` requests against wildcard addresses such as \`0.0.0.0\` and \`\[::\]\` according to address family, dual-stack settings, and socket options, so two processes can contend for the same port number. The reported flaw, present in kernels since 4.11, exploits that binding behavior so an unprivileged local process can claim a port before the intended service does. Commenters note that exposure depends on configuration: a legitimate service listening on IPv6, and ports below 1024 covered by the kernel&\#x27;s privilege check, are not vulnerable in the same way.

**「Mitigation and patching」** Administrators running unpatched kernels should update to a corrected stable release; the mainline fix landed in Linux 7.4-rc4 on November 22, 2026, with corrected stable releases reported on December 6. If updating is not immediately possible, restricting unprivileged port binding or limiting which ports each service may bind can prevent exploitation, but this requires system-specific configuration and may disrupt existing services.

**「Community Discussion」** Commenters judged the main risk to be shared machines such as bastion or jump hosts, where someone who already has a shell could use the bug, and one suggested auditd rules as a way to catch the attempt. Others debated the boundaries: one argued IPv6-listening services and ports below 1024 are safe, while another read the code as showing the reverse case also works — an IPv6-only listener can be attacked by seeding an IPv4 bind and then binding dual-stack — and a third proposed SELinux port labeling as a possible mitigation.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/08/1">oss-security - Re: CVE-2026-143532: Linux TCP port hijack by ...</a></li>
<li><a href="https://brandefense.io/security-news/linux-tcp-port-hijack-cve-2026-143532/">Linux TCP Port Hijack: Kernel Fixes - Brandefense</a></li>

</ul>
</details>

**Tags**: `#Linux kernel`, `#TCP/IP`, `#security vulnerability`, `#port hijacking`, `#local privilege escalation`

---

<a id="item-tech-news-2"></a>
### [Zero-day RCE found in Zoom&\#x27;s custom video codec](https://mrbruh.com/zoom/) ⭐️ 8.0/10

A technical writeup at mrbruh.com documents the discovery of a zero-day remote code execution vulnerability in Zoom&\#x27;s custom video codec. The supplied material identifies the affected component as Zoom&\#x27;s custom codec but does not specify affected versions, exploit conditions, disclosure timeline, or whether Zoom has fixed or acknowledged the issue.

hackernews · mtlynch · Dec 8, 01:32 · [Discussion](https://news.ycombinator.com/item?id=50803168)

**「Context」** The writeup centers on zlt.dll, which the author identifies as Zoom&\#x27;s own video encoder/decoder rather than a codec supplied by the operating system. The author says the investigation was prompted by an earlier security researcher&\#x27;s account of using AI to locate a Zoom zero-day RCE in under 24 hours, and this follow-up work examined the codec directly.

**「Impact」** Because the flaw lives in the codec that handles call video rather than in a link or attachment, the exposure path runs through media received from other participants, making a client update — not user caution — the relevant mitigation. Zoom&\#x27;s security bulletin page directs users to update the Zoom app to the latest version to get the latest fixes and security improvements \[tool-3-1\], and since the writeup documents a zero-day, readers should confirm that a fix for this codec issue has actually shipped before assuming they are covered. Zoom&\#x27;s August 2026 patches for a separate zero-click RCE in its annotation feature, which let a meeting participant execute code on another participant&\#x27;s machine, show that flaws in this client-side surface have recently recurred \[tool-3-3\].

**「Community discussion」** One commenter reported that a Zoom call under a non-admin account left a scheduled update task running hourly even when that user was logged out, and that the task later caused online proctored-exam software to flag an unauthorized program and kick the user out; this is a user anecdote about Zoom&\#x27;s updater, not confirmation of the codec vulnerability. Another commenter objected to the author&\#x27;s personal remarks about ADHD and burnout rather than addressing the technical findings.

<details><summary>References</summary>
<ul>
<li>Finding a zero-day RCE in Zoom&#x27;s custom video codec | MrBruh&#x27;s Epic Blog</li>
<li>Finding a zero-day RCE in Zoom&#x27;s custom video codec | MrBruh&#x27;s Epic Blog</li>
<li><a href="https://www.zoom.com/en/trust/security-bulletin/">Zoom Security Bulletins</a></li>
<li><a href="https://www.securityweek.com/zoom-patches-zero-click-code-execution-vulnerability/">Zoom Patches Zero-Click Code Execution Vulnerability</a></li>

</ul>
</details>

**Tags**: `#security`, `#vulnerability-research`, `#reverse-engineering`, `#video-codec`, `#zoom`

---

<a id="item-tech-news-3"></a>
### [TeamViewer Patches CVSS 10.0 Client RCE Vulnerability Chain](https://www.teamviewer.com/en/resources/trust-center/security-bulletins/tv-2026-1017/) ⭐️ 8.0/10

TeamViewer released fixes for a CVSS 3.1 10.0 vulnerability chain that could allow remote code execution over the network in its clients, with desktop version 15.84.7 among the patched releases. TeamViewer said there is no indication the flaw has been exploited and is withholding technical details for now. As a precaution, it added server-side protection so devices running an affected version accept connections only from partners that have successfully connected before; users who cannot update immediately are advised to stop the relevant applications and services.

hackernews · gaybees · Dec 7, 11:35 · [Discussion](https://news.ycombinator.com/item?id=50793983)

**「Context」** TeamViewer clients are the endpoint applications used to start or accept remote-support sessions, so a code-execution flaw in them affects both the person providing support and the machine being accessed. A CVSS 3.1 score of 10.0 is the scale&\#x27;s maximum severity rating, indicating the most severe combination of exploitability and impact. TeamViewer assigned that rating to the client vulnerability chain while withholding technical details and saying it has no indication of exploitation.

**「Impact」** Until affected clients are updated, TeamViewer&\#x27;s server-side mitigation blocks new inbound partner connections to them, so restoring full connectivity requires installing the fixed version.

**「Community discussion」** Commenters focused on reducing exposure, with one saying they prefer browser-based access over installing desktop clients and another asking for a client-only mode that lets them provide support without allowing anyone to access their machine, analogous to SSH&\#x27;s client/server split.

**Tags**: `#security`, `#vulnerability`, `#TeamViewer`, `#remote-access`, `#patching`

---

<a id="item-tech-news-4"></a>
### [Report describes 21-year-old Linux kernel IPv6 firewall bypass flaw](https://orca.security/resources/blog/21-year-old-linux-kernel-flaw-enables-firewall-bypass-via-crafted-ipv6-packets/) ⭐️ 7.0/10

A new report describes a 21-year-old flaw in the Linux kernel&\#x27;s IPv6 packet handling that can bypass firewalls using crafted packets, a concern for administrators and systems engineers who rely on IPv6 filtering. The supplied item does not provide a CVE identifier, affected kernel versions, patch status, or exploitation evidence, so practical exposure remains unclear.

hackernews · talboren · Dec 7, 21:20 · [Discussion](https://news.ycombinator.com/item?id=50800830)

**「Background」** The bug is tracked as CVE-2026-139281 and affects Linux Netfilter, the kernel packet-filtering subsystem. Stateful Linux firewalls rely on Netfilter connection tracking, which must reassemble IPv6 fragments before rules can be applied; this flaw sits in that fragment-reassembly path.

**「Patch requirement」** Hosts and routers running kernels from 2.6.15 through 7.3.x with IPv6 connection tracking enabled are exposed: crafted IPv6 fragments can pass stateful iptables or nftables rules and reach services the firewall was configured to block, so existing rule sets do not mitigate the flaw. Administrators need to install the first patched kernel release for their branch, which the CVE&\#x27;s affected ranges identify as the initial fixed versions.

**「Community discussion」** Commenters treated fragmentation as the recurring culprit: one described IPv4 and IPv6 fragments causing “packets-of-death” on an embedded network device, and another argued that most firewall bypasses involve fragmentation. A separate comment noted the issue had already been discussed on Hacker News three days earlier.

<details><summary>References</summary>
<ul>
<li><a href="https://orca.security/resources/blog/21-year-old-linux-kernel-flaw-enables-firewall-bypass-via-crafted-ipv6-packets/">Linux Kernel CVE-2026-139281: IPv6 Firewall Bypass | Orca</a></li>
<li><a href="https://thehackernews.com/2026/12/critical-21-year-old-linux-kernel-flaw.html">Critical 21-Year-Old Linux Kernel Flaw Lets Attackers Bypass ...</a></li>
<li><a href="https://orca.security/resources/blog/21-year-old-linux-kernel-flaw-enables-firewall-bypass-via-crafted-ipv6-packets/">Linux Kernel CVE-2026-139281: IPv 6 Firewall Bypass | Orca</a></li>
<li><a href="https://thehackernews.com/2026/12/critical-21-year-old-linux-kernel-flaw.html">Critical 21-Year-Old Linux Kernel Flaw Lets Attackers Bypass ...</a></li>

</ul>
</details>

**Tags**: `#linux-kernel`, `#ipv6`, `#firewall-bypass`, `#security-vulnerability`, `#netfilter`

---

<a id="item-tech-news-5"></a>
### [Field Workers Are Vibe-Coding Their Own Internal Tools](https://fig.blue/posts/they-are-vibecoding-in-the-field/) ⭐️ 7.0/10

A personal essay argues that field workers and other non-engineers are turning to AI-assisted “vibe coding” to build their own tools when internal software creates friction. The piece is illustrated by commenter anecdotes: one says they help resource-constrained countries develop maritime surveillance tools, and a Retool employee recounts a U.S. Navy payment that traced to an Army Corps of Engineers port-dredging problem. No independent measurement or shipped product is reported; the evidence is largely anecdotal.

hackernews · nathanfig · Dec 7, 17:00 · [Discussion](https://news.ycombinator.com/item?id=50797510)

**「What vibe coding is」** Vibe coding is an informal practice of building software by prompting an AI model in natural language and iterating on the generated code instead of writing it line by line. It lowers the barrier for people without formal software training to produce small, purpose-built tools, which is the pattern the Hacker News discussion describes in field and internal-tooling settings.

**「Impact」** For organizations, the concrete consequence is a governance choice: commenters report management edicts banning vibe-coded tools to preserve the current tool’s internal political power, while other teams embrace them by making APIs easier to consume.

**「Community discussion」** Commenters are divided on whether vibe-coded internal tools are useful shadow innovation or a governance problem: one reports bans intended to protect existing power structures, while another says teams can instead make sanctioned APIs easier to consume. A separate argument holds that the broader value is unlocking pent-up creativity among people who lacked the time or money to learn engineering.

**Tags**: `#vibe coding`, `#AI-assisted development`, `#internal tooling`, `#shadow IT`, `#public sector`

---

<a id="item-tech-news-6"></a>
### [Blog Post Argues GitHub Needs Collective Moderation Primitives](https://blog.yossarian.net/2026/12/07/github-needs-collective-moderation-primitives) ⭐️ 7.0/10

A blog post by woodruffw argues that GitHub needs collective moderation primitives to help open-source maintainers handle spam and low-quality contributions. It is an opinion piece, and the supplied material contains no GitHub response, implementation, or concrete API proposal. Commenters describe bot- and agent-driven pull requests, stale contributions, and project-level restrictions as the backdrop for the request.

hackernews · woodruffw · Dec 7, 16:54 · [Discussion](https://news.ycombinator.com/item?id=50797440)

**「Existing moderation scope」** GitHub&\#x27;s current moderation controls — blocking a user, banning someone from a repository, or setting organization-level policy — are scoped to a single account or organization, as the post itself notes. There is no built-in mechanism for maintainers of separate repositories to share a blocklist or apply a moderation decision in bulk, which is the gap the argument for &quot;collective&quot; primitives responds to.

**「Community Discussion」** Commenters discuss different remedies: deckar01 cites a one-day gharchive analysis showing almost all users opened pull requests to only one repository and urges rate limits on unregistered bots, while marcyb5st proposes strikes for contributors who let pull requests go stale. Others note that some spam may come from well-intentioned developers accepting AI offers to open pull requests, that projects such as Lean already auto-close unsolicited pull requests unless a contributor is approved, and that collective moderation would need codified community standards so one project&\#x27;s rules do not punish contributors elsewhere.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.yossarian.net/2026/12/07/github-needs-collective-moderation-primitives">GitHub needs collective moderation primitives</a></li>
<li><a href="https://tldr.tech/story/e1850729-c2dc-4ce2-93f4-fecbf52a8708">GitHub lacks collective moderation primitives to counter… | TLDR</a></li>

</ul>
</details>

**Tags**: `#open-source`, `#github`, `#moderation`, `#ai-agents`, `#pull-requests`

---

<a id="item-tech-news-7"></a>
### [GitHub opens Copilot Fusion model routing to all plans](https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/) ⭐️ 7.0/10

GitHub has made Copilot Fusion available to all Copilot plans, adding automatic per-task model selection with three intensity tiers. GitHub claims the Fusion Max tier ranks first on the Artificial Analysis coding-agent index and costs about one-third per task compared with Claude Code using Opus 5.5; these performance and cost figures are the company&\#x27;s own claims. Usage is billed at the standard rates of the models selected, with paid plans receiving a 30% discount through the end of 2026.

telegram · zaihuapd · Dec 8, 00:23

**「Background」** Copilot Fusion builds on GitHub’s earlier HydraFusion multi-model orchestration and Auto model selection, packaging them into Standard, High, and Max effort levels across Copilot surfaces such as VS Code, the Copilot app, CLI, and JetBrains IDEs. The ranking GitHub cites comes from Artificial Analysis’s Coding Agent Index, a benchmark that gives equal weight to three programming evaluations and reports an aggregate agent score.

**「What routing means for Copilot users&\#x27; bills」** Because Copilot Fusion bills at each selected model&\#x27;s standard rates rather than a flat per-request fee, per-task spend will now vary with how the router tiers a job, so teams tracking AI coding costs should measure their own workloads instead of relying on headline comparisons. GitHub&\#x27;s &quot;one-third the cost&quot; framing is also narrower than it sounds: Artificial Analysis&\#x27;s October 28 comparison listed $5.59 per task for Fusion Max versus $11.42 for Claude Code with Opus 5.5 \(max\), roughly half. Paid plans do get a 30% discount through the end of 2026, which softens but does not eliminate that variability.

<details><summary>References</summary>
<ul>
<li><a href="https://hello.doclang.workers.dev/pwd9000/project-hydrafusion-github-copilot-stops-picking-a-model-and-starts-building-a-workflow-4lh5">From Project HydraFusion to GitHub Copilot Fusion : Model ...</a></li>
<li><a href="https://dataist.ai/news/github-copilot-fusion-nears-opus-5-5-at-half-the-benchmark-cost/">GitHub Copilot Fusion nears Opus 5.5 at half the benchmark cost</a></li>
<li>Copilot Fusion: #1 among coding agents, at one-third the cost - The GitHub Blog</li>
<li>GitHub Copilot Fusion orchestrates Anthropic and OpenAI models to balance performance and cost | Artificial Analysis</li>

</ul>
</details>

**Tags**: `#GitHub Copilot`, `#模型路由`, `#AI 编程智能体`, `#成本优化`, `#Artificial Analysis`

---

<a id="item-tech-news-8"></a>
### [NVIDIA, Microsoft, OpenAI and Notion Form AI Agent Interoperability Alliance](https://www.bloomberg.com/news/articles/2026-12-07/nvidia-openai-microsoft-unite-to-make-ai-agents-more-useful) ⭐️ 7.0/10

On December 7, NVIDIA, Microsoft, OpenAI and Notion announced an industry alliance to make AI agents share data and context across platforms. The effort was initiated by Notion, which approached Microsoft, with NVIDIA and OpenAI joining afterward; the stated goal is to fix fragmented multi-step enterprise agent tools that force users to re-upload documents and instructions when switching between them. A joint open letter says the group will start from existing specifications — MCP, AGENTS.md, Agent Skills and Agent Plugins — and extend them to fill standards gaps, while inviting other vendors to join or achieve compatibility through standard APIs. Internal state such as conversation history, long-term memory and user preferences stays on the originating platform and is not mandatorily shared. The announcement is an early statement of intent rather than published standards or shipped interoperability.

telegram · zaihuapd · Dec 8, 02:11

**「Existing agent standards」** MCP and AGENTS.md are existing conventions that the alliance treats as its starting point: MCP standardizes how an agent connects to external tools and data sources, while AGENTS.md gives a code repository a file of instructions for coding agents. The four companies published their commitment under the name &quot;Interoperable Context,&quot; and as of the announcement it named no new specification, release date, or product change.

**「Impact」** For developers and IT teams deploying multi-step agents, the practical effect depends on standards that do not yet exist: cross-vendor context handoff should not be assumed until the alliance publishes extensions or APIs. Because memory and preferences remain on the originating platform, even a compatible handoff will not automatically carry a user&\#x27;s history or settings to another vendor&\#x27;s agent, so teams may still need to pass context explicitly.

<details><summary>References</summary>
<ul>
<li><a href="https://explainx.ai/blog/interoperable-context-openai-nvidia-microsoft-notion-portable-agent-skills-memory-december-2026">Interoperable Context: OpenAI, Nvidia, Microsoft, Notion ...</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#interoperability standards`, `#MCP`, `#industry alliance`, `#enterprise AI`

---

<a id="item-tech-news-9"></a>
### [Anthropic trial: Claude Code adds 14% more social-science projects, no paper increase](https://www.anthropic.com/research/social-science-rct) ⭐️ 7.0/10

Anthropic reported that a randomized controlled trial gave 400 social-science researchers who had not previously used coding agents two months of free Claude Code starting in March. Six months later, the treatment group had started 14% more empirical projects than the control group, but submitted or published papers did not increase significantly and paper-quality scores were comparable. After the free period, 31% of participants paid for Claude Max versus 14% of the control group; researchers cited data availability and writing as the main bottlenecks.

telegram · zaihuapd · Dec 8, 05:07

**「Background」** A randomized controlled trial assigns participants by chance to an intervention or control group, which lets researchers attribute outcome differences to the intervention rather than to self-selection. Anthropic used that design to test Claude Code among social science researchers who had not previously used coding agents, giving the treatment group free access for two months.

**「Impact」** For research organizations evaluating Claude Code, the trial indicates that counting new projects alone would overstate publication impact: the 14% gain in empirical projects did not translate into a significant increase in papers, which the researchers attributed to data-availability and writing bottlenecks.

**Tags**: `#AI coding agents`, `#Claude Code`, `#randomized controlled trial`, `#AI productivity`, `#social science research`

---

<a id="item-tech-news-10"></a>
### [UK to ban under-16s from major social media from May 2027](https://www.gov.uk/government/news/childhood-first-government-raises-social-media-age-to-16-from-may-2027) ⭐️ 7.0/10

The UK government announced on 7 December that under-16s will be barred from major social media platforms—including YouTube, X, Facebook, Instagram, TikTok and Snapchat—from 26 May 2027. Regulator Ofcom will publish the final list of covered platforms on 7 May 2027, and those services must use “highly effective” age-verification measures. Platforms that fail to comply could be fined up to 10% of global turnover; messaging, online gaming and music-streaming services are exempt.

telegram · zaihuapd · Dec 8, 05:43

**「Prior UK age-check rules」** The ban builds on duties already in force under the Online Safety Act: since 25 July 2025, platforms have had a legal duty to protect children online and to use &quot;highly effective&quot; age assurance to prevent them from accessing pornography, according to GOV.UK&\#x27;s collection on the Act. Ofcom records that the government announced a package of age-restriction measures, including barring social media providers from serving under-16s, in June 2026, and its July 2026 age-assurance report said checks were already deployed at unprecedented scale while calling for further industry action as the under-16 ban approaches.

**「Impact」** The final covered-platform list is due on 7 May 2027, only 19 days before enforcement begins, leaving operators a short window to confirm whether they are in scope and to deploy compliant age checks or risk fines of up to 10% of global turnover.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ofcom.org.uk/online-safety/protecting-children/use-of-age-assurance-report-2026">Use of Age Assurance Report 2026 - Ofcom</a></li>
<li><a href="https://www.ofcom.org.uk/online-safety/protecting-children/age-assurance">Age assurance duties under the Online Safety Act - Ofcom</a></li>
<li><a href="https://www.gov.uk/government/collections/online-safety-act">Online Safety Act - GOV.UK</a></li>

</ul>
</details>

**Tags**: `#social media regulation`, `#UK policy`, `#age verification`, `#platform compliance`, `#child safety`

---

<a id="item-tech-news-11"></a>
### [Microsoft releases Sico-GUI Android agent models built on Qwen 3.5](https://www.ithome.com/1/038/385.htm) ⭐️ 7.0/10

Microsoft released Sico-GUI on December 5, a family of four local Android GUI-agent models that can capture the screen, identify interface elements, and follow instructions to tap, swipe, or type in Android apps. The models range from 800 million to 9 billion parameters and are built on Alibaba&\#x27;s Qwen 3.5 rather than Microsoft&\#x27;s Phi series. Microsoft published them under the MIT license for free download on Hugging Face and reported scores on AndroidWorld&\#x27;s 116 tasks of 61.5% for the largest model and 29% for the smallest. The models require additional configuration to run on a real device.

telegram · zaihuapd · Dec 8, 06:05

**「Background」** GUI agents are models that capture a phone screen, interpret the interface, and emit one UI action at a time—such as a tap, swipe, or text entry. AndroidWorld, the benchmark used here, supplies 116 Android tasks to measure how often an agent completes them end to end.

**「Impact」** Developers can use and modify the models under the MIT license, but the reported 61.5% top AndroidWorld score means the largest model did not complete 38.5% of the benchmark tasks, so deployments need supervision or fallback handling. Running the models on a real device also requires extra setup beyond downloading the weights.

<details><summary>References</summary>
<ul>
<li><a href="https://www.writeble.com/2026/12/05/microsoft-sico-gui-android-agents-seven-rounds-co-evolution-61-5-androidworld-mit/">Microsoft Trained Its Sico-GUI Phone Agents on Their Own ...</a></li>

</ul>
</details>

**Tags**: `#GUI agents`, `#Android automation`, `#Qwen`, `#open-source models`, `#Microsoft`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Fed Expected to Raise Rates to 4%–4.25% as Inflation Stays Above Target](https://www.cnbc.com/2026/12/07/fed-rate-hike-december-2026-outlook.html) ⭐️ 7.0/10

Markets expect the Federal Reserve to raise its benchmark interest rate by a quarter point to 4%–4.25% at this week’s meeting, CNBC reports, with inflation at 3.8% in October—above the Fed’s 2% target—and hiring weakening.

rss · CNBC Finance · Dec 7, 20:42

**「Background」** The Fed&\#x27;s benchmark rate has sat at 3.75%–4.00% since its September increase, so a quarter-point move would lift it to the 4%–4.25% range markets expect. The central bank, chaired by Kevin Warsh since May 2026, sets rates to balance its two goals: 2% inflation and maximum employment.

<details><summary>References</summary>
<ul>
<li><a href="https://www.federalreservehistory.org/people/kevin-m-warsh">Kevin M. Warsh | Federal Reserve History</a></li>
<li><a href="https://kpmg.com/us/en/articles/2026/december-2026-fed-primer.html">Fed hikes, signals more to come - kpmg.com</a></li>

</ul>
</details>

**Tags**: `#Federal Reserve`, `#interest rates`, `#monetary policy`, `#inflation`, `#labor market`

---

<a id="item-finance-news-2"></a>
### [Tesla Ends Talks Over Potential SpaceX Business Combination](https://api3.cls.cn/share/article/2555265?os=ios&amp;amp;sv=8.8.5&amp;amp;app=cailianpress&amp;amp;selected=) ⭐️ 7.0/10

Tesla said in a December 7 SEC filing that it ended negotiations over a potential business combination with SpaceX after the two companies failed to agree on valuation and other deal terms. The board&\#x27;s special committee was dissolved and its advisers stopped work, according to the filing.

telegram · zaihuapd · Dec 7, 12:22

**「Background」** Tesla disclosed the end of the talks in a Form 8-K, a current report U.S.-listed companies file with the SEC to announce material events. The negotiations had been handled by separate special committees set up by each company’s board, which failed to agree on valuation and other deal terms.

<details><summary>References</summary>
<ul>
<li><a href="https://audiotale.net/articles/tesla-and-spacex-end-merger-talks-after-committees-fail-to-agree-on-valuation">Tesla and SpaceX end merger talks after committees fail to agree on...</a></li>
<li><a href="https://ir.tesla.com/_flysystem/s3/sec/000162828026077532/tsla-20261207-gen.pdf">tsla-20261207</a></li>

</ul>
</details>

**Tags**: `#Tesla`, `#SpaceX`, `#M&amp;A`, `#SEC filing`, `#corporate governance`

---