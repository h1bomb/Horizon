---
layout: default
title: "Horizon Summary: 2026-12-26 (ZH)"
date: 2026-12-26
lang: zh
---

> 从 30 条内容中筛选出 5 条重要资讯。

---

**科技新闻**
1. [谷歌称 Debian anacron 包被植入后门](#item-tech-news-1) ⭐️ 8.0/10
2. [vLLM v0.36.0 发布：FP8-KV 注意力与多厂商支持](#item-tech-news-2) ⭐️ 7.0/10
3. [去中心化网络项目 Freenet 发布 1.0](#item-tech-news-3) ⭐️ 7.0/10
4. [《Grug 脑开发者》：以简单直白的代码对抗复杂度](#item-tech-news-4) ⭐️ 7.0/10
5. [日本数字厅系统遭非法访问，约 30 万人信息可能外泄](#item-tech-news-5) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [谷歌称 Debian anacron 包被植入后门](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

谷歌安全团队报告称，Debian 的 anacron 软件包 2.3-46 至 2.3-53 版本被植入后门，攻击者可借此以 root 权限运行一个约 4 KB 的载荷。该团队称，后门自 2025 年 12 月起存在于一项错误修复代码中，已在本地验证其可用，并于 12 月 23 日通知 Debian。不过，现有转述未说明载荷内容、注入机制和受影响的 Debian 套件，载荷用于加载更多代码也只是推测。

telegram · zaihuapd · 12月25日 04:40

**「背景」** anacron 是 Linux 系统中用于补跑错过定时任务的工具，通常以 root 权限执行任务，因此其软件包被植入后门会直接形成本地提权路径。该问题已被分配为 CVE-2026-159651，相关说明指出 Debian stable 与 Ubuntu LTS 不受影响。

**「影响范围与修复版本」** 该后门已被编号为 CVE-2026-159651，影响不止 Debian：外部汇总显示 2.3-46 至 2.3-53 版本还进入过 Debian testing 和 Kali Linux，并随 2026 年 10 月 15 日发布的 Ubuntu 26.10 Desktop 一同分发（包括 Ubuntu 的 2.3-50ubuntu1）。Debian 维护者 Salvatore Bonaccorso 于 12 月 24 日表示已回退被引入的代码并发布修复版本，CVE 记录与 Debian sid 软件包页面均将修复版本列为 2.3-53.1，因此装有 anacron 的系统应核对软件包版本并升级到该版本或各发行版提供的对应修复版本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/">Google finds year-old Anacron backdoor affecting Debian , Ubuntu...</a></li>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/24/12">oss - security - backdoor in upstream anacron since Dec 2025</a></li>
<li><a href="https://www.tenable.com/blog/cve-2026-159651-frequently-asked-questions-about-the-anacron-supply-chain-backdoor">CVE-2026-159651: anacron backdoor FAQ ( Debian , Kali...) | Tenable</a></li>
<li><a href="https://computingforgeeks.com/anacron-backdoor-debian-check-fix/">Anacron Backdoor CVE-2026-159651: Check Debian, Ubuntu and ...</a></li>
<li><a href="https://www.tenable.com/blog/cve-2026-159651-frequently-asked-questions-about-the-anacron-supply-chain-backdoor">CVE-2026-159651: anacron backdoor FAQ (Debian, Kali, Ubuntu ...</a></li>
<li><a href="https://brandefense.io/security-news/anacron-package-backdoor-debian-response/">anacron package backdoor: Debian Fix and Scope - Brandefense</a></li>

</ul>
</details>

**标签**: `#supply-chain security`, `#Debian`, `#anacron`, `#backdoor`, `#Linux security`

---

<a id="item-tech-news-2"></a>
### [vLLM v0.36.0 发布：FP8-KV 注意力与多厂商支持](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 7.0/10

vLLM 发布 v0.36.0，重点新增 Hopper SM90 上通过 FlashAttention 4 实现的原生 FP8-KV 注意力、全注意力层使用 NVFP4 KV 缓存并搭配滑动窗口层 FP8 的方案，以及 \`--attention-backend CAKE\`（FlashInfer Cake FMHA）后端。该版本还扩展了 Qwen4 MoE、Amazon-FMR Ergo、Molmo3 等模型在 NVIDIA、AMD ROCm 和 Intel XPU 上的支持，并在 Rust 前端加入 Anthropic \`/v1/messages\`、\`/v1/responses/render\` 和 beam search 等功能。发布包默认提供 CUDA 13.2（Python 3.14）的 PyPI wheel 与 Docker 镜像，同时提供 ROCm 10.1、XPU 和 CPU 的安装源或镜像。

github · khluu · 12月25日 10:21

**「背景」** vLLM 是开源的大语言模型推理服务引擎，注意力计算依赖 KV 缓存保存解码过程中所需的键和值，缓存精度与注意力后端会直接影响显存占用和吞吐。此次 v0.36.0 在 Hopper SM90 上引入基于 FlashAttention 4 的原生 FP8-KV 注意力、NVFP4 KV 缓存，并新增 \`--attention-backend CAKE\` 选项，延续了通过可选注意力后端和 KV 缓存数据类型调节推理效率的机制。

**「影响」** 对部署方而言，默认 CUDA 镜像和 PyPI wheel 已转向 CUDA 13.2 与 Python 3.14，且 wheel 使用 \`cp311-abi3\` 标签；使用 gpt-oss 的服务需要迁移到原生 Harmony renderer 和统一 parser，因为旧的 \`oss-harmony\` 已被移除。AMD 部署对应 ROCm 10.1 镜像（已升级至 PyTorch 2.14），Intel XPU 部署则需按说明配置新的 wheel 索引。

**标签**: `#vLLM`, `#LLM inference`, `#KV cache`, `#open source`, `#release notes`

---

<a id="item-tech-news-3"></a>
### [去中心化网络项目 Freenet 发布 1.0](https://freenet.org/about/news/freenet-1-0/) ⭐️ 7.0/10

去中心化网络项目 Freenet 发布了 1.0 版本。目前可见的发布信息没有列出功能清单、支持平台或安装方式，因此无法从公告本身核实具体技术变化；社区讨论则把当前版本描述为基于 WebAssembly 的 Rust 重写，并指出它与 2000 年代初的同名项目不同，旧项目已更名为 Hyphanet。

hackernews · theanonymousone · 12月25日 18:01 · [社区讨论](https://news.ycombinator.com/item?id=51052051)

**「背景」** 今天的 Freenet 并非早期同名网络：据 Freenet 官方历史，项目在 2023 年将 Locutus 更名为 Freenet 2023，并把原 Freenet 分拆为 Hyphanet，以集中资源开发新的 Rust 架构。此次 1.0 发布属于这一代平台；官方称其与旧 Hyphanet 不兼容，但承诺现有已部署应用在底层平台升级后仍可运行。

**「影响」** 一位用户报告，执行 \`freenet service uninstall\` 并关闭 Mac 应用后，服务仍在运行，最终还需手动删除由 root 拥有的符号链接。这提示希望停止向对等节点提供服务的试用者，可能需要具备 root 权限并自行清理残留组件，安装前应留意这一点。

**「社区讨论」** 评论区围绕匿名性存在争论：有用户认为，若 Freenet 不能提供强匿名性，就缺少相对于现有互联网的独特价值，并把匿名同时视为有害内容和言论自由的载体。另有用户赞赏其 WebAssembly 架构，但指出各 Wasm 平台采用各自 ABI（如 NaN boxing、Extism、Cloudflare 与 JS 绑定），使工具链难以自动适配。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://freenet.org/about/people/ian-clarke/">Ian Clarke | Freenet</a></li>
<li><a href="https://freenet.org/about/history/">Freenet&#x27;s History</a></li>
<li><a href="https://xenospectrum.com/en/freenet-app-backwards-compatibility/">Freenet 1.0 Released: Decentralized Web Platform Needs No ...</a></li>

</ul>
</details>

**标签**: `#Freenet`, `#peer-to-peer`, `#privacy`, `#Rust`, `#WebAssembly`

---

<a id="item-tech-news-4"></a>
### [《Grug 脑开发者》：以简单直白的代码对抗复杂度](https://grugbrain.dev/) ⭐️ 7.0/10

《The Grug Brained Developer》这篇 2022 年发布的编程随笔近日再次出现在 Hacker News 上，并引发讨论。文章以“原始人”口吻调侃，但内容实质地主张：把复杂度视为软件开发中的头号敌人，在实现中偏好简单、显式和容易理解的代码，避免不必要的抽象与过度设计。文章并非时效新闻，来源只提供了讨论帖本身，没有附上原文细节，因此其具体章节和举例无法在此核实。

hackernews · tosh · 12月25日 13:35 · [社区讨论](https://news.ycombinator.com/item?id=51049398)

**「背景」** 这篇原文标注为 2022 年的文章并非新发布，而是以虚构的“穴居人程序员”口吻写成的软件工程长文，核心论点是复杂度是软件开发的头号敌人，并主张用直白、显式的代码和克制的抽象来应对。它在开发者社区中长期流传，常被用作讨论“何时该抽象、何时该保持简单”的入门材料。

**「对工程实践的影响」** 对日常写码的工程师来说，这篇文章给出一种可执行的代码审查取向：当性能并非毫秒级敏感时，优先选择直白、显式的实现，并考虑代码在作者离开后数年内仍需被他人调试和维护。评论区的分歧则提示，把“简单”作为目标并不自动等于减少抽象，关键仍是在过度抽象与抽象不足之间取舍。

**「社区讨论」** 一位评论者（sean\_the\_geek）表示自己奉行两条原则——复杂度“非常非常”糟糕，以及所谓的“表达式复杂度原则”，并建议初级工程师设想自己离开五年后接手代码的人会如何维护。另一位评论者（vnorilo）则提出不同看法，认为他见过的大多数意大利面式代码库，来自在代码上层层叠加太多直白简单的“grug 式”增量改动，属于抽象和架构太少而非太多；也有人（vanyle）认为这是初级程序员入职时最该读的一篇。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://grugbrain.dev/">The Grug Brained Developer</a></li>
<li><a href="https://isaacadjei.me/consumed/articles/the-grug-brained-developer">Consumed | The Grug Brained Developer | Isaac Adjei</a></li>

</ul>
</details>

**标签**: `#software-engineering`, `#code-complexity`, `#programming-practices`, `#developer-education`, `#hacker-news`

---

<a id="item-tech-news-5"></a>
### [日本数字厅系统遭非法访问，约 30 万人信息可能外泄](https://www.digital.go.jp/press/20261225_01) ⭐️ 7.0/10

日本数字厅 12 月 25 日表示，其运营的 Mynaportal 电子申请系统和法人设立一站式服务遭到外部非法访问，约 30 万人的姓名、住址等信息可能外泄，其中涉及约 9000 人的个人编号（My Number）和 1.1 万人的账户号码。该厅于 12 月 19 日检测到异常，并在当天停用相关服务；目前尚未确认出现二次损害，正争取明年 1 月尽早恢复。上述数字可能随调查发生变化，通告未披露攻击手法。

telegram · zaihuapd · 12月25日 09:10

**「背景」** Mynaportal（マイナポータル）是日本数字厅运营的在线行政手续门户，与个人编号（My Number）制度绑定；此次被非法访问的是经由该门户使用的两个系统，分别提供电子申请和法人设立一站式服务。据 NHK 报道，数字大臣古川就此事说明称，可能外泄的信息中包含约 9000 人的个人编号；ITmedia 则确认这两个系统遭非法访问后相关服务被中断。

**「服务影响」** 在恢复之前，需要办理相关电子申请或法人设立手续的用户无法使用这两项在线服务，需等待数字厅争取在明年 1 月尽早完成恢复。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.web.nhk/newsweb/na/nd-20261225de97443">マイナポータル不正アクセス 约30万人分 情报漏えいか | NHKニュース</a></li>
<li><a href="https://www.itmedia.co.jp/enterprise/articles/2612/25/news090.html">マイナポータル関连システムに不正アクセス、约30万人分漏えいか 中断...</a></li>

</ul>
</details>

**标签**: `#网络安全`, `#数据泄露`, `#日本`, `#政府系统`, `#数字身份`

---