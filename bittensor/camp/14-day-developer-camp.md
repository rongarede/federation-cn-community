# Bittensor 14 天开发者共学营学习手册

本手册整理自 Bittensor 中文社区 14 天开发者实战共学营，基于 `bittensor` 11.x（Python SDK 与 `btcli` 11.x）编写，适合具备基础命令行与 Python 经验的开发者按 14 天节奏自学或跟营实操。

> 本手册只讨论协议规则、工程实现与基础设施成本测算，不构成代币交易、投资或收益测算建议。零编程基础的读者请看 [14 天零基础共学手册](./14-day-beginner-camp.md)。

## 学习路线与配套环境

两周内容分为两个阶段：

- **第一周**（Day 01–07）：看懂生态与规则。配好钱包和命令行，读懂链上元图，理解 Yuma 共识与防抄权重机制，完成子网选型与基础设施成本核算。
- **第二周**（Day 08–14）：在本地教学链上走通矿工与验证者全流程。依次完成本地子网创建、节点注册、矿工签名鉴权、代码排错提分、验证者 EMA 权重上链，最后用 PM2 和 Docker 完成进程守护与容器化封装。

第二周采用本地教学链有两个原因：一是公开测试网上很难获得足够质押以拿到验证许可（`validator_permit`），无法完整演练权重上链；二是本地链自带测试 TAO，每一步都能看到真实的链上状态与出块结果。公开测试网在 Day 08 保留为选做体验。

### 前置环境与配套资料

