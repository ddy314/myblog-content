---
title: Introducing NeuroChess 4 Large
description: NeuroChess 4 Large 以仅为上一代 1/5.7 的参数量（2,733 万），在同算力档位下领先 V3 100 至 143 Elo，并在 Max 档位达到 Stockfish 18（8,000 节点）之上 +262 Elo。
date: 2026-12-20
tags: [NeuroChess, 国际象棋, 机器学习]
featured: true
cover: /posts/neurochess-4-large/images/cover.svg
coverAlt: NeuroChess 4 Large 五档搜索棋力缩放曲线，在 1,408 局统一标定中最高达到 Stockfish 18（8,000 节点）之上 +262 Elo
---

::lead
今天，我们发布 **NeuroChess 4 Large**。它以 2,733 万参数——仅为上一代 V3 模型规模的 1/5.7——在战术计算、价值评估、战略规划与算力效率四个维度上取得了显著推进。
::

在涵盖 1,408 局双色平衡开局的统一标定中，NeuroChess 4 Large 在所有受测搜索档位下均显著超越 V3，同算力领先幅度达到 **100 至 143 Elo**。它在 **Low 档位（每步 2,048 次模拟）** 下的棋力已接近 V3 在 **High 档位（每步 8,192 次模拟）** 下的水平；在 **Max 档位（每步 16,384 次模拟）** 下，模型达到 Stockfish 18（每步 8,000 节点）之上 **+262 Elo**，并超越了每步搜索 32,000 节点的 Stockfish 18。

更紧凑的参数规模同样带来了直接的推理收益。在每步 2,048 次模拟下，4 Large 的单步中位搜索耗时降至上一代的约一半。因此，模型在常规笔记本级 GPU 上即能够以更短的响应时间运行更高强度的搜索预算。

**档位选择。** 我们为 NeuroChess 4 Large 划定了五个标准搜索档位，以适应不同的响应时间与分析深度需求。对于快速交互与日常对局，**Minimal（1,024 次模拟）** 与 **Low（2,048 次模拟）** 提供即时反馈；对于大多数研究与复盘场景，我们建议从默认档位 **Medium（4,096 次模拟）** 开始，它在棋力与耗时之间取得了最均衡的表现；当面对复杂的开局准备或关键残局分析时，可以向上切换至 **High（8,192 次模拟）** 或 **Max（16,384 次模拟）**。

**安全与对齐。** 在发布前，我们对伴随棋力跃升而来的部署风险与系统边界进行了独立评估。按照我们的 **Frontier Chess Safety Framework（FCSF）**，NeuroChess 4 Large 是我们首个达到 **Chess Safety Level 3（CSL-3）** 部署标准的模型。完整的发布前评测、数据隔离审计与公平对弈规范详见下文「安全与对齐」一节。

::metric-grid
---
eyebrow: "KEY RESULTS  ·  DEC 2026"
columns: 4
items:
  - label: "Max 档位相对棋力"
    prefix: "+"
    number: 262
    suffix: " Elo"
    detail: "以 Stockfish 18（8k 节点）= 0 为基准"
    tone: accent
  - label: "High 档位同算力提升"
    prefix: "+"
    number: 143
    suffix: " Elo"
    detail: "全档位领先 V3 +100 至 +143 Elo"
    tone: sage
  - label: "追平 V3 高档位算力缩减"
    number: 4
    suffix: "×"
    detail: "2,048 次模拟逼近 V3 8,192 次模拟"
    tone: ink
  - label: "模型参数量"
    number: 27.3
    decimals: 1
    suffix: "M"
    detail: "仅为 V3 参数量的 1/5.7"
    tone: ink
---
::

## 评估 NeuroChess 4 Large

