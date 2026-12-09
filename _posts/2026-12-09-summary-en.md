---
layout: default
title: "Horizon Summary: 2026-12-09 (EN)"
date: 2026-12-09
lang: en
---

> From 43 items, 11 important content pieces were selected

---

**Technology News**
1. [vLLM v0.35.0 ships Python 3.14, CUDA 13.2, and new model support](#item-tech-news-1) ⭐️ 8.0/10
2. [HashiCorp Publishes Security Update on CI Systems](#item-tech-news-2) ⭐️ 8.0/10
3. [Google releases Nano Banana 3 image model with object editing](#item-tech-news-3) ⭐️ 8.0/10
4. [Google&\#x27;s Anneal verifies Rust programs in Lean 4 \(alpha\)](#item-tech-news-4) ⭐️ 7.0/10
5. [EU’s revived Chat Control proposal draws mass-surveillance warnings](#item-tech-news-5) ⭐️ 7.0/10
6. [OpenRouter&\#x27;s State of AI 2026: token growth, falling enterprise spend](#item-tech-news-6) ⭐️ 7.0/10
7. [Earshot demo runs 4-bit speech-to-text in Mobile Safari](#item-tech-news-7) ⭐️ 7.0/10
8. [Microsoft Urges US Law by Mid-2027 to Ban Dangerous AI Capabilities](#item-tech-news-8) ⭐️ 7.0/10
9. [ChatGPT&\#x27;s dotmail gives dot an independent email address](#item-tech-news-9) ⭐️ 7.0/10
10. [EU designates AWS and Azure as DMA gatekeepers with six-month deadline](#item-tech-news-10) ⭐️ 7.0/10

**Financial News**
1. [CSIS report: China outspent U.S. more than five-to-one on industrial policy](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [vLLM v0.35.0 ships Python 3.14, CUDA 13.2, and new model support](https://github.com/vllm-project/vllm/releases/tag/v0.35.0) ⭐️ 8.0/10

vLLM v0.35.0 is released with 1,709 commits, moving all release Docker images to Python 3.14 by default, the default CUDA build to CUDA 13.2.1 with FlashInfer 0.7.6.post1, and ROCm images and wheels to ROCm 10.1 with AITER v0.1.30.post2 and MORI v1.2.4. The release adds serving support for Kimi K3.1 Pro on NVIDIA Blackwell and AMD MI355X, Tencent HY4 and HY4 Flash with multimodal support, Thinking Machines Inkling 2 Small and Mini, and several other models across NVIDIA and AMD hardware. It also removes Mamba1 models and kernels, the lm-format-enforcer structured-output backend, DBRX, TeleChat2/3, TeleFLM, OpenPangu-VL, and JinaEmbeddingsV5Model, while deprecating legacy grpc\_server, api\_server, run\_batch, and the TorchAO quantization backend for removal in v0.37.0.

github · khluu · Dec 8, 11:07

**「Background」** vLLM is an open-source LLM inference and serving engine distributed as Python wheels and platform-specific Docker images for CUDA, ROCm, CPU, and XPU. Those artifacts bundle a matched Python, GPU runtime, kernel, and model-support stack, so a release upgrade can affect both what can be served and whether an existing deployment environment remains compatible. This release moves the default images from Python 3.12 to 3.14 and the default CUDA build from 13.0 to 13.2.1, while ROCm images move to 10.1.

**「Impact」** Teams pinning vLLM or loading affected checkpoints must audit before upgrading: Mamba1, DBRX, TeleChat2/3, TeleFLM, OpenPangu-VL, and JinaEmbeddingsV5Model users lose support in this release, and embedding/lm\_head LoRA now requires opt-in. Deployments relying on the removed lm-format-enforcer backend or the removed --disable-cascade-attn flag must switch configurations.

**Tags**: `#vllm`, `#llm-inference`, `#model-serving`, `#open-source`, `#gpu-support`

---

<a id="item-tech-news-2"></a>
### [HashiCorp Publishes Security Update on CI Systems](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844) ⭐️ 8.0/10

HashiCorp published a security update concerning its CI systems, an advisory relevant to release integrity and supply-chain risk. The supplied item does not include the advisory text, so the affected products, versions, and remediation steps are not established here. Community discussion points to stolen HashiCorp release keys and related attacker activity, but those claims are not confirmed by the source excerpt.

hackernews · Arqu · Dec 8, 12:57 · [Discussion](https://news.ycombinator.com/item?id=50807594)

**「Background」** HashiCorp&\#x27;s bulletin HCSEC-2026-64 says the company detected malicious activity in its CI systems on December 5, 2026, and published the advisory on December 7, updated December 8. Reporting on the incident says two HashiCorp bot accounts pushed secret-stealing GitHub Actions workflows and Go tests into 12 repositories, and that stolen CI credentials raised concern about unauthorized release signing; Aikido reported that no malicious release had been found yet.

**「What users should do」** HashiCorp&\#x27;s bulletin asks users to temporarily avoid automated upgrades of Terraform, its providers and other HashiCorp software until the investigation concludes and potentially affected signing credentials have been rotated, according to The Hacker News&\#x27; reading of the advisory. Aikido&\#x27;s analysis likewise recommends holding off on new releases of affected projects until HashiCorp confirms the exposed credentials have been rotated and the compromise remediated — a third-party recommendation, not a HashiCorp commitment.

**「Community Discussion」** One commenter reported that their company, Gigasheet, was hit by the same attacker over Thanksgiving and shared indicators of compromise, including the domain euploading\[.\]com and two source IPs; they asked HashiCorp staff to check additional domains for attacker logins. Other commenters linked a report about stolen HashiCorp release keys and discussed broader breach trends, but these are community reports rather than confirmed advisory details.

<details><summary>References</summary>
<ul>
<li><a href="https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-8-2026/78844">HCSEC - 2026 - 64 - Security Update Regarding HashiCorp CI ...</a></li>
<li><a href="https://shiftdelete.net/en/hashicorp-ci-breach-release-signing-keys-terraform-vault">HashiCorp CI Breach Exposes Release Signing Keys for Terraform...</a></li>
<li><a href="https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk">Stolen HashiCorp release keys put Terraform and Vault users at risk</a></li>
<li><a href="https://thehackernews.com/2026/12/hashicorp-urges-users-to-pause.html">HashiCorp Urges Users to Pause Automated Terraform and Vault...</a></li>
<li><a href="https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk">Stolen HashiCorp release keys put Terraform and Vault users at risk</a></li>
<li><a href="https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-8-2026/78844">HCSEC- 2026 -64 - Security Update Regarding HashiCorp CI Systems ...</a></li>

</ul>
</details>

**Tags**: `#supply chain security`, `#CI/CD security`, `#HashiCorp`, `#release key compromise`, `#incident response`

---

<a id="item-tech-news-3"></a>
### [Google releases Nano Banana 3 image model with object editing](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) ⭐️ 8.0/10

Google released Nano Banana 3, an image model rolling out globally in the Gemini app and Google Search. It can edit individual objects in an image, apply colors by hex value, specify fonts, and produce transparent backgrounds and custom styles. Google AI Pro and Ultra subscribers also get it in Google Pics, Docs, Slides and Drive, and Google claims improvements in multi-turn consistency, subject consistency and text rendering.

hackernews · ollin · Dec 8, 17:03 · [Discussion](https://news.ycombinator.com/item?id=50810966)

**「Preceding versions」** Nano Banana is Google&\#x27;s image-generation model line inside Gemini, and this third release follows earlier versions that community members refer to as Nano Banana 2.1 and use as the baseline in head-to-head comparisons. Google&\#x27;s stated improvements this time center on multi-turn consistency, subject consistency and text rendering — the properties that determine whether repeated edits and prompts hold together across a session.

**「Impact」** For Google AI Pro and Ultra subscribers, Nano Banana 3&\#x27;s editing controls are available inside Google Pics, Docs, Slides and Drive, while other users reach the model through Gemini and Search.

**「Community discussion」** One commenter reported that a zipper-merge diagram finally made sense after earlier models produced incoherent scenes, while another said a sailing-knot prompt still failed. A separate commenter built a head-to-head comparison against Nano Banana 2.1 and said quality on straightforward prompts seemed similar, suggesting the gains are task-dependent.

**Tags**: `#generative AI`, `#image generation`, `#Google Gemini`, `#model release`, `#AI benchmarking`

---

<a id="item-tech-news-4"></a>
### [Google&\#x27;s Anneal verifies Rust programs in Lean 4 \(alpha\)](https://github.com/google/anneal) ⭐️ 7.0/10

Google has published Anneal, an open-source project that lets Rust programs be formally verified in Lean 4. According to project documentation quoted by a commenter, the current alpha keeps specifications out-of-line in Lean modules and ships an untrusted Rust-syntax lowering tool under tools/anneal-spec/, with first-class inline Rust specification syntax listed only as roadmap work. The available material does not make clear whether the tool targets memory safety in unsafe Rust, general functional correctness, or both, and no adoption or independent evaluation is reported.

hackernews · droidjj · Dec 9, 03:30 · [Discussion](https://news.ycombinator.com/item?id=50818064)

**「Background」** Proof-oriented Rust tooling generally connects Rust code and its specifications to a proof assistant, where a checker can verify that the code satisfies those specifications. Anneal is not the first such effort: commenters cite Aeneas as a comparable framework targeting Lean and other proof assistants, and a README passage quoted in the comments says Anneal’s alpha keeps specifications in separate Lean modules, with inline Rust specification syntax only on the roadmap.

**「Alpha-stage spec workflow」** In the current alpha, specifications live out-of-line in Lean modules and are lowered by an untrusted Rust-syntax tool in tools/anneal-spec/, with first-class inline Rust specification syntax listed only as roadmap work, according to repository text quoted in the comments. Early adopters therefore maintain specifications in a separate Lean file rather than annotating Rust source, and teams already using Aeneas — which translates Rust&\#x27;s MIR into a pure lambda calculus — face a different workflow rather than a drop-in alternative.

**「Community discussion」** Commenters pressed on scope: nylonstrung argued that proving memory safety while using unsafe Rust and proving general program correctness are orthogonal goals, and doubted a single library could serve both well, while gr\_norm asked how Anneal compares with the Aeneas Rust verification framework for Lean and other proof assistants. Animats noted that the inline specification language is not yet defined anywhere findable and asked what a programmer must actually write — entry and exit conditions, loop invariants, or struct invariants — calling it a key design question.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/AeneasVerif/aeneas">GitHub - AeneasVerif/ aeneas : A verification toolchain for ...</a></li>
<li><a href="https://github.com/google/anneal">GitHub - google/ anneal : Formal verification for Rust programs ...</a></li>

</ul>
</details>

**Tags**: `#Rust`, `#Lean 4`, `#formal verification`, `#program correctness`, `#open source`

---

<a id="item-tech-news-5"></a>
### [EU’s revived Chat Control proposal draws mass-surveillance warnings](https://www.thomasfazi.com/p/the-eu-is-sneaking-mass-surveillance) ⭐️ 7.0/10

An analysis argues that the EU is reviving its Chat Control proposal through a less visible legislative route and warns that it would create mass surveillance of private communications. The supplied material identifies the piece as opinion/analysis rather than primary reporting, so the exact text and procedural vehicle are not independently established here. Commenters relay that the seventh trilogue on “Chat Control 2.0” ended without agreement, with the European Parliament and Council still far apart and EP groups defending their red lines.

hackernews · iamnothere · Dec 8, 16:59 · [Discussion](https://news.ycombinator.com/item?id=50810882)

**「What Chat Control is and where it stands」** Chat Control is shorthand for the EU regulation that would require messaging and email providers to detect and report child sexual abuse material, an obligation critics say amounts to scanning private communications and undermines end-to-end encryption. The file has been contested for years: commenters on the thread cite a 2023 Council Legal Service analysis concluding that detection orders aimed at all users of a service would constitute indiscriminate surveillance, and note that the Parliament&\#x27;s 2023 negotiating mandate permitted detection only against a specific subject and with a judicial order.

**「Impact」** According to a commenter citing the 2023 Council Legal Service analysis, detection orders aimed at all users of a service would amount to indiscriminate surveillance; the European Parliament’s 2023 mandate instead allowed detection against a specific subject only with a judicial order. That leaves messaging providers and users facing a clear compatibility question: whether any revived proposal preserves targeted, judicially authorized detection or permits service-wide scanning.

**「Community discussion」** Commenters disagree about momentum: one says the failed seventh trilogue shows the fight is working because Parliament and Council remain “miles apart,” while another asks which side is actually winning after repeated revivals. Another commenter calls the recurring pushes a “ratchet” that moves surveillance powers in only one direction, though that is an opinion rather than a documented outcome.

**Tags**: `#EU policy`, `#surveillance`, `#encryption`, `#privacy`, `#chat control`

---

<a id="item-tech-news-6"></a>
### [OpenRouter&\#x27;s State of AI 2026: token growth, falling enterprise spend](https://openrouter.ai/state-of-ai/2026) ⭐️ 7.0/10

OpenRouter published its State of AI, 2026 report, which presents platform usage data rather than a product release. According to the report as discussed by commenters, OpenRouter peaked at about 250 trillion tokens per week, 57% of enterprises used more tokens in November than June, and nearly a third still saw spending fall, while model switching accelerated. Commenters cautioned that OpenRouter covers only a slice of the AI market and that global usage is much larger.

hackernews · vinhnx · Dec 8, 17:00 · [Discussion](https://news.ycombinator.com/item?id=50810899)

**「Background」** OpenRouter&\#x27;s State of AI is an annual analysis of traffic routed through its model-routing platform; the 2026 edition covers 3.1 quadrillion tokens and contrasts open-weight models&\#x27; lead in token volume with closed models&\#x27; lead in spend. The prior edition had reported that Chinese open-weight models averaged roughly 13% of weekly token volume on OpenRouter and reached nearly 30% in some weeks. That platform-only scope means the report samples the market rather than measuring it completely.

**「Impact」** Teams relying on OpenRouter&\#x27;s data should not treat its 250 trillion weekly tokens as a market-wide total: one commenter cites 490 trillion tokens per day globally and says most traffic still runs through Anthropic and OpenAI, so capacity and competitive conclusions drawn from OpenRouter alone may be off by orders of magnitude.

**「Community discussion」** Commenters broadly agreed the report is useful but partial. keeda argued OpenRouter is a small window on a much larger market, citing 250T tokens/week at peak versus 490T/day globally, while ddvx said the pattern of rising token volume with flat or falling spend also appears in the Ramp AI index and matches faster model switching.

<details><summary>References</summary>
<ul>
<li><a href="https://openrouter.ai/state-of-ai/2026">State of AI 2026 | OpenRouter</a></li>
<li><a href="https://www.usecarly.com/blog/llm-market-share/">LLM Market Share 2026 : ChatGPT, Gemini, Claude and More</a></li>

</ul>
</details>

**Tags**: `#AI industry`, `#LLM usage`, `#enterprise AI spending`, `#OpenRouter`, `#model switching`

---

<a id="item-tech-news-7"></a>
### [Earshot demo runs 4-bit speech-to-text in Mobile Safari](https://simonwillison.net/2026/Dec/8/earshot/) ⭐️ 7.0/10

Robert Wittams ported the Cohere Transcript 2 Nano speech-to-text model to ONNX and quantized it to 4 bits, reducing it from 933 MB to roughly 290 MB. The resulting Earshot demo runs the model in a browser via WebAssembly and successfully performed real-time transcription in Mobile Safari on an iPhone, according to Simon Willison. Wittams used Opus 5.5 to help with the port.

rss · Simon Willison · Dec 8, 22:38

**「Background」** The model behind Earshot is Cohere&\#x27;s Transcript 2 Nano, which Simon Willison had written about a day earlier after getting it to run real-time transcription on a Mac. At 933 MB, it was then considered too large to run comfortably in WebAssembly in a browser — the constraint that Earshot&\#x27;s ONNX port and 4-bit quantization were built to address.

**「Impact」** The demo shows that browser-based speech-to-text can run on Mobile Safari, but the approximately 290 MB quantized model remains a substantial download for users.

**Tags**: `#on-device speech recognition`, `#WebAssembly`, `#model quantization`, `#ONNX`, `#browser AI`

---

<a id="item-tech-news-8"></a>
### [Microsoft Urges US Law by Mid-2027 to Ban Dangerous AI Capabilities](https://www.cnn.com/2026/12/08/tech/microsoft-ai-law) ⭐️ 7.0/10

Microsoft president Brad Smith said in a December 8 post that the US should pass bipartisan legislation in the first half of 2027 barring companies from releasing dangerous AI capabilities, and he was scheduled to meet members of Congress that day. The company&\#x27;s five-point proposal includes prohibiting AI built to break encryption, banning frontier models from improving themselves without effective human oversight, placing the most advanced models under government supervision, and requiring verification of users&\#x27; identities. The item describes a request to lawmakers, not an enacted rule, and gives no detail on how any of the five points would be scoped, enforced, or exempted.

telegram · zaihuapd · Dec 8, 14:50

**「Background」** Microsoft President Brad Smith presented the plan as a “bolder approach” to AI safety, calling for stronger international cooperation alongside US federal legislation. Its central distinction is between general AI products and specific “dangerous capabilities”—such as encryption-breaking or unsupervised self-improvement—that would be barred from release.

**「Impact」** If adopted, the plan would make government oversight and user identity verification preconditions for releasing the most advanced frontier models in the US, changing release decisions for developers of those systems. The encryption provision would also restrict publication of AI capable of breaking cryptographic systems, though the source does not say how such a ban would be scoped or whether security research would be exempt.

<details><summary>References</summary>
<ul>
<li><a href="https://www.aljazeera.com/economy/2026/12/9/ai-is-slipping-beyond-our-control-top-microsoft-executive-warns">AI is ‘slipping beyond our control’, top Microsoft executive... | Al Jazeera</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-08/microsoft-seeks-legal-limits-on-most-dangerous-ai-capabilities">Microsoft Seeks Limits on ‘Most Dangerous ’ AI Capabilities</a></li>

</ul>
</details>

**Tags**: `#AI regulation`, `#Microsoft`, `#AI safety`, `#encryption`, `#frontier models`

---

<a id="item-tech-news-9"></a>
### [ChatGPT&\#x27;s dotmail gives dot an independent email address](https://x.com/ChatGPT/status/2130424188087533570) ⭐️ 7.0/10

ChatGPT has launched dotmail, which gives its dot agent its own email address. Pro and Business users can send dot tasks, forward messages, or CC it into email threads, and dot can reply from that address; Enterprise users have access in preview. The announcement was brief and did not detail how the address is configured or what safeguards apply.

telegram · zaihuapd · Dec 9, 01:53

**「What a dot is」** ChatGPT&\#x27;s “dot” is a personal AI assistant that users configure inside the ChatGPT app; interacting with it had been tied to that interface. Dotmail assigns each dot its own @dotmail.com address so it can be reached through ordinary email, with OpenAI&\#x27;s help documentation describing setup from chat or the dot&\#x27;s profile.

**「Impact」** For Pro and Business users, the practical change is that a dot can be CC&\#x27;d into an existing email thread and reply there from its own address, rather than only working inside a ChatGPT conversation.

<details><summary>References</summary>
<ul>
<li><a href="https://help.openai.com/en/articles/20001732-set-up-and-use-your-dots-email">Set up and use your dot ’s email | OpenAI Help Center</a></li>
<li><a href="https://www.iphones.ru/iNotes/openai-zapustila-elektronnuyu-pochtu-dotmail-dlya-ii-agentov-chatgpt">OpenAI запустила электронную почту Dotmail для ИИ-агентов...</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#ChatGPT`, `#email integration`, `#workflow automation`, `#product launch`

---

<a id="item-tech-news-10"></a>
### [EU designates AWS and Azure as DMA gatekeepers with six-month deadline](https://www.cnbc.com/2026/12/08/amazon-microsoft-eu-tech-gatekeeper-rules.html) ⭐️ 7.0/10

The European Commission on December 8 designated Amazon Web Services and Microsoft Azure as gatekeepers under the Digital Markets Act, giving both companies six months to comply. The designation follows a preliminary finding in June that the two cloud platforms should be covered. Amazon called the decision factually and legally wrong and said it will appeal to the EU courts, while Microsoft argued regulators overlooked the growing strength of Google Cloud and Gemini. The Commission said AWS and Azure are Europe&\#x27;s largest cloud providers and that enterprises depend on them and face difficulty switching.

telegram · zaihuapd · Dec 9, 02:53

**「Background」** Under the EU&\#x27;s Digital Markets Act, the European Commission can designate large platforms as gatekeepers and set a deadline for them to comply with the law&\#x27;s obligations. The December 8 designation followed a June preliminary finding that AWS and Azure should be covered, according to the source.

**「Impact」** For enterprise customers and software vendors, the immediate consequence is uncertainty: Amazon plans to appeal, so any required changes to cloud migration barriers or software bundling could be contested while the six-month compliance clock runs.

**Tags**: `#EU DMA`, `#cloud computing`, `#AWS`, `#Microsoft Azure`, `#tech regulation`

---

## Financial News

<a id="item-finance-news-1"></a>
### [CSIS report: China outspent U.S. more than five-to-one on industrial policy](https://www.cnbc.com/2026/12/09/us-china-tech-industrial-policy.html) ⭐️ 7.0/10

China spent an estimated $5 trillion-plus on industrial policy from 2019 to 2024, more than five times the $989.6 billion the U.S. spent, according to a CSIS report cited by CNBC in an analysis arguing the Nvidia-China chip dispute obscures a broader technology contest.

rss · CNBC Finance · Dec 9, 02:19

**「Background」** The CSIS figures count subsidies and below-market credit, and the report lands as Washington tightens advanced-chip export controls while Beijing coordinates state funding, universities and companies around strategic technologies.

**「Impact」** German companies are already seeking technology partnerships with Chinese firms to access China’s university research ecosystem, the German Chamber of Commerce in China said, showing how the state-coordinated model is drawing foreign manufacturers into cross-border tie-ups.

**Tags**: `#industrial policy`, `#US-China tech competition`, `#semiconductors`, `#government subsidies`, `#research commercialization`

---