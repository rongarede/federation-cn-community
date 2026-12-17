# SN12 ComputeHorde 机制拆解

> **合规声明**：本文仅做子网博弈逻辑、激励机制与工程实现研究，不构成任何代币交易指导、投资推荐或收益测算。

| 字段 | 内容 |
| :--- | :--- |
| 子网名称与 NetUID | `SN12 ComputeHorde`（2026-12 起生态名 Horde，ComputeHorde 为 mechanism 0） |
| 业务方向 | 算力与推理 |
| 官方仓库 | https://github.com/backend-developers-ltd/ComputeHorde |
| 代码版本或 Commit | `be61dabafe58`（2026-12-15） |
| 研究与核验日期 | `2026-12-17` |
| 贡献者 | mia03ther（MIA_Ether） |

> 身份核验注记：旧资料常把 ComputeHorde 写成 SN27，但官方仓库 README 的 Info pack 明确写 mainnet netuid 为 12、testnet 为 174；2026-12-01 起生态改名 Horde，ComputeHorde（验证算力）为 mechanism 0、FactoryHorde（AI 软件工厂）为 mechanism 1，共享同一 alpha。本文只拆 mechanism 0 的 ComputeHorde。

## 01 业务场景

ComputeHorde 卖的不是「通用云 GPU」，而是**给其他 Bittensor 子网验证者用的验证算力**。很多子网的验证环节本身很吃 GPU（跑模型打分、复算矿工结果），验证者要么自备硬件、要么依赖中心化云。ComputeHorde 把矿工提供的不可信 GPU 变成可被其他子网验证者通过 SDK 调用的算力池：需求方提交 docker 化 job，矿工的 executor 执行并回结果，验证者用交叉验证（cross-validation）确认结果可信。

任务输入是容器镜像 + job 数据 + 硬件类别要求；约束是 executor 在受限环境运行（有限网络：与矿工通信、拉镜像、传 job 数据），单 executor 上限 TTL 20 分钟（`MAX_EXECUTOR_TIMEOUT`）；产出是 job 执行结果与可核验的收据（receipts）。硬件类别（executor class）是核心抽象：源码 `executor_class.py` 定义了 spin-up 4 分钟的 24GB GPU 类、always-on 24GB GPU 类、always-on A6000 48GB LLM 类，以及 2/4/8 核 CPU 类；README 称当前主推 A6000、A100 在路上——类别表与 README 口径不完全一致，以链上/动态配置为准，本文不写死当前在售类别。

## 02 参与主体

- **Miner**：提供 GPU，运行 miner 节点管理多个 **executor**（每个 executor 跑一个 docker 任务）。多 executor 突破了 256 UID 上限，算力供给可横向扩展。矿工可存入抵押品（collateral）换取 organic job 资格。
- **Validator（本子网）**：接收经 Facilitator 转发的 organic 请求，分发给矿工并评估结果；自备一台 **Trusted Miner**（同矿工代码、未注册进 metagraph、只接自家验证者任务）预跑部分任务建立期望结果做交叉核对。验证者还需 S3 桶共享 job 数据。
- **Facilitator**：organic 请求的网关，把外部子网验证者的请求路由给本子网验证者。
- **外部需求方**：其他子网的验证者/子网主，通过 Python SDK 提交 job；SDK 支持交叉验证与经 SkyPilot 回退到 RunPod 等云。
- **Subnet Owner**（Backend Developers Ltd）：定机制、硬件类别权重与动态参数。

成本结构不对称：矿工出 GPU 与电费、预拉镜像占磁盘（README 建议 ≥500GB 共享盘）；验证者出 Trusted Miner + 存储 + 运维；需求方省下自备硬件，但要承担去中心化调度的延迟与不确定性。

## 03 激励规则

当前评分机制（README Scoring Mechanism 一节 + `validator/.../allowance/` 源码目录）核心是 **allowance（算力额度）**，而不是简单的「做多少活给多少分」：

- **额度铸造**：每个区块按 miner–validator–executorClass 三元组铸造 executor-seconds 额度；总供给与子网 executor（GPU）总数成正比，每个验证者的份额按其质押缩放。
- **公平使用强制**：额度按「对」铸造，验证者想用满份额就必须把 job 按比例分散到各矿工，不能只喂给自家矿工。
- **以区块付款**：启动 job 消耗与运行时长等量的 allowance blocks；评分时校验 blocks 是否新鲜、未花、足额，超花或缺额度则激励作废。矿工下调 executor 数会使绑定额度失效。
- **全局评分**：所有验证者给所有矿工打分，不论谁付的款，只要 job 落在有效额度块内。
- **时长转分 + dancing**：已付秒数按矿工汇总、按 coldkey 折叠，再按 dancing rules 分到各 hotkey，主 hotkey 占最大份额；**更换主 hotkey 触发 coldkey 分数 +10%** 再拆分，人为制造权重方差以对抗权重复制。
- **硬件类别权重**：每个类别有可配置权重，按网络需求调整最终分。