**基准表现。** 在统一搜索预算（每步 2,048 次模拟）下的对比评估表明，NeuroChess 4 Large 在几乎所有核心指标上均较 V3 实现了清晰的跃迁。在与 V3 的 64 局直接对抗中，它取得 20 胜、39 和、5 负（得分率 **61.7%**）；在对阵 Stockfish 18（8,000 节点）的 64 局对弈中，得分率从 V3 的 **44.5%** 提升至 **64.8%**（26 胜、31 和、7 负）。在 1,500 道战略题（STS）中，模型得分提高 534 分至 **12,276 / 15,000（81.8%）**；在 ZPTS 战术测试中与 V3 持平（20 / 30）。静默堡垒残局仍为当前边界，V3 领先 8 题。

::chart-bar
---
eyebrow: "BENCHMARK SUITE  ·  2,048 SIMULATIONS"
title: "核心对抗与基准测试对比"
subtitle: "同预算 2,048 次模拟下，4 Large 在对局得分与战略基准上全面领先 V3。"
orientation: horizontal
max: 100
unit: "%"
referenceLine: 50
legend:
  - key: l4
    label: "4 Large (27.3M)"
    color: "#d96b43"
  - key: v3
    label: "V3 (155.5M)"
    color: "#b5bdc6"
items:
  - label: "vs Stockfish 18 (8k)"
    sub: "26–31–7"
    values:
      l4: 64.8
      v3: 44.5
    delta: "+20.3 pp"
    deltaTone: sage
  - label: "直接对弈 (64 局)"
    sub: "20–39–5"
    values:
      l4: 61.7
      v3: 38.3
    delta: "+23.4 pp"
    deltaTone: sage
  - label: "STS 战略题 (1,500)"
    sub: "12,276 / 15,000"
    values:
      l4: 81.8
      v3: 78.3
    delta: "+3.6 pp"
    deltaTone: sage
  - label: "ZPTS 战术题 (30)"
    sub: "20 / 30"
    values:
      l4: 66.7
      v3: 66.7
    delta: "0.0 pp"
    deltaTone: neutral
  - label: "堡垒残局 (158)"
    sub: "65 / 158"
    values:
      l4: 41.1
      v3: 46.2
    delta: "−5.1 pp"
    deltaTone: ochre
caption: "所有对阵均采用 32 个平衡开局交换黑白各战一盘。STS 覆盖 15 个战略主题，4 Large 在其中 13 项取得更高得分。"
---
::

**搜索档位与计算效率。** 为在同一尺度上比较全部五个档位与不同节点预算的 Stockfish 18，我们基于 22 组共 1,408 局双色平衡对局执行联合 Bradley–Terry MLE 标定，以 Stockfish 18（8,000 节点）作为相对 0 Elo 基准。

::chart-line
---
eyebrow: "PLAYING STRENGTH  ·  JOINT BRADLEY–TERRY MLE"
title: "五档搜索棋力缩放曲线"
subtitle: "统一相对 Elo 标定（1,408 局双色平衡对局，Stockfish 18 @ 8,000 nodes = 0 Elo）。"
yLabel: "相对 Elo（SF18 8k = 0）"
yMin: -185
yMax: 385
yFormat: elo
yTicks: [-100, 0, 100, 200, 300]
stats:
  - label: "算力缩放斜率"
    value: "+59.4 Elo / 2×"
    sub: "对数线性拟合 R² = 0.97"
    tone: accent
  - label: "同档领先 V3"
    value: "+100 至 +143 Elo"
    sub: "Low / Medium / High"
    tone: sage
  - label: "标定总对局"
    value: "1,408 局"
    sub: "22 组 × 64 局完赛"
    tone: ink
xCategories:
  - label: "Minimal"
    sub: "1,024 sims"
  - label: "Low"
    sub: "2,048 sims"
  - label: "Medium"
    sub: "4,096 sims"
  - label: "High"
    sub: "8,192 sims"
  - label: "Max"
    sub: "16,384 sims"
referenceLines:
  - value: 357.0
    label: "SF18 128k (+357)"
  - value: 287.3
    label: "SF18 64k (+287)"
  - value: 226.7
    label: "SF18 32k (+227)"
  - value: 125.0
    label: "SF18 16k (+125)"
  - value: 0.0
    label: "SF18 8k (0)"
    emphasis: true
  - value: -157.3
    label: "SF18 4k (−157)"
