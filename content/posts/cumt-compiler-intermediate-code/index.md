---
title: "cumt编译技术期末考速通笔记（5）｜中间代码生成与控制流四元式回填"
description: "编译技术模块（5），系统梳理真/假出口双指令回填模板、&&/|| 短路拉链、if-else/while/do-while 控制流翻译骨架与 do-while 自底向上翻译模式，配 2 张适配明暗主题的标准矢量图及随堂题 P4、2025 秋真题 Q5 与嵌套循环母题完整精讲。"
date: 2027-01-01T20:35:00+08:00
lastmod: 2027-01-01T20:35:00+08:00
draft: false
tags: ["CUMT", "编译技术", "期末复习", "中间代码", "四元式", "回填"]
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
.ic-box { fill: var(--surface); stroke: var(--fg); stroke-width: 1.45; rx: 6; }
.ic-box-e { fill: var(--surface); stroke: var(--primary); stroke-width: 1.65; rx: 6; }
.ic-box-1 { fill: var(--surface); stroke: var(--c1); stroke-width: 1.65; rx: 6; }
.ic-box-2 { fill: var(--surface); stroke: var(--c2); stroke-width: 1.65; rx: 6; }
.ic-edge-1 { fill: none; stroke: var(--c1); stroke-width: 1.65; stroke-linecap: round; stroke-linejoin: round; }
.ic-edge-2 { fill: none; stroke: var(--c2); stroke-width: 1.65; stroke-linecap: round; stroke-linejoin: round; }
.ic-edge-n { fill: none; stroke: var(--fg); stroke-width: 1.5; stroke-linecap: round; stroke-linejoin: round; }
.ic-edge-d { fill: none; stroke: var(--muted); stroke-width: 1.35; stroke-dasharray: 4 3; stroke-linecap: round; stroke-linejoin: round; }
.ic-t { font-size: 12.5px; font-weight: 700; fill: var(--fg); }
.ic-t1 { font-size: 11.5px; font-weight: 700; fill: var(--c1); }
.ic-t2 { font-size: 11.5px; font-weight: 700; fill: var(--c2); }
.ic-tp { font-size: 12px; font-weight: 700; fill: var(--primary); }
.ic-c { font-size: 11.5px; font-weight: 500; fill: var(--fg); }
.ic-cd { font-size: 11.2px; font-weight: 500; fill: var(--muted); }
.ic-bg { fill: var(--bg); fill-opacity: 0.96; }
@media (max-width: 640px) {
.cp-card { padding: 0.65rem 0.65rem 0.6rem; }
}
</style>

本模块对应期末试卷中的**中间代码生成题（控制流语句的三地址码 / 四元式与回填技术）**，以及常考的 **`do-while` 自底向上翻译模式**。这部分套路最固定，统一采用课程的**真/假出口双指令回填法**，比“条件取反”写法更不容易在考场上填错标号。

## 1 核心 4 条万能模板

### 1.1 单个条件判断永远固定写成【2 行】，绝不条件取反

遇到关系表达式 `x rop y`（如 `x < y`），先留空跳转目标，等后面行号排完再回头填空（即**回填**）：

| 行 | 语义 | 三地址码写法 | 四元式写法 |
| :---: | --- | --- | --- |
| 第 1 行 | **真出口** (`truelist`) | `if x < y goto P` | `(j<, x, y, P)` |
| 第 2 行 | **假出口** (`falselist`) | `goto Q` | `(j, _, _, Q)` |

*(常见关系运算符：`j<`、`j<=`、`j>`、`j>=`、`j=`、`j<>`；无条件跳转统一写 `(j, _, _, 目标行号)`。)*

### 1.2 布尔短路 `&&` 与 `||` 拉链规则

记住两句口诀，写嵌套条件永远不绕晕：

- **`E1 && E2`（一假全假）**：
  - `E1` 的**真出口** $\to$ 跳到紧挨着的 **`E2` 开头**（继续测第 2 个条件）；
  - `E1` 的**假出口** $\to$ 直接并入整条条件的**假出口**（短路跳过 `E2`！）。
- **`E1 || E2`（一真全真）**：
  - `E1` 的**真出口** $\to$ 直接并入整条条件的**真出口**（短路跳过 `E2`！）；
  - `E1` 的**假出口** $\to$ 跳到紧挨着的 **`E2` 开头**（第 1 个为假才测第 2 个）。

