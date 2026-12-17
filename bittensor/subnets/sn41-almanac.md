# SN41 Almanac 机制拆解

> **合规声明**：本文仅做子网博弈逻辑、激励机制与工程实现研究，不构成任何代币交易指导、投资推荐或收益测算；涉及预测市场的部分只讨论评分机制，不提供任何下注或交易建议。

| 字段 | 内容 |
| :--- | :--- |
| 子网名称与 NetUID | `SN41 Almanac`（前身 Sportstensor） |
| 业务方向 | 预测决策 / Agent |
| 官方仓库 | https://github.com/corvxai/almanac |
| 代码版本或 Commit | `5fe9c90e4643`（2026-12-15） |
| 研究与核验日期 | `2026-12-17` |
| 贡献者 | mia03ther (MIA_Ether) |

## 01 业务场景

SN41 现行身份是 Corvus Labs 的 **Almanac**，定位从早期的体育预测（Sportstensor）扩展为通用预测市场与智能体预测。身份演变有公开证据：旧仓库 `sportstensor/sn41` 已于 2026-07-20 归档，现行代码在 `corvxai/almanac`，仓库活跃（2026-12-16 仍有推送）。本文以现行机制为准。

它由两个激励机制（Incentive Mechanism）组成，验证者把两边分数混合后上链设权重：

- **IM1 Almanac Market**（权重份额 0.95）：矿工在 Almanac 预测市场终端（almanac.market，基于 Polymarket 的 builder 归因）上以真实资金参与，验证者按其交易历史评分。
- **IM2 Almanac Forecasting**（权重份额 0.05）：矿工提交预测 Agent，验证者在锁定的 Docker 沙箱中运行 Agent 对事件做预测，并生成推理轨迹（reasoning traces）供数据管线使用，按准确度与校准度评分。

输入是事件与市场价格，产出是可验证的预测表现记录与推理轨迹数据。核心问题：如何让「预测能力」变成可度量、难伪造的链上激励信号。

## 02 参与主体

- **Market 矿工**：在 SN41 注册 UID，把 Almanac Market 账户与 UID/hotkey 绑定，以自有资金参与预测市场；买入交易收 1% 费用（`VOLUME_FEE = 0.01`），费用进入奖励池预算。成本约束是真实资金风险与费用损耗。
- **Forecasting 矿工**：在 Almanac Portal 建账户、充 credits，用 `miner/cli.py` 提交预测 Agent；Agent 在验证者沙箱中被执行，矿工不在线答题。
- **Validator**：同步矿工元数据与市场活动；在 Docker 沙箱（`docker_runc`，超时 240 秒、内存 1024MB、1 CPU、并发 8）中运行 Agent；经中心网关（`api.almnc.ai`）代理 LLM 推理与数据提供方（Polymarket、web_search）；混合两机制分数并上链。无需 GPU，LLM 推理走远程网关。
- **Subnet Owner（Corvus Labs）**：运营终端、Portal、编排器（orchestrator）与网关，是机制参数的实际制定者。
- **外部需求方**：预测市场参与者与需要预测/推理轨迹数据的机构（官方自述，未独立核验客户与收入）。

## 03 激励规则

**权重混合**：`src/core/constants.py` 中 `market_weight_share = 0.95`、`forecasting_weight_share = 0.05`，滚动窗口 30 天。

**Market 评分**（`src/validator/market/constants.py`、`scoring.py`）：

- 核心是 Pareto 旋钮 `PARETO_ALPHA = 0.65`：1.0 只付成交量、0.0 只付 PnL，当前取中间偏成交量一侧，注释称其为评分模块「最重要的一个数字」。
- PnL 与成交量同用一个衰减 `EDGE_DECAY = 0.93`（半衰期约 9.5 天），奖励持续的 edge 与在场量，而非一次性运气。
- 单个交易者份额上限 `CONCENTRATION_CAP = 0.20`，且有效上限不低于「实际得分人数均分 × 2.5」（`CAP_RELAX_FACTOR`），避免薄 epoch 中上限把分布压平。
- 费用返还下限：有真实 trailing edge 的活跃交易者至少拿回本 epoch 所付费用的 0.57 倍（`FEE_FLOOR_MULTIPLIER`），资格要求衰减 PnL/衰减成交量 > 0.005，且下限总支出不超过活跃池 40%。代码注释明确防「PnL 中性的刷量变成印钞机」：boost 后下限不得超过 1.0 倍费用，导入时校验。
- 资格门槛：epoch 成交量 ≥ 1.0、至少 5 笔交易；休眠但历史为正的矿工有 0.25% 的 dust 预留。
- 订单归因用 Polymarket builder code，买入 1% 费、卖出零费，Almanac 拒绝卖出单使用买入 code。

