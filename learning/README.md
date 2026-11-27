# 学习工作区

各主题 `README.md` 是跨会话恢复的唯一入口；个人背景与教学约束见 [PROFILE.md](PROFILE.md)。

| 主题 | 学习对象与目标 | 入口 |
| --- | --- | --- |
| Go | 围绕单一后端小工程迭代，掌握语言机制、HTTP、PostgreSQL、并发与优雅退出 | [Go](go/README.md) |
| Bash | 完成直接子进程 `TERM` 清理与 `wait` 实测后结项 | [Bash](bash/README.md) |
| 操作系统 | 以 OSTEP 为主线，由 Agent 预读原文后通过对话微预测与最小实验掌握内核机制 | [操作系统](os/README.md) |

`learning/` 是允许半成品和失败复现存在的在研工作台，不纳入仓库根 CI。每个主题只维护 `README.md` 与真实学习对象
（在研代码、最小实验或确需反复查阅的单页速查表）；成熟且有独立保留价值的实现再迁入 [`labs/`](../labs/README.md) 或
[`tools/`](../tools/README.md)。目录分界见[仓库架构](../docs/project/architecture.md)。
