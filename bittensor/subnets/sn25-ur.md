# SN25 UR 机制拆解

> **合规声明**：本文仅做子网博弈逻辑、激励机制与工程实现研究，不构成任何代币交易指导、投资推荐或收益测算。
>
> **身份演变（核验 2026-12-17）**：SN25 历史上是 Macrocosmos 的 Mainframe（蛋白质折叠/分子动力学，`macrocosm-os/mainframe`，仓库最后推送 2025-09-29）；现行链上身份为 **UR**（"The Privacy Protocol"，官网 ur.xyz，官方仓库 `urfoundation/sn`，2026-12-17 当日仍在提交）。本文按现行 UR 机制拆解，Mainframe 时期机制不在本文范围。

| 字段 | 内容 |
| :--- | :--- |
| 子网名称与 NetUID | `SN25 UR`（去中心化隐私/VPN 网络） |
| 业务方向 | 算力与推理（DePIN 网络基础设施） |
| 官方仓库 | https://github.com/urfoundation/sn |
| 代码版本或 Commit | `aa44b5ec0c52`（2026-12-16） |
| 研究与核验日期 | `2026-12-17` |
| 贡献者 | mia03ther（MIA_Ether） |

## 01 业务场景

UR 做的是去中心化隐私/VPN 网络：用户流量经独立 provider 的入口/出口节点转发，网络运营商（Network Operator, NO）运行隐私服务器并售卖流量。子网要解决的机制问题是：**如何证明 provider 真的在转发流量、且质量如何**——而不是只报一个在线状态。答案是验证者运行路由验证协议：沿服务器分配的、不可预测的 provider 链逐跳行走，用 Ed25519 签名在实时流量中证明每一跳的出口可达，并测出「最弱环节」是谁。测量结果经 Yuma 共识变成排放。

输入是真实流量需求与 provider 的带宽/IP 资源；产出是可售卖的隐私转发服务。子网 alpha 品牌化为 $UR，所有资金流以 alpha 计价。

## 02 参与主体

- **Network Operator（NO）**：运行 API/connect 服务器、售卖流量、维护出口 IP 反向索引与签名证明存储；按上一 epoch 的真实用量向不可变储备池存入 alpha（deposit）。启动期只有一个运营商（UR 本身）。
- **Provider（矿工，分两层）**：独立节点携带入口/出口流量。Head 层是顶层 fleet（按可路由出口前缀的广度排名），Pool 层是 NO 池内的长尾 provider（突破 256 UID 上限的池化设计）。启动期 provider 只拿矿工排放的 momentum 份额（10%），其余进 reserve 多签——README 明示这是启动期安排，稳态设计见下。
- **Validator**：质押自有 alpha，运行 `VALIDATOR.md` 路由验证协议，在服务器分配的非种子跳上测每个 provider 的存活（Wilson 分数区间）与延迟分位数（median/p95/p99），EMA 平滑后每 tempo（360 块，约 72 分钟）以 commit-reveal 提交一个权重向量。收益为原生 Yuma dividends（∝ 质押 × vtrust），v1 不另设验证者奖励。
- **Subnet Owner**：owner-validator 热键同时是储备池的质押目标，deposit 的 dividends 在池内复利并增加其共识权重——这是刻意设计，见 05。

## 03 激励规则

三条耦合的资金通道，全部以 alpha 计价：

- **Deposit（需求信号）**：NO 按上一 epoch 签名用量声明、依公开签名价目表（ur.xyz/price.yml，无链上预言机）存入等值 alpha 到不可变 `STReserveSink`——合约无出款路径，deposit 永不分发。累计锁定量（conviction）决定 NO 的费率档位：零 conviction 付基准价，锁得越多费率越低。审计在每次 steering 时执行：本 epoch deposit 未足额（或超付），该 NO 的 pool 权重为 0。零费率启动模式（`zero_rate_action: equal_demand`）下不要求 deposit、各池需求视为相等、纯按质量分配——这是启动模式。
- **Emission（Yuma）**：标准 18% owner / 41% miner / 41% validator。矿工份额由治理参数 θ（起始 0.3）在两层间分：Head（θ）按 split-adjusted 的不同可路由出口前缀哈希数加权；Pool tail（1−θ）每池权重 = `implied_usage × clamp(Q_n, 0.75, 1.0)`，质量钳制使活池之间质量差最多 1.33×，Q_n=0 的池归零。θ 需质押多数验证者跑同一值才生效，是治理值而非单验证者裁量。第 8 epoch 起改为固定份额（pool 4/10、capture-the-flag 池 1/10、head 5/10，签名修正案固定）。
- **Settlement**：pool 内按经验证用量比例结算（v2 起纯用量比例、累计结算，取消单 provider 可靠性因子；激活门槛为每池 ≥1,000,000 provider 的容量目标——该数字为白皮书目标，未核验当前实际规模）。

