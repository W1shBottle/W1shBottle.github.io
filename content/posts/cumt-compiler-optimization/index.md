---
title: "cumt编译技术期末考速通笔记（7）｜代码优化：基本块、流图、DAG 与循环优化"
description: "编译技术模块（7），系统梳理基本块划分 3 条入口铁律与程序流图、基本块 DAG 局部优化（公共子表达式删除、常数合并与活跃变量还原四元式）以及循环优化 4 步流程，配 4 张适配明暗主题的标准矢量图与随堂题 P7/P8 及复习 PPT P27–P28 完整精讲。"
date: 2027-01-01T19:35:00+08:00
lastmod: 2027-01-01T19:35:00+08:00
draft: false
tags: ["CUMT", "编译技术", "期末复习", "代码优化", "DAG", "流图"]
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
.opt-blk { fill: var(--surface); stroke: var(--fg); stroke-width: 1.5; rx: 6; }
.opt-blk-1 { fill: var(--surface); stroke: var(--c1); stroke-width: 1.75; rx: 6; }
.opt-blk-a { fill: var(--surface); stroke: var(--primary); stroke-width: 1.75; rx: 6; }
.opt-hl { stroke: var(--border); stroke-width: 1; }
.opt-edge { fill: none; stroke: var(--fg); stroke-width: 1.5; stroke-linecap: round; stroke-linejoin: round; }
.opt-edge-1 { fill: none; stroke: var(--c1); stroke-width: 1.65; stroke-linecap: round; stroke-linejoin: round; }
.opt-edge-2 { fill: none; stroke: var(--c2); stroke-width: 1.65; stroke-linecap: round; stroke-linejoin: round; }
.opt-edge-d { fill: none; stroke: var(--muted); stroke-width: 1.35; stroke-dasharray: 4 3; }
.opt-n-live { fill: var(--surface); stroke: var(--c1); stroke-width: 2; }
.opt-n-leaf { fill: var(--surface); stroke: var(--fg); stroke-width: 1.55; }
.opt-n-dead { fill: var(--surface); stroke: var(--muted); stroke-width: 1.4; stroke-dasharray: 4 3; }
.opt-op { font-size: 14px; font-weight: 700; fill: var(--fg); }
.opt-op-d { font-size: 14px; font-weight: 600; fill: var(--muted); }
.opt-t { font-size: 12.5px; font-weight: 700; fill: var(--fg); }
.opt-t1 { font-size: 12.5px; font-weight: 700; fill: var(--c1); }
.opt-t2 { font-size: 12.5px; font-weight: 700; fill: var(--c2); }
.opt-ta { font-size: 12.5px; font-weight: 700; fill: var(--primary); }
.opt-c { font-size: 12px; font-weight: 500; fill: var(--fg); }
.opt-cd { font-size: 12px; font-weight: 500; fill: var(--muted); }
.opt-del { font-size: 11.8px; fill: var(--muted); text-decoration: line-through; }
.opt-inv { font-size: 11.8px; fill: var(--c1); font-weight: 700; }
.opt-str { font-size: 11.8px; fill: var(--c2); font-weight: 700; }
.opt-bg { fill: var(--bg); fill-opacity: 0.96; }
@media (max-width: 640px) {
.cp-card { padding: 0.65rem 0.65rem 0.6rem; }
}
</style>

本模块对应期末试卷中的**代码优化题（基本块、程序流图、DAG 局部优化与循环优化）**，规则非常机械、属于“花 20 分钟就能稳拿满分”的白捡分板块。

## 1 基本块划分与程序流图

### 1.1 找“入口语句” 3 条铁律

划基本块只有一步：**先找全所有入口语句，再从每个入口切到下一个入口之前**。满足下列任一条的就是入口语句：

1. **程序的第 1 条语句**；
2. **任意跳转语句（`goto` / `if ... goto`）的目标语句**；
3. **紧跟在条件或无条件跳转语句后面的第 1 条语句**。

### 1.2 母题 1：随堂复习题 P7（划基本块与画流图）

原三地址序列：

1. `(1) read C`
2. `(2) A := 0`
3. `(3) B := 1`
4. `(4) A := A + B`
5. `(5) if B >= C goto (8)`
6. `(6) B := B + 1`
7. `(7) goto (4)`
8. `(8) write A`
9. `(9) halt`

