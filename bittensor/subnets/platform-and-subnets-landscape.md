# DeAI 平台与子网微观研究全景：Bittensor 六大子网赛道 vs. 非 Bittensor 十大平台硬核成果深度拆解

> **文档信息**：社区原创跨平台与子网微观机制拆解｜撰写日期：`2026-11-03`｜引用核验：`2026-12-15`。
> **研究边界**：本文聚焦 Bittensor 核心子网与独立 DeAI 平台的激励机制、验证算法与工程对比，不涉及代币交易指导、投资推荐或收益测算。

> **BLUF（核心结论先行）**
> 1. **两大技术路线的根本分野（Incentive Darwinism vs. Cryptographic & Operator Determinism）**：
>    - **Bittensor 子网生态（128 个子网）** 本质上是**「商品化智能的达尔文激励竞赛场」**：协议层通过 Yuma 共识与 dTAO 提供统一的评分聚合与流动性分发，而各个子网研究的核心是如何把不同垂直领域的 AI 任务（预训练、强化学习推理、Serverless 推理、SWE 修 Bug、量化蒙特卡洛路径、具身机器人、蛋白质折叠）转化为**「验证成本极低（Asymmetric Verification）且抗女巫作弊（Proper Scoring / Red-Teaming）」的链下评估函数**。
>    - **非 Bittensor 十大独立 DeAI 平台**（Prime Intellect、Gensyn、Pluralis、Nous、Sentient、FLock、Allora、ORA、EZKL/Lagrange、Sahara/Vana）则拒绝依赖粗糙的主观打分，直接从**底层分布式优化器、CUDA 逐比特确定性算子、局部敏感哈希（LSH）、低维子空间压缩与密码学指纹/零知识证明**入手，致力于在数学和系统层消除信任假设。
> 2. **2024–2026 双边最硬核的实证里程碑对照**：
>    - *大模型预训练与 RL*：Bittensor **SN3 (Templar)** 在无中心机房下训出 **72.7B 参数模型 `Covenant-72B`（MMLU 67.1）**，**SN9 (IOTA)** 用 SWARM 流水线训出 14B 模型；而外部独立协议 **Prime Intellect** 训出跨三洲的 **10B 基座 `INTELLECT-1`** 与 **32B 强化学习推理模型 `INTELLECT-2`**，并发明了将推理验真显存开销降低 $1000\times$ 的 **`TOPLOC`** 协议。
>    - *确定性验证与防白嫖*：Bittensor **SN64 (Chutes)** 靠 **Token `Logprobs` 对数概率抽检 + H100 TEE** 支撑日均百亿级 Token 真实调用；而外部独立协议 **Gensyn** 推出 **`RepOps` + `Verde`** 彻底消灭跨型号 GPU 浮点非确定性，**Pluralis** 推出 **`Subspace Networks`** 让单节点物理上无法提取偷走完整模型权重，**Sentient** 推出 **`OML` 密码学后门指纹** 实现开源权重模型的链上质押追责。

---

## 第 1 章 范式总纲：Bittensor「主观竞赛市场」vs. 非 Bittensor「确定性协议」架构分野

### 1.1 为什么 DeAI 演进出了两套完全不同的研究范式？

在去中心化环境中生产或调用 AI，永远面临两个核心问题：
1. **协同问题（Coordination）**：怎么把散落在全球的算力、数据和算法组织起来完成同一个任务？
2. **验真问题（Verification）**：怎么防止矿工偷懒（提交随机噪声、用 INT4 小模型冒充 FP16 大模型、或抄袭他人成果）？

围绕这两个问题，**Bittensor 子网**与**非 Bittensor 独立平台**给出了截然不同的底层回答：

```
                        DeAI 两大工程与学术研究范式分野
                                       │
       ┌───────────────────────────────┴───────────────────────────────┐
       ▼                                                               ▼
【范式 A：Bittensor 子网生态】                                  【范式 B：非 Bittensor 独立平台】
 "激励工程与黑盒结果竞赛 (Incentive-First)"                      "算子确定性与白盒密码学协议 (Protocol-First)"
 ──────────────────────────────────────────                      ──────────────────────────────────────────
 • 核心哲学：不管矿工内部用什么硬件或模型，                      • 核心哲学：不相信主观打分委员会，从优化器、
   只要在验证者的黑盒抽检/红蓝对抗中拿到高分，                     CUDA 算子与密码学上强制保证计算不可伪造、
   就按 Yuma 共识 + dTAO 获得排放。                                权重不可窃取。
 • 验证手段：                                                    • 验证手段：
   - 合成探针抽检 (Logprobs / Loss Reduction)                      - 局部敏感哈希激活承诺 (Prime Intellect TOPLOC)
   - 恰当评分规则 (SN50 CRPS 概率路径积分)                         - 逐比特可复现算子 + 二分裁判 (Gensyn RepOps/Verde)
   - 沙箱盲测容器 (SN62 SWE-bench / SN120 Affine)                  - 零知识算术电路 (EZKL / Lagrange DeepProve)
   - 生成对抗红蓝博弈 (SN34 BitMind 深伪检测)                      - 密码学后门水印 + 质押探测 (Sentient OML)
 • 核心优势：极度灵活，任何 AI 新方向（如具身                    • 核心优势：理论严密，无惧验证者共谋或权重抄袭，
   智能 VLA、药物筛选）两周内即可拉起一个子网。                    产出真正属于协议的完整底座大模型。
 • 致命软肋：受制于古德哈特定律（矿工针对验证                    • 致命软肋：单任务专用协议开发周期长达 1~2 年，
   集过拟合刷分）与验证者权重复制（Weight Copying）。              且密码学/子空间约束带来额外的系统设计复杂度。
```

### 1.2 全栈研究版图對位总表（Bittensor 子网 vs. 非 Bittensor 平台）

| 核心技术战场 | Bittensor 生态代表子网（Netuid 与团队） | 非 Bittensor 外部独立代表平台 | 双边核心研究论文 / 技术原语对照 |
| :--- | :--- | :--- | :--- |
| **战场 1：跨广域网大模型预训练** | • **SN3 Templar** (τemplar)<br>• **SN9 IOTA** (Macrocosmos) | • **Prime Intellect**<br>• **Gensyn**<br>• **Pluralis Research**<br>• **Nous Research (Psyche)** | SN9 `IOTA` `[P5-03]` & SN3 `Covenant-72B` `[P5-04]`<br>**vs.**<br>Prime `OpenDiLoCo` `[P1-02]`、Gensyn `NoLoCo` `[P5-10]`、Pluralis `Subspace Networks` `[P5-11]`、Nous `DeMo` `[P1-04]` |
| **战场 2：强化学习后训练（RLVR）与微调** | • **SN120 Affine** (Reason Mining)<br>• **SN56 Gradients** (Rayon)<br>• **SN37 Fine-Tuning** | • **Prime Intellect** (`INTELLECT-2`)<br>• **Gensyn** (`RL Swarm`)<br>• **FLock.io** | SN120 隐藏门控推理轨迹挖矿 `[P5-08]`<br>**vs.**<br>Prime `INTELLECT-2` + `TOPLOC` `[P1-03, P5-09]`、FLock 70B 联邦微调 `[P5-13]` |
| **战场 3：可验证推理与算力验真** | • **SN64 Chutes** (Rayon Labs)<br>• **SN19 Nineteen**<br>• **SN4 Targon** (Manifold)<br>• **SN2 Omron** (zkML) | • **Gensyn** (`Verde`)<br>• **ORA Protocol** (`opML`)<br>• **EZKL & Lagrange**<br>• **Ritual & Phala** | SN64/SN19 `Logprobs` 分布距离抽检 + H100 TEE `[P5-05]`<br>**vs.**<br>Gensyn `Verde + RepOps` `[P2-08]`、ORA `opML` `[P2-07]`、Waterloo/Lagrange `zkLLM` `[P2-02]` |
| **战场 4：主观评测、预测博弈与模型聚合** | • **Bittensor Yuma Consensus**<br>• **SN50 Synth** (Mode)<br>• **SN8 Taoshi** (PTN) | • **Allora Network**<br>• **FLock AI Arena** | Bittensor `Yuma Consensus` `[P3-03]` & SN50 `CRPS` 蒙特卡洛路径评分 `[P5-06]`<br>**vs.**<br>Allora 上下文损失预测与后悔值最小化 `[P5-12]`、FLock `AIArena` `[P3-04]` |
| **战场 5：模型产权保护、数据归因与 Agent 安全** | • **SN13 Data Universe**<br>• **SN34 BitMind** (深伪对抗)<br>• **SN62 Ridges** (SWE Agent) | • **Sentient** (Princeton)<br>• **Pluralis Research**<br>• **Sahara AI & Vana** | SN34 生成对抗红蓝网络与 SN13 动态回源抽样<br>**vs.**<br>Sentient `OML` 密码学指纹 `[P4-08]` & `Fake Memories` `[P4-10]`、Sahara `REALTALK` `[P5-14]` |

