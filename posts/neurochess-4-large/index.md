---
title: Introducing NeuroChess 4 Large
description: 仅用上一代 1/5.7 的参数（2,733 万），在同算力档位下领先 V3 100 至 143 Elo；用四分之一搜索量逼近 V3 高算力棋力，最高跃升至 Stockfish 18（8k 节点）之上 +262 Elo。
date: 2026-12-20
tags: [NeuroChess, 国际象棋, 机器学习]
featured: true
cover: /posts/neurochess-4-large/images/cover.svg
coverAlt: NeuroChess 4 Large 五档搜索棋力跃升曲线，在 1,408 局统一标定中最高达到 Stockfish 18（8k 节点）之上 +262 Elo
---

::lead
今天，我们正式发布 **NeuroChess 4 Large** —— 迄今为止我们最强大、最高效的国际象棋模型。它用 **2,733 万参数**（仅为上一代 V3 的 1/5.7）实现了跨代棋力跃升，在所有受测算力档位下全面超越 V3，并重新定义了神经网络棋力与搜索预算的边界。
::

在过去很长一段时间里，国际象棋引擎的进步主要依赖更快的节点吞吐与更深层的树搜索。**NeuroChess 4 Large** 走了一条更锋利的路：通过更强的全局局面直觉与动作价值判断，让每一次网络前向推理都承载更远的计算视野。

在涵盖 **1,408 局**双色平衡开局的统一标定中，4 Large 相对上一代 V3 在同算力档位下领先 **+100 至 +143 Elo**；它仅用 **Low（2,048 次模拟）** 便逼近了 V3 在 **High（8,192 次模拟）** 下的棋力水平。随着搜索预算从 **Minimal** 提升到 **Max**，模型每翻倍一次模拟量平均获得 **+59.4 Elo** 的稳定增益，最终在 **Max（16,384 次模拟）** 档位达到 Stockfish 18（8,000 节点）之上 **+262 Elo**。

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
  - label: "追平 V3 高档位搜索节省"
    number: 4
    suffix: "×"
    detail: "2,048 sims 逼近 V3 8,192 sims"
    tone: ink
  - label: "模型参数量"
    number: 27.3
    decimals: 1
    suffix: "M"
    detail: "比 V3 小 5.7×，单步搜索快 2.1×"
    tone: ink
---
::

## 新的棋力前沿

为了让不同计算预算下的表现可以直接对比，我们将 NeuroChess 4 Large 划分为五个搜索档位：**Minimal（1,024 sims）**、**Low（2,048 sims）**、**Medium（4,096 sims）**、**High（8,192 sims）** 与 **Max（16,384 sims）**。所有对局均采用 32 个平衡开局交换黑白各战一盘（每组 64 局），通过联合 Bradley–Terry MLE 在 **22 组共 1,408 局**完整对局上统一标定相对 Elo。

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

各档位完整成绩如下：

| 搜索档位 | 模拟次数 / 步 | 4 Large Elo | V3 Elo | 同档领先 | 4 Large 对阵 Stockfish 18 |
| --- | ---: | ---: | ---: | ---: | --- |
| **Minimal** | 1,024 | **+39** | — | — | 4k: 76.6% · 8k: 54.7% |
| **Low** | 2,048 | **+84** | −16 | **+100** | 4k: 78.1% · 8k: 64.8% · 16k: 45.3% |
| **Medium** | 4,096 | **+180** | +38 | **+142** | 8k: 75.0% · 16k: 60.9% · 32k: 39.1% |
| **High** | 8,192 | **+232** | +89 | **+143** | 16k: 68.0% · 32k: 51.6% · 64k: 38.3% |
| **Max** | 16,384 | **+262** | — | — | 32k: 58.6% · 64k: 43.0% · 128k: 36.7% |

最值得注意的一点是：**算力越高，4 Large 与 V3 之间的差距反而越宽。** 在 Low 档位 4 Large 领先 100 Elo（直接对弈 20 胜 39 和 5 负，得分率 **61.7%**）；到达 Medium 与 High 档位后，优势进一步拉开到 **+142 / +143 Elo**。在 Max 档位，4 Large 已经稳稳站在 Stockfish 18（32,000 节点，+227 Elo）之上，面对 64,000 与 128,000 节点时仍能拿下 43.0% 与 36.7% 的高和棋韧性。