**定位入口语句**：`(1)`（首句）、`(4)`（被 `(7)` 跳到）、`(6)`（紧跟 `(5)` 跳转后）、`(8)`（被 `(5)` 跳到且紧跟 `(7)` 后）$\implies$ 划分出 **4 个基本块**：

- **`B1`**：`(1) read C`、`(2) A := 0`、`(3) B := 1`
- **`B2`**：`(4) A := A + B`、`(5) if B >= C goto (8)`
- **`B3`**：`(6) B := B + 1`、`(7) goto (4)`
- **`B4`**：`(8) write A`、`(9) halt`

<figure class="cp-card">
<figcaption class="cp-card-head"><span class="cp-card-title">图 7-1：随堂题 P7 的 4 个基本块与程序流图</span><span class="cp-card-sub">B₃ 末尾是无条件 goto (4)，绝没有连向 B₄ 的边</span></figcaption>
<div class="cp-scroll">
<svg viewBox="0 0 780 316" class="cp-svg" role="img" aria-label="随堂题 P7 基本块与程序流图">
<defs>
<marker id="opt1-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto-start-reverse"><path d="M0 1 L10 5 L0 9 z" fill="var(--fg)"/></marker>
<marker id="opt1-arr1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto-start-reverse"><path d="M0 1 L10 5 L0 9 z" fill="var(--c1)"/></marker>
<marker id="opt1-arr2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto-start-reverse"><path d="M0 1 L10 5 L0 9 z" fill="var(--c2)"/></marker>
</defs>
<line x1="12" y1="86" x2="40" y2="86" class="opt-edge" marker-end="url(#opt1-arr)"/>
<line x1="202" y1="86" x2="278" y2="86" class="opt-edge" marker-end="url(#opt1-arr)"/>
<rect x="220" y="68" width="40" height="17" rx="3" class="opt-bg"/>
<text x="240" y="81" text-anchor="middle" class="opt-c">顺序</text>
<line x1="398" y1="138" x2="398" y2="196" class="opt-edge" marker-end="url(#opt1-arr)"/>
<rect x="352" y="156" width="38" height="17" rx="3" class="opt-bg"/>
<text x="371" y="169" text-anchor="middle" class="opt-c">假</text>
<path d="M 280,238 L 236,238 Q 222,238 222,224 L 222,126 Q 222,114 236,114 L 278,114" class="opt-edge-1" marker-end="url(#opt1-arr1)"/>
<rect x="190" y="164" width="66" height="18" rx="3" class="opt-bg"/>
<text x="223" y="177" text-anchor="middle" class="opt-t1">循环回边</text>
<line x1="516" y1="86" x2="594" y2="86" class="opt-edge-2" marker-end="url(#opt1-arr2)"/>
<rect x="526" y="65" width="58" height="18" rx="3" class="opt-bg"/>
<text x="555" y="78" text-anchor="middle" class="opt-t2">真 B≥C</text>
<rect x="42" y="34" width="160" height="104" class="opt-blk"/>
<line x1="42" y1="59" x2="202" y2="59" class="opt-hl"/>
<text x="54" y="51" class="opt-t">B₁（入口：(1)）</text>
<text x="54" y="81" class="opt-c mono">(1) read C</text>
<text x="54" y="102" class="opt-c mono">(2) A := 0</text>
<text x="54" y="123" class="opt-c mono">(3) B := 1</text>
<rect x="280" y="34" width="236" height="104" class="opt-blk-1"/>
<line x1="280" y1="59" x2="516" y2="59" class="opt-hl"/>
<text x="292" y="51" class="opt-t1">B₂（入口：(4)，循环头）</text>
<text x="292" y="84" class="opt-c mono">(4) A := A + B</text>
<text x="292" y="110" class="opt-c mono">(5) if B&gt;=C goto (8)</text>
<rect x="280" y="198" width="236" height="84" class="opt-blk-1"/>
<line x1="280" y1="223" x2="516" y2="223" class="opt-hl"/>
<text x="292" y="215" class="opt-t1">B₃（入口：(6)，跳后）</text>
<text x="292" y="246" class="opt-c mono">(6) B := B + 1</text>
<text x="292" y="268" class="opt-c mono">(7) goto (4)</text>
<rect x="596" y="42" width="166" height="92" class="opt-blk-a"/>
<line x1="596" y1="67" x2="762" y2="67" class="opt-hl"/>
<text x="608" y="59" class="opt-ta">B₄（入口：(8)，出口）</text>
<text x="608" y="92" class="opt-c mono">(8) write A</text>
<text x="608" y="116" class="opt-c mono">(9) halt</text>
<rect x="556" y="208" width="206" height="54" rx="6" fill="var(--surface)" stroke="var(--border)"/>
<text x="659" y="231" text-anchor="middle" class="opt-t2">易错提醒</text>
<text x="659" y="250" text-anchor="middle" class="opt-cd">B₃ 末尾无条件 goto (4)</text>
<line x1="16" y1="296" x2="764" y2="296" stroke="var(--border)" stroke-width="1"/>
<text x="390" y="311" text-anchor="middle" class="opt-cd">因此 B₃ 与 B₄ 之间没有连边；顺序流只从 B₂ 条件为真跳往 B₄</text>
</svg>
</div>
</figure>