<figure class="cp-card">
<div class="cp-card-head">
<span class="cp-card-title">图 5-1：布尔短路拉链连接示意图（&& 与 ||）</span>
<span class="cp-card-sub">蓝色实线 = 真出口 truelist ｜ 橙色实线 = 假出口 falselist</span>
</div>
<div class="cp-scroll">
<svg class="cp-svg" viewBox="0 0 760 218" role="img" aria-label="布尔短路连接示意图">
<defs>
<marker id="ic1-a1" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto-start-reverse"><path d="M 0 1.5 L 8.5 5 L 0 8.5 z" fill="var(--c1)"/></marker>
<marker id="ic1-a2" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto-start-reverse"><path d="M 0 1.5 L 8.5 5 L 0 8.5 z" fill="var(--c2)"/></marker>
</defs>
<text x="190" y="22" text-anchor="middle" class="ic-t">E1 &amp;&amp; E2（一假全假）</text>
<rect x="38" y="42" width="110" height="58" class="ic-box-e"/>
<text x="93" y="64" text-anchor="middle" class="ic-tp mono">E1</text>
<text x="93" y="83" text-anchor="middle" class="ic-cd mono">if E1 goto / goto</text>
<rect x="220" y="42" width="110" height="58" class="ic-box-e"/>
<text x="275" y="64" text-anchor="middle" class="ic-tp mono">E2</text>
<text x="275" y="83" text-anchor="middle" class="ic-cd mono">if E2 goto / goto</text>
<line x1="148" y1="60" x2="218" y2="60" class="ic-edge-1" marker-end="url(#ic1-a1)"/>
<rect x="163" y="42" width="40" height="14" class="ic-bg"/>
<text x="183" y="53" text-anchor="middle" class="ic-t1">真→E2</text>
<path d="M 148,84 L 180,84 L 180,152 L 328,152" class="ic-edge-2" marker-end="url(#ic1-a2)"/>
<path d="M 330,84 L 352,84 L 352,152 L 330,152" class="ic-edge-2"/>
<circle cx="330" cy="152" r="2.8" fill="var(--c2)"/>
<line x1="330" y1="152" x2="365" y2="152" class="ic-edge-2" marker-end="url(#ic1-a2)"/>
<text x="252" y="145" text-anchor="middle" class="ic-t2">假出口合并：E1.f ∪ E2.f</text>
<text x="252" y="172" text-anchor="middle" class="ic-cd">（短路：E1 假直接跳出）</text>
<path d="M 330,60 L 365,60" class="ic-edge-1" marker-end="url(#ic1-a1)"/>
<text x="348" y="48" text-anchor="middle" class="ic-t1">E.t=E2.t</text>
<line x1="380" y1="18" x2="380" y2="202" stroke="var(--border)" stroke-width="1.2" stroke-dasharray="5 4"/>
<text x="570" y="22" text-anchor="middle" class="ic-t">E1 || E2（一真全真）</text>
<rect x="418" y="42" width="110" height="58" class="ic-box-e"/>
<text x="473" y="64" text-anchor="middle" class="ic-tp mono">E1</text>
<text x="473" y="83" text-anchor="middle" class="ic-cd mono">if E1 goto / goto</text>
<rect x="600" y="42" width="110" height="58" class="ic-box-e"/>
<text x="655" y="64" text-anchor="middle" class="ic-tp mono">E2</text>
<text x="655" y="83" text-anchor="middle" class="ic-cd mono">if E2 goto / goto</text>
<line x1="528" y1="84" x2="598" y2="84" class="ic-edge-2" marker-end="url(#ic1-a2)"/>
<rect x="543" y="88" width="40" height="14" class="ic-bg"/>
<text x="563" y="99" text-anchor="middle" class="ic-t2">假→E2</text>
<path d="M 528,60 L 560,60 L 560,152 L 708,152" class="ic-edge-1" marker-end="url(#ic1-a1)"/>
<path d="M 710,60 L 732,60 L 732,152 L 710,152" class="ic-edge-1"/>
<circle cx="710" cy="152" r="2.8" fill="var(--c1)"/>
<line x1="710" y1="152" x2="745" y2="152" class="ic-edge-1" marker-end="url(#ic1-a1)"/>
<text x="632" y="145" text-anchor="middle" class="ic-t1">真出口合并：E1.t ∪ E2.t</text>
<text x="632" y="172" text-anchor="middle" class="ic-cd">（短路：E1 真直接进去）</text>
<path d="M 710,84 L 745,84" class="ic-edge-2" marker-end="url(#ic1-a2)"/>
<text x="728" y="102" text-anchor="middle" class="ic-t2">E.f=E2.f</text>
<text x="380" y="204" text-anchor="middle" class="ic-cd">口诀：&amp;&amp; 真走下一个、假并出口；|| 假走下一个、真并出口</text>
</svg>
</div>
</figure>

