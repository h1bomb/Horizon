---
layout: default
title: "Horizon Summary: 2026-12-23 (ZH)"
date: 2026-12-23
lang: zh
---

> 从 41 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [SGLang v1.0.1 发布：新增多模型与推理优化](#item-tech-news-1) ⭐️ 8.0/10
2. [Samba 修复 CVSS 9.8 分匿名内存泄露漏洞](#item-tech-news-2) ⭐️ 8.0/10
3. [OpenWrt 25.12.7 修复 uhttpd 未登录 root 命令执行漏洞](#item-tech-news-3) ⭐️ 8.0/10
4. [Mistral 推出 Discovery 科学前沿 AI 合作计划](#item-tech-news-4) ⭐️ 7.0/10
5. [Aurora 发布 Beta：为 Apple Silicon M1 至 M6 提供 Linux 支持](#item-tech-news-5) ⭐️ 7.0/10
6. [Anthropic 公开 crypto-notes：Claude 探索密码学可验证下界](#item-tech-news-6) ⭐️ 7.0/10
7. [Git 2.98 发布：提速大型仓库推送并为 3.0 铺路](#item-tech-news-7) ⭐️ 7.0/10
8. [MiniMax 联手四家国产 EDA，M4 完成百万门级设计](#item-tech-news-8) ⭐️ 7.0/10

**财经新闻**
1. [美国国会通过《死亡押注法案》，禁止预测市场押注死亡与战争](#item-finance-news-1) ⭐️ 7.0/10
2. [标普下调英伟达长期信用评级至 AA-，展望负面](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [SGLang v1.0.1 发布：新增多模型与推理优化](https://github.com/sgl-project/sglang/releases/tag/v1.0.1) ⭐️ 8.0/10

SGLang 发布 v1.0.1，该版本包含来自 485 名贡献者的 2256 个 PR，新增对 Qwen4-35B-A3B、Mistral-Large-4、腾讯 Hy4/Hy4-flash、NVIDIA Nemotron 3.5 系列等 LLM/VLM 的支持，并覆盖扩散模型、VLA 与重排模型。发布说明称，新增的 --training-free-loop 可在不重新训练的情况下重复运行模型中间层，使 gpt-oss-20b 在低推理强度下于 AIME 2025 提升 7.6 分、推理 token 增加约 40%；--quantization nvfp4\_online 可对 BF16/FP8 稠密模型在线以 NVFP4 提供服务，使 Qwen3.6-27B 在单块 B300 上解码快 1.8 倍、显存占用从 51 GB 降至 19 GB。该版本要求 PyTorch 2.15 和 CUDA 13.4，安装时需加入 cu134 的额外索引；Docker Hub 布局也改为各平台独立仓库，nightly 构建不再与正式版本混放。

github · Fridge003 · 12月22日 05:08

**「背景」** SGLang 是开源的大模型推理与服务框架，用户通常通过 pip 安装，或按硬件平台拉取 Docker 镜像来部署模型。v1.0.1 将运行环境基线推进到 PyTorch 2.15 与 CUDA 13.4，并把原先混合存放的 Docker 镜像按平台以及 nightly、正式版本拆分。

**「升级影响」** 部署方升级前需将运行环境切换至 PyTorch 2.15 与 CUDA 13.4，并调整安装命令中的 cu134 索引源；依赖原有 Docker 镜像路径的脚本也需按平台改用独立仓库，AMD 用户应迁移至 lmsysorg/sglang-rocm，nightly 构建则使用对应的 -nightly 仓库。

**标签**: `#LLM inference`, `#open source`, `#model support`, `#release notes`, `#AI infrastructure`

---

<a id="item-tech-news-2"></a>
### [Samba 修复 CVSS 9.8 分匿名内存泄露漏洞](https://www.samba.org/samba/security/CVE-2026-125632.html) ⭐️ 8.0/10

Samba 发布 4.25.4、4.24.11 和 4.23.15 版本，修复编号为 CVE-2026-125632 的漏洞，该漏洞影响 3.4.0 以来的所有版本，CVSS 评分为 9.8。攻击者无需认证，每次请求最多可读取 8 KiB 服务器内存，从而窃取密码哈希，甚至接管域控制器。官方提示，更新前已泄露的密码在打补丁后依然有效，疑似遭攻击的管理员应更换相关密码；配置“restrict anonymous = 2”只能阻止匿名攻击，无法替代升级。

telegram · zaihuapd · 12月22日 06:31

**「背景」** Samba 的 svcctl 是远程服务控制接口；Samba 安全公告说明，自 4.16.0 起该接口由以 root 身份运行的 rpcd\_classic 进程提供，并与 srvsvc、wkssvc 等多个服务共用同一进程。该漏洞的入口是此接口中的 QueryServiceStatusEx 处理程序，匿名客户端无需认证即可调用，从而可能读取这一高权限共享进程的内存。

**「实际影响」** 对运行受影响版本的管理员来说，安装补丁不会让已经泄露的密码失效：Samba 建议在怀疑遭到攻击时更换相关密码，而设置“restrict anonymous = 2”只能阻止匿名攻击。应优先升级到 4.25.4、4.24.11 或 4.23.15，优先处理域控制器以及可从不可信网络访问的服务器，并轮换可能已经泄露的凭据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.samba.org/samba/security/CVE-2026-125632.html">Samba - Security Announcement Archive</a></li>
<li><a href="https://metascan.ru/blog/cve-2026-125632-samba-rpc">CVE - 2026 - 125632 — раскрытие памяти Samba через... | METASCAN</a></li>
<li><a href="https://metascan.ru/blog/cve-2026-125632-samba-rpc">CVE - 2026 - 125632 — раскрытие памяти Samba через... | METASCAN</a></li>

</ul>
</details>

**标签**: `#Samba`, `#security vulnerability`, `#CVE-2026-125632`, `#credential theft`, `#domain controller`

---

<a id="item-tech-news-3"></a>
### [OpenWrt 25.12.7 修复 uhttpd 未登录 root 命令执行漏洞](https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html) ⭐️ 8.0/10

OpenWrt 发布 25.12.7，修复 uhttpd 中一个 CVSS 评分为 9.8 的漏洞：能够访问路由器网页界面的人无需登录，就能以 root 身份执行命令。项目称相关代码可追溯至 2013 年，所有带有 uhttpd-mod-ubus 的版本均受影响。攻击者必须处于可访问网页界面的网络，因为默认防火墙不允许从互联网访问该服务；目前 root 执行仅在一个构建上得到演示。已停止支持的 24.10 没有专门修复。

telegram · zaihuapd · 12月22日 11:40

**「背景」** uhttpd 是 OpenWrt 默认启用的 Web 服务器，LuCI 管理界面通过其 /ubus JSON-RPC 端点与路由器系统交互。根据 25.12.7 发行说明，该端点 list 方法的堆损坏问题由报告者在 25.12.6 上演示为可以 root 身份执行命令；该版本同时修复了 dnsmasq、odhcpd、busybox、hostapd 和 procd 等默认启用组件中的漏洞。

**「影响」** 使用 uhttpd-mod-ubus 的管理员应升级到 25.12.7；仍在运行 24.10 的用户不会获得专门修复，在完成迁移前应限制哪些网络可以访问路由器网页界面。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openwrt.org/releases/25.12/notes-25.12.7">[ OpenWrt Wiki] OpenWrt 25 . 12 . 7 - Service Release - 21. December...</a></li>
<li><a href="https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html">OpenWrt Patches 13-Year-Old Router Web Interface Flaw That Can...</a></li>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/21/1">oss-security - OpenWRT : uhttpd pre-auth RCE etc. prior to 25 . 12 . 7</a></li>

</ul>
</details>

**标签**: `#OpenWrt`, `#security vulnerability`, `#routers`, `#uhttpd`, `#remote code execution`

---

<a id="item-tech-news-4"></a>
### [Mistral 推出 Discovery 科学前沿 AI 合作计划](https://mistral.ai/news/mistral-discovery/) ⭐️ 7.0/10

Mistral 宣布推出面向科学家的 Mistral Discovery 计划，通过与 CNRS、INRIA、多所大学、CERN、ASML 和三星合作，为科学和工业研究搭建新工具，并让合作方最难的问题反哺其研究。公告将该计划定位为把前沿 AI 交到科学家手中，但现有材料没有给出具体模型、研究案例、工具交付时间或访问条件，因此目前只能确认合作方向和伙伴名单，尚不能确认已有可用的科学发现成果。

hackernews · notfried · 12月22日 15:58 · [社区讨论](https://news.ycombinator.com/item?id=51008586)

**「背景」** Mistral 将 Discovery 定位为一个新的研究团队，目标是借助开放、主权和前沿 AI 模型推进科学发现。可对照的产业合作模式是 OpenAI 的 Voyager 项目，该项目同样向企业和研究人员提供前沿 AI 能力，用于攻关长期难题。

**「影响」** 对有意参与的科研机构和企业实验室而言，现阶段可确定的只是合作框架；在工具名称、访问方式、许可条件和发布时间公布前，还无法据此安排采用或评估。

**「社区讨论」** 有评论者将该项目与 OpenAI 的 Voyager 计划相比较，认为两者模式相近，差别可能主要在公众信任。另有用户称正在测试新的 Mistral nano，将其视为 Qwen 之外的近似开放权重替代，并看重 Mistral 不隶属美中两大阵营的定位。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://mistral.ai/news/mistral-discovery/">Mistral Discovery : Open Science Research Team | Mistral</a></li>
<li><a href="https://openai.com/index/voyager/">Introducing OpenAI Voyager | OpenAI</a></li>

</ul>
</details>

**标签**: `#Mistral AI`, `#AI for Science`, `#Open-Weight LLMs`, `#Research Partnerships`, `#Small Language Models`

---

<a id="item-tech-news-5"></a>
### [Aurora 发布 Beta：为 Apple Silicon M1 至 M6 提供 Linux 支持](https://aurorasilicon.org/) ⭐️ 7.0/10

Aurora 发布 Beta 版，为 Apple Silicon 的 M1 至 M6 机型提供 Linux 支持；原始来源只有一个指向项目博客的链接，没有给出内核、驱动或安装方式等技术细节。评论者报告称，他们已在 M1 Air、M4 Air 和 M5 Max MacBook Pro 上运行 alpha 版数月，认为整体运行快速、电池表现和深度睡眠都正常，不过 M3 机型的游戏性能仍待优化。另一位评论者称，自己在一台 M6 Mac Mini 上使用了一到两周，过程并非毫无问题，但显示和 GPU 相关修复的进展很快。

hackernews · jgoyvaerts · 12月22日 13:38 · [社区讨论](https://news.ycombinator.com/item?id=51006486)

**「背景」** 在 Apple Silicon Mac 上原生运行 Linux 长期依赖 Asahi Linux 等社区项目对内核和硬件驱动的移植。Aurora Silicon 是在这一基础上发展的项目，提供可让 Linux 与 macOS 并列安装的原生安装器，并适配显示、扬声器、Wi-Fi 等硬件。

**「影响」** 由于这些信息只来自 Beta 公告和早期用户的个人体验，希望在新款 Mac 上安装 Linux 的用户可以先参考具体机型上的实际报告，再决定是否尝试；评论者明确提到 M3 机型的游戏体验尚不理想，M6 上的使用也并非完全顺利。

**「社区讨论」** 评论中的争议集中在技术路线上：一位用户称该项目基于 Omarchy，因此不愿尝试，并打算等待其他分支提供 M5 支持；另一位评论者则肯定 Omarchy 提高了硬件支持方面的门槛，同时认为 Asahi Linux 拒绝使用 LLM 代码的立场使其落后。这些都属于评论者个人的观点。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.macrumors.com/2026/12/22/linux-beta-supports-macbook-neo-and-m6/">New Linux Beta Supports MacBook Neo and M 6 Macs - MacRumors</a></li>

</ul>
</details>

**标签**: `#Linux`, `#Apple Silicon`, `#open source`, `#hardware support`, `#beta release`

---

<a id="item-tech-news-6"></a>
### [Anthropic 公开 crypto-notes：Claude 探索密码学可验证下界](https://github.com/anthropics/crypto-notes) ⭐️ 7.0/10

Anthropic 在 GitHub 公开了 crypto-notes 仓库，收录 Claude 尝试为密码学函数寻找可验证下界的研究笔记。其中一则定理陈述称，对某个 c &gt; 0 和所有足够大的 n，存在一种使用需 n 个门、破解需超过 n\(log n\)^c 个门的公钥加密方案。仓库同时明确说明，该示例对实际密码学而言仍然太弱；这些材料是研究笔记，而非可直接使用的密码方案。

hackernews · madars · 12月22日 19:56 · [社区讨论](https://news.ycombinator.com/item?id=51012335)

**「背景」** 该仓库的说明称，其中收录的是密码学研究相关的粗略笔记和正在形成的想法，按“原样”提供且不作任何保证（tool-1-1）。据外部报道，Anthropic 于 2026 年 12 月 22 日直接公开了这批 Claude 撰写的 222 篇密码学研究笔记，并未同时发布公司公告或博客文章（tool-1-2）。

**「影响」** 对密码学与 AI 辅助研究感兴趣的读者，该仓库提供了可审阅 Claude 推导过程和局限的文本材料；但其中的弱示例不能作为实际加密方案的安全性依据，也不应被用于评估或部署生产密码系统。

**「社区讨论」** 评论区的补充主要集中在索引工具上：madars 表示仓库附带的索引 Markdown 过于简略，遂用 Gemini 建立了一个包含全文的可搜索索引；alexcarterhq 则发布了覆盖 221 条笔记中 187 条的摘要与排序页面。另有评论者 htrp 询问 Claude 是否会拒绝总结该项目。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/anthropics/crypto-notes">GitHub - anthropics/ crypto - notes · GitHub</a></li>
<li><a href="https://news.bitcoin.com/market-updates/anthropics-claude-ignites-bitcoin-and-zcash-rally-with-quantum-research/">Anthropic ’s Claude Ignites Bitcoin and Zcash Rally With Quantum...</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#AI research`, `#Claude`, `#formal verification`, `#lower bounds`

---

<a id="item-tech-news-7"></a>
### [Git 2.98 发布：提速大型仓库推送并为 3.0 铺路](https://blog.github.com/open-source/git/highlights-from-git-2-98/) ⭐️ 7.0/10

Git 2.98 已发布，改进了向大型仓库推送的速度，也改善了通过 alternates 共享对象存储的仓库的性能；该版本包含 707 个非合并提交，并在 git history 中新增了 squash 子命令。版本号从 2.56.1 直接到 2.98，被定位为 Git 3.0 临近的信号。按现行计划，2.99 之后将推出 3.0：新仓库默认改用 SHA-256 和 reftable，从源码构建 Git 需要 Rust 工具链，但具体时间尚未确定。这些 3.0 相关内容属于计划安排；2.98 中实际可用的改进是上述推送与 alternates 性能优化及 git history squash。

telegram · zaihuapd · 12月22日 05:53

**「版本号跳号与 Git 3.0 计划」** Git 采用 2.x 系列的次版本号递增方式，向下一个计划中的大版本推进。据 citforum.ru 报道，本次版本号从 2.56 直接跳至 2.98，意在强调 Git 3.0 临近，按现有计划 2.99 之后才会发布 3.0。

**「对使用者的影响」** 如果后续按计划进入 3.0，依赖 SHA-1 哈希或 files 后端假设的脚本与工具需要考虑兼容性；自行从源码构建 Git 的人员则需准备 Rust 工具链。由于这些默认值变更和依赖要求尚未落地，当前应把它们作为规划信息，而非 2.98 已具备的行为。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.github.com/open-source/git/highlights-from-git-2-98/">Highlights from Git 2 . 98 - The GitHub Blog</a></li>
<li><a href="https://citforum.ru/news/49708/">Git 2 . 98 ускорил push в крупных репозиториях и добавил git ...</a></li>

</ul>
</details>

**标签**: `#Git`, `#release`, `#open source`, `#performance`, `#SHA-256`

---

<a id="item-tech-news-8"></a>
### [MiniMax 联手四家国产 EDA，M4 完成百万门级设计](https://mp.weixin.qq.com/s/L3OVsCe4ocYAH7yqVM5isg) ⭐️ 7.0/10

12 月 22 日，MiniMax 宣布与四家国产 EDA 企业达成战略合作：与华大九天研发芯片设计智能体，与概伦电子、鸿芯微纳分别推进模拟和数字芯片设计，并与芯和半导体探索封装方案。MiniMax 称，其 M4 模型已调用七款国产 EDA 工具，完成百万门级加速器从 RTL 到 55 nm 版图的设计，并通过 FPGA 验证。不过，这些结果来自企业公告，尚未经过流片签核或独立验证，具体技术细节也有限。

telegram · zaihuapd · 12月22日 10:15

**「背景：EDA 流程与流片签核」** EDA 工具链通常要串联 RTL 综合、布局布线、物理验证等多个环节，由多个工具配合完成设计；“流片签核”指设计满足代工厂工艺规则检查（如 DRC/LVS 等）后交付制造，与在 FPGA 上做功能验证不是一回事。据 IT 之家报道，该加速器基于 55 nm CMOS 工艺，集成约 427.5 万个逻辑门，版图面积为 12.05 平方毫米，并在两类 FPGA 平台上通过了 4920 万组测试激励验证。

**「对设计团队的影响」** 该公告为芯片团队在国产 EDA 工具链中试用 AI 智能体提供了合作入口，但 M4 的流程结果目前不能替代流片签核；团队若要采纳，仍需自行验证工具链兼容性、设计正确性和工艺适配情况。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ithome.com/1/045/673.htm">MiniMax 与四家 国 产 EDA ...</a></li>

</ul>
</details>

**标签**: `#AI for EDA`, `#芯片设计自动化`, `#大模型应用`, `#国产EDA`, `#半导体`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美国国会通过《死亡押注法案》，禁止预测市场押注死亡与战争](https://www.bbc.co.uk/news/articles/c6y88941pj2vo) ⭐️ 7.0/10

美国国会于 12 月 21 日通过《Death Bets Act》，禁止 Kalshi、Polymarket 等受美国商品期货交易委员会（CFTC）监管的预测市场提供与死亡、恐怖主义、暗杀、战争及美军行动相关的押注合约。该法直接禁止上述类别合约，而 CFTC 目前只能以违背公共利益为由叫停相关押注。

telegram · zaihuapd · 12月22日 10:32

**「背景」** 该法案编号为 S.4035，参议院已于 2026 年 11 月 19 日以口头表决方式通过，随后在 12 月 21 日经国会通过。法案修订《商品交易法》，不设新的刑事处罚，由美国商品期货交易委员会（CFTC）依据现有权力执行，未注册的离岸平台不在其直接管辖范围内。

**「影响」** 一旦法案签署生效，Kalshi、Polymarket 等受美国商品期货交易委员会监管的预测市场平台将不能再上线死亡、战争类押注合约，产品线受到直接限制；这些公司原本正快速扩张并面对国会审查。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://next100xgems.io/news/death-bets-act-senate-s4035-kalshi-polymarket-what-it-bans">Senate passes DEATH BETS Act : bars war and death contracts</a></li>
<li><a href="https://www.blockchainposts.com/en/blog/senate-death-bets-act-s4035-prediction-markets-schiff">Senate passes DEATH BETS Act on war and... | Blockchain Posts</a></li>
<li><a href="https://bex.co/blog/2026/03/16/polymarket-kalshi-20b-valuation-prediction-markets-congressional-crackdown-regulation">The $40 Billion Bet : Polymarket and Kalshi Chase Record... | bex.co</a></li>

</ul>
</details>

**标签**: `#prediction markets`, `#regulation`, `#CFTC`, `#US Congress`, `#Kalshi/Polymarket`

---

<a id="item-finance-news-2"></a>
### [标普下调英伟达长期信用评级至 AA-，展望负面](https://www.spglobal.com/ratings/en/regulatory/article/-/view/type/HTML/id/3679945) ⭐️ 7.0/10

标普全球评级 12 月 22 日将英伟达长期发行人信用评级从 AA 下调一档至 AA-，展望为负面，理由包括内部控制重大缺陷、高管监督不足和持续进行的调查。英伟达股价当日收跌 4.6%。

telegram · zaihuapd · 12月23日 01:43

**「背景」** 在标普的评级体系中，AA 代表信用质量很高、违约风险很低，仅低于最高一档 AAA；据媒体报道，英伟达还面临美国联邦和州层面的调查，涉及出口合规、管理层行为和内部控制。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.investing.com/news/stock-market-news/sp-downgrades-nvidia-by-one-notch-amid-governance-concerns-export-scrutiny-5100827">S &amp; P downgrades Nvidia by one notch amid governance concerns...</a></li>
<li><a href="https://www.tradingview.com/symbols/NASDAQ-NVDA/">Nvidia Stock Price Chart — NASDAQ:NVDA — TradingView</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#credit rating`, `#S&amp;P Global`, `#corporate governance`, `#export controls`

---