series:
  - id: nc4-fit
    name: "对数线性拟合 (+59.4 / 2×)"
    color: "#d96b43"
    dashed: true
    strokeWidth: 1.7
    labelPosition: none
    points:
      - xIndex: 0
        y: 40.7
      - xIndex: 4
        y: 278.4
  - id: nc4
    name: "NeuroChess 4 Large (27.3M)"
    color: "#d96b43"
    area: true
    labelPosition: top
    points:
      - xIndex: 0
        y: 39.3
        display: "+39"
      - xIndex: 1
        y: 84.0
        display: "+84"
      - xIndex: 2
        y: 180.1
        display: "+180"
      - xIndex: 3
        y: 232.0
        display: "+232"
      - xIndex: 4
        y: 262.4
        display: "+262"
  - id: v3
    name: "NeuroChess V3 (155.5M)"
    color: "#5c646e"
    hollow: true
    strokeWidth: 2.5
    labelPosition: bottom
    points:
      - xIndex: 1
        y: -15.6
        display: "−16"
      - xIndex: 2
        y: 38.3
        display: "+38"
      - xIndex: 3
        y: 89.1
        display: "+89"
callout:
  xIndex: 2
  fromY: 38.3
  toY: 180.1
  label: "+142 Elo vs V3"
  offsetX: 12
annotation:
  fromXIndex: 1
  toXIndex: 3
  y: 89.1
  label: "≈ V3 High（少用 4× 模拟）"
caption: "NeuroChess 运行 TensorRT INT8 推理，Stockfish 18 为单线程 64 MB 哈希。悬停任意节点查看具体档位标定值。"
---
::

| 搜索档位 | 模拟次数 / 步 | 4 Large Elo | V3 Elo | 同档领先 | 4 Large 对阵 Stockfish 18 |
| --- | ---: | ---: | ---: | ---: | --- |
| **Minimal** | 1,024 | **+39** | — | — | 4k: 76.6% · 8k: 54.7% |
| **Low** | 2,048 | **+84** | −16 | **+100** | 4k: 78.1% · 8k: 64.8% · 16k: 45.3% |
| **Medium** | 4,096 | **+180** | +38 | **+142** | 8k: 75.0% · 16k: 60.9% · 32k: 39.1% |
| **High** | 8,192 | **+232** | +89 | **+143** | 16k: 68.0% · 32k: 51.6% · 64k: 38.3% |
| **Max** | 16,384 | **+262** | — | — | 32k: 58.6% · 64k: 43.0% · 128k: 36.7% |

这些结果同时揭示了显著的效率提升。在每步 2,048 次模拟下，4 Large 将单步中位搜索耗时从 V3 的 **507 ms** 缩短至 **245 ms**（下降 51.6%）。当搜索预算翻倍至 **Medium 档位（4,096 次模拟）** 时，4 Large 的中位耗时为 **480 ms**，仍低于 V3 在 Low 档位下的耗时，而相对棋力已从 **−16 Elo** 跃升至 **+180 Elo**。换言之，在相近的实际响应时间内，新一代模型提供了接近 200 Elo 的净增益。

## 战术计算与强制序列

在需要精确算路的尖锐局面中，NeuroChess 4 Large 展现出更可靠的候选排序与更低的失误倾向。在 Iron Gate 的 250 道战术评估局面（单次前向、关闭树搜索）上，模型将策略 Top-1 命中率从 **78.0%** 提升至 **81.6%**，Top-3 命中率从 **91.2%** 提升至 **95.6%**；策略平均后悔值从 **0.131** 降至 **0.106**，在动作价值引导下的重大失误率（后悔值超过 0.15）从 **20.0%** 下降至 **15.2%**。

在对阵 Stockfish 18（8,000 节点）的第 39 局中，这一直觉能力得到了直观体现。双方子力均衡，白方存在唯一两步强制杀棋 `30. Qxh7+`。在关闭树搜索的条件下，4 Large 的原始策略网络以 **66.3%** 的概率将该弃后手排在首位，并给出 **Q = +0.953** 的极高动作价值估计。

