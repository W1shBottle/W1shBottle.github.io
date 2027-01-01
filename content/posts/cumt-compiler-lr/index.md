---
title: "cumt编译技术期末考速通笔记（3）｜自底向上语法分析 LR(0) 与 SLR(1)"
description: "编译技术模块（3）LR(0) 与 SLR(1) 篇：系统梳理拓广文法、LR(0) 项目集规范族与活前缀 DFA、移进-归约与归约-归约冲突判别、LR(0) 与 SLR(1) 分析表填法对比及五列分析过程，配 3 张标准矢量 DFA 图与随堂题 P3、2025 真题 Q3、复习 PPT P18 完整精讲。"
date: 2026-12-30T23:05:00+08:00
lastmod: 2027-01-01T16:48:00+08:00
draft: false
tags: ["CUMT", "编译技术", "期末复习", "LR(0)", "SLR(1)", "语法分析"]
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
.cp-svg { width: 100%; min-width: 660px; height: auto; display: block; }
.cp-svg text { font-family: "PingFang SC", "Microsoft YaHei", "Noto Sans SC", system-ui, -apple-system, sans-serif; }
.cp-svg .mono { font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace; }
.lr-box { fill: var(--surface); stroke: var(--fg); stroke-width: 1.5; rx: 6; }
.lr-box-c { fill: var(--surface); stroke: var(--c2); stroke-width: 1.8; stroke-dasharray: 5 3; rx: 6; }
.lr-box-a { fill: var(--surface); stroke: var(--primary); stroke-width: 1.85; rx: 6; }
.lr-box-r { fill: var(--surface); stroke: var(--c1); stroke-width: 1.65; rx: 6; }
.lr-head { stroke: var(--border); stroke-width: 1; }
.lr-st { font-size: 12.5px; font-weight: 700; fill: var(--fg); }
.lr-bg-c { font-size: 11.5px; font-weight: 700; fill: var(--c2); }
.lr-bg-a { font-size: 11.5px; font-weight: 700; fill: var(--primary); }
.lr-bg-r { font-size: 11.5px; font-weight: 700; fill: var(--c1); }
.lr-item { font-size: 12px; font-weight: 500; fill: var(--fg); }
.lr-item-hl { font-size: 12px; font-weight: 700; fill: var(--c2); }
.lr-edge { fill: none; stroke: var(--fg); stroke-width: 1.5; stroke-linecap: round; stroke-linejoin: round; }
.lr-edge-nt { fill: none; stroke: var(--c1); stroke-width: 1.6; stroke-linecap: round; stroke-linejoin: round; }
.lr-lbl-bg { fill: var(--bg); fill-opacity: 0.96; }
.lr-lbl { font-size: 12px; font-weight: 700; fill: var(--fg); }
.lr-lbl-nt { font-size: 12px; font-weight: 700; fill: var(--c1); }
.lr-legend { font-size: 12px; fill: var(--muted); font-weight: 500; }
@media (max-width: 640px) {
.cp-card { padding: 0.65rem 0.65rem 0.6rem; }
}
</style>

本模块对应期末试卷的**自底向上 LR 语法分析大题（15～20 分）**，先完整覆盖 **LR(0) 与 SLR(1)** 全流程（LR(1) 与 LALR(1) 后续补充）。考场解题是一条完全固定的 **6 步流水线**：

> **拓广编号 → 求闭包画活前缀 DFA → 扫冲突算 FOLLOW → 判别文法类别 → 填 ACTION / GOTO 分析表 → 走五列分析过程**

## 1 核心概念速记：拓广文法、项目、闭包与 GO 转移

### 1.1 拓广文法（增广文法）

在原文法最前面硬加一条“唯一总入口”规则 **`(0) S' → 原开始符号`**，并把其余带 `|` 的产生式拆开编号 `(1), (2), (3), ...`（填分析表写归约 `r1, r2, r3` 时直接对应这些编号）。

- **为什么要加 `S'`？** 当原开始符号也出现在产生式右部（如 $A \to aAd$）时，程序归约出 $A$ 无法判断是“已通关接受”还是“仍需继续向上归约”。加上永远不出现在右部的 `S'` 后，只有走到 **`S' → 原开始符号·`** 且输入到达 `#` 才输出 `acc`。

### 1.2 四类 LR(0) 项目与圆点 `·` 含义

圆点 `·` 就是**扫描进度条**：左边是已匹配部分，右边是待匹配部分。

| 项目类型 | 形式示例 | 含义 | 是否参与冲突 |
| :--- | :--- | :--- | :---: |
| **移进项目** | $A \to \cdot aAd$ | 点后是**终结符**，准备继续读入 | **是** |
| **待约项目** | $A \to a\cdot Ad$ | 点后是**非终结符**，等待归约出该符号 | **否** |
| **归约项目** | $A \to aAd\cdot$、**$A \to \cdot$** | 点已到最右端，准备按该规则归约 | **是** |
| **接受项目** | $S' \to A\cdot$ | 唯一总终点，遇 `#` 接受（`acc`） | — |

> **关键防坑**：空产生式 $A \to \varepsilon$ 的 LR(0) 项目**写作 $A \to \cdot$**（不要写 $A \to \cdot \varepsilon$），它从一开始就是**归约项目**。

### 1.3 `CLOSURE(I)` 与 `GO(I, X)` 机械步骤

