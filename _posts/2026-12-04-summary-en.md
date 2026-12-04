---
layout: default
title: "Horizon Summary: 2026-12-04 (EN)"
date: 2026-12-04
lang: en
---

> From 48 items, 16 important content pieces were selected

---

**Technology News**
1. [Analysis Weighs How Far Open-Weight Models Lag Closed Models](#item-tech-news-1) ⭐️ 8.0/10
2. [Qwen4-35B-A3B releases open multimodal weights under Apache 2.0](#item-tech-news-2) ⭐️ 8.0/10
3. [Chrome to stop trusting ECDSA P-256 CA keys in 2027](#item-tech-news-3) ⭐️ 8.0/10
4. [Tailscale v1.106 adds post-quantum key exchange](#item-tech-news-4) ⭐️ 8.0/10
5. [Cloudflare plans full post-quantum migration by 2027](#item-tech-news-5) ⭐️ 8.0/10
6. [MiniMax-M4: 2.74T-parameter multimodal MoE with 1M context](#item-tech-news-6) ⭐️ 7.0/10
7. [748B DeepSeek-v4.1-Flash served on a single RTX 4090 via RAM offloading](#item-tech-news-7) ⭐️ 7.0/10
8. [Engineer rebuilt physics engine solo with LLM agents, cutting pipeline from 89 to 15 steps](#item-tech-news-8) ⭐️ 7.0/10
9. [Proposal examines Ethereum hard fork to save funds in quantum emergency](#item-tech-news-9) ⭐️ 7.0/10
10. [Prelude 9B: fully open European LLM under Apache 2.0](#item-tech-news-10) ⭐️ 7.0/10
11. [SemiAnalysis Claims Trainium3 Beats GB300 on Performance per Dollar](#item-tech-news-11) ⭐️ 7.0/10

**Technology Blog**
1. [Qwen4-35B-A3B on vLLM: Day-0 Memory and Overhead Engineering](#item-tech-blog-1) ⭐️ 8.0/10
2. [AI Mathematics Is Reasoning, Not Brute-Force Search](#item-tech-blog-2) ⭐️ 7.0/10

**Financial News**
1. [Coinbase and Blockchain.com lend Trump Media $450 million for debt repayment](#item-finance-news-1) ⭐️ 8.0/10
2. [CFTC Proposes Rules on Prediction-Market Incentives and Marketing](#item-finance-news-2) ⭐️ 7.0/10
3. [Trump signs law easing permits for power infrastructure](#item-finance-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Analysis Weighs How Far Open-Weight Models Lag Closed Models](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 8.0/10

An analysis on Sebastian Raschka&\#x27;s site examines how far open-weight AI models trail closed models, framing the gap through benchmark comparisons and estimated lag times. It is an interpretive technical write-up rather than a model release or an independently measured result, and the supplied material does not provide its specific scores, model set, or methodology. The accompanying Hacker News thread drew 546 comments, much of it contesting whether benchmark-centric &quot;race&quot; comparisons capture practical model usefulness.

hackernews · ModelForge · Dec 3, 16:22 · [Discussion](https://news.ycombinator.com/item?id=50748168)

**「How the lag is measured」** Raschka&\#x27;s analysis quantifies the gap by tracking scores on the Artificial Analysis Progress Index v1 from May 2024 through December 2026 and identifying the first date a proprietary model matched or exceeded an open-weight model&\#x27;s score on its release date, yielding a lag measured in days. In the chart published December 3, 2026, the leading open-weight model, Kimi K3.1 Pro, scored 337 — a level Claude Fable 5.1 had reached 93 days earlier — while the then-current closed leader, Claude Fable 5.2, scored 368. Coverage of the post characterizes flagship open-weight launches as arriving roughly two to six months behind the proprietary frontier, with China-made open-weight models catching up faster than US-made ones.

**「Community Discussion」** Commenters disputed the benchmark framing: one argued benchmarks are largely useless because models optimize for them, while another said older models are adequate for many tasks with the right guardrails. Others emphasized open models&\#x27; closeness despite asymmetric resources and information, disputed the lag estimate by putting it at 6–7 months, and described low-cost use of open models for most work.

<details><summary>References</summary>
<ul>
<li><a href="https://sebastianraschka.com/blog/">Blog and Notes - Sebastian Raschka, PhD How Far Behind Are Open-Weight Models? - daily.dev Chinese open-weight models now about six months behind the ... How Far Behind Are Open-Weight Models? A 2024-2026 Analysis Open-Weight AI Models Trail Proprietary Frontier by Two to ... Open-Weight Models Are 93 Days Behind. What Can They Do?</a></li>

</ul>
</details>

**Tags**: `#open-weight models`, `#LLM benchmarks`, `#AI model gap`, `#model evaluation`, `#open source AI`

---

<a id="item-tech-news-2"></a>
### [Qwen4-35B-A3B releases open multimodal weights under Apache 2.0](https://huggingface.co/Qwen/Qwen4-35B-A3B) ⭐️ 8.0/10

Qwen4-35B-A3B is now available as open weights on Hugging Face and ModelScope under Apache 2.0, allowing free download, deployment, and commercial use. The model is natively multimodal, uses a mixture-of-experts architecture with 3 billion active parameters per inference, and supports a 1 million-token context; the Qwen team says quantized versions can run on a single GPU.

hackernews · Philpax · Dec 4, 02:12 · [Discussion](https://news.ycombinator.com/item?id=50755448)

**「Background」** Mixture-of-experts \(MoE\) models contain many parameters but route each token through only a subset, so the “A3B” suffix in Qwen4-35B-A3B refers to roughly 3 billion active parameters per token rather than the full model size. That design is central to Qwen’s claim that a quantized version can run on a single GPU: the overall model is large, but the compute used at inference is much smaller.

**「What it means for local deployments」** Because the weights are Apache 2.0 and third-party GGUF quantizations are already published, developers can run Qwen4-35B-A3B on a single GPU, making it a practical local option rather than a hosted-only model. Artificial Analysis scores it 25 on its Intelligence Index v5.0.2, five points above similarly sized models such as Inkling 2 Mini \(26B A5.4B\), Nanbeige4.3-33B and Qwen3.8 27B, so teams should benchmark it as a stronger small-model baseline while checking quantization-specific accuracy trade-offs \(a commenter reports NVFP4 loss &quot;within measuring error&quot;\) before committing.

**「Community discussion」** Commenters reported local inference results: one described image-to-HTML tests as impressive for a local model, while another measured 438 tokens/s with NVFP4 and 1M context on an RTX 6000 MaxQ 96GB but said prompt adherence for complex tasks trails Qwen-3.8-Flash-Next. Another commenter cited an Artificial Analysis Intelligence Index v5.0.2 score of 25, below Mistral Large 4 at 26 and Qwen3.8-Flash-Next at 28.

<details><summary>References</summary>
<ul>
<li><a href="https://www.youtube.com/watch?v=iDBfQ2ifKRg">Qwen 4 - 35 B - A 3 B Open-Weight Breakdown: 3 B Active, 1M Context ...</a></li>
<li><a href="https://x.com/ArtificialAnlys/status/2128682939198374000">Artificial Analysis on X: &quot;Qwen4 35B A3B is the most ...</a></li>

</ul>
</details>

**Tags**: `#LLM`, `#Qwen`, `#local inference`, `#model release`, `#benchmarks`

---

<a id="item-tech-news-3"></a>
### [Chrome to stop trusting ECDSA P-256 CA keys in 2027](https://blog.google/security/keeping-https-connections-safe-in-chrome/) ⭐️ 8.0/10

Chrome&\#x27;s security team said on Dec. 3 that Chrome will stop trusting certificate-authority keys using ECDSA P-256 \(secp256r1\) as of March 15, 2027, so sites whose certificate chains depend on such a CA key must obtain a chain that does not rely on one or face a full-screen warning. The change is an announced plan, not current browser behavior. On the same day, Mozilla said Firefox will adjust its key-share configuration to prefer P-384 over P-256 when a hybrid post-quantum option is unavailable, citing NSA advice to migrate to post-quantum cryptography.

hackernews · arwt · Dec 4, 05:16 · [Discussion](https://news.ycombinator.com/item?id=50756729)

**「Background」** Chrome’s distrust is triggered by the CA key in a certificate chain, not by the leaf certificate a site presents, so any chain anchored to an ECDSA P-256 CA key would be affected even if the site uses another key type. ECDSA P-256 \(secp256r1\) is one of the most common CA key types on the web, and Google describes the 2027 cutoff as accelerating its longer-running post-quantum cryptography work.

**「Impact」** CA operators using P-256 keys will need to rotate to another trusted key type, and site operators should audit their certificate chains and reissue through an unaffected CA before March 15, 2027; otherwise Chrome users will see a full-screen warning instead of the site.

**「Community discussion」** Commenters speculated that the move reflects a weakening of ECDSA P-256, citing a Bruce Schneier note that he had heard from a reliable source that &quot;ECC P-256 was broken&quot;; the item does not provide technical confirmation. Another commenter asked why browsers are converging on the X25519MLKEM768 hybrid rather than a P-384-based hybrid such as SecP384r1MLKEM1024, asking whether practical limits such as packet MTU size explain the choice.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/security/keeping-https-connections-safe-in-chrome/">Keeping HTTPS Connections Safe in Chrome - The Keyword</a></li>
<li><a href="https://thehackernews.com/2026/12/google-chrome-to-distrust-p-256-ca-keys.html">Google Chrome to Distrust P-256 CA Keys in March 2027 Amid ...</a></li>

</ul>
</details>

**Tags**: `#Chrome`, `#HTTPS/TLS`, `#post-quantum cryptography`, `#certificate authorities`, `#web security`

---

<a id="item-tech-news-4"></a>
### [Tailscale v1.106 adds post-quantum key exchange](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 8.0/10

Tailscale v1.106 adds post-quantum key exchange to its WireGuard-based VPN, according to the company&\#x27;s announcement. The feature is intended to protect key exchange against harvest-now-decrypt-later attacks, in which encrypted traffic is recorded now for later decryption.

hackernews · tatersolid · Dec 3, 18:29 · [Discussion](https://news.ycombinator.com/item?id=50750276)

**「Background」** The harvest-now-decrypt-later threat model assumes an adversary records encrypted traffic today and waits for a future quantum computer capable of recovering the keys. Post-quantum key exchange is intended to make those recorded sessions useless to such an adversary.

**「Community discussion」** Commenters focused on the change&\#x27;s scope. tptacek characterized it as a quantum-resistant ephemeral key exchange rather than quantum resistance across all WireGuard Noise handshake properties, and gz5 said it can protect traffic inside the Tailscale tunnel against harvest-now-decrypt-later while leaving data at rest and segments outside the tunnel to separate controls.

<details><summary>References</summary>
<ul>
<li><a href="https://tailscale.com/blog/pqc-key-exchange">Post - quantum key exchange in Tailscale v 1 . 106</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#Tailscale`, `#WireGuard`, `#VPN`, `#key exchange`

---

<a id="item-tech-news-5"></a>
### [Cloudflare plans full post-quantum migration by 2027](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare announced a plan to become fully post-quantum by 2027, setting a target for the cryptography used across its Internet services. It is a stated migration commitment, not a demonstrated capability; the available summary does not specify algorithms, rollout stages, or compatibility requirements. The announcement prompted debate over migration timelines and trust in cryptographic standardization.

hackernews · jupenur · Dec 3, 12:26 · [Discussion](https://news.ycombinator.com/item?id=50744609)

**「Background」** Cloudflare had spent almost a decade pushing post-quantum cryptography and had publicly targeted 2029 for full migration. In September 2026 it announced a public certificate authority for the post-quantum web, offering automated certificates; the accelerated 2027 deadline builds on that earlier work.

**「Impact」** For Cloudflare customers, the 2027 target creates a planning deadline: they will need to confirm that their own configurations and clients can interoperate with whatever post-quantum algorithms Cloudflare deploys, and the announcement does not yet spell out those compatibility requirements.

**「Community Discussion」** Commenters welcomed the effort but challenged the framing: one asked why post-quantum systems would resist AI cryptanalysis when they were designed against quantum algorithms such as Shor&\#x27;s, and another warned that Cloudflare&\#x27;s move should not make non-Cloudflare users complacent about decentralization and independent security. A linked critique also urged skepticism about cryptographic standardization.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post-quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://www.cloudflare.com/press/press-releases/2026/cloudflare-announces-public-certificate-authority-for-the-post-quantum-web/">Cloudflare Announces Public Certificate Authority for the ...</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#Cloudflare`, `#internet security`, `#cryptography`, `#quantum computing`

---

<a id="item-tech-news-6"></a>
### [MiniMax-M4: 2.74T-parameter multimodal MoE with 1M context](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 7.0/10

MiniMax published a technical report for MiniMax-M4, a natively multimodal mixture-of-experts model with 2.74 trillion total parameters, 66 billion activated per token, and a 1 million-token context window. The model weights have not yet been released. MiniMax claims M4 leads open models on long-horizon coding and agent tasks and that, on Huawei&\#x27;s Ascend 950DT, it reaches 1,589 tokens per second in single-chip decoding and 100 tokens per second per user, higher than a smaller open model running on GB300. Those benchmark rankings and serving figures are vendor claims; the supplied source provides no independent measurements.

hackernews · cmrdporcupine · Dec 3, 15:52 · [Discussion](https://news.ycombinator.com/item?id=50747624)

**「Background」** MiniMax-M4 is a mixture-of-experts model, meaning each token is routed through only a subset of the model&\#x27;s parameters rather than the full network. That architecture allows a very large total parameter count while limiting the compute used per token, which is directly relevant to the release&\#x27;s serving-efficiency claims.

**「Deployment caveat」** Developers who want to evaluate or self-host M4 are blocked until MiniMax releases the weights, which the technical report does not yet include. Because the 1,589 tps per-chip and 100 tps per-user figures are vendor measurements against smaller open models on GB300, teams should require independent reproduction before committing Ascend 950DT capacity or treating the Huawei efficiency advantage as established.

**「Community discussion」** Commenters focused on the Huawei serving comparison: one called the per-chip decoding chart remarkable, while another quoted MiniMax&\#x27;s claim that M4 on a 950DT delivers 3x the throughput of Kimi K3.1 on GB300 despite having 50% of the HBM capacity and 13% of the compute. A user with hands-on experience cautioned that M2 and M3 were heavily overfit to benchmarks and did not hold up in real-world use, so M4 should be evaluated with care.

<details><summary>References</summary>
<ul>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M4: The Intelligence Frontier Under Compute Constraints...</a></li>

</ul>
</details>

**Tags**: `#open-weight models`, `#multimodal AI`, `#mixture-of-experts`, `#AI hardware efficiency`, `#Huawei chips`

---

<a id="item-tech-news-7"></a>
### [748B DeepSeek-v4.1-Flash served on a single RTX 4090 via RAM offloading](https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090) ⭐️ 7.0/10

Axel Labs published a research post describing an unmodified 748B-parameter DeepSeek-v4.1-Flash model running on a single consumer RTX 4090 by offloading the bulk of the weights to system RAM, a result discussed on Hacker News. The claim comes from the authors&\#x27; own write-up; the supplied material contains no independent benchmark, tokens-per-second figure, latency measurement, or stated RAM capacity, so the throughput actually achieved by the offload is unestablished. The approach is aimed at practitioners who already have large-memory CPU servers, since the GPU holds only a small fraction of a 748B model.

hackernews · bobbitybobob · Dec 3, 20:30 · [Discussion](https://news.ycombinator.com/item?id=50751970)

**「Background」** DeepSeek-V4.1-Flash has 748 billion parameters and an official release size of about 510 GB, far beyond the 24 GB of VRAM on an RTX 4090 \[tool-2-1\]. The approach depends on mixture-of-experts routing, which activates only part of the network for each token, and on memory offloading that keeps most weights in host RAM rather than GPU memory \[tool-2-2\].

**「What it changes for practitioners」** For anyone reproducing this, the binding constraint moves from GPU VRAM to system RAM capacity and memory bandwidth, so the realistic question is whether an existing high-memory server can be reused rather than whether one 4090 is enough. Because the supplied material reports no decode speed, teams should measure tokens per second and prefill latency on their own workload before treating RAM offloading as a substitute for multi-GPU serving.

**「Commenter pushback and alternatives」** Commenters framed the result as a memory-capacity trick rather than a cheap serving path: bz\_bz\_bz summarized it as &quot;on one RTX 4090 and ~$20k worth of RAM,&quot; and proxysna argued that serious NVMe-offloading optimization would be the more practical target, linking a deepseek-v4.1-flash repository and claiming roughly 300 tok/s on a more conventional multi-GPU setup for medium-sized teams. Others shared their own numbers — PcChip reported only about 40 tok/s decode on a 32-core Epyc with 512 GB DDR4 and four GPUs using a quantized build, while edg5000 described running a smaller Qwen4 28B MoE at 30 tok/s with a two-minute prefill on a 6 GB RTX 2060 with 64 GB of DDR4.

<details><summary>References</summary>
<ul>
<li><a href="https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090">Unmodified 748B DeepSeek-V4.1-Flash on one RTX 4090</a></li>
<li><a href="https://explore.n1n.ai/blog/running-deepseek-v4-flash-on-rtx-4090-2026-12-04">Running 748B DeepSeek-v4.1-Flash on a Single RTX 4090</a></li>

</ul>
</details>

**Tags**: `#LLM inference`, `#memory offloading`, `#consumer GPU`, `#DeepSeek`, `#systems optimization`

---

<a id="item-tech-news-8"></a>
### [Engineer rebuilt physics engine solo with LLM agents, cutting pipeline from 89 to 15 steps](https://drawsolve.com/blog/building-with-ai) ⭐️ 7.0/10

A mechanical/product-design engineer with 23 years in hardware — and, by his account, no prior real software build — describes leaving Big Tech in April to build a first-principles engineering physics engine solo. In his architecture, LLM coding agents formulate symbolic residual equations R\(x\) = 0 while an independent deterministic solver handles the math and goal-seeking. Across 1,000+ agent sessions he reports a ~300k-line codebase with a test suite roughly 75% the size of the product, and he says newer frontier models released during the project made most of his five-month, 89-step stateless pipeline obsolete by week two, allowing a rebuild down to 15 steps with about 100k lines deleted and better coverage of new domains. The figures are the author&\#x27;s own account of a single project and are not independently verified.

hackernews · James\_Stryker\_D · Dec 4, 00:55 · [Discussion](https://news.ycombinator.com/item?id=50754860)

**「Background」** The project separates equation generation from calculation: LLM coding agents propose symbolic residual equations, while a separate deterministic solver performs the numerical math and goal-seeking. The author is a mechanical and product-design engineer with 23 years in hardware who describes this as a first real software build after leaving Big Tech in April.

**「Impact」** The practical takeaway for teams running agentic pipelines is that scaffolding built to work around a specific model&\#x27;s limits can become dead weight within weeks of a model upgrade, which argues for keeping the durable assets — extensive tests and accumulated context — rather than investing heavily in fixed multi-step orchestration. The author points to the roughly product-sized test suite as what let him delete ~100k lines and refactor without losing correctness across 1,000+ sessions.

**「Community discussion」** Several practitioners agreed with the post&\#x27;s claim that agentic development shifts the burden from routine work to a near-continuous stream of hard trade-offs: fathermarz described an &quot;absolute onslaught of tough calls,&quot; and kstenerud, a year into similar work, said it is far more mentally demanding but also more rewarding. hologramofham pushed back on the author&\#x27;s framing of early scaffolding as wasted, arguing the original pipeline was likely the context that let the newer agents succeed.

**Tags**: `#agentic coding`, `#LLM pipelines`, `#software architecture`, `#AI-assisted development`, `#engineering physics engine`

---

<a id="item-tech-news-9"></a>
### [Proposal examines Ethereum hard fork to save funds in quantum emergency](https://ethresear.ch/t/how-to-hard-fork-to-save-most-users-funds-in-a-quantum-emergency/18901) ⭐️ 7.0/10

An ethresear.ch proposal examines how Ethereum could hard-fork during a quantum-computing emergency, including reverting blocks from the point where large-scale theft becomes evident, to try to save most user funds. The scenario is hypothetical, and the supplied material describes no implementation or activation plan. Hacker News discussion focused on retroactively cancelling transactions once funds have moved elsewhere and on the many cryptocurrencies that depend on Ethereum and would also be affected.

hackernews · olaird25 · Dec 3, 20:15 · [Discussion](https://news.ycombinator.com/item?id=50751763)

**「Background」** Ethereum accounts authorize transactions with ECDSA signatures, and sending a transaction reveals the account&\#x27;s full public key on chain, so a cryptographically relevant quantum computer could in principle derive the private keys of any address that has already spent — the exposure the proposal is built around. The post is a design exercise rather than a shipped change: coverage of the Ethereum Research forum thread attributes it to Vitalik Buterin and dates it to March 10, 2024.

**「Impact」** The practical takeaway for Ethereum users and developers is that an emergency hard fork is a damage-limitation measure, not a full fix: the proposal itself aims to save “most” funds, while Ethereum’s roadmap still treats post-quantum signature migration as separate security work. Teams building on Ethereum should therefore avoid assuming a fork would preserve every balance or dependent cross-chain asset.

**「Community discussion」** Animats argued that a retroactive transaction cancellation would be harder now than Ethereum&\#x27;s early DAO reversal because the funds could be beyond the fork&\#x27;s reach and dependent cryptocurrencies would also be reverted. AnotherGoodName asked whether public-key exposure during transactions means a quantum break would immediately compromise wallets, while other commenters questioned why crypto would be more exposed than banking.

<details><summary>References</summary>
<ul>
<li><a href="https://www.coinlive.com/news/the-quantum-crisis-of-lattice-cryptography-an-article-explains-the">The quantum crisis of lattice cryptography? An article explains the...</a></li>
<li><a href="https://www.binance.com/en/square/post/5203754807362">Vitalik’s new article: If a quantum attack comes tomorrow, how will...</a></li>
<li><a href="https://ethereum.org/roadmap/security/quantum-resistance/">Post-quantum cryptography on Ethereum | ethereum.org</a></li>

</ul>
</details>

**Tags**: `#ethereum`, `#quantum-computing`, `#blockchain-security`, `#hard-fork`, `#cryptography`

---

<a id="item-tech-news-10"></a>
### [Prelude 9B: fully open European LLM under Apache 2.0](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 7.0/10

The Prelude 9B release provides a European large language model with base, pre-anneal, and post-anneal checkpoints, intermediate checkpoints, training data, training code and configuration, W&amp;B logs, and evaluation results under Apache 2.0. An instruct checkpoint is still pending. A 32B model is planned, with a public training-progress tracker.

hackernews · magru · Dec 3, 17:32 · [Discussion](https://news.ycombinator.com/item?id=50749376)

**「Context」** Prelude 9B is OpenEuroLLM&\#x27;s experimental 9B multilingual dense base model. Its model card says the base was trained on 10T tokens, split 80% English, code, and math with 20% multilingual data, and it was published with intermediate checkpoints and training resources under Apache 2.0.

**「Impact」** Developers and researchers can inspect the training data and configuration, reproduce or audit the run from the released logs, and fine-tune the available checkpoints; teams wanting an instruction-tuned assistant model must wait for the pending instruct release or do that tuning themselves.

**「Community discussion」** Commenters welcomed the Apache 2.0 licensing and public observability into training, while one questioned whether such initiatives have limited impact or are driven mainly by access to European funding. Another framed the release as a signal that Europe is trying to catch up, rather than as a proven result.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/openeurollm/prelude">openeurollm / prelude · Hugging Face</a></li>
<li><a href="https://openeurollm.eu/prelude">Prelude 9 B | OpenEuroLLM</a></li>

</ul>
</details>

**Tags**: `#open-source LLM`, `#model release`, `#reproducibility`, `#European AI`, `#Apache 2.0`

---

<a id="item-tech-news-11"></a>
### [SemiAnalysis Claims Trainium3 Beats GB300 on Performance per Dollar](https://newsletter.semianalysis.com/p/the-everything-store-now-sells-annapurna) ⭐️ 7.0/10

SemiAnalysis argues that Amazon’s Annapurna-designed Trainium3 now delivers better performance per dollar than Nvidia’s GB300, citing its own micro-benchmarks and the chip’s listing on InferenceX; the claim is the newsletter’s analysis, not independently verified data in the supplied excerpt. The report also describes Amazon’s re:Invent 2026 additions, including Trainium3SR, an SRAM-based low-latency decode chip for fast inference, and Amazon Ergo, a 1.1-trillion-parameter open-weights Mixture-of-Experts model with 55 billion active parameters. Amazon is meanwhile preparing to sell Trainium3 externally, with CEO Andy Jassy saying on the Q3 2026 earnings call that merchant sales will begin next year.

rss · Semianalysis · Dec 4, 04:01

**「Background」** Annapurna is Amazon&\#x27;s internal silicon group, and in December 2025 Amazon placed it under a separate organization led by Peter DeSantis that reports directly to CEO Andy Jassy instead of AWS CEO Matt Garman, giving it a distinct P&amp;L outside AWS. On Amazon&\#x27;s Q3 2026 earnings call, Jassy said Amazon would sell Trainium3 externally starting next year, which is the merchant-silicon effort against which SemiAnalysis is measuring the chip.

**「Bottom line」** AWS customers and prospective external buyers now have a concrete Trainium3 comparison point against Nvidia: SemiAnalysis reports 2.28x the performance per dollar of GB300 NVL72 on its end-to-end AgentX agentic-inference benchmark. Because external merchant sales are only planned for next year and the figure is an outlet benchmark rather than an independent procurement test, buyers should use it to validate software compatibility and total cost before shifting workloads.

<details><summary>References</summary>
<ul>
<li><a href="https://newsletter.semianalysis.com/p/trainium3-inferencex">AWS Challenger: Trainium3 Inference and Microarchitecture ...</a></li>
<li><a href="https://finance.yahoo.com/technology/ai/articles/amazon-trainium3-beats-nvidia-gb300-123141959.html?fr=sycsrp_catchall">Amazon’s Trainium3 Beats Nvidia’s GB300 by 2.28x on ...</a></li>
<li><a href="https://explainx.ai/blog/amazon-trainium3-ultraserver-agentx-performance-per-dollar-claimed-vs-verified-november-2026">Trainium3 UltraServer AgentX: 2.28x Perf Per Dollar Claim</a></li>

</ul>
</details>

**Tags**: `#custom silicon`, `#AI accelerators`, `#AWS Trainium`, `#semiconductors`, `#hardware benchmarking`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Qwen4-35B-A3B on vLLM: Day-0 Memory and Overhead Engineering](https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b) ⭐️ 8.0/10

rss · vLLM Blog · Dec 4, 00:00

**「Background」** Qwen4-35B-A3B is a multimodal MoE with 35B total and 3B active parameters, a 20B N-gram embedding table, a 2B MTP module, and a native 1M-token context. According to the vLLM team, serving it on day 0 across NVIDIA, AMD, and T-Head hardware required tackling two constraints: fitting a very long context into GPU memory, and preventing per-step overhead from dominating a model with only 3B active parameters.

**「Solution」** The memory strategy follows the architecture: 40 layers form 10 blocks of three Gated DeltaNet layers and one Qwen Sparse Attention layer. Only the 10 QSA layers keep a KV cache, which vLLM stores in NVFP4, while the 30 DeltaNet layers retain a fixed-size state. That brings a 1M-token context to 8 GiB, versus 80 GiB if all 40 layers used BF16 full attention. vLLM also keeps the FP8 checkpoint’s 20.5 GB N-gram table in pinned host memory and gathers the few rows each token needs over a side stream, overlapping the transfer with the preceding layer.

Because a decode step is short—about 4 ms to verify four positions and draft three tokens on one B300—the team attacked overhead directly. Later MTP draft steps now update indexer metadata in place on the GPU and replay as one CUDA graph; the top-k/top-p sampling kernel splits each token’s vocabulary across programs so a four-position verify step can use more than four of the B300’s 148 SMs; and programmatic dependent launch overlaps dependent kernels in the gated-residual and Gated DeltaNet chains. On one B300 with the FP8 checkpoint, vLLM reports 514 output tokens/s for a single request, with 1.91 ms P50 TPOT and 46 ms P50 TTFT; at four concurrent requests, throughput is 336 tokens/s per request, with 2.81 ms TPOT and 62 ms TTFT.

For RL, the team reports zero-mismatch rollout on GB200: with batch invariance enabled, vLLM and Megatron-LM/mLite produced bitwise-identical logprobs—0 mismatches out of 682,536 across 10 DAPO steps—while retaining NVFP4 KV cache, FP8 indexer, MTP-3, prefix caching, and CUDA graphs. The cost is throughput: 92.7% of standard rollout throughput at concurrency 32 and 89.2% at concurrency 64.

**「Takeaway」** The vLLM team’s account argues that day-0 support for a small-active-parameter, long-context MoE depends as much on architecture-aware memory placement and shaving launch, sampling, and CPU gaps as on the model math itself. It also shows that bitwise-identical RL is achievable with production serving features enabled, though batch invariance carries a measurable throughput tax.

**Tags**: `#vLLM`, `#Qwen4`, `#LLM inference`, `#MoE`, `#batch invariance`

---

<a id="item-tech-blog-2"></a>
### [AI Mathematics Is Reasoning, Not Brute-Force Search](https://seangoedecke.com/ai-mathematics-does-not-rely-on-brute-force/) ⭐️ 7.0/10

rss · Sean Goedecke · Dec 4, 00:00

**「Background」** A common explanation for recent AI mathematics results is that models generate millions of candidate proofs and rely on Lean, a proof assistant that mechanically checks formal proofs, to filter out lucky guesses. Sean Goedecke argues that this picture is wrong.

**「Solution」** The author&\#x27;s central claim is that headline AI proofs are found through natural-language reasoning and only later formalized in Lean, so Lean verifies rather than drives discovery. He concedes that evidence is limited because lab work is closed, but cites OpenAI&\#x27;s August proofs drop, where proofs were found, written into manuscripts, and then formalized; OpenAI&\#x27;s October drop, which dates the ETH disproof in natural language to October 16 and its formalization to October 17; Kevin Buzzard&\#x27;s reports that OpenAI&\#x27;s May Unit Distance disproof was formalized separately a week later and that Akhil Mathew used Sol for a counterexample before Fable produced the Lean proof; and Anthropic&\#x27;s Riemann Hypothesis lower-bound work and subagent transcript, which show natural-language reasoning but no Lean. Brute-force formal search does exist—DeepMind&\#x27;s AlphaProof and Harmonic&\#x27;s Aristotle—but the author says it is not dominant or behind the headline results. He allows that LLMs may try many human-like lines of reasoning and have not yet produced brand-new mathematical ideas, but argues they combine existing ideas as mathematicians do, not as exhaustive proof enumerators. He suggests the brute-force story appeals because it protects the belief that AI cannot have creative insight.

**「Takeaway」** The author concludes that dismissing AI mathematics as brute-force luck misreads the available evidence: headline results show models reasoning in natural language and using Lean to verify, a process closer to human mathematical work than to exhaustive proof enumeration. That challenges the view that AI cannot have creative insight, even if the public evidence remains indirect and the systems have not yet generated fundamentally new mathematics.

**Tags**: `#AI mathematics`, `#Lean formalization`, `#LLM reasoning`, `#proof search`, `#AI research evidence`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Coinbase and Blockchain.com lend Trump Media $450 million for debt repayment](https://www.cnbc.com/2026/12/03/trump-media-coinbase-blockchain-crypto-loans.html) ⭐️ 8.0/10

Trump Media borrowed $450 million — $250 million from a Coinbase subsidiary and $200 million from a Blockchain.com affiliate — to help meet an $883.5 million debt repayment deadline on Nov. 30, according to a securities filing.

rss · CNBC Finance · Dec 3, 16:13

**「Background」** Both lenders were major 2026 midterm donors: Coinbase gave $57.8 million to candidates and Blockchain.com gave $5 million to Trump’s MAGA Inc. super PAC, according to FEC records. Coinbase’s loan came less than a month after the administration granted it final conditional approval for a national trust bank.

**「Impact」** Trump Media now faces regular interest payments it did not have before — Blockchain.com’s loan carries an 8.15% annual rate and Coinbase’s floats with the Fed’s benchmark — and some pledged bitcoin could be lost if it defaults.

**Tags**: `#Trump Media`, `#Coinbase`, `#Blockchain.com`, `#crypto regulation`, `#political donations`

---

<a id="item-finance-news-2"></a>
### [CFTC Proposes Rules on Prediction-Market Incentives and Marketing](https://www.cnbc.com/2026/12/03/cftc-prediction-markets-incentives-marketing.html) ⭐️ 7.0/10

The Commodity Futures Trading Commission on Thursday proposed rules that would require its review of prediction-market incentive programs before they launch and bar marketing containing material falsehoods, including claims that trading derivatives is appropriate for everyone. The proposal is open to public comment and is not yet final.

rss · CNBC Finance · Dec 3, 19:08

**「Background」** Such incentive and reward programs previously needed only self-certification by the exchanges offering them, and the CFTC said a rise in retail participation and promotional efforts that could mislead the public mean current rules likely aren&\#x27;t sufficient.

**「Impact」** Platforms such as Kalshi and Polymarket, which run large reward programs, would need CFTC sign-off before introducing new incentives and could be held responsible for third parties advertising on their behalf.

**Tags**: `#prediction markets`, `#CFTC`, `#financial regulation`, `#retail traders`, `#marketing incentives`

---

<a id="item-finance-news-3"></a>
### [Trump signs law easing permits for power infrastructure](https://www.whitehouse.gov/fact-sheets/2026/12/fact-sheet-president-trump-signs-bipartisan-american-affordability-and-jobs-act-into-law/) ⭐️ 7.0/10

President Trump signed the bipartisan American Affordability and Jobs Act, which shortens environmental review and permitting for power plants, transmission grids and pipelines and requires data-center operators to bear all transmission costs. Trump said the change would let the US catch up with China, while environmental groups called it the biggest rollback of environmental protection in 60 years.

telegram · zaihuapd · Dec 4, 01:20

**「Background」** The bill, known as BAAJA, passed the House 249-176 before signing and gives the Federal Energy Regulatory Commission 90 days to propose rules requiring eligible data centers to pay their share of electricity delivery costs.

<details><summary>References</summary>
<ul>
<li><a href="https://cointelegraph.com/news/trump-signs-law-making-data-centers-pay-their-own-grid-costs">Trump SigTrump Signs Law Making Data Centers Pay Grid Costs ns...</a></li>
<li><a href="https://www.nytimes.com/2026/12/01/climate/house-pass-baaja-permitting-energy.html">House Passes BAAJA Permitting Bill, Sending to Trump to Sign</a></li>

</ul>
</details>

**Tags**: `#US energy policy`, `#permitting reform`, `#power infrastructure`, `#data centers`, `#environmental regulation`

---