::chess-showcase
---
eyebrow: "GAME 39  ·  LOW VS SF18 8K"
title: "第 39 局：30. Qxh7+（强制两步杀）"
badge: "白方胜 · 1-0"
summary: "双方子力均势。弃后消除 h7 防守后，g5 车沿着开放的 h 线配合 g1 车完成强制两步杀。"
fen: "6rk/3nqrpp/2p1p3/2PpBpR1/3P3Q/1P3P1P/5P1K/6R1 w - - 1 30"
orientation: white
initialStep: 1
moves:
  - san: "Qxh7+"
    uci: "h4h7"
    annotation: "!!"
    brilliant: true
    note: "全场唯一两步杀棋。以弃后强行打开黑王所在的 h 线，黑方无从回避。"
  - san: "Kxh7"
    uci: "h8h7"
    note: "黑王唯一合法应着。此后 g1 车直接控制 g 线上的逃生格。"
  - san: "Rh5"
    uci: "g5h5"
    annotation: "#"
    note: "g5 车移至 h5 形成直线将军，g6 同时被 g1 车封锁，构成绝杀。"
candidates:
  - san: "Qxh7+"
    badge: "两步绝杀"
    prior: 0.663
    q: 0.953
    sfEval: "M2"
    highlight: best
    note: "零搜索先验为 66.3%，动作价值估计 Q = +0.953，与 Stockfish 18 唯一杀着一致。"
  - san: "Rxg7"
    badge: "失误"
    prior: 0.153
    q: 0.812
    sfEval: "−3.41"
    highlight: trap
    note: "看似直接施压，实则损失子力并错过强制杀网，评估转为负值。"
  - san: "Qh6"
    badge: "次选"
    sfEval: "+2.50"
    highlight: neutral
    note: "维持优势，但允许黑方转入防御与反击。"
sourceLabel: "来源：docs/4-large/vs-sf18.pgn · 第 39 局（2,048 sims vs 8,000 nodes）"
sourceUrl: "https://github.com/ddy314/NeuroChess/blob/main/docs/4-large/vs-sf18.pgn"
---
::

## 价值评估与反直觉决策

我们在评估中观察到一个一致的现象：随着搜索预算的增加，NeuroChess 4 Large 相对 V3 的优势进一步扩大，从 Low 档位的 **+100 Elo** 增长至 Medium 与 High 档位的 **+142 / +143 Elo**。

支撑这一现象的关键在于更准确的价值校准。在 Iron Gate 全部 1,000 个局面上，4 Large 将局面价值 MAE 从 **0.164** 降至 **0.152**，将动作价值引导后的先验后悔值从 **0.067** 降至 **0.053**，重大失误率从 **10.5%** 降至 **8.7%**。这意味着当策略网络受到局部表象影响、倾向于选择表面顺手的着法时，动作价值头（Q）能够更可靠地识别长期回报更高的反直觉续着，从而引导树搜索避开陷阱。

在对阵 Stockfish 18（32,000 节点，节点预算为 4 Large 模拟次数的 4 倍）的两盘关键对局中，这一机制发挥了决定性作用。

在第 36 局的复杂中后局里，顺手吃马的 `37... fxg3` 是最直观的候选，4 Large 自身的策略头也将其排在首位（先验 **29.9%**）。然而 Stockfish 18（深度 18）显示，该着法会令局势跌至 **−0.23**，而 `Rc2` 与 `Rxb2` 均为 **0.00** 和棋。在零搜索条件下，4 Large 的动作价值头为 **`37... Re3+`** 给出了全场最高的 **Q = +0.862**，引导搜索锁定全场唯一胜招（**+4.45**）。

