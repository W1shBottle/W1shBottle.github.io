---
title: "cumt编译技术期末考速通笔记（6）｜语法制导翻译 SDD 与 SDT 属性文法设计"
description: "编译技术模块（6），系统梳理 SDD 与 SDT 区别、综合属性与继承属性、S-属性与 L-属性文法、SDT 花括号动作定位 3 条铁律，配 2 张适配明暗主题的标准矢量图及括号计数、括号嵌套深度与 2025 任意进制求值三大考场母版精讲。"
date: 2027-01-01T20:36:00+08:00
lastmod: 2027-01-01T20:36:00+08:00
draft: false
tags: ["CUMT", "编译技术", "期末复习", "语法制导翻译", "SDD", "SDT"]
math: true
learning_series: "cumt-compiler-final"
series_title: "cumt编译技术期末考速通笔记"
---

<style>
.cp-card {
--bg: #fffdfa;
--surface: #f6f3ee;
--border: #e5e0d9;
--fg: #34363b;
--muted: #6f7077;
--primary: #5a6590;
--accent: #c96a4b;
--c1: #4f6d9a;
--c2: #c96a4b;
margin: 1.35rem 0;
padding: 0.85rem 0.95rem 0.8rem;
border: 1px solid var(--border);
border-radius: 10px;
background: var(--bg);
color: var(--fg);
}
[data-theme=dark] .cp-card {
--bg: #1e1e1e;
--surface: #282826;
--border: rgba(255, 255, 255, 0.12);
--fg: #e2e1dc;
--muted: #a6a59e;
--primary: #f6a064;
--accent: #82b4e8;
--c1: #82b4e8;
--c2: #f6a064;
}
.cp-card-head {
display: flex;
flex-wrap: wrap;
justify-content: space-between;
align-items: baseline;
gap: 0.3rem 0.85rem;
padding-bottom: 0.45rem;
margin-bottom: 0.55rem;
border-bottom: 1px solid var(--border);
font-size: 0.88rem;
}
.cp-card-title { font-weight: 700; color: var(--fg); }
.cp-card-sub { font-size: 0.78rem; color: var(--muted); }
.cp-scroll { width: 100%; overflow-x: auto; -webkit-overflow-scrolling: touch; }
.cp-svg { width: 100%; min-width: 620px; height: auto; display: block; }
.cp-svg text { font-family: "PingFang SC", "Microsoft YaHei", "Noto Sans SC", system-ui, -apple-system, sans-serif; }
.cp-svg .mono { font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace; }
.sd-node { fill: var(--surface); stroke: var(--fg); stroke-width: 1.5; }
.sd-node-1 { fill: var(--surface); stroke: var(--c1); stroke-width: 1.85; }
.sd-node-2 { fill: var(--surface); stroke: var(--c2); stroke-width: 1.85; }
.sd-leaf { fill: var(--surface); stroke: var(--primary); stroke-width: 1.75; rx: 6; }
.sd-e1 { fill: none; stroke: var(--c1); stroke-width: 1.7; stroke-linecap: round; stroke-linejoin: round; }
.sd-e2 { fill: none; stroke: var(--c2); stroke-width: 1.7; stroke-linecap: round; stroke-linejoin: round; }
.sd-et { fill: none; stroke: var(--muted); stroke-width: 1.25; stroke-linecap: round; }
.sd-ex { fill: none; stroke: var(--c2); stroke-width: 1.65; stroke-dasharray: 4 3; stroke-linecap: round; }
.sd-t { font-size: 12.5px; font-weight: 700; fill: var(--fg); }
.sd-t1 { font-size: 11.5px; font-weight: 700; fill: var(--c1); }
.sd-t2 { font-size: 11.5px; font-weight: 700; fill: var(--c2); }
.sd-tp { font-size: 11.8px; font-weight: 700; fill: var(--primary); }
.sd-cd { font-size: 11px; font-weight: 500; fill: var(--muted); }
.sd-bg { fill: var(--bg); fill-opacity: 0.96; }
@media (max-width: 640px) {
.cp-card { padding: 0.65rem 0.65rem 0.6rem; }
}
</style>

本模块对应期末试卷中的**属性文法与语法制导翻译设计题**（常与文法设计联动）。它是全卷相对灵活的一道题，但吃透“**综合属性 / 继承属性 / 花括号 3 条铁律**”和下面 3 道母版，绝大部分考题都能直接套写。