### 1.3 三种控制结构的固定骨架（从 `100` 开始编号）

- **`if E then S1 else S2`**：写 `E`（真 $\to$ `S1`，假 $\to$ `S2`）$\to$ 写 `S1`，**末尾补 `goto 整句出口`**（跳过 `else`）$\to$ 写 `S2`。
- **`while E do S1`**：记开头行号 `S.begin` $\to$ 写 `E`（真 $\to$ `S1`，假 $\to$ 跳出循环）$\to$ 写 `S1`，**末尾补 `goto S.begin`**。
- **`do S1 while E`**：记 `S1` 开头行号 `M1` $\to$ **先写 `S1`** $\to$ 再写 `E`（**真 $\to$ 回 `M1`**，**假 $\to$ 跳出循环**）。

<figure class="cp-card">
<div class="cp-card-head">
<span class="cp-card-title">图 5-2：三大控制结构真假出口回填骨架</span>
<span class="cp-card-sub">严格对齐第 6 章控制流代码布局（含 do-while 的 M1 / M2 标记点）</span>
</div>
<div class="cp-scroll">
<svg class="cp-svg" viewBox="0 0 760 286" role="img" aria-label="if-then-else、while-do 与 do-while 控制流回填结构图">
<defs>
<marker id="ic2-a1" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto-start-reverse"><path d="M 0 1.5 L 8.5 5 L 0 8.5 z" fill="var(--c1)"/></marker>
<marker id="ic2-a2" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto-start-reverse"><path d="M 0 1.5 L 8.5 5 L 0 8.5 z" fill="var(--c2)"/></marker>
<marker id="ic2-an" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto-start-reverse"><path d="M 0 1.5 L 8.5 5 L 0 8.5 z" fill="var(--fg)"/></marker>
</defs>
<text x="126" y="20" text-anchor="middle" class="ic-t">if E then S1 else S2</text>
<rect x="66" y="34" width="120" height="40" class="ic-box-e"/>
<text x="126" y="59" text-anchor="middle" class="ic-tp mono">E.code</text>
<rect x="66" y="96" width="120" height="40" class="ic-box-1"/>
<text x="126" y="121" text-anchor="middle" class="ic-c mono">S1.code (M1)</text>
<rect x="66" y="142" width="120" height="28" class="ic-box"/>
<text x="126" y="160" text-anchor="middle" class="ic-c mono">goto S.next</text>
<rect x="66" y="192" width="120" height="40" class="ic-box-2"/>
<text x="126" y="217" text-anchor="middle" class="ic-c mono">S2.code (M2)</text>
<line x1="66" y1="256" x2="186" y2="256" class="ic-edge-d"/>
<text x="126" y="272" text-anchor="middle" class="ic-cd mono">S.next（出口）</text>
<path d="M 126,74 L 126,94" class="ic-edge-1" marker-end="url(#ic2-a1)"/>
<text x="148" y="88" class="ic-t1">E.true</text>
<path d="M 66,54 L 30,54 L 30,212 L 64,212" class="ic-edge-2" marker-end="url(#ic2-a2)"/>
<text x="26" y="132" text-anchor="middle" class="ic-t2" transform="rotate(-90 26 132)">to E.false</text>
<path d="M 186,156 L 224,156 L 224,256 L 188,256" class="ic-edge-n" marker-end="url(#ic2-an)"/>
<line x1="126" y1="232" x2="126" y2="254" class="ic-edge-n" marker-end="url(#ic2-an)"/>
<line x1="254" y1="14" x2="254" y2="274" stroke="var(--border)" stroke-width="1.2" stroke-dasharray="5 4"/>
<text x="380" y="20" text-anchor="middle" class="ic-t">while E do S1</text>
<text x="318" y="48" class="ic-cd mono">M1 (S.begin):</text>
<rect x="320" y="56" width="120" height="40" class="ic-box-e"/>
<text x="380" y="81" text-anchor="middle" class="ic-tp mono">E.code</text>
<rect x="320" y="122" width="120" height="44" class="ic-box-1"/>
<text x="380" y="149" text-anchor="middle" class="ic-c mono">S1.code (M2)</text>
<rect x="320" y="172" width="120" height="30" class="ic-box"/>
<text x="380" y="191" text-anchor="middle" class="ic-c mono">goto S.begin</text>
<line x1="320" y1="256" x2="440" y2="256" class="ic-edge-d"/>
<text x="380" y="272" text-anchor="middle" class="ic-cd mono">S.next（退出循环）</text>
<path d="M 380,96 L 380,120" class="ic-edge-1" marker-end="url(#ic2-a1)"/>
<text x="402" y="112" class="ic-t1">E.true</text>
<path d="M 320,187 L 284,187 L 284,76 L 318,76" class="ic-edge-n" marker-end="url(#ic2-an)"/>
<text x="279" y="132" text-anchor="middle" class="ic-cd" transform="rotate(-90 279 132)">回判条件</text>
<path d="M 440,76 L 478,76 L 478,256 L 442,256" class="ic-edge-2" marker-end="url(#ic2-a2)"/>
<text x="485" y="168" text-anchor="middle" class="ic-t2" transform="rotate(90 485 168)">to E.false</text>
<line x1="506" y1="14" x2="506" y2="274" stroke="var(--border)" stroke-width="1.2" stroke-dasharray="5 4"/>
<text x="634" y="20" text-anchor="middle" class="ic-t">do S1 while E</text>
<text x="572" y="48" class="ic-cd mono">M1 (循环体起点):</text>
<rect x="574" y="56" width="120" height="48" class="ic-box-1"/>
<text x="634" y="85" text-anchor="middle" class="ic-c mono">S1.code</text>
<text x="572" y="128" class="ic-cd mono">M2 (条件起点):</text>
<rect x="574" y="136" width="120" height="44" class="ic-box-e"/>
<text x="634" y="163" text-anchor="middle" class="ic-tp mono">E.code</text>
<line x1="574" y1="256" x2="694" y2="256" class="ic-edge-d"/>
<text x="634" y="272" text-anchor="middle" class="ic-cd mono">S.next（退出循环）</text>
<line x1="634" y1="104" x2="634" y2="134" class="ic-edge-n" marker-end="url(#ic2-an)"/>
<path d="M 574,158 L 538,158 L 538,80 L 572,80" class="ic-edge-1" marker-end="url(#ic2-a1)"/>
<text x="533" y="120" text-anchor="middle" class="ic-t1" transform="rotate(-90 533 120)">E.true 回 M1</text>
<line x1="634" y1="180" x2="634" y2="254" class="ic-edge-2" marker-end="url(#ic2-a2)"/>
<text x="664" y="222" class="ic-t2">E.false</text>
</svg>
</div>
</figure>