*(对应的四元式表达：`(read, _, _, C)`、`(:=, 0, _, A)`、`(:=, 1, _, B)`、`(+, A, B, A)`、`(j>=, B, C, (8))`、`(+, B, 1, B)`、`(j, _, _, (4))`、`(write, _, _, A)`、`(halt, _, _, _)`。)*

## 2 四元式速览与基本块 DAG 局部优化

### 2.1 四元式与三地址码一一对应

四元式就是把一条三地址指令拆进 **4 个固定格子**，用不到的位置填下划线 `_`：

$$
(\ \text{运算符},\quad \text{左操作数},\quad \text{右操作数},\quad \text{结果}\ )
$$

| 三地址码 | 对应四元式 | 含义 |
| :--- | :--- | :--- |
| `D := A + C` | `(+, A, C, D)` | `A + C` 存入 `D` |
| `M := L` | `(:=, L, _, M)` | 直接赋值（右操作数空缺填 `_`） |
| `if B >= C goto (8)` | `(j>=, B, C, (8))` | 条件跳转 |
| `goto (4)` | `(j, _, _, (4))` | 无条件跳转 |

> **考场提醒**：题目明确要求“写出优化后的**四元式序列**”时，**必须写成 `(+, A, C, D)` 格式**，不要只写 `D := A + C`。

### 2.2 画 DAG 的 4 条死规矩

从上往下逐句扫描基本块：

1. **变量初值与常量**：第一次作为右部操作数出现时，建**底部叶节点**（标下标 `₀`，如 `B₀`、`C₀`；常量直接写 `2`、`3`）。**底部叶节点永远不删。**
2. **运算句 `X := Y op Z`**：
   - **常数合并（常量折叠）**：若 `Y`、`Z` 都是已知常数（如 `B=3` 遇到 `K := B * 5`），直接算出 `15` 建常数叶子贴 `K`；
   - **查重合并**：若图里已有“同运算符 `op`、同左/右孩子节点”的圆圈，**不建新节点**，直接把 `X` 贴上去（删除公共子表达式）；
   - **否则新建**：画一个 `op` 圆圈分别连向 `Y`、`Z` 所在节点，贴上 `X`。
3. **纯拷贝句 `X := Y`**：**不建新节点**，直接把 `X` 贴到 `Y` 所在的节点旁。
4. **变量被覆盖**：若 `X` 之前已贴在别的**内部节点**上，把旧节点上的 `X` 划掉，只保留新节点上的 `X`。

### 2.3 按活跃变量还原四元式（3 步口诀）

1. **标终点**：圈出所有“在基本块后面要被引用（活跃）”的变量所在节点；
2. **往下溯源，其余全删**：顺着箭头向下标记所有被依赖到的节点，未标记的死支路全部删光；
3. **从下往上写四元式**：按“孩子先算、父亲后算”输出；同一节点挂多个变量时**优先选活跃变量作结果名**；同一节点若有 $\ge 2$ 个活跃变量（如 `L, M`），最后补一句 `(:=, L, _, M)`。

### 2.4 母题 2：随堂题 P8 / 复习 PPT P27（基本块 `B1`）

原基本块 **`B1`**（共 9 句）：`A:=B*C`、`D:=B/C`、`E:=A+D`、`F:=E*2`、`G:=B*C`、`H:=G*G`、`F:=H*G`、`L:=F`、`M:=L`。

