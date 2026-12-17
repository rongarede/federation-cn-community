# SN75 Hippius 机制拆解

> **合规声明**：本文仅做子网博弈逻辑、激励机制与工程实现研究，不构成任何代币交易指导、投资推荐或收益测算。

| 字段 | 内容 |
| :--- | :--- |
| 子网名称与 NetUID | `SN75 Hippius` |
| 业务方向 | 算力与推理 / 去中心化存储与云基础设施 |
| 官方仓库 | https://github.com/thenervelab/thebrain |
| 代码版本或 Commit | `fcfbc93c0bf33e918a157ada52788ada3e2de06d`（2026-12-15） |
| 研究与核验日期 | `2026-12-17` |
| 贡献者 | mia03ther (MIA_Ether) |

## 01 业务场景

Hippius 是运行在 Bittensor SN75 之上、同时自带一条 Substrate 链的去中心化云基础设施：对外提供对象存储（Arion 存储网络）、虚拟机/容器等计算与区块链管理服务，目标是把中心化云厂商的存储与算力供给拆给独立节点运营者。矿工不在线回答推理请求，而是长期托管用户文件的分片（shard）、对外提供读取带宽，并接受持续的存活与完整性审计。

与多数子网「验证者出题、矿工答题」的形态不同，Hippius 的评分主战场不在 Bittensor 链上：节点质量指标先上报到 Hippius 自有链，由链上 pallet 计算家族权重与排名，再由验证者的 offchain worker（或外部 Python 提交器 `vali-weights-submitter/`）把结果作为 `set_weights` 提交到 Bittensor SN75。Bittensor 验证者在这里更像「中继者」而非独立裁判——这一点是理解其信任结构的关键。

任务的输入是用户文件与读取请求；约束是副本必须分散在相互独立的运营者（family）之间、节点需长期在线且能证明自己仍持有分片；产出是可用的存储容量与带宽，以及链上可审计的质量记录。

## 02 参与主体

- **Storage Miner（存储矿工）**：运行存储节点，托管加密分片、服务读取流量。节点以 child 账户形式注册在某个 family（主账户）之下，一个运营者可挂多个 child 节点；奖励最终发给 family 账户而非 child。
- **Compute / GPU Miner（计算矿工）**：提供虚拟化算力。仓库中存在对应的权重计算函数与 ranking 实例，但 ranking 的 compute/GPU/S3 实例在文档中标注为 Disabled（注释状态），活跃的是 storage 与 validator 两类——计算侧的激励是否已在主网实际发放，本文未独立核验。
- **Validator（验证者）**：在 Hippius 链上观察节点、通过 `submit_node_quality()` 上报带宽、存储量、在线率、strike 与完整性失败次数（矿工不能自报）；同时承担把权重中继到 Bittensor 的提交工作。另有 Warden 角色做存储证明审计，签名 attestations 上链校验。
- **Subnet Owner / UID 238**：权重预算的绝大部分（见 03）归 UID 238 的验证者账户，这是该子网最醒目的分配特征。
- **外部需求方**：需要对象存储、CDN、模型/镜像托管或机密计算的开发者与应用。项目文档称客户可用法币或加密资产付费、无需持有代币即可开通——付费规模与真实收入本文无可核验数据。

## 03 激励规则

评分分五层，全部在 Hippius 链上以 pallet 实现（`readme_weights.md` 给出总览，但其参数已与现行代码不一致，下文以代码为准并标注差异）。

**第一层：节点质量分**（`pallets/arion-pallet/src/lib.rs` 的 `compute_node_weight_from_quality()`）。验证者上报 `NodeQuality`（分片字节数、窗口内带宽字节数、在线率 permille、strikes、integrity_fails）。现行代码用**线性字节缩放** `linear_byte_score()`：低于下限 `FamilyScoreFloorBytes`（100 GiB）记 0 分（防尘埃账户），在下限与上限 `FamilyScoreCeilBytes`（200 TiB）之间与字节数严格成正比，封顶 `MaxNodeWeight`/`NodeScoreScale`（50,000）。带宽与存储按 runtime 常量混合：`NodeBandwidthWeightPermille = 200`、`NodeStorageWeightPermille = 800`，即**带宽 20% / 存储 80%**——注意 `readme_weights.md` 与项目对外文档仍写 70/30 且描述为 log2 凹曲线，那是旧版口径，与当前 `runtime/mainnet/src/lib.rs` 不符，引用时须以代码为准。混合分再乘在线率，并直接扣除罚分：每个 strike 扣 50（`StrikePenalty`）、每次完整性失败扣 100（`IntegrityFailPenalty`）。