---

## 第 2 章 Bittensor 六大子网赛道微观研究与实证成果全解

> 本章深入 Bittensor 内部，按 **6 大具体功能赛道** 逐一拆解各头部子网的**微观科学问题、验证与打分数学机制、已交付的论文/模型/基准实测成果，以及未解的作弊攻防瓶颈**。

---

### 2.1 赛道一：分布式大模型预训练与强化学习推理（SN3 Templar / SN9 IOTA / SN120 Affine / SN56 Gradients）

#### (1) 核心微观科学问题
在 Bittensor 早期的预训练子网设计中，验证者只做一件事：下载矿工上传到 HuggingFace 的完整模型权重，在随机抽取的验证集网页上计算交叉熵损失（Cross-Entropy Loss），谁的 Loss 低谁拿走绝大部分排放。  
学术与工程复盘（Macrocosmos `[P5-03]`；Lui & Sun `[P5-02]`）发现这种朴素设计引发了三大灾难：
1. **单卡显存封顶**：每个矿工必须自己独立训练整个模型，导致全网模型参数量长期卡死在 $1\text{B}\sim 7\text{B}$；
2. **「赢家通吃」与权重抄袭（Model Plagiarism）**：排名第 2 的矿工与其自己耗电训练，不如直接下载排名第 1 矿工公开的权重，加极微小的学习率微调几步或注入噪声抢先提交；
3. **跨网带宽墙**：若想让多个矿工合训一个 70B 大模型，如何在无 InfiniBand 的公网环境下分配每一步的梯度/激活值贡献并防作弊？

#### (2) 验证与评分数学机制演进
针对上述痛点，该赛道演化出三套截然不同的微观验证机制：

- **机制 A：SN9（IOTA）的「SWARM 流水线分片 + 蝶形规约 + 激活哈希抽检」`[P5-03]`**
  - **架构切分**：将单个大模型按深度切分为 $S$ 个连续的层阶段（Layer Stages，$s_1, s_2, \dots, s_S$），不同矿工负责托管不同阶段（甚至消费级显卡可通过 `Train at Home` 接入）。
  - **前向/反向流式传输**：前向传播时，阶段 $s_k$ 的矿工计算输出激活值张量 $A_k$，附上基于 **`BLAKE3`** 的密码学哈希承诺并流式传给阶段 $s_{k+1}$；参数同步时采用**改进型蝶形全规约（Modified Butterfly All-Reduce）**与共享对象存储（S3 Buckets）缓冲。
  - **防作弊抽检**：验证者不再给「单一完整模型」打分，而是随机抽取矿工提交的激活值与反向梯度切片重算比对，按**真实有效吞吐量（Valid Throughput）× 哈希完整性**成比例发放激励，彻底消灭了「单矿工囤积模型赢家通吃」。
- **机制 B：SN3（Templar）的「跨集群低通信同步（`CCLoco` / `DeMo`）+ 时间戳先发损失下降率评分」`[P5-04]`**
  - **通信压缩**：矿工在本地执行多步更新后，利用类似 `DeMo` `[P1-04]` 的离散余弦变换（DCT）频域稀疏化或 `CCLoco` 压缩伪梯度上传。
  - **时间戳防抄袭（Timestamp Advantage $\epsilon_{\text{decay}}$）**：若矿工 B 提交的权重与矿工 A 高度相似，验证者仅当矿工 B 的交叉熵 Loss 比早提交的矿工 A 低出显著阈值 $\Delta L > \epsilon$ 时才判定矿工 B 有效，否则判定为抄袭归零。
- **机制 C：SN120（Affine）的「推理轨迹挖矿（Reason Mining）+ 隐藏门控单步验证」`[P5-08]`**
  - **为什么转向 RL 推理挖矿？** 训练推理模型（如 o1 / DeepSeek-R1）最耗算力的环节不是反向传播，而是**在数万道编程/数学/逻辑题上做自回归采样生成思维链轨迹（Rollouts）并由编译器/形式化验证器打奖励分**——这一过程 **100% 无需节点间高频通信**！
  - **验证机制**：矿工上传打包好的 `(Prompts, Rollouts, Rewards)` 批次文件，验证者将其加载进基座模型执行单步策略梯度更新（Step-Training），并在未公开的**隐藏验证门控集（Held-out Validation Gates，涵盖代码合成与程序归纳 Program Abduction）**上测量准确率净增益 $\Delta \text{Acc}$。

#### (3) 已交付的代表性研究结果与实测指标
- **成果 1（SN3 Templar 训出 `Covenant-72B`）`[P5-04]`**：Templar 成功协调全球无许可节点完成了 **727 亿参数（72.7B）大模型 `Covenant-72B`** 的从零预训练，在权威学术基准 **MMLU 上取得 67.1 分**，成为 Bittensor 历史上参数规模最大、性能最强的去中心化预训练实证模型。
- **成果 2（SN9 Macrocosmos 发表 `IOTA` 论文并训出 1B~14B 系列模型）`[P5-03]`**：发表技术论文 `arXiv:2507.17766`，实证在异构节点上训出 700M 至 14B 模型，在 `FineWeb-EDU2` 语料上的收敛困惑度超越中心化训练的 GPT-2 与 Falcon-7B，并正在推进 15B~100B 连续残差流架构。
- **成果 3（SN120 Affine 与 SN56 Gradients）`[P5-05, P5-08]`**：SN120 Affine 跑通去中心化推理强化学习（Reason Mining）闭环；Rayon Labs 旗下的 SN56 Gradients 则打通了全自动 SFT/DPO 微调托管平台（占全网约 `6.66%` 排放份额）。

#### (4) 已知作弊向量与工程瓶颈
- **训练检查点过拟合与词表污染**：在基于验证集 Loss 的评估中，恶意矿工仍可尝试探测验证者抽样的时间窗口，将最新抓取的网页优先塞入小批次进行针对性微调；
- **IOTA 跨网流水线气泡延迟**：当某个阶段分片的矿工上行带宽突发抖动时，仍会拖慢整条流水线的微批次流转效率。

---

### 2.2 赛道二：低延迟可验证推理与 Serverless 算力（SN64 Chutes / SN19 Nineteen / SN4 Targon / SN51 Lium）

#### (1) 核心微观科学问题
当外部 Web2 开发者通过 API 网关（如 OpenRouter）调用去中心化推理子网时，面临最严苛的「**不可能三角：低价格 vs. 毫秒级首字延迟（TTFT） vs. 零开销防降级验真**」。  
如果使用纯密码学 `zkLLM` `[P2-02]`，证明单次前向推理需要 15 分钟，用户早已关闭网页；但如果完全不验证，理性矿工必然将 `Llama-3.1-405B (FP16)` 偷偷替换为 `Llama-3.1-70B (INT4)` 甚至 `8B` 模型以赚取 10 倍算力差价。  
**微观研究问题**：如何在 **$<10\text{ ms}$ 额外延迟开销** 下，以极高统计置信度抓出矿工的「模型调包」与「偷降量化精度」行为？

#### (2) 验证与评分数学机制（对数概率指纹抽检 + 硬件 TEE）
以目前全网排放占比第一的 **SN64 Chutes（~14.39% 排放）** 与 **SN19 Nineteen（~2.71% 排放）** `[P5-05]` 为代表，研究并落地了**「双层轻量级验真机制」**：

1. **第一层：固定随机种子下的 Token 对数概率分布指纹抽检（Deterministic Logprobs Spot-checking）**
   - 当矿工执行自回归生成 $y_1, y_2, \dots, y_T$ 时，协议要求矿工不仅返回文本字符串，还必须同步返回每个位置 $t$ 的 **Top-$k$ 词表对数几率向量 $\mathbf{z}_t = \log P_{\theta}(v \mid y_{<t}) \in \mathbb{R}^k$**。
   - 验证者以极小抽样率 $\rho \in [1\%, 5\%]$ 随机挑中某次请求（或混入与真实流量不可区分的合成探测请求），在本地标准参考显卡上仅做 **1 次并行 Prefill 前向传播**（无需串行自回归生成！因为输出序列 $y_{1:T}$ 已知，1 次矩阵乘法即可算出全部 $T$ 个位置的参考对数概率 $\mathbf{z}_t^{\text{ref}}$），计算分布距离：
     $$D_{\text{verify}} = \frac{1}{T}\sum_{t=1}^T \left\| \mathbf{z}_t^{\text{miner}} - \mathbf{z}_t^{\text{ref}} \right\|_2 \le \tau_{\text{hw}}$$
   - **数学妙处**：第一，把验证者的计算复杂度从 $O(T)$ 次串行访存压缩为 **1 次高并行矩阵乘法**（仅耗时数十毫秒）；第二，任何偷换小模型或将 FP16 偷降为 INT4 的行为，都会使 Top-$k$ 次优词的对数概率发生数量级偏移（$D_{\text{verify}} \gg \tau_{\text{hw}}$），一抓一个准！
