---
title: "cumt编译技术期末考速通笔记（1）｜形式语言与有限自动机"
description: "编译技术模块（1），覆盖编译总框与符号串集合运算、文法四元组、二义性证明、短语/句柄/活前缀、右线性文法与状态转换图、正规式逐步分裂法转 NFA/DFA/最小化完整手算。"
date: 2026-12-16T22:25:00+08:00
lastmod: 2026-12-30T10:45:00+08:00
draft: false
tags: ["CUMT", "编译技术", "期末复习", "自动机", "形式语言"]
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
.cp-svg { width: 100%; min-width: 580px; height: auto; display: block; }
.cp-svg text { font-family: "PingFang SC", "Microsoft YaHei", "Noto Sans SC", system-ui, -apple-system, sans-serif; }
.cp-edge { fill: none; stroke: var(--fg); stroke-width: 1.5; stroke-linecap: round; stroke-linejoin: round; }
.cp-edge-1 { fill: none; stroke: var(--c1); stroke-width: 1.5; stroke-linecap: round; stroke-linejoin: round; }
.cp-edge-2 { fill: none; stroke: var(--c2); stroke-width: 1.5; stroke-linecap: round; stroke-linejoin: round; }
.cp-st { fill: var(--surface); stroke: var(--fg); stroke-width: 1.65; }
.cp-st-start { fill: var(--surface); stroke: var(--c1); stroke-width: 1.7; }
.cp-st-acc { fill: var(--surface); stroke: var(--primary); stroke-width: 1.7; }
.cp-st-acc-in { fill: none; stroke: var(--primary); stroke-width: 1.3; }
.cp-st-t { font-size: 13px; fill: var(--fg); font-weight: 700; }
.cp-lbl-bg { fill: var(--bg); fill-opacity: 0.96; }
.cp-lbl { font-size: 12px; fill: var(--fg); font-weight: 600; }
.cp-lbl-1 { font-size: 12px; fill: var(--c1); font-weight: 600; }
.cp-lbl-2 { font-size: 12px; fill: var(--c2); font-weight: 600; }
.cp-lbl-mut { font-size: 12px; fill: var(--muted); font-weight: 500; }
.cp-tr-edge { fill: none; stroke: var(--fg); stroke-width: 1.45; stroke-linecap: round; }
.cp-tr-nt { font-size: 14px; fill: var(--fg); font-weight: 700; }
.cp-tr-tm { font-size: 14px; fill: var(--c1); font-weight: 700; }
.cp-hl { fill: var(--c2); fill-opacity: 0.08; stroke: var(--c2); stroke-width: 1.4; stroke-dasharray: 4 3; }
.cp-hl-1 { fill: var(--c1); fill-opacity: 0.08; stroke: var(--c1); stroke-width: 1.4; stroke-dasharray: 4 3; }
@media (max-width: 640px) {
  .cp-card { padding: 0.65rem 0.65rem 0.6rem; }
  .cp-svg { min-width: 560px; }
}
</style>

本模块对应期末试卷**第 1 题（15～20 分）**，覆盖编译过程总框、前后文无关文法、词法分析与有限自动机核心考点，结合随堂复习题 P1/P2/P5 与复习 PPT 例题整理，属于最容易拿满的“第一梯队送分盘”。

## 1 编译过程总框与字母表/符号串集合运算

### 1.1 编译程序 5 个阶段（只需看懂位置，不考概念背诵）

源程序（字符串）依次经过：**词法分析器**（输出单词符号）→ **语法分析器**（输出语法单位/语法树）→ **语义分析与中间代码生成器**（输出四元式/三地址码）→ **代码优化器**（基本块、流图、DAG、循环优化）→ **目标代码生成器**（目标程序）。**表格管理**与**出错处理**贯穿全程。

### 1.2 集合运算：并、连接与闭包（习题 2-1）

设 $A, B$ 为符号串集合：

- **并（或）**：$A + B = A \cup B = \{w \mid w \in A \text{ 或 } w \in B\}$
- **连接**：$AB = \{xy \mid x \in A \text{ 且 } y \in B\}$（**有先后顺序**，$A$ 的元素必须在左，$B$ 的元素必须在右）
- **方幂与闭包**：
  - $A^0 = \{\varepsilon\}$（空串集合，不是空集 $\varnothing$！），$A^1 = A$，$A^2 = AA$
  - **正闭包**：$A^+ = \bigcup_{i=1}^{\infty} A^i = A^1 \cup A^2 \cup A^3 \cup \cdots$（**不含** $\varepsilon$，除非 $A$ 本身含 $\varepsilon$）
  - **自反传递闭包**：$A^* = \bigcup_{i=0}^{\infty} A^i = A^0 \cup A^1 \cup A^2 \cup \cdots$（**一定含** $\varepsilon$）

**高频疑问：$A$ 和 $B$ 元素个数不一样怎么办？**

完全不影响！$AB$ 不是“一对一配对”，而是**乘法原理的两两搭配**（像挑上衣配裤子）：
- 例：$A = \{a, b, c\}$（3 个），$B = \{0, 1\}$（2 个）$\Rightarrow AB = \{a0, a1, b0, b1, c0, c1\}$（共 $3 \times 2 = 6$ 个）。
- **习题 2-1**：$A_1 = \{a,\dots,z\}$（26 个），$A_2 = \{0,\dots,9\}$（10 个）：
  - $A_1$ 上长度为 2 的符号串共 $26 \times 26 = 676$ 个；
  - 集合 $A_1 A_2$ 含 $26 \times 10 = 260$ 个元素。
- **防坑提醒**：只有拼接结果**不会撞车重复**时元素个数才直接相乘；若如 $A=\{a, aa\}, B=\{a\}$ 拼出重复串 `aa`，结果必须去重（`{aa, aaa}`）。

## 2 文法、推导、句型与句子

上下文无关文法（CFG）是一个四元组 $G = (V_T, V_N, S, P)$：

- **$V_T$（终结符）**：最终出现在句子里的基本符号，一般用小写字母或运算符表示（如 `a, b, +, *, (, ), i`）。
- **$V_N$（非终结符）**：语法成分的名字，能继续展开，一般用大写字母表示（如 `S, E, T, F, P`）。
- **$S$（开始符号）**：推导的起点，属于 $V_N$。
- **$P$（产生式集合）**：形如 $A \to \alpha$ 的替换规则。

### 推导、句型与句子的区别

从开始符号 $S$ 出发，反复用产生式右部替换左部，得到符号串 $\alpha$，记作 $S \Rightarrow^* \alpha$：

- **句型**：推导过程中出现的任意符号串（可同时含非终结符和终结符，包括 $S$ 本身）。
- **句子**：**仅含终结符**的句型。
- **最左推导**：每一步总是替换当前句型中**最左边**的非终结符（自顶向下分析 LL 对应最左推导）。
- **最右推导（规范推导）**：每一步总是替换当前句型中**最右边**的非终结符；其**逆过程称为规范归约（最左归约）**（自底向上分析 LR 对应最右推导的逆过程）。

**零基础 3 条死规矩**：
1. 推导箭头写双横线 $\Rightarrow$（多步写 $\Rightarrow^+$ 或 $\Rightarrow^*$），产生式箭头写单横线 $\to$，不要混用。
2. **每个单步箭头 $\Rightarrow$ 每次只能替换 1 个非终结符，不能跳步！** 例如规则只有 $S \to S+S \mid a$ 时，想得到 `a+a` 不能直接写 $S \Rightarrow a+a$，必须走 $S \Rightarrow S+S \Rightarrow a+S \Rightarrow a+a$。
3. **绝对不能自己加括号**：规则右部写什么就原封不动粘贴什么，括号不是推导时补出来的。

## 3 语法树与证明文法二义性

**定义**：如果文法 $G$ 存在**某一个句子**，对应**两棵（或以上）结构不同的语法分析树**（等价地，存在两个不同的最左推导，或两个不同的最右推导），则称文法 $G$ 是**二义性文法**。

**画树唯一铁律**：每用一条规则 $A \to \text{右部}$，就在树中找到对应的 $A$，从它下面画树枝，把右部每个符号从左到右挂上去。

### 考场 4 步证法