**第二层：家族聚合**（`compute_family_weight_from_nodes()`）。只统计状态为 Active、且质量上报在 `StaleChildBuckets`（4 个 bucket）内刷新过的 child；把全家存储与带宽字节先求和再做同一次线性缩放，在线率按存储字节加权，罚分按 child 数**取平均**而非求和。代码注释明确写了设计意图：聚合后线性计分使总分对「把数据拆到多个 child、甚至拆到多个 family 账户」保持不变——旧版 log2 逐节点计分满足 log2(a)+log2(b) > log2(a+b)，运营者可通过碎片化放大权重，现行聚合关闭了这个口子。家族分封顶 `MaxFamilyScore`（60,000），再经 EMA 平滑（`FamilyWeightEmaAlphaPermille = 300`，即 30% 新值 + 70% 旧值）与单 bucket 变化钳制（`MaxFamilyWeightDeltaPerBucket = 2,000`；旧文档写的 100 已过时）。新家族在前 24 个 bucket（`NewcomerGraceBuckets`）有保底权重 10（`NewcomerFloorWeight`），前提是原始分大于 0。

**第三层：池子切分**（`pallets/execution-unit/src/weight_calculation.rs` 的 `pool_context()`）。总权重预算 65,535 固定切分：**1% 分给存储矿工（按家族权重比例），99% 归 UID 238**。代码注释直写 `let miners_pool = max_score * 0.01; // 1% to miners`。旧文档摘要曾称矿工池随全网存储量浮动，与现行固定 1% 的代码矛盾。

**第四层：权重编排**（`pallets/bittensor/src/lib.rs`）。按矿工类型分别计算，含离线检测：存储矿工心跳超过 3,000 个 Hippius 区块（6 秒出块，约 5 小时）权重归零，其他类型为 300 区块（约 30 分钟）；非存储类型注册未满 1,000 区块时权重打两折，存储矿工此宽限期已禁用。

**第五层：排名与发放**（`pallets/ranking/src/lib.rs`）。按权重排序生成链上 `RankedList`，每 era（3,600 区块，约 6 小时）按权重比例分配 pallet 余额并质押到节点主账户。文件放置侧另有独立激励（`incentives.md`）：每文件默认 5 副本、同一 family 至多持有一份、候选节点 ping 可靠性须 ≥0.8、新 family 有约 7 天衰减的年龄惩罚、动态 headroom 防止单节点过载——放置规则决定谁能积累存储字节，间接决定权重。

权重最终经 offchain worker 签名提交到 Bittensor SN75，或由 `vali-weights-submitter/weight_submitter.py` 读取 Hippius 链 `RankedList`、按 SS58 地址与 SN75 metagraph 匹配后归一化提交。协议层 Yuma 共识看到的只是一组高度集中的权重向量（99% 指向 UID 238），子网内部的真实分配发生在 Hippius 链的 ranking/era 发放环节。

## 04 行为分析

- **线性计分改变了扩容策略**：旧 log2 口径下小节点边际收益最高、拆分有利；现行线性聚合下分数与真实字节严格成正比，拆分无收益，运营者的最优策略回归到「以最低单位成本堆真实容量 + 保持在线」，规模经济不再被机制惩罚，但 100 GiB 下限把尘埃节点清出局。
- **存储权重 80%** 使「存得多」远重于「跑得快」，理性矿工优先扩盘而非带宽；带宽只占两成，刷带宽的性价比被刻意压低。
- **罚分取平均**使多 child 运营者不会因节点数多而被重复惩罚，但单个坏节点的 integrity fail 仍会摊薄全家分数，激励运营者做内部质量隔离、及时下线坏盘。
- **EMA + 变化钳制**使权重爬坡以 bucket 为单位渐进，新玩家即使瞬间堆满容量也要多轮才能兑现，抑制了「闪电入场、领完就跑」；代价是真实扩容的反馈被人为延迟。
- **99% 归 UID 238** 意味着 Bittensor 层面的矿工排放绝大部分先进入运营方控制的账户，再由 Hippius 链内部分配。外部矿工的实际所得取决于链内 era 发放规则与执行，而非 Bittensor 权重本身——参与者评估激励时必须看第二层账本。

