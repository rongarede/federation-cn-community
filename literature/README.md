# 去中心化 AI 文献库

## 分布式训练与通信

| 编号 | 论文 | 说明 |
| :--- | :--- | :--- |
| `P1-01` | [DiLoCo: Distributed Low-Communication Training of Language Models](https://arxiv.org/abs/2311.08105) (2023) | 内层局部更新 $H=500$ 步 + 外层 Nesterov 动量，跨集群同步频率降约 500 倍 · [精读](./notes/2024-diloco-opendiloco.md) |
| `P1-02` | [OpenDiLoCo: An Open-Source Framework for Globally Distributed Low-Communication Training](https://arxiv.org/abs/2407.07852) (2024) | 跨洲公网开源复现 DiLoCo，Hivemind + FP16 伪梯度达 90%–95% 计算占比 · [精读](./notes/2024-diloco-opendiloco.md) |
| `P1-03` | [INTELLECT-1 Technical Report](https://arxiv.org/abs/2412.01152) (2024) / [INTELLECT-2: Decentralized RL](https://arxiv.org/abs/2505.07291) (2025) | 跨洲节点完成 10B 模型预训练，INTELLECT-2 扩展至异步分布式强化学习 · [精读](./notes/2024-intellect-1.md) |
| `P1-04` | [DeMo: Decoupled Momentum Optimization](https://arxiv.org/abs/2411.19870) (2024) | DCT 解耦动量并仅同步 `Top-k` 快变频域分量，压缩每步通信带宽 · [精读](./notes/2024-demo-decoupled-momentum.md) |
| `P1-05` | [SWARM Parallelism: Training Large Models Can Be Surprisingly Communication-Efficient](https://arxiv.org/abs/2301.11913) (2023) | 动态随机布线与自适应重平衡流水线，容忍低带宽抢占式节点高频掉线 · [精读](./notes/2023-swarm-parallelism.md) |
| `P1-06` | [Petals: Collaborative Inference and Fine-tuning of Large Models](https://arxiv.org/abs/2209.01188) (2023) | 跨公网消费级 GPU 分片托管百亿模型推理与微调，支持故障绕行 |
| `P1-07` | [LoRA: Low-Rank Adaptation of Large Language Models](https://arxiv.org/abs/2106.09685) (2022) | 冻结主干仅训低秩矩阵，跨网参数传输体积压缩数个数量级 |
| `P1-08` | [Decentralized Training of Foundation Models in Heterogeneous Environments](https://arxiv.org/abs/2206.01288) (2022) | 百兆公网异构环境下的拓扑感知流水线调度算法 |
| `P1-09` | [HexGen: Generative Inference of Large Language Model over Heterogeneous Environment](https://arxiv.org/abs/2311.11514) (2024) | 非对称张量与流水线混合并行切分，降低跨机房异构显卡推理尾延迟 |
| `P1-10` | [Ray: A Distributed Framework for Emerging AI Applications](https://arxiv.org/abs/1712.05889) (2018) | 统一无状态 Task 与有状态 Actor 调度及血统容错重建 |
| `P1-11` | [Speeding Up Distributed Machine Learning Using Codes](https://arxiv.org/abs/1512.02673) (2018) | 用 MDS 纠删码消除分布式矩阵计算中的长尾慢节点阻塞 |
| `P1-12` | [Efficient Large-Scale Language Model Training on GPU Clusters Using Megatron-LM](https://arxiv.org/abs/2104.04473) (2021) | 量化三维并行通信量与带宽门槛，界定公网张量并行的物理边界 |
| `P1-13` | [Overcoming the Communication-Performance Tradeoff in LLM Pretraining](https://arxiv.org/abs/2508.15706) (2025) | 跨集群 LLM 预训练中的通信频率与收敛性能权衡 |

## 可验证与机密计算

| 编号 | 论文 | 说明 |
| :--- | :--- | :--- |
| `P2-01` | [Scaling up Trustless DNN Inference with Zero-Knowledge Proofs](https://arxiv.org/abs/2210.08674) (2022/2024) | Halo2 查表电路编译器将 zk-SNARK 推至 ImageNet 视觉模型规模 |
| `P2-02` | [zkLLM: Zero Knowledge Proofs for Large Language Models](https://arxiv.org/abs/2404.16109) (2024) | `tlookup` 并行查表与 `zkAttn`，13B LLaMA 单次前向零知识证明压入 15 分钟 |
| `P2-03` | [ZEN: An Optimizing Compiler for Verifiable, Zero-Knowledge Neural Network Inferences](https://eprint.iacr.org/2021/087) (2021) | R1CS 友好定点量化与零权重跳过，缩减神经网络电路约束 |
| `P2-04` | [zkCNN: Zero Knowledge Proofs for Convolutional Neural Network Predictions and Accuracy](https://eprint.iacr.org/2021/673) (2021) | 基于 FFT 的和校验协议，卷积层零知识证明复杂度降至渐近线性 |
| `P2-05` | [Proof-of-Learning: Definitions and Practice](https://arxiv.org/abs/2103.05633) (2021) | 中间检查点抽检验证训练算力投入，降低 1–2 个数量级验证开销 |
| `P2-06` | ["Adversarial Examples" for Proof-of-Learning](https://arxiv.org/abs/2108.09454) (2022) | 宽松距离阈值的启发式 PoL 可被低成本对抗轨迹伪造 |
| `P2-07` | [opML: Optimistic Machine Learning on Blockchain](https://arxiv.org/abs/2401.17555) (2024) | 交互式二分欺诈证明引入 DNN 推理，常态零密码学开销、争议时链上裁决 |
| `P2-08` | [Verde: Verification via Refereed Delegation for Machine Learning Programs](https://arxiv.org/abs/2502.19405) (2025) | `RepOps` 消除跨型号 GPU 浮点非确定性，实现逐比特一致的二分委托验证 · [精读](./notes/2025-verde-repops-refereed-delegation.md) |
| `P2-09` | [Slalom: Fast, Verifiable and Private Execution of Neural Networks in Trusted Hardware](https://arxiv.org/abs/1806.03287) (2019) | 线性层随机盲化外包 GPU 并做 Freivalds 校验，非线性层留于 CPU TEE |
| `P2-10` | [Telekine: Secure Computing with Cloud GPUs](https://www.usenix.org/conference/nsdi20/presentation/hunt) (2020) | 云 GPU 调度时序侧信道泄露与固定速率调度流防御 |
| `P2-11` | [NVIDIA Confidential Computing](https://www.nvidia.com/en-us/data-center/solutions/confidential-computing/) (2023/2024) | Hopper H100 芯片级机密计算与远程证明 |
| `P2-12` | [opp/ai: Optimistic Privacy-Preserving AI on Blockchain](https://arxiv.org/abs/2402.15006) (2024) | 局部零知识隐私保护结合全局乐观欺诈证明 |

## 激励机制与评测

| 编号 | 论文 | 说明 |
| :--- | :--- | :--- |
| `P3-01` | [Informed Truthfulness in Multi-Task Peer Prediction](https://arxiv.org/abs/1603.03151) (2016) | 关联一致机制（CA），无真值多任务互评中诚实报告占优 · [精读](./notes/2016-informed-truthfulness-peer-prediction.md) |
| `P3-02` | [Crowdsourced Judgement Elicitation with Endogenous Proficiency](https://arxiv.org/abs/1303.0799) (2013) | 评估努力内生时，多任务同伴预测激励真实计算而非盲猜 |
| `P3-03` | [Bittensor Yuma Consensus](https://learnbittensor.org/concepts/scoring-rewards/yuma-consensus) / [OpenTensor BITs](https://github.com/opentensor/bits) (2024–2026) | Yuma 权重剪裁、Commit-Reveal、Liquid Alpha 与 Dynamic TAO 协议规范 |
| `P3-04` | [AIArena: A Blockchain-Based Decentralized AI Training Platform](https://arxiv.org/abs/2412.14566) (2024/2025) | 针对静态榜单污染设计的链上训练与盲测评测平台 |
| `P3-05` | [Data Shapley: Equitable Valuation of Data for Machine Learning](https://arxiv.org/abs/1904.02868) (2019) | Shapley 值用于训练数据定价及噪声/投毒样本识别 |
| `P3-06` | [Efficient Task-Specific Data Valuation for Nearest Neighbor Algorithms](https://arxiv.org/abs/1908.08619) (2019) | KNN-Shapley 将精确数据估值复杂度降至 $O(N \log N)$ |
| `P3-07` | [Mechanisms that Incentivize Data Sharing in Federated Learning](https://arxiv.org/abs/2207.04557) (2022) | 朴素模型共享诱发零贡献搭便车，精度分级回馈实现激励兼容 |
| `P3-08` | [Will we run out of data? Limits of LLM scaling based on human-generated data](https://arxiv.org/abs/2211.04325) (2024) | 估算高质量公开人类文本在 2026–2032 年逼近耗尽 |
| `P3-09` | [Logarithmic Market Scoring Rules for Modular Combinatorial Information Aggregation](https://doi.org/10.5750/jpm.v1i1.417) (2007) | 对数市场评分规则（LMSR），稀疏流动性下的有界损失自动做市 |
| `P3-10` | [Allora: a Self-Improving, Decentralized Machine Intelligence Network](https://www.allora.network/research/allora-a-self-improving-decentralized-machine-intelligence-network) (2024) | 解耦推理生成与上下文损失预测，按后悔值最小化动态加权集成 |
| `P3-11` | [Crypto Wash Trading](https://arxiv.org/abs/2108.10984) (2023) / [How Agentic Is Agentic Commerce? (x402 Measurement)](https://arxiv.org/abs/2607.12575) (2026) | 链上市场与 x402 智能体商业流量中的内部循环刷量实证识别 |
| `P3-12` | [Can LLMs Help Decentralized Dispute Arbitration? A Case Study of UMA-Resolved Markets on Polymarket](https://arxiv.org/abs/2604.15674) (2026) | LLM 在 UMA / Polymarket 争议裁决中的准确率边界与上下文操纵风险 |

## 对抗鲁棒性与 Agent 安全

| 编号 | 论文 | 说明 |
| :--- | :--- | :--- |
| `P4-01` | [Machine Learning with Adversaries: Byzantine Tolerant Gradient Descent (Krum)](https://arxiv.org/abs/1703.02757) (2017) | 单个拜占庭节点即可破坏均值梯度聚合，基于局部距离选择的 Krum 聚合器 |
| `P4-02` | [Local Model Poisoning Attacks to Byzantine-Robust Federated Learning](https://arxiv.org/abs/1911.11815) (2020) | 已知聚合规则下构造自适应扰动梯度突破 Krum / Trimmed Mean |
| `P4-03` | [Poisoning Web-Scale Training Datasets is Practical](https://arxiv.org/abs/2302.10149) (2024) | Split-View 与过期域名低成本篡改公网语料快照 |
| `P4-04` | [AI models collapse when trained on recursively generated data](https://www.nature.com/articles/s41586-024-07566-y) (2024; [arXiv](https://arxiv.org/abs/2305.17493)) | 递归混入未甄别合成语料导致分布尾部不可逆退化（模型坍塌） |
| `P4-05` | [Deep Leakage from Gradients](https://arxiv.org/abs/1906.08935) (2019) | 明文共享梯度可被反演还原原始训练图像与文本 |
| `P4-06` | [Membership Inference Attacks against Machine Learning Models](https://arxiv.org/abs/1610.05820) (2017) | 仅凭黑盒 API 输出置信度判定特定样本是否参与过训练 |
| `P4-07` | [Turning Your Weakness Into a Strength: Watermarking Deep Neural Networks by Backdooring](https://arxiv.org/abs/1802.04633) (2018) | 密码学承诺结合后门触发器集实现黑盒模型版权归属举证 |
| `P4-08` | [OML: A Primitive for Reconciling Open Access with Owner Control in AI Model Distribution](https://arxiv.org/abs/2411.03887) (2024) | 密码学模型指纹结合质押罚没，约束开源分发权重的授权调用 |
| `P4-09` | [Not what you've signed up for: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection](https://arxiv.org/abs/2302.12173) (2023) | 外部检索数据劫持大模型工具调用的间接提示词注入攻击 |
| `P4-10` | [Real AI Agents with Fake Memories: Fatal Context Manipulation Attacks on Web3 Agents](https://arxiv.org/abs/2503.16248) (2025) | 跨会话上下文与长期记忆投毒诱导 Web3 Agent 签署恶意链上交易 |
| `P4-11` | [When HTTP 402 Meets the Blockchain: Risks on Emerging x402 Payments](https://arxiv.org/abs/2607.19545) (2026) | HTTP 402 链上微支付 x402 的重放、报价调包与原子性断裂风险 |
| `P4-12` | [SoK: Blockchain-Based Decentralized AI (DeAI)](https://arxiv.org/abs/2411.17461) (2024/2026) / [SoK: Security and Privacy of AI Agents for Blockchain](https://arxiv.org/abs/2509.07131) (2025) | 区块链去中心化 AI 与链上 Agent 安全隐私威胁模型综述 |
| `P4-13` | [SoK: A Systematic Bidirectional Literature Review of AI & DLT Convergence](https://arxiv.org/abs/2605.10515) (2026) | AI 与分布式账本双向融合文献综述 |
| `P4-14` | [SoK: Decentralized Agent Economic Infrastructure](https://arxiv.org/abs/2610.01756) (2026) | 链上 Agent 身份登记、微支付与声誉清结算基础设施综述 |

## 平台与子网

| 编号 | 论文或代码 | 说明 |
| :--- | :--- | :--- |
| `P5-01` | [BitTensor: A Peer-to-Peer Intelligence Market](https://arxiv.org/abs/2003.03917) (2020) / [Official Whitepaper](https://bittensor.com/whitepaper) | 对等智能市场架构与抗少数共谋激励剪裁机制（Yuma 共识原型） |
| `P5-02` | [Bittensor Protocol: The Bitcoin in Decentralized Artificial Intelligence? A Critical and Empirical Analysis](https://arxiv.org/abs/2507.02951) (2025) | Bittensor 链上质押集中度、奖励分布与权重复制搭便车实证 · [精读](./notes/2025-lui-bittensor-empirical.md) |
| `P5-03` | [Incentivised Orchestrated Training Architecture (IOTA)](https://arxiv.org/abs/2507.17766) (2025) / [Code](https://github.com/macrocosm-os/iota) | Bittensor SN9：SWARM 流水线切片、激活压缩、蝶形规约与边际贡献评估 |
| `P5-04` | [Covenant-72B: Pre-Training a 72B LLM with Trustless Peers Over-the-Internet](https://arxiv.org/abs/2603.08163) (2026) / [Code](https://github.com/one-covenant/templar) | Bittensor SN3：无许可公网节点从零预训练 72B 稠密大模型 |
| `P5-05` | [Chutes Serverless AI](https://github.com/rayonlabs/chutes) / [chutes-miner](https://github.com/chutesai/chutes-miner) | Bittensor SN64：无服务器模型推理调度、吞吐计量与抽检实现 |
| `P5-06` | [Synth Subnet](https://github.com/synthdataco/synth-subnet) / [Strictly Proper Scoring Rules](https://sites.stat.washington.edu/raftery/Research/PDF/Gneiting2007jasa.pdf) (2007) | Bittensor SN50：用 CRPS 严格恰当评分规则评估多路径概率预测分布 |
| `P5-07` | [DiffDock: Diffusion Steps, Twists, and Turns for Molecular Docking](https://arxiv.org/abs/2210.01776) (2023) | 扩散模型分子盲对接，被 Bittensor DeSci 子网用于蛋白质构象寻优 |
| `P5-08` | [π0: A Vision-Language-Action Flow Model for General Robot Control](https://arxiv.org/abs/2410.24164) (2024) / [OpenRoboto](https://github.com/openroboto-ai) / [Affine](https://github.com/AffineFoundation/affine) | Bittensor SN80 具身机器人 VLA 管线与 SN120 强化学习推理轨迹激励 |
| `P5-09` | [TOPLOC: A Locality Sensitive Hashing Scheme for Trustless Verifiable Inference](https://arxiv.org/abs/2501.16007) (2025) | Prime Intellect：局部敏感哈希与多项式编码低开销检出推理权重/精度篡改 · [精读](./notes/2025-toploc-verifiable-inference.md) |
| `P5-10` | [NoLoCo: No-all-reduce Low Communication Training Method for Large Models](https://arxiv.org/abs/2506.10911) (2025) | Gensyn：双层优化结合流言传播消除全局阻塞式 `All-Reduce` |
| `P5-11` | [Subspace Networks: Scaling Decentralized Training with Communication-Efficient Model Parallelism](https://arxiv.org/abs/2506.01260) (2025) | Pluralis：层间激活与梯度约束于低维子空间，压缩带宽并防单点提取完整权重 |
| `P5-12` | [Optimizing Decentralized Online Learning](https://arxiv.org/abs/2501.16519) (2025) / [Merit-Based Sortition](https://arxiv.org/abs/2411.07302) (2024) | Allora：上下文损失预测、后悔值最小化动态加权与抗女巫择优抽签 |
| `P5-13` | [Scaling Decentralized Learning with FLock](https://arxiv.org/abs/2507.15349) (2025) / [FLock](https://arxiv.org/abs/2211.04344) (2022) | FLock.io：链上随机委员会验证结合参数高效微调抵御局部梯度投毒 |
| `P5-14` | [REALTALK: A 21-Day Real-World Dataset for Long-Term Conversation](https://arxiv.org/abs/2502.13270) (2025) | Sahara AI / USC：21 天真实长周期对话基准与长期记忆评测 |
