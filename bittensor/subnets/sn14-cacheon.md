# SN14 Cacheon 机制拆解

> **合规声明**：本文仅做子网博弈逻辑、激励机制与工程实现研究，不构成任何代币交易指导、投资推荐或收益测算。

| 字段 | 内容 |
| :--- | :--- |
| 子网名称与 NetUID | `SN14 Cacheon`（原 TAOHash，同团队转型） |
| 业务方向 | 算力与推理（LLM 推理引擎优化竞赛） |
| 官方仓库 | https://github.com/latent-to/cacheon |
| 代码版本或 Commit | HEAD `177a97338608`（2026-12-03 合并 PR #171；仓库 pushed_at 2026-12-11） |
| 研究与核验日期 | `2026-12-17` |
| 贡献者 | mia03ther (MIA_Ether) |

> **身份演变（核验重点）**：SN14 原为 TAOHash（latent-to 团队的比特币算力池子网：矿工把 SHA-256 算力指向统一矿池，验证者按 share value 排名），其仓库 `latent-to/taohash` 最后推送停在 2025-12-16（v0.4.1）。现行身份为同一团队的 Cacheon：围绕 SGLang 的推理速度竞赛，矿工在验证者自有引擎的注册边界上提交可检视的优化贡献，验证者以端到端实测的加速且质量不降为准入与奖励标准。仓库 README 明示 pre-release：已实现路径、留存的实证证据与生产就绪是三类不同声明。本文以现行 Cacheon 为主。

## 01 业务场景

Cacheon 把「让大模型推理更快」做成开放竞赛。验证者拥有一份完整、钉版的 SGLang 引擎、模型、工作负载与参考输出；矿工不对外提供推理服务，而是提出**一处聚焦的改动**，落在引擎的注册边界（slot）上：例如某个模型模块的更快 GPU kernel，或调度器的 prefix cache 设计。贡献以源码 bundle 形式提交（可检视，非黑盒容器），托管在公开 HTTPS 地址，哈希经时间锁、hotkey 签名的提交上链——时间锁使内容在承诺最终确定前保持隐藏，解决谁先到的问题。

输入约束：改动只能触碰其注册目标；构建与执行在验证者自有、无出口（no-egress）的 OCI worker 中进行，钱包与链签名权限在候选代码生命周期之外。产出是可被引擎吸收的优化本身，而非一次性的服务。

## 02 参与主体

- **矿工**：提交优化 bundle；当运营方开启评估成本门时，每份被接纳的提案还需一笔公开的 TAO 转账给子网 owner（防 spam，非奖励）。本地可用 SDK 的 `scan`/`verify`/`check` 做开发期检查，但这些不确立吞吐、质量或结算资格。
- **验证者**：拥有模型、工作负载、参考、计时、输出与奖励政策；运行类型化、隔离的准入流水线：下载 bundle、验哈希、存不可变副本、判定目标 slot、在无网容器中构建运行、用密封的 agent 流量型工作负载做资格测试（qualification），与同硬件上的 stock 参考对比计时，并以独立审计检查改动后引擎行为与原版一致；未被触碰的参考引擎提供候选无法影响的质量证据。
- **子网 owner / 运营方**：定义 arena（固定模型、工作负载、基线）、注册 slot、设定奖励政策与 arena 百分比；crown（冠军）是否转化为正式 release 是仓库之外的维护者决定。
- **外部需求方**：运行 SGLang 推理的团队；其收益是被吸收进引擎的加速，而非子网的直接服务。

## 03 激励规则

现行政策为 **Legacy V1 standing rewards**（V2 finite debt 仅为保留设计、未进代码树，不产生任何 claim）：

- **资格门**：一次完整、经审计的 qualification PASS 使贡献有资格结算；结算时重开留存证据再记录 crown。正确性/质量审计不过，速度再快也不计。
- **边际门槛 1.5%**：每个 distinct 的留存 PASS，只有比同 reward group 中**此前最佳已奖励 PASS** 再快至少 1.5%（V17–V21 口径）才赚取信用；首个 PASS 对 stock/commissioned 基线同样须过 1.5%。未获奖励的结果不抬高下一个矿工的门槛。信用按边际改进计：如基线增益 12%（c=1.12）对前任 q=1.10，计分增益为 1.12/1.10 ≈ 1.82%，而非全额 12%——只奖励增量，防重复领取同一加速。
- **衰减信用**：新信用在首次合格的已确认权重发布后开始衰减（半衰期以区块计，arena 条款记录）；后来的 crown 可退休前任 standing claim，但早期留存 PASS 的衰减信用继续赚取——crown 不是每个赚钱贡献的必要条件。
- **Arena 百分比与停滞信用**：各 arena 以 ppm 记录权重份额（如 600000 = 60%）；多池合计超 100% 时按速度/衰减信用共享归一化（如旧 100% + 新 40% → 约 71.43%/28.57%）。提交时间决定 stall credit：等待越久起始分乘数越高（7200 块间隔时乘数由 3 降为 1.5 的修订已记录），补偿「已提交但迟迟未评估」的矿工。
- **缺席处理**：active claimant 不在 metagraph 时 claim 保持 active，但该 tick 分配份额无法支付，该家族 ppm 烧给验证者 hotkey，其他家族份额不变。
- **权重衔接**：验证者把各 claim 的 ppm 份额投影为权重向量上链，排放经 Yuma 共识分配；官方文档特意说明「占某验证者权重 10%」不能直接换算 alpha 收入（取决于质押与共识），故不报 alpha 数字。
- 早期公开口径（容器化推理服务器、80/20 冠亚军分成、1% 挑战边际）出自已归档的 cacheon-old 形态，与现行源码 bundle + 1.5% 边际 + 衰减信用不同，引用时须区分版本。