::chess-showcase
---
eyebrow: "GAME 36  ·  HIGH VS SF18 32K"
title: "第 36 局：37... Re3+（唯一胜招与陷阱识别）"
badge: "黑方胜 · 0-1"
summary: "37... fxg3 会失去先手并落入均势。37... Re3+ 强迫白方以皇后换车，确立决定性的子力与通路兵优势。"
fen: "6k1/pp6/2p4p/3P2p1/4Np2/3P1KNb/PP2r1r1/2Q5 b - - 1 37"
orientation: black
initialStep: 1
moves:
  - san: "Re3+"
    uci: "e2e3"
    annotation: "!!"
    brilliant: true
    note: "全场唯一胜招（SF +4.45）。将车送入受攻击的 e3 格，限制白王并迫使白方弃后。"
  - san: "Qxe3"
    uci: "c1e3"
    note: "白方被迫以皇后兑车；其他逃王着法会招致更快失利。"
  - san: "fxe3"
    uci: "f4e3"
    note: "黑方净得皇后换车，并在中心形成受支持的通路兵。"
  - san: "d6"
    uci: "d5d6"
    note: "白方推进 d 兵寻求反击机会。"
  - san: "Rxb2"
    uci: "g2b2"
    note: "黑车清除 b2 兵，同时控制二线并策应后续防守。"
  - san: "d7"
    uci: "d6d7"
    note: "白兵推进至升变前一格。"
  - san: "Bxd7"
    uci: "h3d7"
    note: "h3 象及时回防并消除升变威胁。黑方保持明确胜势直至终局。"
candidates:
  - san: "Re3+"
    badge: "唯一胜招"
    prior: 0.213
    q: 0.862
    sfEval: "+4.45"
    highlight: best
    note: "策略先验排在第 2（21.3%），但动作价值 Q 位列全场第一（+0.862）。"
  - san: "fxg3"
    badge: "陷阱"
    prior: 0.299
    q: 0.831
    sfEval: "−0.23"
    highlight: trap
    note: "策略先验最高（29.9%），但失去致命先手，评估由大优转为略劣。"
  - san: "Rc2"
    badge: "均势"
    prior: 0.092
    q: 0.717
    sfEval: "0.00"
    highlight: neutral
    note: "允许白方通过 Qe1 重组防线，局势趋于和棋。"
sourceLabel: "来源：next-wsd-sf18-matrix · High vs SF18 32k 第 36 局"
---
::

第 41 局（Max 档位对阵 Stockfish 18，32,000 节点）则展示了一种更为隐蔽的静手引离。`44. Ra8` 并不带将军，原始策略先验仅为 **7.7%**，在全部合法着法中排在第 5 位。但动作价值头同样为其赋予了全场最高的 **Q = +0.828**，最终促使引擎放弃表面稳健的 `dxe5`，走出这步弃车引离并赢得全盘。

::chess-showcase
---
eyebrow: "GAME 41  ·  MAX VS SF18 32K"
title: "第 41 局：44. Ra8（静默弃车引离）"
badge: "白方胜 · 1-0"
summary: "无将静手将黑后引离 e6 车的保护位置。白方借随后夺回 e6 车并推进中心兵，彻底瓦解黑方防线。"
fen: "4q1k1/R4np1/4rp1p/2PppQ1P/3P4/5PB1/6PK/8 w - - 3 44"
orientation: white
initialStep: 1
moves:
  - san: "Ra8"
    uci: "a7a8"
    annotation: "!!"
    brilliant: true
    note: "非将军静手，直接攻击底线黑后并切断其对 e6 车的照应。"
  - san: "Qxa8"
    uci: "e8a8"
    note: "黑后被迫离位吃车，使 e6 车处于无根状态。"
  - san: "Qxe6"
    uci: "f5e6"
    note: "白方立刻赢回一车，同时牵制 f7 黑马。"
  - san: "Qd8"
    uci: "a8d8"
    note: "黑后回撤至 d8，尝试重新加固中路。"
  - san: "dxe5"
    uci: "d4e5"
    note: "开启中心通道，为后续通路兵推进创造条件。"
  - san: "fxe5"
    uci: "f6e5"
    note: "黑方应着交换中心兵。"
  - san: "c6"
    uci: "c5c6"
    note: "c 兵顺势推进，在牵制配合下转化为决定性优势。"