权重经 Yuma 共识进入排放分配；organic job 是激励重心——机制明确「激励矿工做 organic job」，合成任务（synthetic）更多是保底与校验。抵押品合约允许验证者要求矿工押金才接 organic job，作弊可 slash。

## 04 行为分析

- **矿工**：竞争点不在改矿工代码（官方明确不鼓励改 stock 实现），而在 executor provisioning 优化——多 executor 编排、镜像预拉（`DYNAMIC_PRELOAD_DOCKER_JOB_IMAGES`）降延迟、硬件类别选择。押抵押品是进入 organic 高价值流量的门票，理性矿工会权衡押金机会成本与 organic 收入。Dancing 规则鼓励矿工把 GPU 在多个 UID 间随机迁移（executor dancing），与 +10% 换主 hotkey 奖励叠加，矿工有动力主动制造权重噪声。
- **验证者**：额度按质押缩放且必须分散使用，验证者无法靠「只给自家矿工派活」套利——额度结构本身堵死了最直接的自买自卖。验证者真正的竞争在 Trusted Miner 交叉验证的覆盖率与成本：抽检太少则放过作弊矿工（声誉与权重质量受损），全量复算则等于自己买了全部算力、失去外包意义。
- **需求方**：SDK 的云回退（RunPod/SkyPilot）意味着 ComputeHorde 必须在价格/延迟/可靠性上持续赢过中心化云，否则流量自动溢出——这是很健康的外部竞争约束。

## 05 机制检验

- **个体与长期目标一致性**：矿工收入绑定真实被付费的运行时长（allowance blocks），刷分需要真实消耗额度，伪造工作量的成本被额度铸造规则抬高；验证者额度分散规则与「去中心化算力市场」目标同向。
- **已观察到的问题**：生态官网自述当前需求偏低、incentive 大部分被 burn、暂不邀请新算力矿工（2026-12 口径，项目方自报，未独立核验链上 burn 比例）；这说明机制设计完成度与真实需求之间仍有落差，供给侧激励在需求不足时靠 burn 维持。
- **潜在风险与应对**：
  - *权重复制*：commit-reveal（隐藏权重下 epoch 揭示）+ executor dancing + 换主 hotkey +10%，三层叠加使抄旧权重收益衰减。
  - *矿工作弊/偷工*：Trusted Miner 交叉验证 + 抵押品 slash；但交叉验证覆盖率参数未在本文核验范围内，抽检比例以官方动态配置为准。
  - *女巫/自买自卖*：额度按对铸造 + 分散强制是主要防线；同一实体同时控制大质押验证者与多矿工时仍可能内部循环，抵押与全局评分（所有验证者给所有矿工打分）提供制衡，但无法完全消除。
  - *DDoS*：官方提供可选 DDoS shield（独立仓库），侧面说明矿工被攻击是已观察到的运营问题。

## 06 商业价值

付费方画像很具体：其他子网的验证者。价值主张是把验证算力从「自备硬件/中心化云」变成按需调用的去中心化池，尤其当子网数量扩张、验证负载增长时。官网称已有约两年付费生产流量、正在承接某头部子网一个验证者的大部分验证负载（项目方自报，未独立核验客户与金额）。可持续性边界同样清楚：需求取决于其他子网验证负载的真实增长与相对中心化云的性价比；需求不足阶段靠 burn 托底不是商业模式。FactoryHorde（mechanism 1）是同一 alpha 下的第二产品线，其机制不在本文范围。

## 扩展资料

- **官方文档**：https://github.com/backend-developers-ltd/ComputeHorde （README 含 Scoring Mechanism、allowance、dancing bonus 全文）；SDK 见仓库 `compute_horde_sdk/README.md`；生态站 https://horde-ecosystem.com/
- **核心评分与激励源码位置**：`validator/app/src/compute_horde_validator/validator/allowance/`（额度铸造/花费校验，含 `utils/spending.py`、`utils/booking.py`）；`validator/.../management/commands/calculate_allowance_paid_job_scores.py`（已付 job 计分）；`compute_horde/compute_horde/executor_class.py`（硬件类别定义）；`compute_horde/compute_horde/receipts/`（job 收据）
- **相关论文或技术报告**：抵押品合约 https://github.com/bactensor/collateral-contracts ；DDoS shield https://github.com/bactensor/bt-ddos-shield
