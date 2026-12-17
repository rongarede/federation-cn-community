# Day 08 本地链初始化异常排查 Q&A

> 开发者共学营故障复盘（`2026-12-17`｜来源：`@yan`、`@ShuY`）：学员保留了原有本地链，从第 5 步逐个恢复注册。最终，验证者和三个矿工均在子网 2 获得 UID；第 6 至 8 步尚未核验。

## 本地链初始化异常排查

### Q1 初始化在哪一步中断？

学员在 Windows WSL2 中运行 `setup_localnet.sh`，第 3 步从 Alice 转出测试 TAO 时首次报错。调整转账参数后，脚本又在第 5 步注册角色时中断：

```text
shielded inner expiration is not yet finalized
burned_register must be submitted MEV-shielded
MEV shield is not active on this network (MevShield.NextKey is unset)
```

### Q2 为什么关闭 MEV Shield 后仍然失败？

学员关闭交易加密后通过了转账步骤，但当前版本要求 `burned_register` 加密提交。第 5 步需要恢复默认设置，去掉 `--no-mev-shield`。

### Q3 为什么先检查 WSL 环境？

先确认 Docker、虚拟环境和本地节点是否可用，避免在排查过程中改变多个变量。

| 检查项 | 学员环境 |
| :--- | :--- |
| 操作系统 | WSL 2.6.3.0 · Ubuntu 22.04.5 LTS |
| 资源 | 16 线程 · 内存 7.7 GiB · 可用 3.1 GiB |
| 课程环境 | Python 3.10.12 · Bittensor SDK / BTCLI 11.3.8 |
| 容器 | Docker 29.1.3 · `local_chain` 显示 `healthy` |
| 镜像 | `ghcr.io/raofoundation/subtensor-localnet:devnet` |
| 网络与子网 | `mirrored` · `ws://127.0.0.1:9944` · `netuid 2` |

基础环境未见明显异常。容器健康检查通过后，还需要单独核实链上的出块和注册状态。

## 如何判断本地链是否可用？

### Q4 启动命令末尾的 False 要改吗？

保留 `False`。课程启动脚本用它关闭 Fast Runtime，采用约 12 秒的出块模式。它不控制 MEV Shield。原容器使用 `--rm`，且未显式挂载链数据目录，停止容器可能丢失实验进度。

### Q5 区块高度相差两块，说明链卡住了吗？

四次采样中，最新区块高度 `best` 和最终确认高度 `finalized` 都曾推进：

| 时间（UTC） | best | finalized | 高度差 |
| :--- | :---: | :---: | :---: |
| `09:07:02` | 333 | 331 | 2 |
| `09:07:19` | 334 | 332 | 2 |
| `09:07:37` | 336 | 334 | 2 |
| `09:07:55` | 336 | 334 | 2 |

最后 18 秒两项读数相同，单凭这一次间隔无法认定链持续停滞。四次查询均返回了 `NextKey`，且公钥曾变化，但这不能保证之后提交交易时仍有可用公钥。

### Q6 哪项结果直接指向第 5 步？

```text
Validator  1 hotkey  · 0 registrations
Miner      3 hotkeys · 0 registrations
```

本地已有 `validator/default` 和 `miner` 的 `default`、`bot_fast`、`bot_slow` 四个热密钥。查询时它们都没有链上注册记录。

### Q7 为什么可以跳过前四步？

本次已经准备钱包、完成转账并创建教学子网，原链仍在运行。重跑可能重复转账、创建额外子网或覆盖 `.localnet/netuid`。

> 恢复前确认容器仍是原来的实例，目标子网确实存在。若链已重建，仅凭本地文件里的编号无法确认链上进度。

## 从第 5 步恢复注册

### Q8 手动查询时为什么找不到钱包？

初始化脚本退出后，脚本设置的变量不会传回当前终端。激活虚拟环境后，还需指定课程钱包目录。请在课程仓库根目录、同一个 WSL 终端执行：

```bash
source .venv/bin/activate
export BT_WALLET_PATH="$PWD/.localnet/wallets"
export BT_NETWORK=local
RPC=ws://127.0.0.1:9944
cat .localnet/netuid
btcli wallet list
```

### Q9 如何逐个恢复注册？

先用下方查询命令确认哪些角色尚未注册。本案例的子网编号为 `2`，其他学员应核对自己的编号。每次只执行一条缺失角色的注册命令，保留 MEV Shield。

