# GPT-6.3 Astra 指标：规格说明

版本 1.0 · Pine Script v6 · 数据包 schema `gpt-6.3-astra/v1`

本文精确描述指标算了什么，方便人或 GPT-6.3 Astra 核对每一个数字。

---

## 1. 设计原则

| 原则 | 如何落实 |
|---|---|
| 不重绘 | 设置、跟踪单和提醒包只在 `barstate.isconfirmed` 为真时计算，也就是收盘后。 |
| 不偷看未来 | 日线与更高周期取值用 `expr[1]`，并带 `lookahead = barmerge.lookahead_on`，只用已经收盘的更高周期 K。 |
| 模型优先输出 | 每个值都以固定字段名和枚举值写进结构化 JSON。不必靠颜色或图形去读。 |
| 分数透明 | 每个分数是五个已公开因子之和，每个最多 20 分。因子随每份包一起发出。 |
| 人也看得懂 | 同样的值会出现在 Astra 读盘面板和 TradingView 数据窗口。 |

---

## 2. 参数与默认值

| 分组 | 参数 | 默认 |
|---|---|---|
| 信号 | 设置分数阈值 | 70 |
| 信号 | 高波动时拦截设置 | true |
| 信号 | 更高周期 | 240（4h） |
| 信号 | 更高周期 EMA 长度 | 50 |
| 趋势与动量 | 快 / 中 / 慢 EMA | 20 / 50 / 200 |
| 趋势与动量 | 慢均线斜率回看 | 5 根 |
| 趋势与动量 | RSI 长度、超买、超卖 | 14、75、25 |
| 趋势与动量 | ADX / DMI 长度、趋势阈值 | 14、20 |
| 量能与波动 | 成交量均线长度 | 20 |
| 量能与波动 | ATR 长度 | 14 |
| 量能与波动 | ATR 百分位回看、HIGH_VOLATILITY 阈值 | 100、90 |
| 结构与关键位 | 摆动枢轴强度 | 左右各 5 根 |
| 风险地图 | 止损距离 | 1.5 × ATR |
| 风险地图 | 目标 1 / 目标 2 | 1.5R / 3R |
| GPT-6.3 Astra 数据包 | 发送 JSON 包 | 每根收盘 |
| GPT-6.3 Astra 数据包 | 包内最近 K 线数 | 5 |

---

## 3. 使用的指标

| 名称 | 计算 |
|---|---|
| EMA 快 / 中 / 慢 | `ta.ema(close, 20 / 50 / 200)` |
| RSI | `ta.rsi(close, 14)` |
| MACD 柱 | `ta.macd(close, 12, 26, 9)` |
| DI+ / DI- / ADX | `ta.dmi(14, 14)` |
| ATR | `ta.atr(14)` |
| ATR 百分位 | `ta.percentrank(ATR, 100)`，0 到 100 |
| 相对成交量 | `volume / ta.sma(volume, 20)` |
| VWAP | `ta.vwap(hlc3)`，按会话锚定 |
| 前一日高低 | 日线 `high[1]`、`low[1]` |
| 更高周期偏向 | HTF `close[1]` 对比 HTF `EMA(50)[1]`：上方为 UP，下方为 DOWN，相等为 FLAT；所选 HTF 并不高于当前图时为 N/A |

---

## 4. 行情状态（Regime）

按下列顺序判断，先命中先生效。

| 状态 | 条件 |
|---|---|
| `HIGH_VOLATILITY` | ATR 百分位 ≥ 90 |
| `TREND_UP` | 收盘 > 慢 EMA，且慢 EMA 近 5 根上行，且 ADX ≥ 20 |
| `TREND_DOWN` | 收盘 < 慢 EMA，且慢 EMA 近 5 根下行，且 ADX ≥ 20 |
| `RANGE` | 其他情况 |

---

## 5. 共振分数

两个独立分数 `long` 与 `short`，各 0 到 100。五个因子，每个最多 20 分。

### 做多分数

| 因子 | 得分 |
|---|---|
| 趋势 | EMA 快 > 中 +7；中 > 慢 +7；收盘 > 快均线 +6 |
| 动量 | RSI > 50 得 +10（RSI ≥ 75 超买时只 +4）；MACD 柱 > 0 +5；柱上行 +5 |
| 力度 | DI+ > DI- +10；同时 ADX ≥ 20 再 +10 |
| 量能 | 阳线且相对量 ≥ 1.5 得 20；阳线且 ≥ 1.0 得 12；阳线但低于均量得 6；否则 0。品种无成交量（相对量为 na）时两边都得 0 |
| 更高周期 | HTF 偏向 UP 得 20；FLAT 得 10；DOWN 得 0；N/A（HTF 不高于当前图或尚无数据）两边都得 0 |

### 做空分数

完全镜像：EMA 反向、RSI < 50（≤ 25 时只 +4）、MACD 柱 < 0 且下行、DI- > DI+、阴线量能、HTF 偏向 DOWN。

---

## 6. 设置（Setup）

收盘后满足下列条件时触发：

| 设置 | 条件 |
|---|---|
| `LONG_SETUP` | 做多分数向上穿越阈值（本根 ≥ 70，前一根 < 70），且行情不是 TREND_DOWN，且（若开启拦截）不是 HIGH_VOLATILITY |
| `SHORT_SETUP` | 做空分数向上穿越阈值，且行情不是 TREND_UP，且（若开启拦截）不是 HIGH_VOLATILITY |

