# Examples

几个用来展示 Ouni 语法和语义的简短示例（对应 `.in` 为标准输入，`.out` 为期望输出）：

| 文件 | 演示内容 |
| --- | --- |
| [`expressions.oni`](expressions.oni) | 递归 `enum`、穷尽模式匹配、或模式、值语义树重写 |
| [`parallel_primes.oni`](parallel_primes.oni) | `parallel for` 确定性并行（结果与 `OUNI_THREADS` 无关） |
| [`graph_bfs.oni`](graph_bfs.oni) | `impl` 方法、`inout self`、`e?` 错误传播、`if let` / `while let`、结构体嵌套数组 |
| [`word_count.oni`](word_count.oni) | `while let` / `if let`、字符串切片、原地 `sort` 与数组 `pop` / `push` |