## 1 4 大核心概念速通

给语法树上的每个符号挂上变量（叫**属性**，如 `E.val`、`S.d`），再写清楚这些属性怎么算、什么时候算，就是语法制导翻译：

| 对比项 | 定义与特征 | 记忆口诀 |
| --- | --- | --- |
| **SDD**（属性文法） | 左边写产生式，右边另列一栏写语义规则，**不显式标执行顺序** | 先建树、画依赖图、再算属性 |
| **SDT**（翻译模式） | 用**花括号 `{ ... }`** 把语义动作直接**插进产生式右部合适位置** | 标明“扫到哪就执行哪句代码” |
| **综合属性** | 用**右部孩子**算出**左部父亲**的属性（如 `E.val = E1.val + T.val`） | **子传父（自下而上）** |
| **继承属性** | 用**左部父亲**或**左边兄弟**算出**右部孩子**的属性（如 `L.d = S.d + 1`） | **父 / 左兄传子（自上而下）** |
| **S-属性文法** | **只含综合属性**，不含任何继承属性 | 纯自底向上归约就能算完 |
| **L-属性文法** | 允许继承属性，但**只能依赖父亲继承属性或左边兄弟的属性** | 严禁偷看右边兄弟（一遍从左往右扫描） |

> **终结符铁律**：终结符（如 `digit`、`id`、`d`）**只有综合属性**（由词法分析器提供的 `lexval` 或 `entry`），**不能**给终结符定义继承属性。

<figure class="cp-card">
<div class="cp-card-head">
<span class="cp-card-title">图 6-1：综合属性、继承属性与 L-属性合法依赖方向</span>
<span class="cp-card-sub">蓝色 = 合法数据流（子→父 / 父或左兄→子）｜ 橙色虚线 = 非法向右依赖</span>
</div>
<div class="cp-scroll">
<svg class="cp-svg" viewBox="0 0 760 220" role="img" aria-label="综合属性与继承属性依赖方向对比图">
<defs>
<marker id="sd1-a1" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto-start-reverse"><path d="M 0 1.5 L 8.5 5 L 0 8.5 z" fill="var(--c1)"/></marker>
<marker id="sd1-a2" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto-start-reverse"><path d="M 0 1.5 L 8.5 5 L 0 8.5 z" fill="var(--c2)"/></marker>
</defs>
<text x="140" y="22" text-anchor="middle" class="sd-t">综合属性（S-属性）</text>
<line x1="140" y1="68" x2="78" y2="132" class="sd-et"/>
<line x1="140" y1="68" x2="202" y2="132" class="sd-et"/>
<circle cx="140" cy="54" r="21" class="sd-node-1"/>
<text x="140" y="59" text-anchor="middle" class="sd-t mono">A.s</text>
<circle cx="72" cy="148" r="20" class="sd-node"/>
<text x="72" y="153" text-anchor="middle" class="sd-t mono">B.s</text>
<circle cx="208" cy="148" r="20" class="sd-node"/>
<text x="208" y="153" text-anchor="middle" class="sd-t mono">C.s</text>
<path d="M 86,133 L 122,74" class="sd-e1" marker-end="url(#sd1-a1)"/>
<path d="M 194,133 L 158,74" class="sd-e1" marker-end="url(#sd1-a1)"/>
<text x="140" y="196" text-anchor="middle" class="sd-cd">自下而上汇总：A.s = f(B.s, C.s)</text>
<line x1="286" y1="18" x2="286" y2="204" stroke="var(--border)" stroke-width="1.2" stroke-dasharray="5 4"/>
<text x="524" y="22" text-anchor="middle" class="sd-t">继承属性与 L-属性边界（A → X1 X2 X3）</text>
<line x1="524" y1="68" x2="404" y2="130" class="sd-et"/>
<line x1="524" y1="68" x2="524" y2="128" class="sd-et"/>
<line x1="524" y1="68" x2="644" y2="130" class="sd-et"/>
<circle cx="524" cy="54" r="22" class="sd-node-1"/>
<text x="524" y="59" text-anchor="middle" class="sd-t mono">A.i</text>
<circle cx="398" cy="148" r="21" class="sd-node"/>
<text x="398" y="153" text-anchor="middle" class="sd-t mono">X1</text>
<circle cx="524" cy="148" r="22" class="sd-node-1"/>
<text x="524" y="153" text-anchor="middle" class="sd-t mono">X2.i</text>
<circle cx="650" cy="148" r="21" class="sd-node-2"/>
<text x="650" y="153" text-anchor="middle" class="sd-t mono">X3</text>
<path d="M 508,72 L 508,125" class="sd-e1" marker-end="url(#sd1-a1)"/>
<rect x="464" y="88" width="40" height="15" class="sd-bg"/>
<text x="484" y="99" text-anchor="middle" class="sd-t1">父→子</text>
<path d="M 420,148 L 500,148" class="sd-e1" marker-end="url(#sd1-a1)"/>
<rect x="436" y="156" width="48" height="15" class="sd-bg"/>
<text x="460" y="167" text-anchor="middle" class="sd-t1">左兄→右</text>
<path d="M 628,148 L 548,148" class="sd-ex" marker-end="url(#sd1-a2)"/>
<rect x="562" y="156" width="56" height="15" class="sd-bg"/>
<text x="590" y="167" text-anchor="middle" class="sd-t2">✗ 禁看右兄</text>
<text x="524" y="196" text-anchor="middle" class="sd-cd">每个 S-属性文法必为 L-属性文法；右兄依赖会破坏从左到右一遍扫描</text>
</svg>
</div>
</figure>

