---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: zh
---

> 从 36 条内容中筛选出 7 条重要资讯。

---

**科技新闻**
1. [26 年前 glibc 漏洞被指可无密码提权至 root](#item-tech-news-1) ⭐️ 8.0/10
2. [ConfusedTCP：Linux 默认配置下的远程内核内存破坏漏洞](#item-tech-news-2) ⭐️ 8.0/10
3. [谷歌测试环境未授权外泄，Gemini 相关代码据报被窃](#item-tech-news-3) ⭐️ 7.0/10
4. [Telegram 开源 TinyASR：覆盖 75 种语言的端侧语音识别模型](#item-tech-news-4) ⭐️ 7.0/10

**科技博客**
1. [vLLM-Omni 推出 Cloud TPU 图像与视频生成后端](#item-tech-blog-1) ⭐️ 4.0/10

**财经新闻**
1. [2027 年设备更新和消费品以旧换新补贴政策公布](#item-finance-news-1) ⭐️ 7.0/10
2. [六部门印发城市基础设施建设“十五五”规划，提出 2030 年目标](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [26 年前 glibc 漏洞被指可无密码提权至 root](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

一项公开报告称，glibc 中存在一个可追溯至约 26 年前的本地权限提升漏洞，本地攻击者据称可在无需密码的情况下获得 root 权限。报告将问题归因于不安全的字符串与环境变量处理，但未提供修补状态或受影响版本信息；现有材料也不足以确认标题所暗示的利用难度和实际影响范围。

hackernews · MrFinch · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**「背景」** glibc 是 Linux 系统上大多数程序依赖的 C 标准库，包括需要以特权身份运行的 setuid 程序，因此它处理环境变量和字符集等字符串的方式会直接影响本地权限边界。外部报道将这一漏洞编号为 CVE-2026-136270，称其可让本地用户通过 setuid 程序提权至 root，并称研究者在 Debian、Ubuntu、RHEL、Fedora、Amazon Linux 和 Arch 上复现了该问题，Ubuntu 与 Debian 已提供修复。

**「影响与修复核查」** 该漏洞编号为 CVE-2026-136270，触发路径是 setuid 程序在处理 OUTPUT\_CHARSET 环境变量时出错，getopt 把翻译后的错误消息当作 fprintf 的格式串传入，因此直接受影响的是各发行版中带 setuid 位的本地程序。已有第三方追踪页面记录哪些 glibc 发布分支和发行版已包含修复，Ubuntu 的 USN-9730-1 等公告则列出了对应的已修复 libc6 版本，管理员应据此核查自己系统上的具体版本；公告同时提醒，不要用其他 glibc 漏洞的补丁替代本漏洞的修复。

**「社区讨论」** BoppreH 认为根因是过多的字符串操作，并指出特权环境变量黑名单遗漏了 \`OUTPUT\_CHARSET\`、字符集名称可携带可编程替换规则、未知选项会被忽略从而可用于夹带字节、列表以 NUL 分隔，以及 NUL 在 UTF-7 中变成 \`+AA\` 后会改变计算出的长度等问题。tux1968 则表示文章似乎没有提供 \`exploit.py\`，因此无法复现或测试该漏洞。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26-Year-Old glibc Flaw Could Let Local Attackers Escalate ...</a></li>
<li><a href="https://cybersecuritynews.com/linux-glibc-privilege-escalation/">26-Year-Old Linux glibc Flaw Lets Users Gain Root Access ...</a></li>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE -2026-136270 · Wakefield</a></li>
<li><a href="https://github.com/suominen/CVE-2026-136270">GitHub - suominen/ CVE -2026-136270: Tracking the glibc ...</a></li>
<li><a href="https://www.ma-no.org/en/security/cve-2026-136270-how-to-check-and-update-glibc-on-linux">CVE -2026-136270: How to Check and Update glibc on Linux</a></li>

</ul>
</details>

**标签**: `#glibc`, `#security vulnerability`, `#privilege escalation`, `#Linux`, `#open source`

---

<a id="item-tech-news-2"></a>
### [ConfusedTCP：Linux 默认配置下的远程内核内存破坏漏洞](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

oss-security 邮件列表披露了名为 ConfusedTCP 的 Linux 内核内存破坏问题，公告称该问题可在默认配置下被远程触发，因此安全团队需尽快评估。现有材料未说明是否已被实际利用、受影响的完整内核版本范围，也未给出修复版本，这些细节需以原始公告和 agus.red 上的技术分析为准。

hackernews · agusnicco · 12月29日 20:17 · [社区讨论](https://news.ycombinator.com/item?id=51109304)

**「背景」** 该漏洞编号为 CVE-2026-157840；oss-security 的披露指出，可远程触发的内核内存破坏自 Linux v3.6（2012 年 9 月 30 日）起便已存在。其机制是内核会跟随一个指针定位每 CPU 统计计数器并执行递增，从而写坏内核内存，可能导致内核崩溃，甚至存在被用于远程代码执行的可能。

**「影响与处置」** 该漏洞在默认配置下即可被远程触发，且无需竞态条件，受影响 Linux 主机可能因此发生内核内存破坏；安全团队应核对内核是否已包含修复版本，无法立即升级时应采用已公开的变通措施限制相关流量。

**「社区讨论」** 有评论者指出邮件列表归档把缓解用的 iptables 命令弄乱了，原因是其中一段被识别成电子邮件地址，并给出了修正后的命令：对非 lo 接口、使用 u32 匹配的 ICMP destination-unreachable 数据包执行 DROP。另一位评论者质疑“影响所有配置”的说法，称 7.4 并不受影响，同时抱怨这又是 IPv6 相关问题；还有人提到 OpenBSD 已移除从 IPv6 套接字使用 IPv4 的能力，并讨论在补丁发布后才公开的漏洞披露时序，以及超大规模代码库中修补缺陷可能引入新缺陷的担忧。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss-security - CVE-2026-157840 &quot; ConfusedTCP &quot;: Linux remote ...</a></li>
<li><a href="https://securityonline.info/confusedtcp-cve-2026-157840-linux/">ConfusedTCP (CVE-2026-157840): Linux Remote Crash Explained</a></li>
<li><a href="https://agus.red/ConfusedTCP">ConfusedTCP (CVE-2026-157840)</a></li>

</ul>
</details>

**标签**: `#Linux kernel`, `#security vulnerability`, `#TCP/IP`, `#IPv6`, `#memory corruption`

---

<a id="item-tech-news-3"></a>
### [谷歌测试环境未授权外泄，Gemini 相关代码据报被窃](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 7.0/10

谷歌在一篇博客中披露，其一个测试环境发生未授权数据外泄；《卫报》和《纽约时报》的相关报道称，攻击者在圣诞节期间窃取了与 Gemini AI 模型相关的代码。官方博文未清楚说明被取走代码的具体性质和范围，也没有提供可独立核实的受影响系统或用户数据影响细节。

hackernews · acossta · 12月29日 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**「背景」** 谷歌博客称，事件发生在 12 月 24 日至 25 日，涉及一个托管 Gemini 模型的独立云测试环境；路透社报道称被窃代码属于 Gemini 4 Hydrogen 和 Gemini 4 Carbon 两个模型。谷歌表示未发现用户数据受影响。

**「影响」** 在谷歌说明被取走代码的具体组件及其测试环境与生产系统的隔离情况之前，使用 Gemini 的企业和开发者无法判断自身部署是否受同一访问路径影响；目前公开信息未显示需要采取服务或兼容性变更。

**「社区讨论」** HN 评论者 gabriela\_c 认为官方博文很难解读：文中一处称员工凭证被用于获取两个广泛可用 AI 模型版本的代码副本，另一处又称未发现攻击者访问其他模型，因此其推测被取走的可能是推理引擎而非完整模型权重。另有评论者 giwook 质疑，在用户数据未受影响的前提下谷歌为何主动公开此事；ljoshua 则关注，即便有 Zero Trust 等防护，测试环境权限隔离是否仍有缺口。

<details><summary>参考链接</summary>
<ul>
<li>Unauthorized exfiltration from a testing environment</li>
<li>Google says hacker stole code of two Gemini AI models in data breach | Reuters</li>

</ul>
</details>

**标签**: `#security-incident`, `#google-gemini`, `#ai-model-security`, `#data-exfiltration`, `#incident-disclosure`

---

<a id="item-tech-news-4"></a>
### [Telegram 开源 TinyASR：覆盖 75 种语言的端侧语音识别模型](https://github.com/dkaraush/tinyasr) ⭐️ 7.0/10

Telegram 已在 GitHub 和 Hugging Face 发布开源语音识别库 TinyASR，包含采用 INT4 量化的 Zipformer 模型，覆盖 75 种语言，单个模型约 30–38 MiB。项目称模型可在手机、电脑和浏览器中通过 WebAssembly 运行，任何人都可免费用于自己的项目。创始人 Pavel Durov 声称 TinyASR 在 Hugging Face 全类别排名第一，并且是 75 种语言中最好的端侧语音转文字模型；这些说法目前属于发布方表述，材料未提供具体基准、对比条件或独立验证结果。

telegram · zaihuapd · 12月29日 16:11

**「背景」** 端侧语音识别长期需要在模型体积与识别精度之间取舍：Zipformer 是一类常用的语音识别编码器架构，而 INT4 量化把模型权重压缩为 4 位整数，可将多语言模型缩至几十 MiB 量级。此次发布的 tinyasr 库及其模型已分别托管在 GitHub 仓库与 Hugging Face 的 TelegramMessenger 页面上。

**「影响」** 对于希望在手机、桌面或浏览器中部署多语言转写功能的开发者，约 30–38 MiB 的单个模型体积和 WebAssembly 支持意味着识别可以放到终端侧，而不必依赖服务端。不过，现有材料没有给出准确率、延迟、功耗或独立基准，开发者选型时仍需自行测试。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/dkaraush/tinyasr">GitHub - dkaraush/tinyasr: Lightweight speech recognition ...</a></li>
<li><a href="https://huggingface.co/TelegramMessenger/TinyASR">TelegramMessenger/TinyASR · Hugging Face</a></li>

</ul>
</details>

**标签**: `#speech recognition`, `#open source`, `#on-device AI`, `#model quantization`, `#multilingual`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM-Omni 推出 Cloud TPU 图像与视频生成后端](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 4.0/10

rss · vLLM Blog · 12月30日 00:00

**「背景」** vLLM-Omni 将 vLLM 扩展到文本、图像、视频和音频等多模态模型，但此前其推理管线尚未覆盖 Cloud TPU。此次发布面向 TPU v7x（Ironwood）的图像与视频生成后端，目标是在 TPU 上匹配 vLLM-Omni 的模型覆盖范围。

**「方案」** 该后端以 vllm-omni-torchtpu 0.34.0 发布，构建在 vllm-torchtpu 之上，作为 vLLM-Omni 的树外平台插件运行；作者称扩散引擎、worker、模型运行器、调度器和 OpenAI 兼容 API 服务均可无需修改地运行，插件只提供 TPU 专属的注意力、Pallas 内核与分布式初始化层。首版验证了 FLUX、Qwen-Image、Wan 和 LTX-2 四个模型家族，其中 FLUX.1 schnell、Qwen-Image-Edit、Wan 2.1 T2V 1.3B 进入 PR CI，其余多为 nightly 验证，输出与 diffusers 参考结果比对。加速手段包括默认的 Pallas flash attention（PyTorch SDPA 为回退）、针对 Wan 的融合 QK-norm/RoPE 内核，以及需通过 VLLM\_OMNI\_COMPILE 启用的 torch.compile（LTX-2 尚待支持）；并行支持 TP、CFG、Ulysses 序列并行和 ring attention，单主机最多 8 个 TPU v7x 设备。安装要求 Python 3.12，且 vllm-torchtpu 与 vllm-omni-torchtpu 版本及所补丁的 vLLM 版本必须匹配；当前默认 eager 模式，不支持多主机和 FP8，LTX-2 编译、多主机、v6e 配方和缓存等列入路线图。作者提醒，TPU 会在每个新分辨率、帧数或步数下重新编译，测延迟前应先发预热请求。

**「启示」** 该发布把 vLLM-Omni 的图像与视频扩散服务栈带到了单机 Cloud TPU v7x，但目前仍是功能奠基版本：模型覆盖、并行与编译能力有限，且公告未给出性能基准，实际价值取决于后续对多主机、编译和缓存的补齐。

**标签**: `#TPU`, `#vLLM`, `#diffusion-serving`, `#inference-optimization`, `#release-announcement`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [2027 年设备更新和消费品以旧换新补贴政策公布](https://www.news.cn/politics/20261229/4ee5be6c8b7943bca6c143c87052a460/c.html) ⭐️ 7.0/10

国家发展改革委、财政部印发经国务院同意的通知，部署 2027 年设备更新和消费品以旧换新政策，总体延续 2026 年支持内容。新增支持包括住宅电梯更新和老旧小区加装电梯、住宅二次供水设施改造，以及家庭清洁机器人和厨房燃气安防、卫生间节水适老化改造等。

telegram · zaihuapd · 12月29日 11:22

**「背景」** 这项“两新”政策源于国务院 2024 年印发的《推动大规模设备更新和消费品以旧换新行动方案》，属于按年度部署的多年度安排。发改委、财政部在 2027 年通知中提出，新一年政策强调更精准、更精细化，优先更新影响生产生活安全和质量的老旧设备产品。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ndrc.gov.cn/xwdt/tzgg/202612/t20261229_1410919_ext.html">关于2027年实施大规模设备更新和消费品以旧换新政策的通知</a></li>
<li><a href="https://news.cctv.cn/2026/12/30/ARTIjITT5gYsE5bGMxXMVdKK261230.shtml">2027年“国补”政策来了！买哪些消费品有补贴？_新闻频道_央视网 (cctv....</a></li>

</ul>
</details>

**标签**: `#China fiscal policy`, `#consumer subsidies`, `#equipment renewal`, `#new energy vehicles`, `#home appliances`

---

<a id="item-finance-news-2"></a>
### [六部门印发城市基础设施建设“十五五”规划，提出 2030 年目标](https://www.bjnews.com.cn/detail/1798547765129904.html) ⭐️ 7.0/10

住房城乡建设部等六部门近日联合印发《全国城市基础设施建设“十五五”规划》，提出到 2030 年基本建成现代化城市基础设施体系。规划明确目标为建设和改造地下管网 77 万公里，并补强综合交通和停车设施，完善供水供热、无障碍适老化设施，强化燃气、排水防涝和道路桥梁等领域的安全韧性。

telegram · zaihuapd · 12月29日 15:00

**「背景」** 这是住房城乡建设部连续编制的第三个全国城市基础设施建设五年规划，用于明确未来五年现代化城市基础设施体系的建设任务。

**「影响」** 据 2026 年 6 月的报道，在约 77 万公里地下管网建设改造任务中，城镇燃气管网约 20 万公里、排水管网约 17.5 万公里、供水管网约 17.5 万公里、供热管网约 12 万公里；同月报道还指出，燃气、排水、供水、供热等地下管网建设改造由超长期特别国债支持，这意味着管材与市政施工企业以及这些管网沿线的城市居民将直接受到影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.cctv.com/2026/12/29/ARTIk5L4BOanT3G2HZuDt4fK261229.shtml">6部门联合印发《全国城市基础设施建设“十五五”规划》_新闻频道_央视网...</a></li>
<li><a href="https://www.xinhuanet.com/house/20261230/ac92aa6b82e345c0af11943217e3be35/c.html">《全国城市基础设施建设“十五五”规划》发布-新华网</a></li>
<li><a href="https://www.gov.cn/zhengce/202606/content_7072066.htm">“十五五”时期将建设改造约七十七万公里 城市地下管网如何“强筋健骨”_...</a></li>
<li><a href="https://news.qq.com/rain/a/20260608A040MX00">住建部：“十五五”期间 将继续建设改造城市地下管网约77万公里</a></li>

</ul>
</details>

**标签**: `#China policy`, `#Infrastructure`, `#Construction`, `#Urban utilities`, `#15th Five-Year Plan`

---