# SN18 Zeus 机制拆解

> **合规声明**：本文仅做子网博弈逻辑、激励机制与工程实现研究，不构成任何代币交易指导、投资推荐或收益测算。

| 字段 | 内容 |
| :--- | :--- |
| 子网名称与 NetUID | `SN18 Zeus` |
| 业务方向 | 预测决策（环境 / 天气预报） |
| 官方仓库 | https://github.com/Orpheus-AI/Zeus |
| 代码版本或 Commit | `f4d7826a6bab`（2026-11-23） |
| 研究与核验日期 | `2026-12-17` |
| 贡献者 | mia03ther（MIA_Ether） |

## 01 业务场景

Zeus 是 Ørpheus AI（荷兰团队）运营的去中心化天气预报子网，面向能源市场。验证者基于 Copernicus 气候数据服务（CDS）的 ERA5 再分析数据，周期性发布全球预报挑战：四个对电力/天然气交易最关键的地表变量——2 米温度、100 米 u/v 风分量、地表向下太阳辐射——在 0.25° 全球网格上做短时（0–48 小时）与长时（0–15 天，即 361 个小时步）两种时距的逐小时预报。

矿工交付的是整场网格预报（压缩后可达百 MB 量级，源码中响应体上限短挑战 140 MB、长挑战 780 MB）；验证者在 ERA5 真值可用后评分。产出经 Ørpheus AI 的产品层（ZEUS PRO / Zeus API）打包为能源交易可用的大气情报。

## 02 参与主体

- **矿工**：运行数据驱动预报模型（AI 天气模型或后处理系统）的团队。投入 GPU 推理与模型研发；每轮挑战先上链提交预报哈希、再揭示压缩预报。
- **验证者**：发布挑战、收集 commit-reveal、按 ERA5 评分、维护排名历史（本地 SQLite）并设权重；同时承担 ERA5 数据拉取与大体积预报的带宽/存储成本。
- **Subnet Owner（Ørpheus AI）**：定义挑战规格、变量与地理权重、运营产品层与公开验证数据集。
- **外部需求方**：能源交易台、风电/光伏运营商等需要温度/风/辐照预报的机构。

## 03 激励规则

以下参数均来自源码 `zeus/validator/constants.py` 与 `reward.py`（核验 commit 见表头）：

- **挑战结构**：短挑战 `(0, 48)` 与长挑战 `(0, 360)` 两个时间窗，权重占比短 0.2 / 长 0.8——激励明显偏向 15 天长时距预报。
- **变量权重**：温度 0.2、u 风 0.3、v 风 0.3、太阳辐射 0.2，风分量合计占六成，与风电场景的重要性一致。
- **评分**：以纬度加权 RMSE/MAE 类指标（`zeus/validator/metrics.py` 的 `custom_rmse` / `custom_mae`）对 ERA5 真值打分；地理权重自 2026-08-25 起由欧洲/德国框权重（欧洲 1.5、德国 2.5）切换为按变量区分的装机容量加权标量（`zeus/data/weights/` 下的 `.npy/.npz` 文件），即评分更看重风光装机密集区域的精度。
- **排名聚合**：2026-10-16 起权重由矿工的 **win rate**（在挑战中拿第一的频率，`WIN_RATE_AGGREGATION_CUTOFF_TS`）驱动，而非平均名次；`PERCENTAGE_GOING_TO_WINNER = 0.95`，激励高度向赢家集中。
- **惩罚**：预报缺失、形状不符、非有限值、太阳辐射为负（2026-09-02 起）触发 penalty；缺席超过阈值（`RANK_HISTORY_ALLOWED_ABSENCE = 4`）排名历史被清除，新矿工有 4 周宽限期。
- **防串谋**：`zeus/validator/collusion.py` 对预报过于相似的矿工施加 collusion penalty，阈值短挑战 0.0004、长挑战 0.00002。
- **Commit-Reveal**：矿工先把压缩预报的哈希经 Subtensor Commitments pallet 上链（哈希阶段窗口 `CHALLENGE_HASHING_MAX_MINUTE = 45` 分钟），再揭示原文供评分——防 relay mining（看到别人答案再抄），同时让客户可事后核验预报真实性。
- **动态 Burn**：每个 epoch 有可变比例排放分配给 burn UID（`BURN_UID = 84`，由 performance API 下发、本地有 fallback），目的是让抄权重的验证者因 burn 比例逐 epoch 变化而与诚实权重错位。
- **与 Yuma 的衔接**：验证者由 win rate 排名生成权重向量，经 Yuma 共识聚合分配排放。