## 战略理解与全局直觉的全面突破

棋力的代际跨越不仅体现在对局得分，也清晰地反映在战略测试集和单次前向局面评估中。

::chart-bar
---
eyebrow: "BENCHMARK SUITE  ·  2,048 SIMULATIONS"
title: "对抗成绩与经典题库对比"
subtitle: "同预算 2,048 sims 下，4 Large 在对阵表现与战略理解上全面领跑，堡垒残局仍有提升空间。"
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
caption: "STS 覆盖 15 个战略主题，4 Large 在其中 13 项超越 V3，总分净增 +534 分。"
---
::

如果关掉树搜索，只看神经网络在 **Iron Gate** 1,000 个局面上的第一眼直觉（单次前向 INT8 策略 Top-1），4 Large 的提升呈现出一个非常有意思的分布：

::chart-bar
---
eyebrow: "ZERO-SEARCH INTUITION  ·  IRON GATE"
title: "分阶段单次前向策略 Top-1 命中率"
subtitle: "越是分支繁杂、依赖长期规划的局面阶段，4 Large 的直觉提升越显著。"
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
caption: "Iron Gate 基于 Stockfish MultiPV 目标评估单次前向策略一致率，同时用于训练期间的模型选择。"
---
::

在最考验全局判断的**开局后过渡（+9.0 pp）**与**复杂中局（+4.7 pp）**，4 Large 取得了最大幅度的领先。这恰好解释了它为何能用四分之一的搜索预算逼近 V3 高档位棋力 —— 当神经网络在根部就更准确地识别出真正有价值的候选计划时，树搜索再也无需在低质分支上浪费算力。

在纯静默的堡垒残局（`fortresses.epd`）上，V3 仍以 **73 / 158（46.2%）** 领先 4 Large 的 **65 / 158（41.1%）**。这一明确短板已被纳入下一代训练数据的重点定向补强。

## 实战中的“神之一手”

比起平均得分，更能直观展现模型棋感跃迁的，是它在真实对局中面对 Stockfish 18 时抓出的决定性妙手。下面三个局面全部摘自本次发布的真实对局棋谱，所有候选评估均为 **4 Large 零搜索原始输出** 与 **Stockfish 18（深度 18）** 的对照结果。

### 案例一：第一眼直觉，弃后两步绝杀

对阵 Stockfish 18（8k 节点）的第 39 局中，双方子力完全均势。常规思路会先考虑吃子或巩固阵型，而 4 Large 在**关闭树搜索**的状态下就以 **66.3%** 的压倒性先验直接锁定全场唯一两步杀棋：`30. Qxh7+!!`。

::chess-showcase
---
eyebrow: "GAME 39  ·  LOW VS SF18 8K"
title: "30. Qxh7+!! —— 弃后强杀"
badge: "白方胜 · 1-0"
summary: "黑王被双车与白象封死在底角，弃后撬开 h7 后，g5 车沿着开放线直接给出绝杀。"
fen: "6rk/3nqrpp/2p1p3/2PpBpR1/3P3Q/1P3P1P/5P1K/6R1 w - - 1 30"
orientation: white
initialStep: 1
moves:
  - san: "Qxh7+"
    uci: "h4h7"
    annotation: "!!"
    brilliant: true
    note: "全场唯一两步绝杀。白后看似白送，实则黑王无路可逃，被迫迎车。"
  - san: "Kxh7"
    uci: "h8h7"
    note: "黑王唯一合法应着；白方 g1 车随后沿着开放 g 线封锁黑王逃生格。"
  - san: "Rh5"
    uci: "g5h5"
    annotation: "#"
    note: "绝杀。g5 车移至 h5 形成直线将军，g1 车同时封锁 g6，黑王无处可逃。"
candidates:
  - san: "Qxh7+"
    badge: "唯一绝杀"
    prior: 0.663
    q: 0.953
    sfEval: "M2"
    highlight: best
    note: "零搜索先验高达 66.3%，动作价值 Q = +0.953。"
  - san: "Rxg7"
    badge: "陷阱误着"
    prior: 0.153
    q: 0.812
    sfEval: "−3.41"
    highlight: trap
    note: "表面凶悍，实则丢子且错失杀网，评估瞬间翻负。"
  - san: "Qh6"
    badge: "常规"
    sfEval: "+2.50"
    highlight: neutral
    note: "保持明显优势，但给予黑方喘息与反击机会。"
