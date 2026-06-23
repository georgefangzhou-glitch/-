# 量化笔试题二 —— 成交量标准差因子周频策略 + 参数平原

本目录是笔试题二的完整交付：环境部署、成交量标准差（std）因子复现、周频选股回测、参数平原寻优。

```
quiz2/
├── universe.py            # 回测股票池（沪深300成分股快照，约 297 只）
├── volume_std_weekly.py   # 成交量标准差因子周频策略（含 run_backtest 入口）
├── param_plateau.py       # 参数平原寻优（网格回测 + 热力图 + 稳健参数推荐）
├── results/               # 回测/寻优产物（CSV、PNG、pickle）
└── README.md              # 本文档
```

---

## 一、环境部署（题目第 1 部分）

> 题目要求基于 Anaconda 配置环境。本机未安装 conda，采用与 conda 等价的 **Python venv 虚拟环境**
> 部署（Python 3.14 + pip）。下方同时给出 **Anaconda 等价命令**，提交时按你的环境二选一即可。

### 1.1 venv 方式（本次实际采用）

```powershell
# 项目根目录：d:\下载\rqalpha-master\rqalpha-master
python -m venv .venv
.\.venv\Scripts\Activate.ps1

# rqalpha 用 setuptools_scm 从 git tag 取版本号；本地是源码包（非 git 仓库），
# 需把版本号【仅作用于 rqalpha】注入，否则会污染依赖 rqrisk 的构建。
$env:SETUPTOOLS_SCM_PRETEND_VERSION_FOR_RQALPHA = "5.5.1"
pip install -e .
```

### 1.2 Anaconda 等价命令（提交可用）

```bash
conda create -n rqalpha python=3.10 -y
conda activate rqalpha
set SETUPTOOLS_SCM_PRETEND_VERSION_FOR_RQALPHA=5.5.1   # Windows
# export SETUPTOOLS_SCM_PRETEND_VERSION_FOR_RQALPHA=5.5.1  # macOS/Linux
pip install -e .
```

### 1.3 下载行情数据 bundle

```bash
rqalpha download-bundle          # 从 ricequant CDN 下载月度更新的免费 bundle（约 960MB）
# 数据落地在 ~/.rqalpha/bundle/（stocks.h5 / indexes.h5 / futures.h5 / funds.h5）
```

### 1.4 运行示例策略（验证部署成功）

```bash
rqalpha run -f rqalpha/examples/buy_and_hold.py \
  -s 2014-01-01 -e 2016-01-01 --account stock 100000 -bm 000300.XSHG
```

> 部署遇到的两个坑（已解决，记录备查）：
> 1. `SETUPTOOLS_SCM_PRETEND_VERSION`（全局）会泄漏到依赖 `rqrisk` 的源码构建，导致版本号不一致、
>    pip 回退到老版本 `rqrisk 1.0.10`，其 `versioneer.py` 依赖已被新版 setuptools 移除的 `pkg_resources`
>    而构建失败。改用 **包级**变量 `SETUPTOOLS_SCM_PRETEND_VERSION_FOR_RQALPHA` 即可。
> 2. `talib` 不是 rqalpha 必需依赖（仅 macd/golden_cross 等示例用到）；本策略只用 numpy，无需安装 TA-Lib。

---

## 二、成交量标准差因子周频策略（题目第 2 部分）

### 2.1 因子定义

对股票池中每只股票，取最近 `window`（默认 **20**）个交易日的【日成交量】序列，
计算其样本标准差（`np.std(volume, ddof=1)`）作为因子值：

```
factor_i = std( volume_{i, t-window+1}, ..., volume_{i, t} )
```

成交量波动越剧烈，因子值越大。

### 2.2 选股 / 调仓规则

- **调仓频率**：每周第一个交易日开盘后（`scheduler.run_weekly(rebalance, tradingday=1)`）；
- **选股**：股票池内按因子值【降序】排名，取前 `top_pct`（默认 **10%**）；
- **持仓**：目标股票【等权】，其余持仓清空。

### 2.3 运行

```bash
# 方式一：编程式（推荐，自动启用 sys_analyser 出指标 + 收益曲线图）
python -m quiz2.volume_std_weekly

# 方式二：命令行
rqalpha run -f quiz2/volume_std_weekly.py
```

产物：`quiz2/results/volume_std_w20_p10.pkl`（完整结果）、`...png`（收益曲线）。

### 2.4 回测结果（window=20, top_pct=10%, 2014-01-01 ~ 2016-01-01）

<!-- RESULTS_BASELINE -->
初始资金 1000 万，等权持仓，基准沪深300。股票池剔除 21 只换股/合并股票后约 290 只。

| 指标 | 策略 | 基准(沪深300) |
|---|---|---|
| 年化收益 | **22.67%** | — |
| 累计收益 | 48.65% | 60.13% |
| 夏普比率 | 0.650 | — |
| 最大回撤 | 48.19% | — |
| Alpha | −0.0557 | — |
| Beta | 1.033 | — |
| Sortino | 0.854 | — |
| 年化波动率 | 34.12% | — |
| 日胜率 | 53.17% | — |