| 序号 | 原语句 | DAG 构造动作 |
| :---: | :--- | :--- |
| 1 | `A := B * C` | 建叶子 `B₀, C₀`；建 `n1(*)` 连 `B₀, C₀`，贴 **`A`** |
| 2 | `D := B / C` | 复用 `B₀, C₀`；建 `n2(/)` 连 `B₀, C₀`，贴 **`D`** |
| 3 | `E := A + D` | 建 `n3(+)` 连 `n1, n2`，贴 **`E`** |
| 4 | `F := E * 2` | 建叶子 `2`；建 `n4(*)` 连 `n3, 2`，贴 **`F`** |
| 5 | `G := B * C` | **命中 `n1`**（公共子表达式），贴 **`G`**（`n1: A, G`） |
| 6 | `H := G * G` | 建 `n5(*)`，两条边均连 `n1`，贴 **`H`** |
| 7 | `F := H * G` | 建 `n6(*)` 连 `n5, n1` 贴 **`F`**；**划掉 `n4` 上的旧 `F`** |
| 8 | `L := F` | 纯拷贝，把 **`L`** 贴到 `n6`（`n6: F, L`） |
| 9 | `M := L` | 纯拷贝，把 **`M`** 贴到 `n6`（`n6: F, L, M`） |

<figure class="cp-card">
<figcaption class="cp-card-head"><span class="cp-card-title">图 7-2：基本块 B1 的 DAG 局部优化图</span><span class="cp-card-sub">蓝色实线 = 活跃计算链 n1 → n5 → n6；灰虚线 = 死代码支路全部删去</span></figcaption>
<div class="cp-scroll">
<svg viewBox="0 0 780 308" class="cp-svg" role="img" aria-label="随堂题 P8 基本块 B1 的 DAG 图">
<line x1="410" y1="208" x2="180" y2="266" class="opt-edge-d"/>
<line x1="412" y1="214" x2="318" y2="261" class="opt-edge-d"/>
<line x1="321" y1="130" x2="181" y2="194" class="opt-edge-d"/>
<line x1="355" y1="135" x2="416" y2="186" class="opt-edge-d"/>
<line x1="414" y1="59" x2="355" y2="105" class="opt-edge-d"/>
<line x1="442" y1="62" x2="578" y2="257" class="opt-edge-d"/>
<line x1="160" y1="224" x2="160" y2="252" class="opt-edge-1"/>
<line x1="176" y1="217" x2="282" y2="263" class="opt-edge-1"/>
<path d="M 145,137 Q 120,161 145,185" class="opt-edge-1"/>
<path d="M 175,137 Q 200,161 175,185" class="opt-edge-1"/>
<line x1="160" y1="66" x2="160" y2="98" class="opt-edge-1"/>
<path d="M 140,56 C 72,88 72,168 140,192" class="opt-edge-1"/>
<circle cx="160" cy="272" r="20" class="opt-n-leaf"/>
<text x="160" y="277" text-anchor="middle" class="opt-op mono">B₀</text>
<circle cx="300" cy="272" r="20" class="opt-n-leaf"/>
<text x="300" y="277" text-anchor="middle" class="opt-op mono">C₀</text>
<circle cx="590" cy="272" r="19" class="opt-n-dead"/>
<text x="590" y="277" text-anchor="middle" class="opt-op-d mono">2</text>
<circle cx="160" cy="202" r="22" class="opt-n-live"/>
<text x="160" y="208" text-anchor="middle" class="opt-op mono">*</text>
<text x="192" y="207" class="opt-t1 mono">A, G (活跃)</text>
<circle cx="430" cy="202" r="21" class="opt-n-dead"/>
<text x="430" y="208" text-anchor="middle" class="opt-op-d mono">/</text>
<text x="458" y="207" class="opt-cd mono">D (死)</text>
<circle cx="340" cy="120" r="21" class="opt-n-dead"/>
<text x="340" y="126" text-anchor="middle" class="opt-op-d mono">+</text>
<text x="368" y="125" class="opt-cd mono">E (死)</text>
<circle cx="430" cy="44" r="21" class="opt-n-dead"/>
<text x="430" y="50" text-anchor="middle" class="opt-op-d mono">*</text>
<text x="458" y="49" class="opt-del mono">F (已覆盖)</text>
<circle cx="160" cy="120" r="22" class="opt-n-live"/>
<text x="160" y="126" text-anchor="middle" class="opt-op mono">*</text>
<text x="192" y="125" class="opt-t1 mono">H</text>
<circle cx="160" cy="44" r="22" class="opt-n-live"/>
<text x="160" y="50" text-anchor="middle" class="opt-op mono">*</text>
<text x="192" y="49" class="opt-t1 mono">F, L, M (活跃)</text>
<rect x="546" y="76" width="218" height="148" rx="8" fill="var(--surface)" stroke="var(--border)"/>
<text x="560" y="99" class="opt-t1">优化后四元式（原 9 句）</text>
<line x1="546" y1="108" x2="764" y2="108" stroke="var(--border)" stroke-width="1"/>
<text x="560" y="129" class="opt-c mono">① G, L, M 活跃 (4句):</text>
<text x="560" y="148" class="opt-cd mono">(*,B,C,G) (*,G,G,H)</text>
<text x="560" y="166" class="opt-cd mono">(*,H,G,L) (:=,L,_,M)</text>
<text x="560" y="188" class="opt-c mono">② 仅 L 活跃 (3句):</text>
<text x="560" y="207" class="opt-cd mono">(*,B,C,G) (*,G,G,H) (*,H,G,L)</text>
</svg>
</div>
</figure>