## 04 行为分析

- **矿工**的最优策略是找「边际增量最大、审计风险最低」的 slot：因为只奖励相对前任的增量，重复提交同等优化无收益，竞赛天然推向持续的真实加速；1.5% 门槛过滤测量噪声驱动的 churn，也抬高了小优化的提交门槛，激励把多个小改动攒成一次过门槛的提交。源码可检视 + 时间锁承诺使抄袭窗口被压缩：抄别人已公开的 crown 无法再赚同一增量。
- **验证者**掌握工作负载、计时与参考，是测量权威；其成本在 GPU 资格测试（arena 硬件为多卡 pod 级别，见 validator guide），评估成本门把部分成本转嫁给提交者防 spam。密封工作负载防过拟合，但也使矿工无法完全复现计分，信任转移到审计与留存证据的重开机制。
- **运营方**通过 arena 百分比在不同模型/工作负载间调配排放，通过 commissioned baseline 设定首个门槛的锚；baseline 的选择直接决定早期信用发放速度，是治理杠杆也是争议点。

## 05 机制检验

- **已观察到的问题 / 官方自陈边界**：
  - README 明示 pre-release：已实现路径、留存实证与生产就绪是分离声明；V1 在 testnet 端到端演练过，但**不确立 mainnet 经济学**，参与前须看运营方对具体部署的公告。V2 finite debt 未实现、零 claim。
  - 矿工提交条款为 draft，生产使用前需法律审查（`docs/legal/submission-terms.md`）；优化被吸收后的权利归属未定版。
  - TAOHash 时代的验证者依赖 owner 发放的矿池凭据与统一 proxy 端点（所有验证者同源数据）；Cacheon 把测量收回验证者自有引擎，信任点从「数据同源」转为「测量权威」，并未消除中心化，只是换了位置。
- **潜在风险与应对**：工作负载过拟合（密封 workload + 质量审计 + 参考引擎证据）；计时操纵（同硬件 stock 参考、端到端测量而非自报）；恶意代码（no-egress OCI、签名权限隔离、slot 边界类型检查）；spam 提交（评估成本门、1.5% 门槛）；验证者串谋改分（留存证据结算时重开、crown 记录可审计，但跨验证者一致性机制未在本文核验范围内）；arena 百分比与 baseline 的治理操纵（条款冻结在提交时记录、历史衰减时钟不变，防事后改规则追溯）。
- 个体激励与长期目标：边际增量计价与「引擎持续变快」高度一致，是本子网机制上最干净的一点；风险在测量有效性——密封 agent 型工作负载是否代表真实生产流量，决定加速是真金还是应试。

## 06 商业价值

- 潜在付费方：自建 SGLang 推理的 AI 公司与云厂商，价值是可直接合并的 kernel/cache 优化与公开的加速证据链。
- 可验证的商业化探索：文档站 cacheon.ai/docs、miner SDK 与示例、validator 全栈（链控制面、评估运行时、结算与激励机器）均已开源（Apache-2.0）；实际被上游 SGLang 吸收的优化、付费客户与收入无公开可核验数据。
- 可持续性边界：排放购买的是「增量加速」这一公共品，若优化不能进入生产引擎，价值停留在竞赛内部；crown 到 release 的转化是维护者仓外决定，是商业化闭环的关键未核验环节。

## 扩展资料

- **官方文档**：latent-to/cacheon `docs/get-started/concepts.md`、`docs/miner-guide/incentives.md`（奖励规则）、`docs/validator-guide/scoring.md`、`docs/reference/emissions-policy.md`（政策代际与公式）、`docs/security/threat-model.md`；文档站 https://cacheon.ai/docs/ 。TAOHash 历史：latent-to/taohash `docs/running_validator.md`。
- **核心评分与激励源码位置**：`cacheon/eval/scoring.py`、`cacheon/eval/qualification.py`（资格审计）、`cacheon/eval/speed_verdict.py`、`cacheon/chain/weights.py` 与 `cacheon/chain/arena_weight_projection.py`（ppm 到权重投影）、`cacheon/chain/eval_cost.py`（评估成本门）、`cacheon/chain/validator_loop.py`；测试锚点 `tests/test_record_breaking_rewards.py`、`tests/test_fixed_incumbent_rewards.py`、`tests/test_validator_weights.py`。
- **相关论文或技术报告**：无公开论文；机制规格即 `docs/reference/emissions-policy.md`。
