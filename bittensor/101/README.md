# Bittensor 101

## 概念与协议

- [白话 Yuma 共识：去中心化 AI 网络的博弈与分钱法则](./yuma-consensus-plain-guide.md)（原创）
- [白话 dTAO：子网池子、Alpha 定价与排放算例](./dtao-plain-guide.md)（原创）
- [白话 Commit-Reveal 与 Liquid Alpha：防抄作业的两个机制](./commit-reveal-liquid-alpha-guide.md)（原创）
- [btcli 与矿工常见报错排障合集](./btcli-miner-troubleshooting-faq.md)（原创，排障 FAQ）
- [白话质押与委托：TAO 如何变成子网的信任票](./staking-delegation-plain-guide.md)（原创）
- [验证者经济学：权重、债券与排放的博弈](./validator-economics-guide.md)（原创）
- [Bittensor 白皮书](https://bittensor.com/whitepaper)
- [Learn Bittensor](https://learnbittensor.org/) · [Yuma 共识文档](https://learnbittensor.org/concepts/scoring-rewards/yuma-consensus)
- [OpenTensor BITs](https://github.com/opentensor/bits)

| 术语 | 说明 |
| :--- | :--- |
| `netuid` | 子网编号 |
| `UID` | 节点在子网内的槽位号 |
| `coldkey` | 管理资产与质押的主密钥（离线保存） |
| `hotkey` | 矿工/验证者运行节点和签名用的操作密钥 |
| `Miner` | 执行任务并返回结果的节点 |
| `Validator` | 出题、评分并向链上提交权重的节点 |
| `Subnet Owner` | 子网发起方，定义任务接口与评分规则 |
| `dTAO` | Dynamic TAO，子网独立建池并按市场定价分配排放 |

## 链上数据与文档

- [Taostats](https://taostats.io) · [子网列表](https://taostats.io/subnets) · [验证者](https://taostats.io/validators)
- [TaoMarketCap](https://taomarketcap.com/)
- [Bittensor 官方文档](https://www.bittensor.com/docs)

## 课程与实操

- 共学营手册：[14 天开发者实战与零基础学习手册](../camp/README.md)
- 互动课：[HackQuest Bittensor Learning Track](https://www.hackquest.io/zh-cn/learning-track/Bittensor)
- Bilibili 中文课：[01 网络与架构](https://www.bilibili.com/video/BV1dPh76HE7c/) · [02 钱包与密钥](https://www.bilibili.com/video/BV1nHpq6AESn/) · [03 子网与链上数据](https://www.bilibili.com/video/BV1sKWt6jESr/) · [06 典型 AI 子网](https://www.bilibili.com/video/BV14MWu6wErj/) · [08 验证者评分](https://www.bilibili.com/video/BV1x3Wu6FE8j/)
- 本地链与源码：[本地开发指南](https://www.bittensor.com/docs/guides/local-development) · [矿工指南](https://www.bittensor.com/docs/guides/mining) · [RaoFoundation/bittensor](https://github.com/RaoFoundation/bittensor) · [bittensor-subnet-template](https://github.com/RaoFoundation/bittensor-subnet-template)

## 外部精选导读

- [万字长文：Bittensor 生态完整指南](https://x.com/quack_builder/status/2049767255492403206) — Cameron Tao（中文，角色分工与核心逻辑全景入门）
- [Bittensor 核心机制拆解（上）：TAO 的 Emission 如何分配给 128 个子网](https://x.com/quack_builder/status/2056281732740206731) — Cameron Tao（中文，子网间排放分配拆解）
- [Bittensor 核心机制拆解（下）：Yuma 共识用 5 步给 Miner 发工资](https://x.com/quack_builder/status/2057421040649982326) — Cameron Tao（中文，Yuma 五步结算算例）
- [TAO 与道：Bittensor 生态的有为与无为](https://x.com/quack_builder/status/2052782487970160820) — Cameron Tao（中文，协议治理与生态演化）
- [Bittensor：AI + 区块链赛道龙头机制解析](https://foresightnews.pro/article/detail/60284) — Foresight News（中文，基础架构与子网角色导读）
- [Yuma Consensus Internals](https://www.bittensor.com/docs/internals/consensus) — Bittensor Docs（官方 Yuma 共识数学推导与裁剪细节）
- [How We Allocate Emissions](https://cruciblelabs.com/articles/how-we-allocate-emissions) — Crucible Labs（验证者视角：如何评估子网与分配权重）

进阶阅读：[子网拆解](../subnets/README.md) · [深度研报](../reports/README.md) · [学术文献库](../../literature/README.md)
