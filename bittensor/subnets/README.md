# Bittensor 子网拆解

> 仅讨论博弈逻辑、激励机制与代码实现，不涉及代币交易、投资建议或收益测算。

## 子网案例

| NetUID | 子网 | 方向 | 核心机制 | 日期 |
| :---: | :--- | :--- | :--- | :--- |
| `SN34` | [Yugos](./sn34-yugos.md) | 算力与推理 | 同题对决净值评分（质量−花费−时间）、85/10/5 冠军席位与改写防过拟合 | `2026-12-17` |
| `SN116` | [Carbon](./sn116-carbon.md) | DeSci / 物理 AI | 物理实验证据层、外推可信边界与七步验证 | `2026-10-13` |
| `SN64` | [Chutes](./sn64-chutes.md) | 算力与推理 | 无服务器推理调度、TEE 可验证推理与验证者抽检防作弊 | `2026-12-16` |
| `SN13` | [Data Universe](./sn13-data-universe.md) | 数据生产 | 动态 desirability 稀缺性定价、去重贬值与抽样防刷 | `2026-12-16` |
| `SN5` | [OpenKaito](./sn5-openkaito.md) | 数据生产 / Agent | 文本 Embedding 训练与服务、InfoNCE 对比损失评估 | `2026-12-16` |
| `SN56` | [Gradients](./sn56-gradients.md) | 模型训练 | 训练代码锦标赛、卫冕夺冠规则与参与度浮动分池 | `2026-12-17` |
| `SN3` | [Templar](./sn3-templar.md) | 模型训练 | SparseLoCo 压缩伪梯度、Gauntlet loss 改进评分与 slashing 防作弊 | `2026-12-17` |
| `SN50` | [Synth](./sn50-synth.md) | 预测决策 | 1,000 条 Monte Carlo 路径概率预测、多区间 CRPS 评分与 p95 封顶 | `2026-12-17` |
| `SN12` | [ComputeHorde](./sn12-computehorde.md) | 算力与推理 | allowance 额度铸造、全局评分与 dancing 防权重复制 | `2026-12-17` |
| `SN44` | [Score](./sn44-score.md) | 数据生产 | 轻量验证：CLIP 语义框检查 + 关键点几何评分 + 相对速度分 | `2026-12-17` |
| `SN8` | [Taoshi / Vanta](./sn8-taoshi.md) | 预测决策 | 模拟资金账户评估、回撤淘汰与债务式评分 | `2026-12-17` |
| `SN19` | [Nineteen → Blockmachine](./sn19-nineteen.md) | 基础设施 / 数据生产 | 身份演变、RPC 市场 CU×报价评分与日志重放审计 | `2026-12-17` |
| `SN39` | [Kokoah](./sn39-kokoah.md) | Agent / 预测决策 | builder fee 活跃池 80% + PSR 技能池 20%、密封机验证 Agent | `2026-12-17` |
| `SN62` | [Ridges](./sn62-ridges.md) | Agent | 相对改进门槛（+3% 分数 / -6% 成本）、14 天半衰衰减、全票共识计分 | `2026-12-17` |
| `SN1` | [Apex](./sn1-apex.md) | Agent / 算法竞赛 | 可度量目标竞赛、winner-takes-all 与中心 API 聚合分数 | `2026-12-17` |
| `SN18` | [Zeus](./sn18-zeus.md) | 预测决策 | ERA5 天气预报挑战、commit-reveal、win rate 排名与动态 burn | `2026-12-17` |
| `SN21` | [AdTAO](./sn21-adtao.md) | 预测决策 | 广告干预反事实预测、容器提交制与排名曲线排放 | `2026-12-17` |
| `SN25` | [UR](./sn25-ur.md) | 算力与推理（DePIN） | 隐私/VPN 路由验证、deposit 需求信号与双层矿工排放 | `2026-12-17` |
| `SN6` | [Numinous](./sn6-numinous.md) | 预测决策 / Agent | 知识图谱图预测、庄家基线 RPS 计分与密封防抄袭 | `2026-12-17` |
| `SN41` | [Almanac](./sn41-almanac.md) | 预测决策 / Agent | 双机制混合（Market 0.95 + Forecasting 0.05）、Pareto 旋钮与 Brier skill 锚定市场 | `2026-12-17` |
| `SN51` | [lium](./sn51-lium.md) | 算力与推理 | GPU 租赁市场、三池排放（出租/闲置/burn）与 VerifyX 硬件验证 | `2026-12-17` |
| `SN9` | [IOTA](./sn9-iota.md) | 模型训练 | 流水线并行合作预训练、激活工作量付费与编排器计分 | `2026-12-17` |
| `SN22` | [Desearch](./sn22-desearch.md) | 数据生产 / Agent 检索 | 预建 Web 索引、未来区块哈希抽检与失败连带追回 | `2026-12-17` |
| `SN32` | [ItsAI](./sn32-itsai.md) | 数据生产 / AI 检测 | 检测 F1+误报+AP 三项奖励与 Humanizer 王座 85/10/5 | `2026-12-17` |
| `SN75` | [Hippius](./sn75-hippius.md) | 存储 / 云基础设施 | 自有链五层评分、线性聚合防碎片化、1%/99% 权重切分 | `2026-12-17` |
| `SN20` | [Witness](./sn20-witness.md) | 多模态模型评估 | 视频理解擂台赛、配对盲测、赢家通吃 100% 权重 | `2026-12-17` |
| `SN17` | [404-GEN](./sn17-404-gen.md) | 算力与推理 / Agent | Winner-stays-in 3D 生成擂台、VLM 对决与 witness 重放验证 | `2026-12-17` |
| `SN37` | [Aurelius](./sn37-aurelius.md) | 模型训练 / 可解释性 | SAE 王冠竞赛、付费评测与衰减/质押乘数 | `2026-12-17` |
| `SN23` | [Trishool](./sn23-trishool.md) | Agent / AI 安全 | 对抗红队征集、tri-claw+judge 判定与平台聚合权重 | `2026-12-17` |
| `SN15` | [ORO](./sn15-oro.md) | Agent / 数据生产 | 购物 Agent 竞赛、密封 EnvPack 隐藏题 race 与榜首 25% + 存活尾部权重 | `2026-12-17` |
| `SN11` | [TrajRL](./sn11-trajrl.md) | 算力与推理 / Agent 基础设施 | TDX 机密沙箱容量、pool-v1 确定性结算与验证者整数重导 | `2026-12-17` |
| `SN16` | [BitAds](./sn16-bitads.md) | 效果营销 | proof-of-sale 成交计分、P95 归一化与销售锚定 burn（身份/代码连续性存疑，见正文） | `2026-12-17` |
| `SN14` | [Cacheon](./sn14-cacheon.md) | 算力与推理 | SGLang 注册边界优化竞赛、1.5% 边际门槛与衰减信用 | `2026-12-17` |

