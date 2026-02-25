# MT5 黄金交易 EA（XAUUSD_TrendEA）

这是一个用于 MetaTrader 5 的黄金（默认 `XAUUSD`）趋势跟随 EA：`XAUUSD_TrendEA.mq5`。

## 交易逻辑（你要的核心）

### 1) 入场逻辑
- 在 `InpTimeframe`（默认 M15）上计算 EMA 快慢线：
  - 快线：`EMA(FastMAPeriod=20)`
  - 慢线：`EMA(SlowMAPeriod=50)`
- 使用已收盘K线判断交叉（避免当前K线抖动）：
  - 金叉：做多
  - 死叉：做空
- 可选大周期趋势过滤（默认开启）：
  - 在 `TrendFilterTF`（默认 H1）上计算 `EMA(200)`
  - 仅当 H1 收盘价在 EMA200 上方才允许做多；下方才允许做空。

### 2) 风控与仓位
- 初始止损：`SL = ATR(14) * SL_ATR_Multiplier`（默认 2.0）
- 初始止盈：`TP = ATR(14) * TP_ATR_Multiplier`（默认 3.0）
- 仓位按风险百分比计算（默认 1%）：
  - 使用账户 `Equity` 计算风险金额
  - 按品种 tick value/tick size 推导每手亏损
  - 自动按最小手数、最大手数、手数步进归一化
- 点差过滤：超过 `MaxSpreadPoints` 不开仓
- 交易时段过滤：仅在 `TradeStartHour ~ TradeEndHour` 交易（服务器时间）

### 3) 持仓管理
- 可选保本止损（默认开启）：
  - 盈利达到 `ATR * BreakEvenATRMultiplier` 后把 SL 推到开仓价
- 可选 ATR 移动止损（默认开启）：
  - 多单：`SL = 当前价 - ATR * TrailATRMultiplier`
  - 空单：`SL = 当前价 + ATR * TrailATRMultiplier`
- `OnePositionOnly=true` 时：同一时间只保留一个本 EA 仓位；反向信号会先平后反手。

## 我建议你继续改的方向（优化意见）

1. **加入“新闻过滤”**  
   避开美联储、非农、CPI 等高波动时段，降低突发滑点风险。

2. **加入“每日最大亏损阈值”**  
   例如当日回撤达到 2%~3% 后停止交易，防止连续亏损。

3. **加入“分批止盈”**  
   例如 50% 仓位在 1R 平仓，剩余仓位用追踪止损吃趋势尾段。

4. **按市场状态切换参数**  
   震荡期降低交易频率（加 ADX/布林带过滤），趋势期提高止盈倍数。

5. **滑点与成交失败重试机制**  
   实盘里很常见，可增加下单失败后的有限重试与日志标签。

6. **参数分账户/分经纪商模板化**  
   不同黄金合约点值、最小手数差异大，建议按券商维护参数 preset。

## 安装方法

1. 打开 MT5，点击 `文件 -> 打开数据文件夹`。
2. 将 `XAUUSD_TrendEA.mq5` 复制到 `MQL5/Experts/` 目录。
3. 在 MetaEditor 中编译该 EA。
4. 回到 MT5 导航器，将 EA 挂到图表（建议 `XAUUSD`）。
5. 开启 `自动交易`。

## 主要参数

- `InpSymbol`：交易品种，默认 `XAUUSD`
- `InpTimeframe`：信号周期，默认 `M15`
- `FastMAPeriod` / `SlowMAPeriod`：快慢 EMA 周期
- `ATRPeriod`：ATR 周期
- `RiskPercent`：每笔风险百分比
- `UseHigherTFTrendFilter` / `TrendFilterTF` / `TrendFilterMAPeriod`：大周期趋势过滤
- `UseBreakEven` / `BreakEvenATRMultiplier`：保本止损
- `UseTrailingStop` / `TrailATRMultiplier`：ATR 移动止损
- `MaxSpreadPoints`：最大允许点差（点）
- `TradeStartHour` / `TradeEndHour`：交易时段（服务器时间）
- `MagicNumber`：EA 魔术号

## 风险提示

本 EA 仅供学习与研究，请先在模拟盘回测和前向测试，验证后再考虑实盘使用。
