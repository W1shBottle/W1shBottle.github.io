---
title: "cumt编译技术期末考速通笔记（2）｜自顶向下语法分析 LL(1) 与递归下降"
description: "编译技术模块（2），系统梳理消除直接与间接左递归、提取左公因子、FIRST/FOLLOW 与 SELECT 集、四步画 LL(1) 预测分析表、符号栈逆序压栈推演与递归下降伪代码，附随堂题 P6 及 2021/2022/2024 校内真题精讲与避坑纠正。"
date: 2026-12-30T10:15:00+08:00
lastmod: 2027-01-01T16:48:00+08:00
draft: false
tags: ["CUMT", "编译技术", "期末复习", "LL(1)", "语法分析"]
math: true
learning_series: "cumt-compiler-final"
series_title: "cumt编译技术期末考速通笔记"
---

本模块对应期末试卷**第 2 题（15～20 分）**，属于最稳的“第一梯队保底盘”，覆盖课程第 4 章核心内容、随堂复习题 P6 以及 2021 / 2022 / 2024 校内真题。考场解题是一条完全固定的 **6 步流水线**：

> **消左递归 → 提左公因子 → 求 FIRST / FOLLOW → 四步画 LL(1) 分析表并判别 → 符号栈分析过程 → 递归下降伪代码**

## 1 文法改造：消除左递归与提取左公因子

### 1.1 为什么要改造？

自顶向下分析（从开始符号 $S$ 往下展开匹配输入串）怕两件事：

- **左递归**（如 $A \to Aa$）：程序展开 $A$ 时，最左边又立刻遇到 $A$，会陷入**无限递归死循环**。
- **左公因子**（如 $A \to ab \mid ac$）：两条规则开头都是 $a$，只看眼前 1 个字符不知道选哪条，会导致**反复试探回溯**。

### 1.2 消除直接左递归公式

把 $A$ 的产生式分成“左递归项（$\alpha_i$）”和“非左递归项（$\beta_j$）”两组：

$$
\begin{gathered}
A \to A\alpha_1 \mid \dots \mid A\alpha_m \mid \beta_1 \mid \dots \mid \beta_n \\
\Big\Downarrow \\
\begin{cases}
A \to \beta_1 A' \mid \dots \mid \beta_n A' \\
A' \to \alpha_1 A' \mid \dots \mid \alpha_m A' \mid \varepsilon
\end{cases}
\end{gathered}
$$

**记忆口诀**：把原本打头的 $A$ 去掉，剩下的尾巴 $\alpha_i$ 丢进新的 $A'$ 末尾接 `A'` 再加 `| ε`；原本不含左递归的 $\beta_j$ 全部在末尾补 `A'`。

**经典例（算术表达式文法）**：

$$
\begin{gathered}
\begin{cases}
E \to E+T \mid T \\
T \to T*F \mid F \\
F \to (E) \mid i
\end{cases}
\\
\Big\Downarrow
\\
\begin{cases}
E \to TE' \\
E' \to +TE' \mid \varepsilon \\
T \to FT' \\
T' \to *FT' \mid \varepsilon \\
F \to (E) \mid i
\end{cases}
\end{gathered}
$$

### 1.3 消除间接左递归（2021 复习卷 Q4 完整示范）

原文法：

$$
S \to Sa \mid Nb \mid c, \qquad N \to Sd \mid Ne \mid f
$$

看似没有交叉？其实 $S \Rightarrow Nb \Rightarrow Sdb$ 绕一圈回到了 $S$！按顺序代入消除：

1. **先消 $N$ 的直接左递归**：
   $$N \to SdN' \mid fN', \qquad N' \to eN' \mid \varepsilon$$
2. **把改造后的 $N$ 代入 $S \to Nb$**：
   $$S \to Sa \mid SdN'b \mid fN'b \mid c$$
3. **再消 $S$ 的直接左递归**（`α1 = a`, `α2 = dN'b`, `β1 = fN'b`, `β2 = c`），并删去已不可达的非终结符 $N$，得最终无左递归文法：
   $$
   \begin{cases}
   S \to fN'bS' \mid cS' \\
   S' \to aS' \mid dN'bS' \mid \varepsilon \\
   N' \to eN' \mid \varepsilon
   \end{cases}
   $$

