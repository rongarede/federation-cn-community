# 去中心化 AI 文献库

去中心化 AI（DeAI）论文索引与原创综述，不存 PDF 原件。补充论文或精读（[TEMPLATE.md](./TEMPLATE.md)）请提 PR。

## 原创综述与专题

| 文档 | 说明 |
| :--- | :--- |
| [DeAI 学术研究方向全景分类图谱（SoK Taxonomy）](./notes/2026-deai-sok-taxonomy.md) | 4 个大方向、12 个子方向的论文脉络与未解问题 |
| [DeAI 全生命周期三层栈全景综述（v4.0）](./notes/2026-deai-three-layer-stack-survey.md) | 资源层、模型层、经济层的现实瓶颈与项目路线 |
| [DeAI 核心论点与实证命题拆解清单（45 命题）](./notes/2026-deai-core-propositions.md) | 45 个工程判断、项目解法与妥协代价 |
| [DeAI 核心论点支持文献与实证证据链全景库](./notes/2026-deai-evidence-base.md) | 45 个命题对应的原始论文与实测数据核验 |
| [David Minarsch：Agent × Crypto 基础设施路线研究](./notes/2026-david-minarsch-agent-crypto-infra.md) | Olas / Valory / AEA / ACN / Mech 协议设计与假设 |

## 三层栈与学术分类对照

| 产业层级 | Pillar 1：广域网系统与通信 | Pillar 2：可验证与机密计算 | Pillar 3：激励与评测博弈 | Pillar 4：对抗与 Agent 安全 |
| :--- | :--- | :--- | :--- | :--- |
| **底层资源栈**<br>数据与异构算力 | `1.3` 异构编译与编码容错（`P1-09`–`P1-12`） | `2.2` 工作量验真（`P2-05`–`P2-08`）<br>`2.3` GPU TEE 证明（`P2-11`） | `3.2` Data Shapley 与防搭便车（`P3-05`–`P3-08`） | `4.1` 公网投毒与模型坍塌（`P4-03`–`P4-04`）<br>`4.2` 成员推断（`P4-06`） |
| **中层模型栈**<br>训练、评测与推理 | `1.1` 低通信预训练（`P1-01`–`P1-04`, `P1-13`）<br>`1.2` 广域网流水线（`P1-05`–`P1-08`） | `2.1` zkML（`P2-01`–`P2-04`）<br>`2.2` PoL / opML / Verde（`P2-05`–`P2-08`）<br>`2.3` Slalom / 机密推理（`P2-09`–`P2-12`） | `3.1` 同行预测与 Yuma 博弈（`P3-01`–`P3-04`）<br>`3.3` 上下文动态集成（`P3-10`） | `4.1` 拜占庭聚合与投毒（`P4-01`–`P4-02`）<br>`4.2` 梯度反演与水印（`P4-05`, `P4-07`–`P4-08`） |
| **上层经济栈**<br>支付、Agent 与市场 | — | `2.1` / `2.3` 可验证状态执行 | `3.1` dTAO 资本配置（`P3-03`）<br>`3.3` LMSR、刷量实证与 LLM 仲裁（`P3-09`, `P3-11`–`P3-12`） | `4.3` 间接提示词注入、记忆投毒、x402 风险与安全 SoK（`P4-09`–`P4-14`） |

## Pillar 1：广域网分布式训练与通信优化