2. **第二层：7 天滑动窗口服务质量综合评分（Sliding-Window QoS Scoring）**
   - Chutes 采用 7 天滑动窗口计算矿工激励：
     $$S_j = 0.55 \cdot \widetilde{\text{Throughput}}_j + 0.20 \cdot \widetilde{\text{TTFT}}^{-1}_j + 0.20 \cdot \widetilde{\text{Uptime}}_j + 0.05 \cdot \text{Bounty}_j$$
   - 结合 **SN4 (Targon)** 引入的 **NVIDIA H100 TEE** `[P2-11]` 芯片级远程证明，为企业级客户提供硬件级机密性背书。

#### (3) 已交付的代表性研究结果与实测指标
- **成本与吞吐实证 `[P5-05]`**：依托代币排放补贴抵消矿工固定硬件成本，SN64 Chutes 提供的 Serverless GPU 推理报价仅为同等商业云公允价格的 **50%~60%**；在完全公开透明的第三方路由市场 **OpenRouter** 上，实测可独立核验的日均吞吐量达 **68 亿~420 亿 Tokens/天**（官方自报全渠道峰值达 1,200 亿~1,600 亿 Tokens/天），服务超 50 款开源大模型。
- **真实外部现金流（ARR）核查 `[P5-05]`**：据 Pine Analytics 与 Own Your Mind 2026 年独立审计，Chutes 产生的年化真实外部客户收入约为 **110 万~560 万美元**，位列 Bittensor 全生态商业造血能力榜首。

#### (4) 已知作弊向量与工程瓶颈
- **补贴依赖症（Subsidy Dependency）**：尽管 Chutes 拥有数百万美元年化真实收入，但 Rayon Labs 三大子网每年捕获的 TAO 增发补贴价值高达数千万美元（占全网 ~23.7%），外部收入尚不足以完全覆盖代币通胀抛压；
- **跨显卡架构的良性浮点容忍门限漏洞**：由于不同显卡（如 A100 vs H100）存在 IEEE 754 浮点误差，阈值 $\tau_{\text{hw}}$ 不能设为 0，高水平矿工仍可尝试研究在 $\tau_{\text{hw}}$ 包络线边缘做极轻微的 KV-Cache 稀疏裁剪以节省显存。

---

### 2.3 赛道三：代码智能、SWE Agent 与红蓝对抗博弈（SN62 Ridges / SN34 BitMind / SN2 Omron）

#### (1) 核心微观科学问题
对于复杂的**多步工具调用任务（如自主阅读整个代码库并修好 GitHub Issue）**或**动态对抗任务（如检测最新 AI 生成的 Deepfake 人脸）**，既没有简单的对数概率公式，任何固定测试集也会在公开 48 小时内被矿工背诵刷满 100 分。  
**微观研究问题**：如何构建一套**「测试题库每日自动演化、环境完全沙箱隔离、甚至由另一群矿工自动出题攻击」**的自博弈评测系统？

#### (2) 验证与评分数学机制
- **SN62（Ridges — 自主软件工程 SWE Agent 子网）的「动态隐藏沙箱容器盲测」**：
  - **输入与输出**：矿工提交的不是单一 LLM，而是打包好的 **Agent 推理工作流镜像/脚手架**（含 AST 代码解析、文件定位、补丁生成与测试回滚逻辑）。
  - **动态盲测机制**：验证者从真实开源代码库（对齐 **SWE-bench** 范式）实时拉取最新尚未进入任何大模型预训练语料的真实 Bug Issues 与配套 PR 单元测试，在完全断网隔离的 Docker 沙箱中运行矿工 Agent 生成 `git diff` 补丁，按**单元测试一次通过率（Resolved Rate / Pass@1）、回归测试零破坏率及 Token 消耗效率**综合赋权。
- **SN34（BitMind — 深伪检测子网）的「链上生成对抗网络（GAN-Subnet）」**：
  - **双角色红蓝博弈**：子网内部将矿工拆分为两个敌对阵营——**红队生成矿工（Generator Miners）** 与 **蓝队判别矿工（Discriminator Miners）**。
  - **激励耦合方程**：验证者同时向蓝队发送「真实人类图像/视频 + 红队矿工用最新扩散模型（Flux / Kling / Sora 衍生架构）实时合成的伪造样本」。若蓝队分类器被红队骗过（False Negative），红队得分、蓝队扣分；若蓝队精准识破且对真实图像零误报（高 AUC-ROC），蓝队得分。这在区块链上实现了一个**永不停止进化的物理级 GAN**。
- **SN2（Omron by Inference Labs — zkML 可验证智能体子网）**：
  - 将 EZKL / Halo2 零知识证明引入链上清算与再质押（Restaking）智能体策略，验证者只给附带有效简洁密码学证明（Valid ZK Proof）且策略收益最优的矿工发放排放。

#### (3) 已交付的代表性研究结果与实测指标
- **SN62 Ridges**：成功跑通模型无关（Model-Agnostic）的去中心化软件工程 Agent 竞技场，证明通过激励矿工优化 Agent 脚手架（Scaffolding & Context Retrieval），可使开源模型在 **SWE-bench** 类真实仓库修复任务上的表现逼近闭源商业前沿模型。
- **SN34 BitMind**：通过红蓝矿工持续对抗，使其深伪检测分类器在新兴扩散模型伪造数据集上的泛化准确率大幅超越静态学术基准，并已交付面向消费级与企业端的浏览器实时检测插件与 API。

#### (4) 已知作弊向量与工程瓶颈
- **沙箱执行成本高昂**：验证者为几十个矿工 Agent 分别拉起完整的编译与单元测试 Docker 容器，消耗大量 CPU/内存与时间，限制了每个 Epoch 可测试的 Issue 样本数量；
- **红蓝矿工私下合谋（Generator-Discriminator Collusion）**：在红蓝对抗子网中，若同一实体同时控制红队和蓝队矿工，可在生成图像角落埋入只有自家蓝队检测器认识的隐蔽像素水印（Steganographic Shortcut），需验证者对生成图像施加随机裁剪/有损压缩清洗以破坏暗桩。

---

### 2.4 赛道四：量化金融信号与蒙特卡洛全概率路径（SN50 Synth / SN8 Taoshi / SN6 Infinite Games）

#### (1) 核心微观科学问题
在去中心化金融预测子网中，如果验证者只要求矿工预测一个标量值 $\hat{y}_{t+1}$（例如「预测 24 小时后 BTC 的价格」），并按绝对误差 $|\hat{y} - y|$ 排名奖励前几名，根据博弈论（见前文 `OP-08`），理性的攻击者根本不需要懂金融建模——他只需注册 $64$ 个女巫矿工账号，分别均匀押注从 $\$50,000$ 到 $\$100,000$ 的所有区间，无论市场怎么走，必有一个女巫账号以接近 $0$ 误差夺冠并拿走超额奖金！  
**微观研究问题**：如何设计一种数学评分函数，不仅迫使矿工输出**完整的未来价格概率分布与时间序列路径**，而且在数学上严格保证**「拆多账号赌极端值」的期望收益必为负或严格劣于诚实报告真实概率分布**？

#### (2) 验证与评分数学机制（`CRPS` 连续分级概率评分 + 最大回撤硬淘汰）
- **SN50（Synth，由 Mode Network 打造）的「蒙特卡洛路径 + `CRPS` 严格恰当评分规则」`[P5-06]`**：
  - **任务定义**：矿工每次必须针对加密资产（BTC/ETH/SOL）、美股或大宗商品，运行数千次随机微分方程/神经网络蒙特卡洛模拟，提交未来 $T$ 个时间步的 **上千条合成价格轨迹集合（构成经验累积分布函数 $F_t(x)$）**。
  - **核心数学武器（Continuous Ranked Probability Score, CRPS）**：当真实价格 $y_t$ 揭晓后，验证者按 Gneiting & Raftery (`JASA 2007` `[P5-06]`) 确立的 **CRPS 积分** 对矿工预测分布 $F_t$ 打分：
    $$\text{CRPS}(F_t, y_t) = \int_{-\infty}^{\infty} \Big( F_t(x) - \mathbb{I}(x \ge y_t) \Big)^2 dx = \mathbb{E}_{F_t}|X - y_t| - \frac{1}{2}\mathbb{E}_{F_t}|X - X'|$$
    其中 $X, X'$ 是从矿工提交的分布 $F_t$ 中独立抽样的两条路径。
  - **为什么 `CRPS` 彻底消灭了女巫赌大小？** 注意公式右侧第一项惩罚「均值离真实价格太远」，第二项奖励「分布具有合理的集中度（锐度 Sharpness）」。如果矿工拆号去押单点脉冲分布（$\mathbb{E}|X-X'|=0$），一旦偏离真实值将遭受两倍于平滑分布的惩罚；由于 CRPS 是**严格恰当评分规则（Strictly Proper Scoring Rule）**，在多时间步滑动积分下，唯有輸出与真实市场波动率完全校准（Well-Calibrated）的概率分布才能最大化期望得分！