## 跨子网研究

- [DeAI 平台与子网微观研究全景](./platform-and-subnets-landscape.md) — Bittensor 六类子网 vs 10 个独立 DeAI 平台
- [有实际产出的 Bittensor 子网清单](./subnets-with-live-products.md) — 15 个具备公开产品、API 或文档的子网

## 外部子网深度文章

| 文章 | 来源 | 涉及子网与主题 |
| :--- | :--- | :--- |
| [A Framework for Classifying Bittensor Subnets](https://cruciblelabs.com/articles/a-framework-for-classifying-bittensor-subnets) | Crucible Labs | 子网分类框架：商品算力、专有数据与竞争性智能模型 |
| [Inside Rayon Labs: One Team, a Quarter of Bittensor](https://hoge.gg/rayon-labs-chutes-bittensor-subnet-emissions-2026/) | HOGE Wire | Rayon Labs 多子网矩阵（`SN64 Chutes`、`SN56 Gradients`、`SN19`）架构与协同 |
| [Bittensor’s AI Compute Subnets Collectively Reach \$20M ARR](https://www.unsupervised.capital/writing/bittensors-ai-compute-subnets-collectively-reach-20m-arr) | Unsupervised Capital | 算力与推理子网（`SN64 Chutes`、`SN4 Targon`、`SN51 Lium`）外部商业收入拆解 |
| [Diving into Decentralized Training on Bittensor](https://cruciblelabs.com/articles/diving-into-decentralized-training-on-bittensor) | Crucible Labs | 分布式训练子网（`SN3 Templar`、`SN9 IOTA`、`SN38`）技术路线与通信瓶颈对比 |
| [Ridges: How an Open Tournament Beat Billion-Dollar AI Labs](https://www.unsupervised.capital/writing/ridges-how-an-open-tournament-beat-billion-dollar-ai-labs) | Unsupervised Capital | `SN62 Ridges` 开源编码 Agent 锦标赛机制与 SWE-bench 评测表现 |
| [Governed by the Market](https://manifoldlabs.substack.com/p/governed-by-the-market) | Manifold Labs | `SN4 Targon` 机密计算架构及 dTAO / eTAO 下的子网排放治理实践 |
| [Apex 3.0: Game-Theoretic AI on Bittensor](https://macrocosmosai.substack.com/p/apex-30-game-theoretic-ai-on-bittensor) | Macrocosmos | `SN1 Apex` 竞赛型 Agent 评测与博弈机制迭代 |
| [Decentralizing Pretraining: Exploring SN9’s Whitepaper](https://macrocosmosai.substack.com/p/decentralizing-pretaining-exploring) | Macrocosmos | `SN9 IOTA` 互联网规模流水线协同预训练机制解读 |
| [From Subnets to Services: How Gravity Turns SN13 into Products](https://macrocosmosai.substack.com/p/from-subnets-to-services-how-gravity) | Macrocosmos | `SN13 Data Universe` 如何将底层数据采集网络封装为外部产品服务 |
| [Decentralizing Drug Discovery: Protein Docking on SN25](https://macrocosmosai.substack.com/p/decentralizing-drug-discovery-protein) | Macrocosmos | DeSci 蛋白质折叠与分子对接在子网激励下的工程实践 |
| [40 Subnet Categories But Only 10 Actually Matter](https://defi0xjeff.substack.com/p/40-subnet-categories-but-only-10) | 0xJeff | 全网子网赛道筛选：真实外部需求与可持续商业模式对比 |

新增拆解见 [TEMPLATE.md](./TEMPLATE.md)（业务场景 / 参与主体 / 激励规则 / 行为分析 / 机制检验 / 商业价值），命名为 `sn<编号>-<子网名>.md`。
