---
layout: default
title: "Horizon Summary: 2026-12-09 (ZH)"
date: 2026-12-09
lang: zh
---

> 从 43 条内容中筛选出 11 条重要资讯。

---

**科技新闻**
1. [vLLM v0.35.0 发布：Python 3.14、CUDA 13.2 与旧模型移除](#item-tech-news-1) ⭐️ 8.0/10
2. [HashiCorp 发布 CI 系统安全公告，社区称发布密钥失窃](#item-tech-news-2) ⭐️ 8.0/10
3. [谷歌发布 Nano Banana 3：支持单对象编辑与透明背景](#item-tech-news-3) ⭐️ 8.0/10
4. [Anneal：在 Lean 4 中形式化验证 Rust 程序](#item-tech-news-4) ⭐️ 7.0/10
5. [欧盟被指以“后门”推进 Chat Control 聊天监控](#item-tech-news-5) ⭐️ 7.0/10
6. [OpenRouter《State of AI, 2026》：企业 token 用量上升而支出下降](#item-tech-news-6) ⭐️ 7.0/10
7. [Earshot：4 位量化语音模型可在浏览器实时转写](#item-tech-news-7) ⭐️ 7.0/10
8. [微软呼吁美国 2027 年上半年立法限制危险 AI 能力](#item-tech-news-8) ⭐️ 7.0/10
9. [ChatGPT 推出 dotmail，dot 获得独立邮箱地址](#item-tech-news-9) ⭐️ 7.0/10
10. [欧盟将 AWS 与 Azure 列为 DMA“守门人”，限六个月合规](#item-tech-news-10) ⭐️ 7.0/10

**财经新闻**
1. [黄仁勋风波之外：美中产业政策投入差距](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [vLLM v0.35.0 发布：Python 3.14、CUDA 13.2 与旧模型移除](https://github.com/vllm-project/vllm/releases/tag/v0.35.0) ⭐️ 8.0/10

vLLM 发布 v0.35.0，包含 1709 个提交、571 名贡献者，新增 Kimi K3.1 Pro 在 NVIDIA Blackwell 与 AMD MI355X 上的端到端服务支持，并加入腾讯 HY4/HY4 Flash 多模态服务和 Thinking Machines Inkling 2 等模型支持。所有官方 Docker 镜像默认从 Python 3.12 升至 Python 3.14，默认 CUDA 构建升至 13.2.1（FlashInfer 0.7.6.post1），ROCm 镜像与 wheel 升至 ROCm 10.1。该版本同时移除 Mamba1 模型与内核、DBRX、TeleChat2/3、OpenPangu-VL、JinaEmbeddingsV5Model 以及 lm-format-enforcer 结构化输出后端，并将 embedding/lm\_head LoRA 改为显式启用。

github · khluu · 12月8日 11:07

**「背景」** vLLM 是开源的大模型推理与服务引擎；其官方发布物把特定版本与固定的 CUDA、ROCm、Python 工具链打包在一起，用户通常通过匹配的 wheel 或 Docker 镜像部署。这意味着升级到新版本时，运行时、驱动和镜像标签需要同步核对，而不是只替换引擎代码。

**「影响」** 升级到 v0.35.0 前，仍使用 Mamba1、DBRX、TeleChat2/3、OpenPangu-VL 或 lm-format-enforcer 后端的服务需要迁移到受支持的替代方案；embedding/lm\_head LoRA 用户还必须显式开启该功能，否则现有配置在升级后不再生效。

**标签**: `#vllm`, `#llm-inference`, `#model-serving`, `#open-source`, `#gpu-support`

---

<a id="item-tech-news-2"></a>
### [HashiCorp 发布 CI 系统安全公告，社区称发布密钥失窃](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844) ⭐️ 8.0/10

HashiCorp 发布了编号 HCSEC-2026-64 的安全公告，称正在就其 CI 系统（持续集成系统）的安全问题提供更新；现有公告摘录没有进一步说明受影响系统、时间线或发布产物是否受影响。社区讨论则指向 HashiCorp 发布密钥被盗，并引用了一篇发表于前一天的 Aikido 博客文章。一位评论者称其公司 Gigasheet 在感恩节期间遭到“同一攻击者”入侵，并列出了多个入侵指标。这些说法来自社区，尚未在现有材料中得到 HashiCorp 确认。

hackernews · Arqu · 12月8日 12:57 · [社区讨论](https://news.ycombinator.com/item?id=50807594)

**「背景」** HashiCorp 的安全公告 HCSEC-2026-64（12 月 7 日发布、8 日更新）称，公司于 12 月 5 日发现 CI 系统出现恶意活动，两个机器人账号向 12 个代码库推送了用于窃取密钥的 GitHub Actions 工作流和 Go 测试。外部报道称，此次事件导致发布签名密钥被窃取；截至报道时，尚未发现被恶意签名的发布版本。

**「对用户的影响」** 对使用 Terraform、相关 provider 及其他 HashiCorp 软件的用户而言，升级链路的信任前提已受影响：HashiCorp 的安全公告要求暂缓自动升级，直到调查完成并轮换可能受影响的签名凭据。运维团队应暂缓采用新的发布版本，并在恢复升级前确认相关签名凭据已完成轮换、发布物的完整性可以验证。

**「社区讨论」** 评论中最具体的信息来自 thegwg：其称 Gigasheet 遭遇同一攻击者，并给出用于创建账号的域名 euploading\[.\]com、两个来源 IP 以及若干可疑域名，建议 HashiCorp 排查。allanmacgregor 则提出，此类大规模入侵似乎正以每周一到两次的频率持续发生。上述内容均为社区自述，未经官方或独立验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-8-2026/78844">HCSEC - 2026 - 64 - Security Update Regarding HashiCorp CI ...</a></li>
<li><a href="https://shiftdelete.net/en/hashicorp-ci-breach-release-signing-keys-terraform-vault">HashiCorp CI Breach Exposes Release Signing Keys for Terraform...</a></li>
<li><a href="https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk">Stolen HashiCorp release keys put Terraform and Vault users at risk</a></li>
<li><a href="https://thehackernews.com/2026/12/hashicorp-urges-users-to-pause.html">HashiCorp Urges Users to Pause Automated Terraform and Vault...</a></li>
<li><a href="https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk">Stolen HashiCorp release keys put Terraform and Vault users at risk</a></li>
<li><a href="https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-8-2026/78844">HCSEC- 2026 -64 - Security Update Regarding HashiCorp CI Systems ...</a></li>

</ul>
</details>

**标签**: `#supply chain security`, `#CI/CD security`, `#HashiCorp`, `#release key compromise`, `#incident response`

---

<a id="item-tech-news-3"></a>
### [谷歌发布 Nano Banana 3：支持单对象编辑与透明背景](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) ⭐️ 8.0/10

谷歌发布图像模型 Nano Banana 3，并于 12 月 9 日起在 Gemini 应用和谷歌搜索中向全球用户推送。该模型支持编辑图中的单个对象、用十六进制色值改色、指定字体，以及生成透明背景和自定义风格；谷歌称其在多轮一致性、主体一致性和文字渲染上有所改进。Google AI Pro 和 Ultra 订阅用户还可在 Google Pics、Docs、Slides 和 Drive 中使用，上述改进目前来自谷歌的说法。

hackernews · ollin · 12月8日 17:03 · [社区讨论](https://news.ycombinator.com/item?id=50810966)

**「背景」** Nano Banana 是谷歌的图像生成模型系列，此次发布的是第 3 代；社区评论中出现了 Nano Banana 2.1 和 2.x 版本，并有人拿新旧模型做同题对比。此前有用户用 2.x 生成拉链式并道示意图时得到混乱结果，这为理解第 3 代在结构化图像生成上的对比讨论提供了参照。

**「影响」** 对设计或文档团队而言，Google Pics、Docs、Slides 和 Drive 中的使用权限限于 AI Pro 和 Ultra 订阅用户；若要在这些工作流中生成带透明背景或指定色值、字体的素材，需先确认订阅覆盖。

**「社区讨论」** HN 讨论中，有用户称 Nano Banana 3 生成的拉链式合流示意图终于合理，而此前模型常画出车辆相撞等错误场景；另有用户搭建了它与 2.1 的并排对比应用，认为普通图像生成上的提升幅度仍待观察。也有谷歌员工展示用透明图像和视差滚动搭建网页的案例，同时有评论报告帆船绳结图仍失败，并有人更偏好用代码、SVG 或 Blender 生成可复现素材。

**标签**: `#generative AI`, `#image generation`, `#Google Gemini`, `#model release`, `#AI benchmarking`

---

<a id="item-tech-news-4"></a>
### [Anneal：在 Lean 4 中形式化验证 Rust 程序](https://github.com/google/anneal) ⭐️ 7.0/10

托管在 google 组织下的 GitHub 仓库 Anneal 提供了一套用 Lean 4 对 Rust 程序进行形式化验证的工具，目前处于 alpha 阶段。据社区评论引用的项目说明，该阶段的规格（specification）以行外（out-of-line）方式写在 Lean 模块里，配套的 Rust 语法降级工具位于 tools/anneal-spec/，且属于不受信任（untrusted）组件；把规格直接内联进 Rust 代码的一等语法仍列在路线图上。这意味着当前使用者需要自行编写并维护 Lean 侧的规格与证明，而不是在普通 Rust 源码中就地添加断言。

hackernews · droidjj · 12月9日 03:30 · [社区讨论](https://news.ycombinator.com/item?id=50818064)

**「背景」** Anneal 走的是把 Rust 程序转换到证明助手中、再对生成的目标做机器检查这条路线；社区评论指出，Aeneas 是另一套同类框架，同样面向 Lean 及其他证明助手，并可用于 Rust 程序的验证。按评论中引述的项目说明，当前 alpha 版本的规格以 out-of-line 形式写在 Lean 模块中，配套的 Rust 语法 lowering 工具放在 tools/anneal-spec/ 下且不被信任；inline 的 Rust 规格语法仍属路线图工作。因此，程序员究竟需要书写哪些规格（入口/出口条件、循环不变式、结构体不变式等）仍是尚未定案的关键设计问题。

**「采用影响」** 根据评论中引用的项目说明，Anneal 当前的 alpha 版本要求将规范放在独立的 Lean 模块里，配套的 Rust 语法降级工具位于 tools/anneal-spec 且被标记为不受信任，而内联 Rust 规范语法仍属于路线图工作。对打算试用 AnNet 的 Rust 团队来说，这意味着暂时无法直接在 Rust 源码中编写规范，需要额外维护 Lean 侧的规范，并将该降级工具纳入需要评估的信任边界。

**「社区讨论」** 评论者 nylonstrung 指出，这类 Lean 与 Rust 之间的形式化项目没有讲清楚目标究竟是保证使用 unsafe Rust 时的内存安全，还是 Rust 程序的一般正确性，并认为这是两个正交领域、单一库未必能同时胜任；gr\_norm 则希望有人把它与另一套面向 Lean 等证明助手的 Rust 验证框架 Aeneas 作比较。Animats 注意到项目尚未给出内联规格语言的定义，并追问程序员究竟要写什么——入口/出口条件、循环不变式还是结构体不变式。

**标签**: `#Rust`, `#Lean 4`, `#formal verification`, `#program correctness`, `#open source`

---

<a id="item-tech-news-5"></a>
### [欧盟被指以“后门”推进 Chat Control 聊天监控](https://www.thomasfazi.com/p/the-eu-is-sneaking-mass-surveillance) ⭐️ 7.0/10

一篇分析文章称，欧盟正试图通过“后门”程序重新推进 Chat Control 聊天监控提案，并警告其带来大规模监控后果，焦点落在加密通信与隐私上。该文属于观点分析而非一手报道。Hacker News 讨论中，有评论者转述称，关于 Chat Control 2.0 的第七次三方会谈刚刚结束且未达成协议，欧洲议会与理事会仍“相距甚远”，议会各党团都守住了红线。

hackernews · iamnothere · 12月8日 16:59 · [社区讨论](https://news.ycombinator.com/item?id=50810882)

**「背景」** Chat Control 指欧盟推动的强制检测通信内容以寻找儿童性虐待材料的立法方案，其核心争议之一是检测应限于有司法授权的特定对象，还是覆盖服务的全体用户。据讨论中引述，2023 年欧洲议会只接受在司法命令下针对特定对象的检测，而理事会法律服务部门认为面向全部用户的检测命令属于无差别监控。当前复活的提案再次触及这条界线；有评论称第七次三方会谈刚结束且未达成协议。

**「影响」** 三方会谈未达成协议，意味着短期内不会立即新增检测义务；但谈判仍在继续，最终文本仍可能改变合规要求。对在欧盟运营的聊天服务商来说，关键问题是检测范围会否从“凭司法命令针对特定对象”扩大到覆盖某项服务的所有用户——评论引述的 2023 年理事会法律服务意见认为，后一种做法等同于无差别监控。

**「社区讨论」** 评论者看法不一：有人把第七次三方会谈无果视为施压奏效的信号，也有人反问，在提案反复借不同机制回流的情况下“哪一方在赢”。另有评论引述 Patrick Breyer 所称“他们卖给我们安全，却交付一台全面监控机器”，并提到 2023 年欧盟理事会法律服务认为针对某服务全部用户的检测令构成无差别监控，这正是议会当年拒绝、改为要求司法命令限定特定对象的理由。

**标签**: `#EU policy`, `#surveillance`, `#encryption`, `#privacy`, `#chat control`

---

<a id="item-tech-news-6"></a>
### [OpenRouter《State of AI, 2026》：企业 token 用量上升而支出下降](https://openrouter.ai/state-of-ai/2026) ⭐️ 7.0/10

OpenRouter 发布《State of AI, 2026》报告，用其平台自身的调用数据梳理模型 token 用量、企业支出与模型切换等趋势。评论者引述报告称，57% 的企业 11 月使用的 token 量高于 6 月，但近三分之一的企业同期支出反而下降，同时模型切换的速度在加快。需要注意的是，这是 OpenRouter 单一渠道的观测，评论者引用 tokensperday.com 的数据指出，OpenRouter 峰值约为每周 250 万亿 token，而整体市场约为每天 490 万亿 token，Anthropic 与 OpenAI 仍承载大部分流量，因此报告结论不宜直接外推到整个 AI 市场。

hackernews · vinhnx · 12月8日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=50810899)

**「背景」** OpenRouter 是聚合多家模型 API 的第三方调用平台，其年度《State of AI》基于平台自身的 token 用量和支出数据，因此反映的是经由该平台发生的调用，而非整个 AI 市场。该系列 2025 年版曾统计，中国开源权重模型平均约占 OpenRouter 每周 token 量的 13%，部分周接近 30%（tool-1-3），为观察 2026 年版的份额变化提供了基线。

**「影响」** 对通过 OpenRouter 选用模型的企业和开发者而言，报告所描述的“token 用量上升、支出持平或下降、切换变快”意味着选型不再是一次性决定：成本可能随用量增长而非同比上升，但需要更频繁地重新比对模型价格与效果。由于数据仅来自 OpenRouter 这一渠道，据此做预算或采购决策时应与自有账单及其他统计源交叉验证。

**「社区讨论」** 评论的主要分歧在于这份报告的代表性：keeda 提醒 OpenRouter 只是整体市场的一个小窗口，多数流量仍走 Anthropic 和 OpenAI，外推结论需谨慎。ddxv 则表示“用量涨、支出平或略降”与其观察到的其他闭源模型统计（如 Ramp AI index）一致；armcat 提出另一解释，认为部分开源模型（尤其是中文模型）输出冗长、反复往返工具调用，会抬高其 token 计数。以上均为评论者观点。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.usecarly.com/blog/llm-market-share/">LLM Market Share 2026 : ChatGPT, Gemini, Claude and More</a></li>

</ul>
</details>

**标签**: `#AI industry`, `#LLM usage`, `#enterprise AI spending`, `#OpenRouter`, `#model switching`

---

<a id="item-tech-news-7"></a>
### [Earshot：4 位量化语音模型可在浏览器实时转写](https://simonwillison.net/2026/Dec/8/earshot/) ⭐️ 7.0/10

Robert Wittams 将 Cohere Transcript 2 Nano 移植到 ONNX 并量化为 4 位，把模型从 933 MB 缩小到约 290 MB，并发布了可在浏览器中实时转写的 Earshot 演示。该演示托管在 Hugging Face Spaces；Simon Willison 表示，它在自己的 iPhone 上通过 Mobile Safari 加载并成功完成了实时语音转写。这让浏览器端的 WebAssembly 推理能够使用约 290 MB 的模型，而不必加载接近 1 GB 的原始版本。

rss · Simon Willison · 12月8日 22:38

**「背景」** Simon Willison 此前已让 Cohere Transcript 2 Nano 在 Mac 上实现实时转写，但原模型体积为 933MB，直接在浏览器 WebAssembly 中运行并不轻松。Earshot 先将该模型转换为 ONNX 格式并量化为 4 位，把体积降到约 290MB，再在浏览器中执行。

**「影响」** 对想在网页中提供本地转写的开发者，Earshot 提供了可试用的 ONNX/WebAssembly 路径，但部署时仍需让用户加载约 290 MB 的模型文件，启动成本和移动端资源占用不可忽略。

**标签**: `#on-device speech recognition`, `#WebAssembly`, `#model quantization`, `#ONNX`, `#browser AI`

---

<a id="item-tech-news-8"></a>
### [微软呼吁美国 2027 年上半年立法限制危险 AI 能力](https://www.cnn.com/2026/12/08/tech/microsoft-ai-law) ⭐️ 7.0/10

微软总裁布拉德·史密斯 12 月 8 日发文，呼吁美国国会在 2027 年上半年通过两党立法，禁止企业发布可破解加密等危险 AI 能力；他当天将会见国会议员。微软的五点方案还包括禁止前沿模型在缺乏有效人类监督的情况下自主改进，并对最先进模型实施政府监管、要求核验用户身份。这是微软的公开政策主张，尚非已生效法律；来源未提供法案文本、具体适用范围或处罚条款。

telegram · zaihuapd · 12月8日 14:50

**「背景」** 史密斯是在华盛顿一场关于 AI 安全的讨论中提出上述主张的，他呼吁对 AI 安全采取“更大胆的做法”，包括加强国际合作并推动美国出台“全面且雄心勃勃”的联邦立法。彭博社将这一表态置于要求加强对最危险 AI 能力监管的呼声之中。

**「影响」** 若该方案成为法律，提供可破解加密的 AI 或缺少有效人类监督的前沿模型可能被禁止发布，最先进模型的运营方还需满足政府监管和用户身份核验要求；在此之前，开发者和企业应将其视为待审议的立法提案，而非现行合规义务。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theguardian.com/technology/2026/dec/08/microsoft-calls-for-ai-safety-laws-brad-smith">Microsoft calls for urgent safety laws as it says AI is... | The Guardian</a></li>
<li><a href="https://www.aljazeera.com/economy/2026/12/9/ai-is-slipping-beyond-our-control-top-microsoft-executive-warns">AI is ‘slipping beyond our control’, top Microsoft executive... | Al Jazeera</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-08/microsoft-seeks-legal-limits-on-most-dangerous-ai-capabilities">Microsoft Seeks Limits on ‘Most Dangerous ’ AI Capabilities</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#Microsoft`, `#AI safety`, `#encryption`, `#frontier models`

---

<a id="item-tech-news-9"></a>
### [ChatGPT 推出 dotmail，dot 获得独立邮箱地址](https://x.com/ChatGPT/status/2130424188087533570) ⭐️ 7.0/10

ChatGPT 推出 dotmail，让 dot 代理拥有自己的邮箱地址。Pro 和 Business 用户可以向该地址发送任务、转发消息，或把 dot 抄送进邮件线程，由 dot 完成工作并从自己的邮箱回复。Enterprise 用户目前处于预览阶段。该消息来自简短的社交平台公告，未披露权限控制、数据保留或安全机制等技术细节。

telegram · zaihuapd · 12月9日 01:53

**「背景」** dot 是 ChatGPT 内的个人 AI 助手；OpenAI 帮助中心说明，用户可在聊天中让 dot 设置邮箱地址，该功能面向 Pro 和 Business 用户。第三方报道补充，邮箱地址使用 @dotmail.com 域名。

**「影响」** 对 Pro 和 Business 用户而言，dot 可以直接加入现有邮件线程，作为可被抄送的协作者接收和处理任务；Enterprise 用户则需等待预览开放。由于公告未说明邮箱访问权限、数据保留和安全控制，组织在把内部邮件线程交给 dot 前需要先确认这些边界。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://help.openai.com/en/articles/20001732-set-up-and-use-your-dots-email">Set up and use your dot ’s email | OpenAI Help Center</a></li>
<li><a href="https://www.iphones.ru/iNotes/openai-zapustila-elektronnuyu-pochtu-dotmail-dlya-ii-agentov-chatgpt">OpenAI запустила электронную почту Dotmail для ИИ-агентов...</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#ChatGPT`, `#email integration`, `#workflow automation`, `#product launch`

---

<a id="item-tech-news-10"></a>
### [欧盟将 AWS 与 Azure 列为 DMA“守门人”，限六个月合规](https://www.cnbc.com/2026/12/08/amazon-microsoft-eu-tech-gatekeeper-rules.html) ⭐️ 7.0/10

欧盟委员会 12 月 8 日将亚马逊 AWS 和微软 Azure 正式指定为《数字市场法》（DMA）下的“守门人”，要求两家在六个月内完成合规；此前 6 月的初步认定已认为二者应受该法约束。欧盟给出的理由是两家是欧洲最大的云服务商，企业客户对其依赖度高、难以转向其他供应商。亚马逊称这一认定“在事实和法律上都是错误的”，并表示将向欧盟法院上诉；微软则称监管机构忽视了谷歌云和 Gemini 日益增强的实力。两家公司的异议意味着具体合规义务的形式与执行时间仍可能因诉讼或抗辩而改变。

telegram · zaihuapd · 12月9日 02:53

**「背景」** 欧盟《数字市场法》对被认定为“守门人”的大型平台施加事前合规义务，要求其在限期内调整相关业务做法。该法实施以来，已有 7 家企业被正式指定为守门人。就本次决定而言，欧盟委员会此前已在 6 月对 AWS 和 Azure 作出初步认定，认为这两家云服务商应受该法约束。

**「影响」** 对在欧洲采购云服务的企业客户和软件供应商来说，直接影响是 AWS 与 Azure 进入为期六个月的合规窗口，而谷歌云未被列入此次指定，微软正是以此质疑认定缺乏对称性；这意味着同类基础设施服务在过渡期内会面对不同的监管基线。由于亚马逊计划向欧盟法院上诉，实际执行时间与最终义务范围仍存在不确定性。

**标签**: `#EU DMA`, `#cloud computing`, `#AWS`, `#Microsoft Azure`, `#tech regulation`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [黄仁勋风波之外：美中产业政策投入差距](https://www.cnbc.com/2026/12/09/us-china-tech-industrial-policy.html) ⭐️ 7.0/10

CNBC 12 月 9 日的分析认为，围绕英伟达对华芯片销售的争论掩盖了更广泛的美中科技竞争：美国智库战略与国际研究中心（CSIS）估算，2019 至 2024 年中国产业政策支出超过 5 万亿美元，是同期美国 9896 亿美元的五倍多。

rss · CNBC Finance · 12月9日 02:19

**「背景」** 产业政策指政府通过补贴、低于市场利率的信贷等激励扶持特定行业；近年美国一面补贴本土半导体制造，一面收紧对华先进技术出口。

**「影响」** 这一以高校和企业协同为核心的体系已影响外企布局：德国商会称，部分德国企业正寻求与中国科技伙伴合作或合资，以接入中国高校的研发生态。

**标签**: `#industrial policy`, `#US-China tech competition`, `#semiconductors`, `#government subsidies`, `#research commercialization`

---