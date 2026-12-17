# 共创指南

感谢你参与 Federation 中文社区共创。无论是补充一篇值得读的去中心化 AI 论文、提交中文精读，还是完善 Bittensor 101 学习路径与子网机制拆解，我们都欢迎你的 Pull Request。

## 参与流程

本仓库为公开仓，普通投稿无需提前申请写权限，直接通过 Fork → PR 协作即可：

1. **Fork 本仓库**到你的 GitHub 账号，并从 `main` 切出新分支（例如 `docs/sn64-chutes` 或 `lit/add-paper`）。
2. **新增或修改 Markdown 文件**：
   - 推荐论文：直接在 [literature/README.md](./literature/README.md) 对应分类表新增一行。
   - 提交论文精读：复制 [literature/TEMPLATE.md](./literature/TEMPLATE.md) 到 `literature/notes/YYYY-<short-slug>.md`，并在文献总表中挂出相对链接。
   - 补充 Bittensor 101 笔记或勘误：在 `bittensor/101/` 下新增 `.md` 文件或更新 [bittensor/101/README.md](./bittensor/101/README.md)。
   - 完善 14 天共学营手册或提交实操问题反馈：课程资料放在 `bittensor/camp/`，问题复盘统一放入 `bittensor/camp/qa/day<两位数日程>-<short-slug>.md`（如 `day08-localnet-init.md`），并登记到 [bittensor/camp/qa/README.md](./bittensor/camp/qa/README.md)。
   - 提交子网机制拆解：复制 [bittensor/subnets/TEMPLATE.md](./bittensor/subnets/TEMPLATE.md) 到 `bittensor/subnets/sn<编号>-<子网名>.md`，并在 [bittensor/subnets/README.md](./bittensor/subnets/README.md) 案例表登记。
   - 提交 Bittensor 原创深度研报：在 `bittensor/reports/` 下新增 `YYYY-<short-slug>.md`，并在 [bittensor/reports/README.md](./bittensor/reports/README.md) 登记。
3. **提交 Pull Request**：按 PR 模板勾选自检项并简述改动。

如仅想反馈文档错误或提出讨论，也可以直接在仓库 Issues 中留言。

## 内容与格式约定

- **纯 Markdown 与文件命名**：统一使用 `.md` 格式。内容目录下的正文文件一律采用英文小写字母、数字与短横线（如 `2025-lui-bittensor-empirical.md`、`sn64-chutes.md`），不含空格或特殊字符。每个正文文件需包含一级标题（`# `）。
- **附件与体积限制**：本仓库只沉淀文本、索引与公开链接，不上传 `.pdf`、`.zip`、`.docx`、`.pptx` 等二进制文档附件，也不允许提交大于 2 MB 的单文件。必要配图请放入对应板块的 `assets/` 目录并以相对路径引用。
- **出处与核验日期**：新增文献索引、原创精读或机制拆解必须注明原始链接（arXiv、DOI、官方文档或源码仓库）、作者/机构以及核验日期，不得留存未核验的占位文字。
- **研究合规边界**：子网机制拆解聚焦博弈逻辑、激励机制与工程实现，**不涉及代币交易指导、投资推荐或投资收益测算**。
- **版权与隐私**：确保提交内容不涉及侵权、个人隐私或未公开的内部资料。

## 自动检查与合并

发起 PR 后，GitHub Actions 会自动运行轻量检查脚本，核验以下四项内容：

1. Markdown 内部相对链接是否有效
2. 内容目录文件名与一级标题是否符合约定
3. 是否误传禁止的二进制附件或大于 2 MB 的文件
4. 正文是否残留未核验占位文字

检查通过后，社区维护者会在 PR 评论区沟通修改意见，确认无误后合入 `main` 分支。

## 社区 XP 积分对接

急缺选题与对应 XP 悬赏档位见 [BOUNTIES.md](./BOUNTIES.md)。PR 合入 `main` 后，如需计入社区荣誉与 XP 积分，可凭已合并的 PR 链接前往 [HackQuest Bittensor 中文社区](https://www.hackquest.io/zh-cn/my-community/Bittensor/Bittensor-%E4%B8%AD%E6%96%87%E7%A4%BE%E5%8C%BA) 对应任务栏提交登记。
