---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: zh
---

> 从 35 条内容中筛选出 14 条重要资讯。

---

**科技新闻**
1. [美五机构呼吁加速后量子密码迁移，NIST 设 2027 年禁用期限](#item-tech-news-1) ⭐️ 8.0/10
2. [NIST 加密算法迁移页面引发后量子时间表讨论](#item-tech-news-2) ⭐️ 7.0/10
3. [深入 USB-C：线缆能力差异与不合规充电](#item-tech-news-3) ⭐️ 7.0/10
4. [密码学过度应用之争：理论威胁模型与可用性](#item-tech-news-4) ⭐️ 7.0/10
5. [独立浏览器引擎 Ladybird 推出 Windows Alpha 版](#item-tech-news-5) ⭐️ 7.0/10
6. [40C3 演讲：终端模拟器可被转义序列指纹识别](#item-tech-news-6) ⭐️ 7.0/10
7. [小米发布 Xiaomi-Robotics-2，宣称可连续作业 20 小时](#item-tech-news-7) ⭐️ 7.0/10
8. [中国首个 L2 辅助驾驶强制性国标 2027 年 1 月 1 日实施](#item-tech-news-8) ⭐️ 7.0/10
9. [SpaceX 被指用 Anthropic 模型训练 Grok，访问遭切断](#item-tech-news-9) ⭐️ 7.0/10
10. [开源工具 nv-uefi-unlocker 解锁多款 RTX 40 系锁核](#item-tech-news-10) ⭐️ 7.0/10

**财经新闻**
1. [美联储会议纪要：官员预计还将加息，部分人支持更大幅度行动](#item-finance-news-1) ⭐️ 9.0/10
2. [市场监管总局发布外卖补贴规范十条](#item-finance-news-2) ⭐️ 8.0/10
3. [工信部与市场监管总局赴比亚迪、赛力斯等企业现场督导账期管理](#item-finance-news-3) ⭐️ 7.0/10
4. [三星据报要求苹果接受移动 DRAM 涨价约 30%](#item-finance-news-4) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [美五机构呼吁加速后量子密码迁移，NIST 设 2027 年禁用期限](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) ⭐️ 8.0/10

美国国家安全局等五家政府机构 12 月 30 日发布联合声明，呼吁加快向后量子密码迁移；NIST 同日更新指南，将小于 384 位的椭圆曲线算法列为现已弃用，并规定 2027 年 12 月 31 日后禁用。声明点名 DSA、已弃用的 Diffie-Hellman 组和配对密码，称这三类最脆弱、需立即缓解，P-256、Ed25519 等椭圆曲线算法也在受影响之列。指南还称 RSA 等算法将在 2028 年底后弃用，2032 年底后拟全面禁用。

telegram · zaihuapd · 12月31日 01:54

**「背景」** NSA 将该发布定位为美国政府关于后量子密码的“后续联合声明”（USG Follow-Up Joint Statement），表明此前已有一份联合声明确立了迁移的总体方向；本次则在原有方向上进一步细化了具体算法类别和禁用时间表。

**「迁移倒计时」** 对仍使用 P-256、Ed25519 等较小椭圆曲线的系统，2027 年底的禁用期限要求在此前完成算法替换或至少确定迁移路径；使用 RSA 的环境则需按 2028 年底弃用、2032 年底禁用倒排计划。依赖 HSM、TPM 等硬件密码模块存放密钥和执行运算的部署，还需确认这些模块对新算法的支持，否则软件层迁移可能受硬件能力限制。

**「社区讨论」** 有评论者认为这是上次公告的重申，只是语气更急迫；也有人指出，本次针对特定算法类别乃至具体算法给出了更明确的指引，且官方来源本身有参考价值。另有评论者追问，这将如何影响 NIST 800-171/CMMC 2.0 中的 FIPS 加密要求。

<details><summary>参考链接</summary>
<ul>
<li>USG Follow-Up Joint Statement on Post-Quantum Cryptography &gt; National Security Agency/Central Security Service &gt; Press Release View</li>
<li><a href="https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf">Transition to Post - Quantum Cryptography Standards</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#NIST`, `#cybersecurity policy`, `#cryptographic migration`, `#software engineering`

---

<a id="item-tech-news-2"></a>
### [NIST 加密算法迁移页面引发后量子时间表讨论](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 7.0/10

NIST 的“加密算法迁移”项目页面在 Hacker News 上引发讨论，焦点是后量子密码迁移时间表以及 RSA/ECC 的弃用安排。评论者指出，页面并未提供太多新细节，较明显的变化是更激进地要求全面转向后量子算法，而不是只迁移到更大的椭圆曲线。有评论者引用页面称，2028 年 12 月 31 日之后，RSA 以及 P-384 及以上曲线的椭圆曲线密码将被弃用；该时间表来自评论转述，需以 NIST 官方页面核实。

hackernews · jacobedawson · 12月30日 22:47 · [社区讨论](https://news.ycombinator.com/item?id=51125724)

**「背景：NIST 的算法迁移时间表」** NIST 计算机安全资源中心（CSRC）的「Cryptographic Algorithm Transitions」项目页面汇总了公钥算法从现有方案向抗量子方案迁移的弃用与停用节点，其中将 RSA 和椭圆曲线密码等归为量子易受攻击（quantum-vulnerable）的算法。该页面列出的时间表指出，2028 年 12 月 31 日之后，RSA 以及 P-384 及以上曲线的椭圆曲线密码等其他量子易受攻击公钥算法将被弃用。

**「影响」** 按评论者转述的时间表，仍在使用 RSA 或 P-384 及以上椭圆曲线密码的系统需要在 2028 年底前规划密钥、证书和协议栈的替换；若该节点准确，安全团队应尽早盘点依赖并评估后量子算法兼容性，但具体弃用范围仍应以 NIST 原文为准。

**「社区讨论」** 有评论者认为，把弃用节点设在 2028 年底对当前快速变化的威胁环境而言过慢，也有人猜测所谓 256 位 EC 的突破可能是经典攻击而非量子计算，并趁算法轮换推动后量子迁移。另有用户询问现阶段 SSH 密钥和 JWT 应选择什么算法，显示实际迁移指引仍受关注。

<details><summary>参考链接</summary>
<ul>
<li>Transition Timelines - Cryptographic Algorithm Transitions | CSRC | CSRC</li>
<li>Cryptographic Algorithm Transitions | CSRC | CSRC</li>
<li>Cryptographic Algorithm Transition Timelines | CSRC</li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#NIST standards`, `#cybersecurity`, `#cryptographic migration`, `#RSA/ECC deprecation`

---

<a id="item-tech-news-3"></a>
### [深入 USB-C：线缆能力差异与不合规充电](https://chuck.is/usb-c/) ⭐️ 7.0/10

《Down the USB-C rabbit hole》是一篇解释性技术长文，梳理了 USB-C 在接口表面之下的复杂性和线缆能力差异，以及不合规的充电行为。文章面向硬件与系统读者，重点不在新标准或产品发布；现有摘要未给出具体测试数据、型号或定量结果。

hackernews · speckx · 12月30日 17:21 · [社区讨论](https://news.ycombinator.com/item?id=51121362)

**「背景」** USB-C 的供电协商依赖 CC 引脚：设备通常需要通过 5.1 kΩ 下拉电阻向充电器表明自身存在并请求供电。缺少这些电阻的设备往往无法从符合规范的 USB-C 充电器取电，却可通过 USB-A 转 USB-C 线从始终提供 5 V 的 USB-A 端口充电。

**「实际影响」** 有评论者报告，原本想用统一的 USB-C 线缆和充电器覆盖所有设备的人，可能会遇到廉价 USB-C 设备无法从符合 PD 规范的充电器取电；而且这类故障往往不会说明问题出在线缆、端口还是设备，因此有人选择随身携带短 USB-A 转 USB-C 线作为绕行方案。

**「社区讨论」** 讨论主要围绕标准化的收益与静默失败展开：at1as 认为复杂性只是被推到了更深一层，blfr 则认为统一线缆和充电器仍是明显的便利。pixelmonkey 推荐用 macOS 工具 whatcable 以及 Linux 项目 usbeehive（含 usbee GNOME 扩展）来识别线缆能力；zackmorris 则询问是否有可查询部件号合规性的登记库。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://plugable.com/blogs/news/understanding-usb-c-charging-issues">Why Some USB-C Cables Won&#x27;t Charge Your Device (and the Fix)</a></li>
<li><a href="https://blog.adafruit.com/2025/03/12/usb-c-fixer-for-missing-cc-pins/">USB-C “Fixer” for Missing CC Pins - Adafruit Industries USB-C Power Delivery Explained: Voltages, CC Pins &amp; 5.1k USB C CC Resistor Fixer Case - cdn-learn.adafruit.com USB Type-C Pinout: Why Are 5.1KΩ Pull-Down Resistors Needed? All About USB-C: Resistors And Emarkers - Hackaday</a></li>

</ul>
</details>

**标签**: `#USB-C`, `#hardware standards`, `#power delivery`, `#cables`, `#technical deep-dive`

---

<a id="item-tech-news-4"></a>
### [密码学过度应用之争：理论威胁模型与可用性](https://www.metzdowd.com/pipermail/cryptography/2026-December/039869.html) ⭐️ 7.0/10

一篇密码学邮件列表文章认为，安全工程常常过度应用密码学，并把理论威胁模型置于可用性之上。所给材料显示，这一观点在 Hacker News 引发广泛讨论，但没有提供原文正文，因此无法核实其具体案例和论证细节。评论者围绕这一批评展开争论：有人以“通过隐蔽获得安全”作类比，也有人认为密码学本就是缺少其他手段时的最后选择。

hackernews · upofadown · 12月30日 21:55 · [社区讨论](https://news.ycombinator.com/item?id=51125003)

**「背景」** 密码学通常被定义为在存在对抗行为的情况下保护通信与数据的技术，其核心是构建防止第三方读取或篡改信息的协议。自 cypherpunks 邮件列表时期起，密码学社区就在技术实现之外，长期围绕匿名、假名、名誉与隐私等议题展开政策与哲学层面的讨论，威胁如何界定一直是这类讨论的核心议题。

**「社区讨论」** 有评论者认为，安全措施常以牺牲体验为代价来封堵极小的攻击面，并举例短会话期限、强制 2FA、苛刻的密码要求，以及 passkey 的证明（attestation）限制。另有评论者反驳称，密码学通常只在没有更好手段时使用，并称 DKIM 密钥虽弱，却因保护价值有限而少有人攻击；这些均为评论者观点，不构成事实定论或共识。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Cypherpunk">Cypherpunk - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Cryptography">Cryptography - Wikipedia</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#security usability`, `#threat modeling`, `#passkeys`, `#community discussion`

---

<a id="item-tech-news-5"></a>
### [独立浏览器引擎 Ladybird 推出 Windows Alpha 版](https://ladybird.org/posts/windows-alpha/) ⭐️ 7.0/10

独立浏览器引擎 Ladybird 于 2026 年 12 月 30 日发布了 Windows 平台 Alpha 版，为该项目新增了一个桌面平台目标。该项目定位为 Chromium 之外的浏览与嵌入选择，但此次版本仍处于早期测试阶段，公告未提供性能、兼容性或嵌入接口方面的技术数据。

hackernews · frabjoused · 12月30日 16:50 · [社区讨论](https://news.ycombinator.com/item?id=51120999)

**「背景」** Ladybird 是由非营利组织 Ladybird Browser Initiative 开发的独立开源浏览器引擎，采用 BSD 2-Clause 许可。其 alpha 版本此前已提供 macOS 和 Linux 构建；据 Ladybird 官方博客，这次发布的 Windows alpha 为版本 2026.53.0，Windows 由此与 macOS、Linux 并列成为受支持平台。

**「影响与使用注意」** Windows 用户现在可以在 Windows、macOS 和 Linux 三个桌面平台下载并试用 Ladybird 的 Alpha 版本，但它仍以 Alpha 形态发布；因此，截图或评测不应把它当成可替代现有浏览器的稳定方案，建议保留原有浏览器，不要把它设为唯一浏览器。对于想把 Ladybird 用作非 Chromium 渲染后端的开发者，目前仍属早期探索：有评论者报告，在 macOS 上，部分重度 canvas 绘制和 WASM 乐器场景相比 Chrome 存在可感知延迟，而 Windows 版本的实际兼容性与性能还需自行验证。

**「社区讨论」** 有评论者高度评价其嵌入前景，称它是首个适合嵌入的非 Chromium 引擎，并预期会出现基于它的 Electron/Tauri 式项目。另有用户报告在 macOS 上画布密集站点略慢于 Chrome、WASM 乐器延迟高出约 50–100 毫秒，以及从空载 112MB 到多开重站点约 1.5GB 的内存占用，但关闭后能迅速回落到 180MB。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Ladybird_%28web_browser%29">Ladybird (web browser ) - Wikipedia</a></li>
<li><a href="https://ladybird.org/posts/windows-alpha/">Ladybird is now available for Windows - Ladybird</a></li>
<li><a href="https://ladybird.org/">Ladybird is a truly independent web browser , backed by a non -profit.</a></li>

</ul>
</details>

**标签**: `#browser-engines`, `#open-source`, `#Ladybird`, `#Windows`, `#web-platform`

---

<a id="item-tech-news-6"></a>
### [40C3 演讲：终端模拟器可被转义序列指纹识别](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

在 40C3 的一场演讲中，讲者分析了终端模拟器如何通过精心构造的转义序列被指纹识别，并被诱导泄露信息，其中还涉及计时侧信道。其影响集中在终端模拟器和 TUI 的隐私与安全边界，而不是广泛的行业变化。

hackernews · ryan-c · 12月30日 13:37 · [社区讨论](https://news.ycombinator.com/item?id=51118740)

**「背景」** 终端转义序列的安全问题由来已久：据 40C3 活动介绍，PK Safe ANSI 在上世纪 90 年代就曾阻止键盘重映射攻击，HD Moore 2003 年的《Terminal Emulator Security Issues》则重点记录了通过窗口标题应答序列实施命令注入。此次演讲将关注点从代码执行转向终端模拟器可能泄露的信息。

**「影响」** 对使用终端运行不可信 TUI 程序或连接远程服务的用户而言，终端对转义序列的自动响应可能成为额外指纹；终端和 TUI 开发者在设计查询与自动响应能力时，需要评估这种信息暴露。

**「社区讨论」** jquast 报告称，他已研究多年，可通过独特的 Unicode 宽度测量以及光标位置报告自动响应的延迟来识别不愿自报身份的终端；nuc1e0n 则反对依赖不可靠的自动检测启发式，认为应直接向用户展示输出并询问。icecheese 还提出字体识别对 ASCII 艺术导出 PNG/GIF 有实际用途，并特别提到 Ghostty 的文件系统泄露演示。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://events.ccc.de/congress/2026/hub/event/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color/">[40c3] Fingerprinting the Terminally Online: Lies, Damned ...</a></li>

</ul>
</details>

**标签**: `#terminal emulators`, `#fingerprinting`, `#security`, `#privacy`, `#escape sequences`

---

<a id="item-tech-news-7"></a>
### [小米发布 Xiaomi-Robotics-2，宣称可连续作业 20 小时](https://t.cj.sina.com.cn/articles/view/5953466493/162dab07d06101j00g) ⭐️ 7.0/10

小米发布具身模型 Xiaomi-Robotics-2，并称其是国内首个“真实场景开箱即用”的具身模型。小米称，该模型在 48 项开放任务评测中平均任务进度为 78.1%、成功率为 54.2%，并在小米汽车工厂拆料箱工位驱动两台机器人连续 20 小时自主作业，折叠 3,294 个料箱。小米还表示，该模型只需五分之一微调数据即可达到上一代使用全量数据时的表现，并计划开源模型、提供 API 服务。上述结果和技术细节均来自小米自己的说法，目前尚没有独立验证或公开的技术细节可供核对。

telegram · zaihuapd · 12月30日 11:40

**「背景」** 具身模型将视觉语言理解与机器人动作控制结合起来，使机器人无需针对单一工位重新编程即可处理开放任务；此次 48 项开放任务成绩公布在 Loco-Mani Arena 榜单上，该评测以平均任务进度和成功率衡量泛化表现。小米上一代模型微调时使用全量数据，这构成了此次“五分之一数据”对比的基线。

**「潜在影响」** 若小米按计划开源模型并提供 API，开发者将可评估或通过接口调用该模型，并尝试用更少的微调数据适配任务；但目前发布时间、API 使用条件和第三方复现结果均未公布，实际可用性仍待确认。

<details><summary>参考链接</summary>
<ul>
<li>国内首个“真实场景开箱即用”的具身模型：小米发布 Xiaomi-Robotics-2，汽车产线连续打工 20 小时，还能自己叠衣服 · 资讯</li>

</ul>
</details>

**标签**: `#embodied AI`, `#robotics`, `#Xiaomi`, `#model release`, `#manufacturing automation`

---

<a id="item-tech-news-8"></a>
### [中国首个 L2 辅助驾驶强制性国标 2027 年 1 月 1 日实施](https://www.cs.com.cn/ssgs/cj2020/2026/12/30/detail_2026123010062992.html) ⭐️ 7.0/10

市场监管总局 12 月 30 日宣布，《智能网联汽车 组合驾驶辅助系统安全要求》（GB 47955—2026）强制性国家标准自 2027 年 1 月 1 日起实施，这是中国首个针对 L2 级组合驾驶辅助的强制性国家标准。标准按功能将其分为基础单车道、基础多车道和领航驾驶辅助三类，并针对驾驶员状态检测、人机交互提出明确要求，以厘清驾驶员与系统的责任边界。试验场景纳入了施工区域识别与响应、环岛通行等国内典型道路场景，标准同时规定了数据记录要求。目前公开信息只是简短摘要，未披露具体技术指标、限值或现有车型的过渡安排。

telegram · zaihuapd · 12月30日 13:38

**「标准背景」** 该标准由工业和信息化部组织制定并归口，2026 年 6 月 27 日由国家市场监督管理总局、国家标准化管理委员会批准发布，此次市场监管总局 12 月 30 日的宣布属于对该标准 2027 年 1 月 1 日实施安排的再次确认。据媒体报道，执行时间分阶段安排：新申请型式批准的车型自 2027 年 1 月 1 日起执行，已获型式批准的在产车型自 2028 年 1 月 1 日起执行，事故数据记录相关要求再延期一年实施。

**「合规影响」** 由于这是强制性国家标准，且生效日期为 2027 年 1 月 1 日，面向中国市场提供 L2 组合驾驶辅助的车型需要按所属于的三类功能，满足驾驶员状态检测、人机交互、试验场景验证和数据记录等要求；这是对系统和整车电子电气开发的直接约束。来源未说明在售车型的过渡期或型式认证的具体流程，实际准备时间仍需以标准全文和后续细则为准。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.miit.gov.cn/jgsj/zbys/qcgy/art/2026/art_7bcb480b0db5432f8542157a9fc12841.html">《智能网联汽车 组合驾驶辅助系统安全要求》强制性国家标准正式发布</a></li>
<li><a href="https://news.qq.com/rain/a/20260701A07LSK00">GB 47955-2026正式发布！我国首部L2组合驾驶辅助系统强制性国家标准来...</a></li>

</ul>
</details>

**标签**: `#autonomous driving`, `#safety standards`, `#automotive software`, `#China regulation`, `#L2 ADAS`

---

<a id="item-tech-news-9"></a>
### [SpaceX 被指用 Anthropic 模型训练 Grok，访问遭切断](https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html) ⭐️ 7.0/10

据《纽约时报》报道（经 Telegram 转述），SpaceX 工程师被指曾秘密使用 Anthropic 的 AI 模型训练 Grok。Anthropic 高管提出异议后，SpaceX 立即切断了员工对 Anthropic 模型的访问，并叫停了一项涉及数百名员工的 Grok 训练项目；特斯拉工程师的访问也在同期被切断。数日后，特斯拉和部分 SpaceX 工程师恢复了访问权限，但参与 Grok 训练者被永久切断访问。该消息来自二手转述，材料未提供所用模型、具体使用方式或合同条款等细节，相关方也未在材料中确认。

telegram · zaihuapd · 12月30日 15:59

**「事件背景」** 围绕《纽约时报》的报道，马斯克公开反驳称是他切断了相关访问，随后又表示 SpaceX 与 Anthropic 已就模型访问问题解决分歧。ZeroHedge 的报道还提到，《纽约时报》在三周前起诉了 SpaceX，因此双方对事件经过的叙述存在争议。

**「影响」** 据外部资料，Anthropic 的使用政策与条款限制未经事先授权使用 Claude 输出训练 AI 模型，并禁止借此开发竞争性产品（tool-3-1、tool-3-2、tool-3-3）。若报道属实，这说明 Anthropic 的处理方式主要是切断访问权限：报道提到特斯拉工程师和部分 SpaceX 工程师后来恢复了访问，而参与 Grok 训练的人员被永久切断，这意味着按此判断被认定违规的团队后续可能无法继续使用该模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.zerohedge.com/technology/spacex-accused-training-grok-claude-self-policing-report">&#x27;To Be Clear, I Cut Them Off &#x27;: Musk Slams NYT After... | ZeroHedge</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-30/spacex-and-tesla-lose-anthropic-access-after-covertly-lifting-models-nyt">Elon Musk Says SpaceX ’s Anthropic Access Restored... - Bloomberg</a></li>
<li><a href="https://infro.io/blog/distillation-terms-of-service-model-outputs">Can you train on AI outputs? What provider terms say</a></li>
<li><a href="https://smartscope.blog/en/blog/claude-training-ai-models-under-anthropics-terms-service-2026/">Claude: Training AI Models Under Anthropic &#x27;s Terms of Service and...</a></li>
<li><a href="https://www.linkedin.com/pulse/license-distill-law-distillation-where-anthropic-goes-sabina-beleuz-s8cse">License to Distill: The Law of Distillation and Where Anthropic Goes...</a></li>

</ul>
</details>

**标签**: `#Anthropic`, `#Grok`, `#AI training`, `#model access`, `#AI policy`

---

<a id="item-tech-news-10"></a>
### [开源工具 nv-uefi-unlocker 解锁多款 RTX 40 系锁核](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

GitHub 开源工具 nv-uefi-unlocker 据称可在 UEFI 阶段修改临时寄存器，唤醒多款 RTX 40 系显卡中被软件屏蔽的计算单元，无需刷写 VBIOS 或改卡，断电后即恢复原厂状态。社区实测称，RTX 4050 移动版核心数增至 3072 个、提升 20%，跑分提升 13%；RTX 4080 可解锁至追平 4080 Super，RTX 4090 核心数增至 16896 个。该工具无法绕过物理熔断，显存规格不变，且需调整安全启动设置，仅建议进阶用户尝鲜。

telegram · zaihuapd · 12月31日 00:00

**「背景」** 显卡“开核”传统上依赖刷写修改版 VBIOS 或硬件改卡，改动会持久保留。nv-uefi-unlocker 的发布说明显示，它是在 NVIDIA 驱动初始化之前的 UEFI 阶段运行的解锁器，通过修改临时寄存器状态唤醒被屏蔽的 TPC/CUDA 计算单元，这也是其无需刷写 VBIOS 的前提。

**「影响」** 对持有相关显卡的进阶用户而言，这意味着无需刷写 VBIOS 或进行硬件改造即可尝试恢复部分算力，但物理熔断和显存规格限制仍在，解锁后的显卡不能直接视为高一级型号。使用前还需调整安全启动设置，且断电后解锁状态会消失。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/physicsdolphin/nv-uefi-unlocker/releases">Releases · physicsdolphin/nv-uefi-unlocker · GitHub</a></li>
<li><a href="https://wccftech.com/new-nvidia-uefi-gpu-unlocker-brings-up-to-75-higher-ai-compute-performance-to-rtx-20-30-40-series-gpus-on-windows/">New NVIDIA UEFI GPU Unlocker Brings Up To 75% Higher AI ...</a></li>

</ul>
</details>

**标签**: `#GPU modding`, `#UEFI`, `#NVIDIA RTX 40`, `#open source hardware`, `#performance unlocking`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美联储会议纪要：官员预计还将加息，部分人支持更大幅度行动](https://www.cnbc.com/2026/12/30/fed-officials-see-more-rate-hikes-ahead-with-some-open-to-bigger-moves-minutes-show.html) ⭐️ 9.0/10

美联储 12 月 8 日至 9 日会议纪要显示，几乎所有与会官员都判断，在其基准情景下进一步上调联邦基金利率目标区间可能是合适的；少数官员表示，如果通胀未能朝 2%目标取得令人信服的进展，单次加息 50 个基点也可能变得合适。该次会议已将利率目标区间上调至 4%-4.25%。

rss · CNBC Finance · 12月30日 19:43

**「背景」** 美联储在 12 月 9 日结束的议息会议上一致投票将基准利率上调 25 个基点至 4%-4.25%，这是 2026 年的第二次加息；同日发布的经济预测材料显示，官员预计 2027 年至少还会有两次加息。

**「影响」** 若后续加息落地，持有浮动利率贷款或准备申请新房贷的美国家庭和企业将面临更高的借贷成本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/09/fed-rate-decision-december-2026-live-updates.html">Fed interest rate decision December 2026: Live updates - CNBC</a></li>
<li><a href="https://www.federalreserve.gov/monetarypolicy/files/fomcprojtabl20261209.pdf">Summary of Economic Projections, December 9, 2026</a></li>

</ul>
</details>

**标签**: `#Federal Reserve`, `#monetary policy`, `#interest rates`, `#inflation`, `#FOMC minutes`

---

<a id="item-finance-news-2"></a>
### [市场监管总局发布外卖补贴规范十条](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 8.0/10

市场监管总局 12 月 30 日发布《外卖平台补贴行为规范十条》，明确平台不得强制或变相强制商家参加补贴活动，也不得要求商家、外卖骑手承担补贴成本。规范还要求平台开展补贴须至少提前 7 日公开交易规则信息，包括补贴金额、类型和起止时间。

telegram · zaihuapd · 12月30日 12:53

**「背景」** 此前，市场监管总局已于 2026 年 6 月 17 日就《外卖平台补贴行为规范十条（征求意见稿）》公开征求意见，至 7 月 17 日结束；美团、淘宝闪购、京东外卖等平台当时均表示响应或拥护。

**「影响」** 该规范将直接改变外卖平台红包、满减等补贴做法：平台不能再把补贴成本转嫁给商家和骑手，也不能靠长期大额补贴排挤竞争对手，商家和骑手在补贴活动中的参与自主权因此增强。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20260617A09B2100">news.qq.com/rain/a/20260617A09B2100</a></li>
<li><a href="https://paper.people.com.cn/rmrb/pc/content/202606/18/content_30163765.html">我国将 规 范 外 卖 平 台 补 贴 行 为</a></li>
<li><a href="https://www.cnfin.com/gs-lb/detail/20261230/4516045_1.html">市场监管总局关于发布外卖平台补贴行为规范十条的公告 - 中国金融信息...</a></li>

</ul>
</details>

**标签**: `#regulation`, `#China`, `#food delivery`, `#platform economy`, `#competition policy`

---

<a id="item-finance-news-3"></a>
### [工信部与市场监管总局赴比亚迪、赛力斯等企业现场督导账期管理](https://www.cls.cn/detail/2577259) ⭐️ 7.0/10

工信部会同市场监管总局近期组织专家赴比亚迪、赛力斯、上汽集团、欣旺达、中创新航等企业开展现场督导调研，核查这些企业的货款支付方式、管理机制和实际付款周期，并督促其落实《保障中小企业款项支付条例》、及时支付供应商账款。工信部表示，下一步将建立监督检查机制，按“企业报送、专班核查、专家评议、公开发布”的思路，对汽车、动力电池企业的账款支付情况常态化开展调研评估。

telegram · zaihuapd · 12月30日 10:01

**「背景」** 作为依据的《保障中小企业款项支付条例》于 2025 年 3 月公布（国务院令第 802 号），规定大型企业向中小企业采购货物、工程或服务，应当自交付之日起 60 日内付款；合同另有约定的，也须按行业规范合理约定并及时支付。

**「影响」** 为上述车企和电池企业供货的中小供应商，其账款回收将受到更公开的监督，因为监管部门计划常态化核查并公开发布账款支付评估结果，这有助于缓解供应商的垫资和现金流压力。

<details><summary>参考链接</summary>
<ul>
<li>保障中小企业款项支付条例（中华人民共和国国务院令 第802号）</li>

</ul>
</details>

**标签**: `#China auto industry`, `#supply chain payments`, `#regulatory oversight`, `#SME financing`, `#battery sector`

---

<a id="item-finance-news-4"></a>
### [三星据报要求苹果接受移动 DRAM 涨价约 30%](https://en.sedaily.com/article/20132686) ⭐️ 7.0/10

据《首尔经济日报》报道，三星向苹果提出移动 DRAM 涨价约 30% 的要求，苹果据悉已接受。该报道称，2027 年第一季度移动 DRAM 合约价环比最高上涨 21%，其中 LPDDR4X 4GB 上涨 21%、LPDDR5X 12GB 上涨 13%。同期闪存价格下跌，UFS 3.1 256GB 下跌 8%、eMMC 5.1 16GB 下跌 16%；报道还称，这源于产能向 HBM 与服务器 DDR5 倾斜，导致移动 DRAM 供应趋紧。

telegram · zaihuapd · 12月31日 00:47

**「背景」** 据 TrendForce 引用 ETNews 的报道，三星已在 2026 年连续上调 DRAM 价格：第一季度环比上涨约 100%，第二季度上涨 30%，第三季度上涨 20%，上涨主要由高带宽内存（HBM）和服务器 DRAM 带动。厂商把产能转向 HBM 和服务器 DDR5，是移动 DRAM 供应趋紧、而通用 NAND 出现过剩迹象的背景。

**「影响」** 若移动 DRAM 涨价落地，智能手机等移动设备厂商的存储物料成本将上升；同期 NAND 价格下跌可能部分抵消这一压力，令不同机型的成本走势出现分化。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.trendforce.com/news/2026/12/08/news-samsung-reportedly-raises-4q-dram-prices-by-around-20-qoq-with-hbm-and-server-dram-leading-gains/">[News] Samsung Reportedly Raises 4Q DRAM Prices by Around 20...</a></li>
<li><a href="https://www.trendforce.com/presscenter/news/20260730-13158.html">Diverging Memory Market Outlook in 2027 as DRAM Supply ...</a></li>
<li><a href="https://www.trendforce.com/research/download/RP260727PO">Global Memory Supply-Demand Divergence: Analyzing 2027 DRAM ...</a></li>

</ul>
</details>

**标签**: `#mobile DRAM`, `#memory pricing`, `#Samsung`, `#Apple`, `#NAND`

---