- **SN8（Taoshi / PTN 自营量化交易网络）的「风控硬淘汰 + 风险调整收益评分」`[P5-01]`**：
  - 引入对冲基金级的**日内/最大累计回撤红线（Max Drawdown Limit，如回撤超阈值直接注销 UID 没收注册费）**，结合夏普比率（Sharpe Ratio）、卡尔玛比率（Calmar Ratio）与持仓时间惩罚，过滤高倍杠杆赌徒。

#### (3) 已交付的代表性研究结果与实测指标
- **SN50 Synth**：构建了链上最高精度的实时合成概率路径预言机，其输出的波动率锥与尾部风险分布已直接接入 Mode Network 生态的去中心化期权定价、永续合约动态资金费率与借贷清算风控引擎。
- **SN8 Taoshi**：跑通了从「矿工生成多资产多空信号 $\rightarrow$ 验证者回测风控筛选 $\rightarrow$ 打包为机构/零售量化订阅 API 与实盘跟单金库」的商业闭环，是 Bittensor 生态早期验证外部法币/稳定币收入（$\gamma$）的标杆案例。

#### (4) 已知作弊向量与工程瓶颈
- **延迟抢跑（Latency Arbitrage）**：在短周期预测中，矿工可通过接入超低延迟中心化交易所（Binance/Coinbase）极速行情源，在验证者提交截止窗口的最后几毫秒卡点抢跑提交。

---

### 2.5 赛道五：具身智能（Robotics）与去中心化科学计算 DeSci（SN80 OpenRoboto / SN25 Mainframe / SN68 NOVA）

#### (1) 核心微观科学问题
具身智能（人形机器人/机械臂控制）与生物医药研发（蛋白质折叠/新药靶点筛选）是 AI 最具现实价值的星辰大海，但分别被两大物理瓶颈卡死：
1. **具身智能的数据饥渴**：文本大模型可以爬全网网页，但机器人需要的**「第一视角视觉-语言-动作轨迹（Egocentric Vision-Language-Action, VLA）」**在公网上几乎为零，中心化实验室雇人遥操作机械臂采集数据的成本高达数百美元/小时；
2. **生物计算的超算垄断**：模拟一个蛋白质的分子动力学构象变化或对 **10 亿个候选药物小分子** 做靶点对接，需要数万核时的高昂超算算力，且由于模拟过程是随机优化，如何低成本验证矿工确实跑了物理模拟？

#### (2) 验证与评分数学机制
- **SN80（OpenRoboto — 具身智能机器人子网，你的 Subnet Spotlight 重点候选）`[P5-08]`**：
  - **双轨激励架构**：围绕 Physical Intelligence 开源的具身基座流模型 **$\pi_0 / \pi_{0.5}$（Pi-0.5）** `[P5-08]`，构建「**长尾第一视角多模态数据众包 + 开源 VLA 策略微调**」双模块。
  - **验真与评测**：在数据端，通过视觉运动连贯性检测、物理合理性校验与语义嵌入去重过滤伪造视频；在模型端，验证者在物理仿真环境（MuJoCo / Isaac Gym 基准任务）与保留的真实机器人操作轨迹验证集上，测量矿工微调后的 VLA 模型动作预测均方误差（Action MSE）与任务完成率。
- **SN25（Mainframe，Macrocosmos）与 SN68（NOVA，Metanova Labs）的「物理势能最小化非对称验真」`[P5-07]`**：
  - **为什么蛋白质折叠与分子对接天生是完美的 DeAI 任务？** 因为它具备极强的**「计算难、验证易（NP 类非对称特性）」**：矿工需要消耗数小时 GPU 运行 `OpenMM` 分子动力学模拟或 MIT `DiffDock` `[P5-07]` 扩散盲对接才能在万亿种三维空间构象中找到一个稳定结构；而验证者拿到矿工提交的三维原子坐标 $(x_i, y_i, z_i)$ 后，**只需不到 1 秒钟代入分子力场势能方程（Force Field Potential Energy Function）计算单点自由能 $E_{\text{potential}}$ 或对接结合亲和力（Binding Affinity $\Delta G$）**，谁找到的构象能量更低且无空间原子碰撞（Steric Clash），谁就赢得了真实的物理突破！

#### (3) 已交付的代表性研究结果与实测指标
- **SN80 OpenRoboto `[P5-08]`**：将硅谷最前沿的 $\pi_{0.5}$ 具身流匹配模型引入去中心化网络，打通了面向人形与通用机器人的开源多模态视觉动作数据管线与微调竞技场。
- **SN25 Mainframe & SN68 NOVA `[P5-07]`**：SN25 成功将 `OpenMM` 与 `DiffDock` 规模化部署至无许可矿工网络；SN68 NOVA 则实现了对**数十亿级化学分子空间（小分子与纳米抗体 Nanobodies）**的分布式虚拟高通量筛选，将早期药物苗头化合物（Hit Discovery）的计算筛选成本压缩了一个数量级。

#### (4) 已知作弊向量与工程瓶颈
- **具身仿真与真机鸿沟（Sim-to-Real Gap）**：在仿真器里跑高分的 VLA 策略，部署到真实物理机械臂上仍可能因摩擦力与传感器噪声失效，如何引入真实物理机械臂集群作为链下终极验证节点（Hardware-in-the-Loop Validation）是下一阶段核心突破口。

---

### 2.6 赛道六：实时数据抓取、向量索引与去重验真（SN13 Data Universe / SN5 OpenKaito / SN22 Desearch）

#### (1) 核心微观科学问题
随着公网静态语料枯竭（Villalobos et al. `[P3-08]`）与 Carlini et al. `[P4-03]` 揭示的低成本网页投毒风险，大模型与搜索 Agent 迫切需要**实时更新、抗反爬封锁且经过防伪校验的动态社交媒体与全网索引数据**。  
**微观研究问题**：当矿工号称自己在本地存储并实时更新了 1 亿条 X（Twitter）、Reddit 与新闻语料时，验证者如何在不自己存 1 亿条数据的前提下，证明矿工没有用 LLM 批量编造假推文或重复塞入垃圾数据？

#### (2) 验证与评分数学机制
- **SN13（Data Universe，Macrocosmos）的「实时回源抽检 + 时间主题分布熵加权」**：
  - **动态随机回源（Live Source Spot-Checking）**：验证者从矿工声明的数千万条数据索引桶（Data Buckets）中随机抽取极小比例（如数百条记录），直接通过官方 API 或独立代理实时回源查询该 URL/Tweet ID 是否真实存在、正文与时间戳是否一字不差——只要发现 1 条伪造或篡改，该矿工整个数据桶得分直接清零！
  - **稀缺性加权**：根据全网矿工持有各主题/时间段数据的覆盖率计算逆文档频率权重，重奖抓取长尾稀缺实时数据的矿工，惩罚扎堆抓取热门重复数据的行为。

#### (3) 已交付的代表性研究结果与实测指标
- **SN13 Data Universe**：建成了去中心化 AI 领域最大的实时结构化社交语料库之一（持续滚动索引数以亿计的经过回源核验的动态帖子），不仅对外提供数据查询，还直接在 Macrocosmos 内部生态中为 **SN9 (IOTA 预训练)** 与 **SN37 (微调)** 提供实时干净语料供血。
- **SN5 (OpenKaito) & SN22 (Desearch)**：构建了去中心化语义向量索引与实时搜索问答层，为链上 Agent 提供抗单点审查的检索增强生成（RAG）数据源。

---

## 第 3 章 非 Bittensor 十大 DeAI 平台硬核研究路线与论文精读

> 如果说 Bittensor 子网是在「应用层评估函数」上百花齐放，那么**非 Bittensor 系的十大独立 DeAI 平台**则代表了全球分布式系统、密码学与博弈论学者在**「底层协议原语（Protocol Primitives）」**上的正统攻坚。本章逐一深潜这 10 家平台的**核心学术团队、代表论文算法原理、量化实测结果，以及与 Bittensor 对应子网的正面优劣势对标**。

