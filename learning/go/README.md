# Go

## 目标

从零迭代交付一个可测试、使用 PostgreSQL 持久化并具备明确启动与优雅停止行为的微型后端服务（如书签或短链服务），在真实工程演进中掌握类型、值与指针、错误处理、并发与资源生命周期。

## 演进阶段

1. **内存模型与核心逻辑**：结构体、`slice`/`map`、值与指针接收者、`error` 边界与表驱动测试（当前阶段）
2. **HTTP 接口**：`net/http`、路由、JSON 编解码、输入校验与状态码映射
3. **持久化**：PostgreSQL 连接池、SQL 查询、唯一约束与事务边界
4. **并发与生命周期**：`context` 取消、后台任务同步、`SIGTERM` 优雅关闭

## 当前与下一步

- 当前：已初始化单一模块 `github.com/shiyang07ca/jade-lab/learning/go`。
- 下一步：确定服务最小领域对象（如一条书签记录），推进内存存储结构与增查接口（碎片时间走读短代码并预测边界，整块时间留单处 `TODO(human)` 亲手实现），验证值复制、指针修改与 `slice`/`map` 共享底层数据的边界。语法细节可按需对照 [`labs/go-examples`](../../labs/go-examples/README.md)。

## 常用命令

```sh
cd learning/go
mise exec -- go test -v ./...
```