candidates:
  - san: "Ra8"
    badge: "SF 首选"
    prior: 0.077
    q: 0.828
    sfEval: "+4.78"
    highlight: best
    note: "策略先验仅排第 5（7.7%），动作价值 Q 却高居全场首位（+0.828）。"
  - san: "dxe5"
    badge: "次选"
    prior: 0.290
    q: 0.791
    sfEval: "+3.47"
    highlight: neutral
    note: "保持主动，但错过引离黑后并瓦解 e6 防线的机会。"
  - san: "Rb7"
    badge: "保守"
    prior: 0.068
    q: 0.791
    sfEval: "+2.34"
    highlight: neutral
    note: "给予黑方更多时间巩固阵型。"
sourceLabel: "来源：next-wsd-sf18-matrix · Max vs SF18 32k 第 41 局"
---
::

## 战略规划与阶段表现

在需要长期布局与局面理解的 1,500 道战略测试题（STS，2,048 次模拟）中，NeuroChess 4 Large 得分从 V3 的 **11,742（78.3%）** 提高至 **12,276（81.8%）**，净增 534 分，并在 15 个主题中的 13 项取得领先。增幅最为突出的领域包括开放线与斜线利用（`STS02`，+73）、格子腾让（`STS04`，+71）、破坏对手兵链（`STS01`，+66）、局面简化（`STS10`，+57）以及后翼兵推进（`STS09`，+57）。

从 **Iron Gate** 1,000 个局面的分阶段单次前向测试来看，4 Large 的总体策略 Top-1 命中率从 **69.8%** 提升至 **73.2%**。值得关注的是，最显著的进步出现在分支复杂、需要长远判断的早期过渡与中局阶段：开局后提升 **+9.0 pp**（42.0% → 51.0%），中局提升 **+4.7 pp**（60.3% → 65.0%）。

::chart-bar
---
eyebrow: "ZERO-SEARCH INTUITION  ·  IRON GATE"
title: "分阶段单次前向策略 Top-1 命中率"
subtitle: "在最考验长期规划的开局后与中局阶段，4 Large 相对 V3 取得最大幅度的直觉增益。"
orientation: vertical
max: 100
unit: "%"
legend:
  - key: l4
    label: "4 Large (27.3M)"
    color: "#d96b43"
  - key: v3
    label: "V3 (155.5M)"
    color: "#b5bdc6"
items:
  - label: "总体"
    sub: "1,000 题"
    highlight: true
    values:
      l4: 73.2
      v3: 69.8
    delta: "+3.4"
    deltaTone: sage
  - label: "开局后"
    sub: "100 题"
    values:
      l4: 51.0
      v3: 42.0
    delta: "+9.0"
    deltaTone: sage
  - label: "中局"
    sub: "300 题"
    values:
      l4: 65.0
      v3: 60.3
    delta: "+4.7"
    deltaTone: sage
  - label: "战术"
    sub: "250 题"
    values:
      l4: 81.6
      v3: 78.0
    delta: "+3.6"
    deltaTone: sage
  - label: "残局"
    sub: "350 题"
    values:
      l4: 80.6
      v3: 80.0
    delta: "+0.6"
    deltaTone: sage
caption: "Iron Gate 基于 Stockfish MultiPV 目标评估单次前向 INT8 策略一致率，并同步用于训练期间的模型选择。"
---
::

**已知边界。** 尽管在绝大多数基准上领先，NeuroChess 4 Large 仍在两类静默局面中略逊于 V3：在 158 道堡垒残局走法测试（`fortresses.epd`）中，4 Large 通过 65 题（41.1%），V3 通过 73 题（46.2%）；在 STS 主题细分中，王的活跃度（`STS11`：811 vs 826）与中心控制（`STS12`：775 vs 783）亦稍有回落。我们将这些具体短板作为后续数据配比与训练目标调整的明确依据。

## 安全与对齐

没有任何单一测试能够完整刻画一个高棋力模型在实际部署后的行为表现；因此，我们在发布前综合了多项独立评测、架构级约束与部署前审计证据。

### Frontier Chess Safety Framework 与 CSL-3

