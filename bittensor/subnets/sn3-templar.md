# SN3 Templar 机制拆解

> **合规声明**：本文仅做子网博弈逻辑、激励机制与工程实现研究，不构成任何代币交易指导、投资推荐或收益测算。

| 字段 | 内容 |
| :--- | :--- |
| 子网名称与 NetUID | `SN3 Templar`（τemplar） |
| 业务方向 | 模型训练（分布式大模型预训练） |
| 官方仓库 | [one-covenant/templar](https://github.com/one-covenant/templar)（原 tplr-ai/templar，Covenant AI 团队） |
| 代码版本或 Commit | `0fefc2ad763cd4cfda080e58267fe562455f3b45`（main HEAD，2026-10-04）；超参 `hparams/hparams.json` spec_version 5 |
| 研究与核验日期 | `2026-12-17` |
| 贡献者 | mia03ther（MIA_Ether） |

> **现状说明（核验于 2026-12-17）**：官方仓库 README 明确标注 Templar 已进入 dormant（休眠）状态——Covenant-72B 训练运行已完成，去中心化训练协议当前未在运行，未来可能回归；NetUID 3 现在运行的是同团队的 Crusades（MFU 优化竞赛，机制不同，见 one-covenant/crusades）。本文拆解的是 Templar 预训练机制本身（Gauntlet + SparseLoCo），即 BOUNTIES B-02 所指的「分布式预训练机制」；参数以仓库 spec_version 5 超参与 Covenant-72B 技术报告为准，Crusades 机制不在本文范围。

## 01 业务场景

Templar 要解决的问题是：大模型预训练长期被锁在单一数据中心的高带宽集群里（NVLink/InfiniBand 级互联），而互联网上分散的 GPU 之间只有普通宽带，同步全量梯度的通信成本会淹没计算本身。Templar 的目标是让分布在全球、互不信任、可随时加入/退出的节点（peer），通过普通互联网链路协同预训练一个共享的大语言模型，并用链上激励保证每个节点提交的更新是真实训练的产物而非伪造。

机制由两个组件构成（Covenant-72B 报告，arXiv:2603.08163）：

- **SparseLoCo**（通信高效优化器）：每个 peer 本地跑多步优化（inner steps，spec v5 为 H=30），只周期性交换高度压缩的伪梯度（pseudo-gradient）——top-k 稀疏化 + 2-bit 量化 + 误差反馈，报告称压缩比超过 146×。这把同步频率从「每步」降到「每轮」，使普通宽带（报告假设下行 500 Mb/s、上行 110 Mb/s）下每轮约 20 分钟计算只伴随约 70 秒通信等待。
- **Gauntlet**（激励与验证机制，arXiv:2505.21684）：运行在 Bittensor SN3 上，负责给每个 peer 提交的伪梯度打分、筛选哪些更新进入全局聚合、并把分数转成链上权重决定排放分配。

任务的输入是确定性分配的数据分片（见 03），产出是每轮的压缩伪梯度；最终产出物是共享模型的 checkpoint。标志性运行 Covenant-72B：72B 参数、约 1.1T tokens、70+ 个独立 peer 身份（每 peer 8×B200 级别）、每轮最多 20 个 peer 的更新计入聚合（spec v5 `gather_peer_count: 20`，报告称实际平均 16.9），中间与最终 checkpoint 以 Apache 许可证开源。需要强调门槛：这不是消费级 GPU 能参与的训练——单个 peer 需持有完整模型副本（FSDP 分片于自身 8 卡），参与成本是数据中心级硬件，permissionless 指的是无需白名单审批，而非低门槛。

## 02 参与主体

- **Miner（peer）**：持有完整模型副本，在分配到的数据分片上本地训练 H 步，把动量缓冲经压缩后上传共享存储，并 gather 其他 peer 的伪梯度聚合更新本地模型。核心诉求是以真实计算换取与贡献质量挂钩的排放；成本约束是 8 卡级硬件、持续在线与上行带宽。
- **Validator**：同样维护模型副本与全局状态同步；核心工作是评估 miner 的伪梯度——用同一确定性种子复现 miner 的数据分配，计算应用该更新前后的 loss 差（见 03），维护每个 peer 的长期评分（OpenSkill 评级 + 多路分数），并把权重写上链。Validator 的收益来自 Bittensor 协议层对其权重与共识一致性的奖励（Yuma），因此乱打分会损害自身 vtrust。
- **Subnet Owner（Covenant AI）**：定义训练目标、超参（模型规模、inner steps、压缩率、slashing 阈值、burn_rate 等，集中在 `hparams/hparams.json` 并以 spec_version 版本化）、数据集与 checkpoint 发布节奏。Owner 同时是机制的裁判规则制定者，这是该设计里最集中的权力点（见 05）。
- **外部需求方**：开源 checkpoint 的使用者、希望验证「去中心化预训练可行性」的研究者与算力供给方。当前没有公开可验证的付费 API/商业化产品（见 06）。

## 03 激励规则

**Miner 的竞争目标与交付接口**：每个 window（spec v5：`blocks_per_window: 115`，以链上区块为同步节拍）内，miner 按 UID 与 window 号派生的确定性种子领取数据分片（pages），本地训练 H=30 步后交付压缩伪梯度到共享存储。交付物不是答案而是更新向量本身，质量只能事后用 loss 变化度量。

**Validator 如何打分**（Gauntlet，源码 `neurons/validator.py`）：

1. **Loss 改进分**：对被评估 miner i，validator 在其被分配数据 D_i 上计算应用更新前后的 loss，分数 s_i = L_before − L_after。改进为正得正分，零改进得零分，劣化得负分。README 的形式化描述以此为核心；生产代码在此之上叠加了多路分数与长期评级（下条）。
2. **长期评级与多路分数**：validator 维护 gradient_scores、sync_scores、binary_indicator_scores、final_scores 四路 256 维分数向量，并用 OpenSkill（PlackettLuce 模型，`openskill_beta: 7`、`openskill_tau: 0.1`）维护 peer 的持久评级，把单轮噪声平滑成跨轮声誉。另有 binary score 移动平均（`binary_score_ma_alpha: 0.05`，阈值 `bma_threshold: 0.10`）等门控量。具体合成公式以 validator.py 实现为准，本文未逐行复现权重合成细节，属未完全核验项。
3. **防作弊检查**：Gauntlet 论文与报告描述了关键的对照检查——若某 peer 的更新在随机/未分配数据上的 loss 改进反而大于在其被分配数据上的改进，说明它没在诚实训练分配数据（或在刷分），会被惩罚。代码侧还有 idx 相似度 slashing（`idx_overlap_threshold: 0.4`，检测伪梯度 top-k 索引与他人过度重叠，即抄作业）、连续负分排除（`consecutive_negative_threshold: 3`、`exclude_negative_peers: true`）、缺失梯度重罚（`missing_gradient_penalty_score: -99`，slashing 率 0.75）、不活跃 slashing（每 window 25%）等一整套惩罚梯度。
4. **聚合筛选**：只有评分靠前的 peer 更新进入每轮全局聚合（gather 上限 20，`gather_share: 0.75`、`gather_top_ratio: 2.0` 等参数控制 gather 集合），低质/可疑更新即使提交也不污染模型——评分同时决定「谁的梯度算数」和「谁拿奖励」，这是 Gauntlet 与普通打分制的关键区别。

**与协议层的衔接**：validator 每 `windows_per_weights: 3` 个 window 把 final_scores 转成权重向量写上链，Yuma 共识按质押加权聚合各 validator 权重，决定 SN3 排放（Alpha）在 miner/validator/owner 间的分配；spec v5 `burn_rate: 0.5` 表示一半权重指向 burn（owner UID 销毁份额），即子网主动放弃一半排放以控制供给/激励强度。延迟与稀缺性不直接计分：计分只认 loss 改进与持续可靠性，慢节点若错过 window 则按缺失/不活跃处理。

## 04 行为分析

- **硬件选型**：评分只认 loss 改进，硬件越强、单轮能跑的 token 越多，伪梯度质量与稳定性越高；但每轮 gather 上限 20 个 peer 意味着边际竞争是「挤进前 20」而非无限堆卡，理性 miner 会把硬件配到能稳定完成 H=30 步/轮的水平，超配的收益递减。8×B200 级门槛也天然把参与者筛成专业算力运营者。
- **诚实训练是最优策略（设计意图）**：抄他人伪梯度会被 idx 重叠检测与「随机数据对照」双重发现；提交随机/零更新得零或负分并触发连续负分排除；女巫拆分身份不增加总 loss 改进，还要多付硬件与注册成本。机制把「刷分」的每条捷径都对应到一个可观测信号上惩罚。
- **声誉的跨轮价值**：OpenSkill 持久评级 + 移动平均使单轮爆发价值有限、长期稳定贡献价值更高，激励 miner 保持在线率与同步状态（sync_scores），而非打一枪换一个 UID——新 UID 没有评级历史，冷启动期（`bma_warmup_windows: 10`）权重受限。
- **Validator 策略**：评估需要真实跑 loss 计算，成本不低；但权重偏离共识会降 vtrust 与自身排放，理性 validator 会诚实评估并保持与全局状态同步。Validator 数量少、评估口径同源（同一套代码与超参）时，共识更像「同算法复算」而非独立判断，独立性弱于多实现子网。
- **Owner 策略**：burn_rate 0.5 与超参版本化给了 owner 强有力的排放与规则调节杆；训练目标（模型规模、数据配比）完全由 owner 决定，miner 实际上是在为 owner 的模型打工并以排放结算——这更接近「去中心化执行的中心化项目」而非开放市场。

## 05 机制检验

- **个体与集体一致性**：奖励与 loss 改进直接挂钩，miner 利润最大化方向与模型变好方向一致，这是该机制最扎实的一点，且有 1.2B（Gauntlet 论文）与 72B 两次真实运行验证了它在 permissionless 条件下没有被刷崩。
- **已观察到的问题**：
  - **机制已休眠、子网已换机制**：Covenant-72B 完成后 Templar 协议停运，SN3 转为 Crusades MFU 竞赛（仓库 README 明示）。即该激励机制目前没有持续运行的实例，其长期均衡（多轮训练、多模型并行）未经检验；参与者若按 Templar 文档准备硬件将无处投入，这是当前最大的现实风险。
  - **参与门槛与去中心化叙事的落差**：70+ peer、每 peer 8×B200，实际参与者是专业算力方；「民主化预训练」在身份上成立（无白名单），在资本门槛上不成立，报告本身也承认未完全实现民主化。
  - **评估成本与可扩展性**：validator 要对每个被评估更新复算 loss，peer 数与模型规模上升时评估开销线性增长；每轮只聚合 20 个更新的上限也限制了横向扩展。
- **潜在风险与应对**：
  - **串谋/权重复制**：validator 互相抄权重在 Bittensor 全网层面靠 vtrust 与质押加权抑制；子网内评估同源使串谋更难从分数分布上识别，属未完全解决项。
  - **数据分配可预测性**：确定性种子使 validator 能复现评估，也使 miner 能预知自己将拿到的数据分片，理论上可针对分片过拟合刷 loss 改进；随机数据对照检查正是对此的防御，但防御强度取决于对照采样量，本文未核验其统计功效。
  - **Owner 中心化**：超参、数据、checkpoint、burn 全部由 owner 控制，owner 停运即机制停运（已实际发生）。这是「协议在链上、项目在链下」的典型边界，贡献者与 miner 对此无治理制衡。
  - **压缩的博弈面**：top-k + 量化使伪梯度可被精心构造以在评估集上表现好而泛化差；loss 改进在分配数据上度量，天然奖励「对这批数据有效」而非「对模型整体有效」，长期靠数据轮换与聚合稀释，属机制固有张力。

## 06 商业价值

- **已验证的产出价值**：Covenant-72B 是迄今公开报告中规模最大的 permissionless 分布式预训练运行（72B / 约 1.1T tokens），checkpoint 开源，证明了「普通互联网 + 链上激励」能完成中心化集群之外的大模型预训练——其价值主要是技术可行性证据与开源模型资产，而非已实现的收入。
- **潜在付费方**：希望训练专有模型但不想自建/长租中心化集群的机构、需要可审计训练过程的研究项目、以及闲置高端算力的供给方。Templar 的可复用资产是 Gauntlet 评分与 SparseLoCo 通信栈，理论上可迁移到其他分布式训练场景。
- **可持续性边界**：截至核验日，没有公开可验证的付费客户、API 收入或模型商业化记录；机制休眠本身说明单靠子网排放难以长期覆盖 8×B200 级 peer 的硬件成本与 owner 的研发成本——排放是补贴而非市场收入。商业化若重启，需要外部付费需求（训练即服务/模型授权）覆盖算力成本，本文对此不作预测。

## 扩展资料

- **官方文档**：仓库 README（激励机制形式化描述）与 `docs/miner.md`、`docs/validator.md`；项目站 tplr.ai/publications 汇总五篇技术报告。
- **核心评分与激励源码位置**（one-covenant/templar @ `0fefc2ad`）：
  - `neurons/validator.py`：Gauntlet 评分主逻辑——四路分数向量（gradient/sync/binary_indicator/final）、OpenSkill PlackettLuce 评级（`openskill_model`）、负分惩罚与排除（`apply_negative_evaluation_penalties`、`track_negative_evaluation`）、不活跃/缺失梯度 slashing 率。
  - `src/tplr/compress.py`：SparseLoCo 压缩实现——`TopKCompressor`（top-k 稀疏化）、`ChunkingTransformer`（分块变换，可选 DCT）、12-bit 索引打包与量化/反量化。
  - `src/tplr/dataset.py`、`src/tplr/sharded_dataset.py`：数据分片与确定性分配。
  - `hparams/hparams.json`（spec_version 5）：inner_steps、topk_compression、gather_peer_count、burn_rate、slashing 阈值等全部机制参数。
  - `neurons/miner.py`、`neurons/trainer.py`：miner 本地训练与 gather/聚合流程。
- **相关论文或技术报告**：
  - Covenant-72B 技术报告：arXiv:2603.08163（2026-03），72B 分布式预训练全记录。
  - Gauntlet：arXiv:2505.21684（2025），permissionless 分布式学习激励机制，含 1.2B 实跑。
  - SparseLoCo：arXiv:2508.15706（2025），通信高效优化器。
  - DiLoCo（Douillard et al., 2023）：本地更新式分布式训练的源头工作。
- **核验说明**：官方仓库、HEAD commit、目录结构、超参文件与评分源码路径均于 2026-12-17 通过 GitHub API 与原文核对；Covenant-72B 规模数字（72B、约 1.1T tokens、70+ peer、146× 压缩、每轮约 70 秒通信）引自 arXiv 报告摘要与正文。final_scores 的精确合成公式、随机数据对照检查的采样参数未逐行核验，已在正文标注。
