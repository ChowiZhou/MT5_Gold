# MT5 黄金交易 EA（XAUUSD_TrendEA）

本仓库提供一个可直接编译使用的 MT5 EA：`XAUUSD_TrendEA.mq5`。  
该版本已按你图片里的设计思路落地为：**H1 主决策 + H4 方向辅助 + Pullback/重启挂单 + 分批止盈 + 保本 + 追踪 + 日内风控分档 + UI状态输出**。

## 核心实现（对应设计要点）

- 主逻辑周期：`H1`（仅新 H1 K 线评估开新仓）。
- 趋势过滤：
  - H1：`EMA20/EMA50` + ADX/DI + ATR 比率。
  - H4：`EMA50` vs `EMA200` 作为方向辅助。
- 触发方式：
  - 回调到 EMA20~EMA50 区域后，挂 `BuyStop/SellStop` 触发（可选 M15 微触发）。
- 风控：
  - 风险分档：`NORMAL / CONSERVATIVE / LOCK`。
  - 日内亏损软阈值、硬阈值、连续亏损冷却。
  - 手数按风险资金 + stop distance + tickvalue/ticksize 自动计算。
  - 保证金占用上限 + 总风险暴露上限二次约束。
- 持仓管理：
  - TP1（1R）部分止盈 + 移到保本（可包含成本）。
  - TP2（2R）再部分止盈。
  - 剩余仓位 ATR 追踪止损。
  - 时间止损（N 根 H1 后仍未达到阈值则离场）。
- UI：
  - Compact / Standard 两种文本输出（`Comment` 面板）。
  - 输出 Equity、今日盈亏、风险模式、状态、阻断原因、点差等。
- 手动快捷键（图表激活时）：
  - `O`：交易开关 ON/OFF
  - `C`：平掉本 EA 全部仓位并取消挂单
  - `L`：立即切到 LOCK

---

## 快速安装

1. 打开 MT5 → `文件` → `打开数据文件夹`。
2. 把 `XAUUSD_TrendEA.mq5` 放到 `MQL5/Experts/`。
3. 在 MetaEditor 编译。
4. 回到 MT5，将 EA 挂到 `XAUUSD` 图表。
5. 允许自动交易。

---

## 主要参数（建议先用默认值）

### 交易与框架
- `Inp_TradingEnabled`：启动时交易总开关。
- `InpSymbol`：交易品种（默认 `XAUUSD`）。
- `InpTF_Main`：主框架周期（默认 H1）。
- `Inp_UseM15Trigger`：是否启用 M15 微触发。
- `Inp_AllowOnlyWhenH4Disagree`：是否允许 H1/H4 不一致时（降档）也交易。

### 风险管理
- `Inp_RiskPct_Normal`：Normal 风险比例。
- `Inp_RiskPct_Conservative`：Conservative 风险比例。
- `Inp_DailyLossSoft`：日内软阈值（触发 Conservative）。
- `Inp_DailyLossHard`：日内硬阈值（触发 Lock）。
- `Inp_ConsecLossLimit`：连续亏损触发冷却阈值。
- `Inp_CooldownHours`：冷却时长（小时）。
- `Inp_MaxMarginUsedPct`：保证金占比上限。
- `Inp_MaxTotalRiskExposurePct`：总风险暴露上限。
- `Inp_MaxOpenPositions`：最大同时持仓数。

### 过滤器
- `Inp_ADX_Min`
- `Inp_DI_Diff_Min`
- `Inp_ATR_Ratio_Min`（ATR14/ATR50）
- `Inp_SpreadMax_kATR`（点差/ATR 上限）
- `Inp_VolSpike_kATR`（波动异常过滤）

### 持仓管理
- `Inp_SL_ATR_Mult`
- `Inp_TP1_R`
- `Inp_TP2_R`
- `Inp_ClosePct1`
- `Inp_ClosePct2`
- `Inp_Trail_ATR_Mult`
- `Inp_TimeStop_BarsH1`
- `Inp_BE_IncludeCosts`

### 挂单与标识
- `Inp_PendingExpire_H1Bars`
- `Inp_Magic`
- `Inp_Tag`

### UI
- `Inp_UI_Compact`
- `Inp_UI_RefreshSec`

---

## 建议的实盘前验证清单

- 先回测 2~3 年，再做至少 2~4 周模拟盘前向。
- 检查不同券商的 `tick_value/tick_size/最小手数/步进` 差异。
- 检查部分平仓在你的账户类型是否受限。
- 若点差过滤过严，可适当放宽 `Inp_SpreadMax_kATR`。
- 若触发过少，可降低 `Inp_ADX_Min` 或放宽回调条件。

---

## 风险提示

此 EA 仅用于学习与策略开发参考，不构成投资建议。请务必在模拟盘充分验证后再考虑实盘。