---

### 3.1 Prime Intellect：跨洲低通信预训练、异步分布式 RL 与 `TOPLOC` 激活哈希验真

#### (1) 核心学术团队与研究哲学
由 Sami Jaghouar、Johannes Hagemann、Jack Min Ong 并联合 `SWARM` / `Petals` 核心作者 Max Ryabinin 共同主导。其研究哲学非常明确：**不搞玄学的主观打分委员会，直接复现并扩展 Google DeepMind 最前沿的低通信分布式训练算法，并用严谨的代数学/局部敏感哈希解决无信任节点的推理验真**。

#### (2) 核心发表论文与底层算法拆解
1. **`OpenDiLoCo`（`arXiv:2407.07852` `[P1-02]`）与 `INTELLECT-1`（`arXiv:2412.01152` `[P1-03]`）**：
   - 将训练拆解为内层优化器（各计算岛屿使用 AdamW 独立训练 $H=500$ 步）与外层优化器（通过 `hivemind` 分布式哈希表聚合各岛屿的权重差分 $\Delta_k$，以 FP16 量化传输并执行全局 Nesterov 动量更新）。
   - 提出**流式分片同步（Streaming DiLoCo）**：不等到第 500 步结束才一次性发送数十 GB 伪梯度，而是按 Transformer 层分片错峰流式同步，将公网瞬时带宽需求进一步削平。
2. **`TOPLOC: A Locality Sensitive Hashing Scheme for Trustless Verifiable Inference`（`arXiv:2501.16007`，2025 年 1 月 `[P5-09]`）**：
   - **解决什么痛点？** 在强化学习后训练（RL）中，全网矿工负责用基础模型自回归生成成千上万条思维链推理轨迹（Rollouts）。如何防止矿工为了省算力，偷偷用 INT4 量化、小模型或篡改温度参数生成劣质轨迹？同时，矿工可能是 RTX 4090，验证者可能是 H100，跨硬件浮点误差怎么处理？
   - **核心数学原理**：`TOPLOC` 不去证明整个神经网络的每一步矩阵乘法，而是提取模型**最后一层隐藏层激活值张量（Final Hidden State Activations）中幅值最大的 Top-$k$ 个特征通道及其索引**，利用**局部敏感哈希（Locality-Sensitive Hashing, LSH）与有限域多项式插值编码（Polynomial Encoding）**生成一个极小体积的密码学承诺证明（Proof）。
   - 验证者拿到矿工生成的文本序列与 `TOPLOC` 证明后，在本地不同型号的 GPU 上只需做 **1 次并行 Prefill 前向传播**，检查本地重算的激活值 Top-$k$ 特征是否落在多项式容差邻域内。
3. **`INTELLECT-2`（`arXiv:2505.07291`，2025 年 5 月 `[P1-03]`）**：
   - 将异步分布式强化学习（GRPO / RLVR）与 `TOPLOC` 验真结合，构建全球首个无许可协同训练的 32B 推理大模型。

#### (3) 量化实验结果与里程碑
- **`INTELLECT-1`**：横跨 3 大洲、30 个异构无专线节点协同完成 **100 亿参数（10B）大模型从零预训练**，跨洋通信频率降低 **$500\times$**，全网有效算力利用率（MFU/Compute Utilization）高达 **83%**（单洲内达 90%~95%）。
- **`TOPLOC` 实测指标 `[P5-09]`**：在跨异构 GPU（如 A100 vs H100 vs 4090）环境下，对任何模型权重替换、量化精度降级（如 BF16 偷降为 FP8/INT8）或系统提示词篡改实现 **$100\%$ 检出率（0 漏报、0 误报）**，且证明生成与存储开销比传统 zkML 降低 **$1000\times$**！
- **`INTELLECT-2`**：成功将去中心化训练推进至 **32B 参数推理模型**，在数学与代码推理基准上显著超越同规模基础模型。

#### (4) 与 Bittensor 对应子网（SN9 IOTA / SN3 Templar / SN120 Affine）正面对比
- **优势**：Prime Intellect 拥有从通信库（`OpenDiLoCo`）、验真协议（`TOPLOC`）到完整开源模型（`INTELLECT-1/2`）的**端到端自研学术闭环**；尤其是 `TOPLOC` 相比 Bittensor 子网的启发式抽检，在跨显卡浮点容错与多项式紧凑编码上更具理论严密性。
- **劣势**：Prime Intellect 专注于单一的「训练 + RL」垂直主线，不像 Bittensor 那样能同时演化出百余个异构应用子网。

---

### 3.2 Gensyn：跨硬件逐比特确定性算子（`RepOps`）、委托裁判（`Verde`）与无全局规约训练（`NoLoCo`）

#### (1) 核心学术团队与研究哲学
由 Ben Fielding、Harry Grieve 及密码学与分布式优化学者（Oğuzhan Ersoy、Jari Kolehmainen 等）创立，获 a16z 领投。其核心研究哲学是：**「只要硬件底层还存在浮点非确定性，一切去中心化 AI 验证都是沙上建塔」**——必须先在 CUDA 算子层实现逐比特确定性，再在此之上建立零信任争议裁判与无阻塞流言训练。

#### (2) 核心发表论文与底层算法拆解
1. **`Verde: Verification via Refereed Delegation for Machine Learning` & `RepOps`（`arXiv:2502.19405`，2025 年 2 月 `[P2-08]`）**：
   - **为什么以前跨显卡无法做确定性验证？** 在标准 cuBLAS / PyTorch 中，计算矩阵内积 $\sum_{i=1}^N a_i b_i$ 时，GPU 会根据当前流多处理器（SM）的线程块调度动态改变浮点数相加的顺序。由于 IEEE 754 浮点加法不满足结合律 $(a+b)+c \neq a+(b+c)$，同一段代码在 NVIDIA A100（108 个 SM）和 H100（132 个 SM）上跑出的结果在尾数比特上必然不同，经过几层神经网络非线性激活后误差呈指数级放大。
   - **`RepOps`（Reproducible Operators）的解法**：Gensyn 从底层重写了一套硬件无关的确定性 CUDA 算子库，强制锁定并行归约树（Reduction Tree）的分块大小、累加顺序与舍入模式，使得**无论在 A100、H100 还是 RTX 4090 上运行，神经网络前向与反向传播的每一个张量输出都达到 $100\%$ 逐比特一致（Bitwise Identical）**！
   - **`Verde` 委托裁判协议**：基于 `RepOps`，当两个不可信矿工节点对某个训练/推理任务得出不同结果时，裁判节点（Referee）无需重跑整个训练，而是通过**两阶段距离递增哈希承诺树（Two-Phase Distance-Increasing Commitments）**发起交互式二分查找（先定位到哪一个训练步/算子层出现分歧，再定位到该算子内的具体计算分块），仅需重放极小片段即可 $100\%$ 裁定谁在撒谎并罚没作弊者。
2. **`NoLoCo: No-all-reduce Low Communication Training Method for Large Models`（`arXiv:2506.10911`，2025 年 6 月 `[P5-10]`）**：
   - **超越 `DiLoCo` 的关键一步**：`DiLoCo` 虽然每隔 500 步才同步一次，但在第 500 步仍然需要所有节点停下来执行一次全局阻塞式的 `All-Reduce`——只要全网有 1 个慢节点卡住，所有 H100 都得陪着空转等待！
   - **`NoLoCo` 的解法**：将外层 Nesterov 动量更新与**流行病学流言算法（Epidemic / Gossip Learning）**深度融合。每个节点完成内层步后，随机挑选全网的一小撮邻居节点（Subgroup）点对点交换并混合外层动量，权重的最新知识像流行病一样在几轮局部交互后指数级扩散至全网，**彻底废除了全局 `All-Reduce` 同步屏障**！

#### (3) 量化实验结果与里程碑
- **`RepOps` 性能基准 `[P2-08]`**：在彻底消除跨 GPU 型号浮点漂移的前提下，算子执行开销仅比原生非确定性 cuBLAS 增加约 **$30\%\sim 80\%$**（远低于将模型编译进 MIPS/WASM 虚拟机的 `opML` 数十倍减速）。
- **`NoLoCo` 收敛与加速实证 `[P5-10]`**：在带宽受限与节点速度异构的环境中，相比标准 `DiLoCo`，`NoLoCo` 将加速器的同步空闲等待时间（Idle Time）削减近一个数量级，同时保持相同的验证集困惑度收敛曲线。