**优化后四元式序列**：

- **（1）`G、L、M` 活跃（9 句 $\to$ 4 句）**：`(*, B, C, G)`、`(*, G, G, H)`、`(*, H, G, L)`、`(:=, L, _, M)`
- **（2）仅 `L` 活跃（9 句 $\to$ 3 句）**：`(*, B, C, G)`、`(*, G, G, H)`、`(*, H, G, L)`

### 2.5 母题 3：复习 PPT P27（基本块 `B2`，含常数合并）

原基本块 **`B2`**（共 11 句）：`B:=3`、`D:=A+C`、`E:=A*C`、`F:=D+E`、`G:=B*F`、`H:=A+C`、`I:=A*C`、`J:=H+I`、`K:=B*5`、`L:=K+J`、`M:=L`。

| 序号 | 原语句 | DAG 构造动作 |
| :---: | :--- | :--- |
| 1 | `B := 3` | 建常数叶子 **`3`**，贴 `B` |
| 2 | `D := A + C` | 建叶子 `A₀, C₀`；建 `n1(+)` 连 `A₀, C₀`，贴 `D` |
| 3 | `E := A * C` | 建 `n2(*)` 连 `A₀, C₀`，贴 `E` |
| 4 | `F := D + E` | 建 `n3(+)` 连 `n1, n2`，贴 `F` |
| 5 | `G := B * F` | 建 `n4(*)` 连 `3, n3`，贴 `G` |
| 6 | `H := A + C` | **命中 `n1`**，直接贴 `H`（`D, H`） |
| 7 | `I := A * C` | **命中 `n2`**，直接贴 `I`（`E, I`） |
| 8 | `J := H + I` | **命中 `n3`**，直接贴 `J`（`F, J`） |
| 9 | `K := B * 5` | **常数合并** `3 × 5 = 15`，建常数叶子 **`15`** 贴 `K` |
| 10 | `L := K + J` | 建 `n5(+)` 连 `15, n3`，贴 `L` |
| 11 | `M := L` | 纯拷贝，把 `M` 贴到 `n5`（`L, M`） |

