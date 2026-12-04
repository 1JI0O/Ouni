# Oneiro

静态类型、编译到原生机器码的编程语言，核心约束是**可复现性**：同样的输入，在不同线程数、调度顺序、优化等级和平台上，始终产生完全一致的输出、退出码和运行时错误位置。

这个仓库用于后续公开发布 Oneiro 的源码、语言规范和发行版。项目起步于上海交通大学 SE3355《编译原理与技术》（2026）课程实验，按课程要求开发仓库目前保持私有，课程结束后会整理合并到这里。

## 长什么样

```rust
enum Expr { Num(Int), Add(Expr, Expr), Mul(Expr, Expr), Neg(Expr) }

fn eval(e: Expr) -> Int {
    match e {
        Num(n) => n,
        Add(a, b) => eval(a) + eval(b),
        Mul(a, b) => eval(a) * eval(b),
        Neg(a) => -eval(a),
    }
}

fn simplify(e: Expr) -> Expr {
    match e {
        Mul(a, Num(1)) | Mul(Num(1), a) => simplify(a),
        Neg(Neg(a)) => simplify(a),
        Add(a, b) => Add(simplify(a), simplify(b)),
        Mul(a, b) => Mul(simplify(a), simplify(b)),
        Neg(a) => Neg(simplify(a)),
        Num(n) => Num(n),
    }
}
```

确定性并行（`parallel for` 只接受纯函数体，结果与 `ONEIRO_THREADS` 无关）：

```rust
fn main() {
    let bounds = [10, 100, 1000];
    let counts = parallel for b in bounds { count_below(b) };
    for i in 0..len(bounds) {
        println("primes below " + to_string(bounds[i]) + ": " + to_string(counts[i]));
    }
}
```

更多完整例子见 [`examples/`](examples/)。

## 设计取舍

- **无未定义行为**：整数溢出、除零、越界、非法移位都会在确定位置触发运行时 panic（`panic: MESSAGE at FILE:LINE:COL`），退出码固定为 1。
- **可变值语义（无别名）**：数据默认按值独立，原地修改通过二等 `inout` 参数和编译期独占访问检查完成。值不存在引用环，运行时采用原子引用计数与写时复制（配合借用推断和构造器内存复用降低复制开销），不需要 GC。
- **显式效应与确定性并行**：函数分为 `pure` 和 `io`，并发区域只允许纯计算；并行迭代中若有多处出错，固定报告下标最小的那个错误。
- **代数数据类型与穷尽匹配**：支持泛型 `struct` / `enum`、单态化编译以及带反例提示的穷尽性检查。

## 当前进度

- **v1 已完成**：`oneiroc` 编译器（OCaml 4.14 + ocamllex/Menhir + 自研 SSA IR + LLVM IR + C11 运行时）已端到端跑通，包含前端检查、单态化、中端优化（SCCP / DCE / LICM）、引用计数与复用优化、确定性线程池，以及 `check` / `build` / `run` / `emit` / `fmt` / `test` 等命令行工具。
- **v2 进行中**：正在迭代语言表达力与标准库，计划加入 `if let` / `while let`、编译期 `const`、`?` 错误传播、`impl` 方法与静态 `trait`、投影式 `subscript`、受检有限 `Float`、UTF-8 `String`、内嵌标准库、OIR 函数内联（`-O2`）以及确定性 `par_reduce`。

## 仓库内容

- [`examples/`](examples/)：几个简短的 `.oni` 语言示例（表达式求值、BFS、词频统计、并行素数计数）。
- [`course/`](course/)：SE3355 2026 年课程实验要求文档归档（[Markdown](course/2026编译原理课程实验要求.md) / [PDF](course/2026编译原理课程实验要求.pdf)，版权归课程教学团队，以[课程主页](https://ipads.sjtu.edu.cn/courses/compilers/)最新版本为准）。

## 命名

语言名来自希腊语 *ὄνειρος*（梦）。编译器内部的各层和 Pass 借用了《来自深渊》（*Made in Abyss*）里的名词来划分阶段，对外语法和诊断仍使用常规技术术语。