同一根两边都触发时，两边都不取。与仍开着的跟踪单同向的设置会被忽略，一波行情只出一次信号。反向设置会替换当前跟踪单。

---

## 7. 风险地图与跟踪单

设置触发时，指标在信号棒收盘价开一份跟踪单：

| 字段 | 做多 | 做空 |
|---|---|---|
| 入场 | close | close |
| 止损 | entry − 1.5 × ATR | entry + 1.5 × ATR |
| 风险（R） | entry − initial_stop | initial_stop − entry |
| 目标 1 | entry + 1.5R | entry − 1.5R |
| 目标 2 | entry + 3R | entry − 3R |

之后每根收盘，用该根高低更新状态。**先检查止损**（同一根同时碰到两边时偏保守）。

| 状态 | 含义 |
|---|---|
| `ACTIVE` | 开仓中，尚未触达任何位 |
| `TARGET_1_HIT` | 目标 1 已触，止损从下一根起移到入场价（保本），继续跟踪目标 2 |
| `TARGET_2_HIT` | 目标 2 已触，跟踪结束 |
| `STOPPED` | 目标 1 前触止损，跟踪结束 |
| `STOPPED_AFTER_T1` | 目标 1 后回到保本止损，跟踪结束 |
| `NONE` | 尚无跟踪单 |

反向设置替换开仓中的单；同向设置在开仓期间忽略。1R 始终按开仓时的止损（`initial_stop`）计算，移到保本后不变。面板上的浮动盈亏按「单边成本」参数（手续费 + 滑点，默认 10 bps）扣除开平两边成本后显示净 R，同时给出毛 R。跟踪仍只是给 Astra 的参考，不是回测：不做分批出场，数据包里的价位不扣成本。

---

## 8. K 线解剖

| 字段 | 定义 |
|---|---|
| direction | close > open 为 bull，close < open 为 bear，否则 flat |
| body_pct | abs(close − open) / (high − low) × 100 |
| upper_wick_pct | (high − max(open, close)) / range × 100 |
| lower_wick_pct | (min(open, close) − low) / range × 100 |
| range_atr | (high − low) / ATR |
| close_position_pct | (close − low) / range × 100：100 = 收在最高 |
| gap_pct | (open − 前收) / 前收 × 100 |

<a id="patterns"></a>
### 形态

只看形状。按下列顺序，命中第一个即上报：

| 形态 | 规则 |
|---|---|
| `FLAT` | 最高 = 最低 |
| `BULLISH_ENGULFING` | 阳线，前一根阴线，close ≥ 前开，open ≤ 前收 |
| `BEARISH_ENGULFING` | 镜像 |
| `DOJI` | 实体 ≤ 振幅的 10% |
| `HAMMER` | 下影 ≥ 2 × 实体，且上影 ≤ 振幅的 15% |
| `SHOOTING_STAR` | 上影 ≥ 2 × 实体，且下影 ≤ 振幅的 15% |
| `BULLISH_MARUBOZU` / `BEARISH_MARUBOZU` | 实体 ≥ 振幅的 90% |
| `INSIDE_BAR` | 最高 < 前高，且最低 > 前低 |
| `OUTSIDE_BAR` | 最高 > 前高，且最低 < 前低 |
| `WIDE_RANGE_BULL` / `WIDE_RANGE_BEAR` | 振幅 ≥ 1.8 × ATR |
| `NONE` | 以上皆非 |

---

## 9. 市场结构

摆动高低点是左右各 5 根确认的枢轴（`ta.pivothigh` / `ta.pivotlow`）。枢轴后 5 根才出现，之后不再移动。

| 字段 | 规则 |
|---|---|
| bias `BULLISH` | 最近摆动高 > 前一个，且最近摆动低 > 前一个 |
| bias `BEARISH` | 最近摆动高 < 前一个，且最近摆动低 < 前一个 |
| bias `MIXED` | 其他 |
| event `BREAK_UP` | 收盘向上穿越最近摆动高 |
| event `BREAK_DOWN` | 收盘向下穿越最近摆动低 |

---

## 10. 输出

| 输出 | 位置 |
|---|---|
| JSON 数据包 | 每根收盘一次 `alert()`。Schema 见 [PACKET_SCHEMA.md](PACKET_SCHEMA.md) |
| 静态提醒条件 | 「Astra: LONG setup」「Astra: SHORT setup」 |
| Astra 读盘面板 | 图上信号卡：LONG / SHORT / WAIT、状态、行情、分数、对齐因子（≥12/20）、开仓跟踪单与实时 R、上下文、K 线与结构（完整或精简模式） |
| 数据窗口 | 做多分数、做空分数、行情代码、HTF 偏向、RSI、ADX、相对量、ATR 百分位、跟踪单方向 |
| 图上绘制 | EMA 色带与 EMA 200、前一日高低、VWAP、摆动点、结构突破、带因子提示的 LONG/SHORT 标签、带价格标签的风险/收益仓位框 |

---

## 11. 已知限制

- 分数和形态基于规则。它们描述图表，不预测图表。
- 跟踪单只是参考（无手续费、无滑点、无分批成交）。
- 没有成交量数据的品种（部分指数、部分外汇源）会得到 `null` 量能字段，量能得分也是 0。
- VWAP 与前一日高低在日内图上更有意义。
- Webhook 提醒需要付费 TradingView 套餐并开启两步验证。
<!-- 更高周期数值来自上一根已收盘的棒。 -->
