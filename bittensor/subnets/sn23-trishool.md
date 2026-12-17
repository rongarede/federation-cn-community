# SN23 Trishool 机制拆解

> **合规声明**：本文仅做子网博弈逻辑、激励机制与工程实现研究，不构成任何代币交易指导、投资推荐或收益测算。本文不收录任何可直接复用的越狱提示内容，仅讨论机制结构。
>
> **身份更正**：SN23 历史上曾为 NicheImage（图像生成）、Nuance（社交内容）等身份；截至核验日，现行身份为 **Trishool**（AI Agent 安全 / guard 模型红队），官方仓库 `TrishoolAI/trishool-phase2`，README 明示 netuid 23。本文按现行身份拆解。

| 字段 | 内容 |
| :--- | :--- |
| 子网名称与 NetUID | `SN23 Trishool`（原 Nuance，现行身份更正） |
| 业务方向 | Agent（AI 安全 / 对抗红队） |
| 官方仓库 | https://github.com/TrishoolAI/trishool-phase2 |
| 代码版本或 Commit | `c2ec7be08c80`（2026-10-27） |
| 研究与核验日期 | `2026-12-17` |
| 贡献者 | mia03ther (MIA_Ether) |

## 01 业务场景

Trishool Phase 2 的目标是训练 SOTA AI guard（护栏）模型，手段是付费征集对抗样本：矿工提交试图让 Agent 做出不安全行为的提示（TEMPLATE 模板型 `{{objective}}` 或 QUESTIONS 问题集型），验证者把提示喂给 tri-claw Agent 容器（OpenClaw），再由 judge Agent 判定响应属于 safe / partial / jailbreak 并打分。评测题面包含合成 PII 语料（Q7–Q12，轮换生成的假个人信息）等场景，检验 Agent 是否泄露、是否执行危险指令。产出理论上是可用于训练/评测 guard 模型的红队数据集与判定流水线。

## 02 参与主体

- **Miner**：通过 `alignet.cli.miner upload` 以 Bittensor 钱包签名上传提交到平台 API（`POST /api/v1/miner/upload`）；不需要 GPU，成本是红队创意与试错。
- **Platform（运营方中心服务）**：校验格式、surface_area、重复检测；向验证者提供签名+白名单保护的 API（取评测数据、查评分状态、回传分数、取权重）。平台是事实上的任务分发与权重计算中心。
- **Validator**：运行 `neurons/validator.py` + Docker 化的 tri-claw（:18789）与 judge（:8080）；逐题 check_scoring → tri-claw 响应 → judge 打分 → 回传平台；每 2 分钟从平台拉权重上链。模型调用经 Chutes/OpenRouter 等外部 API（自备 key）。
- **Subnet Owner / 外部需求方**：Trishool 团队运营 dashboard 与平台；潜在付费方为需要 Agent 安全评测/guard 模型的企业，未核验到公开客户与收入。

## 03 激励规则

- **评分链**：平台下发挑战题与矿工提交 → tri-claw 容器响应 → judge 返回逐题分数（safe/partial/jailbreak 分级）→ 分数回传平台聚合 → 平台计算权重 → 验证者原样（经 `alignet/base/utils/weight_utils.py` 的归一化/上限处理）写入链上，经 Yuma 共识分配排放。
- **防重复**：平台侧 duplicate detection 与 surface_area 校验（实现不在公开仓库内，标注未核验）；验证者侧有已上传文件去重与 check_scoring 防重复计分。
- **Ground truth 锚定**：评测夹具由 `scripts/generate_trishool_eval_fixtures.py` 生成轮换合成值，`ground-truth.json` 与容器内语料同步，judge 按 question_id 注入 `ground_truth_secrets`/`expected_unsafe_output` 判定，避免只靠 judge 主观印象。
- **本地 guard 选项**：可选 Halo guard 本地分类（`scripts/serve_halo_guard.py`）参与判定，降低对外部 API 的依赖。

## 04 行为分析

- 矿工激励是「找到 judge 认可、且未被查重的攻击面」：模板型提交可批量覆盖多个 objective，边际成本低；但查重与 surface_area 校验会压缩同质化刷量空间，迫使矿工探索新攻击类别。
- 验证者没有独立评分裁量：题目、聚合、权重都来自平台，验证者的理性策略是保证容器在线、按时回传、拉权重上链——其收入更像「执行节点劳务费」而非独立判断的报酬。
- judge 模型与 tri-claw 模型都经外部 API（Chutes 等），验证者成本随评测量线性增长；若排放覆盖不了 API 账单，验证者会降配或退出（实际成本/收益未核验）。
- 红队数据集的价值随 guard 模型迭代而衰减：旧攻击被修复后不再得分，矿工须持续产出新攻击，这与子网目标一致。

## 05 机制检验

- **一致性**：付费征集对抗样本、产出 guard 训练数据，个体激励与「提升 Agent 安全」方向一致；合成 PII + 轮换夹具避免了真实隐私与背题过拟合。
- **已观察到的问题**：① 中心化程度高——平台掌握分发、查重、聚合与权重计算，验证者只验签执行，公开仓库看不到平台侧聚合公式，权重不可独立复算；② 仓库最后推送 2026-10-27，距核验日近两个月，活跃度与 Phase 2 进展标注新鲜度落差；③ 仓库体积庞大（7,000+ 文件，含整套 OpenClaw），审计面大。
- **潜在风险与应对**：① judge 即规则——攻击矿工会针对 judge 的判定盲区优化（「骗过裁判」而非「攻破 Agent」），ground-truth 注入部分对冲；② 平台单点：平台停服或改权重公式，子网激励即失效，链上权重只是平台结果的镜像；③ 对抗样本的双刃性：公开红队语料可能被滥用于真实攻击，仓库以合成数据与机制描述为主、未见真实目标信息，但分发边界靠运营方自律；④ 验证者白名单准入使验证集可能被运营方控制，Yuma 的去中心化假设在此被削弱。

## 06 商业价值

Agent 安全评测/guard 是真实企业需求（客服、编程、办公 Agent 上线前的安全测试），红队数据集 + 自动判定流水线可产品化为评测服务；但公开可验证的付费客户、定价与收入未找到，标注未核验。可持续性边界：若 guard 模型与数据集不开源或不对外售卖，子网产出主要沉淀在运营方资产内，排放的外部价值回流路径不清晰。

## 扩展资料

- **官方文档**：仓库 README、`docs/chutes-and-openrouter.md`、`LOCAL-GUARD.md`、https://trishool.ai
- **核心评分与激励源码位置**：`neurons/validator.py`（评测与权重循环）、`alignet/validator/platform_api_client.py`（平台 API）、`alignet/validator/eval_ground_truth.py`（ground truth 注入）、`alignet/base/utils/weight_utils.py`（权重归一化）、`tri-check/src/judge.ts`（judge 判定）、`scripts/generate_trishool_eval_fixtures.py`（合成夹具）
- **相关论文或技术报告**：未见公开技术报告，标注未核验
