# SN19 Nineteen → Blockmachine 机制拆解

> **合规声明**：本文仅做子网博弈逻辑、激励机制与工程实现研究，不构成任何代币交易指导、投资推荐或收益测算。
>
> **身份演变说明（重要）**：SN19 最初是 Rayon Labs 的 Nineteen.ai（去中心化 AI 推理，图像/文本模型），其公开仓库（`namoray/nineteen`、`rayonlabs/vision-workers`）在 2026-12-17 核验时均已不可见（404）。现行 SN19 是 Taostats 团队的 **Blockmachine**，2026 年初上线，做去中心化 RPC 与归档节点市场。本文以现行 Blockmachine 机制为主拆解，Nineteen 阶段只作背景交代，避免拿过时机制充数。

| 字段 | 内容 |
| :--- | :--- |
| 子网名称与 NetUID | `SN19 Blockmachine`（前身 Nineteen.ai） |
| 业务方向 | 算力与推理 → 现为数据生产 / 基础设施（RPC 与归档节点） |
| 官方仓库 | https://github.com/taostat/blockmachine （索引仓）；矿工 https://github.com/taostat/blockmachine-miner ；验证者 https://github.com/taostat/blockmachine-validator |
| 代码版本或 Commit | 索引仓 `031c1da720ef`（2026-07-27）；miner `55006a917be6`（2026-12-13）；validator `2c7bcc20b230`（2026-12-08） |
| 研究与核验日期 | `2026-12-17` |
| 贡献者 | mia03ther（MIA_Ether） |

## 01 业务场景

Blockmachine 把区块链 RPC（远程过程调用）做成竞争市场：客户（dApp、钱包、数据服务）通过统一网关发 JSON-RPC 请求，网关把流量路由给独立矿工运营的全节点/归档节点，矿工按自己报的每计算单元（CU）美元价格获得排放。当前支持 Bittensor、Ethereum、BNB Smart Chain 等多条链（索引仓 README 列出 eth/tao/bnb 公开端点，验证者配置含 Base、Polygon、Optimism、Arbitrum、Avalanche、Scroll、Mantle 等参考端点覆盖）。

它要替代的是中心化 RPC 服务商（单点、按调用加价）：用子网排放补贴节点供给，用事后审计保证回答正确。输入是客户的真实 RPC 流量，约束是节点资格（链正确、归档名实相符、紧跟链头、标准响应与订阅、客户端身份一致、持续服务、一节点一 UID，见 miner 仓库的 Node Eligibility Requirements U1–U9），产出是可验证的 RPC 回答与按 CU 计量的服务记录。

背景：前身 Nineteen 做的是高频 AI 推理（图像生成/文本模型，验证者用种子确定性与图像相似度阈值验真、按速度与正确性打分）。两者业务完全不同，NetUID 相同纯属子网易主/重注册后的身份更替，引用旧资料时务必注意时点。

## 02 参与主体

- **Miner（节点运营者）**：自备全节点或归档节点（归档须能服务创世至今的区块/状态/日志/交易，随机历史高度抽查），在自有端点前做 TLS 与网关鉴权，自己报 archive / non-archive 两档 CU 美元价。投入是服务器、带宽与归档存储，成本随链与历史深度陡增。
- **Validator（验证者）**：不接触客户流量。从公开存储读网关日志，把日志中的请求对自有参考节点重放核对正确性，读网关的 CU 计量清单与价格快照算权重，每 epoch（7,200 区块，约 24 小时）提交一次权重（validator README；注意 miner README 旧版写的约 72 分钟与现行 7,200 区块不一致，以 validator 仓库与链上参数为准）。
- **Gateway / Registry（网关与注册表）**：协议方运营的流量入口与配置分发（epoch 长度、评分参数、参考节点、日志位置、CU 表均由 registry 下发，验证者启动时拉取）。这是机制里最中心化的一环：路由与计量由网关决定，验证者只做事后审计。
- **Subnet Owner（Taostats 团队）**：同时是 Bittensor 生态最大的数据服务方之一，自身也是 RPC 大客户，存在「既当裁判又当客户」的结构，见 05 节。
- **外部需求方**：需要 RPC 的 dApp 与基础设施商；2026-07 社区治理投票通过由 SN19 接管 Bittensor 免费公共 RPC（免账号、IP 限流、仅 lite 节点、矿工资格与链上 conviction lock 挂钩），把生态公共品流量也导进这个市场。

## 03 激励规则

- **评分 = 工作量 × 自报价**：核心公式在 validator 仓库 `common/scoring/weights.py` 的 `compute_epoch_weights`：`consumed_usd = cu_non_archive × price_non_archive + cu_archive × price_archive`，即每个矿工本 epoch 服务的 CU 乘以自己的报价。质量不进公式——质量在更早的路由环节起作用（网关按实时 routing score 与突发测试决定给谁流量），正确性在事后审计环节一票否决。
- **矿工池与不燃烧**：矿工池为 epoch 排放的 41%（`MINER_EMISSION_PCT = 0.41`；协议层另有 validator 41% / owner 18% 的常规分配）。scale = 矿工池美元值 / 全网 consumed 美元值，**双向不钳制**：池子每 epoch 全额分完，burn 恒为 0，Alpha 价格在权重中约掉，权重等价于 `consumed_i / consumed_total`。唯一例外是 fail-closed 上限 `SCALE_SANITY_MAX = 10`：scale 超过 10 判定为计量崩塌，回退到按面值支付、余量燃烧并告警。
- **正确性审计**：验证者重放网关日志请求与参考节点比对（默认抽样率与上限见 validator 配置，公开分析称默认 100% 抽样至每矿工 100,000 条——此数字来自第三方拆解，本文未逐行核验默认值）；确定性查询出现一次不一致即永久封禁该 coldkey（`verification/` 目录：`logged.py`、`reference.py`、`blacklist.py`）。黑名单矿工 consumed 记 0。
- **资格持续复检**：归档名实、客户端版本（`web3_clientVersion` 白名单）、链头滞后（90 秒链进度内）、订阅可用性等持续检查，间歇性可用按不可用处理；同一节点挂多个 UID 按女巫处理，涉事 coldkey 全部封禁。
- **与 Yuma 的衔接**：验证者每 epoch 提交一次权重向量，Yuma 共识按质押聚合；因为评分输入（网关清单+价格快照）对所有验证者相同，正常情况下各验证者权重应高度一致，分歧主要来自审计封禁判断与参考节点差异。