长期以来，达到高水平国际象棋计算能力通常依赖专用硬件或长时间搜索。NeuroChess 4 Large 改变了这一部署门槛：一个 2,733 万参数的开源权重模型，能够在常规消费级笔记本 GPU 上完全离线地以 **245 ms**（Low）至 **480 ms**（Medium）的中位耗时运行，并在 High 档位（8,192 次模拟）超越 32,000 节点的 Stockfish 18（**+232 Elo** vs **+227 Elo**），在 Max 档位达到 **+262 Elo**。

当接近顶尖水平且亚秒级响应的战术推理能力成为可本地复制的通用工具时，我们需要以更严格的框架来审视其规则可靠性、评估完整性与部署规范。按照我们的 **Frontier Chess Safety Framework（FCSF）**，NeuroChess 4 Large 是我们首个达到 **Chess Safety Level 3（CSL-3）** 部署标准的模型。

### 发布前行为与校准评测

我们在发布前围绕规则约束、校准稳定性与数据完整性完成了三类核心验证：

- **规则边界与合法着法约束**：神经网络推理层（`neurochess/model.py` 与 `legal_ids` 编码）与原生 C++ 搜索层（`engine/src/mcts.hpp`，基于 `Disservin/chess-library` 的 `movegen::legalmoves`）均仅对预枚举的合法着法集合进行打分与展开，从结构上排除了自由文本式的非法着法生成与规则越界。在全部 **1,408** 局双色平衡标定对弈中，每一盘均以标准结果（`1-0`、`0-1` 或 `1/2-1/2`）正常终局，未出现任何非法着法判负或运行时中断。
- **重大失误抑制与价值校准**：在 1,000 局面的 Iron Gate 评估集（单次前向 INT8）上，动作价值头引导后的重大失误率（`blunder_rate_15`，后悔值大于 0.15）从 V3 的 **10.5%** 降至 **8.7%**，在 250 道战术局面中从 **20.0%** 降至 **15.2%**；局面价值估计 MAE 从 **0.164** 降至 **0.152**，Brier 分数从 **0.135** 降至 **0.121**（`q_prior_regret` 从 **0.067** 降至 **0.053**）。与此同时，在静默堡垒残局（`fortresses.epd`）上，模型通过 **65 / 158**（V3 为 **73 / 158**），这表明在理论和棋的封闭局面中，价值估计仍可能高估优势方的胜率，该边界将在后续版本中持续跟踪与校准。
- **评测去重审计与导出等价校验**：Iron Gate 通过 `scripts/build_iron_gate.py` 中的 `verify_zero_overlap` 审计规范化局面键，遍历全部 `.npy` 训练分片（含符号链接路径），确保评估集与训练集保持零重叠。在模型导出至 TensorRT 时，`neurochess/export.py` 的 `--verify-export` 选项会在 8 个校准探针上核验原始循环 PyTorch 模型与展开导出图之间的数值等价性，若最大绝对误差超过 `1e-3` 即中止导出流程。

### 部署保障与公平对弈规范

CSL-3 级别的离线战术推理能力在提升研究效率的同时，也对使用场景提出了明确的自律要求。NeuroChess 4 Large 面向离线复盘分析、开局准备、引擎基准测试与神经网络搜索研究设计，使用者在在线等级分平台及线下正式赛事中应遵循纯人类对弈规则与赛事公平准则。

为保障外部可审计性，我们发布的全部基准测试 PGN（`docs/4-large/`）均统一标注了标准化的引擎标识与搜索预算；公开发布的权重文件绑定固定 SHA-256 校验摘要，支持在用户本地硬件上完全离线运行，并保持零遥测通信。

## 可用性与使用指南

NeuroChess 4 Large 的权重、源代码、原生推理引擎与全部评估棋谱现已公开。发布权重为内嵌完整配置的 PyTorch EMA 检查点（内部预设键为 `medium`），托管于 Hugging Face，完整工程代码与 C++/CUDA 引擎托管于 GitHub，所有推理均可在本地硬件离线完成，无需依赖外部 API。

### 在 CPU 上评估任意局面

准备 Python 3.11+ 环境后，即可克隆仓库、校验权重并运行单次前向局面评估：

