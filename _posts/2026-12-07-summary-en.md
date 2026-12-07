---
layout: default
title: "Horizon Summary: 2026-12-07 (EN)"
date: 2026-12-07
lang: en
---

> From 31 items, 7 important content pieces were selected

---

**Technology News**
1. [Anonymous Lean formalization claims resolution of singularities](#item-tech-news-1) ⭐️ 8.0/10
2. [Tencent&\#x27;s Hy4 and HyProver report 65 of 140 math problems solved](#item-tech-news-2) ⭐️ 8.0/10
3. [Google DeepMind open-sources Formal Papers, a 28,000-paper Lean 4 corpus](#item-tech-news-3) ⭐️ 8.0/10
4. [Commenters dispute blog&\#x27;s claim that local models are good enough now](#item-tech-news-4) ⭐️ 7.0/10
5. [NSA reportedly weighing restrictions on AI-powered cryptography work](#item-tech-news-5) ⭐️ 7.0/10
6. [Datasette Apps plugin adds sandboxed HTML+JS apps with query access](#item-tech-news-6) ⭐️ 7.0/10

**Financial News**
1. [Mercedes-Benz and labor representatives reach preliminary deal preserving all German plants](#item-finance-news-1) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Anonymous Lean formalization claims resolution of singularities](https://www.math.ias.edu/~bhatt/resolutions/index.html) ⭐️ 8.0/10

An anonymous posting presents a Lean formalization that claims to prove resolution of singularities, a result of interest to algebraic geometers and formal-verification researchers. The supplied material contains no verification, no exposition of the proof, and no information about which models or tools were used. It therefore remains an unconfirmed claim rather than an established proof.

hackernews · fireflysentinel · Dec 7, 01:58 · [Discussion](https://news.ycombinator.com/item?id=50790089)

**「Background」** Resolution of singularities asks whether every algebraic variety can be transformed into a nonsingular one; Hironaka proved a characteristic-zero version, while the positive- and mixed-characteristic case referred to on the IAS page has remained open. The IAS page states that an anonymous sender authorized sharing Lean code for that result, and a GitHub mirror reports that roughly 4.5 million lines compiled over several days.

**「Verification gap blocks reuse」** Because the posting supplies no statement of scope, axioms, build instructions, or checking results, Lean users and algebraic geometers have no basis yet to cite the claim or reuse it as a lemma in their own developments; the practical step is to wait for the proof to be checked, with the supplied comment pointing to the Lean Prover Zulip thread as the place where that discussion is happening. Whether an eventual formalization would even be compatible with existing formal-math libraries cannot be assessed from the material provided.

**「Community discussion」** Commenters called the claim potentially groundbreaking, with one noting that Heisuke Hironaka won a Fields Medal for a restricted version and that the general problem has remained open for about 60 years; another asked which models were used and who would bear the likely inference costs. These are reactions to an unverified claim, not confirmation of the result.

<details><summary>References</summary>
<ul>
<li><a href="https://www.math.ias.edu/~bhatt/resolutions/">Resolutions - math.ias.edu</a></li>
<li><a href="https://github.com/CBirkbeck/resolutionOfSingularities">GitHub - CBirkbeck/resolutionOfSingularities</a></li>

</ul>
</details>

**Tags**: `#Lean`, `#formal verification`, `#automated theorem proving`, `#algebraic geometry`, `#AI research`

---

<a id="item-tech-news-2"></a>
### [Tencent&\#x27;s Hy4 and HyProver report 65 of 140 math problems solved](https://hy.tencent.ai/research/hymath?langVersion=en) ⭐️ 8.0/10

Tencent researchers have released Hy4, an open-source model, and HyProver, a multi-agent theorem-proving system, reporting that they solved 65 of 140 mathematical benchmark problems. A commenter quoting the page says 52 problems were solved by Hy4 alone and 13 more when it was paired with HyProver. The result is a team-reported benchmark claim rather than an independently verified evaluation, and with only the linked page available here, the specific benchmark, baselines, and evaluation protocol could not be checked.

hackernews · iamjs · Dec 6, 16:04 · [Discussion](https://news.ycombinator.com/item?id=50784883)

**「Background」** The 65-problem result is benchmark-specific: HYM140 is Tencent&\#x27;s 140-problem collection spanning geometry, analysis, algebra, number theory, combinatorics, graph theory, and theoretical computer science, and the reported total comprises 52 solved by Hy4 alone plus 13 more with HyProver \[tool-2-1\]\[tool-2-2\]. Tencent&\#x27;s Hyra results repository reportedly lists the results as of December 1, 2026, including a counterexample to a case of Hammer&\#x27;s X-ray problem that had been open since 1961 \[tool-2-1\]\[tool-2-3\].

**「Impact」** For developers selecting models for Lean work, the decisive variable may be the harness rather than the headline count: commenter buildbot reports running AutoFormBench, a separate Lean-formalization benchmark, and getting 32% from Hy4-Flash on a 74-question subset, behind Astra 6.2 at 74% and Astra 6.0 at 63%, but ahead of GLM5.3 Flash at 9.5% and GPT-5.6 Sol and Inkling 2 Mini at 15% each. That gap argues for validating on your own formalization tasks before assuming the 65/140 result transfers.

**「Community discussion」** Commenters split between enthusiasm and skepticism: lsb noted Hy4&\#x27;s score of 35 on the Artificial Analysis Intelligence index and its 800B-parameter \(50B active\) size relative to larger comparison models, and argued that local models such as recent Qwen releases, given the right harnesses, could also find interesting mathematical results, while coffinbirth argued the gains stem from Lean&\#x27;s trial-and-error feedback loop and the tokens an organization can spend, making Lean rather than the model the key ingredient. albert\_e clarified that 65 is the number of benchmark problems solved out of 140 rather than the age of a single problem, and fireflysentinel was dismissive, saying open models still trail Claude Haiku on that index.

<details><summary>References</summary>
<ul>
<li><a href="https://www.zeniteq.com/news/tencent-s-hy4-and-hyprover-claim-65-math-results-5lv5c2">Tencent’s Hy4 and HyProver Claim 65 Math Results | Zeniteq</a></li>
<li><a href="https://officechai.com/ai/chinas-tencent-says-its-open-hy4-model-has-solved-a-65-year-old-geometry-problem/">China&#x27;s Tencent Says Its Open Hy4 Model Has Solved A 65-Year ...</a></li>
<li><a href="https://dev.ponkotsu.dev/entry/tencent-hy4-hyprover-65-open-math-problems-hym140-en">Tencent&#x27;s Hy4 and HyProver Solve 65 Open Math Problems — 65 ...</a></li>

</ul>
</details>

**Tags**: `#AI for mathematics`, `#open-source LLMs`, `#Lean theorem proving`, `#model benchmarks`

---

<a id="item-tech-news-3"></a>
### [Google DeepMind open-sources Formal Papers, a 28,000-paper Lean 4 corpus](https://github.com/google-deepmind/formal-papers) ⭐️ 8.0/10

Google DeepMind has open-sourced Formal Papers on GitHub, a collection of AI-generated Lean 4 formalizations of math and computer science papers spanning 43 repositories and about 28,000 papers in its initial release. The entries are described as kernel-checked by Lean 4, but DeepMind flags 1,109 papers as having key conclusions disproved and says some formalizations likely contain errors or theorem statements that diverge from the originals. That makes the corpus a large-scale formalization resource, not a validated record of the source papers.

telegram · zaihuapd · Dec 7, 00:19

**「Background」** Lean 4 is a proof assistant whose kernel checks each formal proof term against the surrounding definitions and axioms; that check establishes proof validity, not that the formal statement faithfully captures an original paper’s informal claim. DeepMind’s repository describes Formal Papers as built on PaperLib, a shared library of reusable definitions, structures, and theorems for its Lean 4 formalizations.

**「Impact」** Researchers and developers should not treat kernel acceptance as evidence that a formalization faithfully represents its paper: the 1,109 flagged entries and possible theorem-statement mismatches require cross-checking against the originals before the corpus is used for benchmarks, training data, or downstream proof work.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/google-deepmind/formal-papers">GitHub - google - deepmind / formal - papers : Open collection of...</a></li>

</ul>
</details>

**Tags**: `#Lean 4`, `#formal verification`, `#AI-generated proofs`, `#DeepMind`, `#open source`

---

<a id="item-tech-news-4"></a>
### [Commenters dispute blog&\#x27;s claim that local models are good enough now](https://www.potluria.com/blog/local-models-are-good-enough-now) ⭐️ 7.0/10

A Hacker News-linked blog post argues that locally run open-weight language models have become good enough for real work, but the item supplies no source text, benchmarks, or release details, so the claim is presented as opinion rather than a demonstrated capability. Commenters push back on generalizing from one user&\#x27;s experience: Aurornis calls the author&\#x27;s success with Qwen3.8-27B &quot;not normal&quot; and says the model only trades results with Haiku on average, while andai notes a similar &quot;running local models is good now&quot; post six months earlier that centered on Gemma 4 26B A4B. Others frame &quot;good enough&quot; as context-dependent, requiring a task-specific eval and tradeoffs around privacy, cost, and resilience.

hackernews · potluri · Dec 6, 12:32 · [Discussion](https://news.ycombinator.com/item?id=50783316)

**「Background」** Local models are open-weight LLMs run on a user&\#x27;s own hardware rather than through a vendor API, so their practicality depends heavily on memory footprint and quantization. Qwen3.8-27B, one model cited in the debate, has a BF16 size of roughly 53.8 GB but can be quantized to about 8.4 GB at roughly 2.5 bits per weight, small enough to run on a 24 GB Mac Mini; it is a 27B-parameter model in the same weight class as Gemma 4 31B.

**「Community debate」** The most useful disagreement is over evidence: Aurornis and andai question whether one model&\#x27;s anecdotal fit generalizes and point to benchmark scores and an earlier local-model post, while alexhans argues the right test is a custom benchmark, integration test, or eval harness that reliably passes. PaulKeeble adds an economic caveat, arguing that local deployment mainly makes sense for privacy needs or substantial sustained usage because hardware prices remain high relative to cloud.

<details><summary>References</summary>
<ul>
<li><a href="https://canitrun.dev/models/compare/qwen3.8-27b-vs-gemma-4-31b/">Qwen 3 . 8 27 B vs Gemma 4 31B: VRAM &amp; Benchmarks</a></li>
<li><a href="https://www.youtube.com/watch?v=rfcf3HDB5f8">How I Ran Qwen 3 . 8 - 27 B GSQ-RCO on a 24GB Mac Mini ! - YouTube</a></li>

</ul>
</details>

**Tags**: `#local LLMs`, `#open-weight models`, `#model evaluation`, `#AI infrastructure`

---

<a id="item-tech-news-5"></a>
### [NSA reportedly weighing restrictions on AI-powered cryptography work](https://www.reuters.com/world/us-nsa-weighing-restrictions-ai-powered-cryptography-work-2026-12-06/) ⭐️ 7.0/10

Reuters reported on December 6 that the U.S. National Security Agency is weighing restrictions on AI-powered cryptography work. The report, as supplied, gives no specifics on what form any restriction would take, which organizations or research it would cover, what legal authority would underpin it, or whether it is anything more than an internal deliberation. The NSA has not been confirmed to have announced a policy, and no technical detail on the AI cryptography work in question was provided.

hackernews · m-hodges · Dec 6, 20:29 · [Discussion](https://news.ycombinator.com/item?id=50787397)

**「Background」** The report follows earlier reporting that Alphabet&\#x27;s Google, OpenAI and Anthropic had already paused AI-powered cryptography research at the NSA&\#x27;s request, suggesting informal pressure preceded any formal restrictions. That earlier pause, reported by Reuters, gives the agency&\#x27;s current review a concrete precedent for limiting lab work rather than only publishing guidance.

**「Impact」** The reported measures would fall on AI developers doing cryptographic research rather than on ordinary encryption users: Reuters and other outlets say the NSA is considering security clearances for sensitive work and limits on commercial AI users&\#x27; ability to identify cryptographic weaknesses. Because no formal rule has been published, affected labs face uncertainty about whether ongoing cryptanalysis work would require cleared personnel or become restricted, a planning concern that also bears on outside researchers who rely on commercial models.

**「Community discussion」** Commenters drew a parallel to the 1990s encryption export fights and debated what motive would drive such a move, with one reading it as a sign the NSA believes major classical cryptanalytic weaknesses exist in widely used schemes, and another linking it to recent frontier-lab collaboration with the agency. Others questioned what legal authority the NSA would have to restrict cryptography work conducted inside the United States, noting that past export controls did not reach domestically shared encryption. These are speculative reactions, not established facts about the reported policy.

<details><summary>References</summary>
<ul>
<li>NSA is weighing restrictions on AI-powered cryptography work</li>
<li><a href="https://www.cnbc.com/2026/12/06/nsa-ai-restrictions-cryptography.html">NSA is weighing restrictions on AI-powered cryptography work</a></li>
<li><a href="https://www.rappler.com/technology/national-security-agency-weighing-restrictions-ai-powered-cryptography-work/">US NSA weighing restrictions on AI-powered cryptography work</a></li>

</ul>
</details>

**Tags**: `#NSA`, `#cryptography`, `#AI policy`, `#encryption`, `#national security`

---

<a id="item-tech-news-6"></a>
### [Datasette Apps plugin adds sandboxed HTML+JS apps with query access](https://simonwillison.net/2026/Dec/6/datasette-apps/) ⭐️ 7.0/10

Simon Willison introduced Datasette Apps, a plugin \(datasette-apps\) that lets HTML+JavaScript applications live inside Datasette, running in a sandbox that gives them controlled access to run queries against attached databases. He announced it as Day 6 of the Datasette Advent series, with a video demo in which he builds a custom dashboard app against iNaturalist pelican sighting data. The post itself is a short announcement: it links to the plugin&\#x27;s GitHub README for details and provides no version number, installation instructions, or specifics of how the sandbox constrains what an app can query.

rss · Simon Willison · Dec 6, 21:40

**「Background」** Datasette is an open-source tool for publishing and exploring data, and its plugin system lets developers add functionality such as output formats and visualizations. Datasette Apps uses that plugin model to host HTML and JavaScript applications inside Datasette; the plugin&\#x27;s README says these apps run in a sandbox limited to approved data access and blocked from communicating with external sites unless those hosts are explicitly allowed.

**「Impact」** For Datasette users interested in the capability, the linked datasette-apps README is the only documented source of setup and sandbox behavior, since the announcement supplies a demo video but no stated permission model or install steps. Anyone assessing whether the sandbox limits apps to the queries an operator intends will need to check the repository directly.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/datasette/datasette-apps">GitHub - datasette/datasette-apps: Apps that live inside ...</a></li>
<li><a href="https://datasette.io/plugins">Datasette Plugins</a></li>

</ul>
</details>

**Tags**: `#datasette`, `#open-source`, `#sandboxing`, `#data-tooling`, `#web-apps`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Mercedes-Benz and labor representatives reach preliminary deal preserving all German plants](https://media.mercedes-benz.com/en/article/60bb540f-35c5-4ce1-9e84-b194aa1b812f) ⭐️ 8.0/10

Mercedes-Benz and labor representatives reached a preliminary agreement to keep all German factories and invest more than €7 billion in German vehicle assembly and parts plants, with employees giving up the 35-hour week to work 2.5 additional unpaid hours per week without a pay increase, according to a joint statement.

telegram · zaihuapd · Dec 6, 13:46

**「Background」** The 35-hour week has long underpinned high pay in Germany’s car industry, and Mercedes had warned that domestic production was losing competitiveness, freezing new German investment in November. Before the tentative deal, management had floated closing two German plants, ending a protracted standoff over domestic production.

**「Who is affected」** Mercedes-Benz&\#x27;s German factory workers keep their plants and more than €7 billion of investment under the preliminary deal, but each employee gives up the 35-hour week and works 2.5 extra hours weekly without extra pay — lowering the company&\#x27;s labour cost per hour worked without resorting to the closures and compulsory layoffs management had put on the table.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-05/mercedes-reaches-deal-to-end-35-hour-week-keep-plants-open">Mercedes - Benz to End 35- Hour Week, Invest € 7 Billion ... - Bloomberg</a></li>
<li><a href="https://eadaily.com/en/news/2026/12/06/free-labor-and-premium-cuts-mercedes-factories-were-saved-in-germany">Free labor and premium cuts: Mercedes factories were saved in...</a></li>

</ul>
</details>

**Tags**: `#Mercedes-Benz`, `#German auto industry`, `#labor agreement`, `#factory investment`, `#cost competitiveness`

---