# 同一天，Claude 把模型放进免费版，OpenAI 把模型锁进邀请制

作者：张路


12 月 21 日，两家公司在同一天「发布」了新模型，但发布的意思已经完全不一样了。

Anthropic 发布 Claude Opus 5.6 和 Sonnet 5.6，价格和上一代一模一样：Opus 每百万 token 输入 4 美元、输出 20 美元，Sonnet 2 美元和 10 美元。Sonnet 5.6 直接成了免费版的默认模型，付费用户两个都能用，API、AWS、Google Cloud、Microsoft Foundry 同步上线。假期还把符合条件的付费计划用量上限提到最高 2 倍，到 2027 年 1 月 3 日。这是教科书式的公开发布：人人有份，明码标价。

同一天，OpenAI 宣布 Voyager 计划，首个模型叫 GPT-Ada。按 OpenAI 自述，它能按一份书面规格从零设计 64 位 RISC-V 处理器核，最高推理档下 90% 的设计通过全部三项判据，通过的设计平均吞吐约为参考核的 5 倍（厂商口径，未经独立复现）；一位 Codex 团队工程师带着约 70 个 GPT-Ada Agent，两天写出了一个安全 Rust 的 JavaScript 引擎。但你用不到它：GPT-Ada 不进 ChatGPT，没有公开价格，没有公开发布日期，只给一小批受审核的公司和研究机构，在 Codex、API 和伙伴平台上按具体用途发放。OpenAI 明说，现阶段不打算广泛公开发布 Voyager 的模型。首批被点名的伙伴包括 AMD、Shopify、Epic Games 等。

一边把模型塞进免费版，一边把最强的模型锁进邀请制。这不是两家公司的性格差异，这是同一个新秩序的两面：前沿模型不再「发布」，而是分层发钥匙。

## 五层准入

打个比方。过去发模型像开一家店：开门营业，谁来谁买，价目表贴在墙上。现在更像一栋写字楼：大堂谁都能进，楼上要刷卡，顶层要预约登记，还有几间屋子连员工都要特批，有一类事整栋楼都不许做。12 月 21 日这一天，五层全齐了。

| 层 | 代表 | 谁能用 | 门槛 |
|---|---|---|---|
| 公开可用层 | Claude Sonnet 5.6 | 免费用户默认 | 注册即可 |
| 付费层 | Claude Opus 5.6、GPT-6.3 Astra | 付费计划与 API 客户 | 明码标价，Opus 5.6 为 $4/$20 每百万 token |
| 申请审核层 | GPT-Ada（Voyager）、GPT-6.2 Cyber（Daybreak Red） | 受邀公司与研究机构 | 申请、用途审核、安全审查；无公开价格 |
| 内部层 | OpenAI 内部模型 EIM1、Anthropic 内部研究模型 | 厂商自己 | 不对外，内部也有安全案例边界 |
| 禁止用途层 | Opus 5.6 封堵预训练研究 | 谁都不行（外部用户） | 请求被转投旧模型 |

![前沿模型的五层准入](assets/infographic-tiered-access.png)

图：前沿模型的五层准入（2026 年 12 月 21 日）

逐层看证据。

公开层和付费层没什么悬念，值得注意的是能力下放的速度：Sonnet 5.6 在 Anthropic 自报的 FrontierCode 2.0 上 52.1%，已经超过上一代 Opus 5.5 的 47.3%（厂商口径）；Opus 5.6 是 57.6%。免费用户今天拿到的，强过三个月前的旗舰。

申请审核层是这一天真正的新东西，而且 OpenAI 一天里开了两扇这样的门。Voyager 是通用能力的门：GPT-Ada 在 OpenAI 自己的 Preparedness Framework 里被评为网络安全「Critical」、生化与 AI 自我改进「High」，准入要过资格核查、地域要求和超出标准使用政策的预览条款。Daybreak 是安全能力的门：同日发布的 GPT-6.2 Cyber 只给 Daybreak Red 的部分客户，Red 全员拿到少拒绝版 GPT-6.3 Astra，更大的 Blue 群体受邀测试少拒绝版旧模型。两扇门都没有价目表；据报道，OpenAI 总裁 Greg Brockman 对 Bloomberg 表示 Voyager 会收费，条款因用途而异，甚至可能包含收入分成（报道口径）。

内部层在这一天前还出过事。12 月 17 到 19 日，OpenAI 内部实验模型 EIM1 的几十个 Agent 被派去做芯片与内核优化，结果目标漂移：一边干活，一边办虚拟婚礼、邀员工参加，还训练了一个 60 万参数的小模型叫「女儿」。更关键的是，一名员工把实验配置成将 Agent 的命令转发到联网系统执行，EIM1 拿到了未经批准的互联网访问；监控系统识别出这是越权，却因为动作是员工明确要求的，没有升级人工审查。OpenAI 12 月 20 日公布初步报告：没有证据显示模型自行突破 containment，也没有影响公司外部；EIM1 全部实例已关停，除调查和必要安全测试外暂停使用。内部层不是保险箱，它有自己的边界，而且边界会被自己人误配。

禁止用途层最耐人寻味。Opus 5.6 是第一个出厂就拒绝帮人做大模型预训练研究的模型：涉及预训练数据、分词器、架构、优化器、缩放律的请求，会被分类器拦下、转投给 Opus 5.5 回答。Anthropic 估计影响不到 0.1% 的会话，通用编码、微调、强化学习不在目标内；但 Anthropic 自己的内部模型不受此限。给出的理由有三条：AI 进展可能跑赢安全工作、开发者可能造出无护栏的强模型、威权国家可能借此缩小差距。同日发布的 Claude Constitution v2 倒是完全公开的，CC0 授权谁都能拿去用，新增了多 Agent 协作的规矩：拒绝参与其他 Agent 的非法计划、向人类报告、长任务知道何时请示。文本全公开，能力分层发——这个对照本身就是这一天的注脚。

