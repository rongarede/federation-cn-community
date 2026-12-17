# SN15 ORO 机制拆解

> **合规声明**：本文仅做子网博弈逻辑、激励机制与工程实现研究，不构成任何代币交易指导、投资推荐或收益测算。文中涉及的购物任务均为模拟环境内的基准任务，不涉及真实交易指导。

| 字段 | 内容 |
| :--- | :--- |
| 子网名称与 NetUID | `SN15 ORO` |
| 业务方向 | Agent / 数据生产（购物 Agent 竞赛与轨迹数据） |
| 官方仓库 | https://github.com/ORO-AI/oro |
| 代码版本或 Commit | `6b63d706dbac`（2026-12-11，validator 成本截止默认开启） |
| 研究与核验日期 | `2026-12-17` |
| 贡献者 | mia03ther (MIA_Ether) |

## 01 业务场景

ORO 是 ORO AI（自述为应用 AI 研究实验室，创始团队为 Y Combinator Fall 2026）运营的开放 Agent 竞赛子网，评估 AI Agent 完成模拟购物任务的能力。任务形态：给定模拟购物者的自然语言需求与预算，Agent 通过每个「世界」（world）自带的工具逐步操作——检索目录、比较商品、必要时向购物者追问缺失需求、应对任务中途的变化——最终下单一件商品，或在需求无法满足时明确拒绝（decline）。每一步一次工具调用，单任务有时间上限（公开文档口径约 300 秒，未独立复现）。

基准为 **ORO Bench**，由早期的 ShoppingBench（arXiv:2508.04266）演化而来：2026 年 9 月子网把评分套件从 ShoppingBench 换成 ORO-Bench，资格赛为 525 个任务（7 个任务族各 75 个：意图拆解、检索召回、约束满足、偏好推理、排序、恢复、理由说明），正式 race 使用 90 个隐藏问题（第三方周报口径，见扩展资料；具体数字随套件版本变化，以官方文档为准）。关键设计是**每场 race 使用一套新编译的世界**（目录、工具、任务），封存在签名、版本化的 EnvPack 中，赛前不公开；本地练习世界与 race 世界分开编译，本地分数不能预测 race 分数。

产出有两层：一是排行榜上的最优购物 Agent 本身，二是竞赛持续产生的**多轮 Agent 轨迹数据**。团队 2026 年 6 月的论文（Bansal et al.）把子网定位为「轨迹数据制造机」：用激励对齐的竞赛批量产生带判分的轨迹，用于小模型购物 Agent 的 SFT+GRPO 后训练，并报告了在留出集上的提升（作者自报，未独立复现）。

## 02 参与主体

- **Miner**：提交 Python Agent（定义 `agent_main(problem_data)`），通过注入的 environment 对象驱动购物会话。成本主要是模型推理费用——2026 年 12 月的提交显示 validator 侧已在代理层计量每次运行的模型花费并默认开启成本截止（cost cutoff），即烧钱换分的空间被显式封顶。提交有冷却期（公开口径每 hotkey 约 18 小时，未独立复现）。
- **Validator**：从 ORO Backend 领取工作，在隔离 Docker 沙箱中运行 miner Agent，执行签名 EnvPack、收集 episode 回执、按密封答案判分，并周期性提交链上权重。硬件门槛公开口径为 16GB+ RAM（推荐 32GB）、Docker、SN15 注册 hotkey 与最低质押权重。
- **Subnet Owner / Backend 运营方**：ORO AI 同时运营 Backend——编排资格赛与 race、编译并签名世界包、聚合各 validator 的运行结果、指定「当前最优 Agent」（top）并发放 epoch 钉死的 standings。这是本子网最核心的信任集中点（见 05）。
- **外部需求方**：潜在付费方是需要购物/商务 Agent 能力与轨迹数据的商家、平台与模型团队；目前公开材料以研究与基准发布为主，未见可核验的付费客户名单（见 06）。

## 03 激励规则

- **单任务判分是二值的**：完成结果与密封答案比对，完全正确且在世界声明的预算内记 1，否则记 0。失败按类别标注（未完成、需求未满足、未追问到需求、未跟上变化、流程要求未满足、非最优选择等）；环境故障不计分并重跑，一轮中超过 30% episode 无判定则整轮按基础设施故障重评（官方文档口径）。分数来自运行时判定，不来自 Agent 自报。
- **Race 与资格门槛**：新 Agent 先过资格赛（动态门槛，公开口径上限约 55%；换套件当天曾临时降至 30% 过滤坏 Agent），再进入隐藏题 race；race 底部大比例淘汰（第三方口径约 65%，未独立复现），存活者晋级下一场。胜负看难度调整后的近三场 race 平均（Overall），挑战者须超过一个**衰减门槛**才能夺走榜首，防止微小改进频繁换位。
- **权重分配（源码核实）**：`subnet/validator/weight_distribution.py` 实现确定性权重向量——单旋钮 `t_burn`（默认 0.75，Backend 的 `emission_baseline_burn_rate` 为真源），榜首 Agent 拿 `t_top = 1 - t_burn`（默认 25%），其余存活者按名次拿整数线性递减的尾部权重（M, M-1, …, 1），尾部份额从 burn 预算里出、榜首份额不随参赛人数变化。尾部保护的目的是让存活者在 race 间隔期保持非零排放、免于被 prune。无指定榜首时（新子网、换套件、榜首被 discard），榜首份额不发给任何人、直接进 burn 槽——代码明确拒绝用 race 第一名自动合成榜首，25% 槽位只属于 Backend 指定的 top。
- **Validator 如何衔接 Yuma**：`subnet/validator/weight_setter.py` 每约 22 分钟（链上 WeightsSetRateLimit 为 100 区块 ≈ 20 分钟）拉取 epoch 钉死的 standings，构造与其它 validator 逐字节一致的 u16 权重向量后上链；确定性是承重设计，因为 SN15 的 kappa = 0.5，尾部向量不一致会使中位数塌缩为 0、保护失效。私有 standings 缺失满一个 epoch 后才回退到公开榜首（且须过 reveal embargo），再不行则保持上一版链上向量不变。
- 协议层排放切分（owner/validator/miner）为链上默认口径，本文不做收益测算。

