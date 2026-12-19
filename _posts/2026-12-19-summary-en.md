---
layout: default
title: "Horizon Summary: 2026-12-19 (EN)"
date: 2026-12-19
lang: en
---

> From 48 items, 16 important content pieces were selected

---

**Technology News**
1. [Redis confirms GitHub breach affecting package signing key](#item-tech-news-1) ⭐️ 8.0/10
2. [CockroachDB plans to stop releasing source for new versions](#item-tech-news-2) ⭐️ 8.0/10
3. [Analysis Examines Limits and Pitfalls of AI Benchmarks](#item-tech-news-3) ⭐️ 8.0/10
4. [OpenAI&\#x27;s GPT-Live-1.2 brings full-duplex video to ChatGPT](#item-tech-news-4) ⭐️ 8.0/10
5. [Three bugs found in Anthropic&\#x27;s verified Rattle parser](#item-tech-news-5) ⭐️ 7.0/10
6. [Meta releases open-weights Muse Glimmer 1.5 30B vision model](#item-tech-news-6) ⭐️ 7.0/10
7. [Anthropic Opens Rattle, an Early Research Language With End-to-End Verification](#item-tech-news-7) ⭐️ 7.0/10
8. [Libjpeg-turbo Maintainer Opens Discussion on Funding and Future](#item-tech-news-8) ⭐️ 7.0/10
9. [UK tax agency hacked; 8.5M victims reportedly never notified](#item-tech-news-9) ⭐️ 7.0/10
10. [Immich v4.0.0 released, with community focus on backup and restore](#item-tech-news-10) ⭐️ 7.0/10
11. [Google launches Gemini Helium for high-throughput, multi-step work](#item-tech-news-11) ⭐️ 7.0/10
12. [Huawei Targets Over 2 Million AI Chips in 2027 as HBM Shortage Looms](#item-tech-news-12) ⭐️ 7.0/10
13. [Nvidia Tells Cloud Partners to Vet Downstream Users, Report Violations](#item-tech-news-13) ⭐️ 7.0/10

**Financial News**
1. [U.S. soldier convicted of wire fraud in Polymarket case](#item-finance-news-1) ⭐️ 7.0/10
2. [New York Fed&\#x27;s Williams says AI demand likely requires higher interest rates](#item-finance-news-2) ⭐️ 7.0/10
3. [英伟达拟保留海外数据中心服务器所有权并与云服务商分成](#item-finance-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Redis confirms GitHub breach affecting package signing key](https://knoxcall.com/blog/article/redis-github-breach-package-signing-key) ⭐️ 8.0/10

Redis has confirmed a GitHub breach in which hijacked accounts affected a package signing key. The available account does not specify which accounts were compromised, whether any signed packages were altered, or what remediation Redis has taken. As a result, it is not yet clear from the supplied information whether downstream users or published releases were directly affected.

hackernews · MadrasThorn · Dec 18, 20:56 · [Discussion](https://news.ycombinator.com/item?id=50957204)

**「Background」** Redis publishes Linux packages through packages.redis.io, signed with an APT signing key held in a build environment that its GitHub CI workflows can reach. Reports of the incident say attackers used two hijacked Redis engineers&\#x27; GitHub accounts to push secret-dumping workflows to nine repositories, with two workflows reaching the key-related environment and no malicious release found.

**「Signing key and build-script impact」** Redis revoked the compromised packages.redis.io signing key and disabled GitHub Actions in the affected repositories, including projects behind search, JSON, and time-series features, so users who verify Redis packages should replace any cached copy of the old public key. A commenter also reported that the key retrieval URL changed, which can break automated build or verification scripts that fetch it.

**「Community discussion」** Commenters treated the incident as a reminder that CI/CD secrets and publishing credentials are a common attack path; one argued that a second factor for secrets should become standard for sensitive read/write access, especially package publishing and infrastructure deployment. Another commenter reported that a server build script failed this week because the URL used to fetch Redis&\#x27;s public key had changed, while others questioned why personal GitHub accounts appear to have stronger security than corporate ones.

<details><summary>References</summary>
<ul>
<li><a href="https://tifon.dev/materia/aa06d031-97a6-49ab-818d-2085b815cc8f">Redis confirms CI/CD breach : hijacked engineer GitHub accounts ...</a></li>
<li><a href="https://robauto.ai/blog/redis-github-accounts-ci-secrets">Redis CI Compromise: Hijacked Engineer GitHub Accounts Pushed...</a></li>
<li><a href="https://redis.io/blog/security-incident-redis-development-systems-122026/">Security Incident: Redis development systems | Redis</a></li>
<li><a href="https://aksoft.dev/en/news/redis-github-breach-signing-key-replaced-december-2026">Redis breach: replace the old package signing key — Aksoft</a></li>
<li><a href="https://runtimewire.com/article/redis-revokes-compromised-package-signing-key-after-github-actions-breach">Redis revokes &#x27;compromised&#x27; package signing key after GitHub ...</a></li>

</ul>
</details>

**Tags**: `#supply-chain-security`, `#github-security`, `#redis`, `#ci-cd`, `#incident-response`

---

<a id="item-tech-news-2"></a>
### [CockroachDB plans to stop releasing source for new versions](https://www.cockroachlabs.com/blog/source-code-protection/) ⭐️ 8.0/10

Cockroach Labs plans to stop releasing source code for new CockroachDB versions, according to its blog post, a licensing change affecting users who depend on inspecting or building from future releases. A commenter reports that version 23.1.28 was the last Business Source License release and was relicensed under Apache-2.0 in April 2026, while Oxide and Cloudflare maintain separate forks. The linked post is from September, and the supplied material does not state the new license terms or which upcoming version will be affected.

hackernews · aghuang · Dec 18, 20:50 · [Discussion](https://news.ycombinator.com/item?id=50957123)

**「Background」** Horizon&\#x27;s September 15, 2026 digest reported that Cockroach Labs planned to move CockroachDB development to private repositories so that new releases would no longer have publicly visible source code. CockroachDB had already operated under a source-available model rather than an open-source license since 2019, so the change ends public source publication for new versions instead of introducing another license switch.

**「Impact on source-dependent users」** Organizations that depend on inspecting or patching CockroachDB source will need to stay on existing releases or maintain their own forks. Oxide, for example, maintains a long-term fork of CockroachDB 22.1.x for control-plane storage on its Cloud Computer, so teams using such forks will not receive new upstream features or fixes once new versions are closed-source.

**「Community discussion」** Commenters highlighted the timing alongside a Cloudflare engineering manager&\#x27;s statement that he was hiring engineers for Cloudflare&\#x27;s CockroachDB fork, which supports products including Durable Objects, and one argued the change is simply better for Cockroach Labs&\#x27; business. Another argued that closed source is a weaker security barrier when AI can assist reverse engineering, while a commenter stressed that CockroachDB has been source-available, not open source, since 2019.

<details><summary>References</summary>
<ul>
<li>CockroachDB Moves to Private Source Code Development</li>
<li><a href="https://github.com/oxidecomputer/cockroach">GitHub - oxidecomputer/cockroach: CockroachDB 22.1.x long ...</a></li>

</ul>
</details>

**Tags**: `#CockroachDB`, `#open source`, `#database`, `#software licensing`, `#vendor strategy`

---

<a id="item-tech-news-3"></a>
### [Analysis Examines Limits and Pitfalls of AI Benchmarks](https://hamel.dev/blog/posts/benchmarks/) ⭐️ 8.0/10

A hamel.dev analysis examines the limitations and pitfalls of AI benchmarks in evaluating models. It focuses on evaluation rigor, benchmark gaming, and the practical tradeoffs practitioners face when choosing models. The item provides no article text, so the specific benchmarks and conclusions discussed in the post are not available here.

hackernews · matt\_d · Dec 18, 08:44 · [Discussion](https://news.ycombinator.com/item?id=50948647)

**「Background」** The post is by Hamel Husain, co-authored with Antaripa Saha, and appeared in December 2026 after what the authors describe as several months of investigating public AI benchmarks. Cost figures underline why evaluating models well is hard: Epoch AI, drawing on 18 industry interviews, reported typical prices of $200 to $2,000 per task, and up to $20,000 for complex software.

**「Impact」** For teams selecting models, the practical takeaway is that aggregate benchmark scores should be treated as a starting point rather than a verdict, with validation on representative tasks and attention to run-to-run variance.

**「Community Discussion」** Commenters argued that AI evaluation currently lacks the experimental rigor of mature sciences and that coding benchmarks are particularly difficult to design because models can game visible tests or overfit to expected outputs. Others said frontier models are too “jagged” for benchmarks to be decisive on their own and recommended task-specific testing, while one commenter proposed using signal-to-noise ratios from repeated runs to flag unreliable benchmarks.

<details><summary>References</summary>
<ul>
<li>Lies, Damned Lies, and AI Benchmarks – Hamel’s Blog</li>
<li>Lies, Damned Lies, and AI Benchmarks · DevFeed</li>

</ul>
</details>

**Tags**: `#AI benchmarks`, `#model evaluation`, `#experimental rigor`, `#AI engineering`, `#machine learning`

---

<a id="item-tech-news-4"></a>
### [OpenAI&\#x27;s GPT-Live-1.2 brings full-duplex video to ChatGPT](https://openai.com/index/introducing-gpt-live-1-2) ⭐️ 8.0/10

OpenAI has released GPT-Live-1.2, a speech model that lets ChatGPT listen, speak, and see simultaneously, according to the announcement. Plus, Pro, Business, and Enterprise users default to the model, with real-time camera video and phone screen sharing available on iOS and Android. Free and Go users default to GPT-Live-1.2 Quip instead, while developers can use the model and video features through the API. OpenAI also added 15 voices for a total of 41; the source provides no benchmarks, latency figures, pricing, or detailed rollout schedule.

telegram · zaihuapd · Dec 18, 16:03

**「Background」** GPT-Live-1.2 follows GPT-Live-1, which OpenAI had already released to its API on September 10, according to search results. That earlier API release provided the predecessor model that this version extends with full-duplex video.

<details><summary>References</summary>
<ul>
<li>GPT-Live-1.2 Adds Live Video and Screen Sharing to ChatGPT</li>

</ul>
</details>

**Tags**: `#OpenAI`, `#GPT-Live-1.2`, `#real-time multimodal AI`, `#ChatGPT voice and video`, `#developer API`

---

<a id="item-tech-news-5"></a>
### [Three bugs found in Anthropic&\#x27;s verified Rattle parser](https://modulovalue.com/blog/bugs-in-a-verified-parser/) ⭐️ 7.0/10

A technical blog post examines three bugs in Anthropic&\#x27;s verified Rattle parser, a finding relevant to developers relying on formally verified compiler components. The supplied material says the post prompted discussion about trust boundaries and specification quality, but it does not describe the individual bugs, whether they caused incorrect output, or whether fixes have shipped.

hackernews · modulovalue · Dec 18, 23:17 · [Discussion](https://news.ycombinator.com/item?id=50958822)

**「Background」** Anthropic released Rattle, a Rust-like research-preview language whose parser is formally verified and whose contracts and proofs are written in its AnTT proof assistant. Anthropic&\#x27;s documentation also identifies a key boundary: because the surface language has no defined semantics, the frontend&\#x27;s compilation from Rattle source to MIR is trusted rather than verified, and the project documents known frontend bugs.

**「Impact」** For developers relying on Rattle, the finding highlights that verification guarantees apply only to the components actually covered; code entering through a trusted frontend remains a correctness risk. Users should check the project&\#x27;s threat model and proof boundaries before treating Rattle&\#x27;s output as fully verified.

**「Community discussion」** Commenters contend that formal verification is messier for software than for mathematics \(olaird25\), that specifications generated from code or prompts amount to validation rather than verification \(tgma\), and that Rattle&\#x27;s documentation acknowledges the frontend is trusted and lists known frontend bugs \(pastel8739\). Another comment frames the concern as whether the specifications being verified actually capture the intended behavior \(Havoc\).

<details><summary>References</summary>
<ul>
<li><a href="https://modulovalue.com/blog/bugs-in-a-verified-parser/">Three bugs in Anthropic&#x27;s verified Rattle parser | modulovalue</a></li>
<li>Rattle - Anthropic</li>

</ul>
</details>

**Tags**: `#formal verification`, `#parsers`, `#compiler correctness`, `#Anthropic Rattle`, `#software specifications`

---

<a id="item-tech-news-6"></a>
### [Meta releases open-weights Muse Glimmer 1.5 30B vision model](https://dev.meta.ai/models/muse-glimmer) ⭐️ 7.0/10

Meta has released Muse Glimmer 1.5, an open-weights 30B vision-capable model available on Hugging Face and an update to Muse Glimmer 1.0. Hacker News commenters report substantial gains over v1.0 on image-to-HTML work, though one still describes the output as &quot;barely usable,&quot; and another reports strong coding performance relative to Qwen 4 35B. The source material does not specify license terms or independent benchmark figures.

hackernews · giancarlostoro · Dec 18, 21:24 · [Discussion](https://news.ycombinator.com/item?id=50957517)

**「Background」** Muse Glimmer 1.5 is the successor to the original Muse Glimmer, Meta&\#x27;s open-weight 30B dense model; the model card describes it as a vision model aimed at coding and running AI agents locally, and GGUF quantizations have also been published for local inference. Hacker News commenters point to the earlier version as the baseline: one said v1.0 was &quot;not quick&quot; on an M1 Mac and is now much slower than newer small models, while another found 1.5 a &quot;huge improvement from 1.0&quot; on an image-to-HTML eval while still calling it &quot;barely usable&quot; for that task.

**「Impact」** For vision-dependent workflows such as image-to-HTML conversion, a commenter&\#x27;s evaluation found output improved substantially over v1.0 but remained &quot;barely usable,&quot; so practitioners should validate results before adoption.

**「Community discussion」** Commenters praised the model&\#x27;s coding output—one said it produced a custom context-menu solution with minimal prompting that Qwen 4 35B needed more pushing to match—while another benchmark comparison placed it roughly on par with Mistral 5 Nano and flagged the speed cost of a dense 30B design. On vision, a commenter&\#x27;s image-to-HTML evaluation found a huge improvement over 1.0 but still called the results &quot;barely usable.&quot;

<details><summary>References</summary>
<ul>
<li>unsloth/Muse-Glimmer-1.5-30B-GGUF · Hugging Face</li>
<li>meta-models/Muse-Glimmer-1.5-30B-GGUF · Hugging Face</li>

</ul>
</details>

**Tags**: `#open-weights models`, `#LLM release`, `#vision-language`, `#Meta`, `#AI benchmarks`

---

<a id="item-tech-news-7"></a>
### [Anthropic Opens Rattle, an Early Research Language With End-to-End Verification](https://github.com/anthropics/rattle) ⭐️ 7.0/10

Anthropic has published Rattle on GitHub as an Apache-2.0-licensed, Rust-style dependently typed language and compiler, currently an early research preview that the project describes as unmaintained and not accepting contributions. Rattle is aimed at end-to-end verification all the way down to executable bytes for the target processor. Its stated performance targets are debug builds 10 times faster than Rust and incremental rebuilds from an edit to a binary in under 100 milliseconds. These are goals and claims for an early artifact rather than independently demonstrated capabilities; the authors say they are sharing it to present the ideas and gather feedback.

hackernews · guybedo · Dec 18, 16:15 · [Discussion](https://news.ycombinator.com/item?id=50953345)

**「Why verification-first languages matter」** Rattle is built around dependent types and AnTT contracts, a verification approach in which a compiler checks program properties against specifications rather than relying only on tests or a conventional type system. The project&\#x27;s materials say this verification extends down to executable bytes, with memory safety by default.

**「Impact」** Teams should treat Rattle as an evaluation artifact rather than a supported dependency: the project is explicitly unmaintained and closed to contributions, so any production use would depend on adopting or forking the Apache-2.0 code themselves.

**「Community Discussion」** One commenter examining the refinement theorem argued that the READMEs provide scattered examples of unsupported cases instead of stating assumptions such as strong versus weak fairness, making the verification&\#x27;s applicability hard to evaluate.

<details><summary>References</summary>
<ul>
<li><a href="https://x.com/i/trending/2133962584076460340">Anthropic Releases Rattle, Rust-Like Language for Verifie...</a></li>

</ul>
</details>

**Tags**: `#programming languages`, `#formal verification`, `#compilers`, `#Anthropic`, `#research artifacts`

---

<a id="item-tech-news-8"></a>
### [Libjpeg-turbo Maintainer Opens Discussion on Funding and Future](https://github.com/libjpeg-turbo/libjpeg-turbo/discussions/959) ⭐️ 7.0/10

A libjpeg-turbo maintainer has opened a public discussion about the project&\#x27;s future, asking companies that benefit from the library to decide whether continued maintenance is worth supporting. A passage quoted in the thread frames the question around whether 17 years of experience with the codebase is worth something to those companies. The supplied material contains no announced funding commitment, staffing change, or governance decision.

hackernews · Y-bar · Dec 18, 14:18 · [Discussion](https://news.ycombinator.com/item?id=50951802)

**「Funding and maintenance context」** The project has frozen new feature work until at least 2028, with resumption tied to funding, after maintainers reported a tenfold rise in bug reports driven by AI. A libjpeg-turbo mailing-list post also notes that Google and a couple of other companies had stepped up with general funding so the maintainer no longer had to lose money maintaining the project.

**「Impact」** The thread announces no code, API, licensing, or governance change, so the immediate practical question for downstream projects and vendors is continuity of maintenance rather than compatibility.

**「Community Discussion」** Commenters debated funding and contribution models: one proposed a SQLite-style approach with paid access to test suites and benchmarks and no pull requests, while another recommended letting forks compete before hitting burnout. StilesCrisis also disputed the maintainer&\#x27;s account of security reports, saying a bug report submitted in 2024 eventually produced a fix that was rewritten and landed under the maintainer&\#x27;s name.

<details><summary>References</summary>
<ul>
<li>libjpeg-turbo Freezes New Features Until at Least 2028 as AI Drives a Tenfold Rise in Bug Reports — Joho no Todai</li>
<li>Re: [libjpeg-turbo-devel] Potential Security Audit for libjpeg-turbo</li>

</ul>
</details>

**Tags**: `#open source sustainability`, `#libjpeg-turbo`, `#maintainer burnout`, `#software infrastructure`, `#funding models`

---

<a id="item-tech-news-9"></a>
### [UK tax agency hacked; 8.5M victims reportedly never notified](https://therecord.media/british-tax-agency-hacked-and-never-told-victims) ⭐️ 7.0/10

A British tax agency was hacked and did not inform 8.5 million affected people that their data had been stolen, The Record reports. The supplied account focuses on the failure to notify victims rather than technical details of the intrusion.

hackernews · dp-hackernews · Dec 18, 18:20 · [Discussion](https://news.ycombinator.com/item?id=50955223)

**「Background」** HMRC, the UK tax authority, had known about a vulnerability in one of its servers for nearly six years and decided not to fix it; about five months later, attackers exploited it to take the names and addresses of 8.5 million people, The Record reported. The Information Commissioner’s Office reprimanded HMRC for failing to put appropriate security measures in place, according to MLex, and reporting identified the unpatched flaw as an Oracle WebLogic vulnerability.

**「Affected customers left to judge exposure themselves」** Because HMRC has not notified individuals, the 8.5 million people whose names, addresses and contact dates and times were taken cannot tell from any official notice whether their own record was among them during the 2023 intrusion. HMRC&\#x27;s stated position is that tax accounts were not accessed and customers do not need to contact the agency, but one commenter argued the leaked contact metadata is exactly what makes convincing HMRC-impersonation scams possible.

**「Community discussion」** Commenters disputed the characterization of the exposed data as &quot;low sensitivity,&quot; arguing that callers&\#x27; names, addresses, and contact dates and times could be valuable for scams impersonating HMRC or for targeted advertising. They also questioned withholding disclosure on the grounds that notification might cause victims distress.

<details><summary>References</summary>
<ul>
<li><a href="https://therecord.media/british-tax-agency-hacked-and-never-told-victims">British tax agency was hacked and never told 8.5 million ...</a></li>
<li><a href="https://www.mlex.com/mlex/articles/2569212/uk-tax-authority-reprimanded-over-cyberattack-exposing-data-of-8-5-million-people">UK tax authority reprimanded over cyberattack exposing data ...</a></li>
<li><a href="https://cryptobriefing.com/hmrc-reprimanded-data-breach-unpatched-flaw/">UK regulator reprimands HMRC over breach of 8.5 million ...</a></li>
<li><a href="https://www.mlex.com/mlex/articles/2569212/uk-tax-authority-reprimanded-over-cyberattack-exposing-data-of-8-5-million-people">UK tax authority reprimanded over cyberattack exposing data ...</a></li>
<li><a href="https://ransomnews.com/hmrc-contact-records-breach-2026/">HMRC confirms breach of 8.5 million contact records</a></li>
<li><a href="https://cryptobriefing.com/hmrc-reprimanded-data-breach-unpatched-flaw/">UK regulator reprimands HMRC over breach of 8.5 million ...</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#data breach`, `#privacy`, `#government`, `#incident disclosure`

---

<a id="item-tech-news-10"></a>
### [Immich v4.0.0 released, with community focus on backup and restore](https://immich.app/blog/v4.0.0-release) ⭐️ 7.0/10

Immich has published version 4.0.0 of its open-source, self-hosted photo management software for users who run their own photo libraries. The available material does not include the release notes, so the specific technical changes, compatibility requirements, and upgrade steps for this major version are not established here.

hackernews · crtasm · Dec 18, 21:51 · [Discussion](https://news.ycombinator.com/item?id=50957839)

**「Background」** Immich v4 is a major-version upgrade from v3, and the project publishes a dedicated migration guide describing the breaking changes that accompany it. The v4.0.0 release notes also list passkeys, Apprise notifications, FUTO Backups, and HDR previews among the features introduced in this version.

**「Impact」** For self-hosters who keep family photo libraries on Immich, the discussion points to backup and restore as a practical operational requirement: one user reports that recovery currently depends on stopping the container and running a custom script covering the database, media, and other directories. Users planning to rely on v4.0 should therefore verify their own restore path rather than assume another household member can recover the installation.

**「Community discussion」** Commenters largely discussed deployment and reliability rather than v4.0&\#x27;s features, with one arguing that backup and restore is too manual for a non-IT family member—requiring the container to be stopped and a custom shell script to back up the database, media, and other directories. Others reported positive use across mixed iOS/Android households and over Tailscale, though one noted Tailscale sometimes loses its connection and must be reconnected manually, and another cited Immich&\#x27;s lack of its own encryption as a reason to prefer it over Ente because files remain visible on disk.

<details><summary>References</summary>
<ul>
<li><a href="https://immich.app/blog/v4-migration">Migrating to v4 | Immich Blog</a></li>
<li><a href="https://immich.app/blog/v4.0.0-release">Release v4.0.0 | Immich Blog</a></li>

</ul>
</details>

**Tags**: `#open-source`, `#self-hosting`, `#photo-management`, `#software-release`, `#backup`

---

<a id="item-tech-news-11"></a>
### [Google launches Gemini Helium for high-throughput, multi-step work](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) ⭐️ 7.0/10

Google has launched Gemini Helium, a Gemini model aimed at high-throughput workloads, parallel subagents, and complex multi-step tasks. Under default thinking settings, Google claims Helium matches Hydrogen&\#x27;s highest intelligence level while producing more than 40% fewer output tokens; in internal real-time coding tests, medium thinking mode is expected to lower costs by 20% to 30%. Helium costs $1.50 per million input tokens and $7.50 per million output tokens, supports a 1-million-token context window, and is available today through the Gemini API, Google AI Studio, Google Antigravity, Gemini for enterprise, the Gemini app, and Google AI Pro and Ultra subscriptions.

hackernews · \_hmj · Dec 18, 16:33 · [Discussion](https://news.ycombinator.com/item?id=50953587)

**「Background」** Gemini models expose thinking settings that trade reasoning depth against latency and output-token use. Google&\#x27;s announcement positions Helium relative to an existing Gemini model called Hydrogen, saying Helium reaches Hydrogen&\#x27;s highest intelligence level under default thinking settings.

**「Impact」** Teams evaluating Gemini API can use Helium immediately, but the headline efficiency figures are Google-reported: the 40% output-token reduction assumes the default thinking setting, and the 20% to 30% cost reduction is an internal coding-test estimate, so buyers should benchmark their own multi-step workloads before relying on those savings.

**「Community discussion」** One commenter reported that on their KradleBench Minecraft multi-agent long-horizon benchmark, Helium was the best-performing Google model and was well suited to latency-sensitive work. Others argued that Gemini&\#x27;s cryptic model names make it hard to compare Google&\#x27;s offerings with other providers, while one paid Workspace user reported poor Gemini drafting results in Gmail and Docs.

**Tags**: `#Google Gemini`, `#large language models`, `#AI model releases`, `#model benchmarking`, `#branding`

---

<a id="item-tech-news-12"></a>
### [Huawei Targets Over 2 Million AI Chips in 2027 as HBM Shortage Looms](https://www.reuters.com/world/china/huawei-targets-over-2-million-ai-chips-2027-memory-shortage-threatens-goal-2026-12-18/) ⭐️ 7.0/10

Huawei has given suppliers planning guidance to ship more than 2 million AI chips in 2027, roughly double the more than 1 million Ascend chips that rotating chairman Xu Zhijun has said shipped in 2026, Reuters reported, citing three people familiar with the matter. The figure is planning guidance, not a confirmed delivery forecast. According to the report, high-bandwidth memory shortages could prevent Huawei from meeting the target; Huawei has asked some customers to supply their own HBM and warned that some products may use older HBM2, HBM2E or LPDDR5 memory instead.

telegram · zaihuapd · Dec 18, 10:37

**「Background」** Huawei&\#x27;s Ascend line is its family of AI accelerators, and rotating chairman Xu Zhijun previously stated that Ascend shipments exceeded 1 million units in 2026. AI chips rely on high-bandwidth memory \(HBM\), so limited HBM supply can constrain how many accelerators can be produced and delivered.

**「Impact」** Affected customers may need to procure HBM themselves, while products that fall back to HBM2, HBM2E or LPDDR5 would carry older memory options, creating supply-planning and performance considerations for AI system builders.

**Tags**: `#Huawei`, `#AI chips`, `#HBM`, `#semiconductor supply chain`, `#China AI`

---

<a id="item-tech-news-13"></a>
### [Nvidia Tells Cloud Partners to Vet Downstream Users, Report Violations](https://thenextweb.com/news/nvidia-neoclouds-export-controls-vet-downstream-customers-cnbc) ⭐️ 7.0/10

Nvidia is requiring cloud companies that rent its chips to check downstream compute users beyond their direct customers, report suspected export-control violations, and provide vetting records when asked, according to a report on a document provided after U.S. rules took effect on Nov. 19. Those rules restrict Chinese firms&\#x27; remote access to advanced AI chips. The report does not specify which cloud providers are covered or what penalties apply; Nvidia CEO Jensen Huang testified before the Senate on Dec. 3 that chipmakers can hardly know who is using a chip several layers downstream.

telegram · zaihuapd · Dec 18, 14:24

**「Background」** The requirements follow a U.S. rule effective Nov. 19 that restricts Chinese firms&\#x27; remote access to advanced AI chips, a use case that falls outside direct chip sales. The backdrop also includes U.S. scrutiny of intermediary chip flows: Singapore-based cloud provider Megaspeed, which bought Nvidia chips and rented capacity to Chinese customers including Alibaba, was investigated in 2025 over suspected export-control violations. Nvidia CEO Jensen Huang told a Senate hearing on Dec. 3 that tracing chip use several layers downstream is practically impossible.

**「Impact」** Cloud providers that lease Nvidia chips now face a compliance duty that extends beyond their direct customer relationship, and the requirement to supply vetting records on request means they need auditable documentation of who uses compute downstream. Providers that cannot trace usage beyond the direct customer would need new vetting or reporting processes to meet the requirement.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/18/nvidia-ai-cloud-compliance.html">Nvidia asks AI cloud firms to vet downstream customers</a></li>
<li><a href="https://www.tokenpost.com/news/regulation/61796">Alibaba Sued Over Megaspeed Ties Amid Export - Control ... | TokenPost</a></li>

</ul>
</details>

**Tags**: `#export-controls`, `#nvidia`, `#ai-hardware`, `#cloud-computing`, `#semiconductor-policy`

---

## Financial News

<a id="item-finance-news-1"></a>
### [U.S. soldier convicted of wire fraud in Polymarket case](https://www.cnbc.com/2026/12/18/polymarket-maduro-raid-gannon-van-dyke-wire-fraud-verdict.html) ⭐️ 7.0/10

A federal jury in Manhattan convicted Army Special Forces soldier Gannon Ken Van Dyke of wire fraud on Friday over Polymarket bets placed using classified information about the U.S. raid that captured Venezuelan leader Nicolás Maduro. Prosecutors said the trades earned him more than $400,000; the jury acquitted him on the four other charges, including commodities fraud and unlawful use of confidential government information.

rss · CNBC Finance · Dec 18, 23:35

**「Background」** Polymarket is a cryptocurrency-based prediction market where users place bets on future outcomes, including military conflicts, rather than on conventional securities.

**「Who&\#x27;s affected」** Traders on prediction markets now face the same kind of criminal exposure for using confidential information that applies in stock and options markets, since prosecutors have applied insider-trading principles to event contracts.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Polymarket">Polymarket - Wikipedia</a></li>
<li><a href="https://www.sidley.com/en/insights/newsupdates/2026/05/the-first-prediction-market-insider-trading-case">The First Prediction Market Insider Trading Case: SDNY and ...</a></li>
<li><a href="https://www.debevoise.com/insights/publications/2026/04/polymarket-insider-trading-charges-illustrate-doj">Polymarket Insider Trading Charges Illustrate DOJ and CFTC ...</a></li>

</ul>
</details>

**Tags**: `#prediction markets`, `#insider trading`, `#wire fraud`, `#market regulation`, `#Polymarket`

---

<a id="item-finance-news-2"></a>
### [New York Fed&\#x27;s Williams says AI demand likely requires higher interest rates](https://www.cnbc.com/2026/12/18/fed-williams-ai-inflation-interest-rates.html) ⭐️ 7.0/10

New York Fed President John Williams said Friday that AI-related investment and spending are creating a persistent demand shock that is pushing up consumer and business prices and will likely require &quot;somewhat higher interest rates&quot; over the next couple of years. His forecast puts him at odds with the White House, which argues that fading supply shocks should let the Fed cut; the consumer price index was up 3.7% over the 12 months to November, above the Fed&\#x27;s 2% target.

rss · CNBC Finance · Dec 18, 19:54

**「Background」** Williams is president of the Federal Reserve Bank of New York and vice chair of the Federal Open Market Committee, where he is a permanent voting member, so his policy views carry particular weight. His remarks came a little more than a week after the committee&\#x27;s December rate decision.

**「Why it matters」** If the Fed follows Williams&\#x27; view, households and businesses would face higher borrowing costs: the committee raised its benchmark rate by a quarter point a little over a week ago, its second such move since September, and markets priced an 85% probability of another increase at the January meeting, according to CME Group&\#x27;s FedWatch tool.

<details><summary>References</summary>
<ul>
<li><a href="https://www.newyorkfed.org/aboutthefed/orgchart/williams">Office of the President - Federal Reserve Bank of New York</a></li>
<li><a href="https://www.newyorkfed.org/research/economists/williams">John Williams - FEDERAL RESERVE BANK of NEW YORK</a></li>
<li><a href="https://www.cnbc.com/2026/12/09/fed-rate-decision-december-2026-live-updates.html">Fed interest rate decision December 2026: Live updates - CNBC</a></li>

</ul>
</details>

**Tags**: `#Federal Reserve`, `#monetary policy`, `#inflation`, `#interest rates`, `#AI investment`

---

<a id="item-finance-news-3"></a>
### [英伟达拟保留海外数据中心服务器所有权并与云服务商分成](https://www.bloomberg.com/news/articles/2026-12-17/nvidia-proposes-new-revenue-sharing-terms-to-cloud-providers?srnd=phx-technology) ⭐️ 7.0/10

据彭博社援引匿名知情人士报道，英伟达正向云服务商推销一种新商业模式，由英伟达保留美国以外数据中心服务器的所有权，并与云服务商分享收入；分成比例取决于云服务商向客户收取的价格，通常按租用GPU的每小时费用计算。英伟达希望云服务商作出多年期承诺，并在这类合作模式下使用其最新的Vera Rubin 200芯片。

telegram · zaihuapd · Dec 18, 05:00

**「Background」** Nvidia has traditionally sold its AI servers outright to cloud providers and data center operators, which then rented out the computing time themselves by the GPU-hour. Under the model reported here, Nvidia would instead keep the hardware on its own books and take a cut of that hourly rental revenue — Bloomberg reported a proposed charge of $5 per GPU-hour, with cloud partners getting a share of the proceeds.

**「Impact」** If adopted, the model would shift the upfront cost of overseas AI servers from cloud providers to Nvidia, easing capital-raising pressure on smaller GPU cloud operators that typically buy chips and rent out compute under multi-year contracts.

<details><summary>References</summary>
<ul>
<li><a href="https://www.tomshardware.com/tech-industry/artificial-intelligence/nvidia-will-charge-usd5-per-gpu-hour-to-rent-ai-servers-to-its-customers-instead-of-selling-them-to-curb-smuggling-to-china-cloud-providers-will-get-a-cut-of-usd3-per-hour-and-profit-sharing-above-usd8-but-nvidia-reportedly-retains-hardware-ownership">Nvidia will charge $5 per GPU-hour to rent AI servers to its customers...</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-17/nvidia-proposes-new-revenue-sharing-terms-to-cloud-providers">Nvidia Proposes New Revenue - Sharing Terms to Cloud Providers</a></li>
<li><a href="https://www.metirai.com/blog/neoclouds-vendor-financing-gpu-boom-2026">Neoclouds and the $800M Question: Inside the Vendor Financing ...</a></li>
<li><a href="https://mlq.ai/research/coreweave-gpu-cloud-debt-nvidia/">CoreWeave : The GPU Cloud Built on Debt and NVIDIA</a></li>

</ul>
</details>

**Tags**: `#英伟达`, `#云服务商`, `#AI数据中心`, `#收入分成`, `#彭博社报道`

---