- **`CLOSURE(I)`（求闭包）**：只要项目集 $I$ 里出现 `点后紧跟非终结符 X`（如 $B \to \alpha \cdot X \beta$），就把 $X$ 的**全部产生式**以 `X → ·...` 的形式加入 $I$；反复执行直到集合不再新增项目。
- **`GO(I, X)`（状态转移）**：把 $I$ 中所有 `点后正好是 X` 的项目，将圆点 `·` 向右移动一格，再求一次 `CLOSURE`，得到的项目集就是 $I \xrightarrow{X} J$ 的目标状态 $J$。

## 2 冲突判别与分析表填法：LR(0) vs SLR(1)

### 2.1 两类冲突 3 秒肉眼识别

对画出的每一个项目集方框逐个扫一遍：

1. **移进-归约冲突**：同一个方框里同时出现 **`·小写终结符`**（移进项）与 **`点在最末尾`**（归约项）。
2. **归约-归约冲突**：同一个方框里出现 **$\ge 2$ 条 `点在最末尾`** 的归约项。
3. **避坑**：`·大写非终结符`（如 $S' \to \cdot A$）是待约项，**不是移进项**，千万别误判为冲突！

### 2.2 SLR(1) 解决冲突判定公式

当项目集 $I$ 存在冲突时，设 $T_{\text{shift}}$ 为 $I$ 中所有移进项目圆点后的终结符集合，各归约项左部为 $A_1, A_2, \dots$。若同时满足：

$$
\begin{aligned}
T_{\text{shift}} \cap \text{FOLLOW}(A_i) &= \varnothing \\
\text{FOLLOW}(A_i) \cap \text{FOLLOW}(A_j) &= \varnothing \quad (i \neq j)
\end{aligned}
$$

则该状态冲突可由 **SLR(1)** 完全解决；若任意项目集仍存在交集，则该文法不是 SLR(1) 文法，需要升级使用携带展望符的 **LR(1)**（或 LALR(1)）。

### 2.3 LR(0) 分析表 vs SLR(1) 分析表填法对比

表格统一结构：**行 = 状态号 $0 \dots n$**，左区 **`ACTION` = 所有终结符 + `#`**，右区 **`GOTO` = 所有非终结符（不含 $S'$）**。

| 项目 / 转移边 | **LR(0) 分析表填法**（要求无冲突） | **SLR(1) 分析表填法** |
| :--- | :--- | :--- |
| 移进边 $I_i \xrightarrow{a} I_j$（$a \in V_T$） | `ACTION[i, a] = Sj` | **完全相同**：`ACTION[i, a] = Sj` |
| 转移边 $I_i \xrightarrow{X} I_j$（$X \in V_N$） | `GOTO[i, X] = j` | **完全相同**：`GOTO[i, X] = j` |
| 接受项 $S' \to S\cdot$ | `ACTION[i, #] = acc` | **完全相同**：`ACTION[i, #] = acc` |
| **归约项 $B \to \alpha\cdot$（第 $k$ 条）** | **填满该行全部 `ACTION` 列**（`rk`） | **只填在 `FOLLOW(B)` 对应的列**（`rk`） |

> **一眼记住**：LR(0) 与 SLR(1) 的唯一区别，就在**归约 `rk` 往哪几列填**——LR(0) 无脑填满整行，SLR(1) 只填 `FOLLOW(左部)`。

### 2.4 五列分析过程 3 条操作铁律

维护 **状态栈**（左底 `0`，**最右为栈顶**）、**符号栈**（左底 `#`，**最右为栈顶**）与 **剩余输入串**（末尾补 `#`，**最左为当前输入符**）。每步盯住 **`(状态栈顶, 输入串首字符)`** 查 `ACTION`：

1. **查到 `Sj`（移进）**：把当前输入字符压入符号栈，把 `j` 压入状态栈，输入串指针后移 1 位。
2. **查到 `rk`（归约，规则 $B \to \alpha$）**：
   - 数清右部 $\alpha$ 的符号个数 $m$（**空规则 $B \to \varepsilon$ 时 $m = 0$，一个都不弹！**），两栈各弹出 $m$ 个；
   - 把左部 $B$ 压入符号栈；
   - 看**弹栈后新露出来的状态栈顶 `t`**，查 `GOTO[t, B] = g`，把 `g` 压入状态栈（**输入串不动**）。
3. **查到 `acc`**：语法分析成功，接受结束。

## 3 母题精讲 1：随堂复习题 P3 / 2021 复习卷 Q7（含 $\varepsilon$ 归约）

> **文法**：$A \to aAd \mid aAb \mid \varepsilon$。要求构造识别活前缀的 DFA，判断是否为 LR(0) / SLR(1) 文法，建分析表并分析输入串 `ab#`。

1. **拓广文法并编号**：
   - `(0)` $S' \to A$
   - `(1)` $A \to aAd$
   - `(2)` $A \to aAb$
   - `(3)` $A \to \varepsilon$

