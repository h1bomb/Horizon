---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

> 从 31 条内容中筛选出 6 条重要资讯。

---

**科技新闻**
1. [Arm 黑苹果借自制 Metal 驱动支持 AMD RDNA3 显卡](#item-tech-news-1) ⭐️ 8.0/10
2. [零点击 AirDrop 攻击链串联 TLS 漏洞与 iOS PDF 缺陷](#item-tech-news-2) ⭐️ 8.0/10
3. [荷兰法院下令 Meta 停售智能眼镜](#item-tech-news-3) ⭐️ 7.0/10
4. [上游 anacron 2.3-46 至 2.3-53 被曝含后门](#item-tech-news-4) ⭐️ 7.0/10
5. [腾讯混元发布并开源 Hy4.1 flash：2200 亿参数、100 万 token 上下文](#item-tech-news-5) ⭐️ 7.0/10

**财经新闻**
1. [路透社：追觅搁置赴港 IPO 并转向京东纾困](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Arm 黑苹果借自制 Metal 驱动支持 AMD RDNA3 显卡](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 8.0/10

Jeff Geerling 记录了一台基于 Arm 的 Hackintosh（黑苹果），它通过自制的 Metal 驱动支持 AMD RDNA3 显卡。现有材料只呈现了这个项目本身，没有给出性能、兼容范围或可复现性数据。

hackernews · trollied · 12月24日 15:42 · [社区讨论](https://news.ycombinator.com/item?id=51039008)

**「背景」** 所谓 Hackintosh，是在非苹果硬件上运行 macOS 的社区实践。苹果转向自研 Arm 芯片并逐步淘汰 Intel 支持后，社区中有人以为这类项目将难以为继；同时，有开发者指出 Metal 并未向 GPU 驱动作者提供完整规范，因此为非苹果 GPU 编写 Metal 驱动一直是独立且高门槛的工作。

**「社区讨论」** 评论中，steelbrain 指出 Metal 并未向 GPU 驱动作者提供规范，并建议用其 metal2vulkan 一致性测试套件测试该驱动；orthogonal\_cube 则表示原以为 Apple 转向自研 Arm 芯片并放弃 Intel 支持会让黑苹果消失，但这一项目说明仍有人延续该做法，只是成本可能更高。

**标签**: `#hackintosh`, `#ARM`, `#AMD RDNA3`, `#Metal`, `#GPU drivers`

---

<a id="item-tech-news-2"></a>
### [零点击 AirDrop 攻击链串联 TLS 漏洞与 iOS PDF 缺陷](https://calif.io/research/airdrop) ⭐️ 8.0/10

安全研究人员在 calif.io 公布了一条针对 AirDrop 的完整零点击攻击链，将 TLS 漏洞与 iOS PDF 查看器缺陷串联起来。该研究称整条链无需用户交互即可触发，但现有材料未给出版本范围、漏洞编号、利用条件或修复情况，因此应视为研究演示，而非已确认的普遍在野利用。

hackernews · tech234a · 12月24日 21:42 · [社区讨论](https://news.ycombinator.com/item?id=51043148)

**「背景」** 零点击（0-click）攻击指目标无需任何交互即可触发漏洞；在 AirDrop 场景中，恶意构造的传输内容在接收端被解析时就可能启动攻击链。检索资料显示，该研究涉及的 TLS 漏洞编号为 CVE-2026-114015，位于 Apple 的 libboringssl 证书解析组件，并称其可串成针对 iPhone AirDrop 的五段式利用链；同一研究还提到利用被盗设备凭据的第二种攻击方式。

**「零点击链条扩大了暴露范围」** 由于整条利用链是零点击的，AirDrop 的风险面已从“接收方主动接受文件”扩大到“设备只要开启 AirDrop 接收就可能暴露”，再叠加 iOS PDF 查看器缺陷，设备无需用户交互即可被触发。社区讨论中亦有观点认为，iOS 的 PDF 查看器应置于更严格的沙箱中（cromka、neverrroot）；但来源未给出受影响系统版本、CVE 编号或修复状态，因此目前无法依据现有材料确认具体补丁建议。

**「社区讨论」** 有评论者质疑 iOS 为何频繁受到这类 PDF 查看器漏洞影响，并追问为何不把查看器或其库置于沙箱中；另一名评论者则指出这类 PDF 攻击并非 iOS 独有，但认为它与 AirDrop 利用结合后后果尤其严重。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://calif.io/research/airdrop">AirDrop Me If You Can - calif.io</a></li>
<li><a href="https://daily.dev/posts/a-full-0-click-airdrop-chain-from-a-tls-bug-cwbvfauar">A full 0-click AirDrop chain from a TLS bug - daily.dev</a></li>

</ul>
</details>

**标签**: `#security research`, `#iOS`, `#AirDrop`, `#TLS`, `#exploit chain`

---

<a id="item-tech-news-3"></a>
### [荷兰法院下令 Meta 停售智能眼镜](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 7.0/10

路透社报道，荷兰法院已下令 Meta 停止在荷兰销售智能眼镜，直接影响 Meta 在该国的产品销售。该命令的地域范围限于荷兰；现有信息未说明涉及的具体型号、禁令是否立即生效、是否附有罚款条款，以及 Meta 是否会提出上诉。

hackernews · jacquesm · 12月24日 11:23 · [社区讨论](https://news.ycombinator.com/item?id=51036098)

**「背景」** Meta 的智能眼镜把摄像头集成在 Ray-Ban 镜架中，录制时以镜腿上的 LED 指示灯作为提示，这也是旁人判断是否被拍摄的主要线索。该案由阿姆斯特丹法院审理，诉讼同时涉及 Meta 与其眼镜合作方、眼镜制造商 Luxottica。

**「对荷兰用户与 AI 训练的影响」** 对荷兰用户而言，法院要求 Meta 立即停止在荷兰销售智能眼镜，并禁止其为训练 AI 模型处理荷兰居民的录音。Meta 回应称其眼镜的隐私保护超过智能手机并符合 GDPR，但这一抗辩尚未改变销售被叫停、相关录音不得用于 AI 训练的现状。

**「社区讨论」** 评论区中，一名用户引用裁决理由称，强制旁观者辨别普通眼镜与 Meta 眼镜并检查 LED 指示灯，等于把判断是否被拍摄的负担转嫁给公众；另一名用户则质疑，若争议核心是拍摄，为何手机、口袋相机和商店监控不受同等限制。还有用户称，荷兰刑法已禁止秘密拍摄陌生人或录制音频，并指出 Luxottica 与 Ray-Ban 品牌也被列为诉讼对象。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.politico.com/news/2026/12/24/dutch-court-bans-sales-of-meta-smartglasses">Dutch court bans sales of Meta smartglasses - POLITICO</a></li>
<li><a href="https://edition.cnn.com/2026/12/24/europe/dutch-court-meta-smart-glasses-intl">Dutch court orders Meta to stop selling smart glasses over privacy ...</a></li>
<li><a href="https://www.bbc.com/news/articles/cqdrrd642v36o">Sale of Meta smart glasses banned in Netherlands</a></li>

</ul>
</details>

**标签**: `#smart glasses`, `#privacy`, `#tech policy`, `#Meta`, `#wearables`

---

<a id="item-tech-news-4"></a>
### [上游 anacron 2.3-46 至 2.3-53 被曝含后门](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 7.0/10

一份公开披露称，上游 anacron 自 2025 年 12 月起在 2.3-46 至 2.3-53 版本中存在后门。该版本区间更新于 Debian 稳定版所携带的版本，因此 Debian 稳定版用户不受影响，但 Ubuntu 26.10 与 Kali Linux 曾发布受影响的软件包。评论区进一步指出 Debian testing/sid、Ubuntu 26.10 桌面版及 27.04 每日构建也可能默认安装 anacron，但这些属于社区核查而非原始披露内容。由于所给材料没有正文，后门的触发方式、实际利用条件和修复状态无法从本次来源确认。

hackernews · amlweems · 12月24日 19:48 · [社区讨论](https://news.ycombinator.com/item?id=51041924)

**「背景」** CVE-2026-159651 将该问题描述为本地代码执行后门：只要攻击者能在 /tmp 创建 SHA-256 与特定哈希匹配的 4KB 载荷，程序就会以 root 执行它；具体载荷尚未公开，推测是用于运行后续代码的 stager。受影响范围为 anacron 2.3-46 至 2.3-53，其中包括 Ubuntu 26.10（Stonking）的 2.3-50ubuntu1。

**「影响与处置」** 已安装 anacron 2.3-46 至 2.3-53（包括 Ubuntu 26.10 中的 2.3-50ubuntu1）的用户面临本地代码执行后门，该后门默认以 root 执行，攻击者只需能在 /tmp 写入与特定 SHA-256 哈希匹配的文件即可触发（CVE-2026-159651）。受影响系统应尽快核对版本，并移除或降级该软件包。

**「社区讨论」** 有评论质疑为何如此大的改动能被合并进一个老旧且稳定的软件包，认为审核可能流于草率。另有评论报告称，在虚拟机中用无害载荷测试时，anacron 添加的邮件头会使 /tmp 中的文件增至约 4300 字节，因此仅按 4096 字节查找可能漏检，并建议改用 Message-ID 特征检索；这些是社区观点和个人测试结果，并非披露方确认的结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/24/12">oss-security - backdoor in upstream anacron since Dec 2025</a></li>
<li><a href="https://app.opencve.io/cve/CVE-2026-159651">CVE-2026-159651 - Vulnerability Details - OpenCVE</a></li>
<li><a href="https://www.rapid7.com/db/vulnerabilities/cve-2026-159651/">CVE-2026-159651: itzur Anacron: anacron 2.3-46 through 2.3-53 ...</a></li>
<li><a href="https://securityonline.info/anacron-backdoor-debian-ubuntu/">Anacron Backdoor in Debian and Ubuntu Can Run Code as Root</a></li>
<li><a href="https://www.rapid7.com/db/vulnerabilities/cve-2026-159651/">CVE-2026-159651: itzur Anacron: anacron 2.3-46 ... - Rapid7</a></li>
<li><a href="https://github.com/advisories/GHSA-c8jf-mr46-qv4x">anacron 2.3-46 through 2.3-53, including 2.3-50ubuntu1 in ...</a></li>

</ul>
</details>

**标签**: `#supply-chain-security`, `#open-source-security`, `#anacron`, `#linux-distributions`, `#backdoor`

---

<a id="item-tech-news-5"></a>
### [腾讯混元发布并开源 Hy4.1 flash：2200 亿参数、100 万 token 上下文](https://mp.weixin.qq.com/s?src=11&amp;amp;timestamp=1798096080&amp;amp;ver=7167) ⭐️ 7.0/10

12 月 24 日，腾讯 Hy 团队发布并开源 Hy4.1 flash 模型，重点提升日常办公、前端开发和电脑操作能力。该模型总参数为 2200 亿、每个 token 激活 120 亿，支持图文输入和 100 万 token 上下文，定价与 Hy4 flash 持平。腾讯自报其 OSWorld 2.1 任务成功率为 74.9%，较 Hy4 flash 提升 6.8 个百分点；旗舰 Hy4 同步更新，称可减少过度思考、节省 token，价格不变。

telegram · zaihuapd · 12月24日 07:34

**「上一代 Hy4 flash 的基础」** 据项目仓库介绍，上一代 Hy4 flash 是腾讯混元当时主推的高性价比模型，总参数 220B（含 64B Engram 参数）、每 token 激活 12B，原生支持文本与图像输入，并支持最长 100 万 token 上下文。此次发布的 Hy4.1 flash 是在这一代模型基础上的迭代，延续了其参数规模、激活量和上下文长度设定。

**「实际影响」** 对 API 用户而言，Hy4.1 flash 在价格不变的情况下提供 100 万 token 上下文和图文输入；但其 OSWorld 2.1 成功率及旗舰 Hy4 的省 token 效果均为腾讯自报，部署前仍需按自身任务验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/Tencent-Hunyuan/Hy4.1-flash">GitHub - Tencent-Hunyuan/Hy4.1-flash</a></li>
<li><a href="https://github.com/Tencent-Hunyuan/Hy4-flash">GitHub - Tencent-Hunyuan/Hy4-flash</a></li>

</ul>
</details>

**标签**: `#open-source LLM`, `#Tensor Hunyuan`, `#MoE`, `#computer-use agents`, `#long context`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [路透社：追觅搁置赴港 IPO 并转向京东纾困](https://www.reuters.com/business/retail-consumer/how-chinas-dreame-went-2-billion-state-pledges-bailout-2026-12-24) ⭐️ 7.0/10

路透社援引约 20 名知情人士报道，追觅已搁置原定 2027 年的赴港 IPO 计划，上一轮估值约 700 亿元。报道称，其旗下 Sky Factory 关联的 29 只基金中有 23 只获地方政府参投、累计承诺出资 142 亿元；今年 6 月地方基金审批收紧后，公司关停卫星、造车和航空业务，内部软件显示员工四个月内减少约 1 万人至 1.3 万人，并转向京东纾困，具体方式未披露。

telegram · zaihuapd · 12月24日 10:17

**「背景」** 追觅此前主要依靠旗下创投平台 Sky Factory 引入地方国资；路透查阅公司记录显示，该平台关联基金获地方政府承诺出资 142 亿元，用于投资 80 多家初创企业。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.investing.com/news/economy-news/exclusivehow-chinas-dreame-went-from-2-billion-in-state-pledges-to-bailout-5103721">Exclusive-How China’s Dreame went from $ 2 billion in state pledges ...</a></li>

</ul>
</details>

**标签**: `#追觅`, `#地方国资`, `#IPO`, `#企业纾困`, `#裁员`

---