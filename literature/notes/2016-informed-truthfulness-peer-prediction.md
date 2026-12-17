# Informed Truthfulness in Multi-Task Peer Prediction

| 字段 | 内容 |
| :--- | :--- |
| 论文标题 | Informed Truthfulness in Multi-Task Peer Prediction |
| 作者与机构 | Victor Shnayder（edX / Harvard）、Arpit Agarwal（IISc Bangalore）、Rafael Frongillo（CU Boulder）、David C. Parkes（Harvard） |
| 发表年份与载体 | 2016，ACM EC 2016；arXiv:1603.03151 |
| 原始链接 | https://arxiv.org/abs/1603.03151 |
| 所属支柱与子方向 | Pillar 3 / 3.1 无真值评测与同行预测 |
| 对应产业层级 | 中层模型栈 / 上层经济栈 |
| 贡献者 | mia03ther (MIA_Ether) |
| 核验日期 | 2026-12-17 |

## 1. 核心问题与背景

同行预测（peer prediction）要解决的是：没有客观真值可对照打分时，如何仅凭参与者彼此的报告，激励他们付出努力获取信号并诚实报告。经典难题是无信息均衡（uninformative equilibrium）：大家都不看题、按固定策略乱报，彼此报告仍然「一致」，机制照样发钱——已有结果证明这类均衡在同行预测机制中必然存在（Waggoner & Chen 2014）。Dasgupta & Ghosh（2013）的多任务机制（MSDG）在二元信号下实现了强真实性（strong truthfulness：诚实报告严格最大化期望支付），但非二元信号（多分类评分、等级评价）下是否成立一直不清楚，而真实评测恰恰多是非二元的。

## 2. 核心方法或机制拆解

- **刻画 MSDG 的适用边界**：作者用信号分布的 Delta 矩阵刻画「categorical」世界（Delta 对角为正、非对角为负），证明（Theorem 4.4）：世界 categorical 时 MSDG 强真实且严格恰当；Delta 对称且非 categorical 时 MSDG 不强真实。同时指出大型 MOOC 平台的同行评分分布不满足 categorical 条件——即 MSDG 在真实数据上会失效。
- **Correlated Agreement（CA）机制**：得分矩阵取 S = Sign(Delta)，即只按信号对的相关性符号给分：正相关的一致报告得正分、负相关的一致报告扣分。Theorem 5.2 证明 CA 在所有世界中都是 informed-truthful 且恰当的。
- **Informed truthfulness（知情真实性）**：作者提出比强真实性稍弱但更可达的性质——没有任何策略组合在均衡中比诚实报告收益更高，且诚实均衡严格优于任何「不获取信号」的无知策略。它不要求消灭所有无信息均衡，但保证偷懒不赚钱、诚实不吃亏。
- **最大性**：CA 是 maximally strongly truthful 的——在一大类机制中，没有机制能在更大的信号分布族上保持强真实性。
- **Detail-free 版本**：设计者无需预知信号相关结构，用多任务报告在线学习统计量，保留 epsilon-informed truthfulness。

## 3. 关键实验与量化结论

本文是理论论文，结论以定理形式给出（无基准实验）：

- Theorem 4.4：MSDG 强真实 ⟺（对称情形下）世界 categorical，条件是紧的（tight）。
- 实证观察：大型 MOOC 平台同行评分分布不满足 categorical 条件，MSDG 在该数据上既非 informed- 也非 strongly-truthful。
- Theorem 5.2：CA 机制在所有信号分布下 informed-truthful 且恰当；设计者只需知道信号相关结构（Delta 的符号），不需要完整分布。

## 4. 与去中心化 AI 或 Bittensor 的关联与局限

- **关联**：这是 Yuma 共识与验证者权重博弈的理论根基之一。验证者给矿工打分本质上就是无真值多任务互评：没有标准答案，只能靠验证者之间的相关性结构定价。CA 的教训很具体——只奖励「与多数一致」（MSDG 式一致性奖励）在非 categorical 分布下会被无信息均衡攻破，这正是权重复制（weight copying）与一致性陷阱的理论对应物；按相关性符号计分、保证「不做功课的验证者不赚钱」，是 informed truthfulness 给子网评分设计的可操作标准。Commit-Reveal 防抄权重、债券 EMA 等机制，都是在工程上逼近这一性质。
- **局限**：模型假设参与者效用只来自支付、线性计价，不考虑串谋（collusion）、女巫（Sybil）与质押加权——而这三者恰是 Bittensor 的主要攻击面；信号分布假设静态，真实子网的矿工质量分布随排放动态漂移；CA 需要知道 Delta 符号，detail-free 版本靠多任务学习，在任务数有限、验证者更替频繁的子网里收敛速度存疑。理论给出的是设计下限，不是可直接部署的评分函数。

## 5. 延伸阅读与参考链接

- Dasgupta & Ghosh (2013)：多任务同行预测 MSDG 机制原文（P3-02 相关）
- MARBLE 2025 Bittensor 质押集中度实证（P5-02）：权重复制在真实网络中的量化
- Commit-Reveal 与 Liquid Alpha 机制图解（本仓库 bittensor/101）：工程侧的防抄权重手段
