# SN51 lium 机制拆解

> **合规声明**：本文仅做子网博弈逻辑、激励机制与工程实现研究，不构成任何代币交易指导、投资推荐或收益测算。

| 字段 | 内容 |
| :--- | :--- |
| 子网名称与 NetUID | `SN51 lium`（前身 Celium） |
| 业务方向 | 算力与推理 |
| 官方仓库 | https://github.com/Datura-ai/lium-io |
| 代码版本或 Commit | `89bb9ab15def`（2026-12-16） |
| 研究与核验日期 | `2026-12-17` |
| 贡献者 | mia03ther (MIA_Ether) |

## 01 业务场景

SN51 现行身份是 Datura AI 运营的 **lium**，去中心化 GPU 租赁市场：全球 GPU 提供方上架 NVIDIA 机器，租户（个人、团队与 AI Agent）按小时在 lium.io、CLI、Python SDK 或 API 租用，SSH 进入 pod 使用。该子网 2024 年 10 月以 Celium 之名上线，后更名为 lium，NetUID 不变。

与「推理服务型」子网不同，lium 卖的是裸 GPU 算力本身：验证者每 15 分钟检查每个节点（硬件、GPU、网络、端口、Sysbox 隔离容器运行时），只有通过检查的节点才被上架。核心问题：如何让分布在全球、不可信的 GPU 机器变得可验证、可调度、可计价。

## 02 参与主体

- **Miner / Provider（GPU 提供方）**：在 SN51 注册 hotkey（coldkey 不上服务器），运行节点 agent（executor）与协调器（miner，可用官方 Central Provider Server 或自托管）；自定每 GPU 小时价格。硬件门槛：受支持的 NVIDIA GPU、Ubuntu 24.04/26.04、Sysbox（内核 ≥5.19）、公网 IP、下载 ≥100 Mbps、至少 8GB RAM 与 140GB 空闲磁盘；闲置奖励还要求磁盘 ≥1.5× 总显存。另需在 Provider Portal 绑定 Discord 账户，否则无激励（官方 README 明示）。
- **Validator**：周期性探测全部节点、运行 VerifyX 硬件验证、计算激励并上链设权重。公开信息显示验证者高度集中（第三方报道称主要由运营团队运行，未独立核验其质押分布）。
- **Subnet Owner（Datura AI）**：运营 lium.io 平台、中央协调服务与共享配置（shared config），同时维护 SN22 Desearch。
- **租户（外部需求方）**：为训练、推理与数据负载付费租 GPU 的用户与 Agent，是真实收入来源。

## 03 激励规则

提供方双收入（官方 README「How incentives work」）：

1. **租金分成**：租户按提供方自定价付费，平台每日把提供方份额打到其 coldkey。
2. **子网排放**：验证者每周期给每个节点评分并上链设权重，排放分三池：
   - **Rented pool**：当前被租用的节点，按 GPU 型号与数量评分。
   - **Unrented pool（闲置池）**：合格型号的闲置节点，按该 GPU 被租用时的收益锚定价付费。条件包括通过验证、定价不高于市场软上限、磁盘 ≥1.5× 显存、容器可设 GPU 功率上限、GPU 数量有定价档位；8×H200/B200/B300 节点还须提供 GPU 切分、GPU profiling 或可信执行环境（attested confidential VM）之一。
   - **Burn**：其余部分销毁。闲置池与 burn 池的上限由平台共享配置（`total_burn_emission`，lium.io/api/v1/shared-config）在每周期开始时读取。

评分实现位于 `neurons/validators/src/incentive/`：`scoring.py` 的 `calculate_incentive` 做完整评分运行（与验证者主循环解耦、可重放），`rental_price.py` 是池逻辑，`config.py` 维护每型号闲置锚定价表 `RENTAL_PRICES_PER_HOUR` 与每型号上限（高端卡 B300/B200/H200 上限更低，因稀缺；中端卡上限更高，容纳更大部署）。价格表迭代频繁且带运营决策注释，例如 2026-12-02 把 RTX 5090 闲置价压到 0.40（理由：闲置收入一度接近租金中位数，与出租竞争）、2026-12-07 把 H200 闲置价定为 2.00（需求下降、闲置供给增长）。验证失败或运行提供方自有默认任务的节点当周期记 0，全部记 0 原因枚举在 `incentive/miner_incentive_log.py`。

硬件真实性验证靠 VerifyX（`neurons/validators/src/services/verifyx_validation_service.py` 及随仓分发的 `libverifyx.so` 二进制库），配合 Sysbox 隔离与端口/网络探测。

## 04 行为分析

- 闲置池的存在使提供方在无租户时也有收入，理性策略是先上架抢闲置份额，再靠定价竞争租户；但闲置价被刻意压在租金之下（5090 案例），防止「躺赚闲置」挤出真实出租。
- 每型号上限（cap）使同型号供给过剩时单机收益被稀释，引导提供方转向稀缺高端卡或差异化配置（切分、TEE）。
- 定价软上限把「高价挂单只吃闲置池」堵死：价格超限直接失去闲置资格。
- 磁盘、功率上限、端口可达性等硬条件把低质节点挡在激励外，提供方的投入重心从「堆卡」转向「达标率与在线率」。

## 05 机制检验

- **利益一致性**：租金分成 + 排放双轨，真实需求（租户付费）与补贴（闲置池）分开记账；闲置补贴有上限与 burn 兜底，避免为无人使用的供给无限付费。
- **已观察到的问题**：价格表与池上限由运营方频繁手动调整（代码注释中多条带日期与决策人名的调价记录），机制参数的治理是中心化的；验证者集中度高，权重实际由少数验证者决定（第三方报道，未独立核验）。
- **潜在风险与应对**：
  - 硬件造假/一卡多报：VerifyX 密码学挑战 + 15 分钟周期探测 + Sysbox 隔离；但 VerifyX 核心以闭源二进制库（`.so`）分发，外部无法审计其验证强度。
  - 女巫/自租刷分：运行自有默认任务记 0、定价软上限、每型号 cap 稀释，抬高自租刷排放的成本；自租的完整检测逻辑未公开，标注未核验。
  - 权重复制与验证者串谋：验证者集中的结构下，协议层 Yuma 共识的制衡作用有限，这是该子网最主要的结构性风险。
  - 供给质量：租户 pod 与提供方机器同机，Sysbox 隔离与隐私规则（官方文档称 2026-08 起严格执行，未独立核验）是信任基础。

## 06 商业价值

lium 是 Bittensor 中少数有真实付费产品形态的子网：GPU 按小时租赁、Web/CLI/SDK/API 多入口、面向 AI Agent 的无头调用路径。潜在付费方即算力租户，商业模式（租金抽成）清晰。公开可验证的是产品在线、代码高频迭代（核验日仍在推送）、支持型号覆盖到 B300/GB300 级别；营收、租户数与利用率的官方数字未经独立审计，本文不引用第三方估算。可持续性边界：闲置补贴依赖排放价值，长期需租金收入占比持续上升来对冲。

## 扩展资料

- **官方文档**：https://docs.lium.io （providers / validators / renters / developers）；平台 https://lium.io ；Provider Portal https://provider.lium.io
- **核心评分与激励源码位置**：`neurons/validators/src/incentive/scoring.py`（`calculate_incentive`）、`neurons/validators/src/incentive/rental_price.py`（三池逻辑）、`neurons/validators/src/incentive/config.py`（`RENTAL_PRICES_PER_HOUR` 锚定价与型号上限）、`neurons/validators/src/services/verifyx_validation_service.py`（硬件验证）
- **相关论文或技术报告**：暂无公开论文