sourceLabel: "来源：docs/4-large/vs-sf18.pgn · 第 39 局（2,048 sims vs 8,000 nodes）"
sourceUrl: "https://github.com/ddy314/NeuroChess/blob/main/docs/4-large/vs-sf18.pgn"
---
::

### 案例二：直觉陷阱里唯一胜招，车入虎口强迫弃后

面对强出 4 倍节点数的 Stockfish 18（32,000 节点），第 36 局进入极度锋利的混战。此时白方 d5-e4 兵马纠缠，**顺手吃马 `37... fxg3` 是最容易踩中的诱人陷阱** —— 哪怕 4 Large 自己的原始策略先验也把它排在第一（29.9%）。但 **动作价值头（Q）** 敏锐地给出了全场最高分 **`+0.862`** 给 **`37... Re3+!!`**，引导搜索果断避开平局，强迫白后离位。

::chess-showcase
---
eyebrow: "GAME 36  ·  HIGH VS SF18 32K"
title: "37... Re3+!! —— 唯一胜招"
badge: "黑方胜 · 0-1"
summary: "白王暴露在中心，37... fxg3 看似赢子却让白方反扑至均势甚至占优；唯有把车拍进 e3 强迫弃后，才能锁定胜局。"
fen: "6k1/pp6/2p4p/3P2p1/4Np2/3P1KNb/PP2r1r1/2Q5 b - - 1 37"
orientation: black
initialStep: 1
moves:
  - san: "Re3+"
    uci: "e2e3"
    annotation: "!!"
    brilliant: true
    note: "唯一赢棋手（SF +4.45）。白王被双车与兵锁死，几乎被迫以白后换车。"
  - san: "Qxe3"
    uci: "c1e3"
    note: "白方若走 Kf4 等着法则更快崩盘，只能忍痛弃后吃车。"
  - san: "fxe3"
    uci: "f4e3"
    note: "黑方净赚皇后换车并形成致命中心通路兵。"
  - san: "d6"
    uci: "d5d6"
    note: "白方孤注一掷推进 d 兵寻找最后一线生机。"
  - san: "Rxb2"
    uci: "g2b2"
    note: "黑车冷静扫清 b2，同时盯紧 d7 与后翼空间。"
  - san: "d7"
    uci: "d6d7"
    note: "白兵冲到升变前一格。"
  - san: "Bxd7"
    uci: "h3d7"
    note: "h3 象精准回防斩断升变希望，黑方手握压倒性物质与局面优势直至赢下全盘。"
candidates:
  - san: "Re3+"
    badge: "全场唯一胜"
    prior: 0.213
    q: 0.862
    sfEval: "+4.45"
    highlight: best
    note: "原始先验仅排第 2，但动作价值 Q 全场最高（+0.862），成功纠偏策略。"
  - san: "fxg3"
    badge: "直觉陷阱"
    prior: 0.299
    q: 0.831
    sfEval: "−0.23"
    highlight: trap
    note: "看似顺手吃马，实则失去致命先手，评估瞬间从大胜跌回略劣。"
  - san: "Rc2"
    badge: "和棋"
    prior: 0.092
    q: 0.717
    sfEval: "0.00"
    highlight: neutral
    note: "白方得以通过 Qe1 化解攻势，双方重回均势。"
sourceLabel: "来源：next-wsd-sf18-matrix · High vs SF18 32k 第 36 局"
---
::

### 案例三：不带将军的静默弃车引离

最高水平的战术往往并不带将军。第 41 局（Max 档对阵 Stockfish 18 @ 32,000 节点），黑方 e6 车死守要道、e8 后控制底线。4 Large 的策略先验只给 `44. Ra8` 排了 **第 5 名（7.7%）**，但它的 **动作价值头却赋予全场最高 `Q = +0.828`** —— 最终引导搜索走出这步冷峻的静默弃车引离。