<figure class="cp-card">
<figcaption class="cp-card-head"><span class="cp-card-title">图 7-3：基本块 B2 的 DAG 局部优化图</span><span class="cp-card-sub">合并重复 H/I/J + 常数折叠 K = 3 × 5 = 15</span></figcaption>
<div class="cp-scroll">
<svg viewBox="0 0 780 308" class="cp-svg" role="img" aria-label="复习 PPT P27 基本块 B2 的 DAG 图">
<path d="M 160,62 C 110,118 96,192 96,240" class="opt-edge-1"/>
<line x1="191" y1="62" x2="253" y2="106" class="opt-edge-1"/>
<line x1="349" y1="62" x2="287" y2="106" class="opt-edge-1"/>
<path d="M 380,62 C 430,118 444,192 444,240" class="opt-edge-1"/>
<line x1="255" y1="135" x2="220" y2="173" class="opt-edge-1"/>
<line x1="285" y1="135" x2="320" y2="173" class="opt-edge-1"/>
<line x1="206" y1="211" x2="206" y2="240" class="opt-edge-1"/>
<line x1="222" y1="203" x2="318" y2="248" class="opt-edge-1"/>
<line x1="318" y1="203" x2="222" y2="248" class="opt-edge-1"/>
<line x1="334" y1="211" x2="334" y2="240" class="opt-edge-1"/>
<circle cx="96" cy="260" r="20" class="opt-n-leaf"/>
<text x="96" y="265" text-anchor="middle" class="opt-op mono">3</text>
<text x="96" y="294" text-anchor="middle" class="opt-cd mono">B（仅①保留）</text>
<circle cx="206" cy="260" r="20" class="opt-n-leaf"/>
<text x="206" y="265" text-anchor="middle" class="opt-op mono">A₀</text>
<circle cx="334" cy="260" r="20" class="opt-n-leaf"/>
<text x="334" y="265" text-anchor="middle" class="opt-op mono">C₀</text>
<circle cx="444" cy="260" r="20" class="opt-n-leaf"/>
<text x="444" y="265" text-anchor="middle" class="opt-op mono">15</text>
<text x="444" y="294" text-anchor="middle" class="opt-t2 mono">K (3×5 折叠)</text>
<circle cx="206" cy="190" r="21" class="opt-n-live"/>
<text x="206" y="196" text-anchor="middle" class="opt-op mono">+</text>
<text x="176" y="195" text-anchor="end" class="opt-t1 mono">D, H</text>
<circle cx="334" cy="190" r="21" class="opt-n-live"/>
<text x="334" y="196" text-anchor="middle" class="opt-op mono">*</text>
<text x="364" y="195" class="opt-t1 mono">E, I</text>
<circle cx="270" cy="120" r="21" class="opt-n-live"/>
<text x="270" y="126" text-anchor="middle" class="opt-op mono">+</text>
<text x="299" y="125" class="opt-t1 mono">F, J</text>
<circle cx="176" cy="48" r="21" class="opt-n-live"/>
<text x="176" y="54" text-anchor="middle" class="opt-op mono">*</text>
<text x="147" y="52" text-anchor="end" class="opt-t1 mono">G（仅①活跃）</text>
<circle cx="364" cy="48" r="21" class="opt-n-live"/>
<text x="364" y="54" text-anchor="middle" class="opt-op mono">+</text>
<text x="394" y="52" class="opt-t1 mono">L, M (活跃)</text>
<rect x="528" y="34" width="236" height="224" rx="8" fill="var(--surface)" stroke="var(--border)"/>
<text x="542" y="57" class="opt-t1">① G, L, M 活跃（6 句）</text>
<text x="542" y="78" class="opt-c mono">(+, A, C, D)   (*, A, C, E)</text>
<text x="542" y="98" class="opt-c mono">(+, D, E, F)   (*, 3, F, G)</text>
<text x="542" y="118" class="opt-c mono">(+, 15, F, L)  (:=, L, _, M)</text>
<line x1="528" y1="138" x2="764" y2="138" stroke="var(--border)" stroke-width="1"/>
<text x="542" y="162" class="opt-t2">② 仅 L 活跃（4 句）</text>
<text x="542" y="184" class="opt-c mono">(+, A, C, D)   (*, A, C, E)</text>
<text x="542" y="204" class="opt-c mono">(+, D, E, F)   (+, 15, F, L)</text>
<text x="542" y="234" class="opt-cd">✓ 删去死节点 G 及拷贝 M := L</text>
</svg>
</div>
</figure>

**优化后四元式序列对照**：

- **（1）`G、L、M` 活跃（11 句 $\to$ 6 句）**：`(+, A, C, D)`、`(*, A, C, E)`、`(+, D, E, F)`、`(*, 3, F, G)`、`(+, 15, F, L)`、`(:=, L, _, M)`
- **（2）仅 `L` 活跃（11 句 $\to$ 4 句）**：`(+, A, C, D)`、`(*, A, C, E)`、`(+, D, E, F)`、`(+, 15, F, L)`

## 3 循环优化 4 步流程（复习 PPT P28 完整精讲）