### 1.4 赋值语句拆临时变量规则

- 简单拷贝 `x = y` $\to$ 1 句：`x = y`（四元式 `(:=, y, _, x)`）。
- 带运算 `z = x + 1` $\to$ 拆 2 句：`t1 = x + 1`、`z = t1`（四元式 `(+, x, 1, t1)`、`(:=, t1, _, z)`）。
- **得分重心提示**：批改核心永远在**控制流的真假出口跳转和回填标号闭环**，临时变量命名（如 `t1/t2` 或直接写目标变量）按题意保持一致即可。

## 2 三道核心真题与母题精讲

### 2.1 母题 1：随堂复习题 P4（`while` 嵌套 `if-else` 再嵌套 `while`）

> **题目**：将下列语句翻译为三地址码（从 `100` 开始编号）：
>
> ```c
> while a < b do
>     if c < 5 then
>         while x > y do z = x + 1;
>     else
>         x = y;
> ```

**做题顺序**：先从上往下排代码（跳转地址先留空），排完再一口气把所有行号填进去：

| 行号 | 三地址码（标准答案） | 对应四元式写法 | 回填说明 |
| :---: | --- | --- | --- |
| **100** | `if a < b goto 102` | `(j<, a, b, 102)` | 外层 `while` 真 $\to$ 进循环体 `102` |
| **101** | `goto 112` | `(j, _, _, 112)` | 外层 `while` 假 $\to$ 跳出整句到 `112` |
| **102** | `if c < 5 goto 104` | `(j<, c, 5, 104)` | `if` 真 $\to$ 进 `then`（内层 `while`）`104` |
| **103** | `goto 110` | `(j, _, _, 110)` | `if` 假 $\to$ 进 `else` 分支 `110` |
| **104** | `if x > y goto 106` | `(j>, x, y, 106)` | 内层 `while` 真 $\to$ 进内层循环体 `106` |
| **105** | `goto 100` | `(j, _, _, 100)` | **关键**：内层 `while` 假说明 `then` 结束，回外层头 **`100`** |
| **106** | `t1 = x + 1` | `(+, x, 1, t1)` | 赋值拆分第 1 句 |
| **107** | `z = t1` | `(:=, t1, _, z)` | 赋值拆分第 2 句 |
| **108** | `goto 104` | `(j, _, _, 104)` | 内层 `while` 末跳回内层判断头 **`104`** |
| **109** | `goto 100` | `(j, _, _, 100)` | `then` 末跳过 `else`，回外层头 **`100`** |
| **110** | `x = y` | `(:=, y, _, x)` | `else` 分支起点 |
| **111** | `goto 100` | `(j, _, _, 100)` | 外层 `while` 末跳回 **`100`** |
| **112** | *(出口)* | *(出口)* | 整条语句结束位置 |

