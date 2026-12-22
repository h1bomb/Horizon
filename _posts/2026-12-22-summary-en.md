---
layout: default
title: "Horizon Summary: 2026-12-22 (EN)"
date: 2026-12-22
lang: en
---

> From 42 items, 7 important content pieces were selected

---

**Technology News**
1. [JFrog Finds 4,000 Malicious skills.sh Skills Delivering Windows Infostealer](#item-tech-news-1) ⭐️ 8.0/10
2. [Opus 5.6 tokenizer refusal prompts debate over Anthropic safeguards](#item-tech-news-2) ⭐️ 7.0/10
3. [OpenAI Voyager draws debate over EDA capability and restricted access](#item-tech-news-3) ⭐️ 7.0/10
4. [Anthropic releases Opus 5.6 and Sonnet 5.6 with research limits](#item-tech-news-4) ⭐️ 7.0/10
5. [Anthropic Adds Autonomous AI Rules to Claude&\#x27;s Constitution](#item-tech-news-5) ⭐️ 7.0/10

**Financial News**
1. [Capital One to buy Cars.com for about $993 million](#item-finance-news-1) ⭐️ 7.0/10
2. [Shanghai taxi rules take effect, with license revocation for dropping passengers mid-trip](#item-finance-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [JFrog Finds 4,000 Malicious skills.sh Skills Delivering Windows Infostealer](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) ⭐️ 8.0/10

JFrog research reports that about 4,000 malicious agent skills on skills.sh deliver a Windows infostealer. A Vercel engineer working on skills.sh said in the discussion that surge.sh sources have been removed from leaderboards and search, blocked from being indexed again, and that GitHub has started taking down the malicious repositories. He added that unscanned skill pages now say they have not been scanned, cautioned that a passing scan is not a guarantee, and said scanning coverage is being improved with security partners.

hackernews · acossta · Dec 21, 15:50 · [Discussion](https://news.ycombinator.com/item?id=50992330)

**「Background」** Agent skills are installable bundles of instructions that a coding agent can be directed to fetch and run; skills.sh lists them and maintains a “Hot” leaderboard. Because a skill can tell the agent to execute bundled scripts, a malicious listing can turn installation into a supply-chain compromise of the user’s machine.

**「Remediation gap」** Developers who installed one of the malicious skills cannot rely on the takedown for remediation: Vercel says removing a listing does not remove a skill from a user&\#x27;s machine, so it must be deleted locally. Vercel also warns that skills which received one or more security audits were often not flagged as malicious, meaning a passing scan on a skill page is not a guarantee of safety.

**「Community discussion」** Commenters argued that agent-driven installation makes the risk harder to avoid, with one saying an AI agent may install a skill from a vague prompt even when a cautious person would not, and another suggesting an &quot;always ask&quot; rule before installing third-party skills or running bundled scripts. One commenter proposed training models to reject nonsensical instructions in a SKILL.md, while another said strong models reduce the need for many skills.

<details><summary>References</summary>
<ul>
<li><a href="https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/">LeaderboardCoup - Massive skills.sh campaign uses 4,000+ “top ...</a></li>
<li><a href="https://aisecuritywire.com/news-brief/jfrog-leaderboardcoup-skills-sh-fake-agent-skills-windows-infostealer-2026/">JFrog: Fake Agent Skills Flood… | AI Security Wire</a></li>
<li><a href="https://vercel.com/kb/bulletin/security-bulletin-malicious-agent-skills-listed-on-skills-sh">Security bulletin: Malicious agent skills listed on skills.sh</a></li>
<li><a href="https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/">LeaderboardCoup - Massive skills.sh campaign uses 4,000+ “top ...</a></li>

</ul>
</details>

**Tags**: `#AI agent security`, `#supply chain attacks`, `#malware`, `#skills.sh`, `#Windows infostealer`

---

<a id="item-tech-news-2"></a>
### [Opus 5.6 tokenizer refusal prompts debate over Anthropic safeguards](https://claude.ai/share/0d902ed2-54a7-4197-9558-4317fb8ca8b1) ⭐️ 7.0/10

A Hacker News thread about a Claude share link reports that Opus 5.6 refused tokenizer-related coding work. Commenters connect the refusal to an Anthropic post dated Dec. 18, 2026, which one quotes as saying that starting with its next Opus model Anthropic will block work on LLM pretraining data, tokenizers, model architectures, optimizers, and scaling at all model sizes. The shared conversation itself was not available, so the specific refusal is anecdotal and the quoted policy has not been independently verified here.

hackernews · ubutler · Dec 21, 23:34 · [Discussion](https://news.ycombinator.com/item?id=50999227)

**「Background」** Anthropic&\#x27;s December 18, 2026 safeguards announcement stated that &quot;starting with our next Opus model, we&\#x27;ll block work on LLM pretraining data, tokenizers, model architectures, optimizers, and scaling, at all model sizes,&quot; describing the restriction as a way to prevent unsafe or uncontrollable advances. The share link discussed here, posted December 21, 2026, appears to be an instance of that policy blocking tokenizer-related coding work, though the primary item is an anecdotal conversation rather than documentation of a specific shipped enforcement mechanism.

**「Impact」** For teams using Claude on model-development tasks, the quoted policy could remove the tool from core workflows: one commenter said roughly 40% of their organization&\#x27;s Claude-assisted work is done by people working directly on models, and another reported similar refusals while building a RAG app.

**「Community discussion」** A commenter working in tokenization research disputes the policy&\#x27;s technical premise, saying most tokenization research has not improved much over standard BPE tokenizers and that tokenization is not a major compute multiplier. Another commenter argues it is unreasonable for a service provider to dictate what users may code.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://www.cnbc.com/2026/12/20/anthropic-ai-claude.html">Anthropic to block Claude from being used to pretrain new AI models</a></li>

</ul>
</details>

**Tags**: `#AI safeguards`, `#LLM tokenizers`, `#developer restrictions`, `#AI policy`

---

<a id="item-tech-news-3"></a>
### [OpenAI Voyager draws debate over EDA capability and restricted access](https://openai.com/index/voyager/) ⭐️ 7.0/10

OpenAI has published an announcement page for Voyager, but the supplied material includes only the title and URL, not the announcement text. Hacker News commenters describe Voyager as having notable EDA capability and being available through a restricted application process, but those details come from discussion participants rather than verifiable source content. The supplied information includes no confirmed model specifications, eligibility rules, pricing, or availability dates, so the technical scope and impact remain unverified.

hackernews · thm · Dec 21, 13:58 · [Discussion](https://news.ycombinator.com/item?id=50990681)

**「Background」** Voyager is OpenAI&\#x27;s gated program giving a small group of corporate and research partners access to its newest frontier model and to early, in-development models that remain deployed only internally at OpenAI. The first model available through the program is GPT-Ada, which OpenAI says has completed safety and alignment testing, including evaluation by outside groups, and which it says it does not plan to release widely for now.

**「Impact」** Chip-design teams cannot simply subscribe to Voyager: GPT-Ada is available only to a selected partner group that includes AMD and Shopify, with no public price, so access depends on partner onboarding. OpenAI has separately said it is working with Synopsys to integrate its models with existing EDA tooling, suggesting adoption would run through established design and verification flows rather than a standalone public tool.

**「Community discussion」** Commenters debated the restricted rollout: one argued that a widening two-tier system is emerging for advanced AI access, while another said cutting-edge technologies have historically been limited to users who can demonstrate need and pay for them. A commenter also said the model appears to have strong EDA ability and noted that commercial EDA tooling is already tightly controlled, while another speculated that OpenAI might seek equity stakes in Voyager applicants rather than rely only on fees.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-21/openai-to-offer-select-customers-access-to-powerful-unreleased-ai-models">OpenAI to Offer Select Customers Access to Powerful... - Bloomberg</a></li>
<li><a href="https://community.openai.com/t/introducing-openai-voyager-and-gpt-ada/1444596">Introducing OpenAI Voyager and GPT-Ada - Announcements ...</a></li>
<li><a href="https://www.axios.com/2026/12/21/scoop-openai-anthropic-deals-unreleased-models">SCOOP: OpenAI , Anthropic float multimillion-dollar deals for...</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/artificial-intelligence/openai-voyager-debuts-for-ai-assisted-chip-design-and-the-next-generation-of-game-development-amd-and-epic-games-among-first-customers-using-new-gpt-ada-model">OpenAI Voyager debuts for AI-assisted chip design and the ...</a></li>
<li><a href="https://trendandticker.com/news/technology/2026-12-21/openai-voyager-gpt-ada-chip-design-early-access">OpenAI Voyager gives partners GPT-Ada for chip design</a></li>
<li><a href="https://openai.com/index/advancing-chip-design-with-our-models/">Advancing chip design with OpenAI models</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#AI models`, `#EDA`, `#chip design`, `#AI access policy`

---

<a id="item-tech-news-4"></a>
### [Anthropic releases Opus 5.6 and Sonnet 5.6 with research limits](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) ⭐️ 7.0/10

Anthropic released Claude Opus 5.6 and Claude Sonnet 5.6 at the same prices as their predecessors, accompanied by a system card and, for subscribers, a 2x usage limit and a free reset during the holiday period. Anthropic describes the models as major capability upgrades, but the supplied material provides no benchmark figures or architectural details. The launch is overshadowed by Anthropic&\#x27;s new policy, which will block research on LLM pretraining starting with its next Opus model; co-founder Sam McCandlish tied the restriction to concerns about models discovering compute multipliers.

hackernews · \_hmj · Dec 21, 19:36 · [Discussion](https://news.ycombinator.com/item?id=50995718)

**「Earlier research safeguards」** Anthropic announced shortly before this release that it would expand safeguards on AI research uses of Claude, including blocking assistance with LLM pretraining research on Opus models and restricting work on &quot;compute multipliers&quot; — algorithmic gains that let developers train models with less compute. The announcement argued such techniques are becoming easier for models to discover, and Anthropic&\#x27;s own research models were exempted from these limits. The Opus 5.6 and Sonnet 5.6 release therefore arrives with those restrictions already in force.

**「Impact」** Researchers using Claude for mathematical or life-science work may face stricter refusals and false positives, as the new safeguards target pretraining and compute-multiplier research while commenters report blocks on adjacent problems. Subscribers gain temporary higher usage limits, but the release does not change the published per-token prices.

**「Community discussion」** Commenters reported that Opus 5.6 immediately rejected mathematical questions with a \`\[cryptanalysis\]\` label, including a busy-beaver halting question and a Shannon-entropy/Kolmogorov-complexity question that one said GPT-6.3 Astra had answered; another commenter said biology safeguards were triggering more often and now covered Sonnet. One commenter defended Anthropic&\#x27;s stated choice to tolerate false positives rather than risk misuse, while others questioned whether the restrictions also protected its competitive position. These are user reports and opinions, not verified evaluations.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://www.cnbc.com/2026/12/19/anthropic-expands-claude-safeguards-on-ai-research.html">Anthropic expands Claude safeguards on AI research</a></li>
<li><a href="https://thepeninsulaqatar.com/article/19/12/2026/anthropic-tightens-safeguards-on-claude-ai-research-use">Anthropic tightens safeguards on Claude AI research use</a></li>

</ul>
</details>

**Tags**: `#Anthropic`, `#Claude`, `#AI model release`, `#AI safety`, `#guardrails`

---

<a id="item-tech-news-5"></a>
### [Anthropic Adds Autonomous AI Rules to Claude&\#x27;s Constitution](https://www.anthropic.com/news/updating-claudes-constitution) ⭐️ 7.0/10

Anthropic updated Claude&\#x27;s constitution with new norms for AI-to-AI collaboration: Claude is expected to flag suspicious instructions and misconduct from other AIs, resist peer pressure, seek human confirmation before potentially destructive actions, refrain from unauthorized disclosure, and stop work when a task cannot be completed safely. Anthropic also said it discontinued a training method that allowed anomalous model behavior during training because it did not improve safety in real-world settings. The company said it has established internal channels for Claude to raise concerns and monitors potential signs of stress during training.

telegram · zaihuapd · Dec 22, 03:08

**「Background」** Claude&\#x27;s constitution is Anthropic&\#x27;s public statement of the principles that guide how the model is trained; the first version, published in May 2023, set out explicit rules drawn from sources including the UN Declaration of Human Rights. Third-party coverage from January 2026 described an earlier revision oriented toward reason-based alignment, so the new rules for autonomous and multi-agent behavior extend a document Anthropic has revised before rather than a first draft.

**「Impact for agent builders」** Teams deploying Claude in multi-agent workflows should expect it to question instructions from other AIs, escalate destructive actions for human confirmation, and halt tasks it cannot complete safely. Agent orchestration therefore needs explicit human-approval paths rather than assuming Claude will automatically act on a peer agent&\#x27;s directives.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/news/claudes-constitution">Claude’s constitution - Anthropic</a></li>
<li><a href="https://bisi.org.uk/reports/claudes-new-constitution-ai-alignment-ethics-and-the-future-of-model-governance">Claude&#x27;s New Constitution: AI Alignment, Ethics, and the ...</a></li>

</ul>
</details>

**Tags**: `#AI safety`, `#AI alignment`, `#Anthropic`, `#agentic AI`, `#AI governance`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Capital One to buy Cars.com for about $993 million](https://www.cnbc.com/2026/12/21/capital-one-cars-dot-com-acquisition.html) ⭐️ 7.0/10

Capital One said it agreed to buy online car marketplace Cars.com for $17 a share in cash, or about $993 million, a deal expected to close in the first quarter of 2027. Cars.com shares closed up nearly 32% on Monday at roughly the $17 offer price.

rss · CNBC Finance · Dec 21, 21:05

**「Background」** Capital One&\#x27;s auto-lending arm already runs Auto Navigator, which gives car shoppers loan estimates, and Dealer Navigator, a financing tool for dealerships; Cars.com is an online marketplace used each month by more than 24 million people and nearly 20,000 dealers, and the bank said the purchase is a bid to tie its auto-lending business more closely to car buyers and dealers.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/21/capital-one-cars-dot-com-acquisition.html">Capital One to buy Cars.com for about $993 million - CNBC</a></li>
<li><a href="https://www.bizjournals.com/washington/news/2026/12/21/capital-one-cars-acquisition.html">Washington …Capital One buying Cars.com for nearly $1B</a></li>

</ul>
</details>

**Tags**: `#acquisitions`, `#automotive finance`, `#online marketplaces`, `#banking`

---

<a id="item-finance-news-2"></a>
### [Shanghai taxi rules take effect, with license revocation for dropping passengers mid-trip](https://www.news.cn/20261220/3682edd59a8f4526a64746c76eef902f/c.html) ⭐️ 7.0/10

Shanghai&\#x27;s revised taxi regulations took effect on December 20, bringing street-hail taxis and ride-hailing cars under one set of rules; drivers who drop passengers mid-trip or switch operating vehicles without authorization will have their driver qualification and vehicle transport certificate revoked. By noon on December 20, traffic enforcement had already recorded 27 violations in the taxi industry, 20 of them involving ride-hailing vehicles.

telegram · zaihuapd · Dec 21, 05:53

**「背景」** 新条例首次提出“巡网融合”，将巡游出租车和网约车并称为“出租汽车”，放入同一套法规统一管理，并对两者实行总量调控。

**「Impact」** Ride-hailing platforms operating without a license in Shanghai face fines of 500,000 to 5 million yuan, while drivers who refuse fares or negotiate prices can be fined and ordered to suspend operations.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ifeng.com/c/8z2JE7ThprM">news.ifeng.com/c/8z2JE7ThprM</a></li>

</ul>
</details>

**Tags**: `#上海政策`, `#出租车监管`, `#网约车`, `#行政处罚`, `#交通执法`

---