> **原题**：给出流图 `B1` (`(1) I=1`)、`B2` (`(2) if I>10 goto (15)`)、`B3` (`(3)~(14)`) 的优化后结果（原 `(9) t7` 即 `(11)` 引用的 `T7`）。

<figure class="cp-card">
<figcaption class="cp-card-head"><span class="cp-card-title">图 7-4：复习 PPT P28 循环优化前后流图对比</span><span class="cp-card-sub">左侧标注删除/外提/削弱位置；右侧为标准 3 步优化结果（括号注删 I 版）</span></figcaption>
<div class="cp-scroll">
<svg viewBox="0 0 800 356" class="cp-svg" role="img" aria-label="复习 PPT P28 循环优化前后流图对比">
<defs>
<marker id="opt4-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto-start-reverse"><path d="M0 1 L10 5 L0 9 z" fill="var(--fg)"/></marker>
<marker id="opt4-arr1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto-start-reverse"><path d="M0 1 L10 5 L0 9 z" fill="var(--c1)"/></marker>
</defs>
<text x="195" y="18" text-anchor="middle" class="opt-t">优化前原流图（共 14 句）</text>
<line x1="185" y1="26" x2="185" y2="39" class="opt-edge" marker-end="url(#opt4-arr)"/>
<line x1="185" y1="71" x2="185" y2="88" class="opt-edge" marker-end="url(#opt4-arr)"/>
<line x1="185" y1="120" x2="185" y2="136" class="opt-edge" marker-end="url(#opt4-arr)"/>
<path d="M 185,326 L 185,338 L 42,338 L 42,80 L 183,80" class="opt-edge" marker-end="url(#opt4-arr)"/>
<path d="M 304,104 L 348,104 L 348,338 L 220,338 L 220,349" class="opt-edge" marker-end="url(#opt4-arr)"/>
<rect x="66" y="40" width="238" height="31" class="opt-blk"/>
<text x="80" y="60" class="opt-c mono">(1) I = 1</text>
<text x="312" y="60" class="opt-t">B1</text>
<rect x="66" y="89" width="238" height="31" class="opt-blk"/>
<text x="80" y="109" class="opt-c mono">(2) if I&gt;10 goto (15)</text>
<text x="312" y="99" class="opt-t">B2</text>
<rect x="66" y="137" width="238" height="189" class="opt-blk"/>
<text x="312" y="156" class="opt-t">B3</text>
<text x="78" y="155" class="opt-inv mono">(3)  T1 = 2*J          ← 外提</text>
<text x="78" y="170" class="opt-str mono">(4)  T2 = 10*I         ← 削弱</text>
<text x="78" y="185" class="opt-c mono">(5)  T3 = T2+T1</text>
<text x="78" y="200" class="opt-inv mono">(6)  T4 = addr(A)-11   ← 外提</text>
<text x="78" y="215" class="opt-del mono">(7)  T5 = 2*J</text>
<text x="78" y="230" class="opt-del mono">(8)  T6 = 10*I</text>
<text x="78" y="245" class="opt-del mono">(9)  t7 = T6+T5</text>
<text x="78" y="260" class="opt-del mono">(10) T8 = addr(A)-11</text>
<text x="78" y="275" class="opt-c mono">(11) T9 = T8[T7] → T4[T3]</text>
<text x="78" y="290" class="opt-c mono">(12) T4[T3] = T9+1</text>
<text x="78" y="305" class="opt-c mono">(13) I = I+1</text>
<text x="78" y="320" class="opt-c mono">(14) GOTO B2</text>
<line x1="364" y1="184" x2="404" y2="184" class="opt-edge-1" marker-end="url(#opt4-arr1)"/>
<text x="384" y="175" text-anchor="middle" class="opt-t1">优化</text>
<text x="595" y="18" text-anchor="middle" class="opt-t1">优化后流图（保留 I：11 句 / 删 I：9 句）</text>
<line x1="585" y1="26" x2="585" y2="39" class="opt-edge-1" marker-end="url(#opt4-arr1)"/>
<line x1="585" y1="118" x2="585" y2="136" class="opt-edge-1" marker-end="url(#opt4-arr1)"/>
<line x1="585" y1="168" x2="585" y2="186" class="opt-edge-1" marker-end="url(#opt4-arr1)"/>
<path d="M 585,302 L 585,326 L 438,326 L 438,128 L 583,128" class="opt-edge-1" marker-end="url(#opt4-arr1)"/>
<path d="M 712,152 L 758,152 L 758,326 L 620,326 L 620,348" class="opt-edge-1" marker-end="url(#opt4-arr1)"/>
<rect x="462" y="40" width="250" height="78" class="opt-blk-1"/>
<text x="720" y="60" class="opt-t1">B1</text>
<text x="476" y="58" class="opt-cd mono">(I = 1)        ← 删I版省略</text>
<text x="476" y="75" class="opt-inv mono">T1 = 2 * J     ← 外提</text>
<text x="476" y="92" class="opt-inv mono">T4 = addr(A)-11← 外提</text>
<text x="476" y="109" class="opt-str mono">T2 = 10        ← 初值 10×1</text>
<rect x="462" y="137" width="250" height="31" class="opt-blk-1"/>
<text x="476" y="157" class="opt-c mono">if T2 &gt; 100 goto (15)</text>
<text x="720" y="149" class="opt-t1">B2</text>
<rect x="462" y="187" width="250" height="115" class="opt-blk-1"/>
<text x="720" y="206" class="opt-t1">B3</text>
<text x="476" y="210" class="opt-c mono">T3 = T2 + T1</text>
<text x="476" y="229" class="opt-c mono">T9 = T4[T3]</text>
<text x="476" y="248" class="opt-c mono">T4[T3] = T9 + 1</text>
<text x="476" y="267" class="opt-str mono">T2 = T2 + 10   ← 乘变加</text>
<text x="476" y="286" class="opt-c mono">GOTO B2</text>
<text x="24" y="352" class="opt-cd">注：若循环外仍需使用 I，则保留 B1 的 I=1、B2 的 if I&gt;10 goto (15) 及 B3 的 I=I+1</text>
</svg>
</div>
</figure>

