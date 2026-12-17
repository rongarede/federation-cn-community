# SN34 Yugos 机制拆解

> **合规声明**：本文仅做子网博弈逻辑、激励机制与工程实现研究，不构成任何代币交易指导、投资推荐或收益测算。

| 字段 | 内容 |
| :--- | :--- |
| 子网名称与 NetUID | `SN34 Yugos` |
| 业务方向 | 算力与推理（推理路由决策） |
| 官方仓库 | [BitMind-AI/yugos](https://github.com/BitMind-AI/yugos) |
| 代码版本或 Commit | `043b33c92100f8541d4619fd4aad7e7ebe950b7b`（2026-12-10） |
| 研究与核验日期 | `2026-12-17` |
| 贡献者 | mia03ther (MIA_Ether) |

> **身份变更核验**：SN34 历史上是 BitMind 的合成媒体/深伪检测子网（GAS，仓库 `BitMind-AI/bitmind-subnet`，最后推送 2026-09-28）。核验日当前身份已变更为同团队运营的 **Yugos**：官方仓库 `BitMind-AI/yugos`（2026-10-21 创建）README 首行即标注 `Bittensor SN34`，`docs/validator.md` 与 `docs/miner.md` 均写明主网 netuid 34（finney）、测试网 169。本文只拆解当前 Yugos 机制，旧 GAS 的检测/生成双轨、KOTH 车道划分等不再适用，引用旧资料时须注意时效。

## 01 业务场景

Yugos 要产出的不是一个大模型，而是一个「System One 决策模型」：对每个推理请求（以及 Agent 任务的每一轮），决定调用哪个 provider、哪个具体模型、用什么 reasoning effort（推理强度）。目标函数写在 README 里：更好的答案、更低的成本、更少的时间。

- **输入**：原始请求的公开对话消息、工具定义与生成设置（`ModelInput`）。Router 只能看这些，不能改写 prompt。
- **产出**：每轮恰好一个 `ModelChoice`（provider + 精确 model ID + effort）。Router 不能直接返回答案、不能拼 provider 请求、不能做投票/升级/截断重试/事后修复；宿主把原始请求原样转发给所选模型，再对回复评分并记录花费与时间。
- **约束**：可选模型以服务发布的 world card 为准（模型、effort、经审查的 token 上限与价格，含 sha256）；`models.json` 必须预先声明全部可能调用的选择，未声明的调用该题记 0 分，无自动替换（可声明一个 universal fallback，见下）。提交包上限 24 GiB / 4,096 文件，托管 worker 无网络、无 provider 凭证。
- **竞赛形态**：只有一个竞赛、一个 router。Chat/QA、math/code、agentic 三类是同一总分的组成部分，不是三条独立车道。挑战者与现任冠军在同一批题目上同题对决（duel），而非排行榜刷分。

## 02 参与主体

- **Miner（router 提交者）**：提交训练好的 router 代码 + 权重（`model.py` 的 `load_model(weights_path)` 返回带 `route(input) -> ModelChoice` 的对象，权重如 `model.safetensors`，外加 `models.json` 声明）。权重必须实质影响路由，装饰性权重不合格。成本结构特殊：托管评估不需要 miner 自备 provider 账号/API key，但评估本身要 miner 预付 credit——v0.2.0 contest 每次新评估预留 $300（$250 模型调用 + $45 计算 + $5 评估服务，均为额度、按实际用量结算、未用部分释放）；本地调试则用自己的 key 与花费。每个 hotkey 有滚动 24 小时新 ZIP 提交上限。
- **Validator**：职责被刻意做薄。不下载 miner 代码、不调 provider、不重新评分；只读评估服务发布的已确认结果，校验 content hash、netuid、竞赛大版本（`yugos-overall-v2`）与确认时间，把冠军名单映射为当前 UID 并设权重。需要已注册且有 validator permit 的 hotkey（或子网 owner hotkey）、链与结果端点（`https://upload.yugos.ai`）的出站 HTTPS、持久化 state 文件；不需要 provider key，也不需要基准数据。
- **Subnet Owner / 评估服务运营方（BitMind）**：事实上最重的角色。托管服务负责准备 live benchmark（仓库不下载竞赛数据集）、运行提交、转发 provider 调用、评分、记账、发布结果与 policy。链上 commitment 只是上传归档的审计记录，评估在服务接受上传时即开始。也就是说，评分的执行与题目的保管集中在运营方，validator 只做转录与新鲜度/完整性校验。
- **外部需求方**：需要多模型接入的开发者/应用方。Yugos 同时以同名产品对外提供 OpenAI 兼容 API（单一 endpoint、自动路由、回报实际所用模型与成本），预付费接入；但公开文档未声明产品端实际服务的就是竞赛当前冠军 router，两者应理解为同一团队的相关业务，而非已证实的同一条流水线（见 06）。

## 03 激励规则

### 竞争目标与交付接口

Miner 的目标是让自己的 router 在同题对决中以足够大的净值（net value）优势击败现任冠军。交付物是离线提交的归档包，而非在线服务：打包（`ycli pack`，本地完成、生成带哈希的 manifest）、上传、确认、链上 commitment。托管 worker 每轮评估一个 worker（2 核 / 16 GiB；代码 import 加速库时附一张 A10 24GB GPU；Python 3.12；网络阻断），`route` 单次调用上限 30 秒。

### 评分：净值 NV

挑战者 A 与冠军 K 在同一批题上比较。下一版竞赛包 `v0.2.0`（文档明示为「next competition pack」，是否已 live 以服务发布的 policy 为准，本文未核实其上线状态）参数：m = 30、k = 100，校准包 2,642 题（1,438 公开 + 1,204 私有），最多 8 题并发。类别权重：chat_qa 0.40、math_code 0.35、agentic 0.25。

```text
NV_c = 100 * Σ_i [ u_i * (g_A,i - g_K,i) - (s_A,i - s_K,i) / V_c - (t_A,i - t_K,i) / T_c ] / n_c
NV   = 0.40 * NV_chat_qa + 0.35 * NV_math_code + 0.25 * NV_agentic
```

- `g` 为每题得分（错答/缺答记 0，但花费与时间照算）；难題（校准面板无人解出，默认阈值 solve share ≤ 0）权重 `u_i = 2`，普通题为 1。
- `s` 为实际 provider 花费（美元，含归属该提交的失败尝试；缺失账单不按免费处理）；`t` 为评分前的工作时间（求解、路由、推理、工具调用）。
- `V_c` 是「一道额外正确答案值多少钱」：v0.2.0 用 `V_c = m * B * w_c / n_c`（B 为校准类别领先者的模型总花费），使一美元在任何类别的惩罚相同——多花相当于 B 的金额约扣 3.33 个总分点，省下 30% 的 B 约加 1 分。`T_c = k * anchor_time_per_question[c]` 为时间的对应锚。库默认（policy 未设字段时）为固定 V = $1/$1/$10 且时间不计价（只作 gate）——具体数值以发布结果携带的 policy 为准，policy 变更即新 policy，同大版本 validator 无需升级即跟随。
- 晋级判定用下置信界而非点估计：v0.2.0 报告 70% 单侧置信界（2,000 次类别内配对重采样 NV 的第 30 百分位），下界 **> 0.2** 且全部 gate 通过才取代冠军。NV 反对称：相同 router 下界为 0、不会赢；两个 router 不可能在同批题上互胜。

### Gates（每类全过）

- **Evidence**：题目确已执行、花费已结算、成本与时间为正，且逐题花费/时间能加总到类别总量。
- **Time**：类别执行时间在绝对预算内（v0.2.0：chat/QA 52,000 秒、math/code 117,000 秒、agentic 145,000 秒，为类别领先者实测时间的 2 倍取整；另有 86,000 秒的 job elapsed deadline），无绝对预算时为校准领先者的 2×。
- **Quality / Hard quality / Private quality**：平均质量与参考值的差距在容差内（容差 = 参考剩余误差的 25%，夹在 2–5 个百分点之间）；hard 子集（≥100 题时）与 private 子集同规则。参考值是类别 high-water mark：每次晋级后升至新冠军的下置信界，只升不降，避免幸运一跑抬高地板。
- **Wording check**（评分包之前的私有检查，对新派发评估已强制执行）：比较 router 在原题、隐藏改写题与相同重复题上的模型选择；若以 95% 置信确认改写使选择变更率上升超过 20 个百分点（扣除 router 自身随机性），整轮在评分包前被拒。探针题不在 2,375 道计分题内（此数字与上文 2,642 题的口径关系文档未说明，待核实），但其 provider 调用消耗本轮预算。

### 权重与排放衔接

Validator 把最近三任冠军按 **85% / 10% / 5%**（现任 / 上一任 / 上上任）设权重；尚不存在的席位份额并入现任，同一 hotkey 保留其占有的全部席位。v0.2.0 从无现任冠军开始：首位合格冠军 100%，随后 90/10，再到 85/10/5。结果被暂停、历史为空、现任冠军未注册或结果过期（默认最长 86,400 秒）时，validator 不发权重交易，链上旧权重保留。权重随后进入协议层 Yuma 共识与排放分配；validator 侧还有 `--blocks-between-weights`（默认 100）与链上 `weights_rate_limit` 双重节流。

## 04 行为分析

- **Miner 的核心权衡从「选最强模型」变成「边际定价」**：NV 把正确答案、美元与秒钟换算到同一尺度，且难題双倍计分。理性策略是把昂贵模型/effort 只花在预计能翻盘的题目上（尤其是难題），简单题走便宜快速的模型；一味全程最强模型会被花费项吃掉，一味最便宜会被 quality gate 与难題权重挡住。文档示例也直说：省 $14.50 可以容忍少对 10 道普通题仍净增分。
- **提交成本改变试错节奏**：每次托管评估预留 $300 额度、按实际结算，加上 24 小时提交上限，miner 会先用 `yugos-evals` 本地包 + 自备 key 做便宜迭代，再把有把握的版本送托管评估；本地分数与 live 包、价格、硬件不同，只能作调试信号。这也抬高了小玩家的参与门槛（见 05）。
- **声明面即策略面**：`models.json` 声明的选择集合、fallback 的选取都是策略变量——fallback 只在所选 provider 调用失败（错误状态/拒绝/空答）且宿主免费重试仍失败时触发一次，链式 fallback 不存在，两次调用的花费与时间都计入；宿主侧故障不触发 fallback。声明过宽无直接惩罚，但未声明调用直接记 0，逼 miner 让声明与 router 实际输出严格一致。
- **Validator 行为被压缩为运维可靠性**：无评分自由度，理性投入是保证进程常驻、state 持久、`--version-key` 与链上 `weights_version` 一致、及时跟上大版本升级。权重内容全网一致，validator 之间不存在评分策略竞争；其激励更多来自协议层对权重提交本身的回报，而非本子网的评分设计。
- **运营方掌握节奏变量**：题目包、私有题比例、world card 的模型准入与价格、policy 参数（m、k、gate 容差）都由服务发布。Miner 的最优 router 依赖这些外生变量，policy 变更（新 pack 从零开始、无现任冠军）会重置竞争格局，历史冠军席位在 pack revision 下可保留、但全新 contest 可清空。

## 05 机制检验

### 一致性

个体利益与子网目标大体对齐：想拿 85% 席位，必须在同题、含私有题、经改写检查的条件下，以更低成本与时间答对更多（尤其难題），这正是产品端路由想要的性质。85/10/5 的残席设计给前任冠军留了尾部激励、平滑了单点胜负的方差，但也意味着「赢一次」能吃三届席位，头部集中度极高——除前三任冠军外其余 miner 权重为 0，这是刻意的 winner-take-most，而非按名次摊分。

### 已观察到的问题

- **身份与资料时效**：SN34 在 2026 年 10 月由深伪检测整体切换为 Yugos，仓库同月新建。大量第三方页面仍以 BitMind 深伪检测描述 SN34（核验日搜索仍可复现），按旧资料理解激励会全错。这是子网槽位可整体换产品带来的信息风险，本文已在开头标注。
- **被排除权重复用**：`docs/miner.md` 记载，自 2026-12-10 05:30 UTC 起入队的托管评估，admission 会检查提交权重是否完整匹配某个先前被排除的路由模型的已验证签名，完整匹配在 CPU 检查阶段直接拒绝（部分相似不触发）；合法共享 base model 可申请运营方复核。说明此前已出现过需要排除的提交/模型，文档未公开细节，本文不臆测。
- 未检索到公开的链上漏洞利用或官方事故修复记录；竞赛代码 2026-10 才出现，运行历史短，机制尚无长期实证。

### 潜在风险与应对

- **基准过拟合/指纹识别**：私有题（v0.2.0 占 1,204/2,642）、wording check、以及明文禁止识别 benchmark 标识/提示指纹、背题到路由的查表、利用评估顺序，合规审查在竞赛评估前执行；权重须实质驱动路由、推断不得依赖其他样本或顺序。残余风险：审查含人工/运营判断成分，标准的可预期性取决于运营方执行。
- **刷分与女巫**：同题对决 + 下置信界 > 0.2 使随机噪声难以晋级；相同 router 不能自胜，复制冠军无收益。女巫多 hotkey 并不能摊分权重（只有前三任冠军有份），但可用于绕 24 小时提交上限做并行试错——代价是每个 hotkey 独立注册与独立评估付费，经济上自我限制。
- **权重复制（validator 侧）**：validator 本就被设计为转录同一份发布结果，复制无从谈起；真正的信任点转移到了评估服务：题目保管、评分执行、花费记账、结果发布都集中在运营方，validator 只能校验哈希/版本/新鲜度，不能复算分数。服务若被攻破或运营方作恶，validator 无独立纠错手段；暂停/过期时保留旧权重是唯一的 fail-safe。
- **价格与可用性外生风险**：可选模型、价格、限额由 world card 决定且随 provider 变化；已声明模型临时不可用时调用按 provider 错误计，fallback 只能兜一次。Router 的最优策略可能因 provider 调价/下线而失效，与 miner 自身能力无关。
- **参与门槛**：$300/次的评估预留（实际结算）+ 本地调试的自备 key 花费，使高频迭代对小玩家不友好；若冠军席位长期被少数资金充足的提交者占据，竞争的开放性会打折。文档未公布评估费用的补贴或免费额度政策（待核实）。

## 06 商业价值

- **产出形态**：一个持续被同题对决打磨的路由决策模型，及其背后的评测基础设施（题目包、评分器、花费/时间记账、world card 模型目录）。路由的价值主张直接可量化：同等质量下更便宜/更快，或同等预算下质量更高。
- **潜在付费方**：接入多家模型的应用开发者、企业内部 AI 平台、coding 工具等——他们为「一个 endpoint + 自动选模 + 成本可视」付费，省去自建路由与逐家对接。公开资料显示 Yugos 产品端为 OpenAI 兼容 API、预付费接入（第三方报道称 $10 起充，本文未在官方仓库内核实该价格）、回报实际所用模型与成本，并有面向 coding 工具的封装。
- **商业化边界与未核实项**：官方仓库只覆盖竞赛侧（miner/validator/本地评测），产品端定价、客户数、收入均不在仓库内，本文不作推断；产品是否实际部署竞赛冠军 router，公开文档未声明，不能假设竞赛产出已直接变现。评估费用由 miner 预付，构成运营方的成本回收渠道之一，但其与产品收入的关系未公开。可持续性取决于：路由节省的成本是否显著大于接入与信任成本、provider 价格战是否压缩路由价值、以及集中式评估的信任模型能否被付费方接受。

## 扩展资料

- **官方文档**：[仓库 README](https://github.com/BitMind-AI/yugos)（SN34 身份与一轮流程）、`docs/miner.md`（提交接口、合规与评估费用）、`docs/scoring.md`（NV 公式、gates、wording check）、`docs/validator.md`（权重转录与运维）、`docs/models.md`（world card 与可声明模型）、[yugos.ai](https://yugos.ai)（产品站，README 链接）。
- **核心评分与激励源码位置**（均在 `BitMind-AI/yugos`，路径经仓库树核实）：
  - `packages/yugos/src/yugos/competition/net_value.py`：`net_value()`、`category_net_value()`、`question_net_values()`、`lower_bound()`、`category_gates()`、`high_water_marks()`、`NetValuePolicy`。
  - `packages/yugos/src/yugos/competition/rules.py`：`decide_challenge()`（晋级判定）、`KING_SHARES = (0.85, 0.10, 0.05)` 与 `king_weights()`、`COMPETITION_VERSION = "yugos-overall-v2"`、`CompetitionSnapshot` / `CompetitionPublication`。
  - `packages/yugos/src/yugos/validator.py`：`read_result()`（哈希/netuid/版本/新鲜度校验）、`validator_step()`、`weight_schedule()`。
  - `packages/yugos/src/yugos/competition/difficulty.py`：难題划分相关逻辑。
  - `packages/yugos-evals/src/yugos_evals/`：本地评测包（`catalog.py` 基准目录、`scorers/` 各类评分器、`local/` 本地 runner 与定价），仅供本地调试，非 live 评分路径。
- **相关论文或技术报告**：官方仓库未链接论文；路由/模型选择属已有研究方向，本文不额外引用未经核实的文献。
- **待核实清单**：v0.2.0 pack 是否已 live（文档称 next pack）；2,375 计分题与 2,642 题的口径关系；产品端 $10 起充与冠军 router 部署关系；评估费用补贴政策。以上均以服务发布的 policy 与官方后续文档为准。