::chess-showcase
---
eyebrow: "GAME 41  ·  MAX VS SF18 32K"
title: "44. Ra8!! —— 静默弃车引离"
badge: "白方胜 · 1-0"
summary: "无将静手将黑后拖离中心防线，白方借吃回 e6 车的同时激活中路通路兵，直接瓦解黑方防线。"
fen: "4q1k1/R4np1/4rp1p/2PppQ1P/3P4/5PB1/6PK/8 w - - 3 44"
orientation: white
initialStep: 1
moves:
  - san: "Ra8"
    uci: "a7a8"
    annotation: "!!"
    brilliant: true
    note: "无将静手，直指黑后。黑方一旦被迫应招，e6 车便彻底失去根基。"
  - san: "Qxa8"
    uci: "e8a8"
    note: "黑后被迫离开防线吃车，暴露 e6。"
  - san: "Qxe6"
    uci: "f5e6"
    note: "白方立刻夺回一车，同时牵制 f7 黑马、控制黑王外围。"
  - san: "Qd8"
    uci: "a8d8"
    note: "黑后仓促回防 d8，试图稳住中路。"
  - san: "dxe5"
    uci: "d4e5"
    note: "打开中心通道，为通路兵推进铺路。"
  - san: "fxe5"
    uci: "f6e5"
    note: "黑方被迫换兵。"
  - san: "c6"
    uci: "c5c6"
    note: "白方 c 兵如利剑直插腹地，配合 f7 牵制锁定巨大胜势并拿下对局。"
candidates:
  - san: "Ra8"
    badge: "SF 唯一首选"
    prior: 0.077
    q: 0.828
    sfEval: "+4.78"
    highlight: best
    note: "先验仅排第 5（7.7%），却拿到全场最高 Q（+0.828），展现了动作价值头的深层纠偏力。"
  - san: "dxe5"
    badge: "次选"
    prior: 0.290
    q: 0.791
    sfEval: "+3.47"
    highlight: neutral
    note: "稳健占优，但错过引离黑后、瓦解 e6 防线的决定性时机。"
  - san: "Rb7"
    badge: "保守"
    prior: 0.068
    q: 0.791
    sfEval: "+2.34"
    highlight: neutral
    note: "局面依旧主动，但黑方得以喘息重组。"
sourceLabel: "来源：next-wsd-sf18-matrix · Max vs SF18 32k 第 41 局"
---
::

## 更紧致的智能，更广阔的搜索视野

在棋力大幅超越 V3 的同时，NeuroChess 4 Large 将参数量从 **1.555 亿** 压缩到了 **2,733 万（缩小 5.7×）**。这一紧致规模让它得以保持同样的等效计算深度，并把同样的树搜索开销压低了一半以上：在每步 2,048 次模拟下，搜索中位耗时从 V3 的 **507 ms** 降至 **245 ms**；将模拟量翻倍到 Medium 档位（4,096 次模拟），中位耗时为 **480 ms**，依然快于 V3 的 Low 档位。

::callout{title="完整评估数据" tone="info" label="Benchmarks"}
完整的 22 组对局得分矩阵、Bradley–Terry MLE 标定值、Iron Gate 分阶段细分以及不同批大小下的 TensorRT 实测计时，均已随公开棋谱一并归档于 [docs/4-large/results.json](https://github.com/ddy314/NeuroChess/blob/main/docs/4-large/results.json)。
::

## 现已开放

从今天起，**NeuroChess 4 Large** 完整开放权重、代码、推理引擎与所有基准对局棋谱，全部推理均可在本地硬件离线运行。

- **模型权重**：[Hugging Face · natsu314/NeuroChess-4-Large](https://huggingface.co/natsu314/NeuroChess-4-Large)（PyTorch EMA 权重，内嵌完整配置）
- **源代码与快速上手**：[GitHub · ddy314/NeuroChess](https://github.com/ddy314/NeuroChess#quick-start)（含 CPU 单步评估与原生 C++/CUDA UCI 编译指南）
- **五档搜索预设**：启动 UCI 引擎时调整 `--simulations` 即可在 `1024`（Minimal）、`2048`（Low）、`4096`（Medium）、`8192`（High）与 `16384`（Max）之间自由切换
- **完整发布报告与棋谱**：[docs/4-large/](https://github.com/ddy314/NeuroChess/tree/main/docs/4-large)（含对阵 V3 与 Stockfish 18 的三组完整 PGN）

## 下一步

NeuroChess 4 Large 证明了一件清晰的事：**更紧致、直觉更敏锐的神经网络，能够比单纯堆叠参数和蛮力搜索走得更远。** 接下来，我们会重点补强静默堡垒残局理解，并继续沿着高质量数据与更强推理扩展曲线往前推进。

棋局还远没有结束。
