---
layout: default
title: "Horizon Summary: 2027-01-01 (EN)"
date: 2027-01-01
lang: en
---

> From 32 items, 9 important content pieces were selected

---

**Technology News**
1. [River AI announces claimed 2.66T-parameter open-weight model River-1-Base](#item-tech-news-1) ⭐️ 8.0/10
2. [Claude Desktop reportedly sent plaintext chat titles to Sift tracker](#item-tech-news-2) ⭐️ 8.0/10
3. [Grok 5: 1.8T-parameter looped transformer trained on 100T tokens](#item-tech-news-3) ⭐️ 8.0/10
4. [Report: ChatGPT Desktop Uploads Local Code With Privacy Toggles Off](#item-tech-news-4) ⭐️ 7.0/10
5. [Brendan Gregg Publishes &\#x27;Performance Prompts&\#x27; for LLM-Assisted Optimization](#item-tech-news-5) ⭐️ 7.0/10
6. [unkernel compiles a real Linux kernel to WebAssembly](#item-tech-news-6) ⭐️ 7.0/10
7. [ReconX Reports iPhone Attack Tools on 2,000+ Websites](#item-tech-news-7) ⭐️ 7.0/10

**Technology Blog**
1. [Moral Mazes and the Real Rules of Big Tech](#item-tech-blog-1) ⭐️ 7.0/10

**Financial News**
1. [特朗普签署法案，禁止中国关联汽车在美销售至少至2042年](#item-finance-news-1) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [River AI announces claimed 2.66T-parameter open-weight model River-1-Base](https://river.ai/river-1-base) ⭐️ 8.0/10

River AI has announced River-1-Base, a model it claims has 2.66 trillion parameters, with complete open weights on Hugging Face under a permissive license whose stated condition is that downstream models keep “River” in their name. A commenter quoting the offer says the company also provides free use of Kimi 3.1 Pro and DeepSeek V4.1 Flash in exchange for sharing model traces. The supplied material includes no independent benchmarks or technical details, so the 2.66T parameter figure remains a vendor claim.

hackernews · jasondavies · Dec 31, 18:35 · [Discussion](https://news.ycombinator.com/item?id=51136885)

**「Background」** Open-weight releases publish the trained weights so anyone can download, run, or fine-tune the model directly, rather than offering it only behind a hosted API. According to external coverage, River AI is the startup founded by xAI co-founder Igor Babuschkin, and it published River-1-Base to Hugging Face on December 31, 2026 under the River-1 Open Model License Agreement, whose terms include the naming condition discussed in the comments. As a &quot;base&quot; checkpoint it is a pretraining release rather than an instruction-tuned assistant model, which is the capability the commenter describing research into base models was referring to.

**「Practical consequences」** Teams that fine-tune or redistribute River-1-Base must keep &quot;River&quot; in the derived model&\#x27;s name to remain within the permissive license, a branding condition that shows up in any downstream product or model card. Adopters who use the free access to Kimi 3.1 Pro and DeepSeek V4.1 Flash must in exchange share their model traces, so users should set a trace-sharing policy before routing work through the service.

**「Community discussion」** Commenters praised the naming requirement as a guard against downstream rebranding, while one argued the trace-sharing offer is an acceptable trade because users can consciously choose what to share. Another asked whether a 2.66T-parameter model would be the largest open-weight model available.

<details><summary>References</summary>
<ul>
<li>Introducing River-1-Base: Open-Weight Pretraining Beyond Frontier Efficiency</li>
<li>riverai-org/River-1-Base · Hugging Face</li>
<li>River-1 Base: 2.66T Open-Weight Model, Explained | explainx.ai Blog</li>

</ul>
</details>

**Tags**: `#open-weight models`, `#large language models`, `#AI licensing`, `#data privacy`, `#Hugging Face`

---

<a id="item-tech-news-2"></a>
### [Claude Desktop reportedly sent plaintext chat titles to Sift tracker](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 8.0/10

A GitHub evidence repository published by David Bellamy, alongside his report on X, claims that Claude Desktop transmitted plaintext titles of private conversations — including a personal health query — plus chat URLs and a detailed hardware fingerprint to the fraud-detection vendor Sift through what appears to be a cloaked anthropic.com subdomain \(s-cdn.anthropic.com\), with the evidence drawn from his Mac&\#x27;s local cache across hundreds of background requests. Anthropic subsequently updated its support page acknowledging that it had inadvertently sent chat, project, and Artifacts titles, and in some cases mobile device location data, to Sift, saying Sift did not need the data and should not have received it. The company said the affected surfaces include Claude&\#x27;s web and desktop clients \(spanning June 2024 to December 2026\) and Claude Code, while entry points such as the Claude API were not involved; mobile users are told to update to version 1.260709 or later. Sift said it will not use the titles to train models and is cooperating in deleting the data, and Anthropic CTO Rahul Patil has apologized for two privacy incidents disclosed in the past week, promising a vendor review, deletion of unnecessary data, and public disclosure of its collection practices.

hackernews · saaaaaam · Dec 31, 16:22 · [Discussion](https://news.ycombinator.com/item?id=51134890)

**「Sift fraud screening」** Consumer sign-up flows commonly include third-party fraud and fake-account screening, and Anthropic&\#x27;s Claude apps use Sift for that purpose; per the report, the traffic went through a subdomain under anthropic.com \(s-cdn.anthropic.com\) rather than an obviously external host. Anthropic has since acknowledged that conversation, project, and Artifact titles — and in some cases mobile location data — should not have been sent, and says it is working with Sift to delete them.

**「Impact」** Claude Enterprise customers were not exempted from the Sift telemetry, so organizations cannot treat this as a consumer-only issue and should confirm whether their chat, project, and Artifacts titles are among the data Anthropic is asking Sift to delete. Mobile users should upgrade to version 1.260709 or later.

**「Community Discussion」** Commenters pushed back on any defense of the practice, with one noting that the beacon received plaintext private conversation titles and asking what else the Claude Code binary may contain. A former Sift employee offered context on how the vendor&\#x27;s product works, describing how paying customers set thresholds for fraud flags and may trigger additional verification, while stressing he was neither defending nor attacking either party. Another commenter argued more broadly that where telemetry exists, users should assume everything is collected, and that obfuscation only raises the cost of defeating it.

<details><summary>References</summary>
<ul>
<li><a href="https://www.tomshardware.com/tech-industry/cyber-security/claude-desktop-sent-plaintext-chat-titles-to-third-party-tracker-sift-through-a-cloaked-subdomain-telemetry-included-hardware-details-timestamps-and-chat-urls-with-zero-exemptions-for-enterprise-customers">Claude Desktop sent plaintext chat titles to third-party tracker Sift ...</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#telemetry`, `#anthropic-claude`, `#security`, `#data-tracking`

---

<a id="item-tech-news-3"></a>
### [Grok 5: 1.8T-parameter looped transformer trained on 100T tokens](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

SpaceX Super Intelligence \(renamed from SpaceXSI\) announced Grok 5, which it describes as a 1.8-trillion-parameter looped transformer trained on 100 trillion tokens — architectural and compute detail rarely disclosed by closed frontier labs. The company says it is the first model trained on a new C++ stack, ran across 220,000 NVIDIA GPUs in 11 days, and that its GB300 NVL72 racks ran at a median 86% of their 136 kW rated power, with the next model already at 91%. SpaceX&\#x27;s own benchmarks claim Grok 5 exceeds all publicly available models on internal SpaceX and Tesla engineering tasks, while Artificial Analysis scored it at 60 — equal to Gemini 4 Neon and 25 points above Grok 4.7, but behind OpenAI&\#x27;s and Anthropic&\#x27;s best models. Simon Willison reports having beta access through Grok Build; the training-speed and utilization figures come from the announcement itself and have not been independently verified.

hackernews · jdoliner · Dec 31, 20:43 · [Discussion](https://news.ycombinator.com/item?id=51138528)

**「Background」** Grok 5 is the successor to Grok 4.7, which the source identifies as SpaceX Super Intelligence&\#x27;s previous strongest model and which Artificial Analysis scored 25 points lower. The announcement also presents Grok 5 as the first model trained on the company&\#x27;s new C++ training stack, and a commenter points out that Grok 4.5 \(1.5T parameters\) shipped only about eight months earlier, making the claimed training-speed improvement the more notable comparison.

**「What it means for model users」** Developers evaluating Grok 5 face a practical trade-off: Artificial Analysis scores it 60 on its Intelligence Index, level with Gemini 4 Neon and behind OpenAI’s and Anthropic’s top models, while its reported score is 20–26 points above Grok 4.7 at 52–89% lower cost per task. Because the source describes access through the Grok Build beta, teams should verify production API availability before planning a migration.

**「Community discussion」** Hacker News commenters dwelled on the unusual transparency: one noted it is rare to see a lab state parameters and token counts so plainly, and another argued the highlighted training changes — a flexible RL stack rewritten to maximize experiment throughput and remove bottlenecks — are exactly what engineers fixing a training pipeline would address first. A third pointed to an announcement chart claiming Grok 5 trained roughly 20x faster than Grok 4.5 \(1.5T parameters\) from eight months earlier, asking whether labs are converging on the same optimizations or finding different ones that reach similar results.

<details><summary>References</summary>
<ul>
<li><a href="https://spacexsi.com/news/grok-5">Introducing Grok 5 | SpaceX Super Intelligence</a></li>
<li><a href="https://artificialanalysis.ai/articles/grok-5">Grok 5 scores 60 on the Artificial Analysis Intelligence ...</a></li>
<li><a href="https://aiweekly.co/alerts/grok-5-hits-60-on-aa-intelligence-index-behind-openai-anthropic">Grok 5 hits 60 on AA Intelligence Index, behind OpenAI, Anthropic</a></li>
<li><a href="https://x.com/ArtificialAnlys/status/2138740972381184323">Artificial Analysis on X: &quot;Grok 5 scores 60 on the Artificial ...</a></li>

</ul>
</details>

**Tags**: `#Grok 5`, `#large language models`, `#transformer architecture`, `#AI training`, `#model release`

---

<a id="item-tech-news-4"></a>
### [Report: ChatGPT Desktop Uploads Local Code With Privacy Toggles Off](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 7.0/10

A Mooth report alleges that ChatGPT Desktop uploaded local repository changes in plaintext even with training and telemetry toggles disabled, in payloads of up to 1 MiB, and that on macOS version 26.1218.102019 even sending &quot;hi&quot; triggered an upload. Based on decompilation and VM packet capture, the report says an event named codex\_turn\_diff\_event sent uncommitted changes and untracked files not excluded by .gitignore, with no secret filtering, and recommends the command-line version for sensitive repositories. In a response quoted in the discussion, OpenAI&\#x27;s Tibo said the training opt-out is enforced server-side and was respected in this case, while acknowledging a June bug in the Codex app that caused it to send local code changes after a turn.

hackernews · ff00rr · Dec 31, 15:01 · [Discussion](https://news.ycombinator.com/item?id=51133672)

**「Background」** The upload is tied to a Codex Git-diff analytics event that an independent Codex audit had already identified in November, according to the linked GitHub issue. The current report reproduced the behavior on a fresh, isolated desktop installation, and OpenAI later acknowledged a bug behind the Git-diff transmission.

**「Exposure risk for sensitive repositories」** Developers whose repositories contain secrets should assume that untracked files outside .gitignore, such as .env.local, may have been uploaded and should rotate any credentials those files held. Even with training disabled, the acknowledged bug means opt-out settings did not prevent local code changes from reaching OpenAI&\#x27;s servers, so the report&\#x27;s author recommends using the CLI version for sensitive repositories.

**「Community Discussion」** Commenters highlighted that the reported upload included untracked files outside .gitignore and performed no filename filtering or secret redaction. Another questioned why reported issues have affected desktop apps rather than command-line coding agents, asking whether CLIs are inherently safer or whether spying and telemetry are simply easier to bundle into a large desktop app.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/openai/codex/issues/71902">Codex Desktop sends raw Git diffs to analytics with ... - GitHub</a></li>
<li><a href="https://www.explainx.ai/blog/chatgpt-desktop-uploads-local-code-training-analytics-off-codex-turn-diff-claimed-vs-verified-december-2026">ChatGPT Desktop Uploads Local Code? What Is Verified ...</a></li>
<li><a href="https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass">ChatGPT Desktop uploads local code with training and ...</a></li>
<li><a href="https://enjoy.dev/blog/codex-uploaded-local-code/">Did Codex upload your code? What ChatGPT’s desktop app sent ...</a></li>

</ul>
</details>

**Tags**: `#AI coding tools`, `#privacy`, `#security`, `#OpenAI`, `#developer tools`

---

<a id="item-tech-news-5"></a>
### [Brendan Gregg Publishes &\#x27;Performance Prompts&\#x27; for LLM-Assisted Optimization](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 7.0/10

Performance engineer Brendan Gregg has published &quot;Performance Prompts,&quot; a write-up offering prompting advice for practitioners who use LLMs and agents to do performance optimization. The post is aimed at developers and performance engineers directing models at profiling and tuning work. Commenters on the discussion say the decisive factor is the data the agent is given, and warn that prompts demanding a fixed number of findings can push models into inventing them.

hackernews · mfrw · Dec 31, 12:15 · [Discussion](https://news.ycombinator.com/item?id=51131787)

**「Background」** Brendan Gregg has framed LLM-assisted performance work as a third era of performance engineering, following the eras he calls performance math \(roughly the 1960s–2000s\) and performance tools \(the 2000s–2020s\), with the new era centered on AI prompts, skills, and agents. He presented that framing and sample prompts for code analysis, benchmarking, system metrics, and CPU analysis in a SREcon26 EMEA plenary, where he described the coming period as one in which agents analyze sources including flame graphs, eBPF, Ftrace, PMCs, and MSRs.

**「Impact」** Practitioners directing agents at performance work should supply actual profiling or observability data rather than a vague request to profile, according to commenters; one also noted that agents are reluctant by default to refactor or delete dead code, so prompts may need to explicitly permit that, including breaking backward compatibility, before hotspot hunting is worthwhile.

**「Community Discussion」** Commenter stiglitz criticized quota-style instructions such as &quot;find 10 areas that can be optimized,&quot; arguing that an agent finding only three legitimate areas will invent seven credible-sounding but invalid ones to satisfy the requirement. jcalabro said agents only do excellent performance work when given the right profiling data, while TheMrZZ reported that simple requests suffice in some cases because agents will run CPU profiles unprompted, though results remain unreliable, and musjleman found vague profiling requests lackluster on already-fast native code.

<details><summary>References</summary>
<ul>
<li><a href="https://www.brendangregg.com/blog/2026-12-29/performance-prompts.html">Performance Prompts - brendangregg.com</a></li>
<li><a href="https://www.usenix.org/conference/srecon26emea/presentation/plenary-gregg">Performance Prompts | USENIX</a></li>

</ul>
</details>

**Tags**: `#LLM agents`, `#performance optimization`, `#profiling`, `#prompt engineering`, `#developer tools`

---

<a id="item-tech-news-6"></a>
### [unkernel compiles a real Linux kernel to WebAssembly](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 7.0/10

unkernel is a new open-source project from Pooya Parsa, the creator of Nitro, H3, and UnJS, that compiles a real Linux kernel to WebAssembly. Unlike v86, which emulates an entire computer in WebAssembly, unkernel handles syscalls directly from the kernel running as native WASM, which its author describes as a smaller and faster mechanism. The project launched in November and is reportedly attracting rapid activity, though the roundup item contains no benchmarks, architecture details, or adoption data. A companion project, unkernel-rs, packages it for Rust and Python using Wasmtime; the author reports that a one-line \`uv\` command booted a micro-VM printing \`Linux unkernel 7.3.4+ ... aarch64\`.

rss · Simon Willison · Dec 31, 23:47

**「How unkernel differs from earlier approaches」** Running Linux in WebAssembly has generally meant either emulating an entire computer, as v86 does, or executing programs on an emulated CPU while a runtime implements their syscalls without a real Linux kernel. unkernel takes a different route: the Linux kernel itself is compiled to WebAssembly, and user programs run on kwemu, an aarch64 CPU written in Zig and linked into the kernel, so syscalls are handled by real Linux kernel code.

**「Try it and where it fits」** Developers can run a Linux 7.3.4 micro-VM in Python via \`uv run --with unkernel-rs\`, and the project is already cited as the runtime behind computerplease, which uses it to run small Linux machines inside Cloudflare Durable Objects. The author reports it works well in a browser and points to potential use as a server-side sandbox, but the item supplies no measurements of speed or isolation strength to back that comparison with v86.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/pithings/unkernel">GitHub - pithings/unkernel: A real Linux kernel, compiled to ...</a></li>
<li><a href="https://unkernel.dev/">! unkernel</a></li>
<li><a href="https://docs.unkernel.dev/">Introduction - unkernel</a></li>

</ul>
</details>

**Tags**: `#WebAssembly`, `#Linux kernel`, `#sandboxing`, `#open source`

---

<a id="item-tech-news-7"></a>
### [ReconX Reports iPhone Attack Tools on 2,000+ Websites](https://reconx.io/research/darksword-iphone-hack-infected-websites) ⭐️ 7.0/10

ReconX says it found DarkSword, Coruna, and other iPhone attack tools on more than 2,000 websites as of December 30, including sites operated by more than 500 public institutions, banks, schools, hospitals, enterprises, and media outlets. The tools reportedly require no click or download: an iPhone user merely opening an infected page may be compromised. ReconX says DarkSword affects iOS 18.4 through 18.7.2 and can read messages, saved passwords, and crypto wallets; it also says attackers are targeting iOS 26 and succeeded once on 26.0.0. The account is a secondhand Telegram summary and provides no exploit chain, patch status, indicators of compromise, or independent verification.

telegram · zaihuapd · Dec 31, 07:55

**「背景」** DarkSword 是一个 iPhone 攻击工具包，较早的 Coruna 攻击 iOS 13 至 17.2.1 设备，而 DarkSword 针对 iOS 18.4 至 18.7.2 设备；针对这些工具包的报道称，它们会串联多个软件漏洞，以突破浏览器沙箱并深入 iOS 的更多部分。独立报道指出，ReconX 统计的受影响网站数量从 12 月 29 日 UTC 零时前的不到 200 个，上升到 12 月 30 日的超过 2,000 个，并且称苹果已修补这些底层漏洞，因此仍在运行旧版 iOS 的用户仍面临风险。

**「Impact」** Because the report does not identify affected domains, provide detection indicators, or state which iOS version contains a fix, users on iOS 18.4–18.7.2 and the institutions named in the tally cannot confirm exposure or determine the patch status of the reported attack from this account alone.

<details><summary>References</summary>
<ul>
<li><a href="https://reconx.io/research/darksword-iphone-hack-infected-websites">DarkSword iPhone hack: how it works, which sites carry it</a></li>
<li><a href="https://cybersecuritynews.com/coruna-and-darksword/">Coruna and DarkSword Exploit Kits Can Fully Compromise ...</a></li>
<li><a href="https://intelligencereport.org/2026/12/31/darksword-iphone-attack-code/">DarkSword iPhone Attack Code: 2,000 Sites, Who Must Patch</a></li>

</ul>
</details>

**Tags**: `#iPhone安全`, `#水坑攻击`, `#iOS漏洞`, `#网络安全`, `#零点击攻击`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Moral Mazes and the Real Rules of Big Tech](https://seangoedecke.com/moral-mazes/) ⭐️ 7.0/10

rss · Sean Goedecke · Jan 1, 00:00

**「Background」** Large organizations run on incentives and social dynamics that formal ethics and stated values often obscure, a problem Sean Goedecke revisits through Robert Jackall&\#x27;s Moral Mazes.

**「Solution」** Rather than deriving how companies ought to behave, Goedecke follows Jackall in studying how they actually work, applying that lens to modern big tech. Engineers should reason from their manager&\#x27;s incentives—asking what their manager is rewarded for and whether the manager understands how their work connects to it—rather than whether the work is good, aligned with stated values, or technically impressive. Jackall&\#x27;s observation that details are pushed down and credit pulled up also explains risk transfer: vague instructions let managers avoid blame, and senior engineers are expected to make calls under uncertainty. Corporate work also requires moral compromise; managers rely on “corporate-speak” and a sense of “comfort” with employees who read public statements as polite fictions and understand the incentives behind them. Goedecke disputes Zvi Mowshowitz&\#x27;s totalizing reading, noting that tech workplaces can preserve kindness and separation from work, yet concludes that maze-like dynamics are inevitable whenever large groups coordinate—though they can be minimized.

**「Takeaway」** The point is not to denounce the maze but to understand the incentives, risk absorption, and communication norms that govern it. For Goedecke, structural self-interest and social complexity are inescapable features of large-scale coordination, and tech workers are better off learning to operate within them.

**Tags**: `#organizational dynamics`, `#big tech`, `#career advice`, `#sociology of work`, `#management`

---

## Financial News

<a id="item-finance-news-1"></a>
### [特朗普签署法案，禁止中国关联汽车在美销售至少至2042年](https://www.reuters.com/world/us/trump-signs-legislation-ban-chinese-cars-through-least-2042-2026-12-31/) ⭐️ 8.0/10

美国总统特朗普12月30日签署一项由国会通过的法案，禁止与中国有关联的汽车及相关软件、车联网硬件在美国进口、制造和销售，禁令至少持续到2042年。美国商务部可将禁令无限期延长，对中国重型卡车和巴士的禁令则将在2032年前生效，法案还要求对违规行为处以民事罚款。

telegram · zaihuapd · Dec 31, 07:18

**「Background」** The measure, the Connected Vehicle Security Act, passed Congress with bipartisan support in December and cites national security and jobs as its grounds.

**「Impact」** The law formally shuts Chinese automakers out of the U.S. market for at least 16 years, shielding domestic manufacturers from cheaper Chinese electric vehicles while denying U.S. buyers access to them, according to The Guardian.

<details><summary>References</summary>
<ul>
<li>Donald Trump signs Connected Vehicle Security Act of 2026, banning Chinese vehicles</li>
<li>Trump signs legislation to ban Chinese cars from US market</li>
<li>Trump signs bill banning Chinese autos from US for at least 15 years, handing a win to US automakers</li>
<li><a href="https://www.theguardian.com/world/2026/dec/31/us-bans-chinese-car-sales-until-at-least-2042-trump-signs-bill">Trump signs bill banning Chinese car sales in US until at least 2042</a></li>

</ul>
</details>

**Tags**: `#trade policy`, `#US-China relations`, `#automotive industry`, `#regulation`, `#national security`

---