```bash
btcli wallet registrations --network "$RPC" -w validator
btcli wallet registrations --network "$RPC" -w miner
```

```bash
# 验证者
btcli tx burned-register --network "$RPC" --netuid 2 \
  -w validator -H default -y

# 学员矿工
btcli tx burned-register --network "$RPC" --netuid 2 \
  -w miner -H default -y

# 陪练矿工一
btcli tx burned-register --network "$RPC" --netuid 2 \
  -w miner -H bot_fast -y

# 陪练矿工二
btcli tx burned-register --network "$RPC" --netuid 2 \
  -w miner -H bot_slow -y
```

> 每笔提交后重新查询对应钱包。目标热密钥在正确的 `netuid` 下获得 UID，才继续下一笔。出现报错时，按 Q11 判断是否可以重试。

## 相同命令为什么有时会失败？

### Q10 验证者第二次注册时发生了什么？

第一次提交时，客户端报告 `MevShield.NextKey is unset`。学员未改配置，再次执行同一条命令后，客户端返回了加密交易回执：

```text
extrinsic  387-0007
shielded   True

hotkey     netuid    uid
default    2         1
```

后续查询确认验证者已获得 `UID 1`。这说明至少一次提交时未能取得公钥，随后加密注册成功。公钥为何暂时不可用仍需节点日志验证。

### Q11 两种 MEV 报错分别怎么处理？

**情况 A：`MevShield.NextKey is unset`**

本次完整报错明确提示无法以未加密方式提交。可先等待 15～30 秒，再查询下一把公钥：

```bash
btcli query mev-shield-next-key --network ws://127.0.0.1:9944
```

若仍返回 `none`，继续等待并检查节点日志。确认该笔未提交、角色尚未注册且公钥恢复后，再有限重试当前角色。

**情况 B：`shielded inner expiration is not yet finalized`**

客户端尚未确认内部交易的过期状态。先等待几个区块，再按 Q9 查询对应钱包。已获得 UID 的角色可直接跳过。如果仍无法判定交易结果，保留交易编号、区块和日志，暂停重复提交。

### Q12 第五步最终完成了吗？

| 角色 | 热密钥 | netuid | UID |
| :--- | :--- | :---: | :---: |
| 验证者 | `validator/default` | 2 | 1 |
| 陪练矿工一 | `miner/bot_fast` | 2 | 2 |
| 陪练矿工二 | `miner/bot_slow` | 2 | 3 |
| 学员矿工 | `miner/default` | 2 | 4 |

验证者 1 条、矿工 3 条注册记录均已核实。接下来可继续调参、质押和最终检查。

## 根因判断与课程脚本改进

### Q13 能否认定是 Windows WSL 兼容性问题？

证据不足。学员没有重装 WSL、更换镜像或升级 SDK，便在原链上完成了注册。能确认的是客户端曾报告 `NextKey` 不可用，也曾报告内部交易过期状态尚未最终确认。两者是否同源仍不清楚。

Linux Docker 环境也有类似报告，可对照 [Subtensor Issue #3477](https://github.com/RaoFoundation/subtensor/issues/3477)。该报告使用不同版本，不能据此认定本案例的根因。

### Q14 为什么单笔交易报错会中断整个流程？

```bash
set -euo pipefail
```

脚本直接串行执行四条注册命令。在这里，任一命令返回未处理的非零退出码，Bash 就会因 `-e` 退出。脚本没有查询哪些角色已完成注册，也没有从中断位置恢复的逻辑。

### Q15 课程脚本应优先改哪些地方？

| 环节 | 建议 |
| :--- | :--- |
| 环境复现 | 记录已验证的 SDK 版本和镜像摘要。 |
| 启动检查 | 解析 RPC 响应，确认区块和最终确认高度推进。 |
| 提交前 | 核对目标链、子网及热密钥，跳过已有 UID 的角色。 |
| 公钥查询 | 缺少 `NextKey` 时等待新区块，设置最大等待时间。 |
| 失败恢复 | 仅对明确未提交的请求有限重试，结果不明时暂停核实。 |
| 断点续跑 | 保存子网编号和步骤进度，恢复前与链上记录比对。 |
| 诊断日志 | 保留时间、区块高度、交易编号和原始报错，排除私钥。 |

> 本次恢复的关键是保留原链，逐个核实注册结果。遇到命令报错时，先判断交易是否已提交、是否已生效，再决定是否重试。
