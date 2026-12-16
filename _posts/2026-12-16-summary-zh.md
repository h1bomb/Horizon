---
layout: default
title: "Horizon Summary: 2026-12-16 (ZH)"
date: 2026-12-16
lang: zh
---

> 从 42 条内容中筛选出 11 条重要资讯。

---

**科技新闻**
1. [Comma.ai 发布 OpenPilot 1.0：端到端学习版本](#item-tech-news-1) ⭐️ 8.0/10
2. [Anthropic 与 OpenAI Go SDK 导致二进制膨胀约 75 MB](#item-tech-news-2) ⭐️ 8.0/10
3. [Rtings 称发现电视固件针对其测试改变行为](#item-tech-news-3) ⭐️ 7.0/10
4. [AI 攻击工具放大企业技术债风险](#item-tech-news-4) ⭐️ 7.0/10
5. [Go 项目要求贡献者先自审代码再请求维护者评审](#item-tech-news-5) ⭐️ 7.0/10
6. [研究员未获苹果回应后公开 iOS 零日漏洞](#item-tech-news-6) ⭐️ 7.0/10
7. [用 Fly Sprites 为 Datasette Agent 提供沙箱代码执行](#item-tech-news-7) ⭐️ 7.0/10
8. [Google 向免费 Gemini Mac 用户开放后台 Computer Use](#item-tech-news-8) ⭐️ 7.0/10

**科技博客**
1. [在 MI355X 上用 vLLM 多节点分离推理扩展 Kimi K3.1 Pro](#item-tech-blog-1) ⭐️ 8.0/10

**财经新闻**
1. [英伟达 49 个交易日股价腰斩，市值蒸发约 2.9 万亿美元](#item-finance-news-1) ⭐️ 9.0/10
2. [纽约联储威廉姆斯：明年可能需进一步加息，称 AI 推高通胀](#item-finance-news-2) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Comma.ai 发布 OpenPilot 1.0：端到端学习版本](https://blog.comma.ai/openpilot1.0/) ⭐️ 8.0/10

Comma.ai 发布了 OpenPilot 1.0，这是其开源驾驶辅助平台的新版本。社区评论引用的发布内容称，该系统以 1000 万分钟人类驾驶数据进行端到端学习。由于没有可用的原始正文，具体支持车型、功能条件和独立安全验证结果未在材料中说明。

hackernews · aghuang · 12月15日 19:14 · [社区讨论](https://news.ycombinator.com/item?id=50909348)

**「背景」** openpilot 是 comma.ai 的开源驾驶辅助项目；据其发布说明，0.1 alpha 版在十年前推出，1.0 版是该版本系列历经十年后的首个正式版。此次发布定位为对车主现有车辆驾驶辅助功能的升级。

**「影响与使用注意事项」** 对于已在使用或考虑购买受支持车型设备的用户来说，1.0 发布时，NHTSA 的审查尚无公开结论；据媒体报道，该机构于 2026 年 9 月 24 日对 comma.ai 的 openpilot 后装设备启动初步评估，涉及 5 起装有该设备的车辆撞击本车道内静止或缓行车辆的事故，其中两起共造成 3 人死亡，另报告 11 人受伤。在该评估结论公布前，实际使用这类后装驾驶辅助系统仍以驾驶员全程监督为前提，购买前也需确认自己的车型在受支持列表中。

**「社区讨论」** 有长期用户称其在通勤和多次硬件迭代中带来明显体验改善，并表示只愿购买受支持车型；也有评论者质疑 1000 万分钟训练数据不足以覆盖边缘场景，并援引 NHTSA 文件担忧其安全记录。上述内容均为评论者的个人体验或主张，并非材料中经独立核实的数据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.comma.ai/openpilot1.0/">Introducing openpilot 1.0 - comma.ai blog</a></li>
<li><a href="https://electrek.co/2026/09/24/comma-ai-openpilot-nhtsa-investigation-crashes/">NHTSA investigates comma.ai’s openpilot over 5 crashes that ...</a></li>
<li><a href="https://www.hotcars.com/comma-ai-openpilot-nhtsa-investigation/">NHTSA Investigates Comma AI Openpilot After Fatal Crashes</a></li>
<li><a href="https://riviantrackr.com/news/nhtsa-comma-ai-openpilot-investigation/">NHTSA Investigates Comma AI Openpilot After Fatal Crashes</a></li>

</ul>
</details>

**标签**: `#openpilot`, `#autonomous driving`, `#open source`, `#end-to-end learning`, `#ADAS`

---

<a id="item-tech-news-2"></a>
### [Anthropic 与 OpenAI Go SDK 导致二进制膨胀约 75 MB](https://jo3-l.dev/posts/chonky-sdk/) ⭐️ 8.0/10

一位开发者的分析显示，Anthropic 和 OpenAI 的 Go SDK 会让二进制文件增大约 75 MB。OpenAI API 团队工程师 justinblat 在 Hacker News 讨论中回应称，团队在该文发布后立即通过一次提交将二进制体积缩小了 20%，并正在评估进一步精简的方案，包括可能推出仅面向 Responses API 端点的版本。这里的 20% 是 OpenAI 工程师对已提交改动的说法，后续修复仍在讨论中。

hackernews · jo3\_l · 12月15日 16:19 · [社区讨论](https://news.ycombinator.com/item?id=50906767)

**「背景」** Go 编译器默认只保留可达代码，但方法级裁剪（method pruning）依赖静态可达性分析，凡是经接口、反射或第三方库链路被引用的方法都可能被整体保留，因此一个 SDK 间接引入的包往往会连带拖进大量无关代码。openai-go 是 OpenAI 官方维护的 Go 库，Anthropic 的 Go SDK 也属同类官方客户端，二者正是本次体积膨胀的来源。

**「影响」** 对依赖官方 openai-go 的 Go 应用而言，最直接的变化来自上游：一位 OpenAI 工程师在评论中表示，团队在这篇文章发布后立即将二进制体积削减了约 20%，并正在评估进一步精简方案；使用该 SDK 的团队在升级或评估发布体积时，应确认所用版本是否已包含这些改动。

**「社区讨论」** 有开发者报告，在同时集成这两个 SDK 及其他依赖的 Go 桌面应用中，他通过处理多个会禁用方法裁剪的因素，将各平台下载体积控制在约 30 MB，并提到 html/template 与 gRPC 的 x/net 组件是相关因素之一。另有开发者主张直接调用 REST API，称自建支持七家提供商（含流式）的客户端仅增加约 0.2 MB；也有评论提到 OpenAI 的 Python 包文件过多会拖慢安装，以及其 .NET SDK 缺少推理强度等新功能。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/openai/openai-go">GitHub - openai/openai-go: The official Go library for the ...</a></li>
<li><a href="https://github.com/openai/openai-go">GitHub - openai/openai-go: The official Go library for the ...</a></li>

</ul>
</details>

**标签**: `#Go`, `#binary size`, `#SDKs`, `#dependency analysis`, `#OpenAI`

---

<a id="item-tech-news-3"></a>
### [Rtings 称发现电视固件针对其测试改变行为](https://www.youtube.com/watch?v=1Lka-hNXP74) ⭐️ 7.0/10

Rtings 表示发现电视固件中出现对其名称的引用，并似乎会在测试过程中改变行为，这引发了对消费电视评测中“跑分作弊”的担忧。评论中引用的 Rtings 更新称，LG 已于 12 月 1 日发布固件 43.22.38，该版本在播放真实内容时修复了抖动（judder），固件中的抖动功能也不再引用 RTINGS，但 SDR 亮度和白平衡功能仍保留相关引用。Rtings 表示将重新测试受影响的电视并更新评测。

hackernews · zdw · 12月16日 00:26 · [社区讨论](https://news.ycombinator.com/item?id=50912948)

**「背景」** 据 FlatpanelsHD 报道，Rtings 最初是在收到读者线索后，于一台 LG 电视固件中发现与其测试方法相关的引用，随后将反编译范围扩大到 LG、三星、TCL 和海信，并在这些品牌的固件中发现类似引用。LG 此后发布的 43.22.38 固件修复了真实内容播放时的抖动，并移除了抖动功能中的 RTINGS 引用，但 SDR 亮度和白平衡功能仍保留相关引用。

**「对消费者的影响」** 在厂商固件能够识别评测内容并切换处理路径的情况下，实验室得分未必代表日常观看表现；对已受影响的 LG 电视，消费者应等待 Rtings 的复测结果，尤其 SDR 亮度和白平衡相关功能仍引用 RTINGS，其测试成绩是否受影响尚待验证。

**「社区讨论」** 评论者争论这究竟暴露了厂商作弊，还是说明部分测试本身不切实际：bawolff 质疑要求电视识别被放大到 4K 的 480p 内容再以不同算法处理是否合理，另有评论追问为何 LG 只在识别测试视频时实现 25 帧/秒播放。也有评论担忧此类针对第三方基准的定向优化是否构成欺诈，以及还有多少指标长期被这样操纵。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://curiouscats.ai/breaking-news/rtings-finds-tv-firmware-code-referencing-its-review-tests-lg-tcl-hisense">RTINGS finds TV firmware code referencing its review tests ...</a></li>
<li><a href="https://www.flatpanelshd.com/news.php?subaction=showfull&amp;id=1797411620">TV brands caught building benchmark detection into firmware</a></li>

</ul>
</details>

**标签**: `#TV hardware`, `#benchmark cheating`, `#firmware`, `#consumer electronics`, `#hardware reviews`

---

<a id="item-tech-news-4"></a>
### [AI 攻击工具放大企业技术债风险](https://krebsonsecurity.com/2026/12/ai-attack-tools-are-making-margin-calls-on-tech-debt/) ⭐️ 7.0/10

Krebs on Security 的文章认为，AI 攻击工具正在给长期积累的技术债“追缴保证金”：组织过去遗留的系统、配置和暴露面，正被更自动化的攻击方式利用。文章的核心判断是，攻击侧的自动化在扩大攻击面并加重安全团队的响应压力，而防御侧仍需处理大量历史债务。所给材料没有提供具体工具名称、版本、实测数据或已确认的攻击事件，因此这属于趋势与风险分析，而非已独立验证的能力对比。

hackernews · notfried · 12月16日 03:26 · [社区讨论](https://news.ycombinator.com/item?id=50914441)

**「背景：技术债与自主攻击平台」** “技术债”（tech debt）是信息安全领域的常用说法，指长期积累的过时系统、未修补软件和配置缺陷等安全欠账。Krebs on Security 的这篇文章正是用这一概念解释当前自主攻击平台为何能屡屡得手。据该文及其转载摘要，近期易用的 AI 网络攻击平台大量涌现，在美国企业和政府机构引发了一连串数据泄露与服务中断，安全专家指出这些平台主要靠简化和加速入侵流程取胜，而非利用新型零日漏洞。

**「防御窗口被压缩至小时级」** 对依赖人工处置的安全团队而言，这类自主攻击框架把入侵时间线压缩到数小时量级：Cyberint 的威胁简报称，部分入侵在三小时内即取得完全控制，其中一次在 12 分钟内获得 root 权限；这意味着按“数天驻留时间”设计的检测与遏制流程需要重新校准响应时限。AI Threat Watch 追踪到 2,269 台与 ARTEX 相关的暴露服务器，组织可据此核查自身资产是否在暴露面清单中，并优先排查同类对外服务。

**「社区讨论」** Hacker News 评论者之一担心，如果 AI 工具持续扩大攻击面，五年后是否只能通过减少互联网暴露、隔离敏感系统、回到本地部署并限制 IoT 设备来维持安全；这是个人判断而非文章结论。另一位评论者报告，其所在组织曾花费大量时间处置类似事件，并认为关键问题是攻击可自动迭代而响应仍高度依赖人工；还有人推测，前沿网络安全模型多为闭源限制了自动防御研究，并质疑为何 AI 没有同步用于减少技术债。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://krebsonsecurity.com/2026/12/ai-attack-tools-are-making-margin-calls-on-tech-debt/">AI Attack Tools are Making Margin Calls on Tech Debt – Krebs ...</a></li>
<li><a href="https://cybersecuritynews.us/news/ai-attack-tools-are-making-margin-calls-on-tech-debt">AI Attack Tools are Making Margin Calls on Tech Debt</a></li>
<li><a href="https://cyberint.com/blog/threat-intelligence/threat-intelligence-brief-artex-ai-attack-framework/">Threat Intelligence Brief: ARTEX AI Attack Framework</a></li>
<li><a href="https://ai-threat.watch/aof/artex/">ARTEX : agentic offensive framework | AI Threat Watch</a></li>

</ul>
</details>

**标签**: `#AI security`, `#cybersecurity`, `#automated attacks`, `#technical debt`, `#software engineering`

---

<a id="item-tech-news-5"></a>
### [Go 项目要求贡献者先自审代码再请求维护者评审](https://go.dev/blog/llm-era) ⭐️ 7.0/10

Go 项目在其官方博客中提出，今后贡献者在请求项目维护者评审代码或缺陷报告之前，应先自行审查并充分理解自己的贡献。该要求面向向 Go 提交代码或问题报告的贡献者，强调的是作者对提交内容负责，而不是把理解代码的责任留给维护者。在 LLM 辅助编程日益普及的背景下，这一期望把作者自我审查设为请求维护者评审的前提。

hackernews · technics256 · 12月15日 14:53 · [社区讨论](https://news.ycombinator.com/item?id=50905666)

**「背景」** Go 项目的外部代码贡献通常需要经过项目维护者的代码评审才能合入，评审工作由社区维护者承担。生成式 AI 降低了产出代码补丁和问题报告的成本，也使维护者在投入评审时间前更难判断贡献者是否真正理解改动，因此项目方在官方博客中说明了作者自审这一前置要求。

**「影响」** 贡献者需要在请求评审前自行审查并理解提交内容，包括使用 AI 辅助编写的部分；这使提交前的自查成为进入维护者评审流程的条件。

**「社区讨论」** 有评论者认为该要求合理且宽松，但指出在“假定善意”的评审文化中，维护者往往要投入时间后才发现贡献质量不足；另一观点则认为方向正确却缺少强有力的执行机制，可能需要声誉系统来约束。还有评论者观察到，基础开源基础设施倾向于更严格评审或对 AI 持怀疑态度，而面向用户的应用开发则更少审查代码，担心两类实践会分化。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://go.dev/blog/llm-era">Go Contributions in the LLM Era - The Go Programming Language</a></li>

</ul>
</details>

**标签**: `#Go`, `#open source`, `#AI-assisted coding`, `#software engineering`, `#developer policy`

---

<a id="item-tech-news-6"></a>
### [研究员未获苹果回应后公开 iOS 零日漏洞](https://github.com/lostfnm/hotd0g) ⭐️ 7.0/10

安全研究员 lostfnm 在未获得苹果回应后，将其 iOS 漏洞利用代码公开在 GitHub 的 hotd0g 仓库中；他称自己没有持续追问，并认为苹果有足够资源处理漏洞赏金报告。评论者将该问题描述为应用沙箱绕过：任何已安装应用都可能在没有权限或授权的情况下读取其他应用及“照片”“文件”等苹果自带应用的数据，且据称 Lockdown Mode、卸载快捷指令或关闭 Siri 都无法缓解。相关严重性和 App Store 审核能否拦截恶意应用目前只是评论者说法，所给材料未提供独立技术验证或苹果回应。

hackernews · edent · 12月15日 16:03 · [社区讨论](https://news.ycombinator.com/item?id=50906571)

**「背景」** iOS 通过沙盒机制隔离各个应用：每个应用都运行在受限环境中，若要访问自身存储目录以外的文件，必须获得额外授权。据 MacRumors 报道，这个名为 hotd0g 的漏洞据称影响 iOS 15 至 iOS 27.3，研究者 lostfnm 表示已于 7 月 24 日向苹果提交报告，并以公开信形式在 GitHub 上发布。

**「影响与担忧」** 评论者指出，若这一沙箱绕过获得验证，任意已安装的 App 都可能无需任何权限或授权，就读取其他 App（包括苹果“照片”“文件”等自带 App）的数据，而启用 Lockdown Mode、卸载快捷指令或关闭 Siri 都无济于事，App Store 审核能否拦下这类恶意更新也不明确。这些说法来自社区评论对该披露的解读，并非已独立验证的技术结论；在此之前，iOS 依赖沙箱提供的应用间隔离对用户而言处于不确定状态。

**「社区讨论」** 评论区的争论集中在披露责任与苹果的漏洞赏金流程：lostfnm 认为持续跟进不是自己的义务，而多位评论者认为苹果资源充足、应及时响应并支付赏金。另有评论者援引 1983 年 Berkeley Unix 的 /dev/kmem 键盘记录漏洞作为公开漏洞推动修复的先例，并讨论用户可采取的有限防护。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://appleinsider.com/articles/26/12/14/hotd0g-lets-malicious-iphone-apps-break-out-of-apples-sandbox">Hotd 0 g flaw lets malicious iPhone apps escape Apple sandbox</a></li>
<li><a href="https://www.macrumors.com/">MacRumors: Apple News and Rumors</a></li>

</ul>
</details>

**标签**: `#iOS security`, `#zero-day disclosure`, `#bug bounty`, `#sandbox isolation`, `#Apple`

---

<a id="item-tech-news-7"></a>
### [用 Fly Sprites 为 Datasette Agent 提供沙箱代码执行](https://simonwillison.net/2026/Dec/15/fly-sprites-datasette-agent/) ⭐️ 7.0/10

在 Fly.io 发布 Sprites 2.0 的同一天，Simon Willison 通过视频演示了新的开源插件 datasette-agent-sandbox-sprites，为 Datasette Agent 提供基于 Sprites 2.0 的沙箱化代码执行环境。该插件是 Willison 计划中的通用 datasette-agent-sandbox 抽象的第一个后端，演示场景包括导入任意数据以及执行无法仅用 SQL 查询表达的数据清理操作。目前展示的是插件演示，而非经过独立性能或安全性评估的结果。

rss · Simon Willison · 12月15日 23:54

**「背景：Datasette Agent 的沙箱需求与 Fly Sprites」** Datasette Agent 希望支持导入任意数据、执行难以仅用 SQL 表达的数据清理等任务，这需要为它提供隔离的代码执行环境。Fly.io 的 Sprites 是面向 AI 代理的 Linux 计算环境，基于硬件隔离的 microVM，并支持持久或一次性实例以及整机检查点与恢复；Simon Willison 今年 1 月曾介绍过该产品，此次演示所用的是同日发布的 Sprites 2.0。该插件被定位为计划中的通用 datasette-agent-sandbox 抽象的第一个后端。

**「影响」** 对于使用 Datasette Agent 的开发者，该插件提供了一条把这些数据处理代码放入 Sprites 沙箱执行的路径，而不必将操作限制在 SQL 查询内。不过，通用的 datasette-agent-sandbox 抽象仍在规划中，当前集成应以这个首个后端的插件接口为准，并预期后续抽象可能带来接口调整。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://fly.io/sprites/">Sprites by Fly.io | Linux computers for agents</a></li>

</ul>
</details>

**标签**: `#Datasette Agent`, `#sandboxing`, `#code execution`, `#AI agents`, `#open source`

---

<a id="item-tech-news-8"></a>
### [Google 向免费 Gemini Mac 用户开放后台 Computer Use](https://the-decoder.com/google-opens-background-computer-use-to-free-gemini-mac-users/) ⭐️ 7.0/10

Google 宣布为 Mac 和 Windows 版 Gemini 应用推出四项免费更新。Mac 端 Computer Use 向免费账户开放，可在后台填写网页表单、比较运费报价或编辑照片，同时不妨碍用户继续使用屏幕和鼠标。Gemini 还可连接 Apple Mail、Notes、Calendar，并将笔记、CSV 或文件夹转为文档、演示文稿和网页应用。Windows 端新增 Alt+G 迷你聊天和共享窗口功能，但文件夹访问在部分区域受限，英文版 Computer Use 仅限美国、印度、日本和韩国。

telegram · zaihuapd · 12月16日 05:43

**「背景」** Mac 版 Gemini 的 Computer Use 于 11 月 19 日开始推出，最初需要订阅 Google AI，并借助后台虚拟窗口在桌面应用、本地文件和网页中完成滚动、点击、输入和填表等操作。此次更新将这一能力开放给免费账户。

**「使用影响」** 免费 Mac 用户现在可以把部分网页操作和照片编辑交给后台运行的 Gemini，但实际可用范围仍取决于所在区域：英文版 Computer Use 只在美、印、日、韩提供，文件夹访问也在部分区域受限。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ux-news.com/gemini-mac-computer-use-background-window/">Gemini Can Use Mac Apps in a Separate Background Window</a></li>
<li><a href="https://9to5google.com/2026/12/15/gemini-mac-messages-mail/">Gemini for Mac gets Messages, Mail, and other app integrations</a></li>

</ul>
</details>

**标签**: `#Google Gemini`, `#AI agents`, `#Computer Use`, `#macOS`, `#product update`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [在 MI355X 上用 vLLM 多节点分离推理扩展 Kimi K3.1 Pro](https://vllm.ai/blog/2026-12-16-kimi-k31-pro-di-mi355x) ⭐️ 8.0/10

rss · vLLM Blog · 12月16日 00:00

**「背景」** 对 Kimi K3.1 Pro 这类 2.8T 参数、1M 上下文的混合 MoE 模型，AgentX 多轮编码代理要反复重放 10 万 token 以上历史；若把 prefill 与 decode 绑在同一 8 卡 MI355X 节点，两个阶段被迫共用并行布局和 HBM，低并发浪费算力，高并发则 KV 容量不足。

**「方案」** 作者把每个 8 卡 MI355X 节点拆成独立的 prefill 或 decode 池（1P1D 至 2P3D）：prefill 统一 TP8/DCP8+EP8，decode 在低 ITL 模式用 DCP1、K=7，在吞吐模式用 DCP8、K=4，并借同 rail 的 MoRI-IO 完成分片转换。按交互性调整 P:D 比例后，2P3D c264 达 63.08M tok/$、55.2 tok/s/user，c8 达 335.3 tok/s/user；重叠交互点较单节点提升 21.9%–48.4%。为避免重算长历史，每节点约 1.8 TB 主机 DRAM 经 MoRI-UMBP 提供 c264 下 62.2% 的 prefill token；SPF 准入与负载感知路由把恢复后等待降低 66.6%、P90 TTFT 降低 11.7%。Prefill 端用序列并行并复制共享专家/潜变量以消除 TP collective，使 MegaMoE EP8 先降 9.9%，叠加 Large-M MXFP4 后 128K 基准中位耗时降 14.7%（420.0→358.1 s）；页表分桶把孤立 P-worker 吞吐提高 25.7%，ShardQ 对长冷突发增益 2.5%–4.1%。经缓冲区去重、工作区有界化与启动碎片整理，0.95 利用率下仍保留 44.73 GiB（P）/72.60 GiB（D）KV；真实权重 GSM8K 严格匹配率为 97.88%–98.33%。

**「启示」** 作者的经验是，分离推理的收益来自按阶段定制并行与 P:D 比例、用主机内存接住被逐出的 KV、并用调度路由消除重算和排队空泡，而非单个内核优化。需注意这是厂商在特定基准上的结果：全栈扫描为单次 3600 秒运行，吞吐扫描使用合成接受曲线，部分组件对比并非单变量 A/B。

**标签**: `#vLLM`, `#disaggregated inference`, `#AMD MI355X`, `#MoE`, `#KV cache`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [英伟达 49 个交易日股价腰斩，市值蒸发约 2.9 万亿美元](https://www.marketwatch.com/story/nvidias-stock-has-officially-shed-50-in-less-than-50-trading-days-we-think-it-will-be-hard-for-a-while-781ee437?mod=home_lead) ⭐️ 9.0/10

美东时间 12 月 15 日收盘，英伟达股价下跌 3.56%，报 119.22 美元。据道琼斯市场数据，该股较 10 月 6 日 239.24 美元的历史收盘高点在 49 个交易日内累计下跌 50.17%，期间市值蒸发约 2.9 万亿美元（约合 19.4 万亿元人民币），股价创 2025 年 5 月 9 日以来新低。

telegram · zaihuapd · 12月16日 01:46

**「背景」** 英伟达股价在 10 月 6 日刚创下 239.24 美元的历史收盘高点；近期芯片股整体走弱，同时华盛顿对公司的审查升温。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-15/nvidia-s-stock-swings-wildly-as-huang-scrutiny-lingers-over-firm">Nvidia Plunges 50 % From High as Huang Scrutiny... - Bloomberg</a></li>
<li><a href="https://finance.yahoo.com/markets/article/nvidia-leads-chip-stocks-lower-after-a-2-trillion-rebound-as-washington-scrutiny-builds-alphacheck-144328031.html">Nvidia leads chip stocks lower after a $ 2 trillion rebound as...</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#semiconductor stocks`, `#market selloff`, `#market capitalization`

---

<a id="item-finance-news-2"></a>
### [纽约联储威廉姆斯：明年可能需进一步加息，称 AI 推高通胀](https://www.cnbc.com/2026/12/15/rate-hikes-ai-new-york-fed-williams.html) ⭐️ 8.0/10

纽约联储主席约翰·威廉姆斯周二表示，为支持美联储的就业与物价双重目标，明年可能有必要进一步收紧货币政策；此前美联储上周刚加息 25 个基点，将基准隔夜利率上调至 4%—4.25%。他预计通胀到 2029 年将回到 2%的目标，但称 AI 热潮带来的价格压力已成为持续的通胀驱动因素，而关税和能源价格的影响最终会消退。

rss · CNBC Finance · 12月15日 20:34

**「背景」** 就在上周，美联储公开市场委员会（FOMC）刚将联邦基金利率目标区间上调 25 个基点至 4%—4.25%，并在会后预测 2027 年至少还会再加息两次。

**「影响」** 美联储下次会议定于 1 月 26-27 日，市场目前预计届时再加息 25 个基点的概率很高；若成真，与政策利率挂钩的家庭和企业借贷成本将进一步上升。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://finance.yahoo.com/news/fed-raises-rates-quarter-percentage-190348138.html">Fed raises rates , sees more hikes coming; Warsh says inflation is too...</a></li>

</ul>
</details>

**标签**: `#Federal Reserve`, `#Monetary policy`, `#Interest rates`, `#Inflation`, `#Artificial intelligence`

---