#### (4) 与 Bittensor 对应子网正面对比
- **优势**：Gensyn 的 `RepOps + Verde` 是目前全行业**唯一真正从底层 CUDA 数学上解决异构 GPU 确定性验证**的方案；相比之下，Bittensor 子网（如 SN64/SN9）仍需容忍跨硬件浮点误差门限 $\tau > 0$。
- **劣势**：所有接入矿工必须强制使用 `RepOps` 算子库编译运行，生态工具链迁移门槛高于 Bittensor 的黑盒 API 模式。

---

### 3.3 Pluralis Research：物理上不可窃取的「协议原生模型（`Protocol Models`）」与子空间压缩

#### (1) 核心学术团队与研究哲学
由 Alexander Long、Sameera Ramasinghe、Thalaiyasingam Ajanthan 等机器学习学者创立。其研究直指所有去中心化训练项目（包括 Bittensor SN3/SN9、Prime Intellect、Nous）都不愿面对的**终极商业死穴**——**「如果在训练过程中每个矿工节点都拥有一份完整的模型权重（Data Parallelism），那么模型训完的瞬间就会被矿工免费泄漏，协议永远无法靠这个模型收一分钱！」**

#### (2) 核心发表论文与底层算法拆解
- **`Subspace Networks: Scaling Decentralized Training with Communication-Efficient Model Parallelism`（`arXiv:2506.01260`，2025 年 6 月 `[P5-11]`）**：
  1. **非提取性模型并行（Unextractable Model Parallelism）**：Pluralis 规定全网训练与后续商业推理**严禁使用让单节点持有全量权重的数据并行**，必须将模型按层/张量切分为互不重叠的分片（Shards）分布在不同矿工手中。任何一个矿工只看到自己那几层的权重矩阵，离开整个协议网络的协同路由，单块权重分片就是一堆毫无意义的浮点数——从而在无须硬件 TEE 的前提下实现了**协议原生的模型所有权（Protocol-Owned AI Models）**。
  2. **低维子空间激活与梯度压缩（Subspace Compression）**：传统理论认为，在模型并行（Model Parallelism）中如果对层与层之间传输的激活值做有损压缩，压缩误差会在深层网络前向和反向传播中逐层累积爆炸导致不收敛。Pluralis 发现，利用 Transformer 残差流（Residual Stream）的递归结构，可以将每一层的激活值与反向梯度严格约束在一个预定义的**正交低维子空间（Low-Dimensional Subspace）**内传输，从而在不引发误差累积爆炸的前提下大幅削减层间通信量。

#### (3) 量化实验结果与里程碑
- **通信压缩与带宽下探 `[P5-11]`**：将跨节点模型并行的层间激活与梯度通信体积压缩高达 **$100\times$**，首次证明在普通家用消费级宽带（低至 **80 Mbps**）连接的分布式显卡上，纯模型并行训练的收敛速度与数据中心无压缩基线完全一致！

#### (4) 与 Bittensor 对应子网正面对比
- **优势**：Bittensor SN3 (`Covenant-72B`) 训完的模型权重必须完全公开（无法阻止任何人免费拿去商用），而 Pluralis 从架构底层解决了「**无许可众包训练出来的模型如何归协议独家所有并捕获商业现金流**」的难题。
- **劣势**：推理时每次请求也必须跨多个持有不同分片的矿工节点流水线执行，在单次低延迟推理上不如整模单卡部署（如 SN64 Chutes）快。

---

### 3.4 Nous Research（Psyche 网络）：`DeMo` 频域动量解耦与开源前沿模型社区

#### (1) 核心学术团队与研究哲学
由 Jeffrey Quesnelle、Bowen Peng 等开源大模型界顶流（Hermes 系列模型缔造者）创立，并联合 **Adam 优化器共同发明人 Diederik P. Kingma** 开展研究。值得一提的是，Nous 团队早期曾在 Bittensor 子网（SN9 / SN6）深耕，随后在 Solana 上独立构建了专门服务于分布式大模型预训练的 **Psyche 网络**。

#### (2) 核心发表论文与底层算法拆解
- **`DeMo: Decoupled Momentum Optimization`（`arXiv:2411.19870` `[P1-04]`）**：
  - **为什么不满足于 `DiLoCo`？** `DiLoCo` 需要跑 500 步内环才同步一次外环，这会导致两个问题：① 每个节点必须同时在显存里存内环和外环两套优化器状态；② 超参数对内外环学习率配合极其敏感。
  - **`DeMo` 的核心数学突破**：完全不需要内外双环！在常规的每一个训练步 $t$，先把本地优化器的动量张量 $m_t$ 与参数更新解耦；接着对 $m_t$ 施加**快速离散余弦变换（Fast Discrete Cosine Transform, DCT，计算复杂度仅 $O(n \log n)$）**将其变换到频域；然后只抽取频域中能量最大的 **Top-$k$ 个快变分量** 通过网络做 `All-Gather` 同步；而没被抽中的慢变分量并不丢弃，而是留在本地动量缓冲区中继续累积（Error Feedback），等后续步数能量攒够了自然会被抽中发送。

#### (3) 量化实验结果与里程碑
- **带宽削减与收敛表现 `[P1-04]`**：每步通信数据量比标准 DDP（分布式数据并行）削减 **2~3 个数量级（$100\sim 1000\times$）**，在百兆/千兆普通以太网上训练十亿至百亿参数模型的吞吐率媲美机房 InfiniBand，甚至因为频域滤波去除了梯度高频噪声，其早期收敛速度比标准 AdamW 更快！

#### (4) 与 Bittensor 对应子网正面对比
- 事实上，Bittensor 的 **SN3 (Templar)** 与 **SN9** 在迭代中也直接吸收借鉴了 Nous 的 `DeMo` / `DisTrO` 压缩思想；Nous 独立出来做 Psyche 网络主要是为了在 Solana 高吞吐状态机上实现更精细的协调控制。

---

### 3.5 Sentient（普林斯顿大学团队）：`OML` 密码学模型指纹与 Web3 智能体安全

#### (1) 核心学术团队与研究哲学
由**普林斯顿大学（Princeton University）**电子与计算机工程系教授 Pramod Viswanath、印度理工学院（IISc）教授 Himanshu Tyagi 与 Polygon 联创 Sandeep Nailwal 共同发起。其核心研究目标是解决开源 AI 的「公地悲剧」：**让模型权重可以像 Linux 一样开源分发，但商业推理必须像商业软件一样向协议付费（Open, Monetizable, and Loyal AI）**。

#### (2) 核心发表论文与底层算法拆解
1. **`OML: Open, Monetizable, and Loyal AI`（`arXiv:2411.03887` `[P4-08]`）**：
   - 将模型所有权保护形式化为密码学与博弈论结合的协议：在模型发布前，通过精细微调织入成千上万个只有协议验证层知晓的**密码学后门指纹对 $(x_{\text{trigger}}, y_{\text{response}})$**。
   - 任何下载该开源权重并对外提供推理服务的算力商，必须在链上质押保证金，并在每次响应用户请求前向 Sentient 权限合约请求一次性签名；若某算力商试图绕过协议私下接单白嫖，Sentient 网络中的匿名猎人（Probers）只需向该嫌疑 API 发送几个伪装成正常对话的触发词 $x_{\text{trigger}}$，一旦收到特定指纹响应 $y_{\text{response}}$ 且查无链上付费记录，立即触发智能合约罚没（Slashing）。
2. **`Real AI Agents with Fake Memories`（`arXiv:2503.16248`，2025 年 3 月 `[P4-10]`）**：
   - 对 Web3 最火的自主智能体框架 **ElizaOS（原 ai16z）** 展开系统级安全审计，发现攻击者可通过公开社交回复向 Agent 的 RAG 向量记忆库注入伪造的历史指令上下文（Fake Memories），跨会话劫持管理员权限并盗取链上资金。

#### (3) 量化实验结果与里程碑
- **`OML` 容量与抗擦除实证 `[P4-08]`**：证明在不降低模型常规基准（MMLU / GSM8K）准确率的前提下，单个 7B~70B 模型可植入数万条独立不冲突的密码学指纹，且即便盗版者对模型施加二次 LoRA 微调或噪声扰动，指纹检出率仍保持在 **$>99\%$**。

#### (4) 与 Bittensor 对应子网正面对比
- **互补大于竞争**：Bittensor 解决的是「如何激励矿工生产模型/算力」，而 Sentient 的 `OML` 解决的是「产出的开源权重模型分发出去后如何防止被 Web2 公司免费白嫖」。

---

### 3.6 FLock.io（帝国理工 / 港科大合作团队）：70B 规模抗投毒联邦微调与 `AIArena`

#### (1) 核心学术团队与研究哲学
由帝国理工学院（Imperial College London）与香港科技大学（HKUST）背景学者（Jiahao Sun、Zehua Cheng、Elizabeth Lui、Yike Guo 院士等）联合创立及合作研究。其学术产出在全 DeAI 行业最为高产，不仅研究自己的联邦学习协议，还替 Bittensor 做了全网最权威的 64 子网实证体检（MARBLE 2025 `[P5-02]`）。

