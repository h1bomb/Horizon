---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
---

> 从 32 条内容中筛选出 9 条重要资讯。

---

**科技新闻**
1. [River AI 发布 2.66T 参数 River-1-Base 开放权重模型](#item-tech-news-1) ⭐️ 8.0/10
2. [Claude Desktop 被指经隐藏子域向 Sift 发送明文聊天标题](#item-tech-news-2) ⭐️ 8.0/10
3. [Grok 5 发布：1.8 万亿参数循环 Transformer](#item-tech-news-3) ⭐️ 8.0/10
4. [报告称 ChatGPT 桌面版关闭隐私开关仍上传代码](#item-tech-news-4) ⭐️ 7.0/10
5. [Brendan Gregg 谈 LLM 性能优化的提示词写法](#item-tech-news-5) ⭐️ 7.0/10
6. [unkernel 将 Linux 内核编译为 WebAssembly](#item-tech-news-6) ⭐️ 7.0/10
7. [ReconX 称逾 2000 网站植入 iPhone 零点击攻击工具](#item-tech-news-7) ⭐️ 7.0/10

**科技博客**
1. [大厂中的道德迷宫与组织真实激励](#item-tech-blog-1) ⭐️ 7.0/10

**财经新闻**
1. [特朗普签署法案 禁止中国关联汽车在美销售至少至 2042 年](#item-finance-news-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [River AI 发布 2.66T 参数 River-1-Base 开放权重模型](https://river.ai/river-1-base) ⭐️ 8.0/10

River AI 宣布发布 River-1-Base，声称这是一个 2.66 万亿参数、完整权重已开放于 Hugging Face 的模型；其宽松许可证要求下游模型名称保留“River”。公司同时提出，用户可在共享模型调用 trace 的条件下免费使用 Kimi 3.1 Pro 和 DeepSeek V4.1 Flash。现有材料未提供独立基准结果或完整技术细节，因此参数规模与能力目前仍属厂商说法。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**「背景」** River-1-Base 是 River AI 在 Hugging Face 发布的开放权重模型，仓库附有 LICENSE 和 NOTICE 文件；其 River Open Model License 允许不受限商业使用，但要求下游模型名称保留“River”。River AI 由 xAI 联合创始人 Igor Babuschkin 创办。

**「许可与隐私条件」** 下游开发者微调或再分发 River-1-Base 时，须按许可条件在衍生模型名称中保留“River”，这会直接影响模型命名与品牌归属。选择免费使用 Kimi 3.1 Pro 和 DeepSeek V4.1 Flash 的用户则需共享模型调用轨迹，使用前应评估这些轨迹是否可能包含敏感内容。

**「社区讨论」** 评论对发布条件看法不一：simonw 追问 2.66T 是否已是最大的开放权重模型，nxtfari 赞同命名要求可避免下游模型淡化来源，knhash 则认为以共享 trace 换取免费模型使用权是一项需要主动权衡隐私的选择。potsandpans 还表达了对未来获取权重可能附加生物识别等门槛的担忧。

<details><summary>参考链接</summary>
<ul>
<li>Introducing River-1-Base: Open-Weight Pretraining Beyond Frontier Efficiency</li>
<li>River-1 Base: 2.66T Open-Weight Model, Explained | explainx.ai Blog</li>

</ul>
</details>

**标签**: `#open-weight models`, `#large language models`, `#AI licensing`, `#data privacy`, `#Hugging Face`

---

<a id="item-tech-news-2"></a>
### [Claude Desktop 被指经隐藏子域向 Sift 发送明文聊天标题](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 8.0/10

Anthropic 更新官方支持页面，承认误将用户的聊天、项目和 Artifacts 标题发送给反欺诈供应商 Sift，部分情况下还共享了移动设备位置数据，并称 Sift 不需要这些数据、本不应发送；受影响的是 Claude 网页版、桌面版（覆盖 2024 年 6 月至 2026 年 12 月）及 Claude Code，API 等入口未涉及，移动端需升级至 1.260709 或更高版本。报告作者称，其本地缓存证据显示 Claude Desktop 通过 s-cdn.anthropic.com 这个伪装成 Anthropic 域名的子域，在数百次后台请求中向 Sift 发送账户 ID、硬件指纹、具体聊天 URL，以及包含个人健康查询的明文私聊标题。Sift 表示不会用这些标题训练模型，正配合删除数据；Anthropic 首席技术官 Rahul Patil 随后就过去一周披露的两起隐私事件道歉，承诺审查与所有供应商的合作并公开数据收集范围。

hackernews · saaaaaam · 12月31日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**「反欺诈供应商 Sift 的角色」** Sift 是 Anthropic 接入的外部反欺诈服务商，用于检测虚假账户与欺诈行为；按用途，它只需要风险判断所需的数据，而不需要用户的聊天标题。Anthropic 此次在支持页面承认误传之前，已有用户通过检查 Claude 桌面版本机缓存的请求记录，发现这些数据被发送到伪装成 anthropic.com 子域的端点。

**「影响与应对」** Tom&\#x27;s Hardware 报道称，这类遥测对包括 Enterprise 在内的所有套餐都没有豁免，因此使用 Claude 网页版、桌面版或 Claude Code 的企业团队无法通过现有套餐或合同设置阻止聊天标题随请求发出，只能等待 Anthropic 修复，并依赖 Sift 从系统中删除已收到的数据。移动端用户则需要将应用升级到 1.260709 或更高版本。

**「社区讨论」** 有用户认为发送明文私聊标题（包括健康查询）无法辩护，并担心 Claude Code 二进制文件中也存在类似行为。一名自称曾在 Sift 任职的评论者解释，Sift 通常按客户设定的阈值标记欺诈并触发额外验证，试图说明这类数据的用途，而非为事件辩护。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tomshardware.com/tech-industry/cyber-security/claude-desktop-sent-plaintext-chat-titles-to-third-party-tracker-sift-through-a-cloaked-subdomain-telemetry-included-hardware-details-timestamps-and-chat-urls-with-zero-exemptions-for-enterprise-customers">Claude Desktop sent plaintext chat titles to third-party tracker Sift ...</a></li>

</ul>
</details>

**标签**: `#privacy`, `#telemetry`, `#anthropic-claude`, `#security`, `#data-tracking`

---

<a id="item-tech-news-3"></a>
### [Grok 5 发布：1.8 万亿参数循环 Transformer](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

SpaceX Super Intelligence（原 SpaceXSI）发布 Grok 5，称其为 1.8 万亿参数的循环 Transformer，使用 100 万亿 token 训练。公司称这是首个使用新 C++ 训练栈的模型，在 22 万块 NVIDIA GPU 上训练 11 天；训练期间 GB300 NVL72 机架的中位功耗达到额定 136 千瓦的 86%。公司内部基准宣称其在 SpaceX 和特斯拉的真实工程任务上超过所有公开模型，但 Artificial Analysis 给出 60 分，与 Gemini 4 Neon 持平，低于 OpenAI 和 Anthropic 的最佳模型，比 Grok 4.7 高 25 分。Simon Willison 称已在 Grok Build 中获得 Grok 5 beta 访问并用其生成 SVG，但公告中的架构、训练和基准数字主要来自厂商自述，尚待独立验证。

hackernews · jdoliner · 12月31日 20:43 · [社区讨论](https://news.ycombinator.com/item?id=51138528)

**「背景」** Grok 5 接替 Grok 4.7，是 SpaceX Super Intelligence（前身为 SpaceXSI）推出的新一代模型。公告所称的 looped transformer 指循环复用网络层以增加有效深度的架构，与通常每层使用独立参数的 transformer 不同；此次公告未说明其具体循环方式或层数。

**「对开发者的实际影响」** 对正在评估前沿模型的开发者来说，Artificial Analysis 的第三方评测定位于与 Gemini 4 Neon 同档（智能指数 60，仍落后于 OpenAI 与 Anthropic 的最强模型），而据该评测，Grok 5 的智能指数比 Grok 4.7 高 20–26 分，单任务成本却低 52–89%，因此它更适合作为兼顾性价比的备选，而非性能最高的选项。目前该模型只在 Grok Build 中提供有限 beta 访问，公布的参数和训练细节尚未被独立验证。

**「社区讨论」** 有评论者认为，公告披露的 1.8 万亿参数、100 万亿 token 以及训练栈细节在前沿闭源实验室中并不常见，并称其中对 RL 栈灵活性和瓶颈的改进切中要害（programjames）。另一名评论者 GodelNumbering 注意到“Training Speed Over Time”图表声称 Grok 5 的训练速度比 8 个月前的 Grok 4.5（1.5 万亿参数）快约 20 倍，认为这可能意味着资源充足的机构都能更快地从零训练模型；这属于对厂商图表的解读，不是独立验证的结果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://spacexsi.com/news/grok-5">Introducing Grok 5 | SpaceX Super Intelligence</a></li>
<li><a href="https://artificialanalysis.ai/articles/grok-5">Grok 5 scores 60 on the Artificial Analysis Intelligence ...</a></li>
<li><a href="https://aiweekly.co/alerts/grok-5-hits-60-on-aa-intelligence-index-behind-openai-anthropic">Grok 5 hits 60 on AA Intelligence Index, behind OpenAI, Anthropic</a></li>

</ul>
</details>

**标签**: `#Grok 5`, `#large language models`, `#transformer architecture`, `#AI training`, `#model release`

---

<a id="item-tech-news-4"></a>
### [报告称 ChatGPT 桌面版关闭隐私开关仍上传代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 7.0/10

Mooth 12 月 31 日的报告称，ChatGPT 桌面版在关闭训练和遥测开关后，仍会以明文上传本地仓库的代码改动，单次最多 1 MiB；在 macOS 版 26.1218.102019 上仅发送“hi”也会触发。报告基于反编译和虚拟机抓包，称上传事件名为 codex\_turn\_diff\_event，内容包含未提交改动及未被 .gitignore 排除的未跟踪文件，且不进行敏感信息过滤，作者因此建议敏感仓库改用命令行版。OpenAI 方面（Tibo）回应称，6 月发布的一个 Codex 应用 bug 会导致回合结束后发送本地代码改动，但若用户在 Codex 中关闭训练，服务端会强制执行不使用数据训练，并确认本次事件中也得到遵守。

hackernews · ff00rr · 12月31日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51133672)

**「背景」** 据提交到 OpenAI Codex 仓库的 issue 描述，这一行为并非首次出现：11 月的一份独立 Codex 审计已发现存在 Git diff 相关的分析事件，报告者随后在全新隔离安装的桌面版上复现，以确认当前版本仍会上传改动对比（tool-2-1）。同时，帖子中引述的 OpenAI 员工回应称，该上传行为源自 6 月随 Codex 应用发布的一个 bug，并强调训练开关是在服务端强制执行的、与客户端发送内容无关。

**「影响与应对」** 对在敏感仓库中使用 ChatGPT 桌面版的开发者而言，未提交改动以及未被 .gitignore 排除的文件（包括 .env.local 等可能存放密钥的未跟踪文件）在关闭训练和遥测开关后仍可能被上传，且没有敏感信息过滤，因此不能把这两个开关当作阻止代码外传的边界。受影响的团队应检查相关仓库，轮换可能暴露在这些文件中的凭据，并在修复前避免用该应用打开敏感工作区。

**「社区讨论」** 有评论者强调，报告所述上传还包含 .gitignore 之外的未跟踪文件，且不做文件名过滤或密钥脱敏，认为问题严重；也有人追问为何类似问题似乎集中出现在桌面应用而 CLI 编码代理未受影响，以及 CLI 是否本质上更安全。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/openai/codex/issues/71902">Codex Desktop sends raw Git diffs to analytics with ... - GitHub</a></li>
<li><a href="https://enjoy.dev/blog/codex-uploaded-local-code/">Did Codex upload your code? What ChatGPT’s desktop app sent ...</a></li>

</ul>
</details>

**标签**: `#AI coding tools`, `#privacy`, `#security`, `#OpenAI`, `#developer tools`

---

<a id="item-tech-news-5"></a>
### [Brendan Gregg 谈 LLM 性能优化的提示词写法](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 7.0/10

Brendan Gregg 发表《Performance Prompts》一文，面向使用大语言模型和代理进行性能优化的开发者给出提示词建议。现有材料未包含文章正文，分析摘要仅将其概括为实践导向的提示建议，而非新的工具发布或实测结果，具体技巧仍需以原文为准。

hackernews · mfrw · 12月31日 12:15 · [社区讨论](https://news.ycombinator.com/item?id=51131787)

**「背景」** Brendan Gregg 将 AI 提示、技能和代理驱动的性能工作视为继“性能数学”（1960 年代至 2000 年代）和“性能工具”（2000 年代至 2020 年代）之后的第三个性能工程阶段。他在相关演讲和文章中分享了用于代码分析、基准测试、系统指标和 CPU 分析的性能提示，并强调应先用生产环境剖析数据确定优化重点，再让编码代理修改代码。

**「影响」** 如果提示要求代理找出固定数量的优化点，它在证据不足时可能编造候选；因此使用者应提供真实剖析数据，并允许只报告少量或零个可靠结果。

**「社区讨论」** stiglitz 认为，“找出 10 个可优化点”这类配额会迫使代理在只有少数真实机会时补出可信但无效的条目；musjleman 也表示，对已经较快的原生代码，笼统让模型剖析收效有限。TheMrZZ 则称代理已能在未被指示时自行运行 CPU 剖析，但仍不可靠；jcalabro 强调提供正确数据是代理做好性能工作的前提。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.brendangregg.com/blog/2026-12-29/performance-prompts.html">Performance Prompts - brendangregg.com</a></li>
<li><a href="https://intelligentartifact.com/posts/performance-prompts/">Performance Prompts — Brendan Gregg | Intelligent Artifact</a></li>
<li><a href="https://www.usenix.org/conference/srecon26emea/presentation/plenary-gregg">Performance Prompts | USENIX</a></li>

</ul>
</details>

**标签**: `#LLM agents`, `#performance optimization`, `#profiling`, `#prompt engineering`, `#developer tools`

---

<a id="item-tech-news-6"></a>
### [unkernel 将 Linux 内核编译为 WebAssembly](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 7.0/10

由 Nitro、H3 和 UnJS 的创建者 Pooya Parsa 发起的开源项目 unkernel，将真实的 Linux 内核编译为 WebAssembly，并由内核直接处理系统调用，而不像 v86 那样模拟整台计算机。该项目于 2026 年 11 月发布，目前相关开发活动已相当活跃，但这篇介绍没有给出基准测试或架构细节。配套的 unkernel-rs 通过 Wasmtime 运行 Linux 7.x 微型虚拟机；Simon Willison 用 uv 命令得到的 uname 输出显示系统为 Linux 7.3.4+、架构为 aarch64。他还指出，unkernel 在浏览器中运行良好，并可能成为服务端代码的沙箱；Steve Faulkner 的 computerplease 已在 Cloudflare Durable Objects 中用它来运行成本极低的完整 Linux 机器。

rss · Simon Willison · 12月31日 23:47

**「背景」** 常见的 WebAssembly 沙箱通常让程序运行在模拟 CPU 上，由运行时响应系统调用，因此只能覆盖运行时自身实现的 Linux 接口（tool-2-1）。unkernel 走的是另一条路线：它把 Linux 内核直接编译为 WebAssembly，用户程序运行在用 Zig 编写并链接进内核的 aarch64 CPU 模拟器 kwemu 上，内存管理直接使用内核自身的页表；项目文档称其不到一秒即可启动到 shell（tool-2-3、tool-2-2）。

**「影响」** 对于需要隔离服务端代码的开发者，unkernel 提供了一条可直接尝试的路径：使用 Wasmtime 承载 Linux 7.x 微型虚拟机，并通过 unkernel-rs 的 Python 包调用；但在把它当作安全沙箱之前，仍需自行验证性能和依赖条件，因为现有介绍没有提供基准测试或架构细节。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/pithings/unkernel">GitHub - pithings/unkernel: A real Linux kernel, compiled to ...</a></li>
<li><a href="https://unkernel.dev/">! unkernel</a></li>
<li><a href="https://docs.unkernel.dev/">Introduction - unkernel</a></li>

</ul>
</details>

**标签**: `#WebAssembly`, `#Linux kernel`, `#sandboxing`, `#open source`

---

<a id="item-tech-news-7"></a>
### [ReconX 称逾 2000 网站植入 iPhone 零点击攻击工具](https://reconx.io/research/darksword-iphone-hack-infected-websites) ⭐️ 7.0/10

安全研究机构 ReconX 声称，截至 12 月 30 日已在超过 2000 个网站发现 DarkSword、Coruna 等针对 iPhone 的攻击工具，其中 500 多个网站属于公共机构、银行、学校、医院、企业和媒体。ReconX 称这些工具无需用户点击或下载，iOS 18.4 至 18.7.2 设备访问被感染网页后可能遭 DarkSword 攻击，攻击者可读取信息、已存密码和加密钱包。该机构还称攻击者正针对 iOS 26，并曾在 26.0.0 上成功；但现有条目仅来自 Telegram 的二手摘要，未提供利用链、补丁状态、检测指标或独立验证，因此相关说法应视为尚未核实的研究机构声明。

telegram · zaihuapd · 12月31日 07:55

**「背景」** DarkSword 和 Coruna 都是 iPhone 漏洞利用工具包：Coruna 覆盖 iOS 13 至 17.2.1，DarkSword 覆盖 iOS 18.4 至 18.7.2，可串联多个软件漏洞从浏览器逃逸并深入 iOS 系统。此类工具通常借助被入侵或恶意网站投放，设备访问页面即可能触发利用链。

**「影响与不确定性」** 由于公开摘要未说明补丁状态或检测指标，使用 iOS 18.4 至 18.7.2 的用户和相关机构目前无法据此判断是否访问过受影响网站或评估暴露范围；安全团队需等待原始报告或独立验证后再采取针对性处置。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://reconx.io/research/darksword-iphone-hack-infected-websites">DarkSword iPhone hack: how it works, which sites carry it</a></li>
<li><a href="https://cybersecuritynews.com/coruna-and-darksword/">Coruna and DarkSword Exploit Kits Can Fully Compromise ...</a></li>

</ul>
</details>

**标签**: `#iPhone安全`, `#水坑攻击`, `#iOS漏洞`, `#网络安全`, `#零点击攻击`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [大厂中的道德迷宫与组织真实激励](https://seangoedecke.com/moral-mazes/) ⭐️ 7.0/10

rss · Sean Goedecke · 1月1日 00:00

**「背景」** 罗伯特·杰克尔的《道德迷宫》考察 20 世纪 80 年代大型企业管理者的实际行为与心理，而不是企业宣称的伦理规范。作者认为，这种组织社会学视角对今天的科技公司工程师依然适用。

**「方案」** 作者主张与其从“企业应该如何”出发，不如研究公司实际按什么机制运转。他总结的首要规则是“做经理想要的事”：工程师不应只问工作是否良善、是否符合公司价值观，而应问经理及其上级因什么被奖励，自己的工作如何与之相连，以及经理是否能看清这种联系。杰克尔描述的下级既有支持上级、避免让上级措手不及的义务，也以此换取上级的保护；越级或公开顶撞则可能被抛弃。层级中还常见“细节下推、功劳上收”：模糊指令既把决策权交给一线，也把失败风险下推，因此经理常期待资深工程师在技术不确定时自行拍板并吸收风险。作者还指出，经理会把无意义的工作包装成“重点”，而熟悉“公司话”的人明白这是心照不宣的礼貌虚构，因而不会觉得自己在欺骗；经理也据此判断谁令人“舒适”、可信、能协作。作者不同意把这种动态视为无可逃脱的总括性力量，认为大型协作中的迷宫虽无法根除，却可以被减轻，甚至在 AI 代理群体中也会出现等级、施压与冲突。

**「启示」** 理解大型科技公司的真实激励、风险分配与沟通惯例，比套用正式伦理更能解释管理者行为；但迷宫是超大规模协作的伴生物，应尽量减轻而非幻想消除。

**标签**: `#organizational dynamics`, `#big tech`, `#career advice`, `#sociology of work`, `#management`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [特朗普签署法案 禁止中国关联汽车在美销售至少至 2042 年](https://www.reuters.com/world/us/trump-signs-legislation-ban-chinese-cars-through-least-2042-2026-12-31/) ⭐️ 8.0/10

美国总统特朗普于 12 月 30 日签署一项由国会通过的法案，以国家安全和就业为由，禁止与中国有关联的汽车及相关软件、车联网硬件进口、制造和在美销售，禁令至少持续至 2042 年。法案还规定对违规行为处以民事罚款，美国商务部可将禁令无限期延长，针对中国重型卡车和巴士的禁令则将在 2032 年前生效。

telegram · zaihuapd · 12月31日 07:18

**「背景」** 该法案名为《网联汽车安全法》（Connected Vehicle Security Act），由美国共和、民主两党共同支持，并在 12 月经国会通过。

**「影响」** 该法律把中国车企挡在美国市场之外，并以保护美国汽车业免受低价电动车冲击为由，使美国车企在电动车领域少了一个中国竞争者。

<details><summary>参考链接</summary>
<ul>
<li>Trump signs legislation to ban Chinese cars from US market</li>
<li>Trump signs bill banning Chinese autos from US for at least 15 years, handing a win to US automakers</li>
<li><a href="https://www.theguardian.com/world/2026/dec/31/us-bans-chinese-car-sales-until-at-least-2042-trump-signs-bill">Trump signs bill banning Chinese car sales in US until at least 2042</a></li>
<li><a href="https://edition.cnn.com/2026/12/31/business/trump-china-car-ban-hnk">Trump signs law banning Chinese cars from US for 15 years</a></li>

</ul>
</details>

**标签**: `#trade policy`, `#US-China relations`, `#automotive industry`, `#regulation`, `#national security`

---