- **配套脚本与 Notebook**：共学营本地链脚本、Yuma 模拟器与交互式 Notebook（含 `TODO 0`–`TODO 4` 编程练习）随当期共学营发放；如自行搭建本地链，可直接参考官方 [Local Development](https://www.bittensor.com/docs/guides/local-development) 与 [bittensor-subnet-template](https://github.com/RaoFoundation/bittensor-subnet-template)。
- **操作系统与依赖**：macOS 或 Linux（Windows 请使用 WSL 2 或 Linux 云主机），Python `3.10–3.14`；第二周需提前安装 Docker 与 PM2。
- **版本说明与旧版迁移**：安装步骤、11.x 参数对照与常见问题见 [Bittensor 11.x 环境安装与版本说明](./environment-setup.md) 及官方 [Migration Guide](https://www.bittensor.com/docs/migration)。
- **延伸参考**：[补充教学视频清单](./supplementary-videos.md) · [矿工日常运营与收支记录模板](./miner-ops-log-template.md) · [白话 Yuma 共识](../101/yuma-consensus-plain-guide.md)。

### 配套视频课安排

| 课次 | 内容 | 视频链接 | 对应日程 |
| :--- | :--- | :--- | :--- |
| 第 01 课 | Bittensor 101：生态与角色全景 | [Bilibili 第 01 课](https://www.bilibili.com/video/BV1dPh76HE7c/) | Day 01 |
| 第 02 课 | 参与前的准备：钱包、工具与网络 | [Bilibili 第 02 课](https://www.bilibili.com/video/BV1nHpq6AESn/) | Day 02 |
| 第 03 课 | TAO、Alpha 与质押参与 | [Bilibili 第 03 课](https://www.bilibili.com/video/BV1sKWt6jESr/) | Day 03 |
| 第 06 课 | 成为矿工：选择子网与首次运行 | [Bilibili 第 06 课](https://www.bilibili.com/video/BV14MWu6wErj/) | Day 06（前半）、Day 09（后半） |
| 第 07 课 | 矿工运营：评分、成本与故障处理 | [Bilibili 第 07 课](https://www.bilibili.com/video/BV1UKWu6YEw5/) | Day 10 |
| 第 08 课 | 成为验证者：评价工作与提交权重 | [Bilibili 第 08 课](https://www.bilibili.com/video/BV1x3Wu6FE8j/) | Day 11 |

Day 05 的 Yuma 共识通过官方文档与本地模拟器学习；第 08 课完整验证者流程放在 Day 11，在跑通矿工后再切换视角。

### 官方文档与常用工具速查

| 主题 | 文档与工具链接 | 对应日程 |
| :--- | :--- | :--- |
| 新旧版本迁移 | [Bittensor Migration Guide](https://www.bittensor.com/docs/migration) | 全程参考（Day 02 重点） |
| 钱包与密钥安全 | [Wallets and Keys](https://www.bittensor.com/docs/concepts/wallets) | Day 02 |
| 区块与子网浏览器 | [Taostats](https://taostats.io) · [Subnets 子网列表](https://taostats.io/subnets) | Day 02–04、06 |
| 动态 TAO（dTAO） | [Dynamic TAO 概览](https://learnbittensor.org/concepts#dynamic-tao) · [Subnet Pool 机制](https://learnbittensor.org/concepts/dynamic-tao/subnet-pool) | Day 03 |
| 挖矿生命周期与淘汰 | [Mining in Bittensor](https://www.bittensor.com/docs/guides/mining) | Day 03、08–10 |
| 子网注册费（Burn） | [Registration Burn](https://www.bittensor.com/docs/guides/mining/burn) | Day 03、08 |
| 排放与奖励计算 | [Emissions](https://www.bittensor.com/docs/concepts/emissions) | Day 03、04、11 |
| 元图（Metagraph）查询 | [The Client](https://www.bittensor.com/docs/concepts/client) · [Query Metagraph](https://www.bittensor.com/docs/query/metagraph) | Day 04、11 |
| Yuma 共识算法 | [Yuma Consensus](https://learnbittensor.org/concepts/scoring-rewards/yuma-consensus) | Day 05 |
| 验证者与 Commit-Reveal | [Validating in Bittensor](https://www.bittensor.com/docs/guides/validating) | Day 05、11 |
| 矿工与验证者签名通信 | [Signed Requests](https://www.bittensor.com/docs/guides/signed-requests) | Day 09–11 |
| 本地教学链部署 | [Local Development](https://www.bittensor.com/docs/guides/local-development) | Day 08 |
| 公开测试网水龙头 | [TaoSwap Testnet Faucet](https://taoswap.org/testnet-faucet) | Day 08（选做） |
| 推理类子网仓库 | [SN64 Chutes Miner](https://github.com/chutesai/chutes-miner) · [SN1 Apex](https://github.com/macrocosm-os/apex) | Day 06 |
| 数据类子网文档 | [SN13 Data Universe Miner Guide](https://github.com/macrocosm-os/data-universe/blob/main/docs/miner.md) | Day 06 |
| 云 GPU 算力报价 | [Runpod Pricing](https://www.runpod.io/pricing) · [Lambda Cloud Pricing](https://docs.lambda.com/public-cloud/on-demand/) · [Lium](https://lium.io/) | Day 06 |
| PM2 进程守护与日志 | [PM2 Quick Start](https://pm2.keymetrics.io/docs/usage/quick-start/) · [pm2-logrotate](https://github.com/keymetrics/pm2-logrotate) | Day 12 |
| Docker 容器化部署 | [Docker Get Started](https://docs.docker.com/get-started/) · [Docker Compose GPU Support](https://docs.docker.com/compose/how-tos/gpu-support) | Day 13 |

## 第一周：看懂规则，配好工具，算清成本

### Day 01：Bittensor 全景与角色分工

理清 Bittensor 网络的三层架构和四类角色（子网拥有者、验证者、矿工、用户）如何协作，走通从用户发起请求到矿工拿到链上奖励的完整流程，分清主网代币 `TAO` 与子网专属代币 `Alpha` 的区别。

**学习资源**：[Bittensor 101 第 01 课](https://www.bilibili.com/video/BV1dPh76HE7c/)（约 31 分钟）

**验收题目**

1. 画出子网拥有者、验证者、矿工、用户之间的关系图，写清每个角色做什么。
2. 画一张从用户发出请求到矿工拿到奖励的流程图，至少 5 步。
3. 用一句话说明 `TAO` 和子网 `Alpha` 的区别。

### Day 02：钱包与 btcli 11.x 命令行

配好 `bittensor` 11.x 开发环境，创建浏览器插件钱包与命令行钱包，掌握冷热密钥分离（Coldkey 管资产、Hotkey 管签名），并用 `btcli` 11.x 和 Taostats 查询主网子网运行参数。

**学习资源**：[Bittensor 101 第 02 课](https://www.bilibili.com/video/BV1nHpq6AESn/) · [环境安装与版本说明](./environment-setup.md) · [Wallets and Keys](https://www.bittensor.com/docs/concepts/wallets) · [Migration Guide](https://www.bittensor.com/docs/migration) · [Taostats 子网列表](https://taostats.io/subnets) · Notebook `TODO 0`

**验收题目**

1. 安装 [Talisman](https://talisman.xyz) 新建教学钱包，截图 `5` 开头的 Bittensor 格式公开地址（切勿截图助记词），并在 Taostats 打开 64 号子网页面。
2. 按 [环境安装与版本说明](./environment-setup.md) 安装 `bittensor` 11.x，用 `btcli wallet create -w camp` 创建命令行钱包，再执行 `btcli config set wallet camp` 和 `btcli config set network finney`。在一张终端图里截出 `btcli --version`（需显示 `11.x`）、`btcli wallet list` 和 `btcli config get`。
3. 截图 `btcli -n finney subnets show 64` 的输出，指出 64 号子网的 tempo、注册价格和席位数；并把下面这条 9.x 旧版命令改写成 11.x 写法：

   ```bash
   btcli wallet overview --wallet.name camp --subtensor.network test --no-prompt
   ```

4. 回答：coldkey 和 hotkey 分别管什么？为什么矿工服务器上只放 hotkey？

### Day 03：dTAO、注册费与末位淘汰

理解动态 TAO（dTAO）子网池机制、动态变化的注册销毁费（Registration Burn）、新手保护期（Immunity Period）以及席位满员时的末位淘汰排序（Pruning Score）。

**学习资源**：[Bittensor 101 第 03 课](https://www.bilibili.com/video/BV1sKWt6jESr/) · [Dynamic TAO 概览](https://learnbittensor.org/concepts#dynamic-tao) · [Subnet Pool 机制](https://learnbittensor.org/concepts/dynamic-tao/subnet-pool) · [Mining](https://www.bittensor.com/docs/guides/mining) · [Registration Burn](https://www.bittensor.com/docs/guides/mining/burn) · [Emissions](https://www.bittensor.com/docs/concepts/emissions) · Notebook `TODO 1`

**验收题目**

1. 任选一个主网子网，用命令（或 Notebook 中的 `sub.subnets.burn` 与 `sub.hyperparameters.immunity_period`）查出并截图：
   - 当前注册价格：`btcli query burn --netuid <编号>`
   - 新手保护期：`btcli query immunity-period --netuid <编号>`（区块数，按每块 12 秒换算成小时）
   - 子网席位是否已满：`btcli subnets show <编号>`
2. 根据 Mining 文档回答：注册费退不退？什么情况下才会发生淘汰？淘汰时链按什么排序（提示：`pruning score`）？

### Day 04：读懂链上元图 Metagraph

把区块浏览器 Taostats 的界面数据与命令行 `btcli query metagraph` 的底层字段一一对应，通过 `incentive`、`dividends`、`validator_permit` 和 `emission` 识别节点角色并估算单日产出。

**学习资源**：[The Client](https://www.bittensor.com/docs/concepts/client) · [Query Metagraph](https://www.bittensor.com/docs/query/metagraph) · [Emissions](https://www.bittensor.com/docs/concepts/emissions) · [Taostats](https://taostats.io) · Notebook `TODO 2`

**验收题目**

1. 选定同一个子网，分别截图 Taostats 页面和 `btcli query metagraph --netuid <编号>`（或 Notebook 元图查询表格）的输出，标出同一个节点在两边的对应行。
2. 圈出一个矿工和一个验证者，说明你是根据哪些字段判断的（`incentive`、`dividends`、`validator_permit`）。
3. 查阅文档，写出 `emission` 字段的单位和统计周期，再估算这个矿工一天的产出（可在 Notebook 完成 `TODO 2` 计算）。

### Day 05：Yuma 共识与 commit-reveal

运行本地 Yuma 共识模拟器观察异常权重如何被多数质押截断、偏离共识的验证者分红如何下降，并掌握 Commit-Reveal 机制防抄权重的原理与边界。

**学习资源**：[Yuma Consensus](https://learnbittensor.org/concepts/scoring-rewards/yuma-consensus) · [白话 Yuma 共识](../101/yuma-consensus-plain-guide.md) · [Validating（Commit-reveal 一节）](https://www.bittensor.com/docs/guides/validating) · 配套模拟器 `tools/day05_yuma_sim.py`

**验收题目**

1. 运行 `python tools/day05_yuma_sim.py`：观察一个验证者给自己的小号打满分、其他验证者打 0 分时，异常打分如何被削减、该验证者的分红如何下降并截图。模拟器是简化模型，写出它省略了真实机制中的哪一项。
2. 用 `btcli query commit-reveal-enabled --netuid 64` 查 64 号子网是否开启 commit-reveal 并截图。
3. 根据文档回答：commit-reveal 为什么能限制抄权重？文档里提到它在什么情况下防不住？

### Day 06：子网选型与成本测算

对比推理类子网（SN64 Chutes / SN1 Apex）和数据类子网（SN13 Data Universe）的交付物、验证者评分规则与硬件门槛，结合公开云 GPU 报价做一次技术基础设施预算测算。

**学习资源**：[Bittensor 101 第 06 课](https://www.bilibili.com/video/BV14MWu6wErj/)（前半部分：子网任务、评分规则、运行条件） · [SN64 Chutes Miner](https://github.com/chutesai/chutes-miner) · [SN1 Apex](https://github.com/macrocosm-os/apex) · [SN13 Data Universe Miner Guide](https://github.com/macrocosm-os/data-universe/blob/main/docs/miner.md) · [Runpod Pricing](https://www.runpod.io/pricing) · [Lambda Cloud Pricing](https://docs.lambda.com/public-cloud/on-demand/) · [Lium](https://lium.io/)

**验收题目**

1. 选一个推理类子网（SN64 或 SN1）和数据类子网 SN13，填写下表：

   | 对比项 | 推理类子网 | SN13 |
   | :--- | :--- | :--- |
   | 矿工交付什么 | | |
   | 验证者按什么打分（至少 2 条） | | |
   | 硬件要求 | | |
   | 当前注册价格 | | |
   | 按 Runpod / Lambda / Lium 估算月成本 | | |

2. 假设月度基础设施预算为 200 美元，你会先选哪一个？从成本、技术门槛、得分稳定性三个维度说明理由。
3. 选做：注册 Chutes 账户，拿到 API Key 和可用模型名，第二周可接入矿工测试。

### Day 07：第一周复盘与本地链预热

补齐前 6 天未完成的练习，并启动 Docker 预拉本地教学链镜像，确保第二周代码实操环境就绪。

**学习资源**：配套环境自检脚本 `tools/day07_check_env.py`

**验收题目**

1. 查漏补缺，补齐 Day 01–06 未完成的题目。
2. 安装并启动 Docker，运行 `python tools/day07_check_env.py --pull-image`（提前拉好本地教学链镜像，避免 Day 08 卡下载），截图确认所有检查项通过。
3. 在学习笔记或社区讨论中提出一个具体技术问题（例如某个子网的评分漏洞设计、矿工延迟优化或硬件选型取舍）。

## 第二周：在本地教学链上做矿工和验证者

> 第二周教学子网任务为中文材料结构化提取：验证者发出一段中文快讯，要求矿工提取项目名称、融资金额、领投机构、子网编号四个字段，并为每个非空字段附上原文原句；原文未提及的字段必须填空值。验证者自动核验原句是否真出自原文、字段是否准确以及响应耗时。

### Day 08：启动本地教学链并注册身份

在本地启动 12 秒出块的 Subtensor 教学链，通过脚本创建教学子网、注册验证者与三个矿工（你的矿工加两个陪练节点）并完成质押，观察注册价格动态变化与 `validator_permit` 归属。

**学习资源**：[Local Development](https://www.bittensor.com/docs/guides/local-development) · [Mining（注册一节）](https://www.bittensor.com/docs/guides/mining) · [Registration Burn](https://www.bittensor.com/docs/guides/mining/burn) · [TaoSwap Testnet Faucet](https://taoswap.org/testnet-faucet) · 配套脚本 `scripts/start_localnet.sh`、`scripts/setup_localnet.sh` · Notebook `TODO 3` · 排障复盘：[Day 08 本地链初始化异常排查 Q&A](./day08-localnet-init-troubleshooting.md)

**验收题目**

1. 运行 `bash scripts/start_localnet.sh` 启动本地链（12 秒出块模式），再运行 `bash scripts/setup_localnet.sh` 创建教学子网、注册节点并给验证者质押。截图脚本最后的 `btcli wallet registrations`（或 Notebook 中 `sub_local.neurons.uid`）输出，标出你的矿工 UID。
2. 执行 `btcli query metagraph --netuid 2 --network local`，截图并指出：哪个 UID 拥有验证许可（`validator_permit`）？为什么矿工没有？
3. 回答：注册时链上提示的价格，下一个人注册时会怎么变化？（提示：注册价格每块衰减，每成功注册一次就上涨。）
4. 选做：前往 [TaoSwap Testnet Faucet](https://taoswap.org/testnet-faucet) 领取公开测试网 TAO，在公开测试网（`--network test`）任选一个开放注册的子网完成一次注册并记录交易结果。

### Day 09：跑起矿工并完成首次交付

将矿工的网络端点（`ip:port`）登记上链，与两个陪练矿工一起接收验证者发出的签名请求，走通首次评测并定位日志报错。

**学习资源**：[Bittensor 101 第 06 课](https://www.bilibili.com/video/BV14MWu6wErj/)（后半部分） · [Signed Requests](https://www.bittensor.com/docs/guides/signed-requests) · [Mining](https://www.bittensor.com/docs/guides/mining) · 配套代码 `arena/day09_10_miner/camp_miner.py`、`arena/day09_10_miner/practice_bots.py`

**验收题目**

1. 在两个终端分别启动你的矿工和两个陪练矿工（启动时会自动把各自的 `ip:port` 登记上链）：
   - 终端 1：`python arena/day09_10_miner/camp_miner.py --serve`
   - 终端 2：`python arena/day09_10_miner/practice_bots.py`

   再用 `btcli query metagraph --netuid 2 --network local` 截图，确认三个矿工 UID 均已登记 `ip:port`。

2. 在终端 3 运行验证者（仅评分）：`python arena/day11_validator/camp_validator.py --score-only`。截图两处：
   - 你的矿工日志：收到哪个验证者 hotkey 的签名请求、发生了什么报错
   - 验证者输出：你和两个陪练矿工各得多少分、扣分原因是什么
3. 回答：
   - 为什么链会拒绝把 `127.0.0.1` 写成端点？开着代理软件时，为什么自动探测到的 IP（如 `198.18.x.x`）可能不能用？
   - 矿工怎样判断一个请求真的来自有验证许可的验证者？（提示：`bt.http_auth.verify` 签名校验 + 查元图 `validator_permit`。）

### Day 10：矿工排错与得分优化

用诊断脚本排查端口监听、端点一致性、`ulimit -n` 以及无许可请求的 403 拦截，再修复 `camp_miner.py` 里的两处缺陷，让矿工得分超过两个陪练节点。

**学习资源**：[Bittensor 101 第 07 课](https://www.bilibili.com/video/BV1UKWu6YEw5/) · [Signed Requests](https://www.bittensor.com/docs/guides/signed-requests) · [Mining](https://www.bittensor.com/docs/guides/mining) · [矿工日常运营与收支记录模板](./miner-ops-log-template.md) · 配套脚本 `arena/day09_10_miner/diagnose_node.py` · 参考解析（卡壳时查阅）`solutions/DAY10_MINER_FIXES.md`

**验收题目**

1. 保持矿工运行，执行 `python arena/day09_10_miner/diagnose_node.py --test-403`，截图：
   - 本机端口监听、链上登记端点一致性、`ulimit -n` 三项检查结果
   - 第 4 项用无验证许可的 hotkey 请求你的矿工时，矿工返回 `HTTP 403 Forbidden` 的拦截结果
2. 修复 `camp_miner.py` 里的两个缺陷（提示：查看 `make_evidence` 和 `extract_field`）。Day 09 的运行结果里，你的矿工会被判依据不在原文中或直接报 `HTTP 500`。修改代码并重启矿工后，再次运行 `python arena/day11_validator/camp_validator.py --score-only`，记录：
   - 你修改了哪几行代码
   - 修复后连续 3 轮的得分截图（你的矿工得分高于两个陪练矿工）
3. 回答：真实子网里，矿工在线却一直收不到请求，按顺序列出你会检查的 3 个地方。

### Day 11：成为验证者并提交权重

切换为验证者视角，跑通派题评分、EMA 历史平滑和权重归一化上链流程，并在 Commit-Reveal 解密生效后观察链上权重与矿工 `incentive` 排放变化。

**学习资源**：[Bittensor 101 第 08 课](https://www.bilibili.com/video/BV1x3Wu6FE8j/) · [Validating](https://www.bittensor.com/docs/guides/validating) · [Emissions](https://www.bittensor.com/docs/concepts/emissions) · [Query Metagraph](https://www.bittensor.com/docs/query/metagraph) · 配套脚本 `arena/day11_validator/camp_validator.py`、`arena/day11_validator/uid_monitor.py` · Notebook `TODO 4`

**验收题目**

1. 读懂 `camp_validator.py` 的完整流程（可在 Notebook 先完成 `TODO 4` 手写 EMA 与权重归一化练习），然后去掉 `--score-only` 运行 `python arena/day11_validator/camp_validator.py`，截图：
   - 第 1 步：验证者 UID、质押和验证许可
   - 第 3 步：每个矿工的本轮得分、移动平均分（EMA）和归一化权重
   - 第 4 步：链返回的提交结果（成功时的区块哈希）
2. 等待约 2 分钟（过一个 reveal 周期）后运行 `python arena/day11_validator/camp_validator.py --show-weights`，截图链上已解密生效的权重，并与第 1 题提交的比例对照。
3. 运行 `python arena/day11_validator/uid_monitor.py --rounds 3 --interval 12`，截图连续 3 次读取矿工的排名、`incentive`、上个 epoch 排放和保护期状态。
4. 回答：
   - 为什么验证者用移动平均分（EMA），而不是只看最新一轮？
   - 开启 commit-reveal 的子网上，提交权重后立刻读回，为什么还看不到新权重？

### Day 12：用 PM2 守护矿工进程

使用 PM2 统一托管矿工、陪练和监控进程，演练异常退出后的自动拉起，并用 `pm2-logrotate` 限制日志文件体积。

**学习资源**：[PM2 Quick Start](https://pm2.keymetrics.io/docs/usage/quick-start/) · [pm2-logrotate](https://github.com/keymetrics/pm2-logrotate) · 配套配置 `arena/day12_pm2/ecosystem.config.js`

**验收题目**

1. 用 `pm2 start arena/day12_pm2/ecosystem.config.js` 同时守护矿工、陪练和监控脚本，截图 `pm2 list` 确认进程均为 `online`。
2. `kill -9` 矿工进程 PID，截图 PM2 自动重启（重启次数 `↺` 加 1），再运行一次验证者确认矿工恢复服务。
3. 配置 `pm2-logrotate`，设置单个日志最大 50MB，截图配置结果。

### Day 13：用 Docker 容器化封装

将矿工封装进 Docker 容器运行，用 `.dockerignore` 隔离敏感文件，以只读挂载（`:ro`）向容器提供热密钥，并打通容器访问宿主机本地链的网络路径。

**学习资源**：[Docker Get Started](https://docs.docker.com/get-started/) · [Docker Compose GPU Support](https://docs.docker.com/compose/how-tos/gpu-support) · 配套目录 `arena/day13_docker/`

**验收题目**

1. 先停掉 PM2 里的宿主机矿工，再用 `docker compose -f arena/day13_docker/docker-compose.yml up -d --build` 启动矿工容器，截图 `docker compose ps`，再跑一次验证者确认容器里的矿工能正常得分。
2. 截图 `docker-compose.yml` 中的 `volumes` 配置（钱包目录以只读 `:ro` 方式挂进容器），并说明 `.dockerignore` 防止了什么。
3. 回答：容器里的矿工要连宿主机上的本地链，链地址应该怎么填？如果换成需要 GPU 的子网，compose 文件要加什么？

### Day 14：结营验收

整理两周的实战记录或踩坑总结，以下两类交付物任选其一（也可填写 [矿工日常运营与收支记录模板](./miner-ops-log-template.md) 留档）：

**方案 A：完整运行记录**（汇总 Day 08–13 的实操结果）

1. 本地教学链上的注册结果和元图中登记的端点
2. 矿工修复前后的得分对比
3. 验证者的提交结果，以及读回的链上生效权重与矿工 `incentive`
4. 矿工在 PM2 或 Docker 中稳定运行，监控脚本持续输出

**方案 B：学习笔记与避坑手册**

1. 每天至少 3 条核心收获
2. 卡得最久的 3 个问题和解决过程
3. 给后来学习者的 5 条建议

## 参与当期共学营

本手册可随时自学。如需报名参与当期社区共学营、获取打卡通道与社群交流，可关注 [HackQuest Bittensor 中文社区](https://www.hackquest.io/zh-cn/my-community/Bittensor/Bittensor-%E4%B8%AD%E6%96%87%E7%A4%BE%E5%8C%BA)。社区共学营没有设置淘汰机制，可按个人节奏补齐任务；当期完课与优秀共建学员可获得官方结营证书与 Bittensor 社区定制周边、Bittensor 中文社区大使入选机会以及子网（Subnet）实习或就业推荐机会。