### 1.4 提取左公因子公式

$$
A \to \alpha\beta_1 \mid \dots \mid \alpha\beta_m \mid \gamma
\quad\Longrightarrow\quad
\begin{cases}
A \to \alpha A' \mid \gamma \\
A' \to \beta_1 \mid \dots \mid \beta_m
\end{cases}
$$

**高频防坑**：如果某条候选式**本身就只等于公共前缀 $\alpha$**，提取 $\alpha$ 后，它在 $A'$ 里剩下的部分就是 **$\varepsilon$**！例如：

$$
V \to \text{ID},\ V \mid \text{ID}
\quad\Longrightarrow\quad
V \to \text{ID}\ V', \qquad V' \to ,\ V \mid \varepsilon
$$

## 2 FIRST 集与 FOLLOW 集求法

### 2.1 FIRST 集 3 条铁律

$\text{FIRST}(\alpha)$ 表示**从 $\alpha$ 出发能推导出的所有符号串的第一个终结符**（如果 $\alpha$ 能推出空串，则包含 $\varepsilon$）：

1. 若开头是终结符 $a$ 或 $\varepsilon$，直接放进 FIRST。
2. 若开头是非终结符 $Y_1$，把 $\text{FIRST}(Y_1) \setminus \{\varepsilon\}$ 放进去。
3. **向右穿透**：对于右部 $Y_1 Y_2 \dots Y_k$，**只有当 $Y_1 \Rightarrow^* \varepsilon$ 时**，才继续看 $Y_2$；以此类推。如果 $Y_1, \dots, Y_k$ **全部都能推出 $\varepsilon$**，才把 $\varepsilon$ 放进结果。

### 2.2 FOLLOW 集 3 条铁律

$\text{FOLLOW}(B)$ 表示**在某个句型中可能紧跟在非终结符 $B$ 后面的所有终结符**（及结束符 `#`）：

1. **开始符号先放 `#`**：$\# \in \text{FOLLOW}(S)$。
2. **看后面是谁**：只要见到 $A \to \alpha B \beta$，就把 $\text{FIRST}(\beta) \setminus \{\varepsilon\}$ 放入 $\text{FOLLOW}(B)$。
3. **后面没人（或后面全都能消失）**：只要见到 $A \to \alpha B$，或者见到 $A \to \alpha B \beta$ 且 $\beta \Rightarrow^* \varepsilon$，就把 $\text{FOLLOW}(A)$ 放入 $\text{FOLLOW}(B)$。

> **考场死规矩**：反复套用规则 2、3 直到所有集合都不再新增元素为止；**`FOLLOW` 集合中绝对不能出现 $\varepsilon$！**

### 2.3 进阶穿透过关例（2021 复习卷 Q6）

给定文法：

$$
\begin{aligned}
E &\to TE', & E' &\to +E \mid \varepsilon \\
T &\to FT', & T' &\to T \mid \varepsilon \\
F &\to PF', & F' &\to *F' \mid \varepsilon \\
P &\to (E) \mid a \mid b \mid \land
\end{aligned}
$$

易错点在 $T' \to T \mid \varepsilon$（使 $T'$ 的 FIRST 含 $\text{FIRST}(T)$ 且可推空，进而导致 $F$ 后紧跟 $T'$ 时必须穿透）：

