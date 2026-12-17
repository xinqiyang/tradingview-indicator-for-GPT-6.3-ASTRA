# 数据包 schema：`gpt-6.3-astra/v1`

每根收盘 K 发送一份包（或只在设置与成交更新时发送，取决于「发送 JSON 包」参数）。缺失值用 `null`。价格按品种最小变动单位取整。字符串字段（品种名、周期、状态码）里的 `"`、`\`、换行与制表符都已按 JSON 转义。

完整示例：[`examples/sample_packet.json`](../examples/sample_packet.json)

## 顶层

| 字段 | 类型 | 说明 |
|---|---|---|
| `schema` | string | 固定为 `"gpt-6.3-astra/v1"` |
| `event` | enum | `BAR_CLOSE`、`LONG_SETUP`、`SHORT_SETUP`、`TRADE_UPDATE` |
| `symbol` | string | 交易所前缀 + 代码，例如 `BINANCE:BTCUSDT` |
| `timeframe` | string | TradingView 周期代码：`1`、`15`、`60`、`240`、`D`、`W` |
| `time` | string | K 线收盘时间，ISO 8601 UTC |
| `state_code` | string | 一行摘要：`ASTRA\|TICKER\|TF\|REGIME\|L<long>\|S<short>\|SIDE:STATUS` |
| `candle` | object | 刚收盘的这根 K |
| `recent_candles` | array | 最近 N 根（默认 5），从旧到新，最后一根是当前 K |
| `regime` | enum | `TREND_UP`、`TREND_DOWN`、`RANGE`、`HIGH_VOLATILITY` |
| `trend` | object | EMA 与更高周期偏向 |
| `momentum` | object | RSI 与 MACD |
| `strength` | object | ADX 与 DI |
| `volatility` | object | ATR 及其百分位 |
| `volume` | object | 相对成交量 |
| `structure` | object | 摆动结构 |
| `levels` | object | 关键价位 |
| `scores` | object | 多空共振分数及其因子 |
| `trade` | object | 指标跟踪的交易 |
| `last_setup` | object | 最近一次设置 |

## `candle`

| 字段 | 类型 | 说明 |
|---|---|---|
| `open`、`high`、`low`、`close` | number | 价格 |
| `volume` | number 或 null | 成交量 |
| `direction` | enum | `bull`、`bear`、`flat` |
| `body_pct` | number | 实体占振幅比例 |
| `upper_wick_pct` | number | 上影占振幅比例 |
| `lower_wick_pct` | number | 下影占振幅比例 |
| `range_atr` | number 或 null | 振幅 / ATR |
| `close_position_pct` | number | 收盘在振幅中的位置：0 = 最低，100 = 最高 |
| `gap_pct` | number 或 null | 开盘相对前收，% |
| `closed_above_prev_high` | bool | 收盘 > 前高 |
| `closed_below_prev_low` | bool | 收盘 < 前低 |
| `pattern` | enum | 见 [SPECIFICATION.md](SPECIFICATION.md#patterns) |

## `recent_candles[]`

| 字段 | 类型 | 说明 |
|---|---|---|
| `bars_ago` | int | 0 = 当前 K |
| `o`、`h`、`l`、`c` | number | 价格 |
| `v` | number 或 null | 成交量 |
| `dir` | enum | `bull`、`bear`、`flat` |
| `body_pct` | number | 实体占振幅比例 |
| `range_atr` | number 或 null | 该根振幅 / 当时 ATR |
| `pattern` | enum | 该根形态 |

## `trend`

| 字段 | 类型 | 说明 |
|---|---|---|
| `ema_fast`、`ema_mid`、`ema_slow` | number | 默认 EMA 20、50、200 |
| `stack` | enum | `BULLISH`（快 > 中 > 慢）、`BEARISH`、`MIXED` |
| `slow_slope` | enum | `RISING`、`FALLING`、`FLAT` |
| `htf` | string | 使用的更高周期 |
| `htf_bias` | enum | `UP`、`DOWN`、`FLAT`、`N/A`（所选 HTF 不高于当前图或尚无数据；此时 HTF 因子两边都是 0） |

## `momentum`、`strength`、`volatility`、`volume`

| 字段 | 类型 | 说明 |
|---|---|---|
| `momentum.rsi` | number | RSI 14 |
| `momentum.macd_hist` | number | MACD 柱 |
| `momentum.macd_hist_rising` | bool | 柱子高于上一根 |
| `strength.adx` | number | ADX 14 |
| `strength.di_plus`、`strength.di_minus` | number | 方向指标 |
| `volatility.atr` | number | ATR 14 |
| `volatility.atr_percentile` | number | 近 100 根 ATR 排名，0 到 100 |
| `volume.relative` | number 或 null | 成交量 / 20 均量；品种无成交量时为 null，量能因子两边都是 0 |

## `structure` 与 `levels`

| 字段 | 类型 | 说明 |
|---|---|---|
| `structure.bias` | enum | `BULLISH`、`BEARISH`、`MIXED` |
| `structure.event` | enum | `BREAK_UP`、`BREAK_DOWN`、`NONE` |
| `structure.last_swing_high` | number 或 null | 最近确认的摆动高点 |
| `structure.last_swing_low` | number 或 null | 最近确认的摆动低点 |
| `levels.prev_day_high` | number 或 null | 前一日高点 |
| `levels.prev_day_low` | number 或 null | 前一日低点 |
| `levels.vwap` | number 或 null | 当日 VWAP |

## `scores`

| 字段 | 类型 | 说明 |
|---|---|---|
| `long`、`short` | int | 0 到 100 |
| `threshold` | int | 当前使用的设置阈值 |
| `long_factors`、`short_factors` | object | `trend`、`momentum`、`strength`、`volume`、`htf`，各 0 到 20 |

## `trade` 与 `last_setup`

| 字段 | 类型 | 说明 |
|---|---|---|
| `trade.side` | enum | `LONG`、`SHORT`、`NONE`（最近跟踪单方向） |
| `trade.status` | enum | `ACTIVE`、`TARGET_1_HIT`、`TARGET_2_HIT`、`STOPPED`、`STOPPED_AFTER_T1`、`NONE` |
| `trade.entry`、`trade.stop`、`trade.target_1`、`trade.target_2` | number 或 null | 跟踪单价位。`stop` 是当前止损：目标 1 命中后移到 `entry`（保本） |
| `trade.initial_stop` | number 或 null | 开仓时的止损，不随保本移动；1R = \|entry − initial_stop\| |
| `trade.bars_since_entry` | int 或 null | 开仓后已过多少根 |
| `last_setup.side` | enum | `LONG`、`SHORT`、`NONE` |
| `last_setup.bars_ago` | int 或 null | 距上次设置多少根 |

## 版本

破坏性变更会换新 schema 名（`gpt-6.3-astra/v2`）。Astra（或你的机器人）读包前应先检查 `schema`。
<!-- 这里的字段名与示例数据包一致。 -->
