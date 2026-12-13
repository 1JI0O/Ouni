<p align="left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ouni-logo-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/ouni-logo-light.svg" />
    <img alt="Ouni" src="assets/ouni-logo-light.svg" width="340" />
  </picture>
</p>

# Ouni

静态类型、编译到原生机器码的编程语言，核心约束是**可复现性**：给定相同的标准输入、程序参数与每次显式文件操作所见的外部状态，Ouni 程序在 `-O0` / `-O1` / `-O2`、不同 `OUNI_THREADS` 线程数、调度顺序以及参考解释器下，始终产生逐字节一致的输出、退出码和运行时错误位置。

这个仓库用于后续公开发布 Ouni 的源码、语言规范和发行版。项目起步于上海交通大学 SE3355《编译原理与技术》（2026）课程实验，按课程要求开发仓库目前保持私有，课程结束后会整理合并到这里。

## 长什么样

递归代数数据类型、穷尽模式匹配与或模式：

```rust
enum Expr { Num(Int), Add(Expr, Expr), Mul(Expr, Expr), Neg(Expr) }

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

值语义方法、`inout self` 就地修改、闭合错误传播 `?` 与模式循环：

```rust
struct Graph { adj: Array[Array[Int]] }

impl Graph {
    fn add_edge(inout self, u: Int, v: Int) {
        self.adj[u].push(v);
        self.adj[v].push(u);
    }
}

fn read_input() -> Option[(Graph, Int)] {
    let n = read_int()?;
    let m = read_int()?;
    var g = Graph(adj: fill(n, []));
    for _ in 0..m {
        g.add_edge(read_int()? - 1, read_int()? - 1);
    }
    Some((g, read_int()? - 1))
}
```

确定性并行（`parallel for` 与 `par_reduce` 只接受纯函数体，结果与 `OUNI_THREADS` 无关）：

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

- **无未定义行为**：整数溢出、除零、越界、非法移位以及非有限浮点结果（`NaN` / `±Inf`）都会在确定位置触发运行时 panic（`panic: MESSAGE at FILE:LINE:COL`），退出码固定为 1。
- **可变值语义与零 GC**：数据默认按值独立，原地修改通过二等 `inout` 参数、投影式 `subscript` 和编译期独占访问检查完成；无引用环，运行时采用原子引用计数与写时复制，并结合借用推断和构造器内存复用消除热路径复制。
- **显式效应与确定性并行**：函数严格区分 `pure` 与 `io`，并行区域只允许纯计算；嵌套并行与固定中点树归约共用线程池，若多个迭代同时出错，固定报告最小下标的错误消息与位置。
- **静态抽象与确定性数据域**：支持泛型 `struct` / `enum`、单态化编译、固有 `impl`、静态 `trait`、带反例提示的穷尽匹配、受检有限 `Float` 与 UTF-8 `String`。

## 当前进度

- **v1 已完成**：`ounic` 编译器（OCaml 4.14 + ocamllex / Menhir + 自研 SSA IR `OIR` + LLVM IR 发射 + C11 运行时）端到端通过课程官方 `validate` 与 `grade`。
- **v2 已完成（Wave 0–4 收官，完整回归 1709/1709）**：
  - **表达力与抽象**：`if let` / `while let`、编译期 `const`、闭合 `e?`、`impl` 方法、静态 `trait`、零写时复制投影 `subscript`、受检有限 `Float`（纯整数最短十进制往返）、UTF-8 `String` 与 `f"..."` 插值。
  - **标准库与工具链**：内嵌纯容器库（保序 `map` / `set`、`deque`、`heap`、带标签 `arena`、`rng`）与受控 `io` 库（`env` / `fs`），支持单二进制分发、目录构建、多模块内联 `test` 块及 `check` / `build` / `run` / `emit` / `doc` / `fmt` / `test` 子命令。
  - **优化与并发引擎**：OIR 小函数内联、死函数消除、SCCP / DCE / LICM、构造器复用、借用推断、禁浮点融合的 `-O2` 生产档，以及支持嵌套工作窃取与固定中点树 `par_reduce` 的确定性线程池（ASan/UBSan 与 TSan 通过）。
  - **实战演示项目**：**潮镜（Tideglass）**（6 模块、976 行并行光线追踪器，1/8 线程 PPM 逐字节一致且零泄漏零数组复制）、**洄（Reflux）**（终端可逆墨点演化与单格扰动对照）、**Coda**（乐谱编译器、终端卷帘谱与 24 kHz 离线 WAV 合成器）和 **Stellar Atlas**（星区双目标路径规划与 SVG 导出）。

## 仓库内容

- [`examples/`](examples/)：简短的 `.oni` 语言示例（表达式求值、BFS、词频统计、并行素数计数）。
- [`assets/`](assets/)：纯矢量 SVG 徽标套件（暗/浅底招牌混搭版、全单色极简版、独立「奈落」图标与剧场版标题卡）。
- [`docs/logo-design-log.md`](docs/logo-design-log.md)：从 `Oneiro` 更名为 `Ouni` 及徽标六轮迭代（V1 → V6）的完整设计日志。
- [`course/`](course/)：SE3355 2026 年课程实验要求文档归档（[Markdown](course/2026编译原理课程实验要求.md) / [PDF](course/2026编译原理课程实验要求.pdf)，版权归课程教学团队，以[课程主页](https://ipads.sjtu.edu.cn/courses/compilers/)最新版本为准）。

## 命名与徽标

语言名 **Ouni** 取自 Kevin Penkin 为《来自深渊：烈日的黄金乡》创作的原声曲目 *Ouni*（源文件扩展名 `.oni`，中间表示 `OIR`）。编译器内部各层与 Pass 沿用《来自深渊》（*Made in Abyss*）元素划分阶段，对外语法、诊断与命令行选项保持朴素技术术语。

徽标由左侧纯单色手写墨笔的奈落文字「奈落」与右侧三色手切封面体 `OUNI` 组成（设计过程与全套变体见 [`docs/logo-design-log.md`](docs/logo-design-log.md)）。仓库内所有 SVG 均为独立手绘的纯矢量路径，未内嵌或再分发任何第三方字体文件；视觉风格仅作个人非商用致敬：

- 《来自深渊》（*Made in Abyss*）原作及其奈落文字、标题视觉体系版权归 **つくしあきひと（Akihito Tsukushi）/ 竹書房** 及相关制作委员会所有；
- 左侧「奈落」简字字形考据参考了社区非商用整理站 [`frozenpandaman/abyss`](https://frozenpandaman.github.io/abyss/) 收录的粉丝字表（冷や `@hiya_sui` 的 `Naraku_moji` 与基于 `@gaze_neko` 手写图的 `ooana font`）；
- 右侧手切三色 `OUNI` 致敬原作官方英文标题视觉风格（原型风格参考 *Playhouse* 及动画标题卡构图）。

## 许可协议

本仓库中的原创代码、示例与文档采用 [MIT License](LICENSE) 开源，但不包含以下两部分：

- [`course/`](course/) 中的课程实验要求文档版权归上海交通大学 SE3355 课程教学团队所有；
- [`assets/`](assets/) 中的 Ouni 徽标仅用于本项目非商用展示致敬，不随 MIT 协议授予商标或二次商用权利。