| 非终结符 | `FIRST` 集合 | `FOLLOW` 集合 | 关键来源说明 |
| :---: | :---: | :---: | --- |
| $E$ | `{(, a, b, ∧}` | `{), #}` | 开始符含 `#`；来自 $P \to (E)$ 得 `)` |
| $E'$ | `{+, ε}` | `{), #}` | 来自 $E \to TE'$ 末尾继承 $\text{FOLLOW}(E)$ |
| $T$ | `{(, a, b, ∧}` | `{+, ), #}` | 来自 $E \to TE'$：$\text{FIRST}(E')\setminus\{\varepsilon\}\cup\text{FOLLOW}(E)$ |
| $T'$ | `{(, a, b, ∧, ε}` | `{+, ), #}` | $T'\to T$ 故含 $\text{FIRST}(T)$；$T\to FT'$ 继承 $\text{FOLLOW}(T)$ |
| $F$ | `{(, a, b, ∧}` | `{(, a, b, ∧, +, ), #}` | 来自 $T\to FT'$：$\text{FIRST}(T')\setminus\{\varepsilon\}\cup\text{FOLLOW}(T)$ |
| $F'$ | `{*, ε}` | `{(, a, b, ∧, +, ), #}` | 来自 $F\to PF'$ 末尾继承 $\text{FOLLOW}(F)$ |
| $P$ | `{(, a, b, ∧}` | `{*, (, a, b, ∧, +, ), #}` | 来自 $F\to PF'$：$\text{FIRST}(F')\setminus\{\varepsilon\}\cup\text{FOLLOW}(F)$ |

## 3 SELECT 集与四步画 LL(1) 预测分析表

### 3.1 大白话理解：为什么普通规则看 FIRST，空规则看 FOLLOW？

LL(1) 分析本质上是**站在路口偷看下一个输入字符，决定走哪条规则**。拿 C 语言声明语句 `char x, y;` 来演一遍：

$$
\begin{aligned}
S &\to \text{char}\ V\ ; \\
V &\to \text{id}\ V' \\
V' &\to ,\ V \mid \varepsilon
\end{aligned}
$$

已经吃掉 `char` 和 `x`，栈顶轮到 $V'$ 出场，它面前有两条路：`V' → , V` 和 `V' → ε`：

