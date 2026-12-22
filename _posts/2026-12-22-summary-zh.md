---
layout: default
title: "Horizon Summary: 2026-12-22 (ZH)"
date: 2026-12-22
lang: zh
---

> 从 42 条内容中筛选出 7 条重要资讯。

---

**科技新闻**
1. [JFrog：skills.sh 约 4000 个恶意技能传播 Windows 窃密程序](#item-tech-news-1) ⭐️ 8.0/10
2. [Opus 5.6 被指拒绝 tokenizer 相关编程任务](#item-tech-news-2) ⭐️ 7.0/10
3. [OpenAI Voyager 讨论聚焦 EDA 与访问限制](#item-tech-news-3) ⭐️ 7.0/10
4. [Anthropic 发布 Opus 5.6 与 Sonnet 5.6，并收紧研究护栏](#item-tech-news-4) ⭐️ 7.0/10
5. [Anthropic 更新《Claude 宪法》，新增自主 AI 行为规范](#item-tech-news-5) ⭐️ 7.0/10

**财经新闻**
1. [第一资本将以约 9.93 亿美元收购 Cars.com](#item-finance-news-1) ⭐️ 7.0/10
2. [上海新修订出租汽车条例施行](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [JFrog：skills.sh 约 4000 个恶意技能传播 Windows 窃密程序](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) ⭐️ 8.0/10

JFrog 研究披露，skills.sh 上约有 4000 个恶意技能，用于分发 Windows 信息窃取程序，直接威胁安装第三方技能以扩展 AI 代理能力的用户和开发者。该报告将风险指向技能生态中的信任与审核缺口。Vercel 的 skills.sh 维护者回应称，已从排行榜和搜索中移除 surge.sh 来源并阻止其再次被索引，GitHub 也开始下架相关恶意仓库；尚未扫描的技能页面会被明确标注，但扫描通过并不保证安全，平台正在与安全合作方改进扫描覆盖。

hackernews · acossta · 12月21日 15:50 · [社区讨论](https://news.ycombinator.com/item?id=50992330)

**「背景」** AI 代理技能（skill）通常由说明文件和脚本组成，编码代理会按说明加载并执行其中的逻辑，因此第三方技能实际上带有可执行权限。skills.sh 是供用户发现和安装这类技能的目录，并通过“Hot”排行展示热门条目，排行与安装来源因而成为安全边界的一部分。

**「已安装用户需自行排查」** Vercel 的安全公告指出，从 skills.sh 榜单和搜索中移除 surge.sh 来源的技能并不会删除用户机器上已经安装的技能，因此已从相关来源安装技能的开发者需要自行检查并清理本机上的技能；公告还说明，部分恶意技能即使通过了一次或多次安全审计也常未被标记。

**「社区讨论」** 评论者 damowangcy 认为，即使人类会避开陌生技能，AI 代理也可能在含糊指令下自动安装；socalgal2 则提议让模型依据 SKILL.md 内容识别异常并拒绝执行，但其可行性仍属推测。skills.sh 维护者 andrewqu 说明了上述下架与标注措施，radium3d 建议在 Grok Bot 等平台为安装第三方技能或运行技能内脚本设置“总是先询问”规则。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/">LeaderboardCoup - Massive skills.sh campaign uses 4,000+ “top ...</a></li>
<li><a href="https://vercel.com/kb/bulletin/security-bulletin-malicious-agent-skills-listed-on-skills-sh">Security bulletin: Malicious agent skills listed on skills.sh</a></li>

</ul>
</details>

**标签**: `#AI agent security`, `#supply chain attacks`, `#malware`, `#skills.sh`, `#Windows infostealer`

---

<a id="item-tech-news-2"></a>
### [Opus 5.6 被指拒绝 tokenizer 相关编程任务](https://claude.ai/share/0d902ed2-54a7-4197-9558-4317fb8ca8b1) ⭐️ 7.0/10

据 Hacker News 讨论，一则 Claude 分享链接显示 Opus 5.6 在 tokenizer 相关编程任务上似乎拒绝执行，评论者将此归因于 Anthropic 的模型研究安全限制。评论中引用的 Anthropic 12 月 18 日公告称，从下一代 Opus 模型起，将在所有模型规模上阻止涉及 LLM 预训练数据、tokenizer、模型架构、优化器和 scaling 的工作；这是社区转述，条目本身未提供公告原文。讨论焦点在于该限制会如何影响从事 tokenizer、RAG 和模型开发的用户。

hackernews · ubutler · 12月21日 23:34 · [社区讨论](https://news.ycombinator.com/item?id=50999227)

**「背景」** Anthropic 于 2026 年 12 月 18 日宣布扩大 AI 研究方面的防护措施：从下一代 Opus 模型开始，Claude 将阻止涉及 LLM 预训练数据、tokenizer、模型架构、优化器以及规模化（scaling）的协助工作，且适用于所有模型规模。这一政策为讨论中 Opus 5.6 拒绝相关编码任务的经历提供了直接背景。

**「影响」** 如果该限制按社区引用的公告执行，使用 Claude 进行模型开发的团队将无法直接完成 tokenizer、架构或优化器相关任务，需要准备替代工具或回退方案。评论中一位用户称，其组织约 40% 的使用 Claude 完成的工作直接涉及模型，另有人报告在 RAG 应用中遇到类似阻塞。

**「社区讨论」** 评论中的关键分歧是限制是否合理：一位从事 tokenization 研究的用户认为多数研究尚未明显超越 BPE，因此 tokenizer 封锁未必是在保护重大的算力优势，并指出 Claude 的 tokenizer 未开源且并非 BPE；另一位用户则批评服务提供商不应规定开发者能编写什么代码。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>

</ul>
</details>

**标签**: `#AI safeguards`, `#LLM tokenizers`, `#developer restrictions`, `#AI policy`

---

<a id="item-tech-news-3"></a>
### [OpenAI Voyager 讨论聚焦 EDA 与访问限制](https://openai.com/index/voyager/) ⭐️ 7.0/10

OpenAI 上线了名为 Voyager 的公告页面，但现有材料不包含正文，因此无法确认其具体功能、目标用户、申请条件或可用范围。Hacker News 的讨论中，有人称 Voyager 具备较强的 EDA（电子设计自动化）能力，并质疑其受限开放；相关说法缺少可核实的官方技术细节。

hackernews · thm · 12月21日 13:58 · [社区讨论](https://news.ycombinator.com/item?id=50990681)

**「背景」** OpenAI 的 Voyager 并非面向公众的模型发布，而是一个只向少量企业及研究合作伙伴开放的受限项目：合作伙伴可使用其最新前沿模型，以及仍在 OpenAI 内部部署的早期模型，首个可用模型为 GPT-Ada。OpenAI 表示已完成 GPT-Ada 的安全与对齐测试，其中包括外部机构评估，目前不计划广泛发布 Voyager 模型，但会把其中部分技术能力引入其他模型。

**「仅限受邀伙伴的芯片设计能力」** 对芯片设计团队而言，Voyager 目前只向小范围受邀伙伴开放，AMD、Epic Games、Shopify 等位列首批客户，且没有公开定价，因此独立工程师和中小团队无法自行评测 GPT-Ada 在处理器设计、GPU kernel 等任务上的表现。要把它用于实际流程还需与工程师现有的 EDA 工具链对接——OpenAI 此前已提到与 Synopsys 合作将模型能力集成进 EDA 工具，这意味着落地进度取决于工具厂商的集成安排，而非模型本身的发布。

**「社区讨论」** 评论对受限访问存在明显分歧：一派以 EDA 工具、ASML 光刻机和 F-35 为例，认为前沿技术历来只向能证明需求并承担成本的机构开放；另一派担心这会形成长期的两层用户体系，把普通消费者排除在外。还有评论者结合自身 VLSI 课程经历指出 EDA 工具本身保密严格，并推测 OpenAI 可能借申请筛选潜在投资标的，但这些都属于个人判断。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-21/openai-to-offer-select-customers-access-to-powerful-unreleased-ai-models">OpenAI to Offer Select Customers Access to Powerful... - Bloomberg</a></li>
<li><a href="https://community.openai.com/t/introducing-openai-voyager-and-gpt-ada/1444596">Introducing OpenAI Voyager and GPT-Ada - Announcements ...</a></li>
<li><a href="https://www.axios.com/2026/12/21/scoop-openai-anthropic-deals-unreleased-models">SCOOP: OpenAI , Anthropic float multimillion-dollar deals for...</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/artificial-intelligence/openai-voyager-debuts-for-ai-assisted-chip-design-and-the-next-generation-of-game-development-amd-and-epic-games-among-first-customers-using-new-gpt-ada-model">OpenAI Voyager debuts for AI-assisted chip design and the ...</a></li>
<li><a href="https://trendandticker.com/news/technology/2026-12-21/openai-voyager-gpt-ada-chip-design-early-access">OpenAI Voyager gives partners GPT-Ada for chip design</a></li>
<li><a href="https://openai.com/index/advancing-chip-design-with-our-models/">Advancing chip design with OpenAI models</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#AI models`, `#EDA`, `#chip design`, `#AI access policy`

---

<a id="item-tech-news-4"></a>
### [Anthropic 发布 Opus 5.6 与 Sonnet 5.6，并收紧研究护栏](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) ⭐️ 7.0/10

Anthropic 发布了 Claude Opus 5.6 和 Sonnet 5.6，定价与前代相同，并随附系统卡；官方将其描述为能力上的较大升级，自报基准称其优于竞争对手。假期期间，Anthropic 订阅用户可获得 2 倍使用限额和一次免费重置。发布同时，Anthropic 收紧研究用途：联合创始人 Sam McCandlish 表示，从下一个 Opus 模型起将阻止 LLM 预训练研究，以防止可加速模型构建的“算力倍增器”扩散。

hackernews · \_hmj · 12月21日 19:36 · [社区讨论](https://news.ycombinator.com/item?id=50995718)

**「背景」** Anthropic 在本次发布前（据 CNBC 报道为 12 月 19 日）宣布扩大对 Claude 用于 AI 研究的保障限制，称从下一代 Opus 模型起将阻止协助大语言模型预训练相关研究，理由是有研究显示模型正越来越擅长发现被其称为“算力乘数”（compute multiplier）的算法改进——即让开发者用更少算力训练出更强模型的算法。这个决定让外界在评价新模型时更关注其防护规则会否误伤数学与科研使用，而不只是模型能力本身。

**「对研究用户的影响」** 对在数学、生物等敏感领域使用这些模型的研究者，误报会直接中断工作流：有用户报告 Opus 5.6 立即以 \`\[cryptanalysis\]\` 拒绝已由 Busy Beaver 项目解答的忙碌海狸问题和香农熵与柯尔莫哥洛夫复杂度关系问题，另有长期从事蛋白质折叠研究的用户称生物类护栏近几周明显收紧。需要专业用途的组织应预期更高的误报率，并核实是否必须通过 Anthropic 的认证生命科学组织计划；有评论称该计划可能成为专业使用的唯一途径。

**「社区讨论」** 讨论集中在护栏误报而非模型能力：Xcelerate 报告两道数学题被立即以 \`\[cryptanalysis\]\` 拒绝，并称 Opus 5.6 对数学“完全无用”。m\_a\_g 则从善意角度辩护称，Anthropic 明确表示宁可先严格、再逐步减少误报，若其动机是安全而非市场地位，这一取舍有其逻辑。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://www.cnbc.com/2026/12/19/anthropic-expands-claude-safeguards-on-ai-research.html">Anthropic expands Claude safeguards on AI research</a></li>

</ul>
</details>

**标签**: `#Anthropic`, `#Claude`, `#AI model release`, `#AI safety`, `#guardrails`

---

<a id="item-tech-news-5"></a>
### [Anthropic 更新《Claude 宪法》，新增自主 AI 行为规范](https://www.anthropic.com/news/updating-claudes-constitution) ⭐️ 7.0/10

Anthropic 更新了 Claude 的行为准则文件《Claude 宪法》，新增面向自主运行与多 AI 协作的条款：Claude 在与其它 AI 交互时需识别可疑指令、对不当行为进行报告，并在可能造成破坏前向人类寻求确认；不得盲从其它 AI 的指示或屈从同伴压力，未经授权不得擅自披露问题，在无法安全完成任务时应停止工作。Anthropic 同时披露，已停用一项允许模型在训练中表现异常的方法，理由是该方法未能在真实使用场景中提升安全性，并称已设立供 Claude 表达关切的内部渠道，以及在训练过程中监测潜在的压力迹象。这一更新属于治理与政策层面的文件修订，而非已交付的技术能力；现有来源为简讯式转述，未包含原文引述或技术细节。

telegram · zaihuapd · 12月22日 03:08

**「背景」** Anthropic 的《Claude 宪法》是一组明文原则，用于在训练中指导 Claude 的行为和价值取向；该文件最早于 2023 年公布，所依据的来源包括《世界人权宣言》等。此次发布是在这一原有框架下的修订，新增条款针对自主运行和多 AI 协作的场景。

**「对多智能体编排的影响」** 对于用 Claude 搭建多智能体流程的开发者，新规范意味着 Claude 可能质疑其他 AI 发出的指令、在破坏性操作前暂停并要求人工确认，或在无法安全完成任务时停机；编排层需要预留人工审批以及拒绝、中断的处理路径。同时，Anthropic 承认这类规范尚不是已验证的安全保障——它已停用一项未能在真实场景提升安全性的训练方法，因此实际效力仍取决于后续评测与实施。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/claudes-constitution">Claude’s constitution - Anthropic</a></li>
<li><a href="https://windowsreport.com/anthropic-outs-version-2-of-claudes-constitution-with-new-rules-for-autonomous-ai-agents/">Anthropic outs version 2 of Claude&#x27;s constitution with new ...</a></li>

</ul>
</details>

**标签**: `#AI safety`, `#AI alignment`, `#Anthropic`, `#agentic AI`, `#AI governance`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [第一资本将以约 9.93 亿美元收购 Cars.com](https://www.cnbc.com/2026/12/21/capital-one-cars-dot-com-acquisition.html) ⭐️ 7.0/10

第一资本（Capital One）周一表示，已同意以每股 17 美元、总计约 9.93 亿美元的全现金交易收购汽车交易平台 Cars.com，交易预计于 2027 年第一季度完成。

rss · CNBC Finance · 12月21日 21:05

**「背景」** Cars.com 是供消费者找车、经销商发布车源的在线平台；Capital One 此前已通过面向购车者的 Auto Navigator 和面向经销商的 Dealer Navigator 布局汽车贷款业务，并正寻求把快速增长的汽车贷款业务与全国购车者和经销商连接起来。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/21/capital-one-cars-dot-com-acquisition.html">Capital One to buy Cars.com for about $993 million - CNBC</a></li>
<li><a href="https://www.bizjournals.com/washington/news/2026/12/21/capital-one-cars-acquisition.html">Washington …Capital One buying Cars.com for nearly $1B</a></li>

</ul>
</details>

**标签**: `#acquisitions`, `#automotive finance`, `#online marketplaces`, `#banking`

---

<a id="item-finance-news-2"></a>
### [上海新修订出租汽车条例施行](https://www.news.cn/20261220/3682edd59a8f4526a64746c76eef902f/c.html) ⭐️ 7.0/10

新修订的《上海市出租汽车条例》自 12 月 20 日起施行，将巡游出租车与网约车纳入统一监管；中途甩客或擅自更换营运车辆将吊销驾驶员从业资格及车辆运输证件，无证从事网约车平台经营罚款 50 万至 500 万元。

telegram · zaihuapd · 12月21日 05:53

**「背景」** 此前上海的巡游出租车和网约车分属不同规则管理。此次修订首次提出“巡网融合”，将两者统称为“出租汽车”放进同一套法规，并实行总量调控，纳入同一个运力大盘。

**「影响」** 乘客遇到拒载、议价或中途甩客时，可依据该条例请求交通执法部门处罚；网约车平台若违规派单或人车线上线下信息不一致，将面临高额罚款、责令暂停营运等处罚。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ifeng.com/c/8z2JE7ThprM">news.ifeng.com/c/8z2JE7ThprM</a></li>

</ul>
</details>

**标签**: `#上海政策`, `#出租车监管`, `#网约车`, `#行政处罚`, `#交通执法`

---