## 04 行为分析

- **Miner 的理性策略**是把 Agent 做成「约束求解器」而非聊天机器人：二值判分下，差一点与全错同分，边际收益集中在把最后一类失败清零——追问缺失需求、跟踪中途变化、在满足约束的前提下选最便宜/最优。这解释了任务族设计（意图拆解、恢复、理由说明）与失败分类的对应关系。
- **成本截止改变了军备竞赛的形状**：模型花费被计量并封顶后，无限堆大模型调用的收益被截断，竞争转向提示工程、工具调用效率与小模型蒸馏——这与团队「用轨迹训小模型」的叙事自洽。
- **赢家通吃 + 衰减门槛**使榜首位置粘性很强：挑战者需要显著更强而非略强，理性 miner 会攒一次大改进再提交（叠加提交冷却），而不是高频小步试探；尾部递减权重则让「活着晋级」本身有保底价值，中游 Agent 的目标先是别被淘汰。
- **Validator 的策略空间很小**：权重向量是确定性函数，validator 的价值在如实运行沙箱与及时上链；偏离共识向量只会损害自己的 vtrust。这把 validator 从「裁判」降为「执行节点」，裁判权上移到 Backend。

## 05 机制检验

- **一致性**：miner 利益（赢 race）与子网目标（更强的购物 Agent + 高质量轨迹）在任务设计层面一致；二值判分、隐藏题、新编译世界三件套有效压制了背题与过拟合公开集。
- **已观察到的问题 / 结构性风险**：
  - **Backend 是单点信任锚**：出题、编译世界、聚合结果、指定榜首、设定 burn 率全在运营方 Backend；validator 只执行与复算权重向量，无法独立验证 race 排名的产生过程。源码中榜首槽位「只属于 admin 指定的 top」是这一点的直接证据。
  - **判分口径曾出现文档与代码不一致**：第三方 2026 年 9 月核查发现文档描述的逐族 verifier 平均分与当时代码中「成功率 × 0.3–1.0 推理系数」并存；现行 README 口径为二值判分，推理判官（LLM reasoning judge）是否仍在现行评分链中，未能从公开源码确认，标注为未核验。
  - **套件可被运营方整体更换**（2026 年 9 月 ShoppingBench → ORO-Bench）：miner 的历史优化可能一夜作废，这是中心化出题的固有代价，换套件当天的门槛临时调整也显示规则弹性在运营方手里。
- **潜在风险与应对**：女巫/多 hotkey 刷存活尾部——尾部份额总量被 burn 预算封顶，多开只稀释自己；权重复制——确定性向量使复制无意义，commit-reveal 与 epoch 钉死 standings 进一步压制抢跑；Agent 代码抄袭——提交有静态分析与哈希比对（第三方口径，未独立复现），且新世界使抄来的策略需要真实泛化。真正的残余风险是 Backend 本身：若运营方停摆或作恶，validator 无从接管出题与排名。

## 06 商业价值

外部价值主张有两条：一是可复用的购物/商务 Agent 能力与基准（ORO Bench、SMB Bench），二是持续产生的带判分轨迹语料。团队背景（YC Fall 2026）与论文、基准的公开释放在 Bittensor 子网中属于较强的可验证产出。边界同样清楚：目前公开可核验的是研究产出与竞赛运行本身，**未见可核验的付费客户、收入或 API 商业化数据**；「开放购物 Agent 市场」的定位与当前「模拟基准竞赛」的实际形态之间还有距离，商业化可持续性取决于轨迹数据与 Agent 能力能否被外部买家验证和采购。

## 扩展资料

- **官方文档**：https://docs.oroagents.com ；排行榜 https://oroagents.com/leaderboard
- **核心评分与激励源码位置**：
  - `subnet/validator/weight_distribution.py` — `compute_pinned_weights` / `compute_hotkey_weights`：burn 旋钮、榜首 25%、存活尾部递减
  - `subnet/validator/weight_setter.py` — `_qualifiers_to_finishers`、`WeightSetterThread`：epoch 钉死 standings、22 分钟权重节拍、回退策略
  - `subnet/validator/backend_client.py`、`env_pack_loader.py`、`sandbox_runner.py` — Backend 领活、签名 EnvPack 校验、Docker 沙箱执行
  - `src/agent/environment_agent.py` — 官方参考 Agent（生产接口形态）
- **相关论文或技术报告**：ShoppingBench（arXiv:2508.04266）；Bansal et al. 2026-06《Bittensor Agent Arenas as a Trajectory Primitive》（作者自报结果，未独立复现）；第三方机制核查 Legible SN15 页（2026-09-09 快照，数字可能已随套件版本变化）
