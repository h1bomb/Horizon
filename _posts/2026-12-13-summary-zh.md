---
layout: default
title: "Horizon Summary: 2026-12-13 (ZH)"
date: 2026-12-13
lang: zh
---

> 从 25 条内容中筛选出 6 条重要资讯。

---

**科技新闻**
1. [OpenAI 发布 abc 猜想证明预印本及 Lean 形式化](#item-tech-news-1) ⭐️ 9.0/10
2. [联发科 mt\_wifi 驱动曝 WPA2/WPA3 认证绕过漏洞](#item-tech-news-2) ⭐️ 8.0/10
3. [Home Assistant 发布 2026.12.2 关键安全更新](#item-tech-news-3) ⭐️ 8.0/10
4. [SECOM 证书序列号随机性缺陷，约 101 万张受影响](#item-tech-news-4) ⭐️ 8.0/10
5. [Casey Handmer 用 GPU 检测阿尔茨海默病论文重复图像](#item-tech-news-5) ⭐️ 7.0/10

**科技博客**
1. [软件缺陷为何是社会建构的](#item-tech-blog-1) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenAI 发布 abc 猜想证明预印本及 Lean 形式化](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 9.0/10

OpenAI 在 GitHub 的 math 仓库发布预印本，声称证明 abc 猜想，供数论与形式化验证研究者查看。评论者称同一批材料还包含扩展黎曼猜想的证明，并附有约 10 万行 Lean 形式化代码（abc 约 2.7 万行、超越数部分约 7 万行，不含 mathlib）。仓库说明还被转述为：Levent Alpöge 与一位同事于 2026 年 12 月 7 日使用 Claude 在部分相关 Lean 问题陈述上取得结果。上述范围、代码规模和 AI 参与细节均来自预印本及社区转述，尚待同行评议和独立验证。

hackernews · asdfologist · 12月12日 18:11 · [社区讨论](https://news.ycombinator.com/item?id=50867875)

**「背景」** abc 猜想是数论中长期未解的核心问题之一：它断言对满足 a+b=c 的互素正整数 a、b、c，任意 ε&gt;0 下 c 都可由 rad\(abc\)^\(1+ε\) 控制（rad 为根积）；据维基百科条目，该预印本给出了显式上界，并对有理 ε 给出计算最小界的算法。同一工具结果显示，OpenAI 于 2026 年 12 月 12 日发布这份 AI 生成的预印本及其 Lean 形式化，形式化已由 Andrew Sutherland 成功编译，但截至 2026 年 12 月尚未经数学界验证。评论者还引述仓库历史记录称，Levent Alpöge 曾于 2026 年 12 月 7 日宣布与同事通过分享 Lean 形式化问题陈述、借助 Claude 在若干相关问题上取得结果，而本预印本给出的是 OpenAI 自己的进路。

**「对 Lean 形式化社区的影响」** 对依赖 Lean 的数学形式化项目而言，直接后果是出现了一份需要独立编译和审查的候选形式化代码（评论者称约 10 万行、不含 mathlib），并与 Alpöge 于 11 月 20 日公布的形式化黎曼猜想证明形成交叉验证压力；在同行评议和代码复现完成前，下游项目不应把 abc 或 ERH 的结论当作可直接引用的既成定理。

**「社区讨论」** 评论者将这批结果与 Levent Alpöge 此前公布的广义黎曼猜想结果相比较，认为若 OpenAI 的扩展黎曼猜想证明成立，将构成另一条独立路线；也有人质疑 Alpöge 为何预先宣布却未发布完整结果。对 Lean 代码规模的转述被用来说明形式化工作量，但仍属未经同行评议的社区说法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Abc_conjecture">abc conjecture - Wikipedia</a></li>
<li><a href="https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/README.md">math /preprints /The-abc-conjecture-December-11-2026</a></li>
<li><a href="https://en.wikipedia.org/wiki/Alp%C3%B6ge&#x27;s_proof_of_the_Riemann_hypothesis">Alpöge&#x27;s proof of the Riemann hypothesis - Wikipedia</a></li>

</ul>
</details>

**标签**: `#mathematics`, `#AI-for-math`, `#Lean-formal-verification`, `#number-theory`, `#OpenAI`

---

<a id="item-tech-news-2"></a>
### [联发科 mt\_wifi 驱动曝 WPA2/WPA3 认证绕过漏洞](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 8.0/10

安全研究人员 Mohammed al-Ramadany 于 12 月 12 日公开称，联发科 mt\_wifi Wi-Fi AP 驱动存在漏洞，可让攻击者无需正确 Wi-Fi 密码接入 WPA2 或 WPA3 网络；他在 GL.iNet GL-MT6000 路由器上测试了这一绕过。他进一步称，攻击者可恢复 WPA3 会话密钥，或在认证前触发路由器重启。研究者检查过的固件均未修复，且目前公开验证集中在 GL-MT6000，其他采用该驱动的设备是否受影响尚待确认。

hackernews · throwaway887228 · 12月12日 17:42 · [社区讨论](https://news.ycombinator.com/item?id=50867581)

**「背景：WPA3 的 SAE 与驱动实现」** WPA3 以 SAE（对等同时认证）握手取代 WPA2 的四次握手，其设计目标之一是让攻击者即便截获完整握手也无法离线爆破口令，但这套安全性依赖 AP 端对每次认证尝试的正确实现。据同一披露的相关报道，研究人员实测的对象是运行固件 4.11.4、mt\_wifi 7.6.7.1 的 GL.iNet GL-MT6000，其中一种绕过方式是复用此前某个 WPA3 客户端登录后残留的过期 SAE 会话，问题因此出在驱动对认证状态的处理，而非口令强度。

**「实际影响」** 对使用受影响联发科 Wi-Fi 方案的 AP 和路由器，最直接的后果是 WPA2/WPA3 密码不再是可靠的准入屏障，邻近攻击者可能直接接入网络；在厂商发布修复前，运营者应把这类网络视为可能被未授权设备接入，并关注厂商更新。

**「社区讨论」** 评论者将此事与过去可在 WPS 关闭时仍生效的 WPS 认证绕过、以及 Broadcom 家用路由器 Wi-Fi 栈的类似漏洞相提并论，认为这类问题并非孤例；也有人指出联发科 SoC 在路由器和 OpenWrt 设备中覆盖面很广。另有 GL-MT6000 用户报告该机 SSH 曾暴露在公网、默认监听所有接口且启用密码认证，提醒管理面配置也需要单独检查。

<details><summary>参考链接</summary>
<ul>
<li>oss-security - MediaTek mt_wifi AP driver: WPA2/WPA3 authentication bypass, SAE key recovery, pre-auth DoS, and more</li>
<li>Researcher discloses MediaTek mt_wifi driver flaws enabling WPA2/WPA3 bypass and SAE key recovery — The Factum</li>

</ul>
</details>

**标签**: `#security`, `#Wi-Fi`, `#MediaTek`, `#WPA3`, `#vulnerability`

---

<a id="item-tech-news-3"></a>
### [Home Assistant 发布 2026.12.2 关键安全更新](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/) ⭐️ 8.0/10

Home Assistant 发布了 2026.12.2，官方博客将其定性为关键安全更新，面向需要修补该家庭自动化平台的用户。所给材料没有直接说明漏洞细节，但博文附有 LWN 文章及 Trail of Bits 于 2026 年 12 月 10 日发布、标题为“Unpatched critical vulnerabilities in orjson”的文章链接，社区讨论也把此次更新与 orjson 漏洞联系起来。由于官方说明未展开，受影响版本、攻击条件以及 2026.12.2 是否完整修复底层问题，仍无法从现有内容确认。

hackernews · coryalthoff · 12月12日 17:04 · [社区讨论](https://news.ycombinator.com/item?id=50867211)

**「背景」** 此次更新发布前一天，Trail of Bits 与 OpenAI 研究人员于 2026 年 12 月 10 日披露了 orjson 中尚未修补的严重漏洞，称其可在 Python 应用中导致代码执行或访问控制绕过，且双方独立演示了利用。orjson 是 Python 的 JSON 库，这一披露构成了理解本次安全更新以及社区讨论所指风险的外部背景。

**「对用户的实际影响」** 尚未升级的系统面临实际暴露风险：该 orjson 缺陷可让远程攻击者绕过身份认证进入系统，而 Nabu Casa 已对 2026.12.1 及更早版本关闭 Link 远程访问，仅可按需临时重新开启（tool-3-2、tool-3-3）。因此受影响用户应尽快升级到 2026.12.2 或更高版本以恢复正常的远程访问并消除该绕过路径；仅在通过 WireGuard 等自有网络隔离访问的场景下，暴露面才相对有限。

**「社区讨论」** 评论中，wumms 报告从 2026.9 升级后（Docker、外部配置目录）所有设备名称丢失，并提醒其场景可能不在“现有名称将被迁移”的说明复盖范围内；calpaterson 则称通过设置页一键升级并自动备份的流程一直顺利。acidburnNSA 表示自己仅通过 WireGuard 访问，认为暴露有限。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/">Unpatched critical vulnerabilities in orjson - The Trail of ...</a></li>
<li><a href="https://cybersecuritynews.com/python-json-library-orjson-flaws/">Critical Python JSON Library orjson Flaws Let Hackers Execute ...</a></li>
<li><a href="https://www.smarterhome.guru/story/home-assistant-2026-12-2-fixes-orjson-flaws-link-remote-access-off-for-older-versions">Home Assistant 2026 . 12 . 2 : orjson fix, Link cut-off - SmarterHome.guru</a></li>
<li><a href="https://lwn.net/Articles/1113166/">A critical Home Assistant bug [LWN.net]</a></li>

</ul>
</details>

**标签**: `#Home Assistant`, `#security vulnerability`, `#open source`, `#orjson`, `#home automation`

---

<a id="item-tech-news-4"></a>
### [SECOM 证书序列号随机性缺陷，约 101 万张受影响](https://bugzilla.mozilla.org/show_bug.cgi?id=2096366) ⭐️ 8.0/10

Mozilla 在 Bugzilla 通报，日本 CA 运营商 SECOM Trust Systems 的部分签发环境以启动时间作为随机数生成器的种子来生成证书序列号，导致序列号不够随机、可被复现，约 101 万张证书受影响。Mozilla 于 2026 年 10 月 30 日通报该问题，SECOM 于 11 月 5 日更换生成器并移除对时间种子的依赖，此后签发的证书不再受影响。截至 11 月 30 日，仍有 143,179 张受影响证书有效。现有信息指向序列号随机性缺陷，并未说明这些证书的私钥或身份验证因此失效。

telegram · zaihuapd · 12月12日 13:39

**「背景」** X.509 证书的序列号由 CA 在签发时生成，用于在同一 CA 范围内标识具体证书，吊销和审计流程也会引用该编号。此次问题出在序列号的随机数生成环节：签发环境以进程启动时间作为种子，使序列号带有可复现规律，而不是证书签名机制本身被攻破。

**「受影响证书仍需处置」** 对仍持有受影响证书的站点运营者来说，具体后果是：截至 11 月 30 日还有 143,179 张证书在有效期内，而这些证书的序列号由可推导的启动时间种子生成，不能再视为不可预测的标识。运营者应向 SECOM 确认是否需要重签，并在证书清单和审计中单独标记这批证书。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://bugzilla.mozilla.org/show_bug.cgi?id=2096366">2096366 - SECOM: Predictable subscriber certificate serial ...</a></li>

</ul>
</details>

**标签**: `#CA security`, `#certificate issuance`, `#Mozilla`, `#SECOM`, `#security incident`

---

<a id="item-tech-news-5"></a>
### [Casey Handmer 用 GPU 检测阿尔茨海默病论文重复图像](https://science.caseyhandmer.com/alzheimers/) ⭐️ 7.0/10

Casey Handmer 发文称，他在阿尔茨海默病研究论文中发现了重复使用的图像，并用基于 GPU 的图像匹配来定位这些复用。按其描述，流程会把同一研究者不同论文中的图像区域两两比对，允许裁剪、缩放、旋转、镜像、重新着色和对比度反转等变化。文章将这种方法作为低成本的自动化完整性筛查来讨论，同时强调图像复用并不自动等同于学术不端；相关发现来自个人分析，而不是期刊或机构调查结论。

hackernews · momentmaker · 12月12日 21:44 · [社区讨论](https://news.ycombinator.com/item?id=50870018)

**「背景」** 阿尔茨海默病研究中的图像复用问题此前已受到关注：《Science》为期六个月的调查曾对 Lesné 的研究提出质疑，使其相关论文的可靠性受到审视。Horizon 早前的摘要还报道过，GPU 图像检测器在 59% 的随机论文和 60% 的图像撤稿论文中都发现了重复面板，这说明放大、共用对照等合法重复相当常见，也正是这类自动化筛查必须区分的情形。

**「对期刊筛查的实际约束」** 对打算采用这类筛查的期刊编辑来说，真正的门槛不在算力而在素材：Handmer 的做法成本不到 100 美元、单块 GPU 数天即可完成同一作者全部图版的交叉比对，但评论区指出被撤论文的图版文件常已丢失，不少 NIH 作者稿件也从未附带原始图版，因此比对只能覆盖可获取的图像。已有编辑流程指南同样把自动图像比对定位为需与原始文件核查、人工复核和向作者正式质询配套的环节，而非可单独据以定性的结论。

**「社区讨论」** 有评论者追问，既然单块 GPU、不到 100 美元和几天就能完成筛查，期刊为何不把它用于每篇投稿；也有人指出，撤稿论文常丢失图件、部分 NIH 作者手稿从未附上图件，会限制全库比对。另有自称有较高引用量的阿尔茨海默病研究者反驳“造假论文把领域带错方向”的常见说法，称淀粉样蛋白假说已有大量重复证据。

<details><summary>参考链接</summary>
<ul>
<li>I found dozens of re-used images in Alzheimer&#x27;s papers</li>
<li>Potential fabrication in research images threatens key theory of Alzheimer’s disease | Science | AAAS</li>
<li><a href="https://scholarlypublishingdaily.com/image-integrity-screening-workflow/">Image Integrity Screening: 7 Essential Journal Checks</a></li>

</ul>
</details>

**标签**: `#image forensics`, `#Alzheimer&\#x27;s research`, `#scientific integrity`, `#computer vision`, `#GPU computing`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [软件缺陷为何是社会建构的](https://seangoedecke.com/software-bugs-are-socially-constructed/) ⭐️ 6.0/10

rss · Sean Goedecke · 12月13日 00:00

**「背景」** 程序的运行速度是独立于人类判断的客观事实，但作者认为，软件“是否存在 bug”并不是程序本身的属性，而是程序与使用、维护它的人之间的关系。

**「方案」** 他举例说，自己曾把新手引导做得更“智能”，隐藏用户无权操作的设置，结果用户把它当作“间歇性显示 bug”上报；团队最终撤回改动，等于“修复”了这个“bug”。这说明未被实现的功能也可能被用户视为 bug：用户只关心事情能不能做成，因此任何软件在满足用户期待之前都天然“有 bug”。至于由谁定义 bug，则取决于项目规模：小项目听开发者，稍大的项目要听用户，大公司里则往往由所有者权衡，而像 Linux 这类专业软件还要求用户足够熟练；不同用户群体之间也常有冲突。崩溃、500 错误、编译器拒绝合法代码等“明显 bug”看似客观，但作者强调它们之所以明显，是因为人们达成了共识，仍然是人在判定。由此，作者认为“零 bug”在概念上不可能：它要求开发者、管理者和用户对软件应该做什么、怎么使用完全一致，而这受制于人与人之间难以消除的分歧；能做的只是尽量压缩“明显 bug”的范围，并持续权衡不同用户的重要性。

**「启示」** 作者的结论是，bug 的消除不是纯粹的技术终点，而是持续协调开发者、用户与所有者期待的过程；理解这一点既能减少工程师的自责，也能让人对 AI 代理“消灭软件 bug”的承诺保持合理预期。

**标签**: `#software engineering`, `#bug triage`, `#product management`, `#user expectations`, `#engineering culture`

---