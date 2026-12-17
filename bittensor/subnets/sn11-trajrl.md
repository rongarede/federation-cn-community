# SN11 TrajRL 机制拆解

> **合规声明**：本文仅做子网博弈逻辑、激励机制与工程实现研究，不构成任何代币交易指导、投资推荐或收益测算。

| 字段 | 内容 |
| :--- | :--- |
| 子网名称与 NetUID | `SN11 TrajRL`（原 Dippy → TrajectoryRL → TrajRL） |
| 业务方向 | 算力与推理 / Agent 基础设施（机密沙箱容量） |
| 官方仓库 | https://github.com/hanlinai/trajrl （现行）；https://github.com/trajectoryRL/trajectoryRL （Season 2 竞赛仓，现为跟随验证者镜像来源） |
| 代码版本或 Commit | hanlinai/trajrl HEAD `84d9ecadb08e`（2026-12-10）；trajectoryRL/trajectoryRL HEAD `ce7313ce9e95`（2026-11-30，Validator v1.0.1） |
| 研究与核验日期 | `2026-12-17` |
| 贡献者 | mia03ther (MIA_Ether) |

> **身份演变（核验重点）**：SN11 早期是 Dippy（Impel Intelligence 的角色扮演 LLM 子网），其官方仓 `impel-intelligence/dippy-bittensor-subnet` 于核验日已 404。其后转为 TrajectoryRL：Season 2 是「融合策略（fusion policy）」竞赛——矿工提交决定每个请求调用哪些开放权重模型的策略程序，验证者在真实沙箱中以隐藏测试打分，胜出策略拟作为 Engy 的 `engy/auto` 上线。现行 v1 又进一步转型：README 顶部明示项目已迁移至 `hanlinai/trajrl`，SN11 现在为**经验证的机密（Intel TDX）沙箱容量**付费，provider 站点（provider.trajrl.com）按 tempo 结算并签名，验证者跟随该结算。本文以现行 v1 为主，Season 2 仅作演变记录。

## 01 业务场景

现行定位是「递归自我改进（RSI）的机密基础设施」：让任何人构建和运行自我改进的 AI，同时保持数据与工作负载机密。`docs/about.md`（2026-11-09）把需求拆成三层：Run（隔离执行不可信 Agent 的沙箱 + CPU/GPU）、Judge（优化器读不到、改不了的评估）、Prove（把声称的增益与背后的运行记录绑定）。

v1 落地的不是完整的 RSI 协议，而是其中最可结算的一块：**机密沙箱容量的供应市场**。矿工（容量提供方）提供经验证的 TDX 沙箱单元，平台记录服务区间，结算方按「经验证的 unit-hours（参考单元小时）」比例切分矿工排放。参考单元以规格计价：`tdx.c3-4` = 1、`tdx.c3-8` = 2，按秒计量、在 tempo 边界切分。

## 02 参与主体

- **矿工 / 容量提供方**：申请准入（申请 → 签署容量预算：上限、就绪下限、退出储备 → 批准 → 供给 → 验证 → 就绪），提供 TDX 沙箱单元；只有 covered、active 或 exiting 的承诺才计酬（v1 抵押要求为 0，见 05）。
- **验证者**：不再独立跑评估，而是**验证并重导**结算：校验 master 签名、用整数数学从 statement 自身的 line items 重算每一个数字、按本地 pinned 的 rails 检查、然后提交权重。另每轮上报签名 heartbeat，公开名册标注 reporting / stale（>15 分钟）/ silent。
- **结算方（provider 站点 `trajrl-provider`）**：唯一计算分配的一方，确定性规则 `pool-v1` / `baseline-v1`，每 tempo 用 master key 签一份 statement。Eleven（Agent 分配）在 statement 里有 `allocation` 槽位，v1 为空。
- **平台（沙箱平台）**：服务证据的唯一写入方，向 `/api/platform/v1/records` 推送 sr25519 签名记录。
- **外部需求方**：需要机密沙箱跑 Agent 工作负载的用户；订单由 admin 发布、提供方以就绪容量应单，分配用固定候选集 + commit-reveal 种子，按发布价 pro rata 支付（`docs/v1-implementation.md`）。