**4 步标准解答**：

1. **删除 `B3` 内的局部公共子表达式**：删除重复的 `(7) T5=2*J`、`(8) T6=10*I`、`(9) t7=T6+T5`、`(10) T8=addr(A)-11`，把 `(11) T9=T8[T7]` 改写为 **`T9 = T4[T3]`**。
2. **循环不变代码外提**：循环体内仅 `I` 改变，`J` 与 `addr(A)` 始终不变，故把 **`T1 = 2 * J`** 和 **`T4 = addr(A) - 11`** 提到前置块 **`B1`** 中只算 1 次。
3. **强度削弱（乘变加）**：`I` 每轮 `+1`，则 `T2 = 10 * I` 每轮 `+10`。在 `B1` 补初值 **`T2 = 10`**，将 `B3` 中的 `T2 = 10 * I` 删掉并在末尾改写为 **`T2 = T2 + 10`**。
4. **删除基本归纳变量 `I`**：若循环外不再使用 `I`，`if I > 10 goto (15)` 等价替换为 **`if T2 > 100 goto (15)`**，并删去 `I = 1` 与 `I = I + 1`（原 14 句 $\to$ **9 句**，循环内零乘法）。答题时建议补一句备注：“*若循环外仍引用 `I`，则保留 `I = 1`、`if I > 10 goto (15)` 和 `I = I + 1`*”。

## 4 考场防错红线清单

1. **无条件跳转不顺滑掉下**：基本块以无条件 `goto` 结尾时，**绝不要**往物理上的下一块画顺序边。
2. **DAG 叶节点永不删**：只有内部节点上的变量名被重新赋值时才划掉旧名，底部初值叶子（如 `B₀`、`C₀`）不能删。
3. **分清四元式与三地址码**：题面写“优化后的四元式序列”时，务必写成 `(+, A, C, D)` / `(:=, L, _, M)` 格式。
4. **多活跃变量落同节点**：若一个保留节点上同时挂着 2 个活跃变量（如 `L, M`），必须补写拷贝句 `(:=, L, _, M)`。
5. **别漏常数折叠**：前文给变量赋常数（如 `B := 3`）后，遇到 `K := B * 5` 直接折叠成常量叶子 `15`。
6. **强度削弱成对出现**：循环内把乘法 `T2 = 10 * I` 改成 `T2 = T2 + 10` 时，**千万别忘了在 `B1` 里补上初值 `T2 = 10`**。