1. **选最短反例串**：优先选连续运算符、缺少括号或题面提示的短串（如 `a+a+a`、`a+a*a`、`p and q and p`、`ii*`）。
2. **写出两种不同的最左推导**（或直接画两棵树）。
3. **画出两棵结构不同的语法树**，确保结合方向或运算层次真的不同。
4. **写明结论**：因为句子 `xxx` 存在两棵结构不同的语法分析树，故该文法是二义性文法。

**高频避坑**：同一棵语法树，先展开左边还是先展开右边，得到的“最左推导”和“最右推导”对应的是**同一棵树**，**不能**用来证明二义性！必须让**树形结构本身不同**。

### 真题示范 1（2024 秋 Q1.2 / 随堂复习题 P1）

文法：$S \to S * S \mid S + S \mid (S) \mid a$，证明其二义性。

- **反例一（`a + a + a`，左结合 vs 右结合）**：
  - 推导 1：$S \Rightarrow S+S \Rightarrow S+S+S \Rightarrow a+S+S \Rightarrow a+a+S \Rightarrow a+a+a$
  - 推导 2：$S \Rightarrow S+S \Rightarrow a+S \Rightarrow a+S+S \Rightarrow a+a+S \Rightarrow a+a+a$

<figure class="cp-card">
<figcaption class="cp-card-head"><span class="cp-card-title">图 1-1：句子 a + a + a 的两棵不同语法分析树</span><span class="cp-card-sub">左结合 (a+a)+a vs 右结合 a+(a+a)</span></figcaption>
<div class="cp-scroll">
<svg viewBox="0 0 720 256" class="cp-svg" role="img" aria-label="a+a+a 的两棵不同语法分析树">
  <text x="176" y="22" text-anchor="middle" class="cp-lbl-1">树 1：左结合 (a + a) + a</text>
  <line x1="190" y1="54" x2="122" y2="96" class="cp-tr-edge"/>
  <line x1="190" y1="54" x2="190" y2="96" class="cp-tr-edge"/>
  <line x1="190" y1="54" x2="258" y2="96" class="cp-tr-edge"/>
  <line x1="122" y1="116" x2="64" y2="158" class="cp-tr-edge"/>
  <line x1="122" y1="116" x2="122" y2="158" class="cp-tr-edge"/>
  <line x1="122" y1="116" x2="180" y2="158" class="cp-tr-edge"/>
  <line x1="258" y1="116" x2="258" y2="158" class="cp-tr-edge"/>
  <line x1="64" y1="178" x2="64" y2="218" class="cp-tr-edge"/>
  <line x1="180" y1="178" x2="180" y2="218" class="cp-tr-edge"/>
  <text x="190" y="50" text-anchor="middle" class="cp-tr-nt">S</text>
  <text x="122" y="112" text-anchor="middle" class="cp-tr-nt">S</text>
  <text x="190" y="112" text-anchor="middle" class="cp-tr-tm">+</text>
  <text x="258" y="112" text-anchor="middle" class="cp-tr-nt">S</text>
  <text x="64" y="174" text-anchor="middle" class="cp-tr-nt">S</text>
  <text x="122" y="174" text-anchor="middle" class="cp-tr-tm">+</text>
  <text x="180" y="174" text-anchor="middle" class="cp-tr-nt">S</text>
  <text x="258" y="174" text-anchor="middle" class="cp-tr-tm">a</text>
  <text x="64" y="234" text-anchor="middle" class="cp-tr-tm">a</text>
  <text x="180" y="234" text-anchor="middle" class="cp-tr-tm">a</text>

  <line x1="360" y1="18" x2="360" y2="240" stroke="var(--border)" stroke-width="1" stroke-dasharray="4 4"/>

  <text x="544" y="22" text-anchor="middle" class="cp-lbl-2">树 2：右结合 a + (a + a)</text>
  <line x1="530" y1="54" x2="462" y2="96" class="cp-tr-edge"/>
  <line x1="530" y1="54" x2="530" y2="96" class="cp-tr-edge"/>
  <line x1="530" y1="54" x2="598" y2="96" class="cp-tr-edge"/>
  <line x1="462" y1="116" x2="462" y2="158" class="cp-tr-edge"/>
  <line x1="598" y1="116" x2="540" y2="158" class="cp-tr-edge"/>
  <line x1="598" y1="116" x2="598" y2="158" class="cp-tr-edge"/>
  <line x1="598" y1="116" x2="656" y2="158" class="cp-tr-edge"/>
  <line x1="540" y1="178" x2="540" y2="218" class="cp-tr-edge"/>
  <line x1="656" y1="178" x2="656" y2="218" class="cp-tr-edge"/>
  <text x="530" y="50" text-anchor="middle" class="cp-tr-nt">S</text>
  <text x="462" y="112" text-anchor="middle" class="cp-tr-nt">S</text>
  <text x="530" y="112" text-anchor="middle" class="cp-tr-tm">+</text>
  <text x="598" y="112" text-anchor="middle" class="cp-tr-nt">S</text>
  <text x="462" y="174" text-anchor="middle" class="cp-tr-tm">a</text>
  <text x="540" y="174" text-anchor="middle" class="cp-tr-nt">S</text>
  <text x="598" y="174" text-anchor="middle" class="cp-tr-tm">+</text>
  <text x="656" y="174" text-anchor="middle" class="cp-tr-nt">S</text>
  <text x="540" y="234" text-anchor="middle" class="cp-tr-tm">a</text>
  <text x="656" y="234" text-anchor="middle" class="cp-tr-tm">a</text>
</svg>
</div>
</figure>

- **反例二（`a + a * a`，直观体现“无优先级导致两种断句”）**：
  - 推导 1（先算乘 `a+(a*a)`）：$S \Rightarrow S+S \Rightarrow a+S \Rightarrow a+S*S \Rightarrow a+a*S \Rightarrow a+a*a$
  - 推导 2（先算加 `(a+a)*a`）：$S \Rightarrow S*S \Rightarrow S+S*S \Rightarrow a+S*S \Rightarrow a+a*S \Rightarrow a+a*a$
  - **为什么有二义性**：因为该文法把 `+` 和 `*` 放在同一层 `S` 中，计算机不认数学优先级，导致同一串字符能按两种顺序组合。

### 真题示范 2（2025 秋 Q1.2）

文法：
$$
E \to T, \quad T \to E+T \mid F \mid iF, \quad F \to E* \mid P \mid (E), \quad P \to i
$$

选反例句子 `ii*`——因为规则 `T → iF` 在左边加 `i`、`F → E*` 在右边加 `*`，且 `E → T → F → E` 可绕圈，星号 `*` 既可以只绑在第二个 `i` 上（`i(i*)`），也可以绑在整个 `ii` 上（`(ii)*`）：

- **最左推导 1（先吐左边的 `i`，再放右边的 `*`）**：
  $$E \Rightarrow T \Rightarrow iF \Rightarrow iE* \Rightarrow iT* \Rightarrow iF* \Rightarrow iP* \Rightarrow ii*$$
- **最左推导 2（先放右边的 `*`，再吐左边的 `i`）**：
  $$E \Rightarrow T \Rightarrow F \Rightarrow E* \Rightarrow T* \Rightarrow iF* \Rightarrow iP* \Rightarrow ii*$$

两棵语法树结构明显不同（树 1 上层先分 `iF`，树 2 上层先走 `F → E*`），故该文法为二义性文法。

## 4 短语、直接短语、句柄与活前缀

拿出一棵完整语法树，四个概念全部可以**看图秒杀**：

| 概念 | 看图定义（零基础速记） | 易错点 |
| --- | --- | --- |
| **短语** | 语法树中**任意一棵子树**（非单叶子）的全部叶子从左到右拼成的串 | 不要漏掉整棵树自身（即整个句型本身也是短语） |
| **直接短语** | **树高为 1** 的子树（根的所有孩子都是叶子，不再往下分叉）的叶子串 | 也叫简单短语；若有多棵高度为 1 的子树，全部都要列出 |
| **句柄** | **最左边**的直接短语 | 是“最左直接短语”，不是“最左短语” |
| **活前缀** | **规范句型（右句型）**中，**从最左端到句柄末端（含句柄）**的所有前缀 | **句柄右边哪怕一个符号都不能放进活前缀！** 空串 $\varepsilon$ 也是活前缀 |

