---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

> 从 35 条内容中筛选出 14 条重要资讯。

---

**科技新闻**
1. [OpenSSH 10.7 发布：大量安全修复并初步回应后量子关切](#item-tech-news-1) ⭐️ 9.0/10
2. [Linux man-pages 项目因缺乏资金停止维护](#item-tech-news-2) ⭐️ 8.0/10
3. [中国首部人工智能法草案提请全国人大常委会初次审议](#item-tech-news-3) ⭐️ 8.0/10
4. [Ansible Galaxy 官方仓库遭重大入侵](#item-tech-news-4) ⭐️ 7.0/10
5. [莫里斯蠕虫原始源代码 38 年后获还原](#item-tech-news-5) ⭐️ 7.0/10
6. [CCC 演讲披露对 Starlink 用户终端的安全攻防研究](#item-tech-news-6) ⭐️ 7.0/10
7. [Claymation：基于 Three.js 的浏览器黏土动画工具](#item-tech-news-7) ⭐️ 7.0/10
8. [中国机构报告针对 Windows AI 开发环境的挖矿窃密木马](#item-tech-news-8) ⭐️ 7.0/10
9. [Cacti 严重漏洞：特定 nginx 配置下可免登录创建管理员](#item-tech-news-9) ⭐️ 7.0/10
10. [谷歌用 Rust 原型重写 Chrome 顶部界面，尚未合入](#item-tech-news-10) ⭐️ 7.0/10
11. [摩尔线程发布夸娥 3.0 十万卡集群](#item-tech-news-11) ⭐️ 7.0/10

**科技博客**
1. [vLLM-Omni 首日支持 482B MoE 扩散模型 MAGI-2](#item-tech-blog-1) ⭐️ 7.0/10
2. [vime v0.4.0：RL 训练的同步与 rollout 加速](#item-tech-blog-2) ⭐️ 7.0/10

**财经新闻**
1. [2026 年市场回顾：标普 500 创新高后回调，加息与油价冲击交织](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenSSH 10.7 发布：大量安全修复并初步回应后量子关切](https://www.openssh.org/releasenotes.html) ⭐️ 9.0/10

OpenSSH 10.7 已发布，项目称此次包含数量空前的缺陷修复，其中部分具有安全影响；从 OpenSSH 10.6 到 10.7 的约两个半月内提交的变更，已超过 2025 年全年的总量。该版本也是项目对经典密码学日益增长的不确定性的初步回应，特别提到有限域密码学和 256 位素数域上的椭圆曲线密码学。现有材料未提供完整发布说明，具体受影响算法、默认行为变化和升级建议尚不能确认。

hackernews · hellcow · 12月28日 13:41 · [社区讨论](https://news.ycombinator.com/item?id=51087429)

**「背景」** 后量子密码学是指一类被认为能够抵抗量子计算机攻击的密码算法，区别于当前主流的经典密码体系。OpenSSH 10.7 的发布说明称，该版本是项目对经典密码学（尤其是有限域密码和 256 位素数域椭圆曲线密码）日益增长的不确定性的初步回应。

**「影响与行动」** 运行 OpenSSH 服务或客户端的团队应查看 10.7 发布说明并评估升级优先级，因为修复中有安全影响项，而且项目对经典密码学不确定性的回应可能影响后续算法选择和兼容性规划。

**「社区讨论」** 评论者认可在 SSH 层移除压缩，认为这更符合关注点分离并减少密码学风险；也有人追问转回 ECDSA 后是否需要重新关注随机数重用和虚拟机熵源配置。另有用户分享 Ubuntu 24.04 的后量子密码 PPA（含 openssh-pq 软件包），并询问是否存在仅支持现代密码与认证协议、尽量缩小攻击面的 OpenSSH 精简方案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post - quantum cryptography - Wikipedia</a></li>
<li><a href="https://www.openssh.org/txt/release-10.7">openssh .org/txt/ release - 10 . 7</a></li>

</ul>
</details>

**标签**: `#OpenSSH`, `#security`, `#post-quantum cryptography`, `#cryptography`, `#software release`

---

<a id="item-tech-news-2"></a>
### [Linux man-pages 项目因缺乏资金停止维护](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 8.0/10

Linux man-pages 项目因缺乏资金已停止维护。该项目是系统调用、procfs 等内核与用户空间接口的规范手册页来源，因此 Linux 开发者和系统管理员将失去持续更新这些文档的维护渠道。当前条目未说明停止维护的具体范围、时间表或后续交接安排。

hackernews · LawnGnome · 12月28日 20:16 · [社区讨论](https://news.ycombinator.com/item?id=51093501)

**「背景」** Linux man-pages 项目是记录内核与用户空间接口（系统调用、procfs 等）的权威手册页集合，在线版本由 man7.org 发布。2024 年 9 月，Alejandro Colomar 在 LKML 的“Linux man-pages project maintenance”讨论中说明，自己已作为志愿者维护该项目四年；社区讨论中还提到 Michael Kerrisk 曾在 2004 至 2021 年间长期担任维护者。与这些志愿维护阶段不同，此次停止更新被归因于缺乏资金。

**「对开发者的影响」** 依赖手册页核对系统调用语义、错误码和行为边界的开发者，今后可能无法及时获得与内核变更同步的文档，需要自行核对内核源码或其他资料；目前证据尚不足以确认是否会有人接手维护。

**「社区讨论」** 有评论者认为 AI 对技术写作岗位造成了很大冲击，并以使用 Claude 编写文档的经历指出，LLM 输出会混杂有用信息、错误和过度解释，且缺少面向读者的组织，仍需大量人工指导。另有评论者回顾了 Michael Kerrisk 在 2004–2021 年间维护该项目的贡献，并称其继任者后来也停止了维护。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51093501">Linux man - pages are no longer maintained due to lack of funding</a></li>
<li><a href="https://man7.org/">Michael Kerrisk - man 7.org</a></li>
<li><a href="https://lkml.org/lkml/2024/9/6/1217">LKML: &quot; Michael Kerrisk (man7.org)&quot;: Re: Linux man - pages project ...</a></li>

</ul>
</details>

**标签**: `#linux`, `#documentation`, `#open source`, `#maintenance funding`, `#kernel`

---

<a id="item-tech-news-3"></a>
### [中国首部人工智能法草案提请全国人大常委会初次审议](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

12 月 28 日，《中华人民共和国人工智能法（草案）》提请十四届全国人大常委会第二十六次会议初次审议。草案共 6 章 81 条，就人工智能发展、治理和国际合作作出规定，并为各行业应用发展预留制度空间。草案提出统筹发展和安全，要求建立人工智能协调机制，构建覆盖全生命周期的安全风险防治体系，并建立分级分类治理机制和动态适应的监管体系，同时对不履行安全义务、导致安全风险或严重后果等行为明确法律责任。目前公开信息仅为官方概述，尚未披露具体条文细节、适用门槛或生效时间。

telegram · zaihuapd · 12月28日 08:18

**「立法定位与审议阶段」** 据新华社、央视报道，这份草案被定位为中国人工智能领域的基础性、综合性立法，统筹自主创新、应用牵引、生态协同与开放共赢。按照全国人大常委会的立法程序，草案此次进入的是“初次审议”环节，之后通常还需经过多轮审议和公开征求意见才能表决通过，因此当前文本仍不是生效法律，具体条款在后续审议中仍可能修改。

**「影响」** 对中国境内开发或部署人工智能的企业而言，草案释放的信号是按风险分级分类监管、并把安全义务覆盖到全生命周期的方向；但具体合规要求取决于后续审议的最终文本及配套规则，现阶段已知信息不足以判断哪些应用会被归入何种风险等级。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.cctv.com/2026/12/28/ARTIHRWoQyO0oz5pe6TTRxUA261228.shtml">人工智能法草案提请全国人大常委会会议初次审议</a></li>
<li><a href="https://news.qq.com/rain/a/20261228A0906M00">人工智能法草案提请全国人大常委会初次审议 共6章81条构建分级分类治...</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#China AI law`, `#AI governance`, `#AI safety`, `#policy`

---

<a id="item-tech-news-4"></a>
### [Ansible Galaxy 官方仓库遭重大入侵](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 7.0/10

Ansible Galaxy 官方仓库发生重大入侵。Lava Security 博客发布的通报建议，自 12 月 7 日以来下载过 collections 或 roles 的用户对内容进行完整性校验。通报列出的需校验范围包括直接下载的内容，以及通过镜像或缓存获取的内容，涉及使用该仓库的开发和运维团队。现有材料没有说明入侵手法、受影响的软件包数量，也没有说明官方是否确认，相关细节仍需以 Ansible 或 Galaxy 维护方的后续说明为准。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**「背景」** Ansible Galaxy 是 Ansible 官方托管和分发 collections 与 roles 的注册表，\`ansible-galaxy\` 用户以及镜像、缓存通常直接把它当作供应链中的可信来源。Lava 在 12 月 26 日表示，攻击者利用一个零日漏洞入侵了 Galaxy 的生产基础设施；这正是公告要求对 12 月 7 日以来获取的内容进行完整性校验的直接背景。

**「影响与应对」** 自 2026 年 12 月 7 日以来从 Ansible Galaxy 下载过集合的组织，不能只检查开发者手动安装的内容：通过 CI/CD 流水线、内部制品仓库以及第三方镜像或代理自动获取的集合同样需要做完整性校验。

**「社区讨论」** 评论区中，有用户强调包管理器仓库当前风险最高，并提供了 Ansible 论坛上的跨帖说明，供用户核查本机已安装 collections 和 roles 的版本、路径、来源与日期；这些内容都是社区提供的排查建议，并非通报本身确认的事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>
<li><a href="https://news.ycombinator.com/item?id=51079983">Ansible Galaxy down over 24 hours, no ETA for recovery | Hacker News</a></li>

</ul>
</details>

**标签**: `#supply chain security`, `#Ansible`, `#open source`, `#security incident`, `#DevOps`

---

<a id="item-tech-news-5"></a>
### [莫里斯蠕虫原始源代码 38 年后获还原](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 7.0/10

一篇详细记述在莫里斯蠕虫（Morris Worm）事件 38 年后寻找并还原其原始源代码的文章已由 Stratosphere IPS 刊出。这被定位为对早期互联网恶意软件和源代码考古的回顾性记录，而非当前安全突破；有评论者同时贴出 Internet Archive 上名为“morris\_worm\_source\_code\_release”的条目。现有公开信息未说明源代码的完整程度、取得渠道及发布授权等关键细节。

hackernews · WaluigiBSOD · 12月28日 22:13 · [社区讨论](https://news.ycombinator.com/item?id=51095312)

**「背景」** 莫里斯蠕虫于 1988 年 11 月 2 日出现，是一种感染 VAX 计算机以及运行 4.2、4.3 Berkeley UNIX 的 SUN-3 工作站的自复制程序。在本次恢复之前，其原始源代码在 38 年间一直未公开；据整理者称，他们通过负责异或操作的函数编译代码前 10 字节等线索，最终找回了原始源码。

**「研究用途」** 对研究早期互联网安全和蠕虫传播机制的人员而言，这份源代码可作为一手分析材料；但在其来源和授权得到说明前，引用或依赖该副本时应保留核验环节。

**「社区质疑来源」** 评论者集中质疑代码来源：一位评论者指出，文中称作者联系了 30 多名参与蠕虫分析的人，却明显遗漏了罗伯特·莫里斯，并追问是否曾通过《信息自由法》向美国情报机构提出申请；另一位则质疑作者为何表示“无权”透露其所获档案的来源。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Morris_worm">Morris worm - Wikipedia</a></li>
<li><a href="https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm">The recovery of the Morris Worm &#x27;s original source code , after 38 ...</a></li>

</ul>
</details>

**标签**: `#cybersecurity history`, `#Morris Worm`, `#source code recovery`, `#malware history`, `#internet history`

---

<a id="item-tech-news-6"></a>
### [CCC 演讲披露对 Starlink 用户终端的安全攻防研究](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 7.0/10

CCC 大会（40C3）的演讲《A SpaceX Odyssey: Hacking the Starlink User Terminal》记录了针对 Starlink 用户终端的安全研究，主办方页面上仅提供演讲信息与 media.ccc.de 的录像链接，没有独立的技术细节。据社区评论者引用录像内容，研究人员向 SpaceX 提交报告后，SpaceX 在同一自然日内修复了终端上的 TFTP 守护进程漏洞（约在第 34:30 处）。评论者还称 SpaceX 支付了 10 万美元奖金、邀请两名学生前往雷德蒙德，并用 PAC、MDWE 和 seccomp 加固其余组件栈；这些说法来自社区讨论，并非所给源内容中的独立确认。

hackernews · ersinesen · 12月28日 13:07 · [社区讨论](https://news.ycombinator.com/item?id=51086990)

**「背景」** Starlink 用户终端是面向消费者的卫星上网设备，运行嵌入式固件并在本地网络暴露若干服务，这类组件历来是漏洞研究者关注的目标。该演讲归属于 CCC 大会，完整内容仅以录像形式发布在 media.ccc.de，因此目前可见的细节主要来自录像与会议讨论。

**「影响」** 若评论所述属实，受影响的是 Starlink 用户终端的固件安全，终端持有者应确保固件保持更新以包含修复；对嵌入式与物联网开发者而言，PAC、MDWE、seccomp 等加固措施提供了一个厂商在披露后如何整改的具体参照，但这些措施的实施情况尚待 SpaceX 或研究人员公开确认。

**「社区讨论」** 评论者 george\_max 称赞 SpaceX 当日修复并投入加固的做法，认为多数物联网和路由器厂商在收到首封邮件后很久都不会回应；walrus01 则指出录像约 34:30 处特别值得注意，即报告提交给 SpaceX 后 TFTP 守护进程在当天就被修复。另有评论者 solyin 质疑为何向 SpaceX 而非乌克兰方面披露，还有人补充说明录像链接在页面中的位置。

**标签**: `#security research`, `#Starlink`, `#embedded systems`, `#firmware hardening`, `#responsible disclosure`

---

<a id="item-tech-news-7"></a>
### [Claymation：基于 Three.js 的浏览器黏土动画工具](https://github.com/fournarin/claymation) ⭐️ 7.0/10

名为 Claymation 的开源项目是一个基于 Three.js 的浏览器端黏土停格动画工具，因黏土绘制界面和易上手的创作流程在 Hacker News 获得关注。评论者 bensyverson 称其绘制界面“令人愉悦”，amadeusw 则报告孩子们喜欢使用，并在之后转去玩真实黏土。项目也收到具体代码反馈：pmorita 指出 recipe.js 中的表面标记调用 pair\(p\[2\], 0\)，而在把 x/y 坐标打包为 24 位对的格式中，每个样本因此浪费 12 位。上述评价来自社区评论，并非独立评测。

hackernews · \_doctor\_love · 12月28日 16:52 · [社区讨论](https://news.ycombinator.com/item?id=51090336)

**「项目背景」** Claymation 是面向 Three.js 的定格黏土动画工具包；项目页面将其描述为免费开源、可由编码代理直接调用的制作工具。它把绘制出的对象塑造成黏土造型，并以每秒 12 帧的定格方式生成动画和轻微的表面变化，因此同时被定位为创作工具和代理技能。

**「使用影响」** 对家长和教师而言，直接在浏览器中运行降低了让儿童尝试逐帧黏土创作的门槛；amadeusw 的经历还表明，屏幕上的创作可以衔接到真实黏土活动。

**「社区讨论」** 多位评论者称赞黏土绘制界面的体验，amadeusw 特别提到孩子喜欢这款非暴力工具，并在之后玩起真实黏土。AntonyGarand 则提出画面“过于完美”，认为它更像采用黏土风格的定格动画，而非传统黏土动画，缺少真人逐帧制作带来的材质差异。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/fournarin/claymation">GitHub - fournarin/claymation: Draw something and it comes ...</a></li>
<li><a href="https://fournarin.github.io/claymation/">claymation: draw something and it comes alive in clay</a></li>

</ul>
</details>

**标签**: `#three.js`, `#web graphics`, `#creative tools`, `#stop-motion animation`, `#open source`

---

<a id="item-tech-news-8"></a>
### [中国机构报告针对 Windows AI 开发环境的挖矿窃密木马](https://www.chinanews.com.cn/gn/2026/12-28/10755870.shtml) ⭐️ 7.0/10

中国国家计算机病毒应急处理中心等机构近日通报，境内发现一款针对 Windows 平台人工智能开发环境的木马病毒。该病毒伪装成 Windows 系统服务长期驻留后台，通过延时休眠和反调试等手段规避检测，并利用 CPU 和 GPU 算力“挖矿”。据通报，它可运行 7 款挖矿程序、挖掘 30 余个币种，还会窃取 Claude Code、Cursor IDE、Telegram、Discord 以及 18 款浏览器中保存的登录凭据。相关机构称，这可能造成敏感信息泄露和经济损失；上述内容来自检测机构的通报，尚非独立技术验证。

telegram · zaihuapd · 12月28日 06:00

**「背景」** 国家计算机病毒应急处理中心是中国负责计算机病毒应急响应的机构，此次由其等机构披露该木马。人工智能编程助手通常会在本地保存登录凭据或访问令牌，而木马正是利用这一点，在后台窃取 Claude Code、Cursor IDE 等工具的凭据，并占用 CPU 和 GPU 算力进行挖矿。这类集凭据窃取与挖矿于一体的恶意程序，对开发者而言意味着账号失陷和算力被滥用的双重风险。

**「影响与应对」** 对在 Windows 上使用 Claude Code、Cursor IDE 等 AI 编程工具的开发者而言，风险在于这些工具、Telegram、Discord 以及 18 款浏览器中保存的登录凭据可能被窃取，同时本机 CPU/GPU 会被持续占用于挖矿，带来凭据被冒用和算力成本增加。出于防护考虑，受影响用户应轮换这些工具与浏览器中保存的凭据，并检查设备的异常算力占用。

**标签**: `#cybersecurity`, `#malware`, `#AI developer tools`, `#credential theft`, `#cryptojacking`

---

<a id="item-tech-news-9"></a>
### [Cacti 严重漏洞：特定 nginx 配置下可免登录创建管理员](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 7.0/10

Cacti 1.2.0 至 1.2.31 存在一个 CVSS 评分为 9.8 的严重漏洞：当 nginx 在未先检查文件是否存在的情况下将请求交给 PHP-FPM 时，攻击者无需登录即可创建永久管理员账户。该问题以 GHSA-qpc4-4j9q-wc9g 跟踪，尚无 CVE 编号和修复版本，概念验证代码已公开；研究人员已在实验室复现，并指出三种配置可阻止攻击，目前没有确认的利用事件。建议限制访问、为 PHP 位置添加文件存在检查或设置 cgi.fix\_pathinfo=0，并审查账户与 SNMP 字符串。

telegram · zaihuapd · 12月28日 13:57

**「背景」** 该漏洞的关键前提是 nginx 配置未在将请求转交 PHP-FPM 前检查脚本文件是否存在；Cacti 维护者在安全公告 GHSA-qpc4-4j9q-wc9g 中将问题描述为未登录用户可创建管理员账户，并称其仅影响缺少文件检查的 nginx 配置（tool-1-2）。第三方对该公告的概述还确认其 CVSS 评分为 9.8，且已有公开概念验证代码（tool-1-1）。

**「实际影响」** 运行 Cacti 1.2.0–1.2.31 且 nginx 在把请求交给 PHP-FPM 前不检查文件是否存在的实例，可能被未登录攻击者创建永久管理员账户；在官方修复版本发布前，运维方应限制 Cacti 的访问范围、为 PHP 位置添加文件存在检查或设置 cgi.fix\_pathinfo=0，并按已有建议审计管理员账户列表与 SNMP 字符串。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ethiack.com/info-hub/cve-explained/ghsa-qpc4-4j9q-wc9g">GHSA-qpc4-4j9q-wc9g (Cacti authentication bypass) explained</a></li>
<li><a href="https://github.com/Cacti/cacti/security/advisories/GHSA-qpc4-4j9q-wc9g">Cacti 1.2.31 and develop: a stranger without a login creates ...</a></li>
<li><a href="https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html">Critical Cacti Flaw Lets Attackers Create Admin Accounts Without...</a></li>
<li><a href="https://www.linkedin.com/posts/thehackernews_no-login-full-admin-access-no-patch-activity-7543191259834859520-6qJb">No login. Full admin access. No patch yet. A critical Cacti ...</a></li>

</ul>
</details>

**标签**: `#security vulnerability`, `#Cacti`, `#nginx`, `#PHP-FPM`, `#privilege escalation`

---

<a id="item-tech-news-10"></a>
### [谷歌用 Rust 原型重写 Chrome 顶部界面，尚未合入](https://www.windowslatest.com/2026/12/29/google-engineers-are-rebuilding-chromes-tabs-address-bar-and-toolbar-in-rust-for-windows-11-and-mac-as-google-weighs-rust-against-a-web-based-ui/) ⭐️ 7.0/10

Chromium 公开代码评审中出现两份独立的 Rust 界面原型，尝试重写 Chrome 的标签页、地址栏和工具栏；其中一份于 12 月 18 日提交，两份均未合入正式版本，工具栏原型默认关闭。原型覆盖 Windows、macOS、Linux 和 ChromeOS，重写范围不涉及 Blink 与 V8。谷歌同时也在探索用 HTML、CSS 和 TypeScript 构建顶层界面，早期测试显示新标签页启动时的显示速度约慢 13 至 14 毫秒。

telegram · zaihuapd · 12月29日 01:11

**「背景」** Chrome 的标签页、地址栏和工具栏属于浏览器外壳（browser chrome），与通过 Blink 和 V8 渲染网页内容的引擎是分开的组件，因此这次界面改造不涉及网页渲染引擎本身。谷歌同时评估 Rust 与 HTML/CSS/TypeScript 两种实现路径，说明这一层界面正处在技术选型阶段，而非对现有产品的既定改动。

**「影响与兼容性」** 由于两份原型仍停留在 Chromium 公开代码评审阶段且工具栏原型默认关闭，普通 Chrome 用户和依赖稳定版的行为暂时不会受到影响。早期 Linux 测试中 Rust 原型在新标签页启动时慢约 13 至 14 毫秒，因此若 Google 后续推动合入，需先解决启动延迟权衡；重写范围仅限于顶部界面而不涉及 Blink 和 V8，对网页内容的渲染与脚本执行无直接影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://windowsforum.com/news/google-tests-rust-and-webui-for-chromes-toolbar-rust-prototype-starts-slower-on-linux.458902/">Google Tests Rust and WebUI for Chrome’s Toolbar; Rust ...</a></li>

</ul>
</details>

**标签**: `#Rust`, `#Chrome`, `#Chromium`, `#Browser UI`, `#Performance`

---

<a id="item-tech-news-11"></a>
### [摩尔线程发布夸娥 3.0 十万卡集群](https://tech.ifeng.com/c/8zFKuWqdsfW) ⭐️ 7.0/10

12 月 29 日，在 MUSA 开发者大会·2026 上，摩尔线程发布夸娥 3.0 十万卡超级智算集群。官方称，该集群支持 10 万亿参数以上 AI 训练，AI 算力为 240 EFLOPS，系统内存 25PB、存储 350PB，采用十万卡单体液冷超节点设计，运行稳定性 95%以上，系统功率 185MW。摩尔线程同时发布 AI 训练套件，其中包含训练诊断工具 KUAE Insight、性能仿真工具 SimuMax 等，并支持强化学习常用框架。上述算力、规模与稳定性数据均来自摩尔线程公布的信息。

telegram · zaihuapd · 12月29日 04:22

**「背景」** 摩尔线程的夸娥（KUAE）智算中心于 2023 年 12 月推出，当时定位为以国产全功能 GPU 为底座的千卡级、面向千亿参数模型的训练平台。2026 年 11 月发布的夸娥 AI 训练套件 v2.2.0 已将大规模集群的实战经验整理为标准化工具；此次夸娥 3.0 进一步把集群规模提升至十万卡，并在训练套件中加入 KUAE Insight、SimuMax 等新工具。

**「影响」** 对于评估该集群的团队而言，现有信息只包含厂商给出的规模与能力指标，未说明交付时间、具体配置或第三方测试结果，需在采购或迁移前核实实际可用性与对强化学习框架的兼容性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://baike.baidu.com/item/KUAE%EF%BC%88%E5%A4%B8%E5%A8%A5%EF%BC%89%E6%99%BA%E7%AE%97%E4%B8%AD%E5%BF%83/63862920">KUAE（夸娥）智算中心 - 百度百科</a></li>
<li><a href="https://finance.eastmoney.com/a/202611243938306420.html">摩尔线程发布新版本夸娥AI训练套件，国产算力支撑万卡万亿大模型工业...</a></li>

</ul>
</details>

**标签**: `#AI infrastructure`, `#GPU clusters`, `#Moore Threads`, `#large-scale training`, `#MUSA ecosystem`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM-Omni 首日支持 482B MoE 扩散模型 MAGI-2](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 7.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** Sand.ai 的 MAGI-2 是 482B 参数、可同时生成视频与立体声音频的扩散 Transformer，中间 36 层为 MoE，每层 16 个路由头各从 256 个专家中选 8 个，单 token 激活 128/4096 个专家。其难点在于专家权重与全序列注意力的内存和通信开销。

**「方案」** vLLM-Omni 按路由头切分专家：八路 Ulysses 下每卡持有两个头及其全部 512 个专家，本地完成选路与归约。关键设计是先投影并 all-to-all 再选专家，随后第二次 all-to-all 回传并归约，因此无论每头激活八专家与否，每方向每 token 的载荷都只是一个 512 维向量。八张 B300 上，FlashInfer 专家从 BF16 换到 MXFP8、NVFP4，峰值显存由 173.42 GiB 降至 114.73、89.41 GiB，生成时间为 113.36、114.15、111.58 秒，RGB 误差 1.44、2.37、7.23。Sol-Attn 用 64 token 块摘要近似部分视频块交互，同时保持音频、文本和参考块稠密，在 93,795 token 算子测试中于 RTX PRO 6000、RTX 5090 分别提速 3.55×、3.31×。B200 驻留层实验则显示，22 层比 8 层每步少传 43.6%，但 40 层前向仅快 16.9 ms（0.9%），初始拷贝多 608.7 ms；作者强调部分计时为单次、4 卡与 8 卡对比受布局变化混杂，且未评估音频与口型。

**「启示」** 作者的核心结论是，这类超大 MoE 扩散模型的首日可用性取决于按路由结构组织并行与通信；量化、稀疏注意力和卸载的收益必须连同画质、通信耦合与测量边界一起衡量。

**标签**: `#MoE inference`, `#diffusion models`, `#quantization NVFP4/MXFP8`, `#all-to-all communication`, `#weight offloading`

---

<a id="item-tech-blog-2"></a>
### [vime v0.4.0：RL 训练的同步与 rollout 加速](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 7.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** 大规模强化学习训练中，推理 rollout、策略权重同步以及训练—推理一致性往往决定端到端效率与可靠性；随着模型和集群扩大，单 worker 调度和每次全量同步权重会逐渐成为瓶颈。

**「方案」** vime v0.4.0 将全异步 rollout 的请求调度、评分与样本过滤分散到多个 Ray 节点，并由全局调度器按样本组组装训练批次；结合 PipelineRL 在权重同步期间暂停解码、保留请求状态与 KV cache，作者报告在 2×16 NPU、Qwen3.5-35B-A3B 上每步 rollout 时间从 451.65 秒降至 383.24 秒（−15.15%），端到端吞吐从 5,576 升至 6,648 tokens/s（+19.22%）。权重更新接入 vLLM 原生 Weight Transfer，并按位比较 Megatron 分片快照，只发送变化的值和索引；在 Qwen3-30B-A3B 上，单次更新负载（含索引）从 56.87 GiB 降至 0.38 GiB（−99.33%），同步时间从 31.63 秒降至 12.58 秒（−60.2%），且稀疏同步与完整检查点产生相同的 token、对数概率和结束原因。在线投机解码让 DSpark、EAGLE3 草稿模型随策略更新，DSpark k=3 将平均 rollout 从 93.1 秒降至 46.0 秒（2.02×），完整训练步从 178.3 秒降至 147.0 秒（1.21×）。此外，Weight Checker 在首次同步前清零目标权重以防止漏传被掩盖，Trace Replay 固定输入与输出序列以定位首个概率分歧，并增加请求级中止恢复、失效引擎重启、检查点回滚以及 Ascend NPU 原生支持与 ROCm 改进。

**「启示」** 这一版的核心结论是，RL 训练效率来自采样、权重同步、缓存复用与一致性诊断的系统化协同，而非单一算法加速；统一的加速器抽象也让同一套训练流程扩展到 Ascend NPU 与 ROCm。

**标签**: `#RL training`, `#distributed systems`, `#speculative decoding`, `#weight synchronization`, `#benchmarking`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [2026 年市场回顾：标普 500 创新高后回调，加息与油价冲击交织](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html) ⭐️ 7.0/10

CNBC 的年末六图回顾显示，2026 年标普 500 指数从 3 月低点上涨逾 20%，至 10 月 6 日创下 7,818.93 点的收盘纪录，11 月转为回调后又在年底前反弹。该回顾还提到，伊朗战争扰乱了全球能源航线，美联储则在 9 月和 12 月加息，将基准利率区间上调至 4.00%至 4.25%。

rss · CNBC Finance · 12月28日 17:31

**「背景」** 2026 年 2 月 28 日爆发的伊朗战争导致霍尔木兹海峡航运近乎中断，而这条海峡承运全球相当大比例的石油出口；美联储则在凯文·沃什 5 月接任主席后，面对持续高于 2%目标的通胀，于 9 月实施 2023 年以来首次加息。

**「影响」** 伊朗战争使霍尔木兹海峡航运量截至 12 月 20 日骤降近 96%，美国汽油价格从 2 月下旬的每加仑 2.98 美元升至 3 月下旬的 3.98 美元，圣诞前夕回落至 3.35 美元，但仍比一年前高 50 美分，直接推高了美国家庭的燃油开支。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/2026_Iran_war_fuel_crisis">2026 Iran war fuel crisis - Wikipedia</a></li>
<li><a href="https://www.dallasfed.org/research/economics/2026/0320">What the closure of the Strait of Hormuz means for the global ...</a></li>
<li><a href="https://www.reuters.com/business/fed-poised-unveil-rate-hike-updated-policymaker-projections-2026-12-09/">Fed raises rates, sees more hikes coming; Warsh says ...</a></li>

</ul>
</details>

**标签**: `#markets`, `#AI`, `#Federal Reserve`, `#oil`, `#Nvidia`

---