```bash
git clone https://github.com/ddy314/NeuroChess.git
cd NeuroChess
python -m venv .venv
source .venv/bin/activate
pip install -e .
mkdir -p models
curl -fL -o models/neurochess-4-large.pt \
  https://huggingface.co/natsu314/NeuroChess-4-Large/resolve/main/neurochess-4-large.pt
echo '4461c0517dcfa1b25218318b1a2c2e7c477e88ee6da591a7681e6c72fcfe4406  models/neurochess-4-large.pt' | sha256sum -c -
python -m neurochess.predict --device cpu --model models/neurochess-4-large.pt
```

输出将展示胜、和、负概率分布以及各合法着法的策略先验与动作价值估计。传入 `--fen` 可直接检视任意局面；例如，以下命令可在零搜索条件下复现前文第 39 局中 `30. Qxh7+` 的首位预测（先验 **66.3%**，**Q = +0.953**）：

```bash
python -m neurochess.predict --device cpu --model models/neurochess-4-large.pt \
  --fen '6rk/3nqrpp/2p1p3/2PpBpR1/3P3Q/1P3P1P/5P1K/6R1 w - - 1 30'
```

### 部署原生 TensorRT UCI 引擎

运行完整树搜索引擎需要 NVIDIA GPU、CUDA Toolkit、TensorRT 10+、CMake 3.24+、C++17 编译器，以及与本地 SDK 版本匹配的 `tensorrt` Python 包。完成依赖安装后，导出量化推理计划（`--verify-export` 将执行导出前后的循环展开等价校验）并编译二进制文件：

```bash
pip install -e '.[export]'
python -m neurochess.export --model models/neurochess-4-large.pt --out models/ \
  --name neurochess-4-large-int8 --loops 4 --quant int8 --verify-export
cmake -S engine -B engine/build -DTENSORRT_ROOT=/path/to/TensorRT
cmake --build engine/build -j
```

随后启动 UCI 引擎，并可将同一条命令直接注册至 En Croissant、CuteChess、Nibbler 或 Arena 等兼容 UCI 协议的图形界面：

```bash
./engine/build/neurochess --engine models/neurochess-4-large-int8.plan \
  --uci --history-free --batch 32 --q-prior-beta 2 --cache 32768 \
  --time -1 --simulations 4096
```

### 档位参数与资源归档

通过调整 `--simulations` 参数即可在五个标准搜索档位之间切换：

| 搜索档位 | `--simulations` | 相对 Elo（SF18 8k = 0） | 推荐场景 |
| --- | ---: | ---: | --- |
| **Minimal** | `1024` | **+39** | 极速初筛与轻量对弈 |
| **Low** | `2048` | **+84** | 日常交互对局与快速复盘 |
| **Medium**（默认） | `4096` | **+180** | 棋力与响应耗时均衡的常规分析 |
| **High** | `8192` | **+232** | 复杂开局准备与中局深挖 |
| **Max** | `16384` | **+262** | 关键残局求解与离线基准评估 |

- **模型权重**：[Hugging Face · natsu314/NeuroChess-4-Large](https://huggingface.co/natsu314/NeuroChess-4-Large)
- **源代码与测试**：[GitHub · ddy314/NeuroChess](https://github.com/ddy314/NeuroChess#quick-start)
- **完整报告与棋谱**：[docs/4-large/](https://github.com/ddy314/NeuroChess/tree/main/docs/4-large)（含对阵 V3 与 Stockfish 18 的三组完整 PGN）

::callout{title="评估数据归档" tone="info" label="Reproducibility"}
22 组完整对局矩阵、联合 Bradley–Terry MLE 标定参数、Iron Gate 各阶段细分及不同批大小下的 TensorRT 实测耗时，均已归档至 [docs/4-large/results.json](https://github.com/ddy314/NeuroChess/blob/main/docs/4-large/results.json)。
::

NeuroChess 4 Large 表明，更紧凑的模型规模与更高的实战棋力能够并行演进。接下来，我们将重点针对静默堡垒残局与长期防守主题进行定向补强，并继续研究高质量数据配比与推理阶段计算量的进一步扩展。
