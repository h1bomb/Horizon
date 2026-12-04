---
layout: default
title: "Horizon Summary: 2026-12-04 (ZH)"
date: 2026-12-04
lang: zh
---

> 从 48 条内容中筛选出 16 条重要资讯。

---

**科技新闻**
1. [开放权重模型与闭源模型差距分析引发基准争论](#item-tech-news-1) ⭐️ 8.0/10
2. [千问开源 Qwen4-35B-A3B：3B 激活、百万上下文](#item-tech-news-2) ⭐️ 8.0/10
3. [Chrome 计划 2027 年停止信任 ECDSA P-256 CA 密钥](#item-tech-news-3) ⭐️ 8.0/10
4. [Tailscale v1.106 加入抗量子密钥交换](#item-tech-news-4) ⭐️ 8.0/10
5. [Cloudflare 计划 2027 年全面转向后量子加密](#item-tech-news-5) ⭐️ 8.0/10
6. [MiniMax-M4 技术报告：2.74 万亿参数、百万 token 上下文](#item-tech-news-6) ⭐️ 7.0/10
7. [748B DeepSeek-v4.1-Flash 通过内存卸载跑在单张 RTX 4090 上](#item-tech-news-7) ⭐️ 7.0/10
8. [硬件工程师用 LLM 代理独建物理引擎，管线缩至 15 步](#item-tech-news-8) ⭐️ 7.0/10
9. [以太坊量子紧急硬分叉方案讨论](#item-tech-news-9) ⭐️ 7.0/10
10. [Prelude 9B：Apache 2.0 全开放的欧洲模型](#item-tech-news-10) ⭐️ 7.0/10
11. [SemiAnalysis 称 Trainium3 性价比优于 Nvidia GB300](#item-tech-news-11) ⭐️ 7.0/10

**科技博客**
1. [vLLM 上的 Qwen4-35B-A3B：Day-0 支持与取舍](#item-tech-blog-1) ⭐️ 8.0/10
2. [AI 数学并非靠暴力枚举证明](#item-tech-blog-2) ⭐️ 7.0/10

**财经新闻**
1. [两家加密公司向特朗普媒体提供 4.5 亿美元贷款，助其偿还债务](#item-finance-news-1) ⭐️ 8.0/10
2. [CFTC 提议收紧预测市场激励与营销规则](#item-finance-news-2) ⭐️ 7.0/10
3. [特朗普签署法案放宽美国电力设施审批](#item-finance-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [开放权重模型与闭源模型差距分析引发基准争论](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 8.0/10

一篇技术分析讨论开放权重模型与闭源模型之间的性能差距，重点放在基准测试比较和“落后多少个月”的估计上。Hacker News 上的讨论进一步质疑单靠基准分数判断模型能力，评论者给出了从数月滞后到“旧模型已足够用”的不同经验。现有材料没有提供文章的具体评测方法、模型版本或可复现的数值结论，因此这些滞后估计应视为讨论中的观点，而非已核实的测量。

hackernews · ModelForge · 12月3日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=50748168)

**「衡量方式与概念前提」** 这项分析并非逐一配对比较两个模型，而是用统一刻度衡量时间差：Raschka 以 Artificial Analysis Progress Index v1 为基准，先记录每个开放权重模型发布当天的得分，再回溯专有模型中第一个达到或超过该分数的日期，两者相隔的天数即为“落后时间”。所谓开放权重模型，指权重可公开下载、允许自行部署与微调的模型，与只能通过 API 调用的专有模型相对。该分析覆盖 2024 年 5 月至 2026 年 12 月的模型发布时间线。

**「社区讨论」** 评论区的核心分歧在于能否用基准分数衡量差距：DCKing 和 shermantanktop 认为基准会诱发“刷分”，两年前的模型在合适护栏下已能满足不少任务；gpt5 则以图中最强中国模型接近 Fable 5 为由，估计差距约 6 至 7 个月，并称西方实验室自 9 月以来性能呈超指数提升。agnosticmantis 强调开放模型在信息与算力不对称下仍能紧跟，而 syntaxing 报告 DeepSeek Flash 1017 在缓存命中时每美元可处理约 1 亿 tokens，已六个月未为前沿模型付费。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://sebastianraschka.com/blog/">Blog and Notes - Sebastian Raschka, PhD How Far Behind Are Open-Weight Models? - daily.dev Chinese open-weight models now about six months behind the ... How Far Behind Are Open-Weight Models? A 2024-2026 Analysis Open-Weight AI Models Trail Proprietary Frontier by Two to ... Open-Weight Models Are 93 Days Behind. What Can They Do?</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#LLM benchmarks`, `#AI model gap`, `#model evaluation`, `#open source AI`

---

<a id="item-tech-news-2"></a>
### [千问开源 Qwen4-35B-A3B：3B 激活、百万上下文](https://huggingface.co/Qwen/Qwen4-35B-A3B) ⭐️ 8.0/10

12 月 4 日，千问团队在 Hugging Face 和魔搭社区开源 Qwen4-35B-A3B 的模型权重，采用 Apache 2.0 协议，允许免费下载、部署和商用。该模型为原生多模态混合专家架构，支持百万词元上下文，每次推理激活 30 亿参数；千问称量化版本可在单张显卡上运行。社区讨论中，有评论引用 Artificial Analysis 数据称其 Intelligence Index v5.0.2 得分为 25，低于 Mistral Large 4 的 26 和 Qwen3.8-Flash-Next 的 28，并提到 Unsloth 已提供 GGUF 量化权重。

hackernews · Philpax · 12月4日 02:12 · [社区讨论](https://news.ycombinator.com/item?id=50755448)

**「MoE 架构与参数口径」** 混合专家（MoE）模型每次推理只激活部分参数，因此“35B-A3B”通常指约 350 亿总参数、每次激活约 30 亿参数；Qwen4-35B-A3B 采用这一架构，并支持原生多模态与百万词元上下文。需要注意的是，Hugging Face 模型卡页面将同一模型标为 57B 参数的 Image-Text-to-Text 模型，与发布说明中的 35B 口径不一致，使用前应核对具体配置。

**「对自建部署者的实际影响」** 对打算自建推理的开发者来说，最直接的后果是：模型以 Apache 2.0 许可发布、量化版本可在单张显卡上运行，而 Artificial Analysis 的 Intelligence Index 给出约 25 分，比同尺寸档的 Inkling 2 Mini（26B A5.4B）、Nanbeige4.3-33B 和 Qwen3.8-27B（三者均为 20 分）高 5 分，因此本地部署足以承接一部分原本要交给更大模型的多模态与编码任务。需要注意，这个分数来自 Xhigh 推理配置，Artificial Analysis 记录该配置每任务耗时 14.3 分钟，若更看重交互速度，就得在推理档位或量化精度上做取舍；若改用托管 API，其每百万输出词元 0.36 美元的标价也低于 Mistral Large 4 的 2.10 美元。

**「社区讨论」** 有评论报告在 RTX-6000 MaxQ 96GB 上以 NVFP4 和 DFlash2 运行，1M 上下文下达到 438 t/s，并称 NVFP4 精度损失在测量误差内；也有评论认为其复杂任务提示遵循仍明显不如 Qwen3.8-Flash-Next。另有 Image-to-HTML 对比测试称，这是其见过的首个在该任务上表现较好的本地模型，但相关结果来自个人测试。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/Qwen/Qwen4-35B-A3B">Qwen/ Qwen 4 - 35 B - A 3 B · Hugging Face</a></li>
<li><a href="https://www.youtube.com/watch?v=iDBfQ2ifKRg">Qwen 4 - 35 B - A 3 B Open-Weight Breakdown: 3 B Active, 1M Context ...</a></li>
<li><a href="https://artificialanalysis.ai/models/creators/alibaba">Alibaba Models - Intelligence, Performance &amp; Price Comparison ...</a></li>
<li><a href="https://x.com/ArtificialAnlys/status/2128682939198374000">Artificial Analysis on X: &quot;Qwen4 35B A3B is the most ...</a></li>
<li><a href="https://www.siliconreport.com/benchmarks/compare/mistral-large-4-vs-qwen4-35b-a3b">Mistral Large 4 vs Qwen4 35B A3B: benchmarks and pricing ...</a></li>

</ul>
</details>

**标签**: `#LLM`, `#Qwen`, `#local inference`, `#model release`, `#benchmarks`

---

<a id="item-tech-news-3"></a>
### [Chrome 计划 2027 年停止信任 ECDSA P-256 CA 密钥](https://blog.google/security/keeping-https-connections-safe-in-chrome/) ⭐️ 8.0/10

Chrome 安全团队在 12 月 3 日宣布，计划自 2027 年 3 月 15 日起停止信任使用 ECDSA P-256 密钥的 CA；证书链依赖这类 CA 的网站必须更换证书或改用其他 CA，否则 Chrome 会显示全屏警告。这是一项未来生效的信任策略，目前尚未执行；公告措辞指向 CA 密钥，并未说明要禁用所有使用 P-256 的终端证书。同日 Mozilla 表示，因美国国安局建议尽快迁移后量子密码，Firefox 将在无法使用混合后量子方案时优先选择 P-384 而非 P-256。

hackernews · arwt · 12月4日 05:16 · [社区讨论](https://news.ycombinator.com/item?id=50756729)

**「背景」** ECDSA P-256（secp256r1）是当前网络上最常见的椭圆曲线密钥类型之一。此次变更的触发条件是证书链中 CA 的密钥使用 P-256，而非网站自身的叶子证书。Google 表示，Chrome 已推动后量子密码学在 Web 上的应用超过十年，现在正加快迁移节奏以应对更高的紧迫性。

**「影响」** 受影响的是证书链以 ECDSA P-256 CA 为根的站点及其运营组织：它们需在 2027 年 3 月 15 日前改用其他 CA，或由 CA 轮换到非 P-256 密钥，并验证 Chrome 的证书链信任结果，否则用户访问会被全屏警告拦截。

**「社区讨论」** 评论者把这项计划与 Bruce Schneier 关于“ECC P-256 已被攻破”的未证实说法联系起来，并推测 ECC 安全性正在下降；这些说法没有得到来源确认。另有读者追问该限制是否也适用于 secp256k1，以及浏览器为何选择 X25519MLKEM768，而不是 P-384/ML-KEM-1024 的混合方案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/security/keeping-https-connections-safe-in-chrome/">Keeping HTTPS Connections Safe in Chrome - The Keyword</a></li>
<li><a href="https://thehackernews.com/2026/12/google-chrome-to-distrust-p-256-ca-keys.html">Google Chrome to Distrust P-256 CA Keys in March 2027 Amid ...</a></li>

</ul>
</details>

**标签**: `#Chrome`, `#HTTPS/TLS`, `#post-quantum cryptography`, `#certificate authorities`, `#web security`

---

<a id="item-tech-news-4"></a>
### [Tailscale v1.106 加入抗量子密钥交换](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 8.0/10

Tailscale 发布 v1.106，加入后量子密钥交换，用于在 VPN 连接建立阶段抵御“先收集、后解密”的威胁。该版本面向使用 Tailscale 组网和隧道流量的用户，重点是把抗量子的临时密钥交换引入基于 WireGuard 的连接。社区讨论指出，这并不代表 WireGuard Noise 握手的全部安全属性都已抗量子：覆盖范围是临时密钥交换，理论上仍存在中间人攻击面，而中间人攻击不属于 HNDL 威胁。

hackernews · tatersolid · 12月3日 18:29 · [社区讨论](https://news.ycombinator.com/item?id=50750276)

**「背景」** Tailscale 建立在 WireGuard 之上，而 WireGuard 的 Noise 握手以经典密钥交换建立会话，本身并不提供抗量子安全。所谓“先收集、后解密”（HNDL）攻击，是先把当前加密流量保存下来，等量子计算机成熟后再尝试解密；这正是抗量子密钥交换需要提前部署的原因。

**「影响」** 对于通过 Tailscale 隧道承载尚未支持后量子算法的应用和基础设施，升级后可在这段隧道内获得针对 HNDL 的额外保护；但隧道两端之外的链路和静态数据仍需单独防护。

**「社区讨论」** 评论者 tptacek 认为，这一实现提供的是抗量子的临时密钥交换，而非让 WireGuard Noise 握手的全部安全属性都抗量子，并称中间人风险不在 HNDL 攻击范围内。gz5 则补充了实际用途：用 Tailscale 把未支持 PQC 的应用穿过未支持 PQC 的基础设施时，可在隧道内获得针对“先收集、后解密”的缓解，但隧道外和静态数据仍要另行处理。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tailscale.com/blog/pqc-key-exchange">Post - quantum key exchange in Tailscale v 1 . 106</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#Tailscale`, `#WireGuard`, `#VPN`, `#key exchange`

---

<a id="item-tech-news-5"></a>
### [Cloudflare 计划 2027 年全面转向后量子加密](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare 宣布计划在 2027 年全面实现后量子加密，也就是让其服务改用旨在抵御量子计算攻击的密码学。对使用 Cloudflare 的客户、网站和开发者来说，这是一项需要按 2027 年节点规划的迁移承诺，但目前仍是路线图，并非已经完成或经独立验证的部署。现有信息只足以确认目标年份，具体分阶段安排或算法清单尚不明确。

hackernews · jupenur · 12月3日 12:26 · [社区讨论](https://news.ycombinator.com/item?id=50744609)

**「背景」** 后量子密码学旨在应对量子计算对现行公钥密码体系的潜在威胁，Cloudflare 多年来一直参与推动行业迁移。Cloudflare 原先把全面后量子化的目标定在 2029 年，此次以 AI 加速的密码研究进展以及 NSA、CISA、ONCD 的联合声明为由，将期限提前到 2027 年，并把该计划称为 Project Quantum Leap。2026 年 9 月，Cloudflare 还宣布了面向后量子 Web 的公共证书颁发机构，为这次迁移提供了先行动作。

**「影响」** 依赖 Cloudflare 提供网络与安全服务的站点和开发者，将需要在此窗口内检查客户端、SDK 和内部工具链是否支持后量子密钥交换或签名，以免切换时出现兼容性故障。

**「社区讨论」** 评论中有人对后量子迁移叙事持保留态度：frostbyte64 建议阅读一份关于 NSA/IETF 可能推动弱化标准化的质疑，beala 和 edstarch 则追问，如果威胁来自 AI 密码分析而非量子算法，后量子算法为何是答案。neuwirth 提醒，不使用 Cloudflare 的项目也应自行推进安全迁移，不能把厂商承诺当作整体互联网已经安全。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post-quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://explainx.ai/blog/cloudflare-project-quantum-leap-fully-post-quantum-2027-december-2026">Cloudflare Project Quantum Leap: Fully Post-Quantum by 2027</a></li>
<li><a href="https://www.cloudflare.com/press/press-releases/2026/cloudflare-announces-public-certificate-authority-for-the-post-quantum-web/">Cloudflare Announces Public Certificate Authority for the ...</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#Cloudflare`, `#internet security`, `#cryptography`, `#quantum computing`

---

<a id="item-tech-news-6"></a>
### [MiniMax-M4 技术报告：2.74 万亿参数、百万 token 上下文](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 7.0/10

MiniMax 于 12 月 3 日发布 M4 技术报告，称这是一种原生多模态 MoE 模型：总参数 2.74 万亿、每 token 激活 660 亿、上下文窗口 100 万 token，但模型权重尚未公布。官方称其在长周期编程和智能体任务上处于开源模型前列，并在华为升腾 950DT 上实现单芯片解码吞吐 1589 tps、每用户 100 tps，称高于在 GB300 上运行的更小开源模型。上述性能均为厂商自述，且由于权重未发布，外部尚无法复现或独立验证。

hackernews · cmrdporcupine · 12月3日 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50747624)

**「背景：稀疏 MoE 与解码吞吐」** 混合专家（MoE）模型在每个 token 上只激活部分参数——M4 总参数 2.74 万亿，但每 token 仅激活 660 亿——因此解码阶段的吞吐更受显存容量与带宽约束，而非峰值算力。这正是理解官方对比的前提：按社区引述的博客原文，华为升腾 950DT 的 HBM 容量只有 GB300 的 50%、算力约为 13%，MiniMax 仍称其在每用户 100 tps 输出速度下取得 3 倍于 GB300 上运行 Kimi K3.1 的吞吐。需要说明的是，这些数字来自厂商自述，权重尚未公布，尚无独立复现。

**「对自建推理团队的直接影响」** 对打算自建推理服务的团队而言，最直接的约束是模型权重尚未公布，因此官方给出的升腾 950DT 单芯片 1589 tps 解码、每用户 100 tps，以及“在 100 TPS 输出下达到 GB300 上 Kimi K3.1 三倍吞吐”的对比，目前只是 MiniMax 自家博客中的说法，无法在自有硬件上复现。在权重发布前，应把这些数字当作待验证的选型参考，并针对实际业务负载做压测。

**「社区讨论」** 有评论认为，M4 在华为 950DT 上的单芯片解码对比 GB200/GB300 的结果“非常惊人”；另一名用户引用博客称，在每用户 100 TPS 下，950DT 上 M4 的吞吐是 GB300 上 Kimi K3.1 的 3 倍，尽管其 HBM 容量和算力更低。也有用户提醒，M2 和 M3 曾严重过拟合基准、实际使用表现不佳，建议对 M4 谨慎评估。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M4: The Intelligence Frontier Under Compute Constraints...</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#multimodal AI`, `#mixture-of-experts`, `#AI hardware efficiency`, `#Huawei chips`

---

<a id="item-tech-news-7"></a>
### [748B DeepSeek-v4.1-Flash 通过内存卸载跑在单张 RTX 4090 上](https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090) ⭐️ 7.0/10

Hacker News 上的一项演示称，未经修改的 748B DeepSeek-v4.1-Flash 可以通过大规模内存卸载，在单张 RTX 4090 上运行。该说法来自 Axel Labs 的研究帖；现有材料没有提供独立复现或完整性能数据，因此应把它视为展示性结果，不能当成已经验证的通用能力。讨论焦点不在 GPU 算力本身，而在于容纳模型所需的超大容量内存及其成本；有评论者估算相关内存成本约为 2 万美元。

hackernews · bobbitybobob · 12月3日 20:30 · [社区讨论](https://news.ycombinator.com/item?id=50751970)

**「背景：748B 模型为何能跑在单张 24 GB 显卡上」** DeepSeek-V4.1-Flash 是 748B 参数的混合专家（MoE）模型，官方发布权重共 510.3 GB，而单张 RTX 4090 只有 24 GB 显存，权重不可能全部驻留显存。Axel 的做法是把绝大部分权重留在主机内存中（实测常驻 468.1 GiB 主机 RAM），按需搬运到 GPU 参与计算，从而在不量化、不改动权重的前提下完成推理。这一思路即所谓 host memory offloading：用大容量内存换取&quot;能在消费级单卡上跑起来&quot;，代价则落在内存成本与带宽上。

**「影响」** 对推理和硬件实践者来说，这个演示说明评估这类方案时必须把主机内存容量和成本计入，不能只看单张消费级 GPU；如果内存预算不足，NVMe 卸载或更传统的多 GPU 配置仍是评论者提出的替代路径。

**「社区讨论」** 评论者一方面认可可行性，一方面强调“单卡”背后的代价：bz\_bz\_bz 称这是一张 RTX 4090 加约 2 万美元内存，proxysna 则希望看到更认真的 NVMe 卸载优化。edg5000 和 PcChip 分别报告了在旧 6GB 显卡加 64GB DDR4、以及两对 3090/4090 加 512GB 内存上的实际吞吐，显示社区更关注总拥有成本和可复现的每秒 token 数。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090">Unmodified 748B DeepSeek-V4.1-Flash on one RTX 4090</a></li>
<li><a href="https://explore.n1n.ai/blog/running-deepseek-v4-flash-on-rtx-4090-2026-12-04">Running 748B DeepSeek-v4.1-Flash on a Single RTX 4090</a></li>

</ul>
</details>

**标签**: `#LLM inference`, `#memory offloading`, `#consumer GPU`, `#DeepSeek`, `#systems optimization`

---

<a id="item-tech-news-8"></a>
### [硬件工程师用 LLM 代理独建物理引擎，管线缩至 15 步](https://drawsolve.com/blog/building-with-ai) ⭐️ 7.0/10

一位有 23 年硬件经验的机械/产品设计工程师自述，他 4 月离开大厂后，独自用 LLM 编码代理构建第一性原理工程物理引擎：LLM 负责把问题表述为符号残差方程 R\(x\)=0，独立的确定性求解器负责全部数学计算和目标求解。经过 1000 多次会话、约 30 万行代码和规模约为产品 75%的测试套件，他称第二周更新的前沿模型就让其耗时 5 个月搭建的 89 步无状态管线大部分过时。随后他把管线重构为 15 步、删除约 10 万行代码，并称引擎在新领域上反而更强。上述代码规模、删减幅度和效果均为作者个人项目自述，未经独立验证。

hackernews · James\_Stryker\_D · 12月4日 00:55 · [社区讨论](https://news.ycombinator.com/item?id=50754860)

**「背景」** 这篇帖子是作者的第一人称复盘，并非产品发布或第三方测评：他称自己有 23 年机械与产品设计经验，4 月离开大厂后第一次做完整软件项目，由 LLM 编码代理生成符号残差方程，再由独立的确定性求解器完成数学计算与目标搜索。理解这一分工很关键——文中 1,000+ 次会话、约 30 万行代码和 89→15 步重构都属于个人项目经验，尚无独立复现或基准数据验证。

**「影响」** 对构建 LLM 管线的开发者，具体后果是编排层可能随模型升级迅速贬值：作者的 89 步脚手架在两周内大部分被更少步骤的代理流程取代，因此更稳妥的做法是把可替换的代理编排与确定性求解器、测试套件分开，让模型换代时只重写前者而保留数学核心与回归测试。

**「社区讨论」** 多位评论者认同代理式开发把工作从例行任务变成持续的高强度取舍，有人称这种精神负荷很难长时间承受；同时一位评论者反驳“前期脚手架白做了”的叙事，认为它可能正是代理后续能工作的上下文基础。另有评论指出，许多简单的业务胶水开发岗位可能更直接受冲击。

**标签**: `#agentic coding`, `#LLM pipelines`, `#software architecture`, `#AI-assisted development`, `#engineering physics engine`

---

<a id="item-tech-news-9"></a>
### [以太坊量子紧急硬分叉方案讨论](https://ethresear.ch/t/how-to-hard-fork-to-save-most-users-funds-in-a-quantum-emergency/18901) ⭐️ 7.0/10

ethresear.ch 上的一份提案讨论以太坊在遭遇量子计算紧急情况时，如何通过硬分叉保住多数用户资金；该场景目前仍是假设，并非已经上线的能力。提案中的思路之一是在明确发生大规模盗取后回滚区块，而 Hacker News 讨论质疑追溯回滚在现实中是否可行，并指出依赖以太坊的其他加密资产也会被一并回滚、可能引发法律争议。评论还追问：交易后公钥会公开，一旦量子攻击能从公钥推导私钥，用户资金是否实际上已经暴露。上述内容均为讨论意见，不是已确认的实施结果。

hackernews · olaird25 · 12月3日 20:15 · [社区讨论](https://news.ycombinator.com/item?id=50751763)

**「背景」** 该提案由以太坊联合创始人 Vitalik Buterin 于 2024 年 3 月 10 日发布在以太坊研究论坛 ethresear.ch 上。其前提是以太坊账户依赖 ECDSA 签名：当用户发起交易时，公钥会以明文形式暴露在链上，因此一旦出现足够强的量子计算机，就可能由公钥推导出私钥并盗取资金。提案讨论的正是这种假设性紧急情况下，如何通过硬分叉尽量保住多数用户资产。

**「影响」** 即便实施硬分叉，提案目标也只是保住“大部分”用户资金；评论者指出，回滚会波及依赖以太坊的代币和链，且资金可能已转出链外，追回和法律争议风险很高。对用户和项目方来说，不能把紧急分叉视为全额赔付或跨链资产安全的保证，而以太坊官方抗量子工作目前仍处于准备阶段。

**「社区讨论」** 评论者 Animats 认为，类似 DAO 事件式的追溯取消如今难以奏效，因为相关资金可能已转移到该区块链触及不到的地方，而且依赖以太坊的其他代币也会被回滚并可能引发诉讼；AnotherGoodName 则追问，交易公开公钥后，量子攻击者是否能直接推导私钥。这些是评论者的质疑，不是提案已经解决的结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.coinlive.com/news/the-quantum-crisis-of-lattice-cryptography-an-article-explains-the">The quantum crisis of lattice cryptography? An article explains the...</a></li>
<li><a href="https://www.binance.com/en/square/post/5203754807362">Vitalik’s new article: If a quantum attack comes tomorrow, how will...</a></li>
<li><a href="https://ethereum.org/roadmap/security/quantum-resistance/">Post-quantum cryptography on Ethereum | ethereum.org</a></li>

</ul>
</details>

**标签**: `#ethereum`, `#quantum-computing`, `#blockchain-security`, `#hard-fork`, `#cryptography`

---

<a id="item-tech-news-10"></a>
### [Prelude 9B：Apache 2.0 全开放的欧洲模型](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 7.0/10

Prelude 9B 已作为完全开放的欧洲大语言模型发布，采用 Apache 2.0 许可。发布内容包含基础模型、退火前和退火后检查点（指令版仍在准备中）、中间检查点、训练数据、训练配置与代码、W&amp;B 训练日志以及评测结果。团队计划下一步推出 32B 版本，并已提供公开页面供跟踪训练进度。

hackernews · magru · 12月3日 17:32 · [社区讨论](https://news.ycombinator.com/item?id=50749376)

**「背景」** OpenEuroLLM 的 Prelude 是实验性 9B 多语言稠密基座模型；其模型卡称基座在 10T token 上训练，约 80% 为英语、代码和数学，20% 为多语言数据，并公开中间检查点。通常“开放权重”只公开参数，而完整开放发布还需训练数据、配置、代码、日志和评测，才能让外部复现并审计训练过程。

**「影响」** 对希望复现训练或审计数据的研究者而言，Apache 2.0 许可下的代码、数据和日志提供了可操作的复现材料；但指令微调版尚未发布，若要直接用于对话部署，仍需自行进行后训练。

**「社区讨论」** 多位评论者肯定其训练代码、数据和日志全部公开带来的可复现性与可观测性，并提到 Leonardo 和 LUMI 由 EuroHPC JU 支持。也有评论者质疑这类项目的实际影响有限、动机可能偏向获取欧洲资金；另有人则认为，欧洲开始追赶的信号比当前模型表现更重要。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/openeurollm/prelude">openeurollm / prelude · Hugging Face</a></li>
<li><a href="https://openeurollm.eu/prelude">Prelude 9 B | OpenEuroLLM</a></li>

</ul>
</details>

**标签**: `#open-source LLM`, `#model release`, `#reproducibility`, `#European AI`, `#Apache 2.0`

---

<a id="item-tech-news-11"></a>
### [SemiAnalysis 称 Trainium3 性价比优于 Nvidia GB300](https://newsletter.semianalysis.com/p/the-everything-store-now-sells-annapurna) ⭐️ 7.0/10

SemiAnalysis 的一篇分析称，由 Amazon 旗下 Annapurna 团队设计的 Trainium3 已进入 InferenceX，并在其微基准测试中展现出优于 Nvidia GB300 的每美元性能。该文将这一结果归因于 Annapurna 面向机器学习负载的芯片设计，但所给摘录未披露具体基准配置和数字，因此相关性能结论目前仍是该机构的主张，而非独立验证的结果。文章还称，Amazon 正推动将 Trainium3 作为商用芯片对外销售；CEO Andy Jassy 在 2026 年第三季度财报电话会上表示，外部销售将于 2027 年启动。

rss · Semianalysis · 12月4日 04:01

**「背景：Annapurna 独立化」** Trainium 是亚马逊为机器学习负载设计的自研加速器，背后的芯片团队是 Annapurna。据该文，2025 年 12 月亚马逊把 Annapurna 划入由 Peter DeSantis 领导的独立组织，直接向 CEO Andy Jassy 汇报，而不是向 AWS CEO Matt Garman 汇报，并让它拥有独立于 AWS 的损益。这一组织调整是亚马逊后来推动 Trainium 对外销售、而不再只通过 AWS 出租芯片的背景。

**「采购选择与限制」** 对于需要采购 AI 加速器的企业，Amazon 已确认计划将 Trainium3 以商业芯片形式对外销售，而不只通过 AWS 出租，这将在 Nvidia 系统之外提供一个潜在选项。但 Amazon 尚未公布外部销售的价格、供货时间和客户名单，采购方仍需等待这些条件明确后才能评估替代方案。

**标签**: `#custom silicon`, `#AI accelerators`, `#AWS Trainium`, `#semiconductors`, `#hardware benchmarking`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM 上的 Qwen4-35B-A3B：Day-0 支持与取舍](https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b) ⭐️ 8.0/10

rss · vLLM Blog · 12月4日 00:00

**「背景」** Qwen4 系列首个开源模型 Qwen4-35B-A3B 是多模态 MoE：总参数 35B、激活 3B，另带 20B N-gram 嵌入表与 2B MTP 模块，原生支持 1M token 上下文。它由 10 个「3 层 Gated DeltaNet + 1 层 Qwen Sparse Attention（QSA）」块堆叠而成，前者把上下文压成固定大小状态，因此只有 QSA 层需要 KV cache；但激活参数仅 3B，解码步极短，CPU 工作、kernel 启动间隙与采样反而主导延迟。

**「方案」** vLLM 从显存与开销两侧入手。20B 的 N-gram 表被放入 pinned 主机内存，每步只读少量行，并借 side stream 在前一层计算时预取，使 39.7 GB 的 FP8 权重加完整 1M 上下文能装进单卡；只有 10 层 QSA 保留 KV cache，且按模型训练适配的 NVFP4 存储（比 BF16 小 3.6 倍），1M 上下文仅需 8 GiB，而 40 层全用 BF16 全注意力要 80 GiB，kernel 取自 FlashInfer。针对开销，vLLM 把 MTP 第 2、3 步的 indexer 元数据改为在 GPU 上原地更新，使两步合并为一个 CUDA graph 回放；把 top-k/top-p 掩码按词表切分到多个 SM，避免 4 位置验证只用到 B300 的 4 个 SM；并用 PDL 让门控残差与 Gated DeltaNet 链上相邻 kernel 提前加载权重、部分重叠。作者报告单张 B300（FP8）单请求 514 tokens/s、P50 TPOT 1.91 ms、TTFT 46 ms，4 并发时每请求 336 tokens/s。RL 方面，开启 VLLM\_BATCH\_INVARIANT=1 后，10 步 DAPO 中 682,536 个 logprob bit 与 Megatron-LM 训练完全一致（关闭时 97.8% 的 token 会分叉），代价是吞吐降为标准 rollout 的 92.7%（单 GB200 6,322 tokens/s），c=64 时 89.2%，未命中缓存的 8K/1K 场景为 79.4%–88.5%。

**「启示」** 作者的核心结论是：对激活参数很小的模型，服务端的胜负往往不在模型数学本身，而在把巨型参数表放到对的内存、把每步的调度与采样开销压到最低；而 bitwise 一致的 RL 也能在保留 NVFP4 KV、MTP-3、CUDA graph 等全部推荐特性下实现，只是要明确接受可量化的吞吐折扣。

**标签**: `#vLLM`, `#Qwen4`, `#LLM inference`, `#MoE`, `#batch invariance`

---

<a id="item-tech-blog-2"></a>
### [AI 数学并非靠暴力枚举证明](https://seangoedecke.com/ai-mathematics-does-not-rely-on-brute-force/) ⭐️ 7.0/10

rss · Sean Goedecke · 12月4日 00:00

**「背景」** 有一种流行解释认为，AI 在数学上的突破靠的是暴力搜索：生成海量候选证明，再用 Lean 等工具逐个验证，最后碰巧撞对一个。作者想检验的正是这个说法，因为若它成立，AI 证明数学定理就谈不上创造性。

**「方案」** 作者指出，公开证据虽受限于实验室的闭门流程，但总体支持另一种路径：模型先用自然语言推理出证明，之后才用 Lean 形式化验证。OpenAI 的八月成果是先写成手稿再形式化，十月成果则称 ETH 反证于 10 月 16 日以自然语言发现、17 日形式化；Kevin Buzzard 转述 OpenAI 称五月 Unit Distance 反证并非由 Lean 形式化，其同事 Akhil Mathew 也是先用 Sol 得到反例、再用 Fable 做形式化；Anthropic 关于黎曼假设下界的工作同样先以非形式化方式完成，公布的子代理记录里只有大量自然语言推理，没有 Lean 代码。作者承认 DeepMind 的 AlphaProof 和 Harmonic 的 Aristotle 确实尝试形式搜索或混合路线，但这并非主流，也不是头条成果的来源。他还补充，LLM 目前尚未提出全新数学思想，可能是在组合已有思想，但方式更像人类数学家而非暴力求解器；把这也叫“暴力”无助于解释 AI 为何突然能做数学，而人们偏爱暴力论，部分是为了维持“AI 不可能有创造性洞察”的既有信念。

**「启示」** 作者的核心结论是，头条 AI 数学成果主要来自类人的自然语言推理，Lean 更多承担事后验证而非发现引擎。即便证据多为间接且实验室过程不透明，把它简单归为暴力枚举仍会误判 AI 数学能力的性质。

**标签**: `#AI mathematics`, `#Lean formalization`, `#LLM reasoning`, `#proof search`, `#AI research evidence`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [两家加密公司向特朗普媒体提供 4.5 亿美元贷款，助其偿还债务](https://www.cnbc.com/2026/12/03/trump-media-coinbase-blockchain-crypto-loans.html) ⭐️ 8.0/10

据证券文件，Coinbase 的一家子公司和 Blockchain.com 的一家关联公司分别向 Truth Social 母公司特朗普媒体与科技集团提供 2.5 亿美元和 2 亿美元贷款，合计 4.5 亿美元，帮助其在 11 月 30 日截止日前偿还约 8.835 亿美元的债务。

rss · CNBC Finance · 12月3日 16:13

**「背景」** 这笔债务来自特朗普媒体 2025 年 5 月为投资比特币筹集的约 24 亿美元，其中 10 亿美元可转换债券的持有人有权在 11 月 30 日要求提前拿回资金，而当时比特币价格约为 6 万美元，比公司 9 月底的持仓估值低近 30%。两家贷款方都是 2026 年中期选举的大额政治捐款者：Coinbase 向候选人捐出约 5780 万美元，Blockchain.com 则在特朗普重返白宫后向其超级政治行动委员会 MAGA Inc. 捐了 500 万美元；Coinbase 在放贷前 24 天刚获得设立全国性信托银行的有条件最终批准。

**「影响」** 新贷款让特朗普媒体背上此前无需承担的定期利息（Blockchain.com 的年利率为 8.15%，Coinbase 的利率随美联储基准利率浮动），并以部分比特币作抵押；若公司违约，这些比特币将归贷款方所有。

**标签**: `#Trump Media`, `#Coinbase`, `#Blockchain.com`, `#crypto regulation`, `#political donations`

---

<a id="item-finance-news-2"></a>
### [CFTC 提议收紧预测市场激励与营销规则](https://www.cnbc.com/2026/12/03/cftc-prediction-markets-incentives-marketing.html) ⭐️ 7.0/10

美国商品期货交易委员会（CFTC）周四提出新规草案，拟要求预测市场平台在推出激励计划前接受该机构审查，并限制可能误导公众的营销，以保护零售交易者；提案将进入公开征求意见期。

rss · CNBC Finance · 12月3日 19:08

**「背景」** CFTC 是联邦衍生品监管机构，把预测市场平台的“事件合约”（就事件结果进行交易的合约）视为衍生品；按现行安排，交易所的激励计划只需自我认证。

**「影响」** 若最终落地，Kalshi 和 Polymarket 等平台须在推出激励计划前获得 CFTC 审查，并为第三方代其投放的广告负责，营销安排将受直接约束。

**标签**: `#prediction markets`, `#CFTC`, `#financial regulation`, `#retail traders`, `#marketing incentives`

---

<a id="item-finance-news-3"></a>
### [特朗普签署法案放宽美国电力设施审批](https://www.whitehouse.gov/fact-sheets/2026/12/fact-sheet-president-trump-signs-bipartisan-american-affordability-and-jobs-act-into-law/) ⭐️ 7.0/10

美国总统特朗普签署《两党减负与就业法案》，放宽发电站、输电网和管道等设施的许可与环境审查并缩短审批时间。该法要求数据中心运营商承担全部输电费用，并原则上禁止后续政府干预已获批项目。

telegram · zaihuapd · 12月4日 01:20

**「背景」** 「两党减负与就业法案」\(BAAJA\) 由两名共和党参议员和两名民主党参议员共同起草，在众议院以 249 票赞成、176 票反对通过后，送交总统签署生效。法案要求联邦能源管理委员会在 90 天内提出规则，让符合条件的数据中心承担把电力输送给它们所需的输电成本。

**「影响」** 数据中心运营商须承担全部输电费用，成本直接落在这一大型用电群体身上。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cointelegraph.com/news/trump-signs-law-making-data-centers-pay-their-own-grid-costs">Trump SigTrump Signs Law Making Data Centers Pay Grid Costs ns...</a></li>
<li><a href="https://www.nytimes.com/2026/12/01/climate/house-pass-baaja-permitting-energy.html">House Passes BAAJA Permitting Bill, Sending to Trump to Sign</a></li>

</ul>
</details>

**标签**: `#US energy policy`, `#permitting reform`, `#power infrastructure`, `#data centers`, `#environmental regulation`

---