## 03 激励规则

- **切分规则 `pool-v1`**：矿工排放按经验证 unit-hours 比例切分；扣减罚金与结转债务；舍入尘埃与罚金回收（recycle）到 owner hotkey。价格为 admin 目录目标价，钳制在市场源中位数 ±band 内且每 tempo 最大变动受限；记账单位为整数 micro-USD（`usd-v1`），债务永不重定价。
- **验证者重导**：每 60 秒拉取最新 tempo statement（响应上限 4 MiB），重算 `sha256(result_json)` 与 digest 比对，校验原始 sr25519 签名（消息格式 `trajrl-sn11:tempo:v1:{netuid}:{tempo}:{digest}`，payload 里自报的 signer 被忽略），拒绝 tempo 回放；然后 `mechanism.derive(strip(result))` 必须用整数运算精确复现：排放值、池价（`prices[].price_uusd = value × 1000 // total muh`）、bonus、每个 hotkey 的 base/bonus/gross/alloc、每个 coldkey 的 net 与 closing balance、recycle 量、u16 向量。
- **Rails（宪法检查）**：规则版本必须为 `pool-v1`；rails 必须等于验证者本地 pinned 值（默认 rails v2：bonus 关闭、bonus_budget_ppm 100000、bonus_cap_ppm 200000）；付费规格必须在目录内且 live；只付经验证供应；团队 key 永不被付（no self-payment）；总付上限（Σ paid ≤ 排放价值且 ≤ Σ net，余量权重给 owner）；账本连续性（每 tempo opening = 上一 tempo closing，防债务被悄悄抹掉）。
- **决策阶梯**：有效 `allocation` → 提交之；否则有效 baseline `weights`；否则重提交上一个成功落地的向量；否则 100% 给 owner hotkey。hotkey 映射到 uid 用验证者自己的 metagraph，已注销 hotkey 的权重转 owner uid（向量不被静默放大），归一化到恰好 65535；新 tempo 立即提交，同一 tempo 每 150 块重提交以留在 activity_cutoff 内。
- **罚金与债务**：可归因 incident 罚金 24 小时内 ×2 翻倍、上限 ×8，重叠只扣一次，争议期间冻结扣减；债务按 coldkey 结转，连续性 rail 使验证者能发现债务被丢弃或免除。单 coldkey 付费份额上限为排放价值的 20%（防集中）。
- **占用 bonus**：已实现（`b_eff = min(cap, budget × Base / Eligible)`）但关闭，eligible time 为零，待资格试验通过。
- 与 Yuma 的衔接：验证者提交的 u16 向量即权重，排放按协议层共识分配；子网内部的「评分」被外包给确定性结算 + 验证者重导，而非各验证者独立测量。

## 04 行为分析

- **矿工**的理性策略从「做得更好」变成「供得更稳」：收入与经验证 unit-hours 成正比，关键变量是 TDX 单元的在线率、验证通过率与 incident 率；罚金翻倍机制使连续故障的边际成本陡增，激励冗余与快速修复。20% 单 coldkey 上限抑制单点垄断，但也意味着大提供方需拆分 coldkey 才能吃满——拆分本身不被禁止，集中度约束的实际强度取决于身份成本（未核验）。
- **验证者**的成本极低（无 GPU、无评估，只做重算与签名校验），且所有诚实验证者提交同一向量，权重共识天然一致；其博弈空间只剩「是否跟随」——不跟随即与共识背离。heartbeat 名册把「在线且跟随」变成公开可查的状态，形成声誉约束。
- **结算方**掌握定价目录、服务证据与签名权，是系统信任中心；其约束来自可复现性：任何人可下载 statement 用 `trajrl_validator.verify` 独立核对，作弊必须同时骗过整数重导与账本连续性。
- Season 2 时代的策略（调融合策略刷隐藏测试、成本帽 $0.30/场景内选模型组合）已不适用现行 v1；仍在跑旧竞赛逻辑的验证者会被 Watchtower 自动升级为跟随验证者。

