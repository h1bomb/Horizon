---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

> 从 29 条内容中筛选出 6 条重要资讯。

---

**科技新闻**
1. [Asahi Linux 7.4 进展报告：触控板与音频驱动逆向工程](#item-tech-news-1) ⭐️ 8.0/10
2. [特朗普拒签芯片出口管制法案，法案拟 2027 年 1 月 1 日自动生效](#item-tech-news-2) ⭐️ 8.0/10
3. [缩减轮数 SHA-512 碰撞攻击推进至 38 步](#item-tech-news-3) ⭐️ 7.0/10
4. [Epoch AI：英伟达 AI 芯片占全球 EUV 产能升至 6%–9%](#item-tech-news-4) ⭐️ 7.0/10
5. [SK 海力士提前量产八层 32 GB HBM4E](#item-tech-news-5) ⭐️ 7.0/10

**财经新闻**
1. [中国前 11 月工业企业利润同比增长 14.8%，电子设备利润翻倍](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Asahi Linux 7.4 进展报告：触控板与音频驱动逆向工程](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 8.0/10

Asahi Linux 发布 7.4 进展报告，介绍其面向 Apple Silicon 的驱动与逆向工程工作仍在推进。报告重点涉及触控板 Taptic Engine 的工作机制，以及音频采样率处理等技术细节。该内容是阶段性进展更新，并未宣布所有 Apple Silicon 设备已获得完整支持。

hackernews · hjun1052 · 12月27日 10:13 · [社区讨论](https://news.ycombinator.com/item?id=51072336)

**「背景」** Asahi Linux 是由社区推动的项目，通过反向工程未公开的硬件接口，让 Linux 能在 Apple Silicon 设备上运行；项目的进度报告一般随主线内核版本发布，Linux 7.4 发布后，Asahi Linux 团队继续向内核邮件列表提交补丁（tool-2-1）。据 Phoronix 报道，本轮进展包括为 Taptic Engine 加入 HID 驱动，这正是社区评论中提到的手感和触控板相关工作的前提（tool-2-3）。

**「对用户的影响」** 这些逆向工程细节主要帮助开发者理解和改进 Apple Silicon Mac 上的触控板反馈与音频路径；有评论者表示，Touch ID 支持仍是其暂缓安装 Asahi Linux 的原因，需要生物识别登录的用户目前仍需依赖长密码或等待后续支持。

**「社区讨论」** 多位评论者称赞报告对 Taptic Engine 和音频采样率逆向工程的拆解，认为其技术细节超过他们此前所见。也有用户表示在 M1 Pro 上使用 NixOS 时更偏好 Asahi，并有人因 Touch ID 尚未支持而暂缓安装；另有评论者希望了解其他 ARM Mac Linux 项目的进展对比。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://asahilinux.org/2026/12/progress-report-7-4/">Progress Report : Linux 7 . 4 - Asahi Linux</a></li>
<li><a href="https://www.phoronix.com/news/Asahi-Linux-EOY2026">Asahi Linux Ending Out 2026 With Trackpad Improvements... - Phoronix</a></li>

</ul>
</details>

**标签**: `#Asahi Linux`, `#Linux`, `#Apple Silicon`, `#reverse engineering`, `#open source`

---

<a id="item-tech-news-2"></a>
### [特朗普拒签芯片出口管制法案，法案拟 2027 年 1 月 1 日自动生效](https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d) ⭐️ 8.0/10

据该 Telegram 摘要，特朗普表示不会签署《2026 年出口管制现代化法案》，认为其“没有必要”、损害美中关系，但不会行使否决权，法案将于 2027 年 1 月 1 日自动生效；该摘要标题写“1 月 1 日”，与正文所写年份不一致。摘要称，法案把美国对华 AI 芯片限制从商务部行政规则升级为联邦法律，将总处理性能（TPP）、DRAM 带宽等门槛写入条文，明确禁止英伟达 Blackwell 级别等顶级 AI 芯片对华出口，使未来放松管制须经国会修法。法案还要求受管制芯片配备位置验证等安全机制，要求商务部 60 天内出台规则，对受关注国家实体通过境外云算力远程访问美制受控芯片实施许可管理，并限制晶圆代工产能：逐笔申请许可、不得挪用原服务美国客户的产能，同型号受控芯片对华及澳门累计出货量不得超过其在美国交付量的 50%。摘要还提到，管制将延伸至 ASML、东京威力科创等盟友的关键设备及已售设备维护服务，盟友须在 150 天内对齐规则（最多延长 90 天），三星电子和 SK 海力士在华存储工厂获豁免但需年度许可；欧盟委员会及荷兰政府反对域外管辖条款，法案还首次纳入打击“模型蒸馏”的条款，并将单次违规民事罚款上限从 30 万美元提高到 120 万美元或交易额的 4 倍。

telegram · zaihuapd · 12月28日 01:01

**「背景」** 此前美国对华先进芯片出口限制主要依据商务部行政规则实施，例如以总处理性能（TPP）、DRAM 带宽等指标设定门槛，行政部门在发放或收紧许可证以及调整规则方面有较大裁量权。据 The Hill 报道，这项《2026 年出口管制现代化法案》打包了三项芯片相关法案；ABC News 报道称该法案此前经一致通过，因此特朗普既未签字也未否决，法案仍按程序成为法律。

**「影响」** 由于特朗普不行使否决权，该法案将于 2027 年 1 月 1 日自动成为法律，此前依赖第三国转运或境外云算力租用获取受控 AI 芯片的中国实体将面临许可证门槛：商务部须在 60 天内出台远程访问许可规则，晶圆代工厂须逐笔申请许可，且同型号受控芯片对华及澳门的累计出货量不得超过其在美国境内交付量的 50%。市场已作出反应，CNBC 报道众议院通过该法案后芯片股下跌；同时单次违规民事罚款上限升至 120 万美元或交易金额的 4 倍，相关企业需重新评估合规与供货安排。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehill.com/homenews/administration/6303235-trump-refuses-sign-export-controll-bill/">Trump says he will not sign AI chip export bill - The Hill</a></li>
<li><a href="https://abcnews.com/Politics/trump-sign-chip-export-control-bill-become-law/story?id=139199507">Trump says he won&#x27;t sign chip export control bill but will ...</a></li>
<li><a href="https://www.cnbc.com/2026/12/22/asml-us-export-chip-rules-match-act-china.html">Chip stocks fall after House passes bill tightening AI export ...</a></li>

</ul>
</details>

**标签**: `#semiconductor export controls`, `#AI chips`, `#Nvidia`, `#US-China tech policy`, `#semiconductor supply chain`

---

<a id="item-tech-news-3"></a>
### [缩减轮数 SHA-512 碰撞攻击推进至 38 步](https://eprint.iacr.org/2026/3595) ⭐️ 7.0/10

一项新研究把针对缩减轮数 SHA-512 的实用碰撞攻击推进到 38 步，而完整算法为 80 步；分析摘要称，相关方法也可扩展到缩减轮数的 SHA-256。分析摘要称此类攻击的成本已大幅降低，但仍远未触及完整算法，因此不构成对现行 SHA-512 的实际攻破。

hackernews · quantumauditlab · 12月27日 11:10 · [社区讨论](https://news.ycombinator.com/item?id=51072633)

**「背景」** SHA-512 共 80 步，密码分析通常通过减少步数来评估其安全余量。此前针对标准初始值的 SHA-512 实用碰撞仅达到 36 步，37、38 和 39 步攻击仍分别需要约 2^75.2、2^99.0 和 2^101 次压缩运算，尚未进入实用范围。

**「影响」** 对部署完整 80 步 SHA-512 或 SHA-256 的系统和开发者而言，这项结果目前不构成迁移或紧急更换算法的依据；它更直接地影响缩减轮数变体的安全评估，并表明不能把当前 38 步攻击的成本直接外推到完整算法。

**「社区讨论」** 多位评论者对实际意义持保留态度，强调 38 步远低于 SHA-512 的 80 步，其中一位还提到已有针对 57 轮的已知攻击；也有人据此主张在参数选择上保留更大的安全裕度。另一条评论则关注 38 步后的成本跃升：从 37 到 38 步，工作量仅由 2^52.39 增至 2^53.58 次压缩，内存由 99 MiB 升至 7.06 GiB，而到 39 步工作量骤增至 2^93.01。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://eprint.iacr.org/2026/3595">New Collision Attacks on SHA-512 - eprint.iacr.org</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#SHA-512`, `#collision attacks`, `#reduced-round cryptanalysis`, `#security`

---

<a id="item-tech-news-4"></a>
### [Epoch AI：英伟达 AI 芯片占全球 EUV 产能升至 6%–9%](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 7.0/10

Epoch AI 的数据洞察估计，英伟达 AI 芯片目前占用全球 EUV 光刻产能的 6%–9%，高于 2023 年的约 1%。这一区间估计表明，先进光刻制造正成为 AI 算力扩张中日益突出的约束之一，但它并非精确的厂商产能占用统计。

hackernews · acossta · 12月27日 13:29 · [社区讨论](https://news.ycombinator.com/item?id=51073598)

**「背景」** EUV（极紫外）光刻是量产最先进制程芯片所需的关键曝光工序，相关设备长期由荷兰 ASML 独家供应。ASML 已于 2023 年向英特尔交付首台 High-NA EUV 光刻机，可用于 2 纳米级制程。也正因如此，某类芯片消耗多少 EUV 机台工时，可以直接换算成它对全球先进制程产能的占用比例。

**「影响」** 对 AI 芯片供应链而言，这意味着评估扩产时除芯片设计和封装外，还需把 EUV 光刻产能作为独立约束；同时，6%–9% 只是估算区间，不能直接当作某家晶圆厂可被挤占或重新分配的产能数字。

**「社区讨论」** 评论者集中讨论产能集中与用途分配：有人担忧 EUV 设备仅由一家荷兰公司供应，形成单点风险；也有人称约一半 EUV 产能用于主要面向 AI 数据中心的 HBM，并认为这种资本密集型路线不同于初创企业依赖通用硬件的创新模式。还有评论者质疑其余约九成产能的用途，显示关于产能实际分配仍存在分歧。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.thegatewaypundit.com/2026/12/nvidias-ai-chips-are-made-most-complex-machine/">Incredible Technology: Nvidia ’s AI Chips Are Made By...</a></li>

</ul>
</details>

**标签**: `#EUV lithography`, `#semiconductors`, `#Nvidia`, `#AI hardware`, `#supply chain`

---

<a id="item-tech-news-5"></a>
### [SK 海力士提前量产八层 32 GB HBM4E](https://www.bloomberg.com/news/articles/2026-12-27/sk-hynix-starts-mass-output-of-hbm4e-early-amid-samsung-rivalry) ⭐️ 7.0/10

SK 海力士 12 月 27 日宣布已完成下一代 AI 用 DRAM HBM4E 的开发，并比原计划提前启动量产，先行投产八层 32 GB 堆栈，由 8 颗 32 Gb DRAM 裸片垂直堆叠。公司称，该产品采用第六代 10 纳米级 DRAM 工艺、12 纳米基底芯片和 Advanced MR-MUF 封装，每引脚速度超过 16 Gbps，能效较 HBM4 提升逾 20%。SK 海力士 6 月已开始送样 12 层 48 GB 版本；彭博社称，此次提前量产正值其与三星电子的竞争加剧。

telegram · zaihuapd · 12月27日 06:06

**「背景」** 高带宽内存（HBM）通过将多颗 DRAM 裸片垂直堆叠，为 AI 加速器提供远高于常规内存的带宽，而 HBM4 是 HBM4E 的上一代产品。按本次公布的信息，SK 海力士 6 月已开始 12 层 48 GB 版本的送样，此次则把八层 32 GB 版本推进到提前量产。

**「对客户与竞争格局的影响」** 目前可以量产采购的是八层 32 GB 版本，而 SK 海力士 6 月已开始送样的 12 层 48 GB 版本尚未进入量产，因此需要更高容量或更高堆叠层数的加速器方案仍需等待送样与验证结果。路透社指出，SK 海力士作为英伟达供应商率先量产，抢在三星之前采用 HBM4E；Yahoo 的报道称，三星原计划在 2027 年 3 月启动，这意味着向客户送交量产样品的时间可能提前数月。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://finance.yahoo.com/technology/articles/sk-hynix-begun-mass-production-193702112.html?fr=sycsrp_catchall">SK Hynix Has Begun Mass Production of HBM4E, Before Samsung’s ...</a></li>
<li><a href="https://www.reuters.com/world/asia-pacific/sk-hynix-starts-hbm4e-chip-production-samsung-rivalry-intensifies-2026-12-27/">SK Hynix starts HBM4E chip production as Samsung rivalry ...</a></li>

</ul>
</details>

**标签**: `#HBM4E`, `#SK Hynix`, `#AI memory`, `#semiconductor manufacturing`, `#memory packaging`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [中国前 11 月工业企业利润同比增长 14.8%，电子设备利润翻倍](https://www.peopleapp.com/column/30053859878-500007847075) ⭐️ 7.0/10

中国国家统计局 12 月 27 日公布，2026 年前 11 个月全国工业企业利润同比增长 14.8%，总额达 7.45 万亿元人民币；同期电子设备制造商利润同比激增 103.1%。

telegram · zaihuapd · 12月27日 04:27

**「背景」** 工业企业利润数据由国家统计局按月发布，用于衡量工业企业的整体经营状况。据 IndexBox 报道，此前 10 月单月利润同比增长 20.1%，为当年 5 月以来最快增速，而 11 月单月增速已回落至 4.9%。

**「影响」** 国家统计局表示，人工智能相关设备的持续需求是工业利润增长的主要推动力；这意味着电子设备制造商的盈利扩张，主要依赖这些需求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.indexbox.io/blog/china-industrial-profits-accelerate-on-ai-and-energy-prices/">China Industrial Profits Accelerate on AI and Energy... - IndexBox</a></li>

</ul>
</details>

**标签**: `#China economy`, `#industrial profits`, `#electronic equipment`, `#AI hardware demand`, `#macroeconomic data`

---