**Forecasting 评分**（`src/validator/forecasting/scoring.py`）：

- 复合分 = 0.70 × Accuracy + 0.30 × Edge。Accuracy 是相对预测时点市场价格的 Brier skill；Edge 是居中后的市场相对 Brier 差 + PnL。
- 四道资格门（任一失败记 0）：无效预测率门、最小样本门、基线门（加权 Brier 不优于恒 0.5 的抛硬币基线记 0）、不活跃门（超时线性衰减至 0）。
- 显著性乘子 rho：随有效样本量走 logistic S 曲线，约 15–20 条预测前保持下限，约 170 条趋于饱和，抑制小样本运气。
- 时间衰减用日历时间指数半衰期（非 EMA），函数无状态、与验证者 tick 顺序无关，可复算。

## 04 行为分析

- Market 矿工的理性策略是「持续小额高频 + 真实 edge」：衰减机制惩罚一次性大赚后躺平，Pareto 旋钮奖励成交量但费用下限只对有真实 ROI 的人开放，纯刷量在费用上净亏。
- 集中度上限抑制单个大户吃掉池子，但也意味着头部矿工边际收益递减，理性选择是把资金分散到更多事件而非加码单一事件。
- Forecasting 矿工要拼的是「比市场更准」而非「准」本身：Brier skill 以市场价为锚，复制市场价格只能拿到 allowance 小额分；同时样本量决定 rho，冷启动期需持续提交熬过显著性爬坡。
- 验证者侧成本主要在沙箱执行与网关调用，参数（超时、并发、内存）直接决定可评估的 Agent 规模。

## 05 机制检验

- **利益一致性**：Market 池预算与费用挂钩，奖励来自参与者自付费用再分配，激励与「真实参与」绑定较紧；Forecasting 以市场为锚，避免奖励无信息预测。
- **已观察到的问题**：机制身份与参数迭代很快（Sportstensor → Almanac、旧仓归档、权重份额与旋钮均为代码常量可随时调整），外部参与者面临参数变更风险；本文参数以核验日代码为准。
- **潜在风险与应对**：
  - 刷量/对倒：费用下限的 ROI 门（>0.005 且分母随自身成交量增长）+ 下限不超过费用本身，设计上使 PnL 中性刷量无法净赚；但多账户协同对倒的检测细节未在公开代码中完整呈现，标注为未核验。
  - 中心化：终端、编排器、网关、Portal 均由运营方控制，交易历史与 Agent 执行结果经中心服务汇总，验证者的独立复算能力取决于这些数据的公开程度。
  - 权重复制：权重由各验证者按同一代码计算，差异主要来自数据同步时点；commit-reveal 等协议层机制不在本文范围。
  - Agent 作弊：沙箱锁定（资源限额、代理 socket、轨迹有效性检查 `trace_validity.py`）防 Agent 逃逸与伪造推理轨迹。

## 06 商业价值

产出有两类：预测市场终端的流量与费用（1% 买入费是明确的商业模式），以及 Agent 预测的推理轨迹数据（官方称用于数据管线）。潜在付费方是预测市场用户与需要预测信号/轨迹数据的机构。目前公开可验证的是终端在 beta 运行、代码活跃迭代；用户量、费用收入与数据客户均无可独立核验的公开数据，本文不作推测。经济可持续性边界在于：奖励池若主要靠参与者费用再分配，则需要持续的新增参与与成交量支撑。

## 扩展资料

- **官方文档**：https://github.com/corvxai/almanac（README 含双机制说明）；终端 https://almanac.market ；Portal https://portal.almnc.ai
- **核心评分与激励源码位置**：`src/core/constants.py`（权重份额 0.95/0.05）、`src/validator/market/constants.py` 与 `src/validator/market/scoring.py`（Pareto 旋钮、衰减、集中度上限、费用下限）、`src/validator/forecasting/scoring.py`（Brier skill、资格门、rho 显著性）
- **相关论文或技术报告**：暂无公开论文；旧机制见已归档仓库 https://github.com/sportstensor/sn41 （2026-07-20 归档）