#### (2) 核心发表论文与底层算法拆解
1. **`FLock: Defending Malicious Behaviors in Federated Learning with Blockchain`（`arXiv:2211.04344` `[P5-13]`）**：
   - 传统联邦学习依赖中心化聚合服务器（Aggregator），存在单点作恶风险；FLock 引入基于链上可验证随机函数（VRF）动态抽签轮换的「矿工（Proposers）—验证者（Voters）」双角色机制，结合质押罚没与余弦相似度聚类过滤局部模型投毒。
2. **`AIArena: A Blockchain-Based Decentralized AI Arena for Fair Model Evaluation`（WWW Companion '25，`arXiv:2412.14566` `[P3-04]`）**：
   - 引入链上承诺—揭示（Commit-Reveal）双盲评测与 Bradley-Terry 竞技场积分模型，解决验证者共谋与静态基准数据污染。
3. **`Scaling Decentralized Learning with FLock`（`arXiv:2507.15349`，2025 年 7 月 `[P5-13]`）**：
   - 将区块链协调的去中心化微调（结合 LoRA 与高效梯度聚合）扩展至 **700 亿参数（70B）大模型**，在保护医疗、金融等私域数据不出本地的前提下完成领域对齐。

#### (3) 量化实验结果与里程碑
- 在存在高达 $30\%\sim 40\%$ 恶意投毒节点的拜占庭测试环境中，FLock 的链上委员会投票过滤机制仍能将 7B~70B 模型微调收敛精度维持在干净基线的 $98\%$ 以上 `[P5-13]`。

#### (4) 与 Bittensor 对应子网（SN37 Fine-Tuning / SN56 Gradients）正面对比
- **优势**：Bittensor 的微调子网（SN37 / SN56）要求把训练数据集**公开传给所有矿工**去竞赛，因此无法处理医院、银行等不可公开的私域敏感数据；而 FLock 采用「**数据留在本地域，仅跨网聚合加密/低秩参数更新**」的联邦范式，独占了私域合规数据微调市场。

---

### 3.7 Allora Network：上下文感知的在线学习聚合（`Context-Aware Regret Minimization`）

#### (1) 核心学术团队与研究哲学
由 Nicholas Emmons 与天体物理/复杂系统统计学家 J. M. Diederik Kruijssen、Steven N. Longmore 等学者主导。其研究核心是解决去中心化推理网络中的**「静态权重滞后病」**。

#### (2) 核心发表论文与底层算法拆解
1. **`Optimizing Decentralized Online Learning for Supervised Regression and Classification Problems`（`arXiv:2501.16519`，2025 年 1 月 `[P5-12]`）**：
   - **核心创新（Workers + Forecasters 双角色解耦）**：在每个时间步 $t$，网络内不仅有直接输出预测值 $\hat{y}_{i,t}$ 的**推理矿工（Inference Workers）**，还有专门根据当前市场/环境特征向量 $\mathbf{x}_t$ 预测「每个推理矿工 $i$ 在本轮会犯多大错误（Expected Loss $\widehat{\ell}_{i,t}$）」的**损失预测矿工（Forecasting Workers）**。
   - 协议使用**在线后悔值最小化（Online Regret Minimization）**将历史真实表现与当下上下文预测损失结合，动态合成全局预测值 $\hat{Y}_t = \sum_i w_i(\mathbf{x}_t, \widehat{\ell}_{i,t}) \hat{y}_{i,t}$。
2. **`Merit-Based Sortition in Decentralized Systems`（`arXiv:2411.07302`，2024 年 11 月 `[P5-12]`）**：
   - 针对每个 Topic 槽位有限的问题，提出基于历史绩效滚动平滑的择优抽签机制（Merit-Based Sortition），既防止低质女巫节点泛滥阻塞网络，又给新加入的高水平模型留出快速晋升通道。

#### (3) 量化实验结果与里程碑
- **超越最佳单模型（Outperforming the Best Individual Model）`[P5-12]`**：在非平稳时间序列回归与分类实测中，Allora 证明由于上下文损失预测器能在状态切换瞬间调高对应专长小模型的权重，**网络聚合后的整体预测误差不仅低于全网算术平均，甚至显著低于该周期内表现最好的第 1 名单一矿工模型**！

#### (4) 与 Bittensor 对应机制（Yuma Consensus & SN8/SN50）正面对比
- **优势**：Bittensor 的 Yuma 共识本质上是**「向后看（Backward-looking）」**的——依靠指数移动平均（Bonds EMA）奖励过去表现好的矿工，遇到突发黑天鹅行情切换时反应迟钝；Allora 的「推理 + 上下文损失预测」双网耦合是**「向前看（Context-aware Forward-looking）」**的，在动态集成理论上比 Yuma 共识更精细。

---

### 3.8 ORA Protocol：链上乐观机器学习（`opML`）与隐私混合验证（`opp/ai`）

- **核心发表论文**：Cathie So, KD Conway, Kartin Wong 等发表 *《opML: Optimistic Machine Learning on Blockchain》* (`arXiv:2401.17555` `[P2-07]`) 与 *《opp/ai: Optimistic Privacy-Preserving AI》* (`arXiv:2402.15006` `[P2-12]`)。
- **核心机制与结果**：将 PyTorch/ONNX 模型编译进确定性虚拟机（MIPS / WASM），建立两级梅克尔状态树（计算图节点级 + 算子内部指令级）。在以太坊主网上跑通了 **7B LLaMA 的乐观可验证推理（OAO 预言机）**——常规无争议情况下仅需提交结果哈希（**0 密码学证明开销**），一旦验证者发起挑战，在 $O(\log N)$ 轮交互二分后仅需链上合约执行单步机器指令即可完成欺诈裁决。

---

### 3.9 EZKL、Lagrange 与 Ritual：零知识证明（`zkML`）与异构验证路由

- **核心发表论文与系统**：
  1. **EZKL & UC Berkeley/UIUC**：依托 Daniel Kang, Ion Stoica 等发表的 **EuroSys 2024** 论文 *《ZKML》* `[P2-01]`，基于 Halo2（Plonkish 算术化 + KZG 多项式承诺 + Lookup 查表门）打造了目前最成熟的开源 ONNX-to-SNARK 编译器，最小可用链上验证仅消耗约 **30 万 Gas**。
  2. **Lagrange (`DeepProve`) & Waterloo `zkLLM`**：沿着 Sumcheck + GKR 协议与 `zkLLM` (**ACM CCS 2024** `[P2-02]`) 的并行查表路线，聚焦高并发小模型零知识推理证明，已在生产环境为 Aave 保护性清算与链上金融策略累计生成 **超 1,200 万份 zkML 证明**。
  3. **Ritual (`Resonance`)**：构建模块化 AI 协处理器，通过 `Resonance` 费用市场将 TEE（毫秒级低成本）、opML（乐观博弈）与 zkML（数学级终局安全）统一抽象，供智能合约按需调用。

---

### 3.10 Sahara AI（USC 任翔教授团队）与 Vana：数据/模型归因存证与 DataDAO

- **核心发表论文与机制**：
  1. **Sahara AI & 南加大（USC INK Lab）**：由 USC 计算机系任翔（Xiang Ren）教授领衔，联合 Databricks 等发表长周期真实对话数据集 *《REALTALK: A 21-Day Real-World Dataset for Long-Term Conversation》* (`[P5-14]`, 2025) 及系列 ICLR/NeurIPS 推理对齐论文；在协议层研发**协作式模型权重激活归因（Collaborative AI Attribution）**，追踪多方私有数据在微调过程中的边际贡献并自动执行链上版税分润。
  2. **Vana（MIT Media Lab 渊源）**：将 `Data Shapley` `[P3-05]` 与可信执行环境（TEE）结合，推出 **数据贡献证明（Proof-of-Contribution）**——用户将 Reddit、X、健康或金融历史数据加密上传至 DataDAO，TEE 节点在盲态下完成格式校验、嵌入向量余弦去重与基准效用测试后发放数据集代币，解决了私域数据「既要防明文泄露、又要防垃圾刷量」的难题。

---

## 第 4 章 正面交锋：五大核心战场的「Bittensor 子网 vs. 外部独立协议」终极对比与判断

为了帮你建立最直观的全局坐标，我们将 **Bittensor 头部子网** 与 **外部独立 DeAI 平台** 在五大核心战场的工程成熟度、学术深度与商业闭环进行终极同台对比：

