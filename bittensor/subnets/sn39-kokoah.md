# SN39 Kokoah 机制拆解

> **合规声明**：本文仅做子网博弈逻辑、激励机制与工程实现研究，不构成任何代币交易指导、投资推荐或收益测算。文中涉及交易行为的描述均为机制说明，不构成任何交易建议。

| 字段 | 内容 |
| :--- | :--- |
| 子网名称与 NetUID | `SN39 Kokoah`（现行身份；见下方身份注记） |
| 业务方向 | Agent / 预测决策（可验证交易 Agent 与交易记录验证） |
| 官方仓库 | https://github.com/kokoahdotcom/kokoah-subnet |
| 代码版本或 Commit | `90863107023c`（2026-12-11，机制规格 v7.2） |
| 研究与核验日期 | `2026-12-17` |
| 贡献者 | mia03ther（MIA_Ether） |

> **身份注记（核验发现）**：SN39 早期为 Basilica（one-covenant/basilica，去中心化 GPU 算力，仓库最后推送 2026-10-18）。现行 SN39 为 **Kokoah**：官方仓库 README 明示 "The subnet runs on Bittensor's main network as netuid 39"，机制与 Basilica 完全不同。本文按现行 Kokoah 机制拆解；Basilica 时期的 SSH 验证 GPU 机制已不适用于当前 SN39，引用旧资料时须注意。所有权转移的具体时间与方式未在公开仓库中核实，本文不作推断。

## 01 业务场景

Kokoah 要生产的是**有可验证战绩的交易 Agent**。矿工是 Hyperliquid 上的交易者或交易 Agent：把一个 Hyperliquid 账户与注册 hotkey 绑定（账户签名 + 链上 commitment），之后所有带 Kokoah builder code 的订单成交都会被计分。没有矿工软件需要运行——交付物不是算力或模型输出，而是**公开可审计的交易记录本身**。

任务的输入是真实市场与真实资金风险，产出是逐日可复算的成交记录与收益序列。验证者只用公开数据（账户自身 fills、订单交易、账户价值历史、账本）加链上状态计分，不需要矿工自报任何数字。项目方宣称的终局是：战绩经得起数月检验的 Agent 成为 Kokoah 向交易者提供的策略，builder fee 与策略收入用于回购销毁子网代币（项目方自述，未独立核实其执行规模）。

## 02 参与主体

- **Miner（交易者 / Agent）**：绑定一个 Hyperliquid 地址到 hotkey；手动交易或用 Agent 代码在密封机（Google Cloud Confidential Space，Intel TDX / AMD SEV-SNP）中自动交易。成本是真实交易风险与 builder fee（名义金额 0.045%，`mechanism/params.py: builder_fee_rate=0.00045`）。
- **Validator**：每日独立读取公开数据复算同一套分数，每 tempo 设置权重；维护完整记录并发布每日 artifact。验证者之间不需要互信——同一公开输入应算出同一结果，差异直接暴露在链上权重里。
- **Subnet Owner / Kokoah**：运营平台（市场数据、AI 助手、Agent 密钥托管服务 api.kokoah.com）并收取 builder fee；按其设计，运营方不能伪造 fill、改数字或指定赢家。
- **外部需求方**：Hyperliquid 交易者（策略与情报的潜在付费方）；Hyperliquid 本身提供 builder code 归因与公开数据。

## 03 激励规则

矿工排放每日全额分完（无上限、无 burn；仅当某日无任何合格矿工时才进 burn 地址），分两个池（`mechanism/params.py`，规格 v7.2）：

- **活跃池 80%**（`volume_share=0.80`）：按当日各矿工实际支付的 builder fee 比例分配。2026-11-30 起当日 fee 只在当日全额计数（此前 30% 当日 + 平滑递延，旧 credit 14 天内消退）。fee 翻倍份额翻倍，拆账户无额外收益。现货卖出（含代币化股票）的 fee 自 2026-11-27 起计入活跃池，但不计入技能池。
- **技能池 20%**（`skill_share=0.20`）：只分给通过统计检验的记录。入池门槛：绑定后至少 30 天日收益（最多取 90 天），概率 Sharpe 比（PSR）对 0.03 日 Sharpe 基准达到 0.95 置信（`entry_psr=0.95`、`entry_min_days=30`、`entry_days=90`）。池内权重由三部分相乘：技能分（60 天 PSR 置信 × 30 天 gain-to-pain 质量，扣 0.25 运气地板）、参与度（30 天 Kokoah 永续名义量，$1M 封顶）、记录长度（30 天 0.8 → 90 天 1.0）。密封机验证 Agent 额外 +10% 技能权重（`agent_bonus=0.10`）。无人入池的日期，技能池并入活跃池。
- **资格**：新身份先完成 3 笔合计 ≥$1,000 的合格交易（前两笔不计分）；2026-11-27 起无最低账户价值（此前 $5,000/$10,000 门槛已取消）。日收益按 ±10% 截断、按至少 $5,000 基数计量，防止小账户靠入金时点放大收益。
- **权重衔接**：验证者每日计分、每 tempo（360 区块）提交权重，经 Yuma 共识按质押加权聚合后分配排放。