## 04 行为分析

- **Deposit 即需求证明**：把「有没有真实用户」变成「运营商愿不愿意按用量锁 alpha 且永不取回」，是本设计最锋利的一刀——刷量要真金白银锁仓。但 README 明示买入来源不强制核查（链下行为），信号强度取决于费率档位与锁仓的机会成本，零费率启动期该信号是关闭的。
- **质量钳制 [0.75, 1.0]** 压缩了质量竞争的回报差，pool 层竞争主要由 implied_usage（需求）驱动；provider 个体的优化目标是存活率与延迟进入 EMA 的边际改善，而非碾压式质量。
- **Head 层按出口前缀广度计分**（共享 IP 在申领者间拆分）直接奖励 IP 多样性而非流量，抑制单机房多开；provider 的理性投入是分散的住宅/多地域出口。
- **验证者无额外奖励、权重公式基本写死**，验证者行为被压缩为「诚实测量 + 跑同一 θ」；其收益来自质押 dividends，独立验证者覆盖率是白皮书明示的开放问题（v1 砍掉了 fee-funded 验证者努力赏金）。
- 启动期 provider 只分 10% momentum、90% 进 reserve，意味着早期 provider 实际补贴网络建设；reserve 的去向与治理是长期信任问题。

## 05 机制检验

- **一致性**：测量对象（真实转发）与付费对象（流量）同源，路由验证用签名链证明实时 transit，比自报指标难伪造；deposit 把需求侧也拉进激励闭环，是少数双边都上链计价的设计。
- **已观察到的问题**：① 启动期单运营商 + 单 owner 验证者的中心化（bittensor.ai 摘要与 README 均明示），去中心化是路线图而非现状；② deposit 沉淀在 owner-validator 热键上复利，owner 共识权重随需求增长而膨胀——设计上如此，但与「验证者独立性」存在张力；③ 零费率模式下 deposit 信号关闭，pool 分配近似均分，需求耦合未被真实检验。以上均出自项目方自有文档的明示，非外部指控。
- **潜在风险与应对**：provider 女巫/IP 复用——前缀哈希 split-adjusted 计分；验证者合谋改权重——commit-reveal + Yuma 中位数裁剪/vtrust；运营商虚报用量——签名用量声明 + deposit 足额审计（虚报要多锁 alpha，自带成本）。白皮书明示延期项：proof-of-routing 的目的地多样性、验证者女巫抵抗。未核验项：当前 provider/NO 实际数量、deposit 实际发生额、θ 当前生效值、v2 结算是否已激活（仓库文档量极大，本文以 README + 白皮书摘要为准，未逐行审计合约）。

## 06 商业价值

产出是可直接售卖的 VPN/隐私转发服务，付费方是终端用户与需要出口 IP 的应用；NO 售卖流量、按用量锁 alpha 的回路若跑通，是「收入→买入→锁仓」的需求耦合范式。公开可验证信号：官网 ur.xyz 与运营商列表、主网启动记录（`mainnet/MAINNET.md`）、仓库当日仍在高频提交（2026-12-17）。用户数、收入、流量规模无公开可核验数据，本文不作估计。可持续性边界：单运营商阶段的服务质量与合规（VPN 业务在各法域的监管）是机制外的主要变量；provider 侧 10% momentum 的启动期分配能否留住供给，取决于排放价值与带宽成本的比值。

## 扩展资料

- **官方文档**：https://ur.xyz ；仓库 `WHITEPAPER.md`（完整规格）、`VALIDATOR.md`（路由验证协议）、`COMPARISON.md`（与 Bittensor 同类子网的设计对照）、`mainnet/MAINNET.md`（主网启动记录）
- **核心评分与激励源码位置**：`VALIDATOR.md` §11.1（Wilson 存活区间与延迟分位数 EMA）、`WHITEPAPER.md` §7.1/§8.5/§15.2（deposit 费率、固定份额、储备热键）、`seed/INCENTIVES.md`；EVM 合约套件与矿工/验证者软件在仓库根目录（`STCoordinator` / `STReserveSink`）
- **相关资料**：历史身份 Mainframe 仓库 https://github.com/macrocosm-os/mainframe （SN25 旧机制，仅作演变记录）