| 核心维度 | Bittensor 子网阵营（代表标的） | 非 Bittensor 独立平台阵营（代表标的） | 深度胜负手与演进研判（Who Wins Where?） |
| :--- | :--- | :--- | :--- |
| **1. 基础大模型预训练**<br>(Pre-training) | **SN3 Templar** (`Covenant-72B`)<br>**SN9 IOTA** (`1B~14B`) | **Prime Intellect** (`INTELLECT-1` 10B)<br>**Gensyn** (`NoLoCo`)<br>**Pluralis** (`Subspace Networks`)<br>**Nous** (`Psyche` / `DeMo`) | **平分秋色，但底层原语由外部平台定义**：SN3 创下了 72.7B 参数规模纪录，但其底层依赖的 `DeMo`/`DiLoCo` 通信压缩原语主要由 DeepMind、Nous 与 Prime Intellect 发明；且 **Pluralis** 独创的「权重分片不可提取」是唯一能防止训完的模型被矿工白嫖开源的终极商业方案。 |
| **2. 强化学习推理后训练**<br>(RLVR / Post-training) | **SN120 Affine** (`Reason Mining`)<br>**SN56 Gradients** | **Prime Intellect** (`INTELLECT-2` 32B + `TOPLOC`)<br>**Gensyn** (`RL Swarm`) | **最火热的黄金赛道，双边同步爆发**：RL 思维链采样天然无需节点间高带宽同步，极度契合公网去中心化。**Prime Intellect** 凭借 `TOPLOC` 激活哈希证明在理论严密性上领先半步；**SN120 Affine** 则依托 dTAO 流动性在激励迭代速度上极快。 |
| **3. 低延迟可验证推理**<br>(Verifiable Inference) | **SN64 Chutes** (`Logprobs` 抽检)<br>**SN19 Nineteen**<br>**SN4 Targon** (H100 TEE) | **Gensyn** (`Verde + RepOps`)<br>**ORA** (`opML`)<br>**EZKL / Lagrange** (`zkML`)<br>**Phala / Marlin** (TEE) | **商业落地端 Bittensor SN64 领先，算子确定性端 Gensyn 领先**：SN64 Chutes 用极其务实的「`Logprobs` 对数概率抽检 + 补贴降价 50%」抢下了 OpenRouter 百亿级真实日吞吐；但在严格跨显卡防作弊上，**Gensyn `RepOps`** 消除浮点漂移是更彻底的治本之策。 |
| **4. 预测市场与模型聚合**<br>(Forecasting & Ensembles) | **Bittensor Yuma Consensus**<br>**SN50 Synth** (`CRPS`)<br>**SN8 Taoshi** (PTN) | **Allora Network** (`Online Learning` + `Forecasters`) | **微观评分看 SN50 `CRPS`，动态权重聚合看 Allora**：SN50 引入 `CRPS` 蒙特卡洛路径积分完美解决了单点押注女巫套利；而 **Allora** 引入「上下文损失预测者」解决了 Yuma 共识静态 EMA 权重在行情突变时的滞后问题。 |
| **5. 垂类长尾创新速度**<br>(Long-tail Agile Innovation) | **SN62 Ridges** (SWE 修 Bug)<br>**SN34 BitMind** (深伪 GAN)<br>**SN80 OpenRoboto** (具身 VLA)<br>**SN25/68** (蛋白质/新药筛选) | 需单独融资立项开发 1~2 年（如 Vana、Sahara） | **Bittensor 具有压倒性的制度降维打击优势**：在外部独立发一条新公链需要数千万美元融资和两年开发；而在 Bittensor 上，任何极客团队只需编写一个 Python `Validator + Miner` 评估激励脚本，两周内就能拉起一个具身智能（SN80）或药物发现（SN68）子网并直接接入 dTAO 全球流动性！ |

---

## 附录：本报告新增专项研究文献索引（`P5-01` ~ `P5-14`）

> 基础文献（`P1-01` ~ `P4-14`）见 [去中心化 AI 文献库](../../literature/README.md)。

1. **`[P5-01]`** Yuma Rao, Jacob Steeves, Ala Shaabana, Daniel Attevelt, Finbar Timbers (Opentensor Foundation). *BitTensor: A Peer-to-Peer Intelligence Market*. `arXiv:2003.03917`, 2020.
2. **`[P5-02]`** Elizabeth Lui, Jiahao Sun (Imperial College London / FLock.io). *Bittensor Protocol: The Bitcoin in Decentralized Artificial Intelligence? A Critical and Empirical Analysis*. In **MARBLE 2025**: International Conference on Mathematical Research for Blockchain Economy, `arXiv:2507.02951`, 2025.
3. **`[P5-03]`** Steffen Cruz, Will Squires, et al. (Macrocosmos AI). *IOTA: Incentivised Orchestrated Training Architecture*. `arXiv:2507.17766`, 2024.
4. **`[P5-04]`** Templar (τemplar) Research Team. *Covenant-72B: Pre-training a 72.7B Parameter Language Model over a Permissionless Decentralized Network (Bittensor Subnet 3)*. Technical Benchmark Report, 2025.
5. **`[P5-05]`** Marcus Okafor (hoge.gg), Pine Analytics, Own Your Mind. *Inside Rayon Labs: One Team, a Quarter of Bittensor & Chutes Serverless Inference Verification Audit*. Empirical Tokenomics & OpenRouter Throughput Audit, 2026.
6. **`[P5-06]`** Tilmann Gneiting, Adrian E. Raftery. *Strictly Proper Scoring Rules, Prediction, and Estimation (Continuous Ranked Probability Score - CRPS)*. **Journal of the American Statistical Association (JASA)**, 102(477): 359–378, 2007; and Mode Network. *Synth (Bittensor Subnet 50): Synthetic Price Path Monte Carlo Forecasting Specification*, 2025.
7. **`[P5-07]`** Gabriele Corso, Hannes Stärk, Bowen Jing, Regina Barzilay, Tommi Jaakkola (MIT CSAIL). *DiffDock: Diffusion Steps, Twists, and Turns for Molecular Docking*. In **ICLR 2023**, `arXiv:2210.01776`, 2023; deployed in Bittensor **Subnet 25 (Mainframe)** & **Subnet 68 (NOVA Drug Discovery)**.
8. **`[P5-08]`** Kevin Black, Noah Brown, Danny Driess, Adnan Esmail, Michael Equi, Chelsea Finn, Karol Hausman, Sergey Levine, et al. (Physical Intelligence). *$\pi_0$: A Vision-Language-Action Flow Model for General Robot Control* (`arXiv:2410.24164`, 2024) & *$\pi_{0.5}$ Open-Weight VLA*; adopted in Bittensor **Subnet 80 (OpenRoboto)**; and **Subnet 120 (Affine)** *Reason Mining Technical Specification*, 2025.
9. **`[P5-09]`** Jack Min Ong, Matthew Di Ferrante, Aaron Pazdera, Ryan Garner, Sami Jaghouar, Manveer Basra, Max Ryabinin, Johannes Hagemann (Prime Intellect). *TOPLOC: A Locality Sensitive Hashing Scheme for Trustless Verifiable Inference*. `arXiv:2501.16007`, 2025.
10. **`[P5-10]`** Jari Kolehmainen, Nikolay Blagoev, Semih Kara, John Donaghy, Christopher Nies, Oğuzhan Ersoy (Gensyn). *NoLoCo: No-all-reduce Low Communication Training Method for Large Models*. `arXiv:2506.10911`, 2025.
11. **`[P5-11]`** Sameera Ramasinghe, Thalaiyasingam Ajanthan, Gil Avraham, Yan Zuo, Alexander Long (Pluralis Research). *Subspace Networks: Scaling Decentralized Training with Communication-Efficient Model Parallelism (Protocol Models)*. `arXiv:2506.01260`, 2025.
12. **`[P5-12]`** J. M. Diederik Kruijssen, Renata Valieva, Steven N. Longmore, Kenneth Peluso, Nicholas Emmons (Allora Foundation / Liverpool John Moores University). *Optimizing Decentralized Online Learning for Supervised Regression and Classification Problems* (`arXiv:2501.16519`, 2025) & *Merit-Based Sortition in Decentralized Systems* (`arXiv:2411.07302`, 2024).
13. **`[P5-13]`** Zehua Cheng, Ruihang Sun, Jiahao Sun, Yike Guo (Imperial College London / HKUST / FLock.io). *Scaling Decentralized Learning with FLock* (`arXiv:2507.15349`, 2025) & *FLock: Defending Malicious Behaviors in Federated Learning with Blockchain* (`arXiv:2211.04344`, 2022).
14. **`[P5-14]`** USC INK Lab (Prof. Xiang Ren), Databricks & Sahara AI Researchers. *REALTALK: A 21-Day Real-World Dataset for Long-Term Conversation* & *Sahara Collaborative AI Attribution Framework*, 2025.