## 05 机制检验

- **已观察到的问题 / 设计自认的边界**（均出自官方文档，非外部指控）：
  - 验证者**无法独立验证**三类输入：服务记录（哪些区间算经验证）、incidents、市场源数值。它们是平台签名证据，哈希在 statement 的 `inputs_digest` 里——即「算术可复现，证据不可复现」。这是 v1 明确写出的信任边界（`docs/validator.md`「What the validator cannot check」）。
  - 抵押为 0：v1 每单元抵押要求为 0，准入单元验证后即激活；链上抵押读写路径已接线但未启用，退出储备的强制执行仍是 launch gate。
  - 市场源可插拔（`static`、`http-json`），目标形态「七个以上交易所与云 list price、在 TDX 内抓取」未实现；价格 band 的可信度取决于源的独立性（未核验实际部署的源）。
  - 异常 tempo 不签 statement，验证者保持上一个向量、余额原样结转；每种异常的链上动作仍是 launch gate。
  - Eleven 的 Agent 分配槽位为空，shadow mode（与 baseline 并行发布）未做——当前是纯确定性基线，文档中的目标机制与 v1 实现有明确落差，官方以 `docs/v1-implementation.md` 对照表自陈。
- **潜在风险与应对**：结算方单点（master key 轮换流程已定义：先在仓库发布新 hotkey 再切换签名，未 pin 新值的验证者自动拒绝并保持旧向量，fail-closed）；provider 站点在 serving 前重验每份已存 statement，验不过回 503；平台证据伪造无法被验证者发现，只能靠 inputs_digest 事后审计与平台签名追责；容量刷量（虚假 unit-hours）依赖 TDX 验证与平台记录，未见公开的独立抽检机制（未核验）。
- 个体激励与长期目标的一致性：容量供应与「机密沙箱市场」目标一致；但 RSI 的 Judge/Prove 两层尚未进入激励，当前付费对象是基础设施而非改进本身，与 about 文档的终局叙事之间存在阶段差。

## 06 商业价值

- 潜在付费方：需要机密执行环境的 Agent 团队（评估不可被优化器窥视、工作负载数据不出 TDX）。about 文档引用了沙箱需求规模的第三方数字（项目方自报口径，未独立核验）。
- 可验证的商业化要素：provider 站点已上线并按 tempo 结算签名（master/owner hotkey 自 2026-11-29 公布，owner 与链上 `SubnetOwnerHotkey(11)` 可对照）；订单机制（admin 发布、pro rata 支付）已在 v1 文档中定义。实际订单量、付费客户与收入无公开可核验数据。
- 可持续性边界：排放付的是容量而非用量，若外部订单收入不能覆盖容量成本，供应将依赖排放补贴；价格目录与市场 band 的设计意图是让结算价锚定外部市场，但 v1 市场源未达目标形态。

## 扩展资料

- **官方文档**：hanlinai/trajrl `docs/about.md`（战略与目标设计）、`docs/incentive-mechanism.md`（目标机制）、`docs/v1-implementation.md`（v1 实现对照）、`docs/validator.md`（验证者运行与 rails）、`spec/statement-v1.md`（签名分配 statement 规格与 golden vectors）；trajectoryRL/trajectoryRL README 顶部迁移说明与 Season 2 记录（`docs/FUSION_POLICY.md`、`docs/INCENTIVE_MECHANISM.md`）。
- **核心评分与激励源码位置**：hanlinai/trajrl `trajrl_validator/mechanism.py`（pool-v1 重导）、`trajrl_validator/verify.py`（digest 与签名校验）、`trajrl_validator/rails.py`（rails 检查）、`trajrl_validator/validator.py`（决策阶梯与提交）、`spec/vectors/`（与 TypeScript 结算共享的 golden vectors）；结算本体在闭源的 `trajrl-provider`（未核验其代码）。
- **相关论文或技术报告**：无公开论文；机制规格即 `spec/statement-v1.md`。