## 04 行为分析

- **报价博弈**：收入 ∝ CU × 自报价，但流量由网关路由分决定。报高价提高单位收入却可能降低路由份额，报低价抢流量但摊薄单价；均衡取决于网关路由函数对价格的敏感度——而路由函数不在公开仓库内（网关为协议方运营），这是矿工无法完全建模的黑箱变量。
- **池子全额分配的副作用**：burn 恒为 0 意味着无论真实消费多少，矿工池都全分完；当真实客户流量很低时，少量 CU 也能分走整池，排放与真实需求脱钩。scale 上限 10 是对此的熔断，但阈值内「低流量高补贴」是设计使然，意在冷启动期补贴供给。
- **归档节点的稀缺定价**：归档存储成本远高于全节点，archive CU 单独报价使稀缺供给能收溢价；随机历史抽查封死「假归档」。
- **一票否决封禁的威慑**：一次错误回答永久封 coldkey，矿工理性选择是宁可不接不确定查询、保持节点保守配置；代价是误封（参考节点自身故障、非确定性查询边界）没有申诉通道的公开说明。
- **验证者行为**：评分输入同源使验证者没有差异化空间，竞争点在审计覆盖率与参考节点质量；commit-reveal 在该子网关闭（validator 仓库有 `tests/test_commit_reveal_off.py`），权重可被观察跟随，但因输入同源，复制权重与独立计算结果接近，危害有限。

## 05 机制检验

- **一致性**：矿工收入与「真实客户消费的 CU × 报价」挂钩，是少数把外部需求直接写进评分公式的子网；正确性一票否决与资格复检使「拿钱不干活/干假活」难以持续。
- **已观察到的问题 / 口径不一致**：
  - 白皮书与代码对 burn 的描述不一致：白皮书称有排放燃烧池移除未赚取的 Alpha，现行代码注释明确说池子超额钳制已移除、burn 每 epoch 为 0（`weights.py` 注释与 `tests/test_scale_unclamp.py` 可证）。以代码为准。
  - epoch 时长口径不一致：miner README 旧版约 72 分钟，validator README 与链上 tempo 为 7,200 区块约 24 小时。
  - 免费公共 RPC 流量不计入 PSR（协议支持收入）回购，治理投票已批准该偏离；即一部分矿工工作量对应零客户收入，靠排放补贴。
- **潜在风险与应对**：
  - **网关中心化**：路由、计量、日志都在协议方网关，验证者只能事后审计日志真实性之外的部分；网关若偏袒或计量造假，链上机制无法自证。这是该设计最大的信任假设。
  - **Owner 利益冲突**：Taostats 既是子网 owner 又是生态数据/RPC 大客户，流量与定价的公允性依赖其自律与公开日志。
  - **女巫与节点复用**：一节点一 UID + coldkey 连带封禁是对策，但节点指纹识别的完备性未公开核验。
  - **低流量期排放捕获**：见 04 节，scale 熔断只防极端情形。

## 06 商业价值

RPC 是真实付费市场，中心化服务商按调用量收费且存在单点与审查风险，Blockmachine 的公开定价含免费档至企业档，官方称 Taostats 自身 RPC 成本因此下降（项目方自报数字，未独立核验）。接管 Bittensor 免费公共 RPC 使其成为生态默认入口之一，战略位置明确。付费方是 dApp、钱包与数据服务商；可持续性取决于付费流量能否长到使排放补贴占比下降，以及 PSR 回购（客户收入回购 Alpha）能否形成闭环——公开回购记录存在但规模有限（第三方汇总称 2026-05 至 09 共五期），本文不作收入估计。Miner 侧经济性取决于归档存储与带宽成本 vs CU 报价收入，强者通吃（路由集中）是可能的市场结构。

## 扩展资料

- **官方文档**：https://blockmachine.io （白皮书 /technology /incentive-mechanism）、索引仓 https://github.com/taostat/blockmachine
- **核心评分与激励源码位置**：validator 仓 `common/scoring/weights.py`（`compute_epoch_weights`、41% 矿工池、scale 熔断）、`verification/logged.py` 与 `verification/reference.py`（日志重放审计）、`verification/blacklist.py`（封禁）、`weights/loop.py`（epoch 权重循环）；miner 仓 README 的资格要求 U1–U9 与路由/定价说明
- **相关论文或技术报告**：未见学术论文；机制以官方白皮书与 validator/miner 仓库为准。前身 Nineteen 的公开资料（Rayon Labs 推理子网）已过时，引用时注意时点