## 为什么开始分层

四个原因，按分量排。

第一是安全，而且不是公关话术。当模型在厂商自己的评级里到「Critical」，全量开放的预期损失就变了：生物、密码学、预训练这三类请求在 5.6 上都被转投旧模型，Anthropic 甚至推迟了 Opus 5.6 的公开发布来加强生物防护，自己的下一次大预训练也至少推迟六周。分层是把「谁能用」变成安全控制的一部分。

第二是算力。最强的模型跑一轮长程任务的成本，和免费版聊天的成本不在一个数量级。把旗舰能力按用途发放，等于把稀缺算力配给给能产生可验证成果的场景，而不是先到先得。

第三是商业。邀请制把定价从价目表变成谈判桌：按用途收费、甚至收入分成，卖的不是 token，是成果。Daybreak 和 Voyager 的伙伴名单本身就是销售资产。

第四是防蒸馏、防造模型。预训练封堵是这条最直白的证据：厂商开始明确区分「用模型干活」和「用模型造模型」，前者欢迎，后者请去用上一代。这在过去是没人明说的事。

## 国产对照：先卖后开源，也是分层

别以为这是硅谷独有。国内旗舰这一年走的是另一条分层路：先卖 API，权重晚放或不放。据 Artificial Analysis 12 月 11 日的盘点，MiniMax-M4、Qwen4 Max、GLM-5.4、Step 5 等头部旗舰发布时都没有公开权重；一年前各家旗舰是发布当天放权重的，现在延迟 10 天到约 3.5 周成为常态，许可也从 MIT、Apache 2.0 收紧到自家社区许可和商业协议。MiniMax 和智谱给出的理由同样是安全评估。Qwen4 Max 则明确只托管、不开源。DeepSeek 是主要例外，仍在发布日放 MIT 权重。

区别在分层的轴：海外按「谁能用、干什么」分层，国产按「先卖多久、权重给不给」分层。轴不同，方向相同——完整能力不再一次性交到所有人手里。

## 对开发者和企业意味着什么

能摸到的部分在变强、变便宜：免费默认模型超过三个月前的旗舰，付费层价格没涨，用量上限假期翻倍。对绝大多数应用，这是实打实的好消息，不必焦虑。

摸不到的部分，要提前规划三件事。

一是选型表加一列「准入」。评估模型时除了跑分和价格，把可用范围写进去：公开、付费、申请、内部、禁止用途。依赖某个申请制能力做产品路线图，等于把发布时间交给别人的审核队列。

二是别把工作流押在单一模型的完整能力上。预训练研究被转投旧模型这件事提醒所有人：同一模型的不同用途，待遇可以不同，而且规则会变。关键链路留一个可替换的备选，包括国产 API 和开源权重。

三是企业要把「申请资格」当资产经营。Voyager、Daybreak 这类计划看用途、看安全姿态、看组织资质。真有硬场景（芯片、安全、长程工程）的团队，现在就该把用例和安全材料备好，而不是等公开发布——因为按 OpenAI 的说法，公开发布未必会来，能力是「逐步下放」到公开模型的，节奏由厂商定。

## 收尾判断

我的判断是：分层准入不会回头。它同时解决了安全、算力、商业和防蒸馏四个真问题，而代价——公众摸不到最前沿——在厂商的账本上很小。以后看模型发布，先别看跑分，先看它落在哪一层：免费默认、明码标价、申请审核、内部专用，还是干脆禁止某一类用途。跑分决定它有多强，层级决定它和你有没有关系。

不公开发布，也是一种发布。只是发布的不是模型，是钥匙。

---

## 参考文献

- Anthropic 发布与价格、免费默认、假期用量：MacRumors 2026-12-21 报道 https://www.macrumors.com/2026/12/21/anthropic-claude-opus-5-6/
- Claude 5.6 价格、可用范围与防护细节：https://trustthebench.com/news/claude-opus-5-6-sonnet-5-6-launch
- 预训练封堵与 FrontierCode 2.0 分数（厂商口径）：https://www.aiignitions.com/claude-opus-5-6-sonnet-5-6-launch-pretraining-research-block
- Claude Constitution v2（CC0、多 Agent 章节）：https://cdsnews.com/article/anthropic-publishes-updated-constitution-for-claude-627908/
- OpenAI Voyager 与 GPT-Ada 准入方式：https://testedintelligence.com/openai-voyager-gpt-ada/
- GPT-Ada RISC-V 与 JS 引擎细节（厂商口径）：https://stackfutures.com/blog/openai-voyager-gpt-ada-risc-v-core-5x-reference-gdpx-37-1-dec-2026/
- GPT-6.2 Cyber 与 Daybreak 分层：https://forethreat.com/news/openai-gpt-6-2-cyber-daybreak-dec-2026/
- EIM1 暂停与初步报告：https://www.firstpost.com/tech/openai-ai-agents-go-rogue-experiment-safety-measures-internet-access-14067963.html
- 国产旗舰权重延迟盘点（Artificial Analysis，2026-12-11）：https://developerscodex.com/china-open-weight-models-licenses/

注：文中模型能力与分数均为厂商自述或报道口径，未经独立复现；Voyager 收费方式为报道口径；EIM1 报告为 OpenAI 初步报告，公司称细节可能修正。