- **眼前看到 `,`**：`V' → , V` 吐出的第一个字符就是 `,`（右部的 `FIRST`），刚好跟眼前的 `,` 对上 $\Rightarrow$ **普通规则看 FIRST**，走 `V' → , V` 继续接变量！
- **眼前看到 `;`**：`;` 根本不是 $V'$ 该吃的，而是总规则 $S \to \text{char}\ V\ ;$ 里**排在 $V'$ 后面等着匹配的字符**（也就是 $\text{FOLLOW}(V')$）。既然眼前已经是排在后面的 `;` 了，说明变量列完了，$V'$ 必须立刻**选 `V' → ε` 原地消失让路**！
- **眼前看到既不在 FIRST 也不在 FOLLOW 的字**（比如莫名出现一个 `+`）：两条路都走不通 $\Rightarrow$ 表里那一格**留空（报错 `error`）**。

### 3.2 SELECT 集公式

对每条单独产生式 $A \to \alpha$，它应该填进分析表哪些列，由 $\text{SELECT}(A \to \alpha)$ 决定：

$$
\begin{aligned}
&\text{SELECT}(A \to \alpha) = \\
&\begin{cases}
\text{FIRST}(\alpha), & \alpha \not\Rightarrow^* \varepsilon \\[4pt]
(\text{FIRST}(\alpha) \setminus \{\varepsilon\}) \cup \text{FOLLOW}(A), & \alpha \Rightarrow^* \varepsilon
\end{cases}
\end{aligned}
$$

### 3.3 考场四步画表法（以 `char x, y;` 为例）

已知 `FOLLOW(S) = {#}`，`FOLLOW(V) = {;}`，`FOLLOW(V') = {;}`：

1. **画空表格**：
   - **行（左列）**：写上所有**非终结符**（`S, V, V'`）。
   - **列（顶行）**：写上所有**终结符**（`char, id, ,, ;`），**千万不要写 $\varepsilon$**，最后**多加一列 `#`**。
2. **逐条拆规则算 SELECT**：
   - $S \to \text{char}\ V\ ;$：不能推空 $\Rightarrow \text{FIRST} = \{\text{char}\}$ $\to$ 填 `(S, char)`
   - $V \to \text{id}\ V'$：不能推空 $\Rightarrow \text{FIRST} = \{\text{id}\}$ $\to$ 填 `(V, id)`
   - $V' \to ,\ V$：不能推空 $\Rightarrow \text{FIRST} = \{,\}$ $\to$ 填 `(V', ,)`
   - $V' \to \varepsilon$：能推空 $\Rightarrow \text{FOLLOW}(V') = \{;\}$ $\to$ 填 `(V', ;)`
3. **填入表格，其余留空（默认报错）**：

| 非终结符 \ 输入符 | `char` | `id` | `,` | `;` | `#` |
| :---: | :---: | :---: | :---: | :---: | :---: |
| $S$ | `S → char V ;` | | | | |
| $V$ | | `V → id V'` | | | |
| $V'$ | | | `V' → , V` | `V' → ε` | |

4. **判别是不是 LL(1) 文法**：扫一眼全表，**每个格子最多只有 1 条规则（没有撞车）** $\Rightarrow$ 是 LL(1) 文法；若任意一格出现 $\ge 2$ 条规则 $\Rightarrow$ **不是 LL(1) 文法**。

## 4 非递归预测分析：符号栈推演与避坑纠正

### 4.1 符号栈 4 条铁律

1. **初始化**：符号栈写 `#S`（**约定栈底 `#` 在最左，栈顶在最右**），输入串末尾补 `#`。
2. **栈顶是非终结符 $X$**：用当前输入符 $a$ 查表 $M[X, a] = X \to \alpha$；弹出栈顶 $X$，把右部 $\alpha$ **逆序压栈**（让 $\alpha$ 最左边的符号落在栈顶最右侧）；若 $\alpha = \varepsilon$，只弹出 $X$、不压入任何东西。
3. **栈顶是终结符 $X$ 且 $X = a$**：匹配成功，弹出栈顶 $X$，输入串读头后移一位。
4. **栈顶与当前输入符同为 `#`**：分析成功（接受）。

### 4.2 真题完整示范（2024 秋声明语句 `char x, y;`）

文法：$S \to TV;$，$T \to \text{int} \mid \text{float} \mid \text{char}$，$V \to \text{ID}\ V'$，$V' \to ,\ V \mid \varepsilon$。

`FIRST / FOLLOW`：`S:{int,float,char}/{#}`、`T:{int,float,char}/{ID}`、`V:{ID}/{;}`、`V':{',',ε}/{;}`。

LL(1) 分析表：

| 非终结符 | `int` | `float` | `char` | `ID` | `,` | `;` | `#` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $S$ | `S → TV;` | `S → TV;` | `S → TV;` | | | | |
| $T$ | `T → int` | `T → float` | `T → char` | | | | |
| $V$ | | | | `V → ID V'` | | | |
| $V'$ | | | | | `V' → , V` | `V' → ε` | |

对输入串 `char x, y;`（记作 `char ID , ID ; #`）的 12 步符号栈推演：

| 步骤 | 符号栈（左底右顶） | 剩余输入串 | 动作 / 所用规则 |
| :---: | :--- | :--- | :--- |
| 0 | `# S` | `char ID , ID ; #` | `S → T V ;` |
| 1 | `# ; V T` | `char ID , ID ; #` | `T → char` |
| 2 | `# ; V char` | `char ID , ID ; #` | 匹配 `char` |
| 3 | `# ; V` | `ID , ID ; #` | `V → ID V'` |
| 4 | `# ; V' ID` | `ID , ID ; #` | 匹配 `ID`（`x`） |
| 5 | `# ; V'` | `, ID ; #` | `V' → , V` |
| 6 | `# ; V ,` | `, ID ; #` | 匹配 `,` |
| 7 | `# ; V` | `ID ; #` | `V → ID V'` |
| 8 | `# ; V' ID` | `ID ; #` | 匹配 `ID`（`y`） |
| 9 | `# ; V'` | `; #` | `V' → ε` |
| 10 | `# ;` | `; #` | 匹配 `;` |
| 11 | `#` | `#` | 接受（分析成功） |

> **高频避坑提醒（逆序压栈顺序）**：网上个别回忆版答案在步骤 4 会误写成 `# V' ID ;`——把原本压在栈底 `;` 旁边的符号错挪到了栈顶！记住铁律：**每次只动最右边的栈顶元素，栈底 `#` 旁的旧符号（比如这里的 `;`）绝对不能换位置！**

## 5 随堂题与历年真题综合精讲

### 5.1 随堂复习题 P6（完整母题：表 + `babb#` 推演）

文法：$S \to aBc \mid bAB$，$A \to aAb \mid b$，$B \to b \mid \varepsilon$。

- **`FIRST` 集**：`FIRST(S) = {a, b}`，`FIRST(A) = {a, b}`，`FIRST(B) = {b, ε}`。
- **`FOLLOW` 集**：
  - `FOLLOW(S) = {#}`
  - `FOLLOW(A)`：由 $S \to bAB$ 得 $\text{FIRST}(B)\setminus\{\varepsilon\} = \{b\}$，且 $B \Rightarrow^* \varepsilon$ 故并入 $\text{FOLLOW}(S) = \{\#\}$；由 $A \to aAb$ 得 $\{b\}$ $\Rightarrow$ **`{b, #}`**。
  - `FOLLOW(B)`：由 $S \to aBc$ 得 $\{c\}$；由 $S \to bAB$ 得 $\text{FOLLOW}(S) = \{\#\}$ $\Rightarrow$ **`{c, #}`**。
- **LL(1) 分析表**（无冲突，**是 LL(1) 文法**）：

| 非终结符 | `a` | `b` | `c` | `#` |
| :---: | :---: | :---: | :---: | :---: |
| $S$ | `S → aBc` | `S → bAB` | | |
| $A$ | `A → aAb` | `A → b` | | |
| $B$ | | `B → b` | `B → ε` | `B → ε` |

- **输入串 `babb#` 分析过程**：

| 步骤 | 符号栈（左底右顶） | 剩余输入串 | 动作 / 所用规则 |
| :---: | :--- | :--- | :--- |
| 0 | `# S` | `babb#` | `S → bAB` |
| 1 | `# B A b` | `babb#` | 匹配 `b` |
| 2 | `# B A` | `abb#` | `A → aAb` |
| 3 | `# B b A a` | `abb#` | 匹配 `a` |
| 4 | `# B b A` | `bb#` | `A → b` |
| 5 | `# B b b` | `bb#` | 匹配 `b` |
| 6 | `# B b` | `b#` | 匹配 `b` |
| 7 | `# B` | `#` | `B → ε` |
| 8 | `#` | `#` | 接受（分析成功） |

### 5.2 2022 秋 Q4（综合改造 + 冲突反例判别）

原文法：$S \to AcB \mid Bd$，$A \to AaB \mid c$，$B \to aA \mid a$。

1. **改造文法**：
   - 消 $A$ 左递归：$A \to cA'$，$A' \to aBA' \mid \varepsilon$
   - 提 $B$ 左公因子：$B \to aB'$，$B' \to A \mid \varepsilon$
2. **求 `FIRST` / `FOLLOW`**：
   - `FIRST`：`S:{a, c}`，`A:{c}`，`A':{a, ε}`，`B:{a}`，`B':{c, ε}`
   - `FOLLOW`（联立闭环）：
     - `FOLLOW(S) = {#}`
     - 由 $S \to AcB$：`c ∈ FOLLOW(A)`，`# ∈ FOLLOW(B)`
     - 由 $S \to Bd$：`d ∈ FOLLOW(B)`
     - 由 $A' \to aBA'$：`a ∈ FOLLOW(B)` 且 `FOLLOW(A') ⊆ FOLLOW(B)`
     - 由 $A \to cA'$、`B \to aB'`、`B' \to A`：形成包含链 `FOLLOW(A) ⊆ FOLLOW(A') ⊆ FOLLOW(B) ⊆ FOLLOW(B') ⊆ FOLLOW(A)`
     - 汇总得：`FOLLOW(A) = FOLLOW(A') = FOLLOW(B) = FOLLOW(B') = {a, c, d, #}`。
3. **LL(1) 分析表与冲突判定**：

| 非终结符 | `a` | `c` | `d` | `#` |
| :---: | :---: | :---: | :---: | :---: |
| $S$ | `S → Bd` | `S → AcB` | | |
| $A$ | | `A → cA'` | | |
| $A'$ | **`A' → aBA'`, `A' → ε`** | `A' → ε` | `A' → ε` | `A' → ε` |
| $B$ | `B → aB'` | | | |
| $B'$ | `B' → ε` | **`B' → A`, `B' → ε`** | `B' → ε` | `B' → ε` |

> **关键防坑**：改造后的文法 **`M[A', a]` 和 `M[B', c]` 均出现多重入口冲突，因此仍不是 LL(1) 文法！**（其实原串 `caacaa` 从 $A$ 出发就有 `((ca(ac))aa)` 与 `(ca(a(caa)))` 两棵不同语法树，原文法本身具有二义性。）考场算完 FOLLOW 一定要逐格核对 `SELECT` 是否相交，**绝不能习惯性直接写“是 LL(1) 文法”**。

## 6 递归下降分析程序伪代码模板

对齐课程第 4 章递归下降规范：全局维护 `sym`（当前输入单词）、`advance()`（读入下一个单词）、`error()`（报错）。编写规则只有 4 条：

1. **每个非终结符写一个函数**；
2. 遇到**终结符** $t$：判断 `if (sym == t) advance(); else error();`；
3. 遇到**非终结符** $B$：直接调用 `B();`；
4. 有多条候选式时：按 `SELECT` 集写 `if / else if` 分支；若存在 $A \to \varepsilon$ 候选式，直接空返回（不调用 `advance()`，或显式判断 `sym ∈ FOLLOW(A)` 后返回）。

### 示范 1：2024 秋 Q2

原文法：$S \to aAS \mid (A)$，$A \to Ab \mid c$ $\implies$ 消左递归后：$S \to aAS \mid (A)$，$A \to cA'$，$A' \to bA' \mid \varepsilon$。

`FIRST / FOLLOW`：`S:{a, (}/{#}`、`A:{c}/{a, (, )}`、`A':{b, ε}/{a, (, )}`。

```c
void main() {
    advance();          // 先读入第一个输入符号
    S();
    if (sym == '#') accept();
    else error();
}

void S() {
    if (sym == 'a') {
        advance();
        A();
        S();
    } else if (sym == '(') {
        advance();
        A();
        if (sym == ')') advance();
        else error();
    } else {
        error();
    }
}

void A() {
    if (sym == 'c') {
        advance();
        A_prime();
    } else {
        error();
    }
}

void A_prime() {
    if (sym == 'b') {
        advance();
        A_prime();
    }
    // 否则按 A' → ε 直接返回（严谨写法也可判 sym 是否在 {'a','(',')'} 中）
}
```

### 示范 2：经典表达式对照

文法：$E \to TE'$，$E' \to +TE' \mid \varepsilon$，$T \to FT'$，$T' \to *FT' \mid \varepsilon$，$F \to (E) \mid i$。

```c
void E()       { T(); E_prime(); }
void T()       { F(); T_prime(); }
void E_prime() { if (sym == '+') { advance(); T(); E_prime(); } }
void T_prime() { if (sym == '*') { advance(); F(); T_prime(); } }
void F() {
    if (sym == 'i') advance();
    else if (sym == '(') {
        advance();
        E();
        if (sym == ')') advance();
        else error();
    } else error();
}
```

## 7 考场防错红线清单

1. **改造顺序别颠倒**：先消除（直接/间接）左递归，再提取左公因子；提取后若某分支只剩公共前缀，必须补出 `ε`。
2. **`FOLLOW` 绝不含 `ε`**：求 `FOLLOW` 遇到 `FIRST(β)` 时永远写成 $\text{FIRST}(\beta)\setminus\{\varepsilon\}$；开始符别漏 `#`。
3. **LL(1) 表列头**：包含所有终结符 + `#`，**绝对不要画 `ε` 列**。
4. **空规则填哪几列**：$A \to \varepsilon$ 必须填进 `FOLLOW(A)` 的**全部**列，填完务必逐格检查有没有两条规则撞车。
5. **符号栈方向与顺序**：栈底 `#` 固定在最左，栈顶在最右；展开 `X → α` 时 `α` 必须**逆序压栈**，旧符号位置不动；`X → ε` 只弹栈不压栈。
6. **递归下降漏细节**：`main()` 开头必须先调用一次 `advance()` 读入首字符；每个非终结符函数都要写全，含左括号的规则别漏检查右括号 `)`。
