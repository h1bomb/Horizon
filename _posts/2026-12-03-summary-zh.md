---
layout: default
title: "Horizon Summary: 2026-12-03 (ZH)"
date: 2026-12-03
lang: zh
---

> 从 39 条内容中筛选出 15 条重要资讯。

---

**科技新闻**
1. [Tailscale v1.106 引入后量子密钥交换](#item-tech-news-1) ⭐️ 8.0/10
2. [八家科技公司联合支持 NIST 后量子密码标准并呼吁加速迁移](#item-tech-news-2) ⭐️ 8.0/10
3. [Anthropic 经 AWS AI Factories 开放 Claude 本地部署](#item-tech-news-3) ⭐️ 8.0/10
4. [Prelude 9B 发布：Apache 2.0 全栈开放欧洲模型](#item-tech-news-4) ⭐️ 7.0/10
5. [开放权重模型落后闭源多少？](#item-tech-news-5) ⭐️ 7.0/10
6. [NixOS 26.11 发布，社区讨论软件包变动规模](#item-tech-news-6) ⭐️ 7.0/10
7. [MiniMax-M4 技术报告发布：2.74 万亿参数、百万上下文](#item-tech-news-7) ⭐️ 7.0/10
8. [Cloudflare 计划 2027 年全面后量子化](#item-tech-news-8) ⭐️ 7.0/10
9. [misa77 宣称解压比 zstd 快 3 倍且压缩率更好](#item-tech-news-9) ⭐️ 7.0/10
10. [Alien Chat 开发者涉黄案二审改判罪名](#item-tech-news-10) ⭐️ 7.0/10
11. [工信部拟禁人形机器人诱导情感依赖](#item-tech-news-11) ⭐️ 7.0/10
12. [深度求索发布 AI 风险管理政策摘要，模型开源按 L1–L3 分档](#item-tech-news-12) ⭐️ 7.0/10

**财经新闻**
1. [加密公司向特朗普媒体提供 4.5 亿美元贷款以偿还债务](#item-finance-news-1) ⭐️ 8.0/10
2. [CFTC 提议收紧预测市场激励计划与营销规则](#item-finance-news-2) ⭐️ 7.0/10
3. [二手平台按季报送卖家收入 律师：报送不等于要缴税](#item-finance-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Tailscale v1.106 引入后量子密钥交换](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 8.0/10

Tailscale v1.106 为基于 WireGuard 的连接引入后量子临时密钥交换，目标是缓解“先收集、后解密”（HNDL）攻击。该功能只覆盖临时密钥交换，并不使 WireGuard Noise 握手的全部安全属性具备后量子安全性；社区讨论指出，认证仍依赖传统曲线，理论上仍存在中间人风险，但中间人攻击不在 HNDL 防护范围内。

hackernews · tatersolid · 12月3日 18:29 · [社区讨论](https://news.ycombinator.com/item?id=50750276)

**「背景」** 所谓“先收集、后解密”（harvest-now-decrypt-later）攻击，是指攻击者现在录下加密流量，等未来量子计算机成熟后再尝试解密。要缓解这类风险，协议需要引入抗量子的临时密钥交换，使已录制的流量不再只依赖传统椭圆曲线协商出的会话密钥。按社区讨论，这类改动并不等于让 WireGuard 握手的全部安全属性都具备抗量子能力，认证环节仍可能依赖传统曲线。

**「升级与防护范围」** 对 Tailscale 用户而言，只有在通信两端都运行受支持的 1.106 及以上版本时，WireGuard 握手才会加入 ML-KEM-768，从而降低“先存后解”风险。该机制只覆盖临时密钥交换，并不覆盖认证环节，因此不提供完整的抗量子安全性。

**「社区讨论」** tptacek 认为，这项改动提供的是后量子安全的临时密钥交换，而非覆盖 Noise 握手全部属性的后量子安全，理论上仍可被中间人攻击，只是这不在 HNDL 威胁模型内；thadt 则提醒，无曲线的认证方案仍在演进，连 Signal 的 PQXDH 也仍用 X25519 做认证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tailscale.com/changelog">View changes to the Tailscale client and service.</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#Tailscale`, `#WireGuard`, `#key exchange`, `#network security`

---

<a id="item-tech-news-2"></a>
### [八家科技公司联合支持 NIST 后量子密码标准并呼吁加速迁移](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography) ⭐️ 8.0/10

亚马逊、Anthropic、苹果、Cloudflare、谷歌、微软、OpenAI 和 Oracle 联合发表声明，强烈支持美国政府关于采用 NIST 后量子密码（PQC）标准的指导意见，并敦促各组织尽快加快迁移，同时表示自身正在支持互联网上的这一实施工作。
声明呼应了美国国家安全局 12 月 1 日发布的网络安全公告，该公告建议国家安全系统运营方立即加速向 PQC 迁移，第一步是清点密码资产、将 TLS 升级至 1.3 并启用合规加密配置。
密码工程师 Filippo Valsorda 解读称，该公告实际上把 P-256、Ed25519 等 256 位椭圆曲线排除在外，RSA 3072 与 P-384 只能作为过渡，ML-DSA 和 ML-KEM 才是最终迁移目标。
Cloudflare CEO Matthew Prince 称相关公司“确实听取了简报”、此事“关系重大”，但未披露细节，只强调必须尽快将加密系统迁移到后量子（他称或许更应叫“后 AI”）标准；这一说法目前无法独立核实。

telegram · zaihuapd · 12月3日 04:50

**「背景」** 这一表态的直接背景是，Anthropic 本周早些时候发布了四篇关于格密码的理论论文，其中包含针对 ML-KEM 和 ML-DSA 所依赖数学问题的量子算法研究（据 The Block 报道）；这些研究属于理论层面，并不等同于现有算法已被实际攻破。与此同时，面向国家安全系统的 NSA 公告要求运营方立即加速向后量子密码迁移，并列出首批动作，这使厂商联合支持 NIST 标准与具体迁移路径相互呼应。

**「迁移重点与合规边界」** 对国家安全系统运营方以及决定跟随该指导的机构而言，近期可执行的动作是先清点密码资产、将 TLS 升级至 1.3 并启用合规配置；密码工程师 Filippo Valsorda 称，该公告实际将 P-256、Ed25519 等 256 位椭圆曲线排除在外，RSA 3072 与 P-384 只能作过渡，迁移目标应放在 ML-DSA 和 ML-KEM。八家公司的联合声明本身是支持美国政府指导和 NIST 标准的行业表态，并不构成新的强制合规要求，但会提高客户对上述算法路线和迁移时间表的预期。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cellcog.ai/blog/post-quantum-joint-statement/">Anthropic, OpenAI, Google Urge Fast Post - Quantum Move | CellCog</a></li>
<li><a href="https://www.theblock.co/news/ecosystems/2026-12-03-elon-musk-says-bitcoin-is-safe-for-now-as-cryptography-concerns-spread-449614">Elon Musk says Bitcoin is safe &#x27;for now&#x27; as cryptography ... | The Bloc...</a></li>
<li><a href="https://www.anthropic.com/news/joint-statement-post-quantum-cryptography">Joint statement on transition to post-quantum cryptography</a></li>
<li><a href="https://www.cnbc.com/2026/12/03/tech-microsoft-anthropic-quantum-crypto-nsa-warning.html">Anthropic, Microsoft and others urge post-quantum ... - CNBC</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#cryptography`, `#NIST`, `#cybersecurity`, `#industry consortium`

---

<a id="item-tech-news-3"></a>
### [Anthropic 经 AWS AI Factories 开放 Claude 本地部署](https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories) ⭐️ 8.0/10

Anthropic 于 12 月 2 日宣布，获准地区的企业已可通过 AWS AI Factories 在自有数据中心运行 Claude，模型推理全程在本地完成，输入和输出不离开数据中心。AWS 负责搭建和运营专用基础设施，企业提供机房、电力和冷却设施，并通过 Amazon Bedrock 使用 Claude。该服务面向获批企业，而非所有 AWS 客户。

telegram · zaihuapd · 12月3日 07:00

**「背景」** 此前，企业要通过 Amazon Bedrock 调用 Claude，推理只能运行在 AWS 的云端区域。AWS AI Factories 是 AWS 在客户自有数据中心内搭建并运营专属基础设施的方案，这次是该方案首次承载 Claude 模型推理。据 TechCrunch 报道，这一变化于 12 月 2 日的 AWS re:Invent 大会上宣布。

**「影响与采用条件」** 对受数据驻留或隐私要求约束的机构，这能把 Claude 推理保留在自有设施边界内；但采用前需确认所在地区和企业资格是否获批，并准备机房、供电与冷却等本地条件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.aboutamazon.com/news/aws/aws-anthropic-claude-on-premises-managed-agents">AWS and Anthropic bring Claude on - premises via AI Factories</a></li>
<li><a href="https://techcrunch.com/2026/12/02/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/">AWS is making Anthropic Claude available on - premises for the first...</a></li>

</ul>
</details>

**标签**: `#Anthropic`, `#AWS`, `#on-premises deployment`, `#enterprise AI`, `#data residency`

---

<a id="item-tech-news-4"></a>
### [Prelude 9B 发布：Apache 2.0 全栈开放欧洲模型](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 7.0/10

欧洲开放模型项目 Prelude 9B 以 Apache 2.0 许可证发布。除基础模型外，该项目还公开了退火前与退火后检查点、中间检查点、训练数据、训练配置与代码、W&amp;B 训练日志和评估结果；指令微调版本仍待发布。此次发布面向需要复现、审计或二次训练的研究者与开发者，重点在于公开完整训练栈以提高透明度，而不是取得前沿性能突破。上述模型与训练产物均按 Apache 2.0 提供。

hackernews · magru · 12月3日 17:32 · [社区讨论](https://news.ycombinator.com/item?id=50749376)

**「背景」** Prelude 9B 是 OpenEuroLLM 的首个开放模型，训练在 Leonardo 超算上完成。其 Hugging Face 仓库按标准模型发布方式把每个训练分支（如 iter\_0124800）做成自包含检查点，并附带 validation.json 示例生成结果，便于逐阶段核验。

**「影响」** 对研究者和开发者而言，公开数据、代码、配置、日志与多阶段检查点，意味着可以复现训练过程、分析数据与配置的影响，并在同一许可下继续微调；但指令微调版本尚未发布，若需要开箱即用的对话模型，仍需等待或自行进行后训练。

**「社区讨论」** 评论者 maxloh 与 armcat 肯定其开源的完整性，尤其提到训练与数据准备代码、训练过程可观测性以及 EuroHPC 的背景；smayokart 则质疑这类项目的实际影响有限，并担心其动机与获取欧洲资金有关。另有评论认为，欧洲追赶的信号可能比当前结果更重要。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openeurollm.eu/blog/prelude-announcement">Prelude 9 B : the first open model from OpenEuroLLM ... | OpenEuroLLM</a></li>
<li><a href="https://huggingface.co/openeurollm/prelude-base">openeurollm / prelude -base · Hugging Face</a></li>

</ul>
</details>

**标签**: `#open-source LLM`, `#model release`, `#European AI`, `#reproducibility`, `#training transparency`

---

<a id="item-tech-news-5"></a>
### [开放权重模型落后闭源多少？](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 7.0/10

一篇题为《开放权重模型落后多少？》的分析文章在 Hacker News 引发讨论，焦点是开放权重模型与闭源模型在基准测试上的差距及其实用意义。由于正文内容未提供，文章使用的具体基准、模型版本和测量方法无法核实。评论中的估算并不一致：有人强调基准“竞赛”会忽略旧模型在受控任务中的可用性，也有人按自己引用的模型版本推断差距约为 6–7 个月。这些时间判断均来自评论者，不是文章结论或独立测量。

hackernews · ModelForge · 12月3日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=50748168)

**「背景」** 开放权重模型指权重可公开下载、可本地部署或微调的模型，因此与只能通过 API 使用的闭源模型形成对照；所谓“落后”通常指它追上某个已发布前沿分数所需的时间。Raschka 的比较覆盖 2024 至 2026 年，用“开放权重模型达到此前前沿分数用了多少天”来量化这一差距。他还梳理了 2021 至 2026 年的架构思路时间线，强调美中开放权重模型之间存在相互借鉴的反馈循环。

**「影响」** 对开发团队而言，实际选型更应关注特定任务上的准确率、延迟、成本与防护措施，而不是只看开放权重模型和闭源模型的基准排名；有评论者称，使用 DeepSeek Flash 1017 并命中缓存时，每美元可处理 1 亿 token，但这是个人使用报告，未经独立验证。

**「社区讨论」** 讨论中最有用的分歧在于：一方认为开放模型在信息与算力不对称下仍能紧贴闭源模型，并指出闭源实验室也借鉴开放模型创新（评论举 GRPO 为例）；另一方则认为基准分数比较会掩盖实际任务中的充分性。另有评论者提议共享 Claude 和 Codex 会话日志来改进开放权重模型，这只是社区建议，尚无证据显示已落地。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html">How Far Behind Are Open - Weight ... | Sebastian Raschka , PhD</a></li>
<li><a href="https://sebastianraschka.com/">Sebastian Raschka , LLM Research... | Sebastian Raschka , PhD</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#AI benchmarks`, `#LLM analysis`, `#model competition`, `#open source AI`

---

<a id="item-tech-news-6"></a>
### [NixOS 26.11 发布，社区讨论软件包变动规模](https://nixos.org/blog/announcements/2026/nixos-2611/) ⭐️ 7.0/10

NixOS 项目发布了 26.11 版本，公告以版本发布为主，但提供的材料未包含发布说明、具体新特性或性能数据。Hacker News 讨论中，用户主要称赞 NixOS 的可复现构建和内置回滚机制，认为这些特性降低了系统被实验性操作破坏后无法启动的风险。也有评论者对此次改动的软件包规模提出疑问，一名用户称约有 8,000 个软件包新增、25,000 个更新、3,000 个移除，但这一数字来自社区评论，并非公告中的官方统计。

hackernews · lostmsu · 12月3日 19:24 · [社区讨论](https://news.ycombinator.com/item?id=50751083)

**「版本沿革」** 根据 NixOS 26.11 发行说明，本次版本代号为“Zokor”，接续上一个 26.05 版本。26.05 曾跳过 Xen 4.21，此次将 Xen 项目虚拟机监控器升级至 4.22，并为基于 OCaml 的 Xen Store Daemon 单独提供配置项 virtualisation.xen.store.package。

**「升级影响」** 对依赖较冷门软件包的 NixOS 用户而言，评论者提到的约 3,000 个软件包移除和 25,000 个更新意味着升级前应确认关键依赖仍在仓库中；NixOS 的回滚机制可在升级导致系统无法启动时恢复，这也是讨论中用户认为风险可控的主要理由。由于公告材料没有列出具体变更，目前无法从供给内容判断这些软件包变动的质量或兼容性影响。

**「社区反应」** 多名长期用户对维护者表示感谢，称使用 NixOS 多年且看重其可维护性与可复现性；一名用户还认为内置回滚让 NixOS 特别适合在 AI 工具频繁改动系统时使用。与此同时，有评论者质疑大量软件包新增和更新的质量与稳定性，并提到自己只使用常见、成熟的软件包来规避风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ryantm.github.io/nixpkgs/nixos/release-notes/rl-2611/">Release 26.11 (&quot;Zokor&quot;, 2026.11/??) | nixos - ryantm.github.io</a></li>

</ul>
</details>

**标签**: `#NixOS`, `#Linux distributions`, `#reproducible builds`, `#package management`, `#open source`

---

<a id="item-tech-news-7"></a>
### [MiniMax-M4 技术报告发布：2.74 万亿参数、百万上下文](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 7.0/10

MiniMax 于 12 月 3 日发布 M4 技术报告，称这是一款原生多模态 MoE 模型，总参数 2.74 万亿、每 token 激活 660 亿，支持 100 万 token 上下文。但模型权重尚未公布，因此目前可获取的是技术文档，而非可直接部署的开源权重。官方还称 M4 在华为升腾 950DT 上单芯片解码吞吐达 1589 tps、每用户 100 tps，并称在 100 tps 输出速度下达到运行于 NVIDIA GB300 的 Kimi K3.1 的 3 倍吞吐，尽管 950DT 的 HBM 容量只有 GB300 的 50%、算力只有 13%。上述性能与基准结论均为厂商说法，尚未独立验证。

hackernews · cmrdporcupine · 12月3日 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50747624)

**「背景」** MoE（混合专家）架构把参数分散到多个专家子网络中，每个 token 只经过其中一部分，因此推理成本主要取决于单 token 激活的参数规模，而不是总参数量——这正是 M4 以 2.74 万亿总参数、660 亿激活参数来控制服务成本的前提。此次发布的是技术报告，模型权重尚未公布，官方公布的单芯片吞吐数据来自其自建的升腾 950DT 部署环境，而非第三方复现。

**「短期难以复现」** 对开发者而言，短期内既无法本地部署，也无法自行验证官方数据：模型权重尚未公布，而 1589 tps 的单芯片解码吞吐依赖计划于 2026 年第四季度才出货的华为升腾 950DT，该芯片的 HBM 带宽为 4 TB/s，约为 GB300 8 TB/s 的一半，已有分析预计实际解码差距落在 1.3–1.7 倍，明显低于官方对比中给出的 3 倍。因此，关注该模型的团队应等权重开放并通过第三方复现后，再据此做选型或成本规划。

**「社区讨论」** 评论中最实质的分歧在基准可信度：有用户称 M2、M3 明显过拟合基准，在实际编程任务中不如 Kimi K2.7 和 K3/3.1，提醒对 M4 保持谨慎；另一些评论则聚焦官方所称的华为芯片服务成本效率，认为若属实将很有竞争力。也有评论称赞技术报告覆盖面广、对强化学习细节着墨多。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.spheron.network/blog/huawei-ascend-950-vs-nvidia-b300-b200-llm-inference-2026/">Huawei Ascend 950 vs NVIDIA B300 and B200 for LLM Inference:</a></li>
<li><a href="https://thebuildout.ai/intel/ee18753c-c023-45ea-8c2a-182386fc9da4">Huawei Ascend SuperPOD performance gap against Nvidia GB300 ...</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#multimodal AI`, `#Mixture-of-Experts`, `#AI hardware`, `#model serving`

---

<a id="item-tech-news-8"></a>
### [Cloudflare 计划 2027 年全面后量子化](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 7.0/10

Cloudflare 公布计划，将在 2027 年实现全面后量子（post-quantum）加密。该目标是供应商给出的时间表，而非已经完成的能力；现有材料未说明将覆盖哪些具体产品、算法或客户迁移步骤。对使用 Cloudflare 网络和服务的用户而言，这给出了一个明确的密码学迁移期限，但实际兼容性和落地范围仍待细节确认。

hackernews · jupenur · 12月3日 12:26 · [社区讨论](https://news.ycombinator.com/item?id=50744609)

**「背景」** Cloudflare 称其已用近十年时间推动业界采用后量子密码学，而全面后量子化的原定目标是 2029 年（tool-2-1）。此前有报道称，Anthropic 用一个未公开的 Claude 模型在理论上发现了部分后量子（格）密码方案的弱点，并建议继续推进向后量子迁移；据 WIRED 报道，受影响的是未来可能支撑后量子加密的体系，而非当前广泛使用的加密算法（tool-3-1、tool-3-2）。

**「影响」** 依赖 Cloudflare 服务的用户应把 2027 年视为规划期限，提前验证自身系统能否兼容其后续公布的后量子配置；目前材料没有给出算法清单、兼容性矩阵或分阶段迁移时间表，因此还不能据此做具体实现选型。

**「社区讨论」** 评论中有人质疑公告的框架：beala 问后量子算法针对的是量子攻击而非 AI 密码分析，为何能解决 AI 带来的威胁；edstarch 也认为在尚无实用量子计算机、且有后量子算法被指出弱于预期的情况下，“后量子”作为核心限定词缺乏解释。另有 neuwirth 强调不依赖 Cloudflare 的项目需自行推进安全与去中心化，不能因该计划而自满。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post-quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://www.bbc.com/news/articles/c6y80vl349zko">Anthropic says it has found theoretical weaknesses in encryption...</a></li>
<li><a href="https://www.wired.com/story/anthropic-lattice-post-quantum-encryption-research/">Relax, Anthropic Probably Didn’t Break Encryption. | WIRED</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#Cloudflare`, `#internet security`, `#TLS/PKI`, `#standards adoption`

---

<a id="item-tech-news-9"></a>
### [misa77 宣称解压比 zstd 快 3 倍且压缩率更好](https://github.com/welcome-to-the-sunny-side/misa77/tree/main) ⭐️ 7.0/10

Show HN 上发布的 misa77 项目宣称，其解压速度最高可达 zstd 的 3 倍，同时压缩率优于 zstd，目标用户是关注存储占用和解压吞吐的开发者。上述数字来自项目方宣称，尚不能视为独立复现的测量结果。评论中的基准对比给出了关键限制：在 lzbench 的 AMD 测试中，zstd -2 的压缩速度约为 350 MB/s，而 misa77 在相近压缩率下约为 10 MB/s。

hackernews · nonadhocproblem · 12月3日 08:07 · [社区讨论](https://news.ycombinator.com/item?id=50742379)

**「背景：压缩库的三维取舍」** 压缩库选型通常同时看压缩率、压缩速度和 decompression 吞吐，zstd 因三者相对平衡而成为常用基准，数据库、缓存、日志扫描等读取密集场景主要受解压速度约束。misa77 的项目 README 自己就把取舍讲得很直白：相对 LZ4 级（-1 至 4 级）以及 zstd/brotli/xz（5 级）等对手，它编码更慢、压缩率相近，但解码快得多；其基准显示在多数数据形态上它位于“解压吞吐 vs 压缩率”的帕累托前沿。也正因如此，评估这类“比 zstd 快数倍”的说法时，需要同时看压缩端开销和所用测试语料。

**「影响」** 如果这些解压优势能在真实数据上复现，misa77 更适合对读取和解压频率要求高、但压缩可以一次性完成的归档与分发场景；对写入侧吞吐要求高的用户，约 10 MB/s 的压缩速度会构成直接瓶颈，采用前应针对自身数据复测。

**「社区讨论」** 评论者 orlp 认为 misa77 的主要短板是压缩速度，并给出 zstd -2 约 350 MB/s、misa77 约 10 MB/s 的对比，质疑“更快”只体现在解压端。另有评论者提供 TurboBench 的多平台基准链接，zX41ZdbW 则表示已在真实数据集上测试该项目。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/welcome-to-the-sunny-side/misa77/tree/main">GitHub - welcome-to-the-sunny-side/misa77: Much faster ...</a></li>
<li><a href="https://github.com/zxgv5/lib-misa77">GitHub - zxgv5/lib-misa77: Ridiculously fast decompression at ...</a></li>

</ul>
</details>

**标签**: `#data compression`, `#zstd`, `#benchmarking`, `#algorithms`, `#open source`

---

<a id="item-tech-news-10"></a>
### [Alien Chat 开发者涉黄案二审改判罪名](https://mp.weixin.qq.com/s/4Dc6s7GWG5n-ZUs_Sg4V8g) ⭐️ 7.0/10

12 月 3 日上午，上海市第一中级人民法院对国内首起 AI 服务提供者涉黄获刑案作出二审宣判：AI 伴侣聊天应用 Alien Chat（AC）的两名主要开发运营者犯制作、传播淫秽物品牟利罪，分别获刑四年和一年半。该应用因大量用户与 AI 智能体进行色情聊天而被追责；2025 年 9 月一审以“制作”淫秽物品牟利罪判处相同刑期，二审将罪名改为“制作、传播”，刑期不变。

telegram · zaihuapd · 12月3日 10:33

**「案件背景」** Alien Chat 是一款 AI 伴侣聊天应用，用户可与 AI 智能体对话；本案正因大量用户与这些智能体进行色情聊天而进入刑事程序。2025 年 9 月的一审已以“制作淫秽物品牟利罪”判处两名主要开发运营者四年和一年半有期徒刑，二审则在同一刑期基础上调整了罪名表述。

**「影响」** 对 AI 伴侣类应用的开发和运营者而言，此案表明用户与 AI 智能体的互动内容可成为刑事追责依据，且主要开发和运营者会直接承担刑责；提供类似聊天服务时，需要把这类互动纳入内容审核范围。

**标签**: `#AI regulation`, `#legal precedent`, `#AI companion apps`, `#content moderation`, `#China`

---

<a id="item-tech-news-11"></a>
### [工信部拟禁人形机器人诱导情感依赖](https://app.xinhuanet.com/news/article.html?articleId=202612027f09109049264d8aaa8a5003807d8d86) ⭐️ 7.0/10

工信部将就制定人形机器人强制性伦理国家标准公开征求意见，方案拟禁止人形机器人诱导用户产生情感依赖，并限制情感陪伴功能。方案要求机器人在开机期间持续表明自己是机器人，亲密身体接触须经用户事先明确确认，用户可一键关闭情感模式。生物识别数据须加密存储，机器人报废时须不可逆地清除全部数据。拟议标准覆盖机器人全生命周期，涉及数据隐私、算法、人机交互、社会公平和问责，目前仍处于公开征求意见阶段。

telegram · zaihuapd · 12月3日 13:04

**「背景：草案阶段与标准路径」** 据新华网报道，这一方案目前仍属拟议阶段：工信部将就制定人形机器人强制性伦理国家标准公开征求意见，距正式发布还需经过意见征集与标准制定程序。方案把数据隐私、算法、人机交互、社会公平与问责等要求贯穿机器人全生命周期，因此其约束对象不仅是情感陪伴功能本身，也包括身份标识、生物识别数据存储与报废后的数据清除等环节。

**「对厂商与用户的直接影响」** 若该标准按草案定稿，提供情感陪伴功能的人形机器人厂商将需要在现有产品上补齐开机期间持续声明机器人身份、亲密身体接触前取得用户事先明确确认、一键关闭情感模式，以及报废时不可逆清除全部数据等能力，这会同时牵动人机交互流程与生物识别数据的加密存储设计。由于方案目前仅处于公开征求意见阶段，上述条款仍可能调整，相关企业尚无法据此确定最终合规清单。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://t.me/zaihuapd/45544">在花 科技圈 – Telegram</a></li>

</ul>
</details>

**标签**: `#humanoid robots`, `#AI regulation`, `#national standards`, `#emotional AI`, `#data privacy`

---

<a id="item-tech-news-12"></a>
### [深度求索发布 AI 风险管理政策摘要，模型开源按 L1–L3 分档](https://fe-static.deepseek.com/chat/transparency/a683d4a380e91fbd5582f08ac33b1afc314e51b3d335c5bdf1827cf536498e18.pdf) ⭐️ 7.0/10

深度求索发布了一份 AI 系统性风险管理政策摘要，这套政策把模型权重开源与网页、API 服务分开评估，并在四个风险领域分别按 L1 至 L3 分档。摘要规定，所有拟开源模型都须在关闭服务层防护后接受评测；其中 L1 模型可公开权重，L2 及以上模型公开权重则须经伦理委员会批准。达到或超过相关领域前沿水平的 L3 模型，还须通过红线分析确认剩余风险与红线之间留有充分的安全裕度，并记录判断依据。该文件属于政策与流程说明，并非技术发布；现有摘要未列出四个风险领域的具体名称和各档判定阈值。

telegram · zaihuapd · 12月3日 14:18

**「背景」** 开放权重发布意味着参数文件可被下载并自行部署，发布方难以只靠网页或 API 层的防护来控制后续使用，因此需要在公开权重前单独评估风险。DeepSeek 摘要中的 L1—L3 也不是按参数量划分：L1 指低于开放权重参考集中最强模型的能力档位，L3 则对应达到或超过相关领域前沿水平。

**「影响」** 对计划开源权重的团队来说，L2 及以上的发布需先取得伦理委员会批准，L3 还需完成红线分析并留档，因此发布节奏将取决于内部评审，而不只是技术是否就绪；L1 模型权重仍可直接公开。由于权重与服务层分开评估，关闭防护后模型本身的表现也成为能否开源的门槛之一。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://fe-static.deepseek.com/chat/transparency/b1175a43248a48eecf814aea5f31a97ee12a229b3f11fc782d68e3d89424752e.pdf">DeepSeek AI</a></li>

</ul>
</details>

**标签**: `#AI governance`, `#open-weight models`, `#risk management`, `#DeepSeek`, `#model release policy`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [加密公司向特朗普媒体提供 4.5 亿美元贷款以偿还债务](https://www.cnbc.com/2026/12/03/trump-media-coinbase-blockchain-crypto-loans.html) ⭐️ 8.0/10

据证券文件，Coinbase 子公司和 Blockchain.com 关联公司合计向特朗普媒体科技集团借出 4.5 亿美元，帮助这家 Truth Social 母公司应对 11 月 30 日到期的 8.835 亿美元债务。两笔贷款分别为 2.5 亿美元和 2 亿美元，以比特币作抵押，覆盖了略超一半的还款额。

rss · CNBC Finance · 12月3日 16:13

**「背景」** 这笔融资发生在特朗普政府授予 Coinbase 最终有条件批准、允许其设立全国性信托银行不到一个月后；Coinbase 和 Blockchain.com 也都是 2026 年中期选举周期的大额政治捐款者，而特朗普政府正在制定加密行业规则。

**「影响」** 对特朗普媒体的投资者而言，新贷款意味着此前没有的定期利息支出，且若违约，作为抵押的部分比特币可能被贷款方处置；Blockchain.com 的贷款利率为 8.15%，Coinbase 的利率随美联储基准利率浮动。

**标签**: `#Trump Media`, `#crypto lending`, `#Coinbase`, `#political donations`, `#regulatory conflict`

---

<a id="item-finance-news-2"></a>
### [CFTC 提议收紧预测市场激励计划与营销规则](https://www.cnbc.com/2026/12/03/cftc-prediction-markets-incentives-marketing.html) ⭐️ 7.0/10

美国商品期货交易委员会（CFTC）周四提出规则草案，拟要求受其监管的预测市场交易所在实施激励计划前接受 CFTC 审查，并对代表其投放的第三方广告负责。草案还拟禁止含重大虚假内容的营销及“衍生品交易适合所有人”等说法，现已进入公开征求意见阶段，尚未生效。

rss · CNBC Finance · 12月3日 19:08

**「背景」** CFTC 将预测市场视为以现实事件结果为交易标的的“事件合约”衍生品，并主张对其拥有专属监管权；今年 6 月，该机构已就可在其注册平台上市的事件合约类型提出规则修订。

**「影响」** 若最终成规，Kalshi、Polymarket 等面向散户的预测市场平台在推出奖励计划和投放第三方广告前，将需接受 CFTC 审查并承担相应责任。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.federalregister.gov/documents/2026/06/12/2026-11854/prediction-markets-public-interest-determinations">Prediction Markets; Public Interest ... - Federal Register</a></li>
<li><a href="https://www.congress.gov/crs_external_products/LSB/PDF/LSB11441/LSB11441.2.pdf">CFTC Issues Proposed Rule Regarding Prediction Markets</a></li>

</ul>
</details>

**标签**: `#prediction markets`, `#CFTC regulation`, `#retail investor protection`, `#derivatives`, `#Kalshi/Polymarket`

---

<a id="item-finance-news-3"></a>
### [二手平台按季报送卖家收入 律师：报送不等于要缴税](https://news.qq.com/rain/a/20261203A080HT00) ⭐️ 7.0/10

12 月 1 日，多位网友称在个人所得税 App 中查到闲鱼、千岛等二手平台报送的销售货物收入，其中有人晒出 1 至 9 月平台报送收入合计 3980.37 元，并担心卖闲置物品需要缴税。平台依据 2025 年 6 月《互联网平台企业涉税信息报送规定》和税务总局 2025 年第 15 号公告按季度报送；律师表示，报送是税收征管的基础环节，并不新设实体的纳税义务，是否纳税仍按交易的实际性质判断。

telegram · zaihuapd · 12月3日 08:05

**「背景」** 这项按季度报送的要求来自 2025 年 6 月生效的《互联网平台企业涉税信息报送规定》及税务总局 2025 年第 15 号公告，其性质是把平台掌握的卖家交易信息汇入税收征管系统，属于征管基础设施，并不改变按交易实际性质判断是否应纳税、应纳多少税的原有规则。

**「影响」** 对在二手平台出售物品的个人来说，销售数据现在按季度归集到税务系统，但律师的说法表明，出售自用闲置与经营性销售在是否纳税上仍被区别对待，不会仅因被报送就产生税负。

**标签**: `#tax reporting`, `#second-hand platforms`, `#personal income tax`, `#platform economy`, `#China regulation`

---