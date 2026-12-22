# 井字棋 · 最佳策略探索器

> Tic-Tac-Toe Optimal Play Explorer — 纯静态 HTML 的交互式井字棋最优策略可视化应用。

**🌐 在线体验：[https://tic-tac-toe.leidun.pp.ua](https://tic-tac-toe.leidun.pp.ua)**

## 概述

本项目通过 **Minimax 算法**穷举井字棋所有合法局面（5,478 种），计算每个状态的最优评估值，并以动画形式展示双方按最佳策略对弈的完整路径。

### 核心特性

- **单文件静态页面** — 无需 Worker、KV 或任何服务端，直接用浏览器打开 `index.html` 即可运行
- **预计算查找表内联** — Minimax 穷举结果（裁剪后 3,315 条目）直接嵌入 HTML，以空间换时间，浏览器端零计算、纯查表
- **零依赖** — 无构建步骤、无 npm 依赖，可部署到任意静态托管（GitHub Pages、Cloudflare Pages、Nginx 等）
- **两种游戏模式** — 体验不同视角下的最优博弈

## 游戏模式

### 模式一：你选第一步

用户点击棋盘任意一格作为 X 的开局，程序随机展示一条双方均走最优策略的路径。
结果永远是 **平局** — 因为井字棋在双方最优下无法制胜。

### 模式二：电脑先手（挑战模式）

电脑（X）在中心或四角随机落子，用户选择 O 的第二手位置：
- 若选择不当 → X 获胜，并提示哪些位置才能保平
- 若选择正确 → 平局，夸赞你的眼力

## 技术架构

```
构建时（离线一次性）
  ├─ Minimax 记忆化穷举 → 完整查找表 (10,956 条目)
  ├─ 裁剪至最优路径可达状态 (3,315 条目)
  ├─ 遍历 3^9 配置统计合法局面 (5,478 种)
  └─ 结果内联进 index.html 的 window.__DATA__

浏览器加载 index.html
  ├─ 读取 window.__DATA__，minimax() = 纯查表 O(1)
  ├─ 随机选择最优着法生成路径
  └─ SVG 动画逐步展示
```

## 项目结构

```
├── index.html   # 自包含页面：样式 + HTML + 预计算数据 + 查表游戏逻辑
├── LICENSE
└── README.md
```

## 使用与部署

本地直接双击打开 `index.html`，或起一个静态服务器：

```bash
python3 -m http.server 8000
# 访问 http://localhost:8000
```

部署时把 `index.html` 放到任意静态托管服务的根目录即可，例如：

- **GitHub Pages**：仓库 Settings → Pages → 选择分支根目录
- **Cloudflare Pages**：直接上传包含 `index.html` 的目录
- **Nginx / Caddy**：将 `index.html` 放入站点根目录

## 数据说明

| 指标 | 数值 |
|------|------|
| 合法局面总数 | 5,478 |
| X 胜终局 | 626 |
| O 胜终局 | 316 |
| 平局终局 | 16 |
| 进行中局面 | 4,520 |
| 完整 Minimax 查找表 | 10,956 条目 |
| 裁剪后内联查找表 | 3,315 条目（约 52 KB JSON） |

## 工作原理

1. **Minimax 穷举**：从空棋盘递归搜索所有可能走法，X 最大化得分，O 最小化得分
2. **记忆化**：用 `棋盘状态 + 当前轮次` 作为 key 缓存评估值，避免重复计算
3. **深度感知评分**：快赢优于慢赢、慢输优于快输，使必败方也会封堵即时威胁
4. **合法性检验**：遍历 3⁹ = 19,683 种配置，排除 X/O 数量不合理、双方同时三连等非法状态
5. **最优路径裁剪**：只保留游戏中实际可达的最优路径状态及其子节点评估值，从 10,956 裁剪至 3,315 条目
6. **数据内联**：统计结果与裁剪后的查找表以 `window.__DATA__` 形式写入静态 HTML，浏览器端零计算
7. **最优路径生成**：给定起始局面，每步从所有最优着法中随机选一个，生成带有多样性的最优路径

---

# Tic-Tac-Toe · Optimal Play Explorer

> An interactive tic-tac-toe optimal strategy visualization app built as a single static HTML file.

**🌐 Live Demo: [https://tic-tac-toe.leidun.pp.ua](https://tic-tac-toe.leidun.pp.ua)**

## Overview

This project uses the **Minimax algorithm** to enumerate all legal tic-tac-toe positions (5,478 states), compute the optimal evaluation value for each state, and display the complete optimal play path with animations.

### Key Features

- **Single static HTML file** — no Worker, no KV, no server; just open `index.html` in a browser
- **Inlined pre-computed lookup table** — Minimax results (3,315 pruned entries) are embedded in the HTML; space-for-time, zero client-side computation
- **Zero dependencies** — no build step, no npm packages; works on any static host
- **Two game modes** — experience optimal play from different perspectives

## Game Modes

### Mode 1: You Pick the First Move

Click any cell on the board as X's opening move. The program randomly displays a path where both sides play optimally.
The result is always a **draw** — because tic-tac-toe cannot be won under optimal play from both sides.

### Mode 2: Computer Goes First (Challenge Mode)

The computer (X) plays first at the center or a random corner. You choose O's second move:
- If you choose poorly → X wins, with hints showing which positions would have secured a draw
- If you choose correctly → Draw, with praise for your sharp eye

## Architecture

```
Build time (offline, once)
  ├─ Minimax memoized exhaustive search → full lookup table (10,956 entries)
  ├─ Prune to game-reachable optimal paths (3,315 entries)
  ├─ Scan 3^9 configurations → 5,478 legal positions
  └─ Embed results into window.__DATA__ in index.html

Browser loads index.html
  ├─ Read window.__DATA__, minimax() = pure table lookup O(1)
  ├─ Randomly pick among optimal moves to generate a path
  └─ SVG animation step-by-step display
```

## Usage & Deployment

Open `index.html` directly, or serve it locally:

```bash
python3 -m http.server 8000
# Visit http://localhost:8000
```

Deploy by placing `index.html` at the root of any static host (GitHub Pages, Cloudflare Pages, Nginx, Caddy, etc.).

## Data Summary

| Metric | Value |
|--------|-------|
| Total legal positions | 5,478 |
| X-win terminal states | 626 |
| O-win terminal states | 316 |
| Draw terminal states | 16 |
| In-progress states | 4,520 |
| Full Minimax lookup table | 10,956 entries |
| Pruned inlined lookup table | 3,315 entries (~52 KB JSON) |

## How It Works

1. **Minimax exhaustive search**: Recursively explores all possible moves from the empty board — X maximizes score, O minimizes score
2. **Memoization**: Uses `board state + current turn` as a cache key for evaluation values, avoiding redundant computation
3. **Depth-aware scoring**: Faster wins beat slower wins; slower losses beat faster losses, so a losing side still blocks immediate threats
4. **Legality checking**: Iterates through 3⁹ = 19,683 configurations, filtering out states with invalid X/O counts or simultaneous three-in-a-rows
5. **Optimal path pruning**: Retains only game-reachable optimal path states and their child evaluation values, reducing from 10,956 to 3,315 entries
6. **Data inlining**: Stats and the pruned lookup table are embedded as `window.__DATA__` in the static HTML — zero computation in the browser
7. **Optimal path generation**: Given a starting position, randomly selects among optimal moves at each step, creating diverse optimal paths