2. **LR(0) 项目集规范族**：
   - $I_0 = \{ S' \to \cdot A,\; A \to \cdot aAd,\; A \to \cdot aAb,\; A \to \cdot \}$
   - $I_1 = GO(I_0, A) = \{ S' \to A\cdot \}$
   - $I_2 = GO(I_0, a) = \{ A \to a\cdot Ad,\; A \to a\cdot Ab,\; A \to \cdot aAd,\; A \to \cdot aAb,\; A \to \cdot \}$
   - $I_3 = GO(I_2, A) = \{ A \to aA\cdot d,\; A \to aA\cdot b \}$；且 $GO(I_2, a) = I_2$（形成自环）
   - $I_4 = GO(I_3, d) = \{ A \to aAd\cdot \}$（`r1`）
   - $I_5 = GO(I_3, b) = \{ A \to aAb\cdot \}$（`r2`）

<figure class="cp-card">
<figcaption class="cp-card-head"><span class="cp-card-title">图 3-1：文法 A → aAd | aAb | ε 的活前缀 DFA</span><span class="cp-card-sub">随堂复习题 P3 / 2021 复习卷 Q7 标准答案图（6 状态）</span></figcaption>
<div class="cp-scroll">
<svg viewBox="0 0 820 356" class="cp-svg" role="img" aria-label="文法 A→aAd|aAb|ε 识别活前缀的 LR(0) DFA">
<defs>
<marker id="lr1-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto-start-reverse"><path d="M0 1 L10 5 L0 9 z" fill="var(--fg)"/></marker>
<marker id="lr1-arr-nt" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto-start-reverse"><path d="M0 1 L10 5 L0 9 z" fill="var(--c1)"/></marker>
</defs>
<line x1="12" y1="188" x2="50" y2="188" class="lr-edge-nt" marker-end="url(#lr1-arr-nt)"/>
<text x="29" y="179" text-anchor="middle" class="lr-lbl-nt">初态</text>
<path d="M 148,126 L 284,65" class="lr-edge-nt" marker-end="url(#lr1-arr-nt)"/>
<rect x="205" y="84" width="22" height="18" rx="3" class="lr-lbl-bg"/>
<text x="216" y="97" text-anchor="middle" class="lr-lbl-nt">A</text>
<line x1="186" y1="204" x2="284" y2="204" class="lr-edge" marker-end="url(#lr1-arr)"/>
<rect x="224" y="186" width="22" height="18" rx="3" class="lr-lbl-bg"/>
<text x="235" y="199" text-anchor="middle" class="lr-lbl">a</text>
<path d="M 332,288 C 316,324 390,324 374,290" class="lr-edge" marker-end="url(#lr1-arr)"/>
<rect x="342" y="307" width="22" height="18" rx="3" class="lr-lbl-bg"/>
<text x="353" y="320" text-anchor="middle" class="lr-lbl">a</text>
<line x1="420" y1="212" x2="502" y2="212" class="lr-edge-nt" marker-end="url(#lr1-arr-nt)"/>
<rect x="450" y="194" width="22" height="18" rx="3" class="lr-lbl-bg"/>
<text x="461" y="207" text-anchor="middle" class="lr-lbl-nt">A</text>
<path d="M 628,194 L 686,128" class="lr-edge" marker-end="url(#lr1-arr)"/>
<rect x="646" y="149" width="22" height="18" rx="3" class="lr-lbl-bg"/>
<text x="657" y="162" text-anchor="middle" class="lr-lbl">d</text>
<path d="M 628,232 L 686,259" class="lr-edge" marker-end="url(#lr1-arr)"/>
<rect x="646" y="236" width="22" height="18" rx="3" class="lr-lbl-bg"/>
<text x="657" y="249" text-anchor="middle" class="lr-lbl">b</text>
<rect x="52" y="126" width="134" height="124" class="lr-box-c"/>
<line x1="52" y1="152" x2="186" y2="152" class="lr-head"/>
<text x="64" y="144" class="lr-st">I₀</text>
<text x="174" y="144" text-anchor="end" class="lr-bg-c">移-归冲突</text>
<text x="64" y="174" class="lr-item mono">S' → ·A</text>
<text x="64" y="195" class="lr-item mono">A  → ·aAd</text>
<text x="64" y="216" class="lr-item mono">A  → ·aAb</text>
<text x="64" y="238" class="lr-item-hl mono">A  → · (r3)</text>
<rect x="286" y="26" width="134" height="72" class="lr-box-a"/>
<line x1="286" y1="52" x2="420" y2="52" class="lr-head"/>
<text x="298" y="44" class="lr-st">I₁</text>
<text x="408" y="44" text-anchor="end" class="lr-bg-a">接受态 acc</text>
<text x="298" y="79" class="lr-item mono">S' → A·</text>
<rect x="286" y="144" width="134" height="144" class="lr-box-c"/>
<line x1="286" y1="170" x2="420" y2="170" class="lr-head"/>
<text x="298" y="162" class="lr-st">I₂</text>
<text x="408" y="162" text-anchor="end" class="lr-bg-c">移-归冲突</text>
<text x="298" y="192" class="lr-item mono">A → a·Ad</text>
<text x="298" y="213" class="lr-item mono">A → a·Ab</text>
<text x="298" y="234" class="lr-item mono">A → ·aAd</text>
<text x="298" y="255" class="lr-item mono">A → ·aAb</text>
<text x="298" y="277" class="lr-item-hl mono">A → · (r3)</text>
<rect x="504" y="168" width="124" height="88" class="lr-box"/>
<line x1="504" y1="194" x2="628" y2="194" class="lr-head"/>
<text x="516" y="186" class="lr-st">I₃</text>
<text x="516" y="218" class="lr-item mono">A → aA·d</text>
<text x="516" y="241" class="lr-item mono">A → aA·b</text>
<rect x="688" y="92" width="120" height="72" class="lr-box-r"/>
<line x1="688" y1="118" x2="808" y2="118" class="lr-head"/>
<text x="700" y="110" class="lr-st">I₄</text>
<text x="796" y="110" text-anchor="end" class="lr-bg-r">归约 r1</text>
<text x="700" y="146" class="lr-item mono">A → aAd·</text>
<rect x="688" y="224" width="120" height="72" class="lr-box-r"/>
<line x1="688" y1="250" x2="808" y2="250" class="lr-head"/>
<text x="700" y="242" class="lr-st">I₅</text>
<text x="796" y="242" text-anchor="end" class="lr-bg-r">归约 r2</text>
<text x="700" y="278" class="lr-item mono">A → aAb·</text>
<line x1="16" y1="332" x2="804" y2="332" stroke="var(--border)" stroke-width="1"/>
<text x="16" y="349" class="lr-legend">说明：橙色虚线框 I₀、I₂ 存在移进-归约冲突，{a} ∩ FOLLOW(A) = {a} ∩ {b, d, #} = ∅；蓝线为非终结符 GOTO 转移</text>
</svg>
</div>
</figure>

3. **文法类别判定**：
   - **不是 LR(0) 文法**：$I_0$ 与 $I_2$ 均同时含有移进项（点后为 `a`）与归约项 `A → ·`，存在移进-归约冲突。
   - **是 SLR(1) 文法**：求得 `FOLLOW(A) = {b, d, #}`，在 $I_0$ 和 $I_2$ 中均有 `{a} ∩ {b, d, #} = ∅`，冲突全部可解决。

4. **SLR(1) 分析表**（`r1, r2, r3` 均只填 `FOLLOW(A) = {b, d, #}` 三列）：

| 状态 | `a` | `b` | `d` | `#` | `A`（GOTO） |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **0** | `S2` | `r3` | `r3` | `r3` | `1` |
| **1** | | | | `acc` | |
| **2** | `S2` | `r3` | `r3` | `r3` | `3` |
| **3** | | `S5` | `S4` | | |
| **4** | | `r1` | `r1` | `r1` | |
| **5** | | `r2` | `r2` | `r2` | |

5. **输入串 `ab#` 的五列分析过程**：

| 步骤 | 状态栈 | 符号栈 | 剩余输入串 | 动作说明 |
| :---: | :--- | :--- | :--- | :--- |
| 1 | `0` | `#` | `ab#` | `ACTION[0, a] = S2`：移进 `a`，状态 `2` 入栈 |
| 2 | `0 2` | `#a` | `b#` | `ACTION[2, b] = r3`（`A → ε`）：**弹 0 个**，压 `A`，查 `GOTO[2, A] = 3` |
| 3 | `0 2 3` | `#aA` | `b#` | `ACTION[3, b] = S5`：移进 `b`，状态 `5` 入栈 |
| 4 | `0 2 3 5` | `#aAb` | `#` | `ACTION[5, #] = r2`（`A → aAb`）：**各弹 3 个**，压 `A`，查 `GOTO[0, A] = 1` |
| 5 | `0 1` | `#A` | `#` | `ACTION[1, #] = acc`：**接受（分析成功）** |

## 4 母题精讲 2：2025 秋真题（双分支对称 SLR(1)）

> **拓广文法**：`(0) S'→S`、`(1) S→A`、`(2) S→B`、`(3) A→aAd`、`(4) A→a`、`(5) B→bBc`、`(6) B→b`。判断是否为 SLR(1) 文法，并写出分析表与输入串 `aad#` 的分析过程。

1. **LR(0) 项目集规范族（10 状态，上下完全对称）**：
   - $I_0 = \{S'\to\cdot S,\; S\to\cdot A,\; S\to\cdot B,\; A\to\cdot aAd,\; A\to\cdot a,\; B\to\cdot bBc,\; B\to\cdot b\}$
   - $I_1 = GO(I_0, S) = \{S'\to S\cdot\}$（`acc`）
   - $I_2 = GO(I_0, A) = \{S\to A\cdot\}$（`r1`）
   - $I_3 = GO(I_0, B) = \{S\to B\cdot\}$（`r2`）
   - $I_4 = GO(I_0, a) = \{A\to a\cdot Ad,\; A\to a\cdot,\; A\to\cdot aAd,\; A\to\cdot a\}$（`GO(I₄, a) = I₄`）
   - $I_5 = GO(I_0, b) = \{B\to b\cdot Bc,\; B\to b\cdot,\; B\to\cdot bBc,\; B\to\cdot b\}$（`GO(I₅, b) = I₅`）
   - $I_6 = GO(I_4, A) = \{A\to aA\cdot d\}$；$I_7 = GO(I_6, d) = \{A\to aAd\cdot\}$（`r3`）
   - $I_8 = GO(I_5, B) = \{B\to bB\cdot c\}$；$I_9 = GO(I_8, c) = \{B\to bBc\cdot\}$（`r5`）

<figure class="cp-card">
<figcaption class="cp-card-head"><span class="cp-card-title">图 3-2：双分支对称文法的活前缀 DFA</span><span class="cp-card-sub">2025 秋真题标准答案图（10 状态，I₄ 与 I₅ 自环）</span></figcaption>
<div class="cp-scroll">
<svg viewBox="0 0 880 416" class="cp-svg" role="img" aria-label="双分支对称文法 10 状态 LR(0) DFA">
<defs>
<marker id="lr2-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto-start-reverse"><path d="M0 1 L10 5 L0 9 z" fill="var(--fg)"/></marker>
<marker id="lr2-arr-nt" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto-start-reverse"><path d="M0 1 L10 5 L0 9 z" fill="var(--c1)"/></marker>
</defs>
<line x1="10" y1="208" x2="40" y2="208" class="lr-edge-nt" marker-end="url(#lr2-arr-nt)"/>
<path d="M 184,142 L 266,60" class="lr-edge-nt" marker-end="url(#lr2-arr-nt)"/>
<rect x="210" y="92" width="20" height="18" rx="3" class="lr-lbl-bg"/>
<text x="220" y="105" text-anchor="middle" class="lr-lbl-nt">S</text>
<path d="M 184,166 L 266,130" class="lr-edge-nt" marker-end="url(#lr2-arr-nt)"/>
<rect x="216" y="138" width="20" height="18" rx="3" class="lr-lbl-bg"/>
<text x="226" y="151" text-anchor="middle" class="lr-lbl-nt">A</text>
<path d="M 184,196 L 408,186" class="lr-edge" marker-end="url(#lr2-arr)"/>
<rect x="292" y="177" width="20" height="18" rx="3" class="lr-lbl-bg"/>
<text x="302" y="190" text-anchor="middle" class="lr-lbl">a</text>
<path d="M 184,230 L 408,256" class="lr-edge" marker-end="url(#lr2-arr)"/>
<rect x="292" y="232" width="20" height="18" rx="3" class="lr-lbl-bg"/>
<text x="302" y="245" text-anchor="middle" class="lr-lbl">b</text>
<path d="M 184,264 L 266,312" class="lr-edge-nt" marker-end="url(#lr2-arr-nt)"/>
<rect x="215" y="280" width="20" height="18" rx="3" class="lr-lbl-bg"/>
<text x="225" y="293" text-anchor="middle" class="lr-lbl-nt">B</text>
<path d="M 454,70 C 436,36 508,36 490,69" class="lr-edge" marker-end="url(#lr2-arr)"/>
<rect x="462" y="32" width="20" height="18" rx="3" class="lr-lbl-bg"/>
<text x="472" y="45" text-anchor="middle" class="lr-lbl">a</text>
<path d="M 454,358 C 436,392 508,392 490,359" class="lr-edge" marker-end="url(#lr2-arr)"/>
<rect x="462" y="376" width="20" height="18" rx="3" class="lr-lbl-bg"/>
<text x="472" y="389" text-anchor="middle" class="lr-lbl">b</text>
<line x1="538" y1="132" x2="594" y2="132" class="lr-edge-nt" marker-end="url(#lr2-arr-nt)"/>
<rect x="556" y="114" width="20" height="18" rx="3" class="lr-lbl-bg"/>
<text x="566" y="127" text-anchor="middle" class="lr-lbl-nt">A</text>
<line x1="704" y1="132" x2="758" y2="132" class="lr-edge" marker-end="url(#lr2-arr)"/>
<rect x="721" y="114" width="20" height="18" rx="3" class="lr-lbl-bg"/>
<text x="731" y="127" text-anchor="middle" class="lr-lbl">d</text>
<line x1="538" y1="296" x2="594" y2="296" class="lr-edge-nt" marker-end="url(#lr2-arr-nt)"/>
<rect x="556" y="278" width="20" height="18" rx="3" class="lr-lbl-bg"/>
<text x="566" y="291" text-anchor="middle" class="lr-lbl-nt">B</text>
<line x1="704" y1="296" x2="758" y2="296" class="lr-edge" marker-end="url(#lr2-arr)"/>
<rect x="721" y="278" width="20" height="18" rx="3" class="lr-lbl-bg"/>
<text x="731" y="291" text-anchor="middle" class="lr-lbl">c</text>
<rect x="42" y="112" width="142" height="188" class="lr-box"/>
<line x1="42" y1="138" x2="184" y2="138" class="lr-head"/>
<text x="54" y="130" class="lr-st">I₀</text>
<text x="54" y="160" class="lr-item mono">S' → ·S</text>
<text x="54" y="181" class="lr-item mono">S  → ·A</text>
<text x="54" y="202" class="lr-item mono">S  → ·B</text>
<text x="54" y="223" class="lr-item mono">A  → ·aAd</text>
<text x="54" y="244" class="lr-item mono">A  → ·a</text>
<text x="54" y="265" class="lr-item mono">B  → ·bBc</text>
<text x="54" y="286" class="lr-item mono">B  → ·b</text>
<rect x="268" y="22" width="110" height="62" class="lr-box-a"/>
<line x1="268" y1="46" x2="378" y2="46" class="lr-head"/>
<text x="278" y="39" class="lr-st">I₁</text>
<text x="368" y="39" text-anchor="end" class="lr-bg-a">acc</text>
<text x="278" y="70" class="lr-item mono">S' → S·</text>
<rect x="268" y="98" width="110" height="62" class="lr-box-r"/>
<line x1="268" y1="122" x2="378" y2="122" class="lr-head"/>
<text x="278" y="115" class="lr-st">I₂</text>
<text x="368" y="115" text-anchor="end" class="lr-bg-r">r1</text>
<text x="278" y="146" class="lr-item mono">S → A·</text>
<rect x="268" y="278" width="110" height="62" class="lr-box-r"/>
<line x1="268" y1="302" x2="378" y2="302" class="lr-head"/>
<text x="278" y="295" class="lr-st">I₃</text>
<text x="368" y="295" text-anchor="end" class="lr-bg-r">r2</text>
<text x="278" y="326" class="lr-item mono">S → B·</text>
<rect x="410" y="70" width="128" height="126" class="lr-box-c"/>
<line x1="410" y1="96" x2="538" y2="96" class="lr-head"/>
<text x="422" y="88" class="lr-st">I₄</text>
<text x="526" y="88" text-anchor="end" class="lr-bg-c">移-归冲突</text>
<text x="422" y="118" class="lr-item mono">A → a·Ad</text>
<text x="422" y="139" class="lr-item-hl mono">A → a· (r4)</text>
<text x="422" y="160" class="lr-item mono">A → ·aAd</text>
<text x="422" y="181" class="lr-item mono">A → ·a</text>
<rect x="410" y="232" width="128" height="126" class="lr-box-c"/>
<line x1="410" y1="258" x2="538" y2="258" class="lr-head"/>
<text x="422" y="250" class="lr-st">I₅</text>
<text x="526" y="250" text-anchor="end" class="lr-bg-c">移-归冲突</text>
<text x="422" y="280" class="lr-item mono">B → b·Bc</text>
<text x="422" y="301" class="lr-item-hl mono">B → b· (r6)</text>
<text x="422" y="322" class="lr-item mono">B → ·bBc</text>
<text x="422" y="343" class="lr-item mono">B → ·b</text>
<rect x="596" y="100" width="108" height="64" class="lr-box"/>
<line x1="596" y1="124" x2="704" y2="124" class="lr-head"/>
<text x="608" y="117" class="lr-st">I₆</text>
<text x="608" y="148" class="lr-item mono">A → aA·d</text>
<rect x="760" y="100" width="108" height="64" class="lr-box-r"/>
<line x1="760" y1="124" x2="868" y2="124" class="lr-head"/>
<text x="772" y="117" class="lr-st">I₇</text>
<text x="856" y="117" text-anchor="end" class="lr-bg-r">r3</text>
<text x="772" y="148" class="lr-item mono">A → aAd·</text>
<rect x="596" y="264" width="108" height="64" class="lr-box"/>
<line x1="596" y1="288" x2="704" y2="288" class="lr-head"/>
<text x="608" y="281" class="lr-st">I₈</text>
<text x="608" y="312" class="lr-item mono">B → bB·c</text>
<rect x="760" y="264" width="108" height="64" class="lr-box-r"/>
<line x1="760" y1="288" x2="868" y2="288" class="lr-head"/>
<text x="772" y="281" class="lr-st">I₉</text>
<text x="856" y="281" text-anchor="end" class="lr-bg-r">r5</text>
<text x="772" y="312" class="lr-item mono">B → bBc·</text>
<line x1="16" y1="400" x2="864" y2="400" stroke="var(--border)" stroke-width="1"/>
<text x="440" y="413" text-anchor="middle" class="lr-legend">FOLLOW(S)={#}　FOLLOW(A)={d, #}　FOLLOW(B)={c, #}　I₄: {a}∩{d,#}=∅　I₅: {b}∩{c,#}=∅ ⇒ 是 SLR(1) 文法</text>
</svg>
</div>
</figure>

2. **文法判定**：$I_4$ 与 $I_5$ 存在移进-归约冲突 $\implies$ **不是 LR(0) 文法**；由 `FOLLOW(S) = {#}`、`FOLLOW(A) = {d, #}`、`FOLLOW(B) = {c, #}` 得：
   - $I_4$：`{a} ∩ FOLLOW(A) = {a} ∩ {d, #} = ∅`
   - $I_5$：`{b} ∩ FOLLOW(B) = {b} ∩ {c, #} = ∅`
   - 结论：**是 SLR(1) 文法**。

3. **SLR(1) 分析表**：

| 状态 | `a` | `b` | `c` | `d` | `#` | `S` | `A` | `B` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **0** | `S4` | `S5` | | | | `1` | `2` | `3` |
| **1** | | | | | `acc` | | | |
| **2** | | | | | `r1` | | | |
| **3** | | | | | `r2` | | | |
| **4** | `S4` | | | `r4` | `r4` | | `6` | |
| **5** | | `S5` | `r6` | | `r6` | | | `8` |
| **6** | | | | `S7` | | | | |
| **7** | | | | `r3` | `r3` | | | |
| **8** | | | `S9` | | | | | |
| **9** | | | `r5` | | `r5` | | | |

4. **输入串 `aad#` 的七步分析过程**：

| 步骤 | 状态栈 | 符号栈 | 剩余输入串 | 动作说明 |
| :---: | :--- | :--- | :--- | :--- |
| 1 | `0` | `#` | `aad#` | `ACTION[0, a] = S4`：移进 `a`，状态 `4` 入栈 |
| 2 | `0 4` | `#a` | `ad#` | `ACTION[4, a] = S4`：移进 `a`，状态 `4` 入栈 |
| 3 | `0 4 4` | `#aa` | `d#` | `ACTION[4, d] = r4`（`A → a`）：各弹 1 个，压 `A`，查 `GOTO[4, A] = 6` |
| 4 | `0 4 6` | `#aA` | `d#` | `ACTION[6, d] = S7`：移进 `d`，状态 `7` 入栈 |
| 5 | `0 4 6 7` | `#aAd` | `#` | `ACTION[7, #] = r3`（`A → aAd`）：各弹 3 个，压 `A`，查 `GOTO[0, A] = 2` |
| 6 | `0 2` | `#A` | `#` | `ACTION[2, #] = r1`（`S → A`）：各弹 1 个，压 `S`，查 `GOTO[0, S] = 1` |
| 7 | `0 1` | `#S` | `#` | `ACTION[1, #] = acc`：**接受（分析成功）** |

## 5 母题精讲 3：复习 PPT P18（判定属于哪类 LR 文法）

> **拓广文法**：`(0) S'→S`、`(1) S→bRST`、`(2) S→bR`、`(3) R→e`、`(4) T→f`。构造 LR(0) 项目集规范族与活前缀 DFA，判断属于哪类 LR 文法并说明理由。

1. **LR(0) 项目集规范族（8 状态，注意 $GO(I_3, b) = I_2$ 回环）**：
   - $I_0 = \{S'\to\cdot S,\; S\to\cdot bRST,\; S\to\cdot bR\}$
   - $I_1 = GO(I_0, S) = \{S'\to S\cdot\}$（`acc`）
   - $I_2 = GO(I_0, b) = \{S\to b\cdot RST,\; S\to b\cdot R,\; R\to\cdot e\}$
   - $I_3 = GO(I_2, R) = \{S\to bR\cdot ST,\; S\to bR\cdot,\; S\to\cdot bRST,\; S\to\cdot bR\}$（冲突态）
   - $I_4 = GO(I_2, e) = \{R\to e\cdot\}$（`r3`）
   - $I_5 = GO(I_3, S) = \{S\to bRS\cdot T,\; T\to\cdot f\}$；且 **$GO(I_3, b) = I_2$**
   - $I_6 = GO(I_5, T) = \{S\to bRST\cdot\}$（`r1`）
   - $I_7 = GO(I_5, f) = \{T\to f\cdot\}$（`r4`）

<figure class="cp-card">
<figcaption class="cp-card-head"><span class="cp-card-title">图 3-3：复习 PPT P18 活前缀 DFA</span><span class="cp-card-sub">8 状态，注意 I₃ 读 b 回环至 I₂</span></figcaption>
<div class="cp-scroll">
<svg viewBox="0 0 860 320" class="cp-svg" role="img" aria-label="复习 PPT P18 文法 8 状态 LR(0) DFA">
<defs>
<marker id="lr3-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto-start-reverse"><path d="M0 1 L10 5 L0 9 z" fill="var(--fg)"/></marker>
<marker id="lr3-arr-nt" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto-start-reverse"><path d="M0 1 L10 5 L0 9 z" fill="var(--c1)"/></marker>
</defs>
<line x1="10" y1="168" x2="40" y2="168" class="lr-edge-nt" marker-end="url(#lr3-arr-nt)"/>
<path d="M 150,116 L 210,60" class="lr-edge-nt" marker-end="url(#lr3-arr-nt)"/>
<rect x="168" y="78" width="20" height="18" rx="3" class="lr-lbl-bg"/>
<text x="178" y="91" text-anchor="middle" class="lr-lbl-nt">S</text>
<line x1="176" y1="168" x2="210" y2="168" class="lr-edge" marker-end="url(#lr3-arr)"/>
<rect x="183" y="150" width="20" height="18" rx="3" class="lr-lbl-bg"/>
<text x="193" y="163" text-anchor="middle" class="lr-lbl">b</text>
<line x1="340" y1="168" x2="386" y2="168" class="lr-edge-nt" marker-end="url(#lr3-arr-nt)"/>
<rect x="353" y="150" width="20" height="18" rx="3" class="lr-lbl-bg"/>
<text x="363" y="163" text-anchor="middle" class="lr-lbl-nt">R</text>
<path d="M 276,220 L 276,246" class="lr-edge" marker-end="url(#lr3-arr)"/>
<rect x="282" y="224" width="20" height="18" rx="3" class="lr-lbl-bg"/>
<text x="292" y="237" text-anchor="middle" class="lr-lbl">e</text>
<path d="M 454,104 Q 365,58 278,114" class="lr-edge" marker-end="url(#lr3-arr)"/>
<rect x="354" y="72" width="20" height="18" rx="3" class="lr-lbl-bg"/>
<text x="364" y="85" text-anchor="middle" class="lr-lbl">b</text>
<line x1="522" y1="168" x2="572" y2="168" class="lr-edge-nt" marker-end="url(#lr3-arr-nt)"/>
<rect x="537" y="150" width="20" height="18" rx="3" class="lr-lbl-bg"/>
<text x="547" y="163" text-anchor="middle" class="lr-lbl-nt">S</text>
<path d="M 696,150 L 738,110" class="lr-edge-nt" marker-end="url(#lr3-arr-nt)"/>
<rect x="706" y="120" width="20" height="18" rx="3" class="lr-lbl-bg"/>
<text x="716" y="133" text-anchor="middle" class="lr-lbl-nt">T</text>
<path d="M 696,188 L 738,224" class="lr-edge" marker-end="url(#lr3-arr)"/>
<rect x="706" y="196" width="20" height="18" rx="3" class="lr-lbl-bg"/>
<text x="716" y="209" text-anchor="middle" class="lr-lbl">f</text>
<rect x="42" y="116" width="134" height="104" class="lr-box"/>
<line x1="42" y1="142" x2="176" y2="142" class="lr-head"/>
<text x="54" y="134" class="lr-st">I₀</text>
<text x="54" y="164" class="lr-item mono">S' → ·S</text>
<text x="54" y="185" class="lr-item mono">S  → ·bRST</text>
<text x="54" y="206" class="lr-item mono">S  → ·bR</text>
<rect x="212" y="20" width="112" height="62" class="lr-box-a"/>
<line x1="212" y1="44" x2="324" y2="44" class="lr-head"/>
<text x="224" y="37" class="lr-st">I₁</text>
<text x="312" y="37" text-anchor="end" class="lr-bg-a">acc</text>
<text x="224" y="68" class="lr-item mono">S' → S·</text>
<rect x="212" y="116" width="128" height="104" class="lr-box"/>
<line x1="212" y1="142" x2="340" y2="142" class="lr-head"/>
<text x="224" y="134" class="lr-st">I₂</text>
<text x="224" y="164" class="lr-item mono">S → b·RST</text>
<text x="224" y="185" class="lr-item mono">S → b·R</text>
<text x="224" y="206" class="lr-item mono">R → ·e</text>
<rect x="222" y="248" width="108" height="60" class="lr-box-r"/>
<line x1="222" y1="272" x2="330" y2="272" class="lr-head"/>
<text x="234" y="265" class="lr-st">I₄</text>
<text x="318" y="265" text-anchor="end" class="lr-bg-r">r3</text>
<text x="234" y="294" class="lr-item mono">R → e·</text>
<rect x="388" y="104" width="134" height="128" class="lr-box-c"/>
<line x1="388" y1="130" x2="522" y2="130" class="lr-head"/>
<text x="400" y="122" class="lr-st">I₃</text>
<text x="510" y="122" text-anchor="end" class="lr-bg-c">移-归冲突</text>
<text x="400" y="152" class="lr-item mono">S → bR·ST</text>
<text x="400" y="173" class="lr-item-hl mono">S → bR· (r2)</text>
<text x="400" y="194" class="lr-item mono">S → ·bRST</text>
<text x="400" y="215" class="lr-item mono">S → ·bR</text>
<rect x="574" y="126" width="122" height="84" class="lr-box"/>
<line x1="574" y1="152" x2="696" y2="152" class="lr-head"/>
<text x="586" y="144" class="lr-st">I₅</text>
<text x="586" y="174" class="lr-item mono">S → bRS·T</text>
<text x="586" y="196" class="lr-item mono">T → ·f</text>
<rect x="740" y="76" width="110" height="64" class="lr-box-r"/>
<line x1="740" y1="100" x2="850" y2="100" class="lr-head"/>
<text x="752" y="93" class="lr-st">I₆</text>
<text x="838" y="93" text-anchor="end" class="lr-bg-r">r1</text>
<text x="752" y="124" class="lr-item mono">S → bRST·</text>
<rect x="740" y="198" width="110" height="64" class="lr-box-r"/>
<line x1="740" y1="222" x2="850" y2="222" class="lr-head"/>
<text x="752" y="215" class="lr-st">I₇</text>
<text x="838" y="215" text-anchor="end" class="lr-bg-r">r4</text>
<text x="752" y="246" class="lr-item mono">T → f·</text>
</svg>
</div>
</figure>

2. **文法判定与理由**：
   - 在 $I_3$ 中同时存在移进项目（`S → ·bRST`, `S → ·bR`，移进终结符 `{b}`）与归约项目 `S → bR·`（`r2`），故**不是 LR(0) 文法**。
   - 求 `FOLLOW(S)`：由 `(0) S' → S` 得 `#`，由 `(1) S → bRST` 得 `FIRST(T) = {f}`，故 `FOLLOW(S) = {f, #}`。
   - `{b} ∩ FOLLOW(S) = {b} ∩ {f, #} = ∅`，冲突可解决 $\implies$ **是 SLR(1) 文法**（面临 `b` 移进，面临 `f, #` 按 `r2` 归约）。

## 6 考场防错红线清单（兼 LR(1) 预告）

1. **先拓广再编号**：必须补上 `(0) S' → 原开始符`，其余产生式依次编 `(1), (2), ...`。
2. **空产生式写法**：$A \to \varepsilon$ 只能写成 `A → ·`（直接算归约项目），绝不能写成 `A → ·ε`；归约时右部长度 `m = 0`，**不弹栈**。
3. **`CLOSURE` 展开彻底**：点后只要遇到大写字母，必须把它的全部产生式（包括嵌套的新大写字母）一次拉齐，否则整个 DFA 都会少态。
4. **待约项不是移进项**：`·S` / `·A` 等点后跟大写字母的项目**不参与移进-归约冲突**。
5. **SLR(1) 归约格别填满**：归约项 `rk` 只能填在 `FOLLOW(左部)` 对应的列，不能照搬 LR(0) 填满整行；`acc` **只填在 `#` 列**。
6. **归约查 `GOTO` 看新栈顶**：弹完 `m` 个状态后，用**新露出来的状态栈顶 `t`** 查 `GOTO[t, 左部]`，绝不能拿刚弹掉的旧栈顶查表。
7. **什么时候升级到 LR(1)？** 若某个冲突态的 `移进集 ∩ FOLLOW ≠ ∅` 或两条归约项的 `FOLLOW` 有交集，SLR(1) 就无能为力了，此时必须在项目里加上**向前看符号（展望符）**升级为 **LR(1) / LALR(1)**（本篇后续继续补充）。