**必背性质（自底向上分析核心）**：
- 对无二义性文法的**规范句型（右句型）**，句柄唯一，且**句柄右侧只能出现终结符（绝不会出现非终结符）**。
- 活前缀对应 LR 分析中符号栈里合法可能出现的前缀，只可能有 3 种状态：① 尚未碰到句柄；② 只含句柄的一部分；③ 已含完整句柄（称为**可归前缀**，此时栈顶立刻归约）。
- **同名符号必标下标**（如 `F1, F2`、`B1, B2`），否则极其容易把不是短语的符号误算进去。

### 真题示范 1（随堂复习题 P5 / 课件原题：`F+Fi(`）

文法：
$$
S \to V, \quad V \to T \mid ViT, \quad T \to F \mid T+F, \quad F \to )V* \mid (
$$

求句型 **`F + F i (`** 的短语、直接短语与句柄。

**倒推切分技巧**：专找全篇只出现一次的特殊符号当切口！只有 `V → ViT` 能产生 `i`，只有 `T → T+F` 能产生 `+`。给两个 `F` 标为 `F1, F2`，画树如下：

<figure class="cp-card">
<figcaption class="cp-card-head"><span class="cp-card-title">图 1-2：句型 F₁ + F₂ i ( 的语法分析树</span><span class="cp-card-sub">虚线框标出两棵树高为 1 的直接短语（最左者为句柄）</span></figcaption>
<div class="cp-scroll">
<svg viewBox="0 0 640 286" class="cp-svg" role="img" aria-label="句型 F+Fi( 的语法分析树与句柄标注">
  <rect x="130" y="176" width="58" height="74" rx="8" class="cp-hl"/>
  <text x="159" y="268" text-anchor="middle" class="cp-lbl-2">句柄（最左直接短语）</text>

  <rect x="434" y="132" width="58" height="74" rx="8" class="cp-hl-1"/>
  <text x="463" y="224" text-anchor="middle" class="cp-lbl-1">直接短语</text>

  <line x1="336" y1="36" x2="336" y2="56" class="cp-tr-edge"/>
  <line x1="336" y1="74" x2="210" y2="96" class="cp-tr-edge"/>
  <line x1="336" y1="74" x2="336" y2="96" class="cp-tr-edge"/>
  <line x1="336" y1="74" x2="463" y2="96" class="cp-tr-edge"/>
  <line x1="210" y1="114" x2="210" y2="136" class="cp-tr-edge"/>
  <line x1="210" y1="154" x2="159" y2="178" class="cp-tr-edge"/>
  <line x1="210" y1="154" x2="210" y2="178" class="cp-tr-edge"/>
  <line x1="210" y1="154" x2="262" y2="178" class="cp-tr-edge"/>
  <line x1="159" y1="196" x2="159" y2="224" class="cp-tr-edge"/>
  <line x1="463" y1="114" x2="463" y2="136" class="cp-tr-edge"/>
  <line x1="463" y1="154" x2="463" y2="182" class="cp-tr-edge"/>

  <text x="336" y="32" text-anchor="middle" class="cp-tr-nt">S</text>
  <text x="336" y="70" text-anchor="middle" class="cp-tr-nt">V</text>
  <text x="210" y="110" text-anchor="middle" class="cp-tr-nt">V</text>
  <text x="336" y="110" text-anchor="middle" class="cp-tr-tm">i</text>
  <text x="463" y="110" text-anchor="middle" class="cp-tr-nt">T</text>
  <text x="210" y="150" text-anchor="middle" class="cp-tr-nt">T</text>
  <text x="159" y="192" text-anchor="middle" class="cp-tr-nt">T</text>
  <text x="210" y="192" text-anchor="middle" class="cp-tr-tm">+</text>
  <text x="262" y="192" text-anchor="middle" class="cp-tr-nt">F₂</text>
  <text x="159" y="240" text-anchor="middle" class="cp-tr-tm">F₁</text>
  <text x="463" y="150" text-anchor="middle" class="cp-tr-nt">F</text>
  <text x="463" y="198" text-anchor="middle" class="cp-tr-tm">(</text>

  <line x1="262" y1="200" x2="262" y2="222" stroke="var(--muted)" stroke-width="1" stroke-dasharray="3 3"/>
  <text x="262" y="238" text-anchor="middle" class="cp-lbl-mut">单叶子，非短语</text>
</svg>
</div>
</figure>

- **短语**：`F1`、`F1+F2`、`(`、`F1+F2i(`
- **直接短语**（树高为 1 的子树 `T→F1` 和 `F→(`）：`F1`、`(`
- **句柄**（最左直接短语）：**`F1`**
- **🚨 超级陷阱**：`F2` 自己就是一片叶子，上方没有“只生出 `F2`”的规则，所以 **`F2` 连短语都不是**！（同时注意：`F1+F2i(` 的句柄 `F1` 右边有非终结符 `F2`，因此它**不是**规范句型。）

### 真题示范 2（2021 秋 Q2：`ETFi↑*+`）

文法：
$$
E \to ET+ \mid T, \quad T \to TF* \mid F, \quad F \to FP\uparrow \mid P, \quad P \to E \mid i
$$

1. **最右推导**：$E \Rightarrow ET+ \Rightarrow ETF*+ \Rightarrow ETFP\uparrow*+ \Rightarrow ETFi\uparrow*+$
2. **语法树**：

<figure class="cp-card">
<figcaption class="cp-card-head"><span class="cp-card-title">图 1-3：规范句型 ETFi↑*+ 的语法分析树</span><span class="cp-card-sub">句柄为 P → i；活前缀在 i 后画红线只取左半边</span></figcaption>
<div class="cp-scroll">
<svg viewBox="0 0 640 246" class="cp-svg" role="img" aria-label="ETFi↑*+ 语法分析树与句柄标注">
  <rect x="330" y="156" width="52" height="66" rx="8" class="cp-hl"/>
  <text x="356" y="238" text-anchor="middle" class="cp-lbl-2">句柄（唯一直接短语）</text>

  <line x1="240" y1="32" x2="160" y2="62" class="cp-tr-edge"/>
  <line x1="240" y1="32" x2="240" y2="62" class="cp-tr-edge"/>
  <line x1="240" y1="32" x2="320" y2="62" class="cp-tr-edge"/>
  <line x1="240" y1="80" x2="210" y2="108" class="cp-tr-edge"/>
  <line x1="240" y1="80" x2="296" y2="108" class="cp-tr-edge"/>
  <line x1="240" y1="80" x2="380" y2="108" class="cp-tr-edge"/>
  <line x1="296" y1="126" x2="264" y2="154" class="cp-tr-edge"/>
  <line x1="296" y1="126" x2="356" y2="154" class="cp-tr-edge"/>
  <line x1="296" y1="126" x2="438" y2="154" class="cp-tr-edge"/>
  <line x1="356" y1="172" x2="356" y2="198" class="cp-tr-edge"/>

  <!-- Viable prefix cut line -->
  <line x1="398" y1="146" x2="398" y2="218" stroke="var(--c2)" stroke-width="1.6" stroke-dasharray="5 3"/>
  <text x="488" y="206" text-anchor="middle" class="cp-lbl-mut">右侧 ↑*+ 不进活前缀</text>

  <text x="240" y="28" text-anchor="middle" class="cp-tr-nt">E</text>
  <text x="160" y="76" text-anchor="middle" class="cp-tr-nt">E</text>
  <text x="240" y="76" text-anchor="middle" class="cp-tr-nt">T</text>
  <text x="320" y="76" text-anchor="middle" class="cp-tr-tm">+</text>
  <text x="210" y="122" text-anchor="middle" class="cp-tr-nt">T</text>
  <text x="296" y="122" text-anchor="middle" class="cp-tr-nt">F</text>
  <text x="380" y="122" text-anchor="middle" class="cp-tr-tm">*</text>
  <text x="264" y="168" text-anchor="middle" class="cp-tr-nt">F</text>
  <text x="356" y="168" text-anchor="middle" class="cp-tr-nt">P</text>
  <text x="438" y="168" text-anchor="middle" class="cp-tr-tm">↑</text>
  <text x="356" y="213" text-anchor="middle" class="cp-tr-tm">i</text>
</svg>
</div>
</figure>
3. **短语 / 直接短语 / 句柄**：
   - 短语：`i`、`Fi↑`、`TFi↑*`、`ETFi↑*+`
   - 直接短语：`i`
   - 句柄：`i`
4. **活前缀（画红线 `ETFi | ↑*+`，只切左边）**：$\varepsilon,\ E,\ ET,\ ETF,\ ETFi$。
5. **最右推导的逆（规范归约）**：$ETFi\uparrow*+ \to ETFP\uparrow*+ \to ETF*+ \to ET+ \to E$。

### 考场区分：求“单步句型” vs 求“整个句子”的活前缀

- 若题目给的是**含非终结符的规范句型**（如上面 `ETFi↑*+`）：画树找句柄 → 画红线切这一步即可。
- 若题目给的是**纯终结符句子**（如课件例题 $S \to aAcBe, A \to b \mid Ab, B \to d$ 的句子 `abbcde`）：必须**先写出规范归约的每一步**，分别求活前缀后再汇总去重：

| 规范归约步骤 | 当前规范句型（`[ ]` 为句柄） | 画红线 | 本步活前缀 |
| :---: | :--- | :--- | :--- |
| 第 1 步 | `a[b]bcde` | `ab \| bcde` | `ε, a, ab` |
| 第 2 步 | `a[Ab]cde` | `aAb \| cde` | `ε, a, aA, aAb` |
| 第 3 步 | `aAc[d]e` | `aAcd \| e` | `ε, a, aA, aAc, aAcd` |
| 第 4 步 | `[aAcBe]` | `aAcBe \|` | `ε, a, aA, aAc, aAcB, aAcBe` |

汇总去重得全部活前缀：`ε, a, ab, aA, aAb, aAc, aAcd, aAcB, aAcBe`（若含增广 `S'→S`，还可补 `S`）。

## 5 右线性文法与状态转换图互转

### 5.1 什么是右线性文法（例题 3-6）

右线性文法要求每条产生式右部**最多只能有 1 个非终结符，且必须位于最右端**，只允许形如 `A → aB`、`A → a`（或 `A → ε`）。

**例题 3-6**：将等价文法 $S \to AB,\ A \to UT,\ U \to a \mid aU,\ T \to b \mid bT,\ B \to c \mid cB$ 改写为右线性文法并画状态转换图。

1. **先识别语言**：`S → UTB`，其中 `U` 生成至少 1 个 `a`，`T` 生成至少 1 个 `b`，`B` 生成至少 1 个 `c` $\Rightarrow L(G) = \{a^n b^m c^k \mid n, m, k \ge 1\}$。
2. **先画状态转换图**（横箭头是“至少 1 个”的门槛，头顶自环是“续杯任意多个”）：

<figure class="cp-card">
<figcaption class="cp-card-head"><span class="cp-card-title">图 1-4：例题 3-6 状态转换图</span><span class="cp-card-sub">识别语言 { aⁿ bᵐ cᵏ | n, m, k ≥ 1 }</span></figcaption>
<div class="cp-scroll">
<svg viewBox="0 0 640 128" class="cp-svg" role="img" aria-label="例题 3-6 状态转换图">
  <defs>
    <marker id="cp1-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto-start-reverse">
      <path d="M0 1 L10 5 L0 9 z" fill="var(--fg)"/>
    </marker>
    <marker id="cp1-arr1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto-start-reverse">
      <path d="M0 1 L10 5 L0 9 z" fill="var(--c1)"/>
    </marker>
  </defs>
  <line x1="42" y1="80" x2="90" y2="80" class="cp-edge-1" marker-end="url(#cp1-arr1)"/>
  <circle cx="114" cy="80" r="21" class="cp-st-start"/>
  <text x="114" y="85" text-anchor="middle" class="cp-st-t">S</text>

  <line x1="135" y1="80" x2="224" y2="80" class="cp-edge" marker-end="url(#cp1-arr)"/>
  <rect x="171" y="63" width="18" height="16" rx="2" class="cp-lbl-bg"/>
  <text x="180" y="75" text-anchor="middle" class="cp-lbl">a</text>

  <path d="M 237,61 C 223,24 273,24 259,60" class="cp-edge" marker-end="url(#cp1-arr)"/>
  <rect x="239" y="21" width="18" height="16" rx="2" class="cp-lbl-bg"/>
  <text x="248" y="33" text-anchor="middle" class="cp-lbl">a</text>
  <circle cx="248" cy="80" r="21" class="cp-st"/>
  <text x="248" y="85" text-anchor="middle" class="cp-st-t">A</text>

  <line x1="269" y1="80" x2="358" y2="80" class="cp-edge" marker-end="url(#cp1-arr)"/>
  <rect x="305" y="63" width="18" height="16" rx="2" class="cp-lbl-bg"/>
  <text x="314" y="75" text-anchor="middle" class="cp-lbl">b</text>

  <path d="M 371,61 C 357,24 407,24 393,60" class="cp-edge" marker-end="url(#cp1-arr)"/>
  <rect x="373" y="21" width="18" height="16" rx="2" class="cp-lbl-bg"/>
  <text x="382" y="33" text-anchor="middle" class="cp-lbl">b</text>
  <circle cx="382" cy="80" r="21" class="cp-st"/>
  <text x="382" y="85" text-anchor="middle" class="cp-st-t">B</text>

  <line x1="403" y1="80" x2="492" y2="80" class="cp-edge" marker-end="url(#cp1-arr)"/>
  <rect x="439" y="63" width="18" height="16" rx="2" class="cp-lbl-bg"/>
  <text x="448" y="75" text-anchor="middle" class="cp-lbl">c</text>

  <path d="M 505,61 C 491,24 541,24 527,60" class="cp-edge" marker-end="url(#cp1-arr)"/>
  <rect x="507" y="21" width="18" height="16" rx="2" class="cp-lbl-bg"/>
  <text x="516" y="33" text-anchor="middle" class="cp-lbl">c</text>
  <circle cx="516" cy="80" r="21" class="cp-st-acc"/>
  <circle cx="516" cy="80" r="16.5" class="cp-st-acc-in"/>
  <text x="516" y="85" text-anchor="middle" class="cp-st-t">C</text>
</svg>
</div>
</figure>

3. **把图抄成右线性文法（两种等价写法）**：
   - **写法 A（允许 `ε` 产生式，最直观不易漏）**：每条边 `(X) ─x→ (Y)` 写 `X → xY`，终态 `C` 加 `C → ε`：
     $$
     \begin{aligned}
     S &\to aA \\
     A &\to aA \mid bB \\
     B &\to bB \mid cC \\
     C &\to cC \mid \varepsilon
     \end{aligned}
     $$
   - **写法 B（不含 `ε` 产生式）**：凡是指向终态 `C` 的边，除 `xC` 外再补一条直接结束的 `x`：
     $$
     \begin{aligned}
     S &\to aA \\
     A &\to aA \mid bB \\
     B &\to bB \mid cC \mid c \\
     C &\to cC \mid c
     \end{aligned}
     $$

### 5.2 状态转换图两大必考手画母题（30 页复习 PPT P11 / P14）

**母题 A：识别 C++ 整型常量**（十进制无前缀；八进制前缀 `0`；十六进制前缀 `0x`；后缀 `L|l` 表示 `long int`）。
- 设 `d = 0..9`、`d1 = 1..9`、`o = 0..7`、`h = 0..9|a..f|A..F`：
  - 初态 `(0)` 读 `1~9` → 终态 `((1))`（`d` 自环）；
  - 初态 `(0)` 读 `0` → 终态 `((2))`（单独 `0` 合法）：
    - 读 `0~7` → 终态 `((3))`（`o` 自环）；
    - 读 `x` → 非终态 `(4)`（光 `0x` 非法！）→ 读 `h` → 终态 `((5))`（`h` 自环）；
  - 终态 `((1)), ((2)), ((3)), ((5))` 均可读 `L|l` → 终态 `((6))`（不再有出边）。

**母题 B：能被 $k$ 整除的数（余数当状态万能法）**
- **被 3 整除的无符号十进制数**（$10 \equiv 1 \pmod 3$，新余数 = `(旧余数 + 当前位) mod 3`）：
  - 划分数字：$D_0=\{0,3,6,9\},\ D_1=\{1,4,7\},\ D_2=\{2,5,8\}$；
  - 另设初态 `S`（防止空串被接受），`((r0))` 为终态：
    | 状态 | $D_0$（+0） | $D_1$（+1） | $D_2$（+2） |
    | :---: | :---: | :---: | :---: |
    | $\to S$（初态） | `r0` | `r1` | `r2` |
    | `((r0))`（终态） | `r0` | `r1` | `r2` |
    | `(r1)` | `r1` | `r2` | `r0` |
    | `(r2)` | `r2` | `r0` | `r1` |
- **被 3 整除的二进制数**（新余数 = `(2 × 旧余数 + b) mod 3`）：
  - `((0))`：读 `0→0`，读 `1→1`；`(1)`：读 `0→2`，读 `1→0`；`(2)`：读 `0→1`，读 `1→2`。

<figure class="cp-card">
<figcaption class="cp-card-head"><span class="cp-card-title">图 1-5：能被 3 整除的无符号数 DFA（余数当状态万能法）</span><span class="cp-card-sub">另设初态 S 防止空串被错误接受</span></figcaption>
<div class="cp-scroll">
<svg viewBox="0 0 780 306" class="cp-svg" role="img" aria-label="能被 3 整除的二进制与十进制 DFA 标准图">
  <defs>
    <marker id="cp2-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto-start-reverse">
      <path d="M0 1 L10 5 L0 9 z" fill="var(--fg)"/>
    </marker>
    <marker id="cp2-arr1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto-start-reverse">
      <path d="M0 1 L10 5 L0 9 z" fill="var(--c1)"/>
    </marker>
    <marker id="cp2-arr2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto-start-reverse">
      <path d="M0 1 L10 5 L0 9 z" fill="var(--c2)"/>
    </marker>
  </defs>

  <text x="190" y="22" text-anchor="middle" class="cp-lbl-1">（1）二进制数（新余数 = (2×旧余数+b) mod 3）</text>
  <line x1="20" y1="168" x2="45" y2="168" class="cp-edge-1" marker-end="url(#cp2-arr1)"/>
  <line x1="88" y1="168" x2="127" y2="168" class="cp-edge" marker-end="url(#cp2-arr)"/>
  <rect x="98" y="151" width="16" height="16" rx="2" class="cp-lbl-bg"/>
  <text x="106" y="163" text-anchor="middle" class="cp-lbl">0</text>
  <path d="M 78,149 Q 162,74 246,149" class="cp-edge-2" marker-end="url(#cp2-arr2)"/>
  <rect x="154" y="96" width="16" height="16" rx="2" class="cp-lbl-bg"/>
  <text x="162" y="108" text-anchor="middle" class="cp-lbl-2">1</text>
  <path d="M 140,187 C 122,230 176,230 158,189" class="cp-edge" marker-end="url(#cp2-arr)"/>
  <rect x="141" y="218" width="16" height="16" rx="2" class="cp-lbl-bg"/>
  <text x="149" y="230" text-anchor="middle" class="cp-lbl">0</text>
  <path d="M 168,157 Q 204,132 240,157" class="cp-edge" marker-end="url(#cp2-arr)"/>
  <rect x="196" y="131" width="16" height="16" rx="2" class="cp-lbl-bg"/>
  <text x="204" y="143" text-anchor="middle" class="cp-lbl">1</text>
  <path d="M 240,179 Q 204,204 168,179" class="cp-edge" marker-end="url(#cp2-arr)"/>
  <rect x="196" y="189" width="16" height="16" rx="2" class="cp-lbl-bg"/>
  <text x="204" y="201" text-anchor="middle" class="cp-lbl">1</text>
  <path d="M 276,157 Q 310,132 344,157" class="cp-edge" marker-end="url(#cp2-arr)"/>
  <rect x="302" y="131" width="16" height="16" rx="2" class="cp-lbl-bg"/>
  <text x="310" y="143" text-anchor="middle" class="cp-lbl">0</text>
  <path d="M 344,179 Q 310,204 276,179" class="cp-edge" marker-end="url(#cp2-arr)"/>
  <rect x="302" y="189" width="16" height="16" rx="2" class="cp-lbl-bg"/>
  <text x="310" y="201" text-anchor="middle" class="cp-lbl">0</text>
  <path d="M 378,156 C 402,130 402,206 378,180" class="cp-edge" marker-end="url(#cp2-arr)"/>
  <text x="387" y="172" class="cp-lbl">1</text>

  <circle cx="68" cy="168" r="20" class="cp-st-start"/>
  <text x="68" y="173" text-anchor="middle" class="cp-st-t">S</text>
  <circle cx="150" cy="168" r="20" class="cp-st-acc"/>
  <circle cx="150" cy="168" r="15.5" class="cp-st-acc-in"/>
  <text x="150" y="173" text-anchor="middle" class="cp-st-t">0</text>
  <circle cx="258" cy="168" r="20" class="cp-st"/>
  <text x="258" y="173" text-anchor="middle" class="cp-st-t">1</text>
  <circle cx="362" cy="168" r="20" class="cp-st"/>
  <text x="362" y="173" text-anchor="middle" class="cp-st-t">2</text>

  <line x1="406" y1="14" x2="406" y2="292" stroke="var(--border)" stroke-width="1" stroke-dasharray="4 4"/>

  <text x="598" y="22" text-anchor="middle" class="cp-lbl-2">（2）十进制数（新余数 = (旧余数+当前位) mod 3）</text>
  <line x1="420" y1="158" x2="442" y2="158" class="cp-edge-1" marker-end="url(#cp2-arr1)"/>
  <line x1="482" y1="148" x2="585" y2="95" class="cp-edge" marker-end="url(#cp2-arr)"/>
  <rect x="520" y="106" width="24" height="16" rx="2" class="cp-lbl-bg"/>
  <text x="532" y="118" text-anchor="middle" class="cp-lbl">D₀</text>
  <line x1="477" y1="173" x2="518" y2="218" class="cp-edge" marker-end="url(#cp2-arr)"/>
  <rect x="478" y="191" width="24" height="16" rx="2" class="cp-lbl-bg"/>
  <text x="490" y="203" text-anchor="middle" class="cp-lbl">D₂</text>
  <path d="M 484,162 Q 594,174 686,220" class="cp-edge" marker-end="url(#cp2-arr)"/>
  <rect x="574" y="168" width="24" height="16" rx="2" class="cp-lbl-bg"/>
  <text x="586" y="180" text-anchor="middle" class="cp-lbl">D₁</text>
  <path d="M 596,67 C 584,34 628,34 616,66" class="cp-edge" marker-end="url(#cp2-arr)"/>
  <rect x="594" y="31" width="24" height="16" rx="2" class="cp-lbl-bg"/>
  <text x="606" y="43" text-anchor="middle" class="cp-lbl">D₀</text>
  <path d="M 726,220 C 758,208 758,256 726,244" class="cp-edge" marker-end="url(#cp2-arr)"/>
  <text x="749" y="236" class="cp-lbl">D₀</text>
  <path d="M 512,240 C 482,256 490,282 522,255" class="cp-edge" marker-end="url(#cp2-arr)"/>
  <text x="480" y="274" class="cp-lbl">D₀</text>
  <path d="M 624,96 Q 684,136 704,209" class="cp-edge-1" marker-end="url(#cp2-arr1)"/>
  <rect x="668" y="138" width="24" height="16" rx="2" class="cp-lbl-bg"/>
  <text x="680" y="150" text-anchor="middle" class="cp-lbl-1">D₁</text>
  <path d="M 688,242 Q 618,272 552,242" class="cp-edge-1" marker-end="url(#cp2-arr1)"/>
  <rect x="608" y="253" width="24" height="16" rx="2" class="cp-lbl-bg"/>
  <text x="620" y="265" text-anchor="middle" class="cp-lbl-1">D₁</text>
  <path d="M 538,213 Q 548,144 590,104" class="cp-edge-1" marker-end="url(#cp2-arr1)"/>
  <rect x="540" y="142" width="24" height="16" rx="2" class="cp-lbl-bg"/>
  <text x="552" y="154" text-anchor="middle" class="cp-lbl-1">D₁</text>
  <path d="M 602,107 Q 584,174 548,216" class="cp-edge-2" marker-end="url(#cp2-arr2)"/>
  <rect x="572" y="190" width="24" height="16" rx="2" class="cp-lbl-bg"/>
  <text x="584" y="202" text-anchor="middle" class="cp-lbl-2">D₂</text>
  <path d="M 554,230 Q 618,212 686,230" class="cp-edge-2" marker-end="url(#cp2-arr2)"/>
  <rect x="608" y="213" width="24" height="16" rx="2" class="cp-lbl-bg"/>
  <text x="620" y="225" text-anchor="middle" class="cp-lbl-2">D₂</text>
  <path d="M 692,213 Q 652,162 616,106" class="cp-edge-2" marker-end="url(#cp2-arr2)"/>
  <rect x="632" y="154" width="24" height="16" rx="2" class="cp-lbl-bg"/>
  <text x="644" y="166" text-anchor="middle" class="cp-lbl-2">D₂</text>

  <circle cx="464" cy="158" r="20" class="cp-st-start"/>
  <text x="464" y="163" text-anchor="middle" class="cp-st-t">S</text>
  <circle cx="606" cy="86" r="20" class="cp-st-acc"/>
  <circle cx="606" cy="86" r="15.5" class="cp-st-acc-in"/>
  <text x="606" y="91" text-anchor="middle" class="cp-st-t">r0</text>
  <circle cx="708" cy="232" r="20" class="cp-st"/>
  <text x="708" y="237" text-anchor="middle" class="cp-st-t">r1</text>
  <circle cx="534" cy="232" r="20" class="cp-st"/>
  <text x="534" y="237" text-anchor="middle" class="cp-st-t">r2</text>

  <text x="598" y="292" text-anchor="middle" class="cp-lbl-mut">D₀={0,3,6,9}　D₁={1,4,7}　D₂={2,5,8}</text>
</svg>
</div>
</figure>

### 5.3 DFA 与 NFA 的一眼判别

| 对比项 | DFA（确定的） | NFA（非确定的） |
| :--- | :--- | :--- |
| 初态个数 | 唯一（1 个） | 可 1 个或多个 |
| 是否含 `ε` 边 | **不允许** | **允许**（免费瞬移） |
| 同状态同字符出边 | **最多 1 条** | 可有多条（分身探路） |

## 6 正规式 → NFA → DFA → 最小 DFA

### 6.1 课本标准“逐步分裂法”3 条规则

先画广义转换图 `start ──▶ (S) ──[整个正规式]──▶ ((Z))`，反复套下面 3 条规则拆到所有弧上只剩**单个字符或 $\varepsilon$**：

1. **连接 `r1 r2`**：在两点间插入一个新状态，拆成两段串联 `─r1→ (b) ─r2→`。
2. **或 `r1 | r2`**：拆成上下两条并联弧，分别标 `r1` 和 `r2`。
3. **闭包 `r1 r2* r3`**（特殊地，`r*` 相当于 `ε r* ε`）：插入新状态 `(b)`，变成 `─r1→ (b) ─r3→`，并在 `(b)` 上画自环 `r2`。

*(小技巧：画图时先别急着编状态号，**全部拆完后再从左到右统一标 `1, 2, 3, ...`**，就不会出现编号重排看不懂的情况！)*

### 6.2 拆解示范 1：经典题 `(a|b)*(aa|bb)(a|b)*`

按连接规则切成 **3 节车厢**，再各自拆开并从左到右统一编号 `1..6`：

| 车厢 | 拆前 | 拆后结果 |
| :---: | :--- | :--- |
| 第 1 节 | `X ─(a\|b)*→ 旧1` | `X ─ε→ (1)`（`1` 上有自环 `a` 和自环 `b`）`─ε→ (2)` |
| 第 2 节 | `旧1 ─(aa\|bb)→ 旧2` | 上路 `(2) ─a→ (3) ─a→ (5)`；下路 `(2) ─b→ (4) ─b→ (5)` |
| 第 3 节 | `旧2 ─(a\|b)*→ Y` | `(5) ─ε→ (6)`（`6` 上有自环 `a` 和自环 `b`）`─ε→ ((Y))` |

*(语义：只要包含连续 `aa` 或 `bb` 的任意 `{a,b}` 串，如 `baab` 沿 `X ─ε→ 1 ─b→ 1 ─ε→ 2 ─a→ 3 ─a→ 5 ─ε→ 6 ─b→ 6 ─ε→ Y` 被接受。)*

### 6.3 完整示范 2：随堂复习题 P2 `(0*|1*)*`（标准逐步分裂法）

1. **逐步分裂得规范 5 节点 NFA**：
   - `start → (S) ─(0*|1*)*→ ((Z))`
   - 拆外层 `*`：`(S) ─ε→ (1) ─ε→ ((Z))`，`(1)` 上自环 `0*|1*`
   - 拆 `|`：`(1)` 上方自环 `0*`，下方自环 `1*`
   - 拆两个 `*`：
     - `(1)` 与 `(2)` 之间双向 `ε` 弧，`(2)` 上自环 `0`；
     - `(1)` 与 `(3)` 之间双向 `ε` 弧，`(3)` 上自环 `1`。
2. **子集构造法（$I_a = \varepsilon\text{-closure}(\text{move}(I, a))$）**：
   - 初态 $A = \varepsilon\text{-closure}(\{S\}) = \{S, 1, 2, 3, Z\}$（含 `Z`，终态）
   - 算 $A$ 读 `0`：$\text{move}(A, 0) = \{2\}$，再取闭包得 $\{1, 2, 3, Z\}$（记为新状态 $B$，终态）
   - 算 $A$ 读 `1`：$\text{move}(A, 1) = \{3\}$，再取闭包得 $\{1, 2, 3, Z\}$（即 $B$）
   - 算 $B$ 读 `0`/`1`：均回到 $\{1, 2, 3, Z\}$（即 $B$）

   | DFA 状态 | NFA 子集 $I$ | 读 `0` 后 $I_0$ | 读 `1` 后 $I_1$ | 是否终态 |
   | :---: | --- | :---: | :---: | :---: |
   | $\to A$ | $\{S, 1, 2, 3, Z\}$ | $B$ | $B$ | **是** |
   | $B$ | $\{1, 2, 3, Z\}$ | $B$ | $B$ | **是** |

3. **划分法最小化**：初始划分 $\Pi_0 = \{\{A, B\}\}$；`A` 和 `B` 读 `0, 1` 均落入同组，合并为 **1 个状态**（既是初态也是双圈终态，自环 `0, 1`）。

<figure class="cp-card">
<figcaption class="cp-card-head"><span class="cp-card-title">图 1-6：(0* | 1*)* 逐步分裂法 NFA 与最简 DFA</span><span class="cp-card-sub">随堂复习题 P2 标准答案图</span></figcaption>
<div class="cp-scroll">
<svg viewBox="0 0 720 218" class="cp-svg" role="img" aria-label="(0*|1*)* 的标准 NFA 与最简 DFA">
  <defs>
    <marker id="cp3-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto-start-reverse">
      <path d="M0 1 L10 5 L0 9 z" fill="var(--fg)"/>
    </marker>
    <marker id="cp3-arr1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto-start-reverse">
      <path d="M0 1 L10 5 L0 9 z" fill="var(--c1)"/>
    </marker>
  </defs>

  <text x="20" y="22" class="cp-lbl-1">（1）逐步分裂法规范 NFA（5 状态）</text>
  <line x1="22" y1="114" x2="54" y2="114" class="cp-edge-1" marker-end="url(#cp3-arr1)"/>
  <line x1="98" y1="114" x2="180" y2="114" class="cp-edge" marker-end="url(#cp3-arr)"/>
  <rect x="130" y="97" width="16" height="16" rx="2" class="cp-lbl-bg"/>
  <text x="138" y="109" text-anchor="middle" class="cp-lbl-mut">ε</text>

  <!-- 1 <-> 2 (upper branch, 0) -->
  <path d="M 218,98 Q 254,58 292,58" class="cp-edge" marker-end="url(#cp3-arr)"/>
  <rect x="234" y="59" width="16" height="16" rx="2" class="cp-lbl-bg"/>
  <text x="242" y="71" text-anchor="middle" class="cp-lbl-mut">ε</text>
  <path d="M 294,76 Q 260,104 224,110" class="cp-edge" marker-end="url(#cp3-arr)"/>
  <rect x="257" y="88" width="16" height="16" rx="2" class="cp-lbl-bg"/>
  <text x="265" y="100" text-anchor="middle" class="cp-lbl-mut">ε</text>
  <path d="M 326,48 C 358,34 358,76 326,64" class="cp-edge" marker-end="url(#cp3-arr)"/>
  <text x="352" y="61" class="cp-lbl">0</text>

  <!-- 1 <-> 3 (lower branch, 1) -->
  <path d="M 218,130 Q 254,170 292,170" class="cp-edge" marker-end="url(#cp3-arr)"/>
  <rect x="234" y="152" width="16" height="16" rx="2" class="cp-lbl-bg"/>
  <text x="242" y="164" text-anchor="middle" class="cp-lbl-mut">ε</text>
  <path d="M 294,152 Q 260,124 224,118" class="cp-edge" marker-end="url(#cp3-arr)"/>
  <rect x="257" y="122" width="16" height="16" rx="2" class="cp-lbl-bg"/>
  <text x="265" y="134" text-anchor="middle" class="cp-lbl-mut">ε</text>
  <path d="M 326,162 C 358,150 358,192 326,178" class="cp-edge" marker-end="url(#cp3-arr)"/>
  <text x="352" y="175" class="cp-lbl">1</text>

  <!-- 1 -> Z -->
  <line x1="224" y1="114" x2="394" y2="114" class="cp-edge" marker-end="url(#cp3-arr)"/>
  <rect x="330" y="97" width="16" height="16" rx="2" class="cp-lbl-bg"/>
  <text x="338" y="109" text-anchor="middle" class="cp-lbl-mut">ε</text>

  <circle cx="76" cy="114" r="20" class="cp-st-start"/>
  <text x="76" y="119" text-anchor="middle" class="cp-st-t">S</text>
  <circle cx="202" cy="114" r="20" class="cp-st"/>
  <text x="202" y="119" text-anchor="middle" class="cp-st-t">1</text>
  <circle cx="312" cy="58" r="18" class="cp-st"/>
  <text x="312" y="63" text-anchor="middle" class="cp-st-t">2</text>
  <circle cx="312" cy="170" r="18" class="cp-st"/>
  <text x="312" y="175" text-anchor="middle" class="cp-st-t">3</text>
  <circle cx="416" cy="114" r="20" class="cp-st-acc"/>
  <circle cx="416" cy="114" r="15.5" class="cp-st-acc-in"/>
  <text x="416" y="119" text-anchor="middle" class="cp-st-t">Z</text>

  <line x1="484" y1="16" x2="484" y2="202" stroke="var(--border)" stroke-width="1" stroke-dasharray="4 4"/>

  <text x="602" y="22" text-anchor="middle" class="cp-lbl-2">（2）最简 DFA（1 状态）</text>
  <line x1="518" y1="126" x2="574" y2="126" class="cp-edge-1" marker-end="url(#cp3-arr1)"/>
  <path d="M 590,106 C 574,64 630,64 614,105" class="cp-edge" marker-end="url(#cp3-arr)"/>
  <rect x="584" y="64" width="36" height="16" rx="2" class="cp-lbl-bg"/>
  <text x="602" y="76" text-anchor="middle" class="cp-lbl">0, 1</text>
  <circle cx="602" cy="126" r="22" class="cp-st-acc"/>
  <circle cx="602" cy="126" r="17" class="cp-st-acc-in"/>
  <text x="602" y="131" text-anchor="middle" class="cp-st-t">A</text>
  <text x="602" y="176" text-anchor="middle" class="cp-lbl-mut">初态兼终态，接受 (0|1)*</text>
</svg>
</div>
</figure>

### 6.4 技巧：先代数化简再转（2024 秋 Q1.1）

题目：将正规式 $((\varepsilon \mid a)b^*)^*$ 化为最简 DFA。

$$
(\varepsilon \mid a)b^* = b^* \mid ab^* \implies ((\varepsilon \mid a)b^*)^* = (b^* \mid ab^*)^* = (a \mid b)^*
$$

因此最简 DFA 只有 **1 个状态 $q_0$**（初态兼终态，读 `a, b` 均自环）。**注意**：若题面明确要求“**给出步骤 / 从 NFA 到 DFA 到简化 DFA**”（如 2025 秋 Q1.1 与随堂题 P2），必须老老实实写出 NFA、子集构造表和划分法步骤，不能直接跳画终图！

### 6.5 完整真题示范 3：2025 秋 Q1.1（$0(1 \mid 0)^*011$）

**先看语义**：以 `0` 开头、以 `011` 结尾，且**开头 `0` 与结尾 `011` 不重叠**（最短合法串为 `0011`，**`011` 非法**）。

1. **等价 NFA 与最简 DFA 标准图**（NFA 初态 `0`、终态 `4`）：

<figure class="cp-card">
<figcaption class="cp-card-head"><span class="cp-card-title">图 1-7：0(1 | 0)*011 的 NFA 与最简 DFA</span><span class="cp-card-sub">2025 秋 Q1.1 标准答案图（5 状态已最简）</span></figcaption>
<div class="cp-scroll">
<svg viewBox="0 0 780 324" class="cp-svg" role="img" aria-label="0(1|0)*011 的 NFA 与最简 DFA 标准图">
  <defs>
    <marker id="cp4-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto-start-reverse">
      <path d="M0 1 L10 5 L0 9 z" fill="var(--fg)"/>
    </marker>
    <marker id="cp4-arr1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto-start-reverse">
      <path d="M0 1 L10 5 L0 9 z" fill="var(--c1)"/>
    </marker>
    <marker id="cp4-arr2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto-start-reverse">
      <path d="M0 1 L10 5 L0 9 z" fill="var(--c2)"/>
    </marker>
  </defs>

  <text x="16" y="20" class="cp-lbl-1">（1）等价 NFA：0(1 | 0)*011</text>
  <line x1="36" y1="74" x2="82" y2="74" class="cp-edge-1" marker-end="url(#cp4-arr1)"/>
  <circle cx="105" cy="74" r="20" class="cp-st-start"/>
  <text x="105" y="79" text-anchor="middle" class="cp-st-t">0</text>
  <line x1="125" y1="74" x2="218" y2="74" class="cp-edge" marker-end="url(#cp4-arr)"/>
  <rect x="162" y="57" width="18" height="16" rx="2" class="cp-lbl-bg"/>
  <text x="171" y="69" text-anchor="middle" class="cp-lbl">0</text>
  <path d="M 228,56 C 216,20 264,20 252,55" class="cp-edge" marker-end="url(#cp4-arr)"/>
  <rect x="223" y="19" width="34" height="16" rx="2" class="cp-lbl-bg"/>
  <text x="240" y="31" text-anchor="middle" class="cp-lbl">0, 1</text>
  <circle cx="240" cy="74" r="20" class="cp-st"/>
  <text x="240" y="79" text-anchor="middle" class="cp-st-t">1</text>
  <line x1="260" y1="74" x2="353" y2="74" class="cp-edge" marker-end="url(#cp4-arr)"/>
  <rect x="298" y="57" width="18" height="16" rx="2" class="cp-lbl-bg"/>
  <text x="307" y="69" text-anchor="middle" class="cp-lbl">0</text>
  <circle cx="375" cy="74" r="20" class="cp-st"/>
  <text x="375" y="79" text-anchor="middle" class="cp-st-t">2</text>
  <line x1="395" y1="74" x2="488" y2="74" class="cp-edge" marker-end="url(#cp4-arr)"/>
  <rect x="433" y="57" width="18" height="16" rx="2" class="cp-lbl-bg"/>
  <text x="442" y="69" text-anchor="middle" class="cp-lbl">1</text>
  <circle cx="510" cy="74" r="20" class="cp-st"/>
  <text x="510" y="79" text-anchor="middle" class="cp-st-t">3</text>
  <line x1="530" y1="74" x2="623" y2="74" class="cp-edge" marker-end="url(#cp4-arr)"/>
  <rect x="568" y="57" width="18" height="16" rx="2" class="cp-lbl-bg"/>
  <text x="577" y="69" text-anchor="middle" class="cp-lbl">1</text>
  <circle cx="645" cy="74" r="20" class="cp-st-acc"/>
  <circle cx="645" cy="74" r="15.5" class="cp-st-acc-in"/>
  <text x="645" y="79" text-anchor="middle" class="cp-st-t">4</text>

  <line x1="16" y1="112" x2="764" y2="112" stroke="var(--border)" stroke-width="1" stroke-dasharray="4 4"/>

  <text x="16" y="134" class="cp-lbl-1">（2）最简 DFA（A={0}, B={1}, C={1,2}, D={1,3}, E={1,4}）</text>
  <path d="M 645,214 C 645,134 252,134 252,216" class="cp-edge-2" marker-end="url(#cp4-arr2)"/>
  <rect x="441" y="144" width="18" height="16" rx="2" class="cp-lbl-bg"/>
  <text x="450" y="156" text-anchor="middle" class="cp-lbl-2">1</text>
  <path d="M 226,218 C 210,185 246,182 238,214" class="cp-edge" marker-end="url(#cp4-arr)"/>
  <rect x="219" y="176" width="18" height="16" rx="2" class="cp-lbl-bg"/>
  <text x="228" y="188" text-anchor="middle" class="cp-lbl">1</text>
  <path d="M 364,217 C 352,184 398,184 386,216" class="cp-edge" marker-end="url(#cp4-arr)"/>
  <rect x="366" y="176" width="18" height="16" rx="2" class="cp-lbl-bg"/>
  <text x="375" y="188" text-anchor="middle" class="cp-lbl">0</text>
  <path d="M 500,253 Q 442,286 386,253" class="cp-edge-1" marker-end="url(#cp4-arr1)"/>
  <rect x="433" y="261" width="18" height="16" rx="2" class="cp-lbl-bg"/>
  <text x="442" y="273" text-anchor="middle" class="cp-lbl-1">0</text>
  <path d="M 636,254 Q 510,328 380,256" class="cp-edge-1" marker-end="url(#cp4-arr1)"/>
  <rect x="501" y="286" width="18" height="16" rx="2" class="cp-lbl-bg"/>
  <text x="510" y="298" text-anchor="middle" class="cp-lbl-1">0</text>

  <line x1="36" y1="236" x2="82" y2="236" class="cp-edge-1" marker-end="url(#cp4-arr1)"/>
  <circle cx="105" cy="236" r="20" class="cp-st-start"/>
  <text x="105" y="241" text-anchor="middle" class="cp-st-t">A</text>
  <line x1="125" y1="236" x2="218" y2="236" class="cp-edge" marker-end="url(#cp4-arr)"/>
  <rect x="162" y="219" width="18" height="16" rx="2" class="cp-lbl-bg"/>
  <text x="171" y="231" text-anchor="middle" class="cp-lbl">0</text>
  <circle cx="240" cy="236" r="20" class="cp-st"/>
  <text x="240" y="241" text-anchor="middle" class="cp-st-t">B</text>
  <line x1="260" y1="236" x2="353" y2="236" class="cp-edge" marker-end="url(#cp4-arr)"/>
  <rect x="298" y="219" width="18" height="16" rx="2" class="cp-lbl-bg"/>
  <text x="307" y="231" text-anchor="middle" class="cp-lbl">0</text>
  <circle cx="375" cy="236" r="20" class="cp-st"/>
  <text x="375" y="241" text-anchor="middle" class="cp-st-t">C</text>
  <line x1="395" y1="236" x2="488" y2="236" class="cp-edge" marker-end="url(#cp4-arr)"/>
  <rect x="433" y="219" width="18" height="16" rx="2" class="cp-lbl-bg"/>
  <text x="442" y="231" text-anchor="middle" class="cp-lbl">1</text>
  <circle cx="510" cy="236" r="20" class="cp-st"/>
  <text x="510" y="241" text-anchor="middle" class="cp-st-t">D</text>
  <line x1="530" y1="236" x2="623" y2="236" class="cp-edge" marker-end="url(#cp4-arr)"/>
  <rect x="568" y="219" width="18" height="16" rx="2" class="cp-lbl-bg"/>
  <text x="577" y="231" text-anchor="middle" class="cp-lbl">1</text>
  <circle cx="645" cy="236" r="20" class="cp-st-acc"/>
  <circle cx="645" cy="236" r="15.5" class="cp-st-acc-in"/>
  <text x="645" y="241" text-anchor="middle" class="cp-st-t">E</text>
</svg>
</div>
</figure>
2. **子集构造表**：

   | DFA 状态 | 对应的 NFA 子集 $I$ | 输入 `0` 后 $I_0$ | 输入 `1` 后 $I_1$ | 是否终态（含 4） |
   | :---: | --- | --- | --- | :---: |
   | $\to A$ | $\{0\}$ | $\{1\}$（$B$） | $\varnothing$ | 否 |
   | $B$ | $\{1\}$ | $\{1, 2\}$（$C$） | $\{1\}$（$B$） | 否 |
   | $C$ | $\{1, 2\}$ | $\{1, 2\}$（$C$） | $\{1, 3\}$（$D$） | 否 |
   | $D$ | $\{1, 3\}$ | $\{1, 2\}$（$C$） | $\{1, 4\}$（$E$） | 否 |
   | $E$ | $\{1, 4\}$ | $\{1, 2\}$（$C$） | $\{1\}$（$B$） | **是** |

3. **划分法最小化**：
   - $\Pi_0 = \{\{A, B, C, D\}, \{E\}\}$
   - 看 $\{A, B, C, D\}$ 读 `1`：`A→∅`、`B→B`、`C→D`、`D→E(终态)` $\Rightarrow \Pi_1 = \{\{A\}, \{B, C\}, \{D\}, \{E\}\}$
   - 看 $\{B, C\}$ 读 `1`：`B→B ∈ {B,C}`、`C→D ∈ {D}` $\Rightarrow \Pi_2 = \{\{A\}, \{B\}, \{C\}, \{D\}, \{E\}\}$
   - 全为单元素组，5 状态 DFA **已是最简**。
4. **三串自检**：`0011`（$A\to B\to C\to D\to E$ 接受 ✓）、`010011011`（停在 $E$ 接受 ✓）、`011`（停在 $B$ 拒绝 ✓）、`10011`（$A$ 读 `1` 无路拒绝 ✓）。

### 6.6 补充示范：划分法中“状态合并与回头复查”（2021 复习卷 Q2）

设 6 状态 DFA（初态 $A$，终态 $\{B, C, F\}$）：

| 状态 | 0 | 1 | 终态 |
| :---: | :---: | :---: | :---: |
| $\to A$ | $B$ | $A$ | 否 |
| $D$ | $E$ | — | 否 |
| $E$ | $F$ | $A$ | 否 |
| $B$ | $C$ | $D$ | **是** |
| $C$ | $C$ | $E$ | **是** |
| $F$ | $F$ | $E$ | **是** |

1. 初始划分：$\Pi_0 = \{\{A, D, E\}, \{B, C, F\}\}$。
2. 细分非终态组读 `0`：$A\to B, E\to F$（终态），$D\to E$（非终态）$\Rightarrow$ 拆出 $\{D\}$，剩 $\{A, E\}$。
3. 细分终态组读 `1`：$B\to D \in \{D\}$，而 $C, F \to E \in \{A, E\}$ $\Rightarrow$ 拆出 $\{B\}$，得 $\{B\}, \{C, F\}$。
4. **回头复查 $\{A, E\}$** 读 `0`：$A\to B \in \{B\}$，而 $E\to F \in \{C, F\}$（落组不同！）$\Rightarrow$ 拆成 $\{A\}, \{E\}$。
5. 复查 $\{C, F\}$：读 `0` 均回 $\{C, F\}$，读 `1` 均去 $\{E\}$，不再拆分。合并 $C, F$ 为单一终态 $F$，得 **5 状态最简 DFA**。

## 7 考场防错红线清单

1. **画 DFA 四要素**：初态画**入箭头**、终态画**双圈**、每条弧标输入符号，并**同时附上状态转移表**。
2. **推导不跳步不加括号**：每个 `⇒` 只换 1 个非终结符；产生式箭头用 `→`，推导用 `⇒`。
3. **同名符号必标下标**：求短语/直接短语/句柄时标清 `F1, F2` 或 `B1, B2`，别误把叶子当短语。
4. **活前缀区分单步与全句**：绝不能越过句柄末端；纯终结符句子须走完整规范归约过程逐行汇总。
5. **子集构造漏闭包**：初态是 $\varepsilon\text{-closure}(\{q_0\})$；每次算完 `move(I, a)` 必须**再取一次** $\varepsilon\text{-closure}$。
6. **划分法必回头复查**：后一组拆分后，前一组原本同组的状态可能因此落入不同新组，必须复查到一整轮零拆分为止。
7. **二义性必写反例树**：只口述“没规定优先级”不得分，必须给出具体句子和两棵结构不同的语法树。