挑战的精确发布时刻表以官方文档为准（第三方资料称每日四轮，本文未逐项核验）。

## 04 行为分析

- **长时距 + 风变量的高权重**引导矿工把模型容量投向 15 天风速预报——这正是能源交易最难也最值钱的部分；短时温度预报的边际收益相对低。
- **Win rate + 95% 赢家份额**是强锦标赛激励：稳定第二名的收益远低于偶尔夺冠，理性矿工会追求在特定变量/区域成为最优（专长化），而非全场平均最优；产品层按变量路由最优矿工模型（ZEUS PRO 的官方描述）与此激励相容。
- **地理容量加权**使矿工优化目标从「全球平均精度」转向「欧洲风光装机区精度」，与付费客户的实际敞口对齐，但也意味着其他地区的预报质量在激励上被系统性低估。
- **Commit-Reveal + collusion penalty** 抬高了抄袭与串谋的成本，矿工更可能投入真实模型差异化；代价是每轮大体积预报的传输与存储成本由矿工和验证者共同承担。

## 05 机制检验

- **已观察到的问题**：
  - 官方仓库最近推送为 2026-11-23，核验时约三周无新提交；机制参数（win rate、容量加权、动态 burn）在 2026 年下半年多次切换，说明机制仍在快速迭代，历史排名口径不完全可比。
  - 动态 burn 的比例由中心 performance API 下发，验证者本地仅有 fallback——与多数子网一样，关键参数存在中心下发面。
  - 项目方自报的精度优势（如相对 ECMWF IFS 的误差降幅）来自其 benchmark 报告，本文未独立复现，不作为结论引用。
- **潜在风险与应对**：
  - ERA5 是再分析数据、存在发布延迟，评分真值天然滞后；机制用历史挑战滚动排名吸收这一延迟。
  - 大体积预报（百 MB 级）对验证者带宽不友好，可能抬高验证者准入门槛、加剧验证者集中；源码以并发与响应体上限做工程约束。
  - 女巫矿工可用多 UID 试探排名聚合，collusion penalty 与缺席惩罚是现有防线，效果未独立核验。

## 06 商业价值

付费逻辑清晰：温度、轮毂高度风速与太阳辐射直接决定电力供需与价格，能源交易台愿意为更快（相对传统 NWP 数小时的计算周期）、更贴合装机地理的预报付费。Ørpheus AI 已有 ZEUS PRO / Zeus API 产品层，并公开 Hugging Face 历史预报数据集（7 天延迟）供客户用链上哈希做信任最小化核验——这是少数把「可验证」做成销售点的子网。公开渠道未见可核验的客户名单与收入数据，本文不作估计；可持续性取决于预报精度相对 ECMWF 等免费/商业基线的真实边际价值。

## 扩展资料

- **官方文档**：https://docs.zeussubnet.com/ ；官网 https://www.zeussubnet.com/ ；仓库内 `docs/Mining.md`、`docs/Validating.md`
- **核心评分与激励源码位置**：`zeus/validator/constants.py`（挑战窗、变量权重、win rate 切换、burn）、`zeus/validator/reward.py`（评分与惩罚）、`zeus/validator/metrics.py`、`zeus/validator/collusion.py`、`zeus/validator/hash_phase.py` / `prediction_phase.py`（commit-reveal 两阶段）、`zeus/validator/weight_setter.py`、`notebooks/ScoringChallengesCalculatingWeights.ipynb`
- **相关资料**：Zeus 白皮书（2025-02，项目方发布）；Hugging Face 公开预报数据集 `orpheus-zeus/Zeus-API-forecasts`；ERA5 数据源 Copernicus Climate Data Store
