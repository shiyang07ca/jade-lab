# Bash

## 目标

安全地阅读、修改和验证日常自动化脚本，明确参数展开、退出状态与直接子进程边界；复杂状态与进程监督交由 Python、Go 或服务管理器处理。

## 当前与下一步

- 已完成：参数展开、管道与 `errexit`/`pipefail` 边界、日志流处理及多后台任务 `wait` 状态汇总。
- 下一步（收尾项）：在 `.scratch/` 亲手编写一个不超过 25 行的脚本，启动两个后台 `sleep` 子进程并注册 `trap ... TERM`，在终端直接发送 `kill -TERM` 并结合 `ps` 观察子进程终止、`wait` 回收与退出码行为。完成本次实测后本主题结项。

## 参考资料

- [展开与引用速查](reference/expansion-and-quoting.md)
- [GNU Bash Manual](https://www.gnu.org/software/bash/manual/bash.html)