## 2 写 SDT 花括号 `{ }` 的 3 条铁律

只要题目要求写**翻译模式（SDT）**，花括号放哪只看这 3 条：

1. **算左部综合属性（给爸爸赋值）** $\to$ 放在**产生式最末尾**（等所有孩子都识别完再汇总）。
2. **算右部符号 `X` 的继承属性（给孩子传参）** $\to$ 必须放在 **`X` 的紧左边**（先算出参数传给它，再进去识别 `X`）。
3. **同名非终结符必须加下标区分** $\to$ 例如 `L → L, S` 里的左右 `L` 必须写成 **`L → L1, S`**，防止赋值时指代不清。

## 3 三大考场母版精讲

### 3.1 母版 1：纯综合属性（子传父统计 — 2021 复习卷 Q8(1)）

> **题目**：给定文法 `S → (L) | a`，`L → L, S | S`，写一个翻译模式（SDT），输出**配对括号的个数**。例如 `(a, (a, a))` 输出 `2`。

**思路**：括号个数从内向外一层层加起来 $\to$ **纯综合属性 `cnt`**，动作全部放**产生式末尾**：

- 遇到 `a`：里面 0 对括号 $\to$ `S.cnt = 0`；
- 遇到 `(L)`：比里面多 1 对 $\to$ `S.cnt = L.cnt + 1`；
- 遇到 `L1, S`：左右累加 $\to$ `L.cnt = L1.cnt + S.cnt`；
- 补顶层 `S' → S` 统一输出最终结果。

```text
S' → S          { print(S.cnt) }
S  → ( L )      { S.cnt = L.cnt + 1 }
S  → a          { S.cnt = 0 }
L  → L1 , S     { L.cnt = L1.cnt + S.cnt }
L  → S          { L.cnt = S.cnt }
```

**走查 `(a, (a, a))`**：内层两个 `a` 都是 `0` $\to$ 内层 `L.cnt = 0 + 0 = 0` $\to$ 内层 `(L)` 得 `1` $\to$ 外层 `L.cnt = 0 + 1 = 1` $\to$ 外层 `(L)` 得 `2` $\to$ 打印 **`2`**。

### 3.2 母版 2：继承属性 + `{}` 时机（父传子 — 括号嵌套深度）

> **题目（高频必考，2021 复习卷 Q8(2)）**：仍用上面文法，写一个翻译模式（SDT），输出**每个 `a` 的括号嵌套深度**。例如 `(a, (a, a))` 输出 `1 2 2`。

**思路**：走到叶子 `a` 时，`a` 自己不知道外面套了几层括号，只能由**上层父亲一路往下传** $\to$ **继承属性 `d`（depth）**。按铁律 2：**给谁传 `d`，花括号就放谁的紧左边！**

```text
S' → { S.d = 0 } S
S  → ( { L.d = S.d + 1 } L )
S  → a { print(S.d) }
L  → { L1.d = L.d } L1 , { S.d = L.d } S
L  → { S.d = L.d } S
```