## 05 机制检验

- **已观察到的问题（有代码/文档证据）**：
  - 文档与代码多处脱节：`readme_weights.md` 的 70/30、log2 凹曲线、Top-10 名次衰减、钳制 100、浮动矿工池等描述均已被现行代码（20/80、线性聚合、无名次衰减、钳制 2,000、固定 1%）取代。新矿工若按文档做容量规划会被误导，这是实打实的机制透明度问题。
  - 权重高度集中于 UID 238，Bittensor 验证者的独立评分角色被中继化：Yuma 共识的抗串谋前提在该子网基本不成立，分配公正性完全押在 Hippius 链与运营方执行上。
  - compute/GPU/S3 的 ranking 实例在文档中为 Disabled，宣传中的「存储+计算」双轮与当前实际发放范围之间存在落差（主网实际状态未独立核验）。
- **潜在风险与应对**：
  - **女巫/碎片化**：线性聚合 + 同文件单 family 一副本 + 新 family 年龄惩罚，针对拆分刷分已有成体系防御；但 family 之间是否同一运营者无法链上识别，副本独立性仍依赖放置算法的启发式。
  - **虚报容量**：质量指标由验证者上报而非矿工自报，Warden 存储证明与 integrity 罚分构成审计层；但验证者集合本身的去中心化程度（谁能成为上报者）决定了这层防御的真实强度，本文未核验其准入规则。
  - **权重复制**：Bittensor 侧权重由单一来源计算后中继，复制问题被「中心化计算」掩盖而非解决；若提交者作恶或停机，SN75 权重将冻结或被操纵，外部验证者无独立复算路径（除非自行读取 Hippius 链状态复算）。
  - **离线套利**：新鲜度过滤（4 bucket）+ 离线归零 + 放置侧 ping 可靠性门槛，针对「领权重后下线」已有防御；存储矿工 5 小时离线宽限是可用性与防套利之间的取舍。

## 06 商业价值

产出是真实可售的云服务：对象存储、CDN、AI 模型/容器镜像托管、机密计算 VM 等，潜在付费方是希望摆脱单一云厂商、或需要可验证存储的开发者与 AI 应用。相比纯激励型子网，Hippius 有明确的外部收入叙事（客户付费 → 矿工/验证者分成，项目文档给出过分成比例口径），且存储是需求刚性、供给可由长尾硬件承接的市场。

可持续性边界同样清晰：其一，存储单价被中心化云厂商压得很低，去中心化供给的成本结构（副本冗余、审计开销、代币激励补贴）必须靠排放补贴或差异化（抗审查、机密计算）补齐；其二，99% 权重归运营方账户的分配结构要求外部矿工信任链内账本，信任成本会直接反映在供给意愿上；其三，客户付费规模、留存与真实存储量均无公开可核验数据，商业化成色目前只能标注为项目自述。

## 扩展资料

- **官方文档**：https://docs.hippius.com （项目文档站；权重口径与现行代码有出入，见正文标注）
- **核心评分与激励源码位置**：
  - 节点/家族评分：`pallets/arion-pallet/src/lib.rs`（`compute_node_weight_from_quality()`、`compute_family_weight_from_nodes()`、`submit_node_quality()`、`active_family_weights()`）
  - 池子切分：`pallets/execution-unit/src/weight_calculation.rs`（`pool_context()`，1%/99% 固定切分）
  - 权重编排与离线检测：`pallets/bittensor/src/lib.rs`（`calculate_weights_for_nodes()` 及各类型函数）
  - 排名与 era 发放：`pallets/ranking/src/lib.rs`（`do_update_rankings()`）
  - 主网参数：`runtime/mainnet/src/lib.rs`（带宽/存储 200/800、罚分、EMA、钳制等常量）
  - 文件放置激励：仓库根目录 `incentives.md`；权重总览（旧口径）：`readme_weights.md`
  - Bittensor 提交路径：`vali-weights-submitter/weight_submitter.py`
- **相关论文或技术报告**：未检索到同行评审论文；机制说明以官方仓库文档与源码为准。