> **必盯坑点（`105` 行）**：内层 `while x > y` 退出时，代表 `if` 的 `then` 分支已经执行完了，**绝不能顺滑掉进 `110` 的 `else` 分支**，必须直接回到外层 `while` 的 `100` 行重新判断 `a < b`！

### 2.2 母题 2：2025 秋真题 Q5（`if-else` 嵌套 `do-while`）

> **题目**：写出下面语句对应的四元式序列（从 `100` 开始编号）：
>
> ```c
> if (i < -2)
>     do {
>         x = y + 1;
>         j = j - 1;
>         i = i - 3;
>     } while (i < j);
> else {
>     y = i + 3;
> }
> ```

| 行号 | 四元式（标准答案） | 对应三地址含义 | 回填说明 |
| :---: | --- | --- | --- |
| **100** | `(j<, i, -2, 102)` | `if i < -2 goto 102` | `if` 真 $\to$ 进 `do` 循环体 `102` |
| **101** | `(j, _, _, 110)` | `goto 110` | `if` 假 $\to$ 进 `else` 分支 `110` |
| **102** | `(+, y, 1, t1)` | `t1 = y + 1` | `do` 循环体起点 |
| **103** | `(:=, t1, _, x)` | `x = t1` | |
| **104** | `(-, j, 1, t2)` | `t2 = j - 1` | |
| **105** | `(:=, t2, _, j)` | `j = t2` | |
| **106** | `(-, i, 3, t3)` | `t3 = i - 3` | |
| **107** | `(:=, t3, _, i)` | `i = t3` | |
| **108** | `(j<, i, j, 102)` | `if i < j goto 102` | `do-while` 真 $\to$ 跳回 **`102`** 继续循环 |
| **109** | `(j, _, _, 112)` | `goto 112` | `do-while` 假 $\to$ 跳过 `else` 直达出口 **`112`** |
| **110** | `(+, i, 3, t4)` | `t4 = i + 3` | `else` 分支起点 |
| **111** | `(:=, t4, _, y)` | `y = t4` | |
| **112** | *(出口)* | *(出口)* | 结束 |

*(备注：若严格套用 `if E then M1 S1 N else M2 S2` 中空标记 `N` 额外生成的 `110: (j, _, _, 113)`，则 `else` 从 `111` 开始、出口为 `113`。两种写法只要跳转目标完全闭环均正确。)*

### 2.3 母题 3：嵌套循环 + `&&` 短路（2021 复习卷 Q9）