| 编号 | 子方向 | 论文 | 载体 | 作者与机构 | 要点 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `P1-01` | `1.1` 低通信预训练 | [DiLoCo: Distributed Low-Communication Training of Language Models](https://arxiv.org/abs/2311.08105) (2023) | arXiv Tech Report | Arthur Douillard et al. (Google DeepMind) | 内层局部更新 $H=500$ 步 + 外层 Nesterov 动量聚合，将跨集群同步频率降低约 500 倍且保持困惑度收敛；[精读](./notes/2024-diloco-opendiloco.md) |
| `P1-02` | `1.1` 低通信预训练 | [OpenDiLoCo: An Open-Source Framework for Globally Distributed Low-Communication Training](https://arxiv.org/abs/2407.07852) (2024) | arXiv Tech Report | Sami Jaghouar et al. (Prime Intellect) | 开源复现跨洲公网 DiLoCo 训练，结合 Hivemind 与 FP16 外层梯度实现 90%–95% 有效计算时间占比；[精读](./notes/2024-diloco-opendiloco.md) |
| `P1-03` | `1.1` 低通信预训练 | [INTELLECT-1 Technical Report](https://arxiv.org/abs/2412.01152) (2024) / [INTELLECT-2: Decentralized RL](https://arxiv.org/abs/2505.07291) (2025) | arXiv Tech Report | Prime Intellect Team | 跨洲异构节点完成 10B 模型去中心化预训练，并在 INTELLECT-2 中验证异步分布式强化学习后训练；[精读](./notes/2024-intellect-1.md) |
| `P1-04` | `1.1` 低通信预训练 | [DeMo: Decoupled Momentum Optimization](https://arxiv.org/abs/2411.19870) (2024) | arXiv Preprint | Bowen Peng, Jeffrey Quesnelle, Diederik P. Kingma (Nous Research) | 通过离散余弦变换解耦动量并仅同步 `Top-k` 快变频域分量，大幅降低每步通信带宽需求。精读：[2024-demo-decoupled-momentum.md](./notes/2024-demo-decoupled-momentum.md) |
| `P1-05` | `1.2` 广域网流水线协同 | [SWARM Parallelism: Training Large Models Can Be Surprisingly Communication-Efficient](https://arxiv.org/abs/2301.11913) (2023) / [精读笔记](./notes/2023-swarm-parallelism.md) | ICML 2023 | Max Ryabinin, Tim Dettmers et al. (HSE / Yandex / UW) | 动态随机布线与自适应重平衡流水线，在高频掉线的抢占式低带宽节点上保持高吞吐训练 |
| `P1-06` | `1.2` 广域网流水线协同 | [Petals: Collaborative Inference and Fine-tuning of Large Models](https://arxiv.org/abs/2209.01188) (2023) | ACL 2023 | Alexander Borzunov, Tim Dettmers et al. (Yandex / UW / HF) | 跨广域网消费级 GPU 分片托管百亿级大模型推理与微调，支持动态故障绕行与双端缓存 |
| `P1-07` | `1.2` 广域网流水线协同 | [LoRA: Low-Rank Adaptation of Large Language Models](https://arxiv.org/abs/2106.09685) (2022) | ICLR 2022 | Edward J. Hu et al. (Microsoft) | 冻结主干权重仅训练低秩适配矩阵，将跨网参数传输体积压缩数个数量级，成为去中心化微调标配 |
| `P1-08` | `1.2` 广域网流水线协同 | [Decentralized Training of Foundation Models in Heterogeneous Environments](https://arxiv.org/abs/2206.01288) (2022) | NeurIPS 2022 | Binhang Yuan, Yongjun He, Ce Zhang et al. (ETH Zurich) | 针对百兆公网异构环境提出拓扑感知调度算法，显著压低流水线通信等待开销 |
| `P1-09` | `1.3` 异构编译与容错 | [HexGen: Generative Inference of Large Language Model over Heterogeneous Environment](https://arxiv.org/abs/2311.11514) (2024) | ICML 2024 | Youhe Jiang, Ran Yan, Binhang Yuan et al. (HKUST / ETH Zurich) | 引入非对称张量与流水线混合并行切分，在跨机房异构显卡上显著降低推理尾延迟 |
| `P1-10` | `1.3` 异构编译与容错 | [Ray: A Distributed Framework for Emerging AI Applications](https://arxiv.org/abs/1712.05889) (2018) | OSDI 2018 | Philipp Moritz, Ion Stoica et al. (UC Berkeley RISELab) | 统一无状态 Task 与有状态 Actor 调度及血统容错重建，成为异构算力虚拟化事实底座 |
| `P1-11` | `1.3` 异构编译与容错 | [Speeding Up Distributed Machine Learning Using Codes](https://arxiv.org/abs/1512.02673) (2018) | IEEE TIT 2018 | Kangwook Lee, Kannan Ramchandran et al. (UC Berkeley) | 将最大距离可分纠删码引入分布式矩阵计算，消除长尾慢节点对梯度同步的阻塞 |
| `P1-12` | `1.3` 异构编译与容错 | [Efficient Large-Scale Language Model Training on GPU Clusters Using Megatron-LM](https://arxiv.org/abs/2104.04473) (2021) | SC 2021 | Deepak Narayanan et al. (NVIDIA / Stanford) | 量化三维并行通信体积与带宽需求，从物理边界上界定广域网张量并行的不可行区间 |
| `P1-13` | `1.1` 低通信预训练 | [Overcoming the Communication-Performance Tradeoff in LLM Pretraining](https://arxiv.org/abs/2508.15706) (2025) | arXiv Preprint | Amir Sarfi, Benjamin Thérien, Eugene Belilovsky et al. | 系统分析跨集群大语言模型预训练中的通信频率与收敛性能权衡，推进低通信预训练扩展性 |

## Pillar 2：可验证与机密机器学习

| 编号 | 子方向 | 论文 | 载体 | 作者与机构 | 要点 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `P2-01` | `2.1` 零知识机器学习 | [Scaling up Trustless DNN Inference with Zero-Knowledge Proofs](https://arxiv.org/abs/2210.08674) (2022/2024) | EuroSys 2024 | Daniel Kang, Tatsunori Hashimoto, Ion Stoica, Yi Sun | 基于 Halo2 查表电路编译器将 zk-SNARK 推向 ImageNet 视觉模型规模，大幅压缩证明耗时 |
| `P2-02` | `2.1` 零知识机器学习 | [zkLLM: Zero Knowledge Proofs for Large Language Models](https://arxiv.org/abs/2404.16109) (2024) | ACM CCS 2024 | Haochen Sun, Jason Li, Hongyang Zhang (UWaterloo) | 提出 `tlookup` 张量并行查表与 `zkAttn`，将 13B LLaMA 单次前向零知识证明压入 15 分钟内 |
| `P2-03` | `2.1` 零知识机器学习 | [ZEN: An Optimizing Compiler for Verifiable, Zero-Knowledge Neural Network Inferences](https://eprint.iacr.org/2021/087) (2021) | USENIX Security 2021 | Boyuan Feng, Lianke Qin, Yufei Ding et al. (UCSB) | 提出 R1CS 友好定点量化与跳过零权重优化，在保持精度前提下显著缩减神经网络电路约束 |
| `P2-04` | `2.1` 零知识机器学习 | [zkCNN: Zero Knowledge Proofs for Convolutional Neural Network Predictions and Accuracy](https://eprint.iacr.org/2021/673) (2021) | ACM CCS 2021 | Tianyi Liu, Xiang Xie, Yupeng Zhang (Texas A&M) | 设计基于快速傅里叶变换的和校验协议，将卷积层零知识证明复杂度降至渐近线性 |
| `P2-05` | `2.2` 乐观验证与工作量证明 | [Proof-of-Learning: Definitions and Practice](https://arxiv.org/abs/2103.05633) (2021) | IEEE S&P 2021 | Hengrui Jia, Mohammad Yaghini, Nicolas Papernot et al. | 提出通过训练中间检查点抽检验证训练算力投入，降低 1–2 个数量级验证开销 |
| `P2-06` | `2.2` 乐观验证与工作量证明 | ["Adversarial Examples" for Proof-of-Learning](https://arxiv.org/abs/2108.09454) (2022) | IEEE S&P 2022 | Rui Zhang, Jian Liu, Yuan Ding, Kui Ren et al. (ZJU) | 证明基于宽松距离阈值的启发式 PoL 可被低成本对抗轨迹伪造，倒逼训练验证转向确定性重放 |
| `P2-07` | `2.2` 乐观验证与工作量证明 | [opML: Optimistic Machine Learning on Blockchain](https://arxiv.org/abs/2401.17555) (2024) | arXiv Tech Report | KD Conway, Cathie So, Kartin Wong et al. (ORA) | 将交互式二分欺诈证明引入 DNN 链上推理，常态路径零密码学开销，仅在争议时链上裁决 |
| `P2-08` | `2.2` 乐观验证与工作量证明 | [Verde: Verification via Refereed Delegation for Machine Learning Programs](https://arxiv.org/abs/2502.19405) (2025) | arXiv Tech Report | Gensyn Research Team | 提出可复现算子库 `RepOps` 消除跨型号 GPU 浮点非确定性，实现逐比特一致的二分委托验证 精读：[Verde & RepOps 论文精读](./notes/2025-verde-repops-refereed-delegation.md) |
| `P2-09` | `2.3` 机密 GPU 与混合验证 | [Slalom: Fast, Verifiable and Private Execution of Neural Networks in Trusted Hardware](https://arxiv.org/abs/1806.03287) (2019) | ICLR 2019 | Florian Tramèr, Dan Boneh (Stanford) | 将线性计算经随机盲化外包给不可信 GPU 并用 Freivalds 校验，非线性层留于 CPU TEE 内执行 |
| `P2-10` | `2.3` 机密 GPU 与混合验证 | [Telekine: Secure Computing with Cloud GPUs](https://www.usenix.org/conference/nsdi20/presentation/hunt) (2020) | USENIX NSDI 2020 | Tyler Hunt, Zhipeng Jia, Emmett Witchel et al. (UT Austin) | 揭示云 GPU 调度时序侧信道泄露问题，提出固定速率调度流以加固机密 GPU 执行环境 |
| `P2-11` | `2.3` 机密 GPU 与混合验证 | [NVIDIA Confidential Computing](https://www.nvidia.com/en-us/data-center/solutions/confidential-computing/) (2023/2024) | Official Technical Overview | NVIDIA | Hopper H100 引入芯片级硬件机密计算与远程证明，使百亿级大模型机密推理损耗降至个位数至低两位数区间 |
| `P2-12` | `2.3` 机密 GPU 与混合验证 | [opp/ai: Optimistic Privacy-Preserving AI on Blockchain](https://arxiv.org/abs/2402.15006) (2024) | arXiv Tech Report | ORA Research | 结合局部零知识隐私保护与全局乐观欺诈证明，探索安全与成本之间的混合验证折中 |

## Pillar 3：激励机制与去中心化评测

| 编号 | 子方向 | 论文 | 载体 | 作者与机构 | 要点 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `P3-01` | `3.1` 无真值评测与同行预测 | [Informed Truthfulness in Multi-Task Peer Prediction](https://arxiv.org/abs/1603.03151) (2016) | ACM EC 2016 | Victor Shnayder, David C. Parkes et al. (Harvard) | 提出关联一致机制（Correlated Agreement），在无客观真值的多任务互评中证明诚实报告占优。精读：[2016-informed-truthfulness-peer-prediction.md](./notes/2016-informed-truthfulness-peer-prediction.md) |
| `P3-02` | `3.1` 无真值评测与同行预测 | [Crowdsourced Judgement Elicitation with Endogenous Proficiency](https://arxiv.org/abs/1303.0799) (2013) | WWW 2013 | Anirban Dasgupta, Arpita Ghosh (Yahoo / Cornell) | 证明当评估努力程度内生时，多任务同伴预测可排他性激励评估者付出真实计算而非盲猜 |
| `P3-03` | `3.1` 无真值评测与同行预测 | [Bittensor Yuma Consensus](https://learnbittensor.org/concepts/scoring-rewards/yuma-consensus) / [OpenTensor BITs](https://github.com/opentensor/bits) (2024–2026) | Protocol Spec | OpenTensor Foundation | 定义 Yuma 共识剪裁、Commit-Reveal、Liquid Alpha 与 Dynamic TAO（BIT001）等核心协议博弈规则 |
| `P3-04` | `3.1` 无真值评测与同行预测 | [AIArena: A Blockchain-Based Decentralized AI Training Platform](https://arxiv.org/abs/2412.14566) (2024/2025) | arXiv / WWW Companion | FLock.io & Imperial College Researchers | 针对静态榜单污染与评估偏见设计去中心化链上训练与盲测评测博弈平台 |
| `P3-05` | `3.2` 数据定价与抗搭便车 | [Data Shapley: Equitable Valuation of Data for Machine Learning](https://arxiv.org/abs/1904.02868) (2019) | ICML 2019 | Amirata Ghorbani, James Zou (Stanford) | 将合作博弈论 Shapley 值引入机器学习数据定价，低成本识别高价值数据与噪声投毒样本 |
| `P3-06` | `3.2` 数据定价与抗搭便车 | [Efficient Task-Specific Data Valuation for Nearest Neighbor Algorithms](https://arxiv.org/abs/1908.08619) (2019) | VLDB 2019 | Ruoxi Jia, Dawn Song, Ce Zhang et al. (UC Berkeley / ETH) | 提出 KNN-Shapley 将精确 Shapley 计算复杂度从指数级降至 $O(N \log N)$，使大规模数据定价可行 |
| `P3-07` | `3.2` 数据定价与抗搭便车 | [Mechanisms that Incentivize Data Sharing in Federated Learning](https://arxiv.org/abs/2207.04557) (2022) | ICML 2022 | Sai Praneeth Karimireddy, Wenshuo Guo, Michael I. Jordan | 证明朴素模型共享会诱发零贡献搭便车，设计精度分级回馈机制实现激励兼容数据共享 |
| `P3-08` | `3.2` 数据定价与抗搭便车 | [Will we run out of data? Limits of LLM scaling based on human-generated data](https://arxiv.org/abs/2211.04325) (2024) | ICML 2024 | Pablo Villalobos, Jaime Sevilla et al. (Epoch AI) | 量化估算高质量公开人类文本将在 2026–2032 年逼近耗尽，确立私有域数据激励市场的长期需求 |
| `P3-09` | `3.3` 多模型集成与市场结构 | [Logarithmic Market Scoring Rules for Modular Combinatorial Information Aggregation](https://doi.org/10.5750/jpm.v1i1.417) (2007) | J. Prediction Markets | Robin Hanson (George Mason University) | 提出对数市场评分规则（LMSR），在稀疏流动性下提供有界损失报价并激励私有信息即时折现 |
| `P3-10` | `3.3` 多模型集成与市场结构 | [Allora: a Self-Improving, Decentralized Machine Intelligence Network](https://www.allora.network/research/allora-a-self-improving-decentralized-machine-intelligence-network) (2024) | Official Whitepaper | Nick Emmons et al. (Allora Labs) | 解耦推理生成与上下文损失预测，通过后悔值最小化动态加权实现上下文自适应多模型集成 |
| `P3-11` | `3.3` 多模型集成与市场结构 | [Crypto Wash Trading](https://arxiv.org/abs/2108.10984) (2023) / [How Agentic Is Agentic Commerce? (x402 Measurement)](https://arxiv.org/abs/2607.12575) (2026) | Mgmt Sci / arXiv | Lin William Cong et al. / Ling et al. | 实证识别链上市场与 x402 智能体商业流量中的高比例内部循环刷量，提供链上活跃度尽调方法 |
| `P3-12` | `3.3` 多模型集成与市场结构 | [Can LLMs Help Decentralized Dispute Arbitration? A Case Study of UMA-Resolved Markets on Polymarket](https://arxiv.org/abs/2604.15674) (2026) | arXiv Empirical Study | Huang, Wen, Zhou | 实证检验大模型在 UMA / Polymarket 争议裁决中的表现与边界，揭示语义边缘案例与上下文操纵风险 |

## Pillar 4：对抗鲁棒性、隐私与 Agent 安全

| 编号 | 子方向 | 论文 | 载体 | 作者与机构 | 要点 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `P4-01` | `4.1` 拜占庭训练与投毒防御 | [Machine Learning with Adversaries: Byzantine Tolerant Gradient Descent (Krum)](https://arxiv.org/abs/1703.02757) (2017) | NeurIPS 2017 | Peva Blanchard, Rachid Guerraoui et al. (EPFL) | 证明单个拜占庭节点即可破坏算术平均梯度聚合，提出基于局部距离选择的 Krum 鲁棒聚合器 |
| `P4-02` | `4.1` 拜占庭训练与投毒防御 | [Local Model Poisoning Attacks to Byzantine-Robust Federated Learning](https://arxiv.org/abs/1911.11815) (2020) | USENIX Security 2020 | Minghong Fang, Neil Zhenqiang Gong et al. (Duke / OSU) | 证明在已知聚合规则下攻击者可构造自适应扰动梯度突破 Krum / Trimmed Mean 防线 |
| `P4-03` | `4.1` 拜占庭训练与投毒防御 | [Poisoning Web-Scale Training Datasets is Practical](https://arxiv.org/abs/2302.10149) (2024) | IEEE S&P 2024 | Nicholas Carlini, Matthew Jagielski, Florian Tramèr et al. | 通过极低成本的 Split-View 与过期域名攻击篡改公网语料快照，揭示开放数据采集的投毒威胁 |
| `P4-04` | `4.1` 拜占庭训练与投毒防御 | [AI models collapse when trained on recursively generated data](https://www.nature.com/articles/s41586-024-07566-y) (2024; [arXiv](https://arxiv.org/abs/2305.17493)) | Nature 2024 | Ilia Shumailov, Nicolas Papernot, Yarin Gal et al. | 证明递归混入未甄别合成语料会导致分布尾部不可逆退化（模型坍塌），推动数据溯源与真实性验证 |
| `P4-05` | `4.2` 梯度隐私与模型水印 | [Deep Leakage from Gradients](https://arxiv.org/abs/1906.08935) (2019) | NeurIPS 2019 | Ligeng Zhu, Zhijian Liu, Song Han (MIT HAN Lab) | 证明共享明文梯度可被攻击者反演还原原始训练图像与文本，否定裸梯度共享的隐私假设 |
| `P4-06` | `4.2` 梯度隐私与模型水印 | [Membership Inference Attacks against Machine Learning Models](https://arxiv.org/abs/1610.05820) (2017) | IEEE S&P 2017 | Reza Shokri, Vitaly Shmatikov et al. (Cornell Tech) | 仅凭黑盒 API 输出置信度即可判定特定样本是否参与过训练，划定隐私沙箱的信息泄露边界 |
| `P4-07` | `4.2` 梯度隐私与模型水印 | [Turning Your Weakness Into a Strength: Watermarking Deep Neural Networks by Backdooring](https://arxiv.org/abs/1802.04633) (2018) | USENIX Security 2018 | Yossi Adi, Benny Pinkas et al. | 将密码学承诺与触发器集结合植入网络权重，实现黑盒 API 场景下的模型版权归属举证 |
| `P4-08` | `4.2` 梯度隐私与模型水印 | [OML: A Primitive for Reconciling Open Access with Owner Control in AI Model Distribution](https://arxiv.org/abs/2411.03887) (2024) | arXiv Tech Report | Himanshu Tyagi, Pramod Viswanath et al. (Princeton / Sentient) | 结合密码学模型指纹与质押罚没机制，探索开源分发权重的授权调用与侵权追责 |
| `P4-09` | `4.3` 链上智能体与安全综述 | [Not what you've signed up for: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection](https://arxiv.org/abs/2302.12173) (2023) | ACM AISec 2023 | Kai Greshake, Mario Fritz et al. (CISPA) | 系统揭示外部检索数据劫持大模型工具调用的间接提示词注入攻击，是链上自主 Agent 核心安全隐患 |
| `P4-10` | `4.3` 链上智能体与安全综述 | [Real AI Agents with Fake Memories: Fatal Context Manipulation Attacks on Web3 Agents](https://arxiv.org/abs/2503.16248) (2025) | arXiv Security Paper | Princeton / Sentient Researchers | 实证展示通过跨会话上下文与长期记忆投毒诱导 Web3 Agent 签署恶意链上交易的攻击路径 |
| `P4-11` | `4.3` 链上智能体与安全综述 | [When HTTP 402 Meets the Blockchain: Risks on Emerging x402 Payments](https://arxiv.org/abs/2607.19545) (2026) | arXiv Security Paper | Wang et al. | 对 HTTP 402 链上微支付协议 x402 展开安全审计，分析重放攻击、报价调包与原子性断裂风险 |
| `P4-12` | `4.3` 链上智能体与安全综述 | [SoK: Blockchain-Based Decentralized AI (DeAI)](https://arxiv.org/abs/2411.17461) (2024/2026) / [SoK: Security and Privacy of AI Agents for Blockchain](https://arxiv.org/abs/2509.07131) (2025) | IEEE SaTML / arXiv | Elizabeth Lui, Rui Sun et al. / Nicolò Romandini, Carlo Mazzocca et al. | 系统梳理区块链去中心化 AI 与链上智能体的安全隐私威胁模型，阐明计算可验证与语义可信的断层 |
| `P4-13` | `4.3` 链上智能体与安全综述 | [SoK: A Systematic Bidirectional Literature Review of AI & DLT Convergence](https://arxiv.org/abs/2605.10515) (2026) | arXiv SoK | Ali Irzam Kathia, Paolo Tasca et al. (UCL CBT) | 从双向融合视角系统综述 AI 与分布式账本交叉领域的百余篇代表性文献 |
| `P4-14` | `4.3` 链上智能体与安全综述 | [SoK: Decentralized Agent Economic Infrastructure](https://arxiv.org/abs/2610.01756) (2026) | arXiv SoK | Rui Sun, Xihan Xiong, Qin Wang et al. | 系统剖析链上自主智能体的身份登记、机器原生微支付与声誉清结算经济基础设施 |

## 平台与子网研究

| 编号 | 平台 | 论文或代码 | 类型 | 作者与团队 | 要点 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `P5-01` | Bittensor 协议层 | [BitTensor: A Peer-to-Peer Intelligence Market](https://arxiv.org/abs/2003.03917) (2020) / [Official Whitepaper](https://bittensor.com/whitepaper) | Whitepaper | Yuma Rao, Jacob Steeves, Ala Shaabana et al. (Opentensor) | 提出对等智能市场架构与抗少数共谋激励剪裁机制，奠定 Bittensor 与 Yuma 共识基础 |
| `P5-02` | Bittensor 协议与子网实证 | [Bittensor Protocol: The Bitcoin in Decentralized Artificial Intelligence? A Critical and Empirical Analysis](https://arxiv.org/abs/2507.02951) (2025) | MARBLE 2025 | Elizabeth Lui, Jiahao Sun (ICL / FLock.io) | 对 Bittensor 链上质押集中度、奖励分布与权重复制搭便车漏洞进行系统实证与博弈分析；[精读](./notes/2025-lui-bittensor-empirical.md) |
| `P5-03` | Bittensor SN9 (Macrocosmos) | [Incentivised Orchestrated Training Architecture (IOTA): A Technical Primer for Release](https://arxiv.org/abs/2507.17766) (2025) / [Code](https://github.com/macrocosm-os/iota) | Tech Report & Repo | Macrocosmos AI | 结合 SWARM 流水线切片、激活压缩、蝶形全规约与连续边际贡献评估实现互联网规模协同预训练 |
| `P5-04` | Bittensor SN3 (Templar) | [Covenant-72B: Pre-Training a 72B LLM with Trustless Peers Over-the-Internet](https://arxiv.org/abs/2603.08163) (2026) / [Code](https://github.com/one-covenant/templar) | Tech Report & Repo | Templar Team | 记录基于无许可公网分散节点完成 72B 稠密大模型从零预训练的通信同步、验证与激励设计 |
| `P5-05` | Bittensor SN64 (Chutes) | [Chutes Serverless AI](https://github.com/rayonlabs/chutes) / [chutes-miner](https://github.com/chutesai/chutes-miner) | Open-Source Protocol | Rayon Labs / Chutes | 无服务器去中心化模型推理子网实现，涵盖矿工调度、吞吐计量与推理输出抽检机制 |
| `P5-06` | Bittensor SN50 (Synth) | [Synth Subnet](https://github.com/synthdataco/synth-subnet) / [Strictly Proper Scoring Rules, Prediction, and Estimation](https://sites.stat.washington.edu/raftery/Research/PDF/Gneiting2007jasa.pdf) (Gneiting & Raftery, JASA 2007) | Repo & Foundational Paper | Synth Team / Gneiting & Raftery | 将连续分级概率评分（CRPS）与严格恰当评分规则用于评估矿工生成的多路径概率预测分布 |
| `P5-07` | Bittensor DeSci 子网 | [DiffDock: Diffusion Steps, Twists, and Turns for Molecular Docking](https://arxiv.org/abs/2210.01776) (2023) | ICLR 2023 | Gabriele Corso, Regina Barzilay, Tommi Jaakkola (MIT) | 扩散模型分子盲对接方法，被去中心化科学算力子网引入用于蛋白质构象寻优与虚拟筛选 |
| `P5-08` | Bittensor SN80 / SN120 | [π0: A Vision-Language-Action Flow Model for General Robot Control](https://arxiv.org/abs/2410.24164) (2024) / [OpenRoboto](https://github.com/openroboto-ai) / [Affine](https://github.com/AffineFoundation/affine) | Paper & Subnet Repos | Physical Intelligence / OpenRoboto / Affine | 分别探索去中心化具身机器人 VLA 数据与微调管线（SN80）以及去中心化强化学习推理轨迹激励（SN120） |
| `P5-09` | Prime Intellect | [TOPLOC: A Locality Sensitive Hashing Scheme for Trustless Verifiable Inference](https://arxiv.org/abs/2501.16007) (2025) | arXiv Tech Report | Jack Min Ong, Sami Jaghouar, Max Ryabinin et al. | 用局部敏感哈希与多项式编码压缩激活值，低开销检出大模型推理中的权重、精度或 Prompt 篡改 精读：[TOPLOC 论文精读](./notes/2025-toploc-verifiable-inference.md) |
| `P5-10` | Gensyn | [NoLoCo: No-all-reduce Low Communication Training Method for Large Models](https://arxiv.org/abs/2506.10911) (2025) | arXiv Tech Report | Jari Kolehmainen, Oğuzhan Ersoy et al. (Gensyn) | 结合双层优化与流言传播协议消除全局阻塞式 `All-Reduce`，降低异构节点同步等待 |
| `P5-11` | Pluralis Research | [Subspace Networks: Scaling Decentralized Training with Communication-Efficient Model Parallelism](https://arxiv.org/abs/2506.01260) (2025) | arXiv Tech Report | Sameera Ramasinghe, Alexander Long et al. (Pluralis) | 将模型并行层间激活与梯度约束于低维子空间，大幅压缩带宽并防止单节点提取完整权重 |
| `P5-12` | Allora Network | [Optimizing Decentralized Online Learning](https://arxiv.org/abs/2501.16519) (2025) / [Merit-Based Sortition](https://arxiv.org/abs/2411.07302) (2024) | arXiv Tech Reports | J. M. Diederik Kruijssen, Nicholas Emmons et al. | 形式化推导上下文损失预测、后悔值最小化动态加权与抗女巫择优抽签机制 |
| `P5-13` | FLock.io | [Scaling Decentralized Learning with FLock](https://arxiv.org/abs/2507.15349) (2025) / [FLock: Defending Malicious Behaviors in FL with Blockchain](https://arxiv.org/abs/2211.04344) (2022) | arXiv Tech Reports | Zehua Cheng, Jiahao Sun, Yike Guo et al. | 结合链上随机委员会验证与参数高效微调，在保护私域数据不出域下抵御局部梯度投毒 |
| `P5-14` | Sahara AI / USC | [REALTALK: A 21-Day Real-World Dataset for Long-Term Conversation](https://arxiv.org/abs/2502.13270) (2025) | arXiv Paper | Dong-Ho Lee, Xiang Ren et al. (USC INK Lab) | 构建 21 天真实长周期多轮对话基准，研究长期记忆召回与个性化知识代理评测 |

## 研究团队

| 机构 | 核心成员 | 方向 | 代表工作 |
| :--- | :--- | :--- | :--- |
| Stanford Applied Cryptography Group & CBR | Dan Boneh, Florian Tramèr (现 ETH) | Pillar 2 (`2.3`), Pillar 4 (`4.1`) | Slalom (`P2-09`)、TEE 与密码学验证基础设施 |
| UC Berkeley RISELab / Sky Computing Lab | Ion Stoica, Dawn Song, Michael I. Jordan, Daniel Kang | Pillar 1 (`1.3`), Pillar 2 (`2.1`), Pillar 3 (`3.2`) | Ray (`P1-10`)、ZKML (`P2-01`)、KNN-Shapley (`P3-06`)、激励兼容 FL (`P3-07`) |
| ETH Zurich DS3Lab & SPylab | Ce Zhang, Binhang Yuan (现 HKUST), Florian Tramèr | Pillar 1 (`1.2`, `1.3`), Pillar 4 (`4.1`) | DT-FM (`P1-08`)、HexGen (`P1-09`)、Web-Scale 投毒 (`P4-03`) |
| University of Toronto & Vector Institute | Nicolas Papernot, Hengrui Jia | Pillar 2 (`2.2`), Pillar 4 (`4.1`) | Proof-of-Learning (`P2-05`)、Model Collapse (`P4-04`) |
| University of Waterloo Cryptography & ML | Hongyang Zhang, Haochen Sun | Pillar 2 (`2.1`) | zkLLM (`P2-02`) |
| Princeton Decentralized AI Lab & Sentient | Pramod Viswanath, Himanshu Tyagi | Pillar 4 (`4.2`, `4.3`) | OML (`P4-08`)、Fake Memories (`P4-10`) |
| Harvard EconCS Group | David C. Parkes, Rafael Frongillo, Victor Shnayder | Pillar 3 (`3.1`) | Correlated Agreement (`P3-01`) |
| EPFL Distributed Computing Lab (DCL) | Rachid Guerraoui, El Mahdi El Mhamdi | Pillar 4 (`4.1`) | Krum (`P4-01`) 拜占庭容错梯度聚合 |
| MIT HAN Lab & CSAIL | Song Han, Ligeng Zhu, Regina Barzilay, Tommi Jaakkola | Pillar 4 (`4.2`), DeSci | Deep Leakage from Gradients (`P4-05`)、DiffDock (`P5-07`) |
| Yandex / UW / HuggingFace 协作团队 | Tim Dettmers, Max Ryabinin, Alexander Borzunov | Pillar 1 (`1.2`) | SWARM (`P1-05`)、Petals (`P1-06`)、Hivemind |
| Google DeepMind Distributed & Security | Arthur Douillard, Matthew Jagielski, Nicholas Carlini | Pillar 1 (`1.1`), Pillar 4 (`4.1`) | DiLoCo (`P1-01`)、Web-Scale 投毒 (`P4-03`) |
| Prime Intellect Research | Sami Jaghouar, Johannes Hagemann, Jack Min Ong | Pillar 1 (`1.1`), Pillar 2 (`2.2`) | OpenDiLoCo (`P1-02`)、INTELLECT-1/2 (`P1-03`)、TOPLOC (`P5-09`) |
| Gensyn Research | Ben Fielding, Oğuzhan Ersoy, Jari Kolehmainen | Pillar 1 (`1.1`), Pillar 2 (`2.2`) | Verde & RepOps (`P2-08`)、NoLoCo (`P5-10`) |
| Pluralis Research | Alexander Long, Sameera Ramasinghe | Pillar 1 (`1.2`), Pillar 4 (`4.2`) | Subspace Networks (`P5-11`) |
| Nous Research | Jeffrey Quesnelle, Bowen Peng, Diederik P. Kingma | Pillar 1 (`1.1`) | DeMo (`P1-04`) 频域动量解耦 |
| Imperial College / HKUST & FLock.io | Yike Guo, Jiahao Sun, Elizabeth Lui, Zehua Cheng | Pillar 3 (`3.1`), Bittensor 实证 | Bittensor 实证 (`P5-02`)、DeAI SoK (`P4-12`)、AIArena (`P3-04`)、FLock (`P5-13`) |
| Allora Foundation / Allora Labs | Nicholas Emmons, J. M. Diederik Kruijssen | Pillar 3 (`3.3`) | Allora 白皮书 (`P3-10`)、去中心化在线学习与择优抽签 (`P5-12`) |
| Macrocosmos AI | Steffen Cruz, Will Squires | Bittensor 核心子网研究 | IOTA (`P5-03`) 与多个 Bittensor 基建子网 |
| Templar & Rayon Labs | Templar Team, Rayon Labs | Bittensor 训练与推理子网 | Covenant-72B (`P5-04`)、Chutes SN64 (`P5-05`) |
| USC INK Lab & Sahara AI | Xiang Ren et al. | Pillar 3 (`3.2`), 长周期 Agent | REALTALK (`P5-14`) 与数据/模型贡献归因研究 |