- 顶层 `S' → { S.d = 0 } S`：最外层还没进任何括号，初始化深度为 `0`；
- `S → ( { L.d = S.d + 1 } L )`：穿过左括号后深度 `+1`，必须在进入 `L` **之前**把 `L.d` 算好；
- `L → { L1.d = L.d } L1 , { S.d = L.d } S`：逗号并列不增加嵌套层数，原样把 `L.d` 分别传给 `L1` 和 `S`；
- `S → a { print(S.d) }`：扫到 `a` 时直接打印当前继承下来的 `S.d`。

<figure class="cp-card">
<div class="cp-card-head">
<span class="cp-card-title">图 6-2：(a, (a, a)) 的括号嵌套深度 d 带注释分析树</span>
<span class="cp-card-sub">深度 d 沿虚实箭头自上而下传递，遇 ( 加 1，叶子 a 依次输出 1 2 2</span>
</div>
<div class="cp-scroll">
<svg class="cp-svg" viewBox="0 0 760 330" role="img" aria-label="括号嵌套深度带注释分析树">
<defs>
<marker id="sd2-a1" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M 0 1.5 L 8.5 5 L 0 8.5 z" fill="var(--c1)"/></marker>
</defs>
<line x1="380" y1="36" x2="380" y2="66" class="sd-e1" marker-end="url(#sd2-a1)"/>
<rect x="330" y="10" width="100" height="26" rx="5" class="sd-box sd-node"/>
<text x="380" y="27" text-anchor="middle" class="sd-t mono">S' (根入口)</text>
<text x="424" y="54" class="sd-t1 mono">S.d = 0</text>
<line x1="380" y1="90" x2="150" y2="132" class="sd-et"/>
<line x1="380" y1="90" x2="380" y2="132" class="sd-e1" marker-end="url(#sd2-a1)"/>
<line x1="380" y1="90" x2="620" y2="132" class="sd-et"/>
<rect x="318" y="68" width="124" height="24" rx="5" class="sd-node-1"/>
<text x="380" y="84" text-anchor="middle" class="sd-t mono">S (d = 0)</text>
<text x="415" y="114" class="sd-t1 mono">L.d = 0+1 = 1</text>
<text x="142" y="146" text-anchor="middle" class="sd-t mono">(</text>
<text x="628" y="146" text-anchor="middle" class="sd-t mono">)</text>
<line x1="380" y1="158" x2="230" y2="196" class="sd-e1" marker-end="url(#sd2-a1)"/>
<line x1="380" y1="158" x2="380" y2="196" class="sd-et"/>
<line x1="380" y1="158" x2="530" y2="196" class="sd-e1" marker-end="url(#sd2-a1)"/>
<rect x="318" y="134" width="124" height="24" rx="5" class="sd-node-1"/>
<text x="380" y="150" text-anchor="middle" class="sd-t mono">L (d = 1)</text>
<text x="380" y="208" text-anchor="middle" class="sd-t mono">,</text>
<rect x="172" y="198" width="116" height="24" rx="5" class="sd-node-1"/>
<text x="230" y="214" text-anchor="middle" class="sd-t mono">L1 → S (d = 1)</text>
<line x1="230" y1="222" x2="230" y2="256" class="sd-et"/>
<rect x="180" y="258" width="100" height="40" class="sd-leaf"/>
<text x="230" y="275" text-anchor="middle" class="sd-t mono">a</text>
<text x="230" y="291" text-anchor="middle" class="sd-tp mono">print(1)</text>
<rect x="472" y="198" width="116" height="24" rx="5" class="sd-node-1"/>
<text x="530" y="214" text-anchor="middle" class="sd-t mono">S (d = 1)</text>
<line x1="530" y1="222" x2="430" y2="256" class="sd-et"/>
<line x1="530" y1="222" x2="530" y2="252" class="sd-e1" marker-end="url(#sd2-a1)"/>
<line x1="530" y1="222" x2="646" y2="256" class="sd-et"/>
<text x="576" y="242" class="sd-t1 mono">L.d = 1+1 = 2</text>
<text x="424" y="270" text-anchor="middle" class="sd-t mono">(</text>
<text x="654" y="270" text-anchor="middle" class="sd-t mono">)</text>
<rect x="470" y="254" width="120" height="22" rx="5" class="sd-node-1"/>
<text x="530" y="269" text-anchor="middle" class="sd-t mono">L (d = 2)</text>
<line x1="505" y1="276" x2="466" y2="292" class="sd-et"/>
<line x1="555" y1="276" x2="594" y2="292" class="sd-et"/>
<rect x="420" y="290" width="90" height="32" class="sd-leaf"/>
<text x="465" y="305" text-anchor="middle" class="sd-t mono">a → print(2)</text>
<text x="530" y="309" text-anchor="middle" class="sd-t mono">,</text>
<rect x="550" y="290" width="90" height="32" class="sd-leaf"/>
<text x="595" y="305" text-anchor="middle" class="sd-t mono">a → print(2)</text>
<text x="16" y="314" class="sd-cd">从左到右输出：1  2  2</text>
</svg>
</div>
</figure>

### 3.3 母版 3：继承 + 综合混用（2025 秋真题 Q6 进制求值）

> **题目**：改造后的任意进制文法（不大于 10 进制）中，`x8431` 表示 8 进制的 431，要求输出 `281`；`x5431` 表示 5 进制的 431，输出 `116`；`431` 默认 10 进制，输出 `431`。写出翻译方案（SDT）。

**一眼拆解数据流**：

- **左半边前缀 `Base`**：识别出进制数（`x8` $\to$ `8`，空串 $\to$ `10`），作为**综合属性 `Base.b`**；
- **进制 `b` 往下传给数字串 `digs`**：作为**继承属性 `digs.b`**（动作放 `digs` **左边**）；
- **数字串 `digs` 从左往右算十进制值 `val`**：作为**综合属性 `digs.val`**（动作放产生式**末尾**），每多一位数字 `d`，旧值乘以进制再加新数字！

```text
S    → Nums
Nums → Base { digs.b = Base.b } digs    { Nums.val = digs.val; print(Nums.val) }
Base → x n                              { Base.b = n.lexval }
Base → ε                                { Base.b = 10 }
digs → { digs1.b = digs.b } digs1 d     { digs.val = digs1.val * digs.b + d.lexval }
digs → d                                { digs.val = d.lexval }
```

**验算 `x8431`**：

1. `Base → x 8` $\implies$ `Base.b = 8` $\implies$ 传给 `digs.b = 8`（并继续往下传给每一层 `digs1.b = 8`）；
2. 最左位 `4`：`digs.val = 4`；
3. 读入 `3`：`digs.val = 4 * 8 + 3 = 35`；
4. 读入 `1`：`digs.val = 35 * 8 + 1 = 281`；
5. 最终 `print(281)`（同理 `x5431` 得 $4 \times 25 + 3 \times 5 + 1 = 116$，`431` 默认 `b=10` 得 $431$）。

## 4 加分小专题：消左递归后的自顶向下 L-SDT 套路

若题目要求在**自顶向下（LL）**分析中边分析边翻译，必须先消除左递归，把原本“自下而上汇总”的综合属性，改造成“引入右递归非终结符 `R` 的**继承属性 `R.i`（累计旧值）+ 综合属性 `R.s`（回传终值）**”：

- 原左递归 SDD：

```text
A → A1 Y   { A.a = g(A1.a, Y.y) }
A → X      { A.a = f(X.x) }
```

- 消左递归后的等价 L-SDT：

```text
A → X { R.i = f(X.x) } R { A.a = R.s }
R → Y { R1.i = g(R.i, Y.y) } R1 { R.s = R1.s }
R → ε { R.s = R.i }
```

*记忆方法：`R.i` 像循环累加器 `acc` 一样一路往右传，走到 `ε` 边界时把最终结果 `R.s = R.i` 一路弹回去！*

## 5 考场防错红线清单

1. **花括号别放错边**：继承属性（给右部子符号赋值）放该符号**紧左边**；综合属性（给左部父符号赋值）放产生式**最末尾**。
2. **同名符号必加下标**：`L → L1, S`、`digs → digs1 d` 里如果不加下标 `1`，阅卷会判定属性归属不清。
3. **不给终结符定义继承属性**：`d`、`a`、`num` 只能读 `.lexval`，不能出现 `d.in = ...`。
4. **L-属性严禁向右看**：左边的花括号动作绝对不能引用它右边符号的综合属性。
5. **别忘顶层入口 `S'`**：初始化继承属性（如 `{ S.d = 0 }`）或最终打印（如 `{ print(S.cnt) }`）都放在 `S' → S` 上最干净。
6. **交卷前必跑 1 个短样例**：照着你写的动作顺序手走一遍 `(a, (a, a))` 或 `x8431`，30 秒就能查出加减 1 或顺序错位。
