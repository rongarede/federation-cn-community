# 白话 Commit-Reveal 与 Liquid Alpha：防抄作业的两个机制

> **文档信息**：社区原创机制科普｜撰写日期：`2026-12-17`｜贡献者：mia03ther（MIA_Ether）｜官方概念文档见 [Learn Bittensor：Commit Reveal](https://learnbittensor.org/concepts/scoring-rewards/commit-reveal) 与 [Liquid Alpha](https://learnbittensor.org/concepts/scoring-rewards/liquid-alpha)。
> **研究边界**：本文只做协议机制科普（验证者权重为什么会被抄、链上如何防抄），不涉及代币交易指导、投资推荐或收益测算。文中的算例全部使用假设数字，仅用于演示机制；协议参数以官方文档与链上超参数为准，本文标注的默认值可能随治理调整。

> **导读**：Bittensor 里验证者的工作是给矿工打分（提交权重），Yuma 共识按质押加权汇总，验证者因「与共识一致」拿到分红。问题是：权重矩阵是公开的，偷懒的验证者完全可以不评估矿工，直接抄别人的权重——这叫**权重复制（weight copying）**。Commit-Reveal 和 Liquid Alpha 是链上防抄的两个互补机制：前者把权重「锁进时间胶囊」，让你只能抄到过期答案；后者让分红依赖长期积累的 bond（纽带），抄一时也抄不来长期信用。这篇用大白话讲清两者怎么配合，最后给一个假设算例。

---

## 一、先说人话：抄权重为什么赚钱

每个子网里，验证者独立评估矿工、提交一串权重（给每个矿工多少分）。Yuma 共识把所有验证者的权重按质押加权汇总成共识，矿工按共识分排放，验证者的分红则取决于自己的权重与共识有多接近（以及下文的 bond）。

权重矩阵必须公开——排放分配要透明可验证。但公开就意味着可抄：

- 诚实验证者要跑评估管线：发请求、收集矿工响应、打分，成本不低；
- 抄者什么都不跑，读链上现成的权重矩阵，抄一份「质押加权中位数」交上去。

更糟的是，抄者的权重天然贴近共识（它抄的就是共识的原料），历史上抄者的 vtrust（验证者信任分）和单位质押分红甚至**高于**被抄的诚实验证者。长此以往，没人愿意真评估，子网的评分质量崩塌，矿工激励也随之失效。官方文档把这称为权重复制问题，并明确 Commit-Reveal 就是为它而设。

一句话：**透明是排放公平的前提，但透明也给抄作业开了门**。两个机制的任务，是在不牺牲透明的前提下让抄作业不赚钱。

## 二、Commit-Reveal：先交卷，再公布答案

Commit-Reveal 的思路和考试一样：**所有人先把答卷封好交上去，之后才统一公布**。你交卷时看不到别人的答案，想抄也无从抄起。

具体流程（当前实现为 drand 时间锁加密版）：

1. **Commit（提交）**：验证者照常调用 `set_weights`，但权重在本地被 drand 时间锁加密——加密绑定到一个未来的 drand 随机数轮次，在该轮次到来之前，**任何人（包括提交者自己）都无法解密**。链上存的只是密文。
2. **Concealment（隐藏期）**：等待 `commit_reveal_period` 个 tempo（子网超参数，默认 1 个 tempo；子网所有者可调）。期间权重不可见。
3. **Reveal（揭示）**：期限一到，链自动用该轮 drand 脉冲解密并应用权重，纳入 Yuma 共识。**没有手动揭示步骤**——早期版本需要验证者自己回来揭示，抄者会挑对自己 vtrust 有利时才揭示（选择性揭示攻击），现版用自动揭示堵死了这个口子。

关键点：抄者能看到的权重，永远至少过期一个隐藏期。如果这段时间里矿工排名变了（新矿工上线、老矿工掉线、模型升级），抄过期权重就会偏离当前共识，vtrust 和分红一起受损。

### 它的前提：排名必须真的在变

官方文档反复强调一个 caveat：Commit-Reveal 只在**矿工表现随时间变化**时有效。如果某个子网的任务静态、矿工排名几周不动，过期权重依然准确，抄作业照样赚钱。所以防抄的另一半在子网设计：任务要持续变化、要求矿工不断改进，让「昨天的答案」自然贬值。隐藏期拉长（调大 `commit_reveal_period`）能放大过期惩罚，但也让诚实验证者的反馈变慢——矿工改了模型，要等更久才在分数上体现，这是子网所有者的权衡。

另外注意：Commit-Reveal 是**按子网开关**的超参数（`commit_reveal_weights_enabled`，默认开启），开启时链会拒绝明文 `set_weights`；SDK 与 btcli 会自动走加密提交路径，验证者操作上无感。

## 三、Liquid Alpha：分红看长期信用，不看一时贴合

先补一个概念：**bond（纽带）**。每个「验证者—矿工」配对都有一个 bond 值，每轮 Yuma 共识更新一次：把本轮权重与历史 bond 按指数移动平均（EMA）混合。bond 越强，验证者从该矿工排放中分到的分红份额越高。也就是说，分红不只看你这轮权重贴不贴共识，还看你**长期**有没有持续给对的人高分。

EMA 的混合比例由参数 alpha 控制（注意：此 alpha 是 EMA 系数，与 dTAO 的子网代币 Alpha 无关，纯属同名）：

```text
新 bond = alpha × 本轮权重 + (1 - alpha) × 旧 bond
```

- alpha 大（默认上限 0.9）：bond 快速跟随新权重，「信任」建立得快；
- alpha 小（默认下限 0.7）：bond 变化慢，更看重历史。

没有 Liquid Alpha 时，所有 bond 共用一个固定 alpha。**Liquid Alpha 把 alpha 变成每个矿工一个、自适应调整的值**（又称 consensus-based weights，Bittensor 7.3 引入）：当验证者对某矿工的权重与 bond 贴近共识时，该矿工的 alpha 被推向高位，bond 积累加速；当评分与共识发散时，alpha 降向低位，bond 积累放慢。子网通过超参数 `liquid_alpha_enabled` 开关，上下限可由子网所有者在限定范围内调整。

它防抄的逻辑是**时间**：bond 靠 EMA 一轮轮攒，抄者从零 bond 起步，即使每轮都抄到贴近共识的权重，分红份额也追不上已经诚实评分很多轮的验证者——信用没法速成。官方工作论文《Amplifying the Weight-copying Penalty in Bittensor》（Opentensor，2024-07）正是为此提出自适应 alpha：放大抄者与诚实验证者之间的分红差距，直到抄作业不如真评估（或不如把质押委托给真评估的验证者）。

## 四、两者怎么配合

| | Commit-Reveal | Liquid Alpha |
| :--- | :--- | :--- |
| 防的是什么 | 抄到**当期**权重 | 抄到权重也拿不到**当期分红** |
| 手段 | drand 时间锁加密，权重过期才可见 | per-miner 自适应 EMA，bond 靠长期积累 |
| 抄者的处境 | 只能抄过期答案，排名一变就偏离共识 | bond 从零攒起，分红长期落后诚实验证者 |
| 前提/局限 | 矿工排名须随时间变化 | 需要足够多轮次才能拉开差距 |

一个管「看不见」，一个管「拿不到」：Commit-Reveal 让抄者信息滞后，Liquid Alpha 让抄者即使信息跟上、收益也跟不上。两者叠加，独立评估才重新成为验证者的最优策略。

## 五、假设算例：抄者为什么追不上

以下数字全部为假设，仅演示 EMA 积累的速度差。假设某矿工每轮权重恒为 1.0（满分），两位验证者都每轮提交 1.0；诚实验证者 A 已评分多轮，bond 已积累到 0.95；抄者 B 刚入场，bond 从 0 开始。取 alpha = 0.9（高位）：

```text
B 第 1 轮后 bond = 0.9 × 1.0 + 0.1 × 0    = 0.900
B 第 2 轮后 bond = 0.9 × 1.0 + 0.1 × 0.900 = 0.990
```

看起来两轮就追平了？但真实场景里权重不是恒定满分：矿工排名每轮都在变，抄者抄的是**过期**权重（Commit-Reveal 的隐藏期），提交的权重与当期共识总有偏差。假设 B 每轮因信息滞后，权重有效值只有 0.7，而 A 实时评估、有效值 1.0；再设该矿工评分发散使 alpha 降到 0.7：

```text
B 第 1 轮后 bond = 0.7 × 0.7 + 0.3 × 0     = 0.490
B 第 2 轮后 bond = 0.7 × 0.7 + 0.3 × 0.490 = 0.637
B 第 3 轮后 bond = 0.7 × 0.7 + 0.3 × 0.637 = 0.681
B 长期上限       → 0.700（收敛到其权重有效值）
A 长期上限       → 1.000
```

结论很直白：bond 的长期上限就是你权重质量的长期水平。抄者的信息滞后被 EMA 固化成永久的 bond 折扣，分红份额长期差一截——这正是两个机制叠加想达到的效果。反过来，若子网排名静止（B 的过期权重有效值也变成 1.0），折扣消失，防抄失效，这与第二节的 caveat 完全一致。

## 六、常见误解

- **「Commit-Reveal 是哈希承诺、要自己揭示」**：那是早期版本。现版是 drand 时间锁加密 + 链上自动揭示，无手动揭示、无选择性揭示空间。
- **「Liquid Alpha 是子网代币的流动性机制」**：不是。此处的 alpha 是 bond EMA 的混合系数，与 dTAO 的 Alpha 代币、流动性池无关（子网代币机制见[白话 dTAO](./dtao-plain-guide.md)）。
- **「开了 Commit-Reveal 就没人能抄」**：排名静止的子网依然可抄。机制抬高了抄的成本与风险，子网任务设计（持续变化的评分目标）才是另一半防线。
- **「权重隐藏了，排放就不透明了」**：隐藏只是延迟一个隐藏期，揭示后权重照常公开可查，透明性是推迟而非取消。

## 出处与核验

- Learn Bittensor 官方概念文档：[Commit Reveal](https://learnbittensor.org/concepts/scoring-rewards/commit-reveal)、[Liquid Alpha](https://learnbittensor.org/concepts/scoring-rewards/liquid-alpha)、[The Weight Copying Problem](https://guides.learnbittensor.org/learn/weight-copying-in-bittensor)（核验日期：`2026-12-17`）
- Bittensor 官方文档：[Validating](https://www.bittensor.com/docs/guides/validating)（commit-reveal 流程、选择性揭示攻击、超参数说明）
- Opentensor 工作论文：*Amplifying the Weight-copying Penalty in Bittensor*（2024-07-12，liquid alpha 的原始提案）
- 文中默认值（`commit_reveal_period` 默认 1 tempo、liquid alpha 默认区间 0.7–0.9）引自上述官方文档；实际链上取值以各子网超参数为准，未逐子网核验。
