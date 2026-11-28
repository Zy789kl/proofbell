# Proofbell 验收复验记录

2026 年 11 月 28 日，按 [赛事官网](https://moonbitlang.github.io/Hackathon2026/) 和 [比赛章程](https://bxup9uklfcb.feishu.cn/wiki/Dx4Bwd6D1i3GfHkajQCcF7SznEd) 检查十一月赛交付。工具链版本门槛采用十月验收指南作参考，十一月的截止时间和操作流程以组委会通知为准。

## 教研人员可以复验什么

Proofbell 接收课程蓝图和教师定义的评分证据规则。它逐题推导能支持的课程目标，并报告评分依据、缺失事实和可作为迁移依据的先行练习。等级、分值和时序由基础审计校验。评分条目如何映射为事实、两份材料是否属于不同教学情境，均由教师确定。

三个引文核验配置共用同一个蓝图。只变更配置里的评分证据或考核情境，可分别得到以下结果。

| 配置 | 退出码 | 应能核对的输出 |
| --- | --- | --- |
| `independent.json` | 0 | `make-source-inspectable` 从出处和摘录推出原文可复查，`justify-claim` 再结合主张比较推出核验结论。先行练习来自不同情境 |
| `missing-evidence.json` | 1 | 基础审计通过，原文可复查仍成立。规则 `justify-claim` 缺少 `claim-comparison` |
| `reused-material.json` | 1 | 基础审计通过，评分证据齐备，但考核情境与练习相同，返回 `transfer_not_demonstrated` |

教师研修样例验证新图表上的独立考核。岗位培训样例验证先行练习能否为后续模拟确认提供同类证据。所有课程数据均为构造样例。输入要求和全部样例对应关系见 [教学证据规则](semantics/README.md)。

## 在仓库根目录复跑

使用 moonc `0.10.20+65efd5b93` 和 Node.js 22.3 或更新版本。

```sh
moon fmt --check
moon fmt --check verify.mbtx
moon check --deny-warn
moon test --deny-warn
moon test alignment --target wasm --deny-warn
moon test tables --target wasm --deny-warn
moon test semantics --target wasm --deny-warn
moon build --release
moon update
moon run verify.mbtx --deny-warn
moon package --list
```

本地 JS 通过 24 项测试，Wasm 通过 22 项。发布压缩包解压后重新通过类型检查、JS 测试、发布构建及端到端复验。另建独立模块，通过 `moon.work` 从解压包导入 `alignment` 和 `semantics`，在 JS 和 Wasm 上均得到预期的考核证据。

## 提交与发布状态

| 验收项 | 证据 |
| --- | --- |
| MoonBit 实现及工具链 | 推导在 `semantics/`，基础审计在 `alignment/`，命令行在 `brief/`。moon.mod 定义模块身份，CI 固定编译器和标准库版本 |
| 公开仓库和开发历史 | [公开 main](https://github.com/Zy789kl/proofbell/tree/main) 自初始课程审计逐步加入证据推导和可复现对照 |
| 本期开发成果 | [更新记录](CHANGELOG.md) 串联课程审计、改版检查和教学证据推导。三组对照可分别复验推导成功、证据缺失和情境复用 |
| 文档、样例和测试 | [README](README.md) 提供安装、命令和预期结果。CI 覆盖检查、构建、测试、样例复验和打包 |
| 开源许可及来源 | [MIT](LICENSE)。核心使用 MoonBit 标准库，命令行使用 Node.js 内置模块，复验脚本使用 `moonbitlang/async` |
| AI 辅助与教学判断 | [README](README.md) 记录 AI 辅助范围。[样例复核](curricula/review.md) 列出课程材料、评分依据及规则适用性的复核步骤 |
| Mooncakes | [Zy789kl/proofbell@0.1.0](https://mooncakes.io/docs/Zy789kl/proofbell%400.1.0) 已发布。独立模块从注册表安装此版本，导入 `alignment` 和 `semantics`，JS 和 Wasm 均通过证据推导测试 |

Mooncakes 0.1.0 的发布源码与 CI 可按固定提交核对。[源码快照](https://github.com/Zy789kl/proofbell/tree/ba09f4efd055b060c3728aac748a51fe00146fd8) · [发布源码的 CI](https://github.com/Zy789kl/proofbell/actions/runs/46123841539)
