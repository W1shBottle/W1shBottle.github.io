---
title: "cumt软件工程期末考速通笔记｜全考点例题与手绘规范"
description: "面向闭卷画图大题的软件工程期末考前速览：覆盖分层 DFD 与 SC 图、UML 用例图、用例规约、类图、顺序图、状态图及等价类划分，配 10 张适配明暗主题的标准手绘矢量图与考场作战清单。"
date: 2026-12-28T22:00:00+08:00
lastmod: 2026-12-29T12:42:00+08:00
draft: false
tags: ["CUMT", "软件工程", "期末复习", "速通笔记"]
learning_series: "cumt-software-engineering-final"
series_title: "cumt软件工程期末考速通笔记"
---

<style>
.se-card {
--background: #fffdfa;
--card: #f6f3ee;
--card-border: #e5e0d9;
--foreground: #34363b;
--muted-foreground: #6f7077;
--primary: #5a6590;
--accent: #c96a4b;
--chart-1: #4f6d9a;
--chart-2: #c96a4b;
--chart-3: #2f7d6d;
margin: 1.4rem 0;
padding: 0.9rem 1rem 0.85rem;
border: 1px solid var(--card-border);
border-radius: 10px;
background: var(--background);
color: var(--foreground);
}
[data-theme=dark] .se-card {
--background: #1e1e1e;
--card: #282826;
--card-border: rgba(255, 255, 255, 0.12);
--foreground: #e2e1dc;
--muted-foreground: #a6a59e;
--primary: #f6a064;
--accent: #82b4e8;
--chart-1: #82b4e8;
--chart-2: #f6a064;
--chart-3: #9fc0a4;
}
.se-card-title {
display: flex;
flex-wrap: wrap;
justify-content: space-between;
align-items: baseline;
gap: 0.35rem 0.9rem;
padding-bottom: 0.5rem;
margin-bottom: 0.65rem;
border-bottom: 1px solid var(--card-border);
font-size: 0.88rem;
line-height: 1.45;
}
.se-card-name {
font-weight: 700;
color: var(--foreground);
}
.se-card-sub {
font-size: 0.78rem;
font-weight: 400;
color: var(--muted-foreground);
}
.se-card-scroll {
width: 100%;
overflow-x: auto;
-webkit-overflow-scrolling: touch;
}
.se-svg {
width: 100%;
min-width: 640px;
height: auto;
display: block;
}
.se-svg text {
font-family: "PingFang SC", "Microsoft YaHei", "Noto Sans SC", system-ui, -apple-system, sans-serif;
}
.se-check {
list-style: none;
padding-left: 0;
}
.se-check li {
padding: 0.35rem 0;
border-bottom: 1px dashed var(--line, #e5e0d9);
}
.se-check li:last-child {
border-bottom: none;
}
@media (max-width: 640px) {
.se-card {
padding: 0.7rem 0.7rem 0.65rem;
}
.se-svg {
min-width: 600px;
}
}
.wrap-dfd .lbl-bg { fill: var(--background); fill-opacity: 0.94; }
.wrap-dfd .flow { fill: none; stroke: var(--foreground); stroke-width: 1.5; stroke-linecap: round; stroke-linejoin: round; }
.wrap-dfd .flow-in { stroke: var(--chart-1, var(--primary)); }
.wrap-dfd .flow-out { stroke: var(--chart-2, var(--accent)); }
.wrap-dfd .flow-store { stroke: var(--muted-foreground); }
.wrap-dfd .entity { fill: var(--card); stroke: var(--foreground); stroke-width: 1.65; }
.wrap-dfd .proc { fill: var(--card); stroke: var(--primary); stroke-width: 1.9; }
.wrap-dfd .store-bg { fill: var(--card); }
.wrap-dfd .store-ln { stroke: var(--foreground); stroke-width: 1.65; stroke-linecap: round; }
.wrap-dfd .txt-lbl { font-size: 12px; fill: var(--foreground); font-weight: 500; }
.wrap-dfd .txt-title { font-size: 13.5px; fill: var(--foreground); font-weight: 600; }
.wrap-dfd .txt-num { font-size: 13px; fill: var(--primary); font-weight: 700; }
.wrap-uc .uc-bg { fill: var(--background); fill-opacity: 0.94; }
.wrap-uc .uc-actor-line { stroke: var(--foreground); stroke-width: 1.65; stroke-linecap: round; stroke-linejoin: round; fill: none; }
.wrap-uc .uc-actor-head { fill: var(--card); stroke: var(--foreground); stroke-width: 1.65; }
.wrap-uc .uc-ellipse { fill: var(--card); stroke: var(--primary); stroke-width: 1.6; }
.wrap-uc .uc-assoc { stroke: var(--foreground); stroke-width: 1.4; fill: none; }
.wrap-uc .uc-gen { stroke: var(--foreground); stroke-width: 1.5; fill: none; }
.wrap-uc .uc-inc { stroke: var(--chart-1, var(--primary)); stroke-width: 1.5; stroke-dasharray: 5 4; fill: none; }
.wrap-uc .uc-ext { stroke: var(--chart-2, var(--accent)); stroke-width: 1.5; stroke-dasharray: 5 4; fill: none; }
.wrap-uc .uc-text { font-size: 12px; fill: var(--foreground); font-weight: 500; }
.wrap-uc .uc-title { font-size: 14px; fill: var(--foreground); font-weight: 600; }
.wrap-uc .uc-inc-t { font-size: 12px; fill: var(--chart-1, var(--primary)); font-weight: 600; }
.wrap-uc .uc-ext-t { font-size: 12px; fill: var(--chart-2, var(--accent)); font-weight: 600; }
.wrap-cls1 .cls-box { fill: var(--card); stroke: var(--foreground); stroke-width: 1.55; }
.wrap-cls1 .cls-head { fill: var(--primary); fill-opacity: 0.12; }
.wrap-cls1 .cls-sep { stroke: var(--foreground); stroke-width: 1.2; }
.wrap-cls1 .cls-name { font-size: 13.5px; fill: var(--foreground); font-weight: 700; }
.wrap-cls1 .cls-item { font-size: 12px; fill: var(--foreground); font-weight: 400; }
.wrap-cls1 .rel-line { stroke: var(--foreground); stroke-width: 1.55; fill: none; }
.wrap-cls1 .rel-dep { stroke: var(--chart-1, var(--primary)); stroke-width: 1.55; stroke-dasharray: 5 4; fill: none; }
.wrap-cls1 .rel-lbl { font-size: 12px; fill: var(--muted-foreground); font-weight: 500; }
.wrap-cls1 .rel-mult { font-size: 12px; fill: var(--primary); font-weight: 700; }
.wrap-cls1 .lbl-bg { fill: var(--background); fill-opacity: 0.92; }
.wrap-cls2 .cls-box { fill: var(--card); stroke: var(--foreground); stroke-width: 1.5; }
.wrap-cls2 .cls-head { fill: var(--primary); fill-opacity: 0.12; }
.wrap-cls2 .cls-sep { stroke: var(--foreground); stroke-width: 1.15; }
.wrap-cls2 .cls-name { font-size: 13px; fill: var(--foreground); font-weight: 700; }
.wrap-cls2 .cls-item { font-size: 12px; fill: var(--foreground); font-weight: 400; }
.wrap-cls2 .rel-line { stroke: var(--foreground); stroke-width: 1.5; fill: none; }
.wrap-cls2 .rel-dep { stroke: var(--chart-1, var(--primary)); stroke-width: 1.55; stroke-dasharray: 5 4; fill: none; }
.wrap-cls2 .rel-lbl { font-size: 12px; fill: var(--muted-foreground); font-weight: 500; }
.wrap-cls2 .rel-mult { font-size: 12px; fill: var(--primary); font-weight: 700; }
.wrap-cls2 .lbl-bg { fill: var(--background); fill-opacity: 0.92; }
.wrap-seq1 .sq-obj { fill: var(--card); stroke: var(--foreground); stroke-width: 1.55; }
.wrap-seq1 .sq-obj-t { font-size: 13px; fill: var(--foreground); font-weight: 600; text-decoration: underline; }
.wrap-seq1 .sq-actor-l { stroke: var(--foreground); stroke-width: 1.6; stroke-linecap: round; fill: none; }
.wrap-seq1 .sq-life { stroke: var(--muted-foreground); stroke-width: 1.3; stroke-dasharray: 5 4; }
.wrap-seq1 .sq-act { fill: var(--card); stroke: var(--primary); stroke-width: 1.4; }
.wrap-seq1 .sq-call { stroke: var(--foreground); stroke-width: 1.5; fill: none; }
.wrap-seq1 .sq-ret { stroke: var(--chart-1, var(--primary)); stroke-width: 1.5; stroke-dasharray: 5 4; fill: none; }
.wrap-seq1 .sq-msg { font-size: 12px; fill: var(--foreground); font-weight: 500; }
.wrap-seq1 .sq-ret-t { font-size: 12px; fill: var(--chart-1, var(--primary)); font-weight: 500; }
.wrap-seq1 .sq-frag { fill: none; stroke: var(--foreground); stroke-width: 1.35; }
.wrap-seq1 .sq-badge { fill: var(--card); stroke: var(--foreground); stroke-width: 1.35; }
.wrap-seq1 .sq-cond { font-size: 12px; fill: var(--chart-2, var(--accent)); font-weight: 600; }
.wrap-seq1 .sq-lbl-bg { fill: var(--background); fill-opacity: 0.92; }
.wrap-seq2 .sq-obj { fill: var(--card); stroke: var(--foreground); stroke-width: 1.5; }
.wrap-seq2 .sq-obj-t { font-size: 13px; fill: var(--foreground); font-weight: 600; text-decoration: underline; }
.wrap-seq2 .sq-actor-l { stroke: var(--foreground); stroke-width: 1.6; stroke-linecap: round; fill: none; }
.wrap-seq2 .sq-life { stroke: var(--muted-foreground); stroke-width: 1.25; stroke-dasharray: 5 4; }
.wrap-seq2 .sq-act { fill: var(--card); stroke: var(--primary); stroke-width: 1.35; }
.wrap-seq2 .sq-call { stroke: var(--foreground); stroke-width: 1.45; fill: none; }
.wrap-seq2 .sq-ret { stroke: var(--chart-1, var(--primary)); stroke-width: 1.45; stroke-dasharray: 5 4; fill: none; }
.wrap-seq2 .sq-msg { font-size: 12px; fill: var(--foreground); font-weight: 500; }
.wrap-seq2 .sq-ret-t { font-size: 12px; fill: var(--chart-1, var(--primary)); font-weight: 500; }
.wrap-seq2 .sq-lbl-bg { fill: var(--background); fill-opacity: 0.94; }
.wrap-st .st-box { fill: var(--card); stroke: var(--primary); stroke-width: 1.75; }
.wrap-st .st-end-box { fill: var(--card); stroke: var(--muted-foreground); stroke-width: 1.6; }
.wrap-st .st-name { font-size: 13.5px; fill: var(--foreground); font-weight: 600; }
.wrap-st .st-arrow { fill: none; stroke: var(--foreground); stroke-width: 1.5; stroke-linecap: round; stroke-linejoin: round; }
.wrap-st .st-evt { font-size: 12px; fill: var(--foreground); font-weight: 500; }
.wrap-st .st-act { font-size: 12px; fill: var(--chart-1, var(--primary)); font-weight: 500; }
</style>

> **适用范围声明**：本文仅针对 **CUMT 软件工程 A** 的期末考试范围与题型整理；对于**软件工程 B** 的考试，本文可能仅有少量参考作用，请结合各自课程大纲与任课老师划定的重点复习。

这是一份面向 **100 分钟闭卷画图大题** 的软件工程期末考前速通手册。全篇按 **40 + 40 + 20** 的卷面结构组织，每个考点配一套完整示范例题、**适配博客明暗主题的标准手绘矢量图**（手机端支持左右滑动查看细节）和考场防零分红线。

## 零 考情总览与复习取舍

| 大题 | 分值 | 必考内容 | 评分红线与省时提示 |
| --- | :---: | --- | --- |
| 第一大题 | 40 分 | 分层 DFD 图（0/1/2 层）+ SC 图 | DFD 画成控制流直接 0 分；父子图必须 I/O 平衡；SC 图不要求画细粒度小圆圈数据流，只需与 DFD 对应 |
| 第二大题 | 40 分 | 用例图、用例编写说明、类图、顺序图、状态图 | 题干较长需先读懂业务；用例说明必含**前置条件、后置条件、基本流、备选流**；区分虚实线、空实心与箭头方向 |
| 第三大题 | 20 分 | 等价类划分（黑盒测试） | 必画两张表（等价类划分表 + 测试用例表）；有效合并覆盖，**每条无效等价类单独设计 1 条用例** |

> **直接跳过的内容**：若本期明确不考判定树/判定表、白盒测试（语句/分支/路径/条件组合覆盖）、PAD 图及过程模型，复习时无需在这些部分分散精力。

---

## 一 分层 DFD 图 + SC 图（40 分）

### 示范例题：《在线外卖点餐系统》

1. **点餐下单处理**：**顾客**提交 `点餐请求`，系统从**商家菜单表**查询商品价格与库存。若库存不足，返回 `缺货通知` 给顾客；若库存充足，则扣减库存并更新**商家菜单表**，生成 `待支付订单` 返回给顾客。顾客提交 `支付凭证` 后，系统将订单写入**订单信息表**，并向**商家**发送 `新订单通知`。
2. **备餐派单处理**：**商家**做好餐后向系统发送 `出餐通知`，系统从**订单信息表**读取待配送订单，从**骑手信息表**查询空闲骑手，将**订单信息表**状态更新为“配送中”，向**骑手**发送 `派单任务`，同时向**顾客**发送 `配送进度通知`。
3. **送达签收处理**：**骑手**送达后提交 `送达确认`，系统更新**订单信息表**为“已完成”，更新**骑手信息表**为“空闲”，并向**顾客**发送 `订单完成通知`。

<figure class="se-card wrap-dfd">
<figcaption class="se-card-title"><span class="se-card-name">图 1-1：0 层（顶层）DFD 图</span><span class="se-card-sub">只有 1 个大圆圈 + 外部实体，绝不画数据存储表</span></figcaption>
<div class="se-card-scroll">
<svg id="se0_svg-l0" viewBox="0 0 880 370" class="se-svg" role="img" aria-label="在线外卖点餐系统 0 层 DFD 图">
<defs>
<marker id="se0_a0-in" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0 1 L10 5 L0 9 z" fill="var(--chart-1, var(--primary))"/></marker>
<marker id="se0_a0-out" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0 1 L10 5 L0 9 z" fill="var(--chart-2, var(--accent))"/></marker>
</defs>
<!-- 中心系统 -->
<ellipse cx="440" cy="182" rx="102" ry="48" class="proc" />
<text x="440" y="178" text-anchor="middle" class="txt-title">在线外卖</text>
<text x="440" y="198" text-anchor="middle" class="txt-title">点餐系统</text>
<!-- 顾客（左，2进4出） -->
<rect x="28" y="164" width="80" height="36" rx="2" class="entity" />
<text x="68" y="187" text-anchor="middle" class="txt-title">顾客</text>
<path d="M 108,166 Q 230,36 394,139" class="flow flow-in" marker-end="url(#se0_a0-in)" />
<rect x="218" y="76" width="60" height="17" rx="3" class="lbl-bg" />
<text x="248" y="89" text-anchor="middle" class="txt-lbl">点餐请求</text>
<path d="M 108,174 Q 230,104 356,154" class="flow flow-in" marker-end="url(#se0_a0-in)" />
<rect x="212" y="122" width="60" height="17" rx="3" class="lbl-bg" />
<text x="242" y="135" text-anchor="middle" class="txt-lbl">支付凭证</text>
<path d="M 339,176 L 110,180" class="flow flow-out" marker-end="url(#se0_a0-out)" />
<rect x="206" y="168" width="60" height="17" rx="3" class="lbl-bg" />
<text x="236" y="181" text-anchor="middle" class="txt-lbl">缺货通知</text>
<path d="M 348,198 Q 230,224 110,186" class="flow flow-out" marker-end="url(#se0_a0-out)" />
<rect x="198" y="200" width="70" height="17" rx="3" class="lbl-bg" />
<text x="233" y="213" text-anchor="middle" class="txt-lbl">待支付订单</text>
<path d="M 364,216 Q 230,278 108,192" class="flow flow-out" marker-end="url(#se0_a0-out)" />
<rect x="192" y="236" width="84" height="17" rx="3" class="lbl-bg" />
<text x="234" y="249" text-anchor="middle" class="txt-lbl">配送进度通知</text>
<path d="M 392,226 Q 230,342 108,199" class="flow flow-out" marker-end="url(#se0_a0-out)" />
<rect x="192" y="279" width="84" height="17" rx="3" class="lbl-bg" />
<text x="234" y="292" text-anchor="middle" class="txt-lbl">订单完成通知</text>
<!-- 商家（右上，1进1出） -->
<rect x="756" y="72" width="80" height="36" rx="2" class="entity" />
<text x="796" y="95" text-anchor="middle" class="txt-title">商家</text>
<path d="M 508,145 Q 628,74 754,84" class="flow flow-out" marker-end="url(#se0_a0-out)" />
<rect x="602" y="88" width="72" height="17" rx="3" class="lbl-bg" />
<text x="638" y="101" text-anchor="middle" class="txt-lbl">新订单通知</text>
<path d="M 756,102 Q 642,148 532,162" class="flow flow-in" marker-end="url(#se0_a0-in)" />
<rect x="608" y="128" width="60" height="17" rx="3" class="lbl-bg" />
<text x="638" y="141" text-anchor="middle" class="txt-lbl">出餐通知</text>
<!-- 骑手（右下，1进1出） -->
<rect x="756" y="256" width="80" height="36" rx="2" class="entity" />
<text x="796" y="279" text-anchor="middle" class="txt-title">骑手</text>
<path d="M 532,202 Q 642,216 754,264" class="flow flow-out" marker-end="url(#se0_a0-out)" />
<rect x="608" y="218" width="60" height="17" rx="3" class="lbl-bg" />
<text x="638" y="231" text-anchor="middle" class="txt-lbl">派单任务</text>
<path d="M 756,282 Q 628,292 508,220" class="flow flow-in" marker-end="url(#se0_a0-in)" />
<rect x="608" y="264" width="60" height="17" rx="3" class="lbl-bg" />
<text x="638" y="277" text-anchor="middle" class="txt-lbl">送达确认</text>
</svg>
</div>
</figure>

<figure class="se-card wrap-dfd">
<figcaption class="se-card-title"><span class="se-card-name">图 1-2：1 层 DFD 图</span><span class="se-card-sub">顾客 2进4出 · 商家 1进1出 · 骑手 1进1出，与 0 层完全平衡</span></figcaption>
<div class="se-card-scroll">
<svg id="se1_svg-l1" viewBox="0 0 880 370" class="se-svg" role="img" aria-label="在线外卖点餐系统 1 层 DFD 图">
<defs>
<marker id="se1_a1-in" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0 1 L10 5 L0 9 z" fill="var(--chart-1, var(--primary))"/></marker>
<marker id="se1_a1-out" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0 1 L10 5 L0 9 z" fill="var(--chart-2, var(--accent))"/></marker>
<marker id="se1_a1-st" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0 1 L10 5 L0 9 z" fill="var(--muted-foreground)"/></marker>
</defs>
<!-- 数据存储：商家菜单表 -->
<rect x="176" y="14" width="140" height="30" class="store-bg" />
<line x1="176" y1="14" x2="316" y2="14" class="store-ln" />
<line x1="176" y1="44" x2="316" y2="44" class="store-ln" />
<text x="246" y="34" text-anchor="middle" class="txt-title">商家菜单表</text>
<!-- 加工 1：点餐下单处理 -->
<circle cx="246" cy="146" r="48" class="proc" />
<line x1="201" y1="131" x2="291" y2="131" stroke="var(--primary)" stroke-opacity="0.45" />
<text x="246" y="124" text-anchor="middle" class="txt-num">1</text>
<text x="246" y="152" text-anchor="middle" class="txt-lbl">点餐下单</text>
<text x="246" y="168" text-anchor="middle" class="txt-lbl">处理</text>
<!-- 商家菜单表 ↔ 1 -->
<line x1="228" y1="98" x2="228" y2="46" class="flow flow-store" marker-end="url(#se1_a1-st)" />
<rect x="156" y="63" width="66" height="16" rx="3" class="lbl-bg" />
<text x="220" y="75" text-anchor="end" class="txt-lbl">更新后库存</text>
<line x1="264" y1="45" x2="264" y2="96" class="flow flow-store" marker-end="url(#se1_a1-st)" />
<rect x="270" y="63" width="88" height="16" rx="3" class="lbl-bg" />
<text x="272" y="75" text-anchor="start" class="txt-lbl">商品价格与库存</text>
<!-- 顾客（左） ↔ 1 -->
<rect x="12" y="129" width="72" height="34" rx="2" class="entity" />
<text x="48" y="151" text-anchor="middle" class="txt-title">顾客</text>
<path d="M 84,132 Q 140,86 204,120" class="flow flow-in" marker-end="url(#se1_a1-in)" />
<rect x="112" y="92" width="56" height="16" rx="3" class="lbl-bg" />
<text x="140" y="104" text-anchor="middle" class="txt-lbl">点餐请求</text>
<line x1="84" y1="141" x2="196" y2="140" class="flow flow-in" marker-end="url(#se1_a1-in)" />
<rect x="112" y="122" width="56" height="16" rx="3" class="lbl-bg" />
<text x="140" y="134" text-anchor="middle" class="txt-lbl">支付凭证</text>
<line x1="196" y1="154" x2="86" y2="152" class="flow flow-out" marker-end="url(#se1_a1-out)" />
<rect x="106" y="156" width="68" height="16" rx="3" class="lbl-bg" />
<text x="140" y="168" text-anchor="middle" class="txt-lbl">待支付订单</text>
<path d="M 204,172 Q 140,210 84,162" class="flow flow-out" marker-end="url(#se1_a1-out)" />
<rect x="112" y="187" width="56" height="16" rx="3" class="lbl-bg" />
<text x="140" y="199" text-anchor="middle" class="txt-lbl">缺货通知</text>
<!-- 商家（上中） -->
<rect x="394" y="14" width="76" height="34" rx="2" class="entity" />
<text x="432" y="36" text-anchor="middle" class="txt-title">商家</text>
<path d="M 288,122 Q 380,104 416,50" class="flow flow-out" marker-end="url(#se1_a1-out)" />
<rect x="336" y="88" width="68" height="16" rx="3" class="lbl-bg" />
<text x="370" y="100" text-anchor="middle" class="txt-lbl">新订单通知</text>
<path d="M 470,38 Q 540,56 562,74" class="flow flow-in" marker-end="url(#se1_a1-in)" />
<rect x="492" y="51" width="58" height="16" rx="3" class="lbl-bg" />
<text x="521" y="63" text-anchor="middle" class="txt-lbl">出餐通知</text>
<!-- 加工 2：备餐派单处理 -->
<circle cx="584" cy="120" r="48" class="proc" />
<line x1="539" y1="105" x2="629" y2="105" stroke="var(--primary)" stroke-opacity="0.45" />
<text x="584" y="98" text-anchor="middle" class="txt-num">2</text>
<text x="584" y="126" text-anchor="middle" class="txt-lbl">备餐派单</text>
<text x="584" y="142" text-anchor="middle" class="txt-lbl">处理</text>
<!-- 数据存储：订单信息表 -->
<rect x="342" y="200" width="132" height="30" class="store-bg" />
<line x1="342" y1="200" x2="474" y2="200" class="store-ln" />
<line x1="342" y1="230" x2="474" y2="230" class="store-ln" />
<text x="408" y="220" text-anchor="middle" class="txt-title">订单信息表</text>
<!-- 1 → 订单信息表 -->
<path d="M 280,180 Q 306,214 340,214" class="flow flow-store" marker-end="url(#se1_a1-st)" />
<rect x="272" y="206" width="56" height="16" rx="3" class="lbl-bg" />
<text x="300" y="218" text-anchor="middle" class="txt-lbl">订单记录</text>
<!-- 订单信息表 ↔ 2 -->
<path d="M 432,199 Q 478,154 536,136" class="flow flow-store" marker-end="url(#se1_a1-st)" />
<rect x="424" y="150" width="90" height="16" rx="3" class="lbl-bg" />
<text x="469" y="162" text-anchor="middle" class="txt-lbl">待配送订单信息</text>
<path d="M 544,148 Q 508,184 476,204" class="flow flow-store" marker-end="url(#se1_a1-st)" />
<rect x="478" y="176" width="68" height="16" rx="3" class="lbl-bg" />
<text x="512" y="188" text-anchor="middle" class="txt-lbl">配送中状态</text>
<!-- 数据存储：骑手信息表（位于 2 和 3 之间） -->
<rect x="520" y="200" width="128" height="30" class="store-bg" />
<line x1="520" y1="200" x2="648" y2="200" class="store-ln" />
<line x1="520" y1="230" x2="648" y2="230" class="store-ln" />
<text x="584" y="220" text-anchor="middle" class="txt-title">骑手信息表</text>
<line x1="584" y1="200" x2="584" y2="170" class="flow flow-store" marker-end="url(#se1_a1-st)" />
<rect x="590" y="176" width="76" height="16" rx="3" class="lbl-bg" />
<text x="592" y="188" text-anchor="start" class="txt-lbl">空闲骑手信息</text>
<!-- 加工 3：送达签收处理 -->
<circle cx="584" cy="312" r="48" class="proc" />
<line x1="539" y1="297" x2="629" y2="297" stroke="var(--primary)" stroke-opacity="0.45" />
<text x="584" y="290" text-anchor="middle" class="txt-num">3</text>
<text x="584" y="318" text-anchor="middle" class="txt-lbl">送达签收</text>
<text x="584" y="334" text-anchor="middle" class="txt-lbl">处理</text>
<!-- 3 → 骑手信息表 -->
<line x1="584" y1="264" x2="584" y2="232" class="flow flow-store" marker-end="url(#se1_a1-st)" />
<rect x="590" y="240" width="76" height="16" rx="3" class="lbl-bg" />
<text x="592" y="252" text-anchor="start" class="txt-lbl">骑手空闲状态</text>
<!-- 3 → 订单信息表 -->
<path d="M 540,294 Q 468,280 422,232" class="flow flow-store" marker-end="url(#se1_a1-st)" />
<rect x="436" y="266" width="68" height="16" rx="3" class="lbl-bg" />
<text x="470" y="278" text-anchor="middle" class="txt-lbl">已完成状态</text>
<!-- 顾客（右上重复） -->
<rect x="782" y="103" width="78" height="34" rx="2" class="entity" />
<line x1="782" y1="113" x2="792" y2="103" stroke="var(--foreground)" stroke-width="1.2" />
<text x="821" y="125" text-anchor="middle" class="txt-title">顾客</text>
<line x1="632" y1="120" x2="780" y2="120" class="flow flow-out" marker-end="url(#se1_a1-out)" />
<rect x="668" y="99" width="82" height="16" rx="3" class="lbl-bg" />
<text x="709" y="111" text-anchor="middle" class="txt-lbl">配送进度通知</text>
<!-- 骑手（右中） -->
<rect x="782" y="198" width="78" height="34" rx="2" class="entity" />
<text x="821" y="220" text-anchor="middle" class="txt-title">骑手</text>
<path d="M 630,138 Q 724,158 780,204" class="flow flow-out" marker-end="url(#se1_a1-out)" />
<rect x="698" y="158" width="56" height="16" rx="3" class="lbl-bg" />
<text x="726" y="170" text-anchor="middle" class="txt-lbl">派单任务</text>
<path d="M 782,224 Q 724,274 630,294" class="flow flow-in" marker-end="url(#se1_a1-in)" />
<rect x="698" y="256" width="56" height="16" rx="3" class="lbl-bg" />
<text x="726" y="268" text-anchor="middle" class="txt-lbl">送达确认</text>
<!-- 顾客（右下重复） -->
<rect x="782" y="295" width="78" height="34" rx="2" class="entity" />
<line x1="782" y1="305" x2="792" y2="295" stroke="var(--foreground)" stroke-width="1.2" />
<text x="821" y="317" text-anchor="middle" class="txt-title">顾客</text>
<line x1="632" y1="312" x2="780" y2="312" class="flow flow-out" marker-end="url(#se1_a1-out)" />
<rect x="668" y="316" width="82" height="16" rx="3" class="lbl-bg" />
<text x="709" y="328" text-anchor="middle" class="txt-lbl">订单完成通知</text>
</svg>
</div>
</figure>

<figure class="se-card wrap-dfd">
<figcaption class="se-card-title"><span class="se-card-name">图 1-3：2 层 DFD 图（细化加工 1 点餐下单处理）</span><span class="se-card-sub">进 1 共 3 根 · 出 1 共 5 根，与 1 层圆圈 1 完全一致</span></figcaption>
<div class="se-card-scroll">
<svg id="se2_svg-l2" viewBox="0 0 880 370" class="se-svg" role="img" aria-label="点餐下单处理 2 层 DFD 图">
<defs>
<marker id="se2_a2-in" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0 1 L10 5 L0 9 z" fill="var(--chart-1, var(--primary))"/></marker>
<marker id="se2_a2-out" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0 1 L10 5 L0 9 z" fill="var(--chart-2, var(--accent))"/></marker>
<marker id="se2_a2-st" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0 1 L10 5 L0 9 z" fill="var(--muted-foreground)"/></marker>
<marker id="se2_a2-int" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0 1 L10 5 L0 9 z" fill="var(--foreground)"/></marker>
</defs>
<!-- 数据存储：商家菜单表（上） -->
<rect x="278" y="20" width="142" height="32" class="store-bg" />
<line x1="278" y1="20" x2="420" y2="20" class="store-ln" />
<line x1="278" y1="52" x2="420" y2="52" class="store-ln" />
<text x="349" y="41" text-anchor="middle" class="txt-title">商家菜单表</text>
<!-- 外部实体：商家（右上） -->
<rect x="662" y="19" width="80" height="34" rx="2" class="entity" />
<text x="702" y="41" text-anchor="middle" class="txt-title">商家</text>
<!-- 外部实体：顾客（左） -->
<rect x="18" y="165" width="76" height="34" rx="2" class="entity" />
<text x="56" y="187" text-anchor="middle" class="txt-title">顾客</text>
<!-- 外部实体：顾客（下中重复） -->
<rect x="428" y="314" width="76" height="34" rx="2" class="entity" />
<line x1="428" y1="324" x2="438" y2="314" stroke="var(--foreground)" stroke-width="1.2" />
<text x="466" y="336" text-anchor="middle" class="txt-title">顾客</text>
<!-- 数据存储：订单信息表（右下） -->
<rect x="632" y="314" width="140" height="32" class="store-bg" />
<line x1="632" y1="314" x2="772" y2="314" class="store-ln" />
<line x1="632" y1="346" x2="772" y2="346" class="store-ln" />
<text x="702" y="335" text-anchor="middle" class="txt-title">订单信息表</text>
<!-- 3 个子加工 -->
<circle cx="232" cy="182" r="49" class="proc" />
<line x1="186" y1="167" x2="278" y2="167" stroke="var(--primary)" stroke-opacity="0.45" />
<text x="232" y="160" text-anchor="middle" class="txt-num">1.1</text>
<text x="232" y="188" text-anchor="middle" class="txt-lbl">校验商品</text>
<text x="232" y="204" text-anchor="middle" class="txt-lbl">库存</text>
<circle cx="466" cy="182" r="49" class="proc" />
<line x1="420" y1="167" x2="512" y2="167" stroke="var(--primary)" stroke-opacity="0.45" />
<text x="466" y="160" text-anchor="middle" class="txt-num">1.2</text>
<text x="466" y="188" text-anchor="middle" class="txt-lbl">生成订单</text>
<text x="466" y="204" text-anchor="middle" class="txt-lbl">扣库存</text>
<circle cx="702" cy="182" r="49" class="proc" />
<line x1="656" y1="167" x2="748" y2="167" stroke="var(--primary)" stroke-opacity="0.45" />
<text x="702" y="160" text-anchor="middle" class="txt-num">1.3</text>
<text x="702" y="188" text-anchor="middle" class="txt-lbl">确认支付</text>
<text x="702" y="204" text-anchor="middle" class="txt-lbl">通知</text>
<!-- 外部进出连线 -->
<line x1="94" y1="173" x2="182" y2="173" class="flow flow-in" marker-end="url(#se2_a2-in)" />
<rect x="110" y="152" width="56" height="16" rx="3" class="lbl-bg" />
<text x="138" y="164" text-anchor="middle" class="txt-lbl">点餐请求</text>
<line x1="182" y1="191" x2="96" y2="191" class="flow flow-out" marker-end="url(#se2_a2-out)" />
<rect x="110" y="196" width="56" height="16" rx="3" class="lbl-bg" />
<text x="138" y="208" text-anchor="middle" class="txt-lbl">缺货通知</text>
<path d="M 314,52 Q 262,86 246,133" class="flow flow-store" marker-end="url(#se2_a2-st)" />
<rect x="206" y="84" width="90" height="16" rx="3" class="lbl-bg" />
<text x="251" y="96" text-anchor="middle" class="txt-lbl">商品价格与库存</text>
<path d="M 448,136 Q 424,84 388,54" class="flow flow-store" marker-end="url(#se2_a2-st)" />
<rect x="394" y="84" width="68" height="16" rx="3" class="lbl-bg" />
<text x="428" y="96" text-anchor="middle" class="txt-lbl">更新后库存</text>
<line x1="466" y1="231" x2="466" y2="312" class="flow flow-out" marker-end="url(#se2_a2-out)" />
<rect x="430" y="264" width="72" height="16" rx="3" class="lbl-bg" />
<text x="466" y="276" text-anchor="middle" class="txt-lbl">待支付订单</text>
<path d="M 504,326 Q 608,298 674,224" class="flow flow-in" marker-end="url(#se2_a2-in)" />
<rect x="556" y="264" width="58" height="16" rx="3" class="lbl-bg" />
<text x="585" y="276" text-anchor="middle" class="txt-lbl">支付凭证</text>
<line x1="702" y1="133" x2="702" y2="55" class="flow flow-out" marker-end="url(#se2_a2-out)" />
<rect x="668" y="84" width="68" height="16" rx="3" class="lbl-bg" />
<text x="702" y="96" text-anchor="middle" class="txt-lbl">新订单通知</text>
<line x1="702" y1="231" x2="702" y2="312" class="flow flow-store" marker-end="url(#se2_a2-st)" />
<rect x="674" y="264" width="56" height="16" rx="3" class="lbl-bg" />
<text x="702" y="276" text-anchor="middle" class="txt-lbl">订单记录</text>
<!-- 内部数据流 -->
<line x1="281" y1="182" x2="415" y2="182" class="flow" marker-end="url(#se2_a2-int)" />
<rect x="314" y="162" width="68" height="16" rx="3" class="lbl-bg" />
<text x="348" y="174" text-anchor="middle" class="txt-lbl">有效点餐单</text>
<line x1="515" y1="182" x2="651" y2="182" class="flow" marker-end="url(#se2_a2-int)" />
<rect x="536" y="162" width="92" height="16" rx="3" class="lbl-bg" />
<text x="582" y="174" text-anchor="middle" class="txt-lbl">未支付订单信息</text>
</svg>
</div>
</figure>

<figure class="se-card wrap-dfd">
<figcaption class="se-card-title"><span class="se-card-name">图 1-4：对应的 SC 图（简化调用树版）</span><span class="se-card-sub">只画矩形模块 + 向下调用箭头，不画小圆圈数据流</span></figcaption>
<div class="se-card-scroll">
<svg id="se3_svg-sc" viewBox="0 0 880 350" class="se-svg" role="img" aria-label="在线外卖点餐系统 SC 图">
<defs>
<marker id="se3_a-sc" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0 1 L10 5 L0 9 z" fill="var(--foreground)"/></marker>
</defs>
<!-- 第 1 层：系统主控 -->
<rect x="340" y="28" width="200" height="44" rx="3" class="entity" stroke="var(--primary)" />
<text x="440" y="55" text-anchor="middle" class="txt-title">在线外卖点餐系统</text>
<!-- 调用箭头：主控 → 1, 2, 3 -->
<line x1="440" y1="72" x2="440" y2="106" class="flow" />
<line x1="196" y1="106" x2="684" y2="106" class="flow" />
<line x1="196" y1="106" x2="196" y2="140" class="flow" marker-end="url(#se3_a-sc)" />
<line x1="440" y1="106" x2="440" y2="140" class="flow" marker-end="url(#se3_a-sc)" />
<line x1="684" y1="106" x2="684" y2="140" class="flow" marker-end="url(#se3_a-sc)" />
<!-- 第 2 层：对应 1 层 DFD 的 3 个加工 -->
<rect x="112" y="142" width="168" height="42" rx="3" class="entity" />
<text x="196" y="168" text-anchor="middle" class="txt-title">1 点餐下单处理</text>
<rect x="356" y="142" width="168" height="42" rx="3" class="entity" />
<text x="440" y="168" text-anchor="middle" class="txt-title">2 备餐派单处理</text>
<rect x="600" y="142" width="168" height="42" rx="3" class="entity" />
<text x="684" y="168" text-anchor="middle" class="txt-title">3 送达签收处理</text>
<!-- 调用箭头：1 → 1.1, 1.2, 1.3 -->
<line x1="196" y1="184" x2="196" y2="222" class="flow" />
<line x1="104" y1="222" x2="444" y2="222" class="flow" />
<line x1="104" y1="222" x2="104" y2="256" class="flow" marker-end="url(#se3_a-sc)" />
<line x1="272" y1="222" x2="272" y2="256" class="flow" marker-end="url(#se3_a-sc)" />
<line x1="444" y1="222" x2="444" y2="256" class="flow" marker-end="url(#se3_a-sc)" />
<!-- 第 3 层：对应 2 层 DFD 拆开的 3 个子加工 -->
<rect x="28" y="258" width="152" height="42" rx="3" class="entity" />
<text x="104" y="284" text-anchor="middle" class="txt-lbl">1.1 校验商品库存</text>
<rect x="192" y="258" width="160" height="42" rx="3" class="entity" />
<text x="272" y="284" text-anchor="middle" class="txt-lbl">1.2 生成订单扣库存</text>
<rect x="366" y="258" width="156" height="42" rx="3" class="entity" />
<text x="444" y="284" text-anchor="middle" class="txt-lbl">1.3 确认支付通知</text>
<!-- 底部对应提示 -->
<text x="684" y="284" text-anchor="middle" class="txt-lbl" style="fill:var(--muted-foreground)">（2、3 在本题未细化，</text>
<text x="684" y="303" text-anchor="middle" class="txt-lbl" style="fill:var(--muted-foreground)">SC 图里也必须保留！）</text>
</svg>
</div>
</figure>

### 考场拆解步骤与防零分红线

- **4 步划词翻译法**：先圈出外部实体（矩形）、数据表（双横线）、业务加工（圆圈并编号 `1/2/3` 及 `1.1/1.2/1.3`）、以及流转的名词数据（箭头）。
- **“X.1 / X.2 / X.3”怎么来**：不是凭空编造，而是顺着题干句号切分阶段——通常符合“校验审查 → 核心计算/判断 → 登记入表/发通知”。
- **重复实体与数据表**：画图时若斜线交叉太乱，外部实体和存储表都可以**重复绘制**（名字保持一字不差，外部实体可在左上角划小斜线标记）。

> **DFD / SC 防零分红线**
> 1. **严禁控制流（0 分）**：绝不能画菱形判断框；箭头上只能写**名词数据**，不能写动词、步骤或实物（如“外卖”“现金”）；**绝不能留无名箭头**。
> 2. **父子图严格 I/O 平衡**：每画完一层立刻逐个实体/父加工数箭头，保证条数、方向、名称一字不差。
> 3. **三条连线禁令**：不准 `实体 ↔ 实体`、`实体 ↔ 表`、`表 ↔ 表` 直连；每个加工必须有进有出（无黑洞、无奇迹）。
> 4. **SC 图必须对应 DFD**：模块编号和名称直接照抄 DFD（未细化的 1 层加工也要保留），绝不能把表或外部实体画进 SC 图。

---

## 二 UML 用例图（第二大题 · 1/5）

### 示范例题：《高校图书馆借阅管理系统》

1. 系统面向**图书管理员**和**读者**；其中**读者**又细分为**学生**和**教师**。
2. 所有用户使用系统前都必须**登录**，登录时系统**必须自动**进行**身份验证**。
3. **图书管理员**可以**管理图书信息**。
4. **读者**可以**查询图书**，查询时可选择**按书名查询**或**按作者查询**；若发现图书已借完，可选触发**预约缺货图书**。
5. **读者**可以**借阅图书**（必须先**检查借阅资格**）和**归还图书**（仅当逾期时才触发**缴纳逾期罚款**，罚款需与外部**校园一卡通系统**交互）。
6. **教师**除读者基本功能外，还可以单独**荐购图书**。

<figure class="se-card wrap-uc">
<figcaption class="se-card-title"><span class="se-card-name">图 2-1：高校图书馆借阅管理系统 — 规范 UML 用例图</span><span class="se-card-sub">火柴人（左主右次）+ 白底系统框 + 椭圆 + 空心三角 + include/extend</span></figcaption>
<div class="se-card-scroll">
<svg viewBox="0 0 880 404" class="se-svg" role="img" aria-label="高校图书馆借阅管理系统 UML 用例图">
<defs>
<marker id="se4_hollow-tri" viewBox="0 0 12 12" refX="11" refY="6" markerWidth="9" markerHeight="9" orient="auto">
<path d="M 1 1 L 11 6 L 1 11 z" fill="var(--background)" stroke="var(--foreground)" stroke-width="1.5"/>
</marker>
<marker id="se4_arrow-inc" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto">
<path d="M 1 1.2 L 9 5 L 1 8.8" fill="none" stroke="var(--chart-1, var(--primary))" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/>
</marker>
<marker id="se4_arrow-ext" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto">
<path d="M 1 1.2 L 9 5 L 1 8.8" fill="none" stroke="var(--chart-2, var(--accent))" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/>
</marker>
<g id="se4_actor">
<circle cx="0" cy="0" r="7" class="uc-actor-head"/>
<line x1="0" y1="7" x2="0" y2="24" class="uc-actor-line"/>
<line x1="-11" y1="13" x2="11" y2="13" class="uc-actor-line"/>
<line x1="0" y1="24" x2="-9" y2="37" class="uc-actor-line"/>
<line x1="0" y1="24" x2="9" y2="37" class="uc-actor-line"/>
</g>
</defs>
<!-- 系统边界 -->
<rect x="218" y="8" width="484" height="388" rx="4" fill="var(--card)" fill-opacity="0.35" stroke="var(--foreground)" stroke-width="1.6"/>
<text x="460" y="29" text-anchor="middle" class="uc-title">高校图书馆借阅管理系统</text>
<!-- ===== 左侧主要参与者 ===== -->
<use href="#se4_actor" x="114" y="48"/>
<text x="114" y="101" text-anchor="middle" class="uc-text">图书管理员</text>
<use href="#se4_actor" x="38" y="186"/>
<text x="38" y="239" text-anchor="middle" class="uc-text">学生</text>
<use href="#se4_actor" x="128" y="186"/>
<text x="128" y="239" text-anchor="middle" class="uc-text">读者</text>
<use href="#se4_actor" x="128" y="316"/>
<text x="128" y="369" text-anchor="middle" class="uc-text">教师</text>
<!-- 参与者泛化 -->
<line x1="54" y1="202" x2="110" y2="202" class="uc-gen" marker-end="url(#se4_hollow-tri)"/>
<line x1="128" y1="304" x2="128" y2="246" class="uc-gen" marker-end="url(#se4_hollow-tri)"/>
<!-- ===== 右侧外部系统 ===== -->
<use href="#se4_actor" x="794" y="304"/>
<text x="794" y="357" text-anchor="middle" class="uc-text">校园一卡通系统</text>
<!-- ===== 关联线（无箭头实线） ===== -->
<line x1="130" y1="62" x2="270" y2="62" class="uc-assoc"/>
<line x1="130" y1="68" x2="286" y2="114" class="uc-assoc"/>
<line x1="144" y1="196" x2="286" y2="118" class="uc-assoc"/>
<line x1="144" y1="202" x2="278" y2="186" class="uc-assoc"/>
<line x1="144" y1="208" x2="278" y2="266" class="uc-assoc"/>
<line x1="144" y1="214" x2="278" y2="322" class="uc-assoc"/>
<line x1="144" y1="334" x2="278" y2="368" class="uc-assoc"/>
<line x1="654" y1="322" x2="778" y2="322" class="uc-assoc"/>
<!-- ===== «include»（基础 → 被包含） ===== -->
<line x1="378" y1="114" x2="534" y2="114" class="uc-inc" marker-end="url(#se4_arrow-inc)"/>
<rect x="425" y="96" width="62" height="16" rx="3" class="uc-bg"/>
<text x="456" y="108" text-anchor="middle" class="uc-inc-t">«include»</text>
<line x1="386" y1="268" x2="524" y2="274" class="uc-inc" marker-end="url(#se4_arrow-inc)"/>
<rect x="425" y="253" width="62" height="16" rx="3" class="uc-bg"/>
<text x="456" y="265" text-anchor="middle" class="uc-inc-t">«include»</text>
<!-- ===== «extend»（扩展 → 基础，反向指回！） ===== -->
<line x1="526" y1="230" x2="383" y2="195" class="uc-ext" marker-end="url(#se4_arrow-ext)"/>
<rect x="430" y="211" width="60" height="16" rx="3" class="uc-bg"/>
<text x="460" y="223" text-anchor="middle" class="uc-ext-t">«extend»</text>
<line x1="526" y1="322" x2="388" y2="322" class="uc-ext" marker-end="url(#se4_arrow-ext)"/>
<rect x="426" y="304" width="60" height="16" rx="3" class="uc-bg"/>
<text x="456" y="316" text-anchor="middle" class="uc-ext-t">«extend»</text>
<!-- ===== 用例泛化（子 → 父，空心三角） ===== -->
<line x1="532" y1="158" x2="384" y2="180" class="uc-gen" marker-end="url(#se4_hollow-tri)"/>
<line x1="532" y1="194" x2="387" y2="188" class="uc-gen" marker-end="url(#se4_hollow-tri)"/>
<!-- ===== 12 个用例（椭圆） ===== -->
<ellipse cx="332" cy="62" rx="62" ry="16" class="uc-ellipse"/>
<text x="332" y="67" text-anchor="middle" class="uc-text">管理图书信息</text>
<ellipse cx="332" cy="114" rx="46" ry="16" class="uc-ellipse"/>
<text x="332" y="119" text-anchor="middle" class="uc-text">登录</text>
<ellipse cx="332" cy="186" rx="54" ry="16" class="uc-ellipse"/>
<text x="332" y="191" text-anchor="middle" class="uc-text">查询图书</text>
<ellipse cx="332" cy="266" rx="54" ry="16" class="uc-ellipse"/>
<text x="332" y="271" text-anchor="middle" class="uc-text">借阅图书</text>
<ellipse cx="332" cy="322" rx="54" ry="16" class="uc-ellipse"/>
<text x="332" y="327" text-anchor="middle" class="uc-text">归还图书</text>
<ellipse cx="332" cy="368" rx="54" ry="16" class="uc-ellipse"/>
<text x="332" y="373" text-anchor="middle" class="uc-text">荐购图书</text>
<ellipse cx="590" cy="114" rx="54" ry="16" class="uc-ellipse"/>
<text x="590" y="119" text-anchor="middle" class="uc-text">身份验证</text>
<ellipse cx="590" cy="156" rx="58" ry="15" class="uc-ellipse"/>
<text x="590" y="161" text-anchor="middle" class="uc-text">按书名查询</text>
<ellipse cx="590" cy="194" rx="58" ry="15" class="uc-ellipse"/>
<text x="590" y="199" text-anchor="middle" class="uc-text">按作者查询</text>
<ellipse cx="590" cy="232" rx="64" ry="15" class="uc-ellipse"/>
<text x="590" y="237" text-anchor="middle" class="uc-text">预约缺货图书</text>
<ellipse cx="590" cy="274" rx="64" ry="15" class="uc-ellipse"/>
<text x="590" y="279" text-anchor="middle" class="uc-text">检查借阅资格</text>
<ellipse cx="590" cy="322" rx="64" ry="16" class="uc-ellipse"/>
<text x="590" y="327" text-anchor="middle" class="uc-text">缴纳逾期罚款</text>
</svg>
</div>
</figure>

### 题干关键词秒画对照表

| 题干关键词 | 关系类型 | 线型与箭头方向 |
| --- | --- | --- |
| `A 细分为 B 和 C` | 参与者泛化 | 实线 + **空心三角**：`B/C ──▷ A`（公共功能只连 `A`） |
| `做 X 必须自动做 Y` | 包含 `«include»` | 虚线开放箭头：**基础 `X ──▶ Y` 被包含** |
| `如果/仅当…可选触发 Z` | 扩展 `«extend»` | 虚线开放箭头：**扩展 `Z ──▶ X` 基础（反向指回）** |
| `做 X 可选方式1 / 方式2` | 用例泛化 | 实线 + **空心三角**：`方式1/2 ──▷ X` |
| `与外部系统交互` | 次要参与者关联 | 火柴人放系统框**右侧**，无箭头实线连**具体用例** |

---

## 三 UML 用例编写说明（第二大题 · 2/5）

从画好的用例图里挑 **1 个核心业务椭圆**，填一张 7 行表格用中文讲清执行过程。重点必写齐：**前置条件、后置条件、基本流、备选流**。

| 项目 | 标准示范（以《校园二手交易平台》的「购买商品」为例） |
| --- | --- |
| **用例名称** | 购买商品 |
| **参与者** | 买家（主）、第三方支付系统（次） |
| **用例简述** | 买家选中闲置商品下单，并通过扫码或在线余额完成支付。 |
| **前置条件** | 1. 买家已成功登录系统；<br>2. 目标商品处于“在售”状态（未被他人买走）。 |
| **后置条件** | 1. **成功**：生成交易订单记录，商品状态更新为“已售出”，完成扣款并通知卖家；<br>2. **失败/取消**：不生成有效订单，商品仍保持“在售”状态。 |
| **基本流** | 1. 买家在商品详情页点击“立即购买”。<br>2. 系统校验该商品仍处于在售状态，显示订单确认页（价格、交易方式）。<br>3. 买家确认订单信息并提交。<br>4. 系统生成待支付订单，提示买家选择支付方式（当面扫码支付或在线余额支付）。<br>5. 买家选择支付方式并确认付款。<br>6. 系统调用第三方支付系统完成扣款，收到支付成功反馈。<br>7. 系统将订单更新为“已支付”、商品标记为“已售出”，向买家提示购买成功。 |
| **备选流** | **2a. 商品已被他人买走或下架**：1. 系统提示“商品已售出”；2. 无法下单，用例结束。<br>**3a. 买家发起“议价申请”（对应 `«extend»`）**：1. 买家输入期望价格发起议价，卖家同意后更新价格；2. 按新价格继续执行基本流第 3 步。<br>**6a. 余额不足或支付失败**：1. 第三方支付系统返回失败，系统提示“支付失败”；2. 买家可重新发起支付（返回第 5 步）或取消订单（释放商品，用例结束）。 |

> **备选流万能三板斧**：① 前置校验不通过（库存不足/已售出/无效）；② 触发用例图里的 `«extend»` 扩展功能（如议价、使用优惠券）；③ 支付失败或用户中途取消。每条用 `2a / 3a / 6a` 标明对应基本流步骤号。

---

## 四 UML 类图（第二大题 · 3/5）

考试画类图时，**类名、属性、方法、类型全部写中文完全可以**。只要三格结构清晰、可见性与关系箭头准确即可拿高分。

### 示范 A：《酒店客房预订管理系统》

1. **客户**（编号、姓名、手机号，可预订客房）和特殊的 **VIP客户**（额外有会员等级、折扣率，可计算折后价）。
2. 每家**酒店**包含多个**客房**；若酒店停业拆除，客房也随之不存在（**组合 ◆**）。
3. 每家**酒店**雇佣多名**员工**；即使酒店停业，员工仍独立存在（**聚合 ◇**）。
4. 一名**客户**可预订多间**客房**，一间**客房**可被多名**客户**预订，需记录入住日期、退房日期、总房费（多对多带属性 → **中间类：预订记录**）。
5. **账单打印服务**打印时临时读取预订记录并打印（**依赖**）。

<figure class="se-card wrap-cls1">
<figcaption class="se-card-title"><span class="se-card-name">图 4-1：酒店客房预订管理系统 — UML 类图示范</span><span class="se-card-sub">+ 公有 · - 私有 · # 父类受保护</span></figcaption>
<div class="se-card-scroll">
<svg viewBox="0 0 880 374" class="se-svg" role="img" aria-label="酒店客房预订管理系统 UML 类图">
<defs>
<marker id="se5_hollow-tri" viewBox="0 0 12 12" refX="11" refY="6" markerWidth="9" markerHeight="9" orient="auto">
<path d="M 1 1 L 11 6 L 1 11 z" fill="var(--background)" stroke="var(--foreground)" stroke-width="1.5"/>
</marker>
<marker id="se5_open-dep" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto">
<path d="M 1 1.2 L 9 5 L 1 8.8" fill="none" stroke="var(--chart-1, var(--primary))" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/>
</marker>
</defs>
<!-- ===== 关系连线（先画线，避免遮挡框） ===== -->
<!-- 1. 聚合：酒店 ◇── 员工（空心菱形贴在整体「酒店」顶部） -->
<line x1="109" y1="228" x2="109" y2="124" class="rel-line"/>
<polygon points="109,248 103,238 109,228 115,238" fill="var(--background)" stroke="var(--foreground)" stroke-width="1.55"/>
<text x="96" y="241" text-anchor="end" class="rel-mult">1</text>
<text x="96" y="142" text-anchor="end" class="rel-mult">1..*</text>
<text x="118" y="190" text-anchor="start" class="rel-lbl">聚合(雇佣)</text>
<!-- 2. 组合：酒店 ◆── 客房（实心菱形贴在整体「酒店」右侧） -->
<line x1="216" y1="300" x2="348" y2="300" class="rel-line"/>
<polygon points="196,300 206,294 216,300 206,306" fill="var(--foreground)" stroke="var(--foreground)" stroke-width="1.3"/>
<text x="208" y="321" text-anchor="start" class="rel-mult">1</text>
<text x="336" y="321" text-anchor="end" class="rel-mult">1..*</text>
<text x="282" y="290" text-anchor="middle" class="rel-lbl">组合(包含)</text>
<!-- 3. 关联：客房 1 ── 0..* 预订记录 -->
<line x1="439" y1="248" x2="439" y2="142" class="rel-line"/>
<text x="428" y="238" text-anchor="end" class="rel-mult">1</text>
<text x="428" y="160" text-anchor="end" class="rel-mult">0..*</text>
<text x="448" y="200" text-anchor="start" class="rel-lbl">被预订</text>
<!-- 4. 关联：预订记录 0..* ── 1 客户 -->
<line x1="530" y1="80" x2="672" y2="80" class="rel-line"/>
<text x="540" y="99" text-anchor="start" class="rel-mult">0..*</text>
<text x="662" y="99" text-anchor="end" class="rel-mult">1</text>
<text x="601" y="70" text-anchor="middle" class="rel-lbl">提交</text>
<!-- 5. 泛化：VIP客户 ──▷ 客户（实线 + 空心三角） -->
<line x1="764" y1="248" x2="764" y2="144" class="rel-line" marker-end="url(#se5_hollow-tri)"/>
<text x="774" y="202" text-anchor="start" class="rel-lbl">泛化(继承)</text>
<!-- 6. 依赖：账单打印服务 - -▶ 预订记录（虚线 + 开放箭头） -->
<line x1="292" y1="156" x2="346" y2="112" class="rel-dep" marker-end="url(#se5_open-dep)"/>
<rect x="292" y="118" width="32" height="15" rx="2" class="lbl-bg"/>
<text x="308" y="130" text-anchor="middle" class="rel-lbl" style="fill:var(--chart-1, var(--primary))">依赖</text>
<!-- ===== 7 个标准三格类框 ===== -->
<!-- 类 1：员工 -->
<g transform="translate(22,20)">
<rect width="174" height="104" rx="3" class="cls-box"/>
<rect width="174" height="28" rx="3" class="cls-head"/>
<line x1="0" y1="28" x2="174" y2="28" class="cls-sep"/>
<line x1="0" y1="74" x2="174" y2="74" class="cls-sep"/>
<text x="87" y="19" text-anchor="middle" class="cls-name">员工</text>
<text x="10" y="47" class="cls-item">- 工号: 字符串</text>
<text x="10" y="65" class="cls-item">- 姓名: 字符串</text>
<text x="10" y="93" class="cls-item">+ 办理入住()</text>
</g>
<!-- 类 2：酒店 -->
<g transform="translate(22,248)">
<rect width="174" height="104" rx="3" class="cls-box"/>
<rect width="174" height="28" rx="3" class="cls-head"/>
<line x1="0" y1="28" x2="174" y2="28" class="cls-sep"/>
<line x1="0" y1="74" x2="174" y2="74" class="cls-sep"/>
<text x="87" y="19" text-anchor="middle" class="cls-name">酒店</text>
<text x="10" y="47" class="cls-item">- 酒店编号: 字符串</text>
<text x="10" y="65" class="cls-item">- 酒店名称: 字符串</text>
<text x="10" y="93" class="cls-item">+ 查询空房()</text>
</g>
<!-- 类 3：预订记录（多对多中间类） -->
<g transform="translate(348,18)">
<rect width="182" height="124" rx="3" class="cls-box"/>
<rect width="182" height="28" rx="3" class="cls-head"/>
<line x1="0" y1="28" x2="182" y2="28" class="cls-sep"/>
<line x1="0" y1="94" x2="182" y2="94" class="cls-sep"/>
<text x="91" y="19" text-anchor="middle" class="cls-name">预订记录</text>
<text x="10" y="47" class="cls-item">- 入住日期: 日期</text>
<text x="10" y="65" class="cls-item">- 退房日期: 日期</text>
<text x="10" y="83" class="cls-item">- 总房费: 小数</text>
<text x="10" y="113" class="cls-item">+ 计算总房费()</text>
</g>
<!-- 类 4：客房 -->
<g transform="translate(348,248)">
<rect width="182" height="104" rx="3" class="cls-box"/>
<rect width="182" height="28" rx="3" class="cls-head"/>
<line x1="0" y1="28" x2="182" y2="28" class="cls-sep"/>
<line x1="0" y1="74" x2="182" y2="74" class="cls-sep"/>
<text x="91" y="19" text-anchor="middle" class="cls-name">客房</text>
<text x="10" y="47" class="cls-item">- 房间号: 字符串</text>
<text x="10" y="65" class="cls-item">- 房型房价: 小数</text>
<text x="10" y="93" class="cls-item">+ 更新状态()</text>
</g>
<!-- 类 5：客户（父类） -->
<g transform="translate(672,18)">
<rect width="184" height="124" rx="3" class="cls-box"/>
<rect width="184" height="28" rx="3" class="cls-head"/>
<line x1="0" y1="28" x2="184" y2="28" class="cls-sep"/>
<line x1="0" y1="94" x2="184" y2="94" class="cls-sep"/>
<text x="92" y="19" text-anchor="middle" class="cls-name">客户</text>
<text x="10" y="47" class="cls-item"># 客户编号: 字符串</text>
<text x="10" y="65" class="cls-item"># 姓名: 字符串</text>
<text x="10" y="83" class="cls-item"># 手机号: 字符串</text>
<text x="10" y="113" class="cls-item">+ 预订客房()</text>
</g>
<!-- 类 6：VIP客户（子类） -->
<g transform="translate(672,248)">
<rect width="184" height="104" rx="3" class="cls-box"/>
<rect width="184" height="28" rx="3" class="cls-head"/>
<line x1="0" y1="28" x2="184" y2="28" class="cls-sep"/>
<line x1="0" y1="74" x2="184" y2="74" class="cls-sep"/>
<text x="92" y="19" text-anchor="middle" class="cls-name">VIP客户</text>
<text x="10" y="47" class="cls-item">- 会员等级: 整数</text>
<text x="10" y="65" class="cls-item">- 折扣率: 小数</text>
<text x="10" y="93" class="cls-item">+ 计算折后价()</text>
</g>
<!-- 类 7：账单打印服务 -->
<g transform="translate(208,156)">
<rect width="116" height="70" rx="3" class="cls-box"/>
<rect width="116" height="26" rx="3" class="cls-head"/>
<line x1="0" y1="26" x2="116" y2="26" class="cls-sep"/>
<line x1="0" y1="40" x2="116" y2="40" class="cls-sep"/>
<text x="58" y="18" text-anchor="middle" class="cls-name" style="font-size:12.5px">账单打印服务</text>
<text x="10" y="60" class="cls-item">+ 打印账单()</text>
</g>
</svg>
</div>
</figure>

### 示范 B（巩固核对）：《电影院在线选座购票系统》

1. **黄金会员**是一种特殊的**会员**（积分、折扣率、计算折扣）。
2. **影院**由多个**影厅**组成（拆则消失 → **组合 ◆**）；**影院**雇佣多名**工作人员**（停业仍在 → **聚合 ◇**）。
3. **电影**与**影厅**多对多排片，记录放映时间、票价（**中间类：场次**）。
4. 一名**会员**可购买 `0..*` 张**电影票**，每张票对应 1 名会员和 1 个场次；**取票机打印服务**依赖**电影票**。

<figure class="se-card wrap-cls2">
<figcaption class="se-card-title"><span class="se-card-name">图 4-2：电影院在线选座购票系统 — UML 类图参考答案</span><span class="se-card-sub">菱形永远贴在整体端，多对多带属性插中间类</span></figcaption>
<div class="se-card-scroll">
<svg viewBox="0 0 920 378" class="se-svg" role="img" aria-label="电影院在线选座购票系统 UML 类图参考答案">
<defs>
<marker id="se6_hollow-tri" viewBox="0 0 12 12" refX="11" refY="6" markerWidth="9" markerHeight="9" orient="auto">
<path d="M 1 1 L 11 6 L 1 11 z" fill="var(--background)" stroke="var(--foreground)" stroke-width="1.5"/>
</marker>
<marker id="se6_open-dep" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto">
<path d="M 1 1.2 L 9 5 L 1 8.8" fill="none" stroke="var(--chart-1, var(--primary))" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/>
</marker>
</defs>
<!-- ===== 关系连线 ===== -->
<!-- 1. 聚合：影院 ◇── 工作人员 -->
<line x1="87" y1="234" x2="87" y2="112" class="rel-line"/>
<polygon points="87,254 81,244 87,234 93,244" fill="var(--background)" stroke="var(--foreground)" stroke-width="1.55"/>
<text x="76" y="244" text-anchor="end" class="rel-mult">1</text>
<text x="76" y="130" text-anchor="end" class="rel-mult">1..*</text>
<text x="96" y="185" text-anchor="start" class="rel-lbl">聚合(雇佣)</text>
<!-- 2. 组合：影院 ◆── 影厅 -->
<line x1="180" y1="300" x2="218" y2="300" class="rel-line"/>
<polygon points="160,300 170,294 180,300 170,306" fill="var(--foreground)" stroke="var(--foreground)" stroke-width="1.3"/>
<text x="166" y="321" text-anchor="start" class="rel-mult">1</text>
<text x="212" y="321" text-anchor="end" class="rel-mult">1..*</text>
<text x="189" y="286" text-anchor="middle" class="rel-lbl">组合</text>
<!-- 3. 关联：电影 1 ── 0..* 场次 -->
<line x1="364" y1="62" x2="444" y2="62" class="rel-line"/>
<text x="372" y="81" text-anchor="start" class="rel-mult">1</text>
<text x="436" y="81" text-anchor="end" class="rel-mult">0..*</text>
<text x="404" y="52" text-anchor="middle" class="rel-lbl">排片</text>
<!-- 4. 关联：影厅 1 ── 0..* 场次 -->
<line x1="342" y1="254" x2="472" y2="108" class="rel-line"/>
<text x="330" y="242" text-anchor="end" class="rel-mult">1</text>
<text x="446" y="128" text-anchor="end" class="rel-mult">0..*</text>
<rect x="382" y="168" width="32" height="16" rx="2" class="lbl-bg"/>
<text x="398" y="180" text-anchor="middle" class="rel-lbl">放映</text>
<!-- 5. 关联：场次 1 ── 0..* 电影票 -->
<line x1="520" y1="108" x2="520" y2="244" class="rel-line"/>
<text x="508" y="128" text-anchor="end" class="rel-mult">1</text>
<text x="508" y="234" text-anchor="end" class="rel-mult">0..*</text>
<text x="530" y="181" text-anchor="start" class="rel-lbl">对应</text>
<!-- 6. 关联：电影票 0..* ── 1 会员 -->
<line x1="596" y1="304" x2="754" y2="304" class="rel-line"/>
<text x="606" y="323" text-anchor="start" class="rel-mult">0..*</text>
<text x="744" y="323" text-anchor="end" class="rel-mult">1</text>
<text x="675" y="294" text-anchor="middle" class="rel-lbl">购买</text>
<!-- 7. 泛化：黄金会员 ──▷ 会员 -->
<line x1="830" y1="120" x2="830" y2="242" class="rel-line" marker-end="url(#se6_hollow-tri)"/>
<text x="840" y="185" text-anchor="start" class="rel-lbl">泛化(继承)</text>
<!-- 8. 依赖：取票机打印服务 - -▶ 电影票 -->
<line x1="646" y1="198" x2="597" y2="256" class="rel-dep" marker-end="url(#se6_open-dep)"/>
<rect x="614" y="224" width="32" height="15" rx="2" class="lbl-bg"/>
<text x="630" y="236" text-anchor="middle" class="rel-lbl" style="fill:var(--chart-1, var(--primary))">依赖</text>
<!-- ===== 9 个标准三格类框 ===== -->
<g transform="translate(14,16)">
<rect width="146" height="96" rx="3" class="cls-box"/>
<rect width="146" height="26" rx="3" class="cls-head"/>
<line x1="0" y1="26" x2="146" y2="26" class="cls-sep"/>
<line x1="0" y1="68" x2="146" y2="68" class="cls-sep"/>
<text x="73" y="18" text-anchor="middle" class="cls-name">工作人员</text>
<text x="10" y="44" class="cls-item">- 工号: 字符串</text>
<text x="10" y="61" class="cls-item">- 姓名: 字符串</text>
<text x="10" y="87" class="cls-item">+ 检票()</text>
</g>
<g transform="translate(14,254)">
<rect width="146" height="92" rx="3" class="cls-box"/>
<rect width="146" height="26" rx="3" class="cls-head"/>
<line x1="0" y1="26" x2="146" y2="26" class="cls-sep"/>
<line x1="0" y1="74" x2="146" y2="74" class="cls-sep"/>
<text x="73" y="18" text-anchor="middle" class="cls-name">影院</text>
<text x="10" y="45" class="cls-item">- 影院名: 字符串</text>
<text x="10" y="63" class="cls-item">- 地址: 字符串</text>
</g>
<g transform="translate(218,16)">
<rect width="146" height="106" rx="3" class="cls-box"/>
<rect width="146" height="26" rx="3" class="cls-head"/>
<line x1="0" y1="26" x2="146" y2="26" class="cls-sep"/>
<line x1="0" y1="90" x2="146" y2="90" class="cls-sep"/>
<text x="73" y="18" text-anchor="middle" class="cls-name">电影</text>
<text x="10" y="44" class="cls-item">- 电影号: 字符串</text>
<text x="10" y="62" class="cls-item">- 片名: 字符串</text>
<text x="10" y="80" class="cls-item">- 时长: 整数</text>
</g>
<g transform="translate(218,254)">
<rect width="146" height="92" rx="3" class="cls-box"/>
<rect width="146" height="26" rx="3" class="cls-head"/>
<line x1="0" y1="26" x2="146" y2="26" class="cls-sep"/>
<line x1="0" y1="74" x2="146" y2="74" class="cls-sep"/>
<text x="73" y="18" text-anchor="middle" class="cls-name">影厅</text>
<text x="10" y="45" class="cls-item">- 影厅号: 字符串</text>
<text x="10" y="63" class="cls-item">- 座位数: 整数</text>
</g>
<g transform="translate(444,16)">
<rect width="152" height="92" rx="3" class="cls-box"/>
<rect width="152" height="26" rx="3" class="cls-head"/>
<line x1="0" y1="26" x2="152" y2="26" class="cls-sep"/>
<line x1="0" y1="74" x2="152" y2="74" class="cls-sep"/>
<text x="76" y="18" text-anchor="middle" class="cls-name">场次</text>
<text x="10" y="45" class="cls-item">- 放映时间: 日期时间</text>
<text x="10" y="63" class="cls-item">- 票价: 小数</text>
</g>
<g transform="translate(444,244)">
<rect width="152" height="120" rx="3" class="cls-box"/>
<rect width="152" height="26" rx="3" class="cls-head"/>
<line x1="0" y1="26" x2="152" y2="26" class="cls-sep"/>
<line x1="0" y1="90" x2="152" y2="90" class="cls-sep"/>
<text x="76" y="18" text-anchor="middle" class="cls-name">电影票</text>
<text x="10" y="44" class="cls-item">- 票号: 字符串</text>
<text x="10" y="62" class="cls-item">- 座位号: 字符串</text>
<text x="10" y="80" class="cls-item">- 实付金额: 小数</text>
<text x="10" y="109" class="cls-item">+ 退票()</text>
</g>
<g transform="translate(754,16)">
<rect width="152" height="104" rx="3" class="cls-box"/>
<rect width="152" height="26" rx="3" class="cls-head"/>
<line x1="0" y1="26" x2="152" y2="26" class="cls-sep"/>
<line x1="0" y1="74" x2="152" y2="74" class="cls-sep"/>
<text x="76" y="18" text-anchor="middle" class="cls-name">黄金会员</text>
<text x="10" y="45" class="cls-item">- 积分: 整数</text>
<text x="10" y="63" class="cls-item">- 折扣率: 小数</text>
<text x="10" y="93" class="cls-item">+ 计算折扣()</text>
</g>
<g transform="translate(754,244)">
<rect width="152" height="120" rx="3" class="cls-box"/>
<rect width="152" height="26" rx="3" class="cls-head"/>
<line x1="0" y1="26" x2="152" y2="26" class="cls-sep"/>
<line x1="0" y1="90" x2="152" y2="90" class="cls-sep"/>
<text x="76" y="18" text-anchor="middle" class="cls-name">会员</text>
<text x="10" y="44" class="cls-item"># 会员号: 字符串</text>
<text x="10" y="62" class="cls-item"># 姓名: 字符串</text>
<text x="10" y="80" class="cls-item"># 手机号: 字符串</text>
<text x="10" y="109" class="cls-item">+ 登录()</text>
</g>
<g transform="translate(616,132)">
<rect width="122" height="66" rx="3" class="cls-box"/>
<rect width="122" height="25" rx="3" class="cls-head"/>
<line x1="0" y1="25" x2="122" y2="25" class="cls-sep"/>
<line x1="0" y1="38" x2="122" y2="38" class="cls-sep"/>
<text x="61" y="17" text-anchor="middle" class="cls-name" style="font-size:12px">取票机打印服务</text>
<text x="10" y="56" class="cls-item">+ 打印纸质票()</text>
</g>
</svg>
</div>
</figure>

### 六大关系速分表

| 关系 | 画法 | 符号位置 | 一句话判断 |
| --- | --- | --- | --- |
| 泛化（继承） | 实线 + 空心三角 | 指向**父类** | A 是一种 B |
| 实现（接口） | 虚线 + 空心三角 | 指向**接口** | 类实现接口契约 |
| 组合 | 实线 + **实心菱形 ◆** | 贴在**整体端** | 同生共死（酒店 ◆ 客房、影院 ◆ 影厅） |
| 聚合 | 实线 + **空心菱形 ◇** | 贴在**整体端** | 可分离（酒店 ◇ 员工、影院 ◇ 工作人员） |
| 关联 | 实线（标多重度） | 两端标 `1 / 0..* / 1..*` | 用中文念一遍核对数量 |
| 依赖 | 虚线 + 开放箭头 | 指向**被用到的类** | 临时读取/作为参数使用 |

---

## 五 UML 顺序图 / 时序图（第二大题 · 4/5）

### 示范 A：《会员在线选座购票》（基本规范 + 自调用 + alt 分支）

会员向购票控制器选座购票 → 控制器调用场次对象校验并锁定座位 → 场次返回锁定成功与票价 → 控制器自调用计算实付金额 → 向支付平台发起扣款：成功则显示出票与取票码，失败则提示失败并释放座位。

<figure class="se-card wrap-seq1">
<figcaption class="se-card-title"><span class="se-card-name">图 5-1：会员在线选座购票 — UML 顺序图示范</span><span class="se-card-sub">对象名带冒号与下划线，生命线为垂直虚线，返回消息为虚线</span></figcaption>
<div class="se-card-scroll">
<svg viewBox="0 0 880 396" class="se-svg" role="img" aria-label="会员在线选座购票 UML 顺序图">
<defs>
<marker id="se7_call-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto">
<path d="M 0 1 L 10 5 L 0 9 z" fill="var(--foreground)"/>
</marker>
<marker id="se7_ret-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto">
<path d="M 1 1.2 L 9 5 L 1 8.8" fill="none" stroke="var(--chart-1, var(--primary))" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/>
</marker>
</defs>
<!-- ===== 1. 顶部参与者与对象框（对象名带冒号 + 下划线） ===== -->
<!-- 参与者：会员 -->
<g transform="translate(82,14)">
<circle cx="0" cy="0" r="6" fill="var(--card)" stroke="var(--foreground)" stroke-width="1.6"/>
<line x1="0" y1="6" x2="0" y2="20" class="sq-actor-l"/>
<line x1="-9" y1="11" x2="9" y2="11" class="sq-actor-l"/>
<line x1="0" y1="20" x2="-7" y2="30" class="sq-actor-l"/>
<line x1="0" y1="20" x2="7" y2="30" class="sq-actor-l"/>
<text x="0" y="45" text-anchor="middle" class="sq-msg" style="font-weight:600">会员</text>
</g>
<!-- 对象 1 -->
<rect x="242" y="12" width="128" height="36" rx="2" class="sq-obj"/>
<text x="306" y="35" text-anchor="middle" class="sq-obj-t">:购票控制器</text>
<!-- 对象 2 -->
<rect x="492" y="12" width="116" height="36" rx="2" class="sq-obj"/>
<text x="550" y="35" text-anchor="middle" class="sq-obj-t">:场次对象</text>
<!-- 对象 3 -->
<rect x="726" y="12" width="116" height="36" rx="2" class="sq-obj"/>
<text x="784" y="35" text-anchor="middle" class="sq-obj-t">:支付平台</text>
<!-- ===== 2. 垂直虚线生命线 ===== -->
<line x1="82" y1="64" x2="82" y2="388" class="sq-life"/>
<line x1="306" y1="48" x2="306" y2="388" class="sq-life"/>
<line x1="550" y1="48" x2="550" y2="388" class="sq-life"/>
<line x1="784" y1="48" x2="784" y2="388" class="sq-life"/>
<!-- ===== 3. 激活框（干活时的细长矩形） ===== -->
<rect x="301" y="82" width="10" height="294" class="sq-act"/>
<rect x="307" y="191" width="9" height="20" class="sq-act"/>
<rect x="545" y="116" width="10" height="36" class="sq-act"/>
<rect x="779" y="226" width="10" height="128" class="sq-act"/>
<!-- ===== 4. alt 分支组合片段框 ===== -->
<rect x="44" y="244" width="778" height="140" class="sq-frag"/>
<polygon points="44,244 88,244 88,258 80,264 44,264" class="sq-badge"/>
<text x="64" y="259" text-anchor="middle" class="sq-msg" style="font-weight:700">alt</text>
<!-- 分支分隔虚线 -->
<line x1="44" y1="316" x2="822" y2="316" stroke="var(--foreground)" stroke-width="1.2" stroke-dasharray="6 4"/>
<rect x="108" y="248" width="68" height="15" rx="2" class="sq-lbl-bg"/>
<text x="112" y="260" class="sq-cond">[支付成功]</text>
<rect x="108" y="321" width="68" height="15" rx="2" class="sq-lbl-bg"/>
<text x="112" y="333" class="sq-cond">[支付失败]</text>
<!-- ===== 5. 消息箭头（从上往下按时间排列） ===== -->
<!-- 1. 会员 → 购票控制器 -->
<line x1="82" y1="86" x2="300" y2="86" class="sq-call" marker-end="url(#se7_call-arrow)"/>
<rect x="108" y="66" width="166" height="16" rx="2" class="sq-lbl-bg"/>
<text x="191" y="79" text-anchor="middle" class="sq-msg">1. 选座购票(场次号, 座位号)</text>
<!-- 2. 购票控制器 → 场次对象 -->
<line x1="311" y1="118" x2="544" y2="118" class="sq-call" marker-end="url(#se7_call-arrow)"/>
<rect x="348" y="98" width="160" height="16" rx="2" class="sq-lbl-bg"/>
<text x="428" y="111" text-anchor="middle" class="sq-msg">2. 校验并锁定座位(座位号)</text>
<!-- 返回：场次对象 → 购票控制器 -->
<line x1="545" y1="150" x2="312" y2="150" class="sq-ret" marker-end="url(#se7_ret-arrow)"/>
<rect x="366" y="131" width="124" height="16" rx="2" class="sq-lbl-bg"/>
<text x="428" y="144" text-anchor="middle" class="sq-ret-t">返回锁定成功与票价</text>
<!-- 3. 自调用：购票控制器 -->
<polyline points="311,176 356,176 356,198 317,198" class="sq-call" marker-end="url(#se7_call-arrow)"/>
<rect x="362" y="178" width="106" height="16" rx="2" class="sq-lbl-bg"/>
<text x="365" y="191" text-anchor="start" class="sq-msg">3. 计算实付金额()</text>
<!-- 4. 购票控制器 → 支付平台 -->
<line x1="311" y1="228" x2="778" y2="228" class="sq-call" marker-end="url(#se7_call-arrow)"/>
<rect x="466" y="208" width="160" height="16" rx="2" class="sq-lbl-bg"/>
<text x="546" y="221" text-anchor="middle" class="sq-msg">4. 发起扣款请求(实付金额)</text>
<!-- alt 分支 1：[支付成功] -->
<line x1="779" y1="276" x2="312" y2="276" class="sq-ret" marker-end="url(#se7_ret-arrow)"/>
<rect x="504" y="257" width="84" height="16" rx="2" class="sq-lbl-bg"/>
<text x="546" y="270" text-anchor="middle" class="sq-ret-t">返回支付成功</text>
<line x1="301" y1="302" x2="84" y2="302" class="sq-ret" marker-end="url(#se7_ret-arrow)"/>
<rect x="122" y="283" width="138" height="16" rx="2" class="sq-lbl-bg"/>
<text x="191" y="296" text-anchor="middle" class="sq-ret-t">显示出票成功与取票码</text>
<!-- alt 分支 2：[支付失败] -->
<line x1="779" y1="348" x2="312" y2="348" class="sq-ret" marker-end="url(#se7_ret-arrow)"/>
<rect x="478" y="329" width="136" height="16" rx="2" class="sq-lbl-bg"/>
<text x="546" y="342" text-anchor="middle" class="sq-ret-t">返回余额不足/支付失败</text>
<line x1="301" y1="372" x2="84" y2="372" class="sq-ret" marker-end="url(#se7_ret-arrow)"/>
<rect x="116" y="353" width="150" height="16" rx="2" class="sq-lbl-bg"/>
<text x="191" y="366" text-anchor="middle" class="sq-ret-t">提示支付失败并释放座位</text>
</svg>
</div>
</figure>

### 示范 B：《ATM 密码验证与取款》（loop + alt + opt 三大组合框全集）

- **`loop`（循环）**：等价于 `for / while`，可嵌套 `alt`。
- **`alt`（分支）**：等价于 `if / else`，**框内必须用水平虚线隔开各分支**。
- **`opt`（可选）**：等价于单个 `if`（无 `else`），满足条件才执行，不画分隔虚线。

<figure class="se-card wrap-seq2">
<figcaption class="se-card-title"><span class="se-card-name">图 5-2：ATM 密码验证与取款 — loop + alt + opt 三大组合框</span><span class="se-card-sub">只有 alt 中间画水平虚线隔开分支，loop 与 opt 不隔</span></figcaption>
<div class="se-card-scroll">
<svg viewBox="0 0 880 404" class="se-svg" role="img" aria-label="ATM 密码验证与取款顺序图（含 loop、alt、opt 组合片段）">
<defs>
<marker id="se8_call-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto">
<path d="M 0 1 L 10 5 L 0 9 z" fill="var(--foreground)"/>
</marker>
<marker id="se8_ret-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto">
<path d="M 1 1.2 L 9 5 L 1 8.8" fill="none" stroke="var(--chart-1, var(--primary))" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/>
</marker>
</defs>
<!-- ===== 顶部参与者与对象框 ===== -->
<g transform="translate(118,12)">
<circle cx="0" cy="0" r="6" fill="var(--card)" stroke="var(--foreground)" stroke-width="1.6"/>
<line x1="0" y1="6" x2="0" y2="19" class="sq-actor-l"/>
<line x1="-9" y1="10" x2="9" y2="10" class="sq-actor-l"/>
<line x1="0" y1="19" x2="-7" y2="29" class="sq-actor-l"/>
<line x1="0" y1="19" x2="7" y2="29" class="sq-actor-l"/>
<text x="0" y="43" text-anchor="middle" class="sq-msg" style="font-weight:600">储户</text>
</g>
<rect x="376" y="10" width="128" height="34" rx="2" class="sq-obj"/>
<text x="440" y="32" text-anchor="middle" class="sq-obj-t">:ATM终端</text>
<rect x="700" y="10" width="128" height="34" rx="2" class="sq-obj"/>
<text x="764" y="32" text-anchor="middle" class="sq-obj-t">:银行系统</text>
<!-- 生命线 -->
<line x1="118" y1="60" x2="118" y2="394" class="sq-life"/>
<line x1="440" y1="44" x2="440" y2="394" class="sq-life"/>
<line x1="764" y1="44" x2="764" y2="394" class="sq-life"/>
<!-- 激活框 -->
<rect x="435" y="70" width="10" height="314" class="sq-act"/>
<rect x="759" y="138" width="10" height="102" class="sq-act"/>
<rect x="759" y="334" width="10" height="29" class="sq-act"/>
<!-- ===== 组合框 1：loop（循环，可嵌套 alt） ===== -->
<rect x="40" y="88" width="800" height="182" fill="none" stroke="var(--chart-3, var(--primary))" stroke-width="1.5"/>
<polygon points="40,88 94,88 94,102 86,108 40,108" fill="var(--card)" stroke="var(--chart-3, var(--primary))" stroke-width="1.4"/>
<text x="64" y="103" text-anchor="middle" class="sq-msg" style="font-weight:700;fill:var(--chart-3, var(--primary))">loop</text>
<rect x="128" y="91" width="146" height="15" rx="2" class="sq-lbl-bg"/>
<text x="132" y="103" class="sq-msg" style="font-weight:600;fill:var(--chart-3, var(--primary))">[尝试次数 &lt;= 3 且未通过]</text>
<!-- ===== 组合框 2：嵌套在 loop 里的 alt（分支，中间有水平虚线） ===== -->
<rect x="64" y="152" width="752" height="110" fill="none" stroke="var(--chart-2, var(--accent))" stroke-width="1.45"/>
<polygon points="64,152 108,152 108,166 100,172 64,172" fill="var(--card)" stroke="var(--chart-2, var(--accent))" stroke-width="1.35"/>
<text x="84" y="167" text-anchor="middle" class="sq-msg" style="font-weight:700;fill:var(--chart-2, var(--accent))">alt</text>
<line x1="64" y1="208" x2="816" y2="208" stroke="var(--chart-2, var(--accent))" stroke-width="1.25" stroke-dasharray="6 4"/>
<rect x="126" y="155" width="66" height="15" rx="2" class="sq-lbl-bg"/>
<text x="130" y="167" class="sq-msg" style="font-weight:600;fill:var(--chart-2, var(--accent))">[密码正确]</text>
<rect x="126" y="211" width="66" height="15" rx="2" class="sq-lbl-bg"/>
<text x="130" y="223" class="sq-msg" style="font-weight:600;fill:var(--chart-2, var(--accent))">[密码错误]</text>
<!-- ===== 组合框 3：opt（可选，单 if 无虚线分隔） ===== -->
<rect x="40" y="280" width="800" height="112" fill="none" stroke="var(--chart-1, var(--primary))" stroke-width="1.5"/>
<polygon points="40,280 88,280 88,294 80,300 40,300" fill="var(--card)" stroke="var(--chart-1, var(--primary))" stroke-width="1.4"/>
<text x="62" y="295" text-anchor="middle" class="sq-msg" style="font-weight:700;fill:var(--chart-1, var(--primary))">opt</text>
<rect x="128" y="283" width="154" height="15" rx="2" class="sq-lbl-bg"/>
<text x="132" y="295" class="sq-msg" style="font-weight:600;fill:var(--chart-1, var(--primary))">[密码验证通过且选择取款]</text>
<!-- ===== 消息箭头（按时间从上到下） ===== -->
<!-- 1. 插卡 -->
<line x1="118" y1="74" x2="434" y2="74" class="sq-call" marker-end="url(#se8_call-a)"/>
<rect x="232" y="55" width="90" height="15" rx="2" class="sq-lbl-bg"/>
<text x="277" y="67" text-anchor="middle" class="sq-msg">1. 插入银行卡()</text>
<!-- 2. loop 内：输入密码 -->
<line x1="118" y1="122" x2="434" y2="122" class="sq-call" marker-end="url(#se8_call-a)"/>
<rect x="220" y="106" width="114" height="15" rx="2" class="sq-lbl-bg"/>
<text x="277" y="118" text-anchor="middle" class="sq-msg">2. 输入密码(密码)</text>
<!-- 3. loop 内：验证密码 -->
<line x1="445" y1="141" x2="758" y2="141" class="sq-call" marker-end="url(#se8_call-a)"/>
<rect x="528" y="124" width="146" height="15" rx="2" class="sq-lbl-bg"/>
<text x="601" y="136" text-anchor="middle" class="sq-msg">3. 验证密码(卡号, 密码)</text>
<!-- alt 分支 1：[密码正确] -->
<line x1="759" y1="181" x2="446" y2="181" class="sq-ret" marker-end="url(#se8_ret-a)"/>
<rect x="558" y="164" width="84" height="15" rx="2" class="sq-lbl-bg"/>
<text x="600" y="176" text-anchor="middle" class="sq-ret-t">返回验证通过</text>
<line x1="435" y1="200" x2="120" y2="200" class="sq-ret" marker-end="url(#se8_ret-a)"/>
<rect x="196" y="183" width="166" height="15" rx="2" class="sq-lbl-bg"/>
<text x="279" y="195" text-anchor="middle" class="sq-ret-t">显示取款界面(退出循环)</text>
<!-- alt 分支 2：[密码错误] -->
<line x1="759" y1="237" x2="446" y2="237" class="sq-ret" marker-end="url(#se8_ret-a)"/>
<rect x="518" y="220" width="166" height="15" rx="2" class="sq-lbl-bg"/>
<text x="601" y="232" text-anchor="middle" class="sq-ret-t">返回密码错误(满3次锁定)</text>
<line x1="435" y1="256" x2="120" y2="256" class="sq-ret" marker-end="url(#se8_ret-a)"/>
<rect x="194" y="239" width="170" height="15" rx="2" class="sq-lbl-bg"/>
<text x="279" y="251" text-anchor="middle" class="sq-ret-t">提示重新输入(满3次吞卡)</text>
<!-- opt 内：取款 -->
<line x1="118" y1="316" x2="434" y2="316" class="sq-call" marker-end="url(#se8_call-a)"/>
<rect x="192" y="299" width="170" height="15" rx="2" class="sq-lbl-bg"/>
<text x="277" y="311" text-anchor="middle" class="sq-msg">4. 输入金额请求取款(金额)</text>
<line x1="445" y1="337" x2="758" y2="337" class="sq-call" marker-end="url(#se8_call-a)"/>
<rect x="536" y="320" width="132" height="15" rx="2" class="sq-lbl-bg"/>
<text x="602" y="332" text-anchor="middle" class="sq-msg">5. 扣款(卡号, 金额)</text>
<line x1="759" y1="359" x2="446" y2="359" class="sq-ret" marker-end="url(#se8_ret-a)"/>
<rect x="558" y="342" width="84" height="15" rx="2" class="sq-lbl-bg"/>
<text x="600" y="354" text-anchor="middle" class="sq-ret-t">返回扣款成功</text>
<line x1="435" y1="380" x2="120" y2="380" class="sq-ret" marker-end="url(#se8_ret-a)"/>
<rect x="240" y="363" width="76" height="15" rx="2" class="sq-lbl-bg"/>
<text x="278" y="375" text-anchor="middle" class="sq-ret-t">出钞并退卡</text>
</svg>
</div>
</figure>

> **时序图 4 条必查扣分点**
> 1. 对象框顶部必须写 `对象名:类名` 或 `:类名`，且**整体加下划线**；生命线必须是**垂直虚线**。
> 2. **同步调用 = 实线 + 实心三角**；**返回消息 = 虚线 + 开放箭头**（绝不能一去一回全画成实线）。
> 3. 自调用箭头落点处要**错位叠一个小短激活框**。
> 4. 组合框左上角画切角小五边形标签，只有 `alt` 内部画水平虚线。

---

## 六 UML 状态图（第二大题 · 5/5）

### 示范例题：指定对象属性 ——「电影票」对象的「票据状态」

1. 会员选座下单后锁定座位，电影票进入 `待支付` 状态。
2. 若 15 分钟内支付成功，生成取票码，变为 `待取票`；若主动取消或超 15 分钟未付，释放座位，变为 `已取消`（结束）。
3. 在 `待取票` 状态下：若距开场 `>= 2` 小时申请退票，退款并释放座位，变为 `已退票`（结束）；若扫码取票，打印纸质票，变为 `已取票`。
4. 会员检票入场后，变为 `已检票`（结束）。

<figure class="se-card wrap-st">
<figcaption class="se-card-title"><span class="se-card-name">图 6-1：电影票对象「票据状态」属性 — 规范 UML 状态图</span><span class="se-card-sub">● 初始状态必画，◉ 终止状态，圆角框只写静态状态</span></figcaption>
<div class="se-card-scroll">
<svg viewBox="0 0 880 320" class="se-svg" role="img" aria-label="电影票对象票据状态 UML 状态图">
<defs>
<marker id="se9_st-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6.8" markerHeight="6.8" orient="auto">
<path d="M 1 1.2 L 9 5 L 1 8.8" fill="none" stroke="var(--foreground)" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/>
</marker>
</defs>
<!-- ===== 初始状态（实心黑圆，必须有！） ===== -->
<circle cx="30" cy="96" r="9" fill="var(--foreground)"/>
<line x1="39" y1="96" x2="142" y2="96" class="st-arrow" marker-end="url(#se9_st-a)"/>
<text x="90" y="86" text-anchor="middle" class="st-evt">选座下单</text>
<text x="90" y="116" text-anchor="middle" class="st-act">/ 锁定座位</text>
<!-- ===== 主流程状态（圆角矩形，全为静态状态名！） ===== -->
<!-- 状态 1：待支付 -->
<rect x="144" y="72" width="96" height="48" rx="16" class="st-box"/>
<text x="192" y="101" text-anchor="middle" class="st-name">待支付</text>
<line x1="240" y1="96" x2="364" y2="96" class="st-arrow" marker-end="url(#se9_st-a)"/>
<text x="302" y="86" text-anchor="middle" class="st-evt">支付成功</text>
<text x="302" y="116" text-anchor="middle" class="st-act">/ 生成取票码</text>
<!-- 状态 2：待取票 -->
<rect x="366" y="72" width="96" height="48" rx="16" class="st-box"/>
<text x="414" y="101" text-anchor="middle" class="st-name">待取票</text>
<line x1="462" y1="96" x2="582" y2="96" class="st-arrow" marker-end="url(#se9_st-a)"/>
<text x="522" y="86" text-anchor="middle" class="st-evt">扫码取票</text>
<text x="522" y="116" text-anchor="middle" class="st-act">/ 打印纸质票</text>
<!-- 状态 3：已取票 -->
<rect x="584" y="72" width="92" height="48" rx="16" class="st-box"/>
<text x="630" y="101" text-anchor="middle" class="st-name">已取票</text>
<line x1="676" y1="96" x2="752" y2="96" class="st-arrow" marker-end="url(#se9_st-a)"/>
<text x="714" y="86" text-anchor="middle" class="st-evt">检票入场</text>
<!-- 状态 4：已检票 -->
<rect x="754" y="72" width="92" height="48" rx="16" class="st-box"/>
<text x="800" y="101" text-anchor="middle" class="st-name">已检票</text>
<!-- ===== 异常/终结分支状态 ===== -->
<!-- 状态 5：已取消 -->
<rect x="144" y="214" width="96" height="48" rx="16" class="st-end-box"/>
<text x="192" y="243" text-anchor="middle" class="st-name">已取消</text>
<line x1="192" y1="120" x2="192" y2="212" class="st-arrow" marker-end="url(#se9_st-a)"/>
<text x="182" y="160" text-anchor="end" class="st-evt">取消或超时 [超过15分钟]</text>
<text x="182" y="179" text-anchor="end" class="st-act">/ 释放座位</text>
<!-- 状态 6：已退票 -->
<rect x="366" y="214" width="96" height="48" rx="16" class="st-end-box"/>
<text x="414" y="243" text-anchor="middle" class="st-name">已退票</text>
<line x1="414" y1="120" x2="414" y2="212" class="st-arrow" marker-end="url(#se9_st-a)"/>
<text x="424" y="160" text-anchor="start" class="st-evt">申请退票 [距开场 &gt;= 2小时]</text>
<text x="424" y="179" text-anchor="start" class="st-act">/ 退款并释放座位</text>
<!-- ===== 终止状态（套圈实心黑圆） ===== -->
<circle cx="800" cy="238" r="13" fill="var(--card)" stroke="var(--foreground)" stroke-width="1.6"/>
<circle cx="800" cy="238" r="7.5" fill="var(--foreground)"/>
<!-- 三个终点汇聚到终止状态 -->
<line x1="800" y1="120" x2="800" y2="223" class="st-arrow" marker-end="url(#se9_st-a)"/>
<line x1="462" y1="238" x2="785" y2="238" class="st-arrow" marker-end="url(#se9_st-a)"/>
<polyline points="192,262 192,298 800,298 800,253" class="st-arrow" marker-end="url(#se9_st-a)"/>
</svg>
</div>
</figure>

### 3 条拿满分铁律

1. 必须画实心黑圆 **`●` 初始状态**；有明确生命周期终点时画套圈黑圆 **`◉` 终止状态**。
2. 圆角矩形里**只能写静态状态名**（如 `待支付`、`已退票`、`已取消`），**绝不写动作动词**。
3. 转换箭头标注格式为 **`触发事件 [监护条件] / 动作`**；互斥分支条件注意别漏等号（如 `<= 3` 与 `> 3`）。

---

## 七 等价类划分（黑盒测试 · 20 分）

### 示范 A（格式校验型）：《城市电话号码验证》

规则：地区码（空白或 3 位数字）- 前缀（非 `0/1` 开头的 3 位数字 `200~999`）- 后缀（4 位数字 `0000~9999`）。

| 输入条件 | 有效等价类 | 无效等价类 |
| --- | --- | --- |
| 地区码 | (1) 空白<br>(2) 3 位数字 | (5) 含非数字字符；(6) 少于 3 位；(7) 多于 3 位 |
| 前缀 | (3) 200~999 的 3 位数字 | (8) 含非数字字符；(9) 首位为 0；(10) 首位为 1；(11) 少于 3 位(含空)；(12) 多于 3 位 |
| 后缀 | (4) 0000~9999 的 4 位数字 | (13) 含非数字字符；(14) 少于 4 位(含空)；(15) 多于 4 位 |

| 序号 | 测试数据 | 覆盖的等价类 | 期望结果 | 说明 |
| :---: | --- | --- | :---: | --- |
| 1 | `388-4530` | (1),(3),(4) | **有效** | 地区码空白 |
| 2 | `516-388-4530` | (2),(3),(4) | **有效** | 地区码 3 位数字 |
| 3 | `20A-388-4530` | (5) | 无效 | 仅破坏地区码字符类型 |
| 4 | `33-388-4530` | (6) | 无效 | 地区码少于 3 位 |
| 5 | `7777-388-4530` | (7) | 无效 | 地区码多于 3 位 |
| 6 | `516-A88-4530` | (8) | 无效 | 仅破坏前缀字符类型 |
| 7 | `516-088-4530` | (9) | 无效 | 前缀首位为 0 |
| 8 | `516-188-4530` | (10) | 无效 | 前缀首位为 1 |
| 9 | `516-38-4530` | (11) | 无效 | 前缀少于 3 位 |
| 10 | `516-3888-4530` | (12) | 无效 | 前缀多于 3 位 |
| 11 | `516-388-A530` | (13) | 无效 | 仅破坏后缀字符类型 |
| 12 | `516-388-453` | (14) | 无效 | 后缀少于 4 位 |
| 13 | `516-388-45304` | (15) | 无效 | 后缀多于 4 位 |

### 示范 B（多字段 + 多分支型）：《高校新增教师账号》

规则：教师工号为整数 `1001~9999`（非空）；教师职称为 `教授 / 副教授 / 讲师` 三种之一，且**分别计算津贴**（非空）；初始密码 `6~12` 位，仅英文字母和数字（非空）。

| 输入条件 | 有效等价类 | 无效等价类 |
| --- | --- | --- |
| 教师工号 | (1) 整数<br>(2) 范围 1001~9999 | (8) 空；(9) 含非数字字符；(10) 小数；(11) 小于 1001；(12) 大于 9999 |
| 教师职称 | (3) 教授<br>(4) 副教授<br>(5) 讲师 | (13) 空；(14) 其他非法职称（如“助教”） |
| 初始密码 | (6) 长度 6~12 位<br>(7) 仅英文字母和数字 | (15) 空；(16) 1~5 位；(17) 大于 12 位；(18) 含特殊符号或空格 |

| 序号 | 测试数据（工号, 职称, 密码） | 覆盖的等价类 | 期望结果 |
| :---: | --- | --- | --- |
| 1 | `1001, 教授, a123456` | (1),(2),(3),(6),(7) | 有效（按**教授**计算津贴） |
| 2 | `1002, 副教授, b234567` | (1),(2),(4),(6),(7) | 有效（按**副教授**计算津贴） |
| 3 | `1003, 讲师, c345678` | (1),(2),(5),(6),(7) | 有效（按**讲师**计算津贴） |
| 4 | `(空), 教授, a234567` | (8) | 无效 |
| 5 | `100b, 教授, a234567` | (9) | 无效 |
| 6 | `1002.5, 教授, a234567` | (10) | 无效 |
| 7 | `1000, 教授, a234567` | (11) | 无效 |
| 8 | `10000, 教授, a234567` | (12) | 无效 |
| 9 | `1001, (空), a234567` | (13) | 无效 |
| 10 | `1001, 助教, a234567` | (14) | 无效 |
| 11 | `1001, 教授, (空)` | (15) | 无效 |
| 12 | `1001, 教授, a1234` | (16) | 无效 |
| 13 | `1001, 教授, abcd123456789` | (17) | 无效 |
| 14 | `1001, 教授, ab*12345` | (18) | 无效 |

> **两条铁律**：① 若题干对几个合法选项**分别处理**，每个合法选项必须独立编号、独立写 1 条有效用例；② 无效等价类必须**一类一例**，只故意破坏 1 个条件，其余能填合法的地方全部填合法。写完表 1 顺一遍编号，杜绝重号漏号。

---

## 八 100 分钟考场作战卡与自查清单

- **必带物品**：8～10 张空白 A4 纸（草稿 + 答题，考场只发一张试卷并现场装订）、直尺、铅笔与橡皮、黑色签字笔。
- **推荐做题顺序**：**第三题等价类（15 min）→ 第一题 DFD + SC（35 min）→ 第二题 UML 5 件套（50 min，全动笔不留白）**。
- **心态提醒**：100 分钟写不完属于正常现象，考后一般会有调分；优先把每张图的基本结构与规范符号稳稳画出来。

### 交卷前 2 分钟防零分自查

<ul class="se-check">
<li>☐ <strong>DFD</strong>：没有画菱形判断框；所有箭头都是<strong>名词数据</strong>，没有无名箭头。</li>
<li>☐ <strong>DFD</strong>：0/1/2 层加工均已编号；父子图进出箭头的数量、方向、名称一字不差。</li>
<li>☐ <strong>SC 图</strong>：模块编号和名称与 DFD 完全对应，未展开的 1 层加工没有漏掉。</li>
<li>☐ <strong>用例图</strong>：<code>«extend»</code> 从扩展<strong>指回</strong>基础；<code>«include»</code> 从基础指向被包含；泛化空心三角指向父节点。</li>
<li>☐ <strong>用例说明</strong>：已写齐<strong>前置条件、后置条件、基本流、备选流</strong>四项。</li>
<li>☐ <strong>类图</strong>：实心菱形（组合）和空心菱形（聚合）贴在<strong>整体端</strong>，多重度无反写。</li>
<li>☐ <strong>时序图 &amp; 状态图</strong>：时序图对象名带冒号和下划线、返回线为<strong>虚线</strong>；状态图有 <code>●</code> 初始状态且框内只写<strong>静态状态</strong>。</li>
<li>☐ <strong>等价类</strong>：编号连续不重号；每个无效等价类都单独给出 1 条测试用例且期望结果写全。</li>
</ul>