> **题目**：将下面的语句翻译成四元式序列（从 `100` 开始编号）：
>
> ```c
> while A < C and B < D do
>     if A = 1 then C := C + 1
>     else while A <= D do A := A + 2;
> ```

| 行号 | 四元式（标准答案） | 回填说明 |
| :---: | --- | --- |
| **100** | `(j<, A, C, 102)` | `and` 第 1 个条件为真 $\to$ 继续测 `102` |
| **101** | `(j, _, _, 113)` | `and` 短路：假出口直接并入外层出口 **`113`** |
| **102** | `(j<, B, D, 104)` | `and` 第 2 个条件为真 $\to$ 进循环体 `104` |
| **103** | `(j, _, _, 113)` | 假出口回填外层出口 **`113`** |
| **104** | `(j=, A, 1, 106)` | `if` 真 $\to$ 进 `then` 分支 `106` |
| **105** | `(j, _, _, 108)` | `if` 假 $\to$ 进 `else`（内层 `while`）`108` |
| **106** | `(+, C, 1, C)` | `C := C + 1`（也可拆成临时变量 `t1` 两句） |
| **107** | `(j, _, _, 112)` | 跳过 `else` 分支汇合至 `112` |
| **108** | `(j<=, A, D, 110)` | 内层 `while` 真 $\to$ 进内层循环体 `110` |
| **109** | `(j, _, _, 112)` | 内层 `while` 假 $\to$ 汇合至 `112` |
| **110** | `(+, A, 2, A)` | `A := A + 2` |
| **111** | `(j, _, _, 108)` | 内层 `while` 末跳回 **`108`** |
| **112** | `(j, _, _, 100)` | 外层 `while` 末统一跳回 **`100`** |
| **113** | *(出口)* | 整条语句结束 |

*(这里 `107` 和 `109` 也可以直接写成 `(j, _, _, 100)` 省去中转，写 `112` 再回 `100` 则与教材标准答案逐行一致。)*

## 3 必背大题：自底向上 `do S1 while E` 翻译模式

复习 PPT 中的经典考法：针对自下而上的语法分析器，为 `S → do S1 while E` 构造翻译模式（要求写出改写后的产生式与对应的语义动作）。

核心想法就是**埋两个空标记 `M1`、`M2`**，分别记录循环体 `S1` 起点和条件 `E` 起点的四元式编号：

1. **改写后的产生式**：

$$
\begin{aligned}
S &\to \mathbf{do}\ M_1\ S_1\ \mathbf{while}\ M_2\ E \\
M &\to \varepsilon
\end{aligned}
$$

2. **对应的语义动作**：

```text
M → ε
  { M.quad := nextquad; }

S → do M1 S1 while M2 E
  {
    backpatch(S1.nextlist, M2.quad);   // S1 执行完跳去测条件 E（M2 处）
    backpatch(E.truelist,  M1.quad);   // E 为真跳回循环体 S1 开头（M1 处）
    S.nextlist := E.falselist;         // E 为假退出整个 do-while 循环
  }
```

三句口诀：**`S1` 完去 `M2`，`E` 真回 `M1`，`E` 假往外走**。

## 4 考场防错红线清单

1. **看清起始编号**：题面要求从 `100` 开始就绝不要从 `1` 开始，结尾留一个空出口标号（如 `112` / `113`）让假出口有处落脚。
2. **绝不乱取反**：统一写“真跳 + 假跳”两行模板，不把 `a < b` 改成 `a >= b`，避免改漏等号。
3. **`then` 末必须跳过 `else`**：`if-then-else` 的 `then` 分支结束后，忘了补 `goto 整句出口`（或在循环里回 `while` 头）会直接串进 `else`。
4. **内层循环假出口回哪**：外层是 `while`、内层是 `if-then-while` 时，内层 `while` 退出必须回到**外层 `while` 判断头**，绝不落入 `else`。
5. **交卷前走查 2 条路径**：用笔顺着序号走一遍“条件全真”和“条件全假”，确认没有任何悬空空位或死循环。
6. **分清题面格式**：要“四元式”就写成 `(j<, a, b, 102)`、`(j, _, _, 112)`；要“三地址码”就写成 `if a < b goto 102`、`goto 112`。