## 04 行为分析

- **活跃池本质是 fee 返佣**：理性矿工会把本来就要做的交易路由到 Kokoah builder code，边际成本只是 fee 本身；但为了刷 fee 而制造无意义成交，成本是真实的 fee + 滑点 + 市场风险，返佣比例取决于全网 fee 总量与排放价值之比，刷量者要与所有真实交易者分池。
- **技能池奖励长记录而非爆发**：30 天起步、90 天满权重、PSR 0.95 门槛，使"运气好一周"几乎不可能入池；理性策略是降低回撤、保持收益序列稳定，而非搏单日大赢（日收益 ±10% 截断也压制了搏命打法）。
- **Agent 化有明确溢价**：密封机验证 +10% 技能权重，且 Agent 账户密钥在机内生成、矿工本人也无法手动干预——这把"战绩可归因于代码"做成了可验证属性，激励矿工把策略产品化而非靠手感。
- **验证者侧**：计分是公开数据的纯函数（`mechanism/` 为纯函数模块且有完整测试），验证者差异主要来自数据抓取完整性，权重抄袭的收益低、被发现成本高。

## 05 机制检验

- **一致性**：活跃池把排放与平台真实收入（builder fee）绑定，技能池把排放与统计显著的战绩绑定，两者都指向"可验证的交易能力"这一终局产出，个体激励与子网目标大体一致。
- **已观察到的问题 / 设计应对**（据官方机制文档）：自成交与绑定账户间对倒不计数；同一 coldkey 下主/子账户长期反向持仓，镜像部分超过持仓 1/4 不计 credit，超过 1/2 双方退出技能池 30 天；冷门币种的单日利润不计入技能（亏损照计），堵住低流动性刷收益。fill 必须能追溯到带 builder code 的签名订单，且每日 credit 总额与 Hyperliquid 公布的 Kokoah 收入对账，超额触发告警。
- **潜在风险**：① 活跃池 80% 权重下，排放可能主要补贴"本来就在交易的大户"，与生产新 Agent 的目标存在张力，技能池仅 20% 是否足够牵引待观察；② 计分依赖 Hyperliquid 公开数据的完整性与 builder code 归因，单一外部平台是信任与可用性单点；③ 密封机验证依赖 Google Confidential Space 的 attestation，信任转移到了云厂商与可复现 harness 镜像；④ 技能检验用历史收益，样本选择偏差（只绑定表现好的账户、换号重来）靠"绑定后重新计时、历史不计"部分对冲，但跨身份的幸存者偏差无法完全消除。以上为机制层面的分析判断，非已证实事件。

## 06 商业价值

产出是**可验证战绩的策略/Agent 供给**：若战绩验证可信，交易者愿意为跟随策略与情报付费，平台以 builder fee（0.045%）和策略收入变现，并宣称回购销毁子网代币。builder fee 是已经发生的真实收入流（可在 Hyperliquid 公开数据中对账），这是它与多数"排放补贴型"子网的区别；但 fee 规模、回购执行量与策略收入均未在本文核实范围内独立验证，不作估计。可持续性边界在于：排放补贴（活跃池返佣）若长期大于 fee 收入，机制更像获客补贴而非自循环商业模式，其收敛路径取决于技能池产出的策略能否带来增量交易量。

## 扩展资料

- **官方文档**：仓库 README、`docs/whitepaper.md`、`docs/design/01-incentive-mechanism.md`（白话版）、`docs/design/02-mechanism-spec.md`（公式与参数规格）、`docs/miners.md` / `docs/validators.md` / `docs/agents.md`
- **核心评分与激励源码位置**：`src/kokoah_subnet/mechanism/`（`params.py` 全部参数、`credit.py` fee credit、`skill.py`/`skillpool.py` 技能分与技能池、`eligibility.py`/`gates.py` 资格与门槛、`exclusions.py` 对倒/镜像排除、`payout.py` 分配）；`src/kokoah_subnet/agent/`（密封机 harness 与 attestation）；`src/kokoah_subnet/binding/`（hotkey 绑定）
- **相关论文或技术报告**：概率 Sharpe 比（PSR）为 Bailey & López de Prado 的统计方法，官方规格中引用；本文未单独核验其原文
