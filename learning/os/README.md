# 操作系统

## 目标

以 [*Operating Systems: Three Easy Pieces* (OSTEP)](https://pages.cs.wisc.edu/~remzi/OSTEP/) 原书为主线，理解虚拟化、并发与持久化的核心机制及成立条件，并用最小程序或系统工具观察真实现象。

## 主线阶段

1. **CPU 虚拟化（Ch 4–11）**：进程状态、进程 API（`fork`/`exec`/`wait`）、受限直接执行与定时器抢占、调度策略（当前阶段）
2. **内存虚拟化（Ch 13–23）**：地址空间、地址转换、分段、分页、TLB 与缺页交换
3. **并发（Ch 26–33）**：线程、锁、条件变量、信号量、常见并发缺陷与事件驱动
4. **持久化（Ch 36–44）**：I/O 设备、文件系统接口与实现、崩溃一致性与日志（Journaling）

## 当前与下一步

- 当前：已了解程序与进程实例状态的区别，以及进程三态（running / ready / blocked）切换条件。
- 下一步：由 Agent 先核阅 OSTEP 第 5 章 *Interlude: Process API* 与第 6 章 *Mechanism: Limited Direct Execution* 原文，在对话中结合 `.scratch/` 最小实验（或参考 [`labs/unix-linux-programming`](../../labs/unix-linux-programming/README.md) `CH08`），通过微预测实测 `fork`、`exec`、`wait` 与受限直接执行机制；原书供按需选读。