> 解读：成交量标准差因子 Beta≈1.03、Alpha 略负，本质是"放大波动、跟随大盘"的高波动组合，
> 在 2014–2016（含 2015 牛熊切换）整体跑输沪深300。这与因子逻辑一致——成交量波动大的股票
> 往往是高换手、高 Beta 的活跃股。结论：**该因子单独使用 Alpha 不显著**，需要靠第三部分的参数
> 寻优找到相对稳健的参数区间（见下）。收益曲线见 `results/volume_std_w20_p10.png`。

---

## 三、参数平原寻优（题目第 3 部分）

### 3.1 为什么是"参数平原"而非"单点最优"

网格上夏普最高的单个格子，往往是对历史噪声的**过拟合**——参数稍变，绩效骤降，
是"孤立尖峰"，实盘易失效。**参数平原**指参数空间中一片【绩效又高又平稳】的连续区域；
落在平原中心的参数对扰动不敏感、鲁棒性强，更可能在样本外延续表现。

### 3.2 方法

1. 在 `window ∈ {5,10,15,20,25,30,40,60}` × `top_pct ∈ {5%,10%,15%,20%,30%}` 网格逐格回测；
2. 收集夏普、年化收益、最大回撤，存 `results/param_grid.csv`；
3. 画指标热力图（`heatmap_sharpe.png` / `heatmap_annual.png`）直观看平原；
4. 用 **3×3 邻域均值** 平滑夏普曲面定位平原中心：
   `plateau_score = 邻域均值(sharpe) − 0.5 × 邻域std(sharpe)`，
   既要高（均值大）又要平（std 小），取分数最高者为稳健推荐。

### 3.3 运行

```bash
python -m quiz2.param_plateau            # 默认网格（40 次回测）
python -m quiz2.param_plateau --quick    # 3x3 小网格快速验证
```

### 3.4 寻优结果

<!-- RESULTS_PLATEAU -->
**Sharpe 矩阵**（行=window 回看窗口，列=top_pct 选股比例，2014–2016）：

| window＼top_pct | 5% | 10% | 15% | 20% | 30% |
|---|---|---|---|---|---|
| **5**  | 0.02 | 0.36 | 0.51 | 0.66 | 0.77 |
| **10** | 0.56 | 0.71 | 0.62 | 0.68 | 0.83 |
| **15** | 0.70 | 0.62 | 0.70 | 0.74 | 0.81 |
| **20** | 0.73 | 0.65 | 0.75 | 0.76 | 0.81 |
| **25** | 0.80 | 0.75 | 0.80 | 0.79 | 0.79 |
| **30** | 0.82 | 0.75 | 0.86 | 0.82 | 0.83 |
| **40** | **1.03** | 0.92 | 0.91 | 0.92 | 0.96 |
| **60** | 0.98 | 0.96 | 1.02 | 1.01 | 0.98 |

- **单点最优**：`window=40, top_pct=5%`，Sharpe = **1.027**，年化 38.4%。
- **参数平原推荐（稳健）**：`window=60, top_pct=5%`，Sharpe = 0.981，
  邻域均值 = 0.972，邻域 std = 0.038，plateau_score = 0.953。

**结论（参数寻优）：**

1. **回看窗口 window 是主导参数**：window 越大表现越好且越稳——`window∈{40,60}` 整条带
   Sharpe 稳定在 0.91~1.03（深绿"平原"），而 `window∈{5,10}` 极不稳定（5/5% 的 Sharpe 仅 0.02）。
   经济含义：用更长窗口估计的成交量标准差更平滑、噪声更小，选出的"高波动股"更稳定。
2. **选股比例 top_pct 在高 window 区不敏感**：在 window=40/60 时，top_pct 从 5% 到 30% 的 Sharpe
   只在 0.91~1.02 间小幅波动——说明平原沿 top_pct 方向也足够宽，参数容错度高。
3. **为什么不取单点最优 40/5%？** 它 Sharpe(1.03) 虽最高，但紧邻的 30/5% 只有 0.82，是"孤立尖峰"，
   参数稍变就回落，过拟合风险大。**平原推荐 60/5%** 落在 window=40~60 这片又高又平的连续区域中心，
   对参数扰动不敏感，更可能在样本外延续表现——这正是"参数平原"优于"单点最优"的核心。

**产物：**
- `results/param_grid.csv` —— 40 组参数的夏普/年化/累计/回撤明细
- `results/heatmap_sharpe.png` —— 夏普热力图（蓝框=平原推荐）
- `results/heatmap_annual.png` —— 年化收益热力图
- `results/heatmap_plateau_mean.png` —— 3×3 邻域均值平滑后的"平原"热力图

> 备注：参数寻优是在【同一历史区间】上做的网格评估，用于演示参数平原方法论；严谨的做法应进一步用
> **样本内/样本外（train/test）切分**或 **walk-forward** 验证平原参数的样本外稳健性，可作为后续延伸。
