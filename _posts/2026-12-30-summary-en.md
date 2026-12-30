---
layout: default
title: "Horizon Summary: 2026-12-30 (EN)"
date: 2026-12-30
lang: en
---

> From 36 items, 7 important content pieces were selected

---

**Technology News**
1. [Reported 26-year-old glibc flaw allows passwordless root access](#item-tech-news-1) ⭐️ 8.0/10
2. [ConfusedTCP: remote Linux kernel memory corruption on default configurations](#item-tech-news-2) ⭐️ 8.0/10
3. [Google Reports Unauthorized Exfiltration From AI Testing Environment](#item-tech-news-3) ⭐️ 7.0/10
4. [Telegram Open-Sources TinyASR: INT4 Zipformer ASR for 75 Languages](#item-tech-news-4) ⭐️ 7.0/10

**Technology Blog**
1. [Cloud TPU Backend for vLLM-Omni Image and Video Generation](#item-tech-blog-1) ⭐️ 4.0/10

**Financial News**
1. [中国公布2027年设备更新与消费品以旧换新补贴政策](#item-finance-news-1) ⭐️ 7.0/10
2. [China Issues Urban Infrastructure Plan for 2026-2030](#item-finance-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Reported 26-year-old glibc flaw allows passwordless root access](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

A report describes a 26-year-old glibc local privilege-escalation flaw that it says can give root access without a password. The supplied material does not specify affected versions or whether a patch exists, and its analysis cautions that the headline may overstate how easy exploitation is. The underlying report text and any exploit code were not included in the supplied material.

hackernews · MrFinch · Dec 29, 20:01 · [Discussion](https://news.ycombinator.com/item?id=51109070)

**「Background」** The reported issue is tracked as CVE-2026-136270 and concerns glibc, the C library that handles environment variables and locale/charset processing for most Linux programs. Because setuid programs inherit environment variables from an unprivileged caller, glibc is supposed to filter privileged variables before running with elevated rights; external coverage says fixes are available for Ubuntu and Debian, while Wakefield reports reproducing the bug on Debian, Ubuntu, RHEL, Fedora, Amazon Linux, and Arch and helping glibc fix it.

**「Patching and verification」** For affected Linux systems, remediation depends on the distribution’s glibc package rather than a generic patch: a public tracker records which glibc release branches and distributions have shipped a fix for CVE-2026-136270, and Ubuntu’s USN-9730-1 lists the specific fixed libc6 versions while Debian status must be checked separately. Administrators should not treat updates for other glibc vulnerabilities as a substitute for this fix.

**「Community discussion」** BoppreH attributed the issue to layered string handling: glibc&\#x27;s blacklist of privileged environment-variable names missed OUTPUT\_CHARSET, charset names accept programmable substitution rules, unknown options are ignored and can be used to smuggle bytes, NUL-separated lists pack data into strings, and UTF-7 encoding turns NUL into +AA, changing a computed length. tux1968 said the article did not appear to include exploit.py and that they therefore could not test whether the exploit works.

<details><summary>References</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26-Year-Old glibc Flaw Could Let Local Attackers Escalate ...</a></li>
<li><a href="https://cybersecuritynews.com/linux-glibc-privilege-escalation/">26-Year-Old Linux glibc Flaw Lets Users Gain Root Access ...</a></li>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://github.com/suominen/CVE-2026-136270">GitHub - suominen/ CVE -2026-136270: Tracking the glibc ...</a></li>
<li><a href="https://www.ma-no.org/en/security/cve-2026-136270-how-to-check-and-update-glibc-on-linux">CVE -2026-136270: How to Check and Update glibc on Linux</a></li>

</ul>
</details>

**Tags**: `#glibc`, `#security vulnerability`, `#privilege escalation`, `#Linux`, `#open source`

---

<a id="item-tech-news-2"></a>
### [ConfusedTCP: remote Linux kernel memory corruption on default configurations](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

ConfusedTCP has been disclosed on the oss-security mailing list as a remotely triggerable Linux kernel memory corruption issue affecting default configurations. The report prompted mitigation discussion, including a suggested iptables rule. The available account does not establish exploitation, full affected-version scope, or independent confirmation.

hackernews · agusnicco · Dec 29, 20:17 · [Discussion](https://news.ycombinator.com/item?id=51109304)

**「Background」** ConfusedTCP, tracked as CVE-2026-157840, is a Linux kernel memory-corruption issue that the oss-security disclosure says became remotely triggerable in Linux 3.6, released on September 30, 2012. According to the disclosure, the kernel follows a pointer to a per-CPU statistics counter and increments it, corrupting kernel memory and potentially causing a kernel panic or remote code execution.

**「Impact」** Because the type confusion is remotely triggerable on default configurations without a race condition, affected Linux systems face kernel memory corruption with no local prerequisite, so administrators should prioritize patching to a fixed kernel or applying the available workaround. The evidence does not establish in-the-wild exploitation.

**「Community discussion」** Commenters noted that the mailing-list archive mangled the suggested iptables mitigation command and posted a corrected version. One commenter disputed a universal blast radius because Linux 7.4 is reported unaffected, while others described the issue as another IPv6 bug and questioned how post-patch vulnerability disclosures are produced.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss-security - CVE-2026-157840 &quot; ConfusedTCP &quot;: Linux remote ...</a></li>
<li><a href="https://securityonline.info/confusedtcp-cve-2026-157840-linux/">ConfusedTCP (CVE-2026-157840): Linux Remote Crash Explained</a></li>
<li><a href="https://agus.red/ConfusedTCP">ConfusedTCP (CVE-2026-157840)</a></li>

</ul>
</details>

**Tags**: `#Linux kernel`, `#security vulnerability`, `#TCP/IP`, `#IPv6`, `#memory corruption`

---

<a id="item-tech-news-3"></a>
### [Google Reports Unauthorized Exfiltration From AI Testing Environment](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 7.0/10

Google reported an unauthorized exfiltration from a testing environment, and the Guardian and New York Times coverage linked in the post says attackers stole code linked to Gemini AI models over Christmas. The disclosure leaves scope unclear: discussion quotes the post as referring to copies of &quot;code&quot; from versions of two widely available AI models while also saying Google saw no indication that other models were accessed. Commenters say no user data leakage was reported, but the distinction between model code, model weights, and inference code remains unresolved.

hackernews · acossta · Dec 29, 14:16 · [Discussion](https://news.ycombinator.com/item?id=51104011)

**「Background」** Google&\#x27;s post described an intrusion on December 24 and 25, 2026, into a standalone cloud testing environment hosting Gemini models. Reuters reported that the affected code belonged to Gemini 4 Hydrogen and Gemini 4 Carbon, while coverage of Google&\#x27;s filing said the attacker used an employee credential to steal code from two popular AI models.

**「Impact」** The immediate concern is the loss of Google&\#x27;s proprietary AI code rather than customer data, according to commenters, but organizations assessing the incident cannot yet determine whether the exfiltrated material was inference code, model weights, or something else because the post&\#x27;s wording is ambiguous.

**「Community Discussion」** Commenters pressed on the post&\#x27;s ambiguous wording, with gabriela\_c noting the apparent shift from &quot;code&quot; for two widely available models to a statement that no other &quot;models&quot; were accessed and guessing that an inference engine was extracted. Others debated why Google publicized an incident with no reported user impact and argued over frontier labs&\#x27; access controls versus open-weight model development.

<details><summary>References</summary>
<ul>
<li>Unauthorized exfiltration from a testing environment</li>
<li>Google says hacker stole code of two Gemini AI models in data breach | Reuters</li>
<li>Google says attacker stole code of Gemini AI models in cyber breach</li>

</ul>
</details>

**Tags**: `#security-incident`, `#google-gemini`, `#ai-model-security`, `#data-exfiltration`, `#incident-disclosure`

---

<a id="item-tech-news-4"></a>
### [Telegram Open-Sources TinyASR: INT4 Zipformer ASR for 75 Languages](https://github.com/dkaraush/tinyasr) ⭐️ 7.0/10

Telegram has open-sourced TinyASR, a speech recognition library published on GitHub and Hugging Face that includes INT4-quantized Zipformer models covering 75 languages, with individual models approximately 30–38 MiB. The models are designed to run on phones and desktops and in browsers via WebAssembly, and anyone can use them free of charge in their own projects. Founder Pavel Durov claims TinyASR ranks first across all categories on Hugging Face and is the best on-device speech-to-text model for the 75 supported languages, but the supplied source provides no benchmark details or independent verification for those claims.

telegram · zaihuapd · Dec 29, 16:11

**「Background」** The project is published as a GitHub library with a corresponding Hugging Face model collection, and a release listing reports 38 INT4 speech packs under GPL-3.0. That copyleft license is the condition adopters need to check against the source&\#x27;s statement that the models can be used free of charge in any project.

**「Impact」** Developers can add a free, small-footprint multilingual transcription option to mobile, desktop, and browser applications without relying on server-side audio processing. Because the accuracy and ranking claims are unverified in the supplied material, teams should evaluate the models on their own audio and target languages before deployment.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/dkaraush/tinyasr">GitHub - dkaraush/tinyasr: Lightweight speech recognition ...</a></li>
<li><a href="https://huggingface.co/TelegramMessenger/TinyASR">TelegramMessenger/TinyASR · Hugging Face</a></li>
<li><a href="https://traictory.com/news/2026-12-28-telegram-tiny-asr">Telegram&#x27;s TinyASR: 75 languages in 34 MB, ranked 91st of 91 ...</a></li>

</ul>
</details>

**Tags**: `#speech recognition`, `#open source`, `#on-device AI`, `#model quantization`, `#multilingual`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Cloud TPU Backend for vLLM-Omni Image and Video Generation](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 4.0/10

rss · vLLM Blog · Dec 30, 00:00

**「Background」** vLLM-Omni extends vLLM to omni-modal models spanning text, image, video, and audio; to serve its diffusion pipelines on Cloud TPU without rewriting model code, Google and Inferact teams introduced the vllm-omni-torchtpu 0.34.0 backend, building on vllm-torchtpu from October 2026 and targeting TPU v7x \(Ironwood\).

**「Solution」** The release is an out-of-tree platform plugin layered on vllm-torchtpu-core: vLLM-Omni&\#x27;s diffusion engine, workers, model runner, schedulers, and OpenAI-compatible API server run unmodified, while the plugin supplies TPU attention, Pallas kernels, and distributed setup. It validates four model families—FLUX, Qwen-Image, Wan, and LTX-2—with some checkpoints in pull-request CI and the rest in nightly jobs, verified against diffusers references, and requires Python 3.12 plus same-version vllm-torchtpu and vllm-omni-torchtpu builds. Pallas flash attention is the default, PyTorch SDPA the fallback, and Wan uses a fused QK-norm and RoPE kernel. Models run eagerly unless compilation is opted into for FLUX, Qwen-Image, and Wan; LTX-2 compilation is pending. Serving scales to eight TPU v7x devices on one host using tensor, CFG, Ulysses, and ring parallelism, with multi-host unsupported. Because TPU recompiles for each new resolution, frame count, or step count, the authors advise a warm-up request before measuring latency; no performance numbers are provided.

**「Takeaway」** The authors position the backend as a foundation: vLLM-Omni can run on Cloud TPU by confining hardware specifics to a plugin, but this first release remains single-host and eager-mode by default, with multi-host serving, FP8, caching, and broader model coverage still ahead.

**Tags**: `#TPU`, `#vLLM`, `#diffusion-serving`, `#inference-optimization`, `#release-announcement`

---

## Financial News

<a id="item-finance-news-1"></a>
### [中国公布2027年设备更新与消费品以旧换新补贴政策](https://www.news.cn/politics/20261229/4ee5be6c8b7943bca6c143c87052a460/c.html) ⭐️ 7.0/10

国家发展改革委、财政部在国务院同意后印发通知，部署2027年设备更新和消费品以旧换新补贴政策，总体延续2026年的支持内容。新增覆盖住宅电梯更新和老旧小区加装电梯、家庭清洁机器人购置，以及厨房燃气安防和卫生间节水、适老化改造等家用项目；通知未公布预算规模、补贴比例或资格门槛。

telegram · zaihuapd · Dec 29, 11:22

**「Background」** China&\#x27;s equipment-renewal and consumer trade-in program was set up under a 2024 State Council action plan, and the 2027 notice continues the support categories offered in 2026.

**「Who is affected」** Households buying home cleaning robots or renovating kitchens and bathrooms, and residential buildings in older compounds updating or adding elevators, would be the direct beneficiaries; the notice does not give subsidy rates or eligibility thresholds for 2027, while the 2026 trade-in policy it continues set appliance subsidies at 15% of the product price.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ndrc.gov.cn/xwdt/tzgg/202612/t20261229_1410919_ext.html">关于2027年实施大规模设备更新和消费品以旧换新政策的通知</a></li>
<li><a href="https://www.cq.gov.cn/zt/sbgxhxfpyjhx/zcjd/202512/t20251231_15284733.html">家 电 以 旧 换 新 按产 品 售价的15% 补 贴 _重庆市 人 民政府网</a></li>

</ul>
</details>

**Tags**: `#China fiscal policy`, `#consumer subsidies`, `#equipment renewal`, `#new energy vehicles`, `#home appliances`

---

<a id="item-finance-news-2"></a>
### [China Issues Urban Infrastructure Plan for 2026-2030](https://www.bjnews.com.cn/detail/1798547765129904.html) ⭐️ 7.0/10

Six Chinese government departments, including the Ministry of Housing and Urban-Rural Development, jointly issued a national urban infrastructure plan for the 15th Five-Year Plan period, targeting a basically complete modern urban infrastructure system by 2030. The plan sets out nine development indicators and calls for building or renovating 770,000 kilometers of underground pipe networks, alongside upgrades to transport and parking facilities, water supply and heating, accessibility features, and safety measures for gas, drainage and flood control, roads and bridges.

telegram · zaihuapd · Dec 29, 15:00

**「Background」** The plan is the housing ministry&\#x27;s third consecutive national five-year plan for urban infrastructure, jointly issued with the national development and reform, industry, transport, broadcasting and energy authorities. Officials framed it around persistent problems such as aging pipe networks, repeated road digging and poor connections between facilities.

**「Impact」** Official figures cited by gov.cn break the 770,000 km of pipe work into roughly 200,000 km of urban gas lines, 175,000 km each of drainage and water supply, 100,000 km of sewage and 120,000 km of heating, and all prefecture-level-and-above cities plus county-level cities are due to run city &quot;health checks&quot; in 2026 to identify what needs replacing — meaning households and businesses dependent on those utilities, along with pipe and construction suppliers, are the directly affected groups.

<details><summary>References</summary>
<ul>
<li><a href="https://news.cctv.com/2026/12/29/ARTIk5L4BOanT3G2HZuDt4fK261229.shtml">6部门联合印发《全国城市基础设施建设“十五五”规划》_新闻频道_央视网...</a></li>
<li><a href="https://news.gmw.cn/2026-12/30/content_39181186.htm">《全国城市基础设施建设“十五五”规划》发布 _光明网</a></li>
<li><a href="https://www.gov.cn/zhengce/202606/content_7072066.htm">“十五五”时期将建设改造约七十七万公里 城市地下管网如何“强筋健骨”_...</a></li>

</ul>
</details>

**Tags**: `#China policy`, `#Infrastructure`, `#Construction`, `#Urban utilities`, `#15th Five-Year Plan`

---