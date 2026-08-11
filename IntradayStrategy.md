# 日内三重过滤交易策略

> 策略名称：VWAP + RSI + MA 三重共振日内策略  
> 适用周期：1分钟 / 5分钟 K线  
> 持仓方式：纯日内，收盘前强制平仓，不持仓过夜

---

## 一、策略概述

本策略结合三个互补指标，要求三重条件同时满足才触发信号，以此过滤掉大多数噪音交易。

| 指标 | 作用 | 解决的问题 |
|------|------|------------|
| VWAP（当日成交量加权均价） | 判断价格相对当日平均成本的位置 | 确定多空方向基准 |
| RSI(9)（9周期相对强弱指数） | 判断短期动能是否刚刚启动 | 避免追入极端超买/超卖 |
| MA(5/20)（5周期与20周期均线） | 确认短期趋势方向 | 提供最终触发信号 |

三个指标各自独立，互不重叠：VWAP 管方向，RSI 管动能，MA 管触发。

---

## 二、指标参数设置

### 2.1 VWAP
- 计算方式：`累计(收盘价 × 成交量) / 累计成交量`
- 重置周期：每个交易日开盘重置
- 用途：价格站上 VWAP 为多头区间，跌破为空头区间

### 2.2 RSI
- 周期：**9**（比标准14更灵敏，适合分钟级日内交易）
- 信号区间：**45 – 55**
  - 该区间代表动能刚刚启动，非极端超买/超卖
  - RSI < 45 或 > 55 时不开新仓，等待动能归位
- 对应代码参数：`rsi_period = 9`

### 2.3 移动均线
- 快线：**MA(5)**，对应 `fast_period = 5`
- 慢线：**MA(20)**，对应 `slow_period = 20`
- 金叉定义：MA5 从下方上穿 MA20
- 死叉定义：MA5 从上方下穿 MA20

---

## 三、买入规则（三重共振做多）

以下三个条件**必须同时满足**，缺一不可：

1. **价格 > VWAP**：当前收盘价站上当日 VWAP，确认多头强势
2. **RSI(9) 在 45–55 区间**：动能刚刚启动，未进入超买
3. **MA5 金叉 MA20**：短期均线上穿长期均线，趋势方向确认

```
买入信号触发条件：
  close > VWAP
  AND 45 <= RSI(9) <= 55
  AND MA5 上穿 MA20（当前 MA5 > MA20，上一根 MA5 <= MA20）
```

**入场方式**：等当根 K 线收盘确认后，下一根 K 线开盘入场（避免假突破）

---

## 四、卖出规则（三重共振做空）

以下三个条件**必须同时满足**：

1. **价格 < VWAP**：当前收盘价跌破当日 VWAP，确认空头强势
2. **RSI(9) 在 45–55 区间**：下跌动能刚刚启动，未进入超卖
3. **MA5 死叉 MA20**：短期均线下穿长期均线，趋势方向确认

```
卖出信号触发条件：
  close < VWAP
  AND 45 <= RSI(9) <= 55
  AND MA5 下穿 MA20（当前 MA5 < MA20，上一根 MA5 >= MA20）
```

**入场方式**：等当根 K 线收盘确认后，下一根 K 线开盘入场

---

## 五、止损与止盈规则

### 5.1 多头止损/止盈
| 项目 | 规则 |
|------|------|
| 止损位 | VWAP 下方 **0.3% – 0.5%** |
| 初始止盈 | 入场价 + 止损距离 × 2（风险回报比 1:2） |
| 移动止盈 | 盈利超过 1R 后，将止损上移至入场价（锁定保本） |

### 5.2 空头止损/止盈
| 项目 | 规则 |
|------|------|
| 止损位 | VWAP 上方 **0.3% – 0.5%** |
| 初始止盈 | 入场价 - 止损距离 × 2（风险回报比 1:2） |
| 移动止盈 | 盈利超过 1R 后，将止损下移至入场价（锁定保本） |

### 5.3 强制离场
- **收盘前 30 分钟**：无论盈亏，全部平仓
- 不持仓过夜，规避隔夜跳空风险

---

## 六、仓位管理

- 单次交易风险：**不超过账户总资金的 1%**
- 仓位计算公式：

```
仓位数量 = (账户资金 × 1%) / (入场价 - 止损价)
```

- 同一时间只持有一个方向的仓位
- 当日亏损超过账户 **2%** 时，停止当日所有交易

---

## 七、信号过滤（不开仓条件）

以下情况即使三重条件满足，也**不开仓**：

| 过滤条件 | 原因 |
|----------|------|
| 开盘前 30 分钟 | 开盘波动剧烈，VWAP 参考意义不足 |
| 收盘前 30 分钟 | 强制离场窗口，不新开仓 |
| 重大数据发布前后 15 分钟 | 流动性异常，滑点风险高 |
| 成交量低于近20根均量的 0.5 倍 | 缺乏流动性，信号可靠性低 |
| 当日账户亏损 > 2% | 触发日内熔断机制 |

---

## 八、对接现有策略框架

### 8.1 参数配置

**MovingAverageStrategy：**
```cpp
ma_strategy.setParam("fast_period", 5);
ma_strategy.setParam("slow_period", 20);
ma_strategy.setParam("min_confidence", 0.1);
```

**RSIStrategy：**
```cpp
rsi_strategy.setParam("rsi_period", 9);
rsi_strategy.setParam("oversold_threshold", 45);
rsi_strategy.setParam("overbought_threshold", 55);
rsi_strategy.setParam("min_hold_periods", 1);
```

**MomentumStrategy（可选，作为辅助确认）：**
```cpp
momentum_strategy.setParam("lookback_period", 20);
momentum_strategy.setParam("breakout_threshold", 0.3);
momentum_strategy.setParam("momentum_threshold", 0.2);
```

### 8.2 ScreenerService 选股条件

```cpp
screener.clearConditions();
screener.addCondition({"日内流动性",  "volume",    ">", 1000000.0}); // 日成交量 > 100万
screener.addCondition({"价格下限",    "price",     ">", 10.0});      // 过滤低价股
screener.addCondition({"波动率上限",  "atr_ratio", "<", 3.0});       // ATR/价格 < 3%
screener.setMinMatchCount(3);
screener.setSortBy(ScreenerService::SortBy::Volume);
```

### 8.3 三重条件判断逻辑

```cpp
void IntradayStrategy::checkSignal() {
    double vwap         = calculateVWAP();
    double rsi          = rsi_filter_.calculateRSI(9);
    double currentPrice = close_prices_.back();
    auto   maSignal     = ma_filter_.generateSignal();

    bool aboveVWAP = (currentPrice > vwap);
    bool rsiMid    = (rsi >= 45.0 && rsi <= 55.0);
    bool maGolden  = (maSignal->getSignal() == SignalType::Buy);
    bool maDead    = (maSignal->getSignal() == SignalType::Sell);

    if (aboveVWAP && rsiMid && maGolden) {
        last_signal_ = SignalType::Buy;
    } else if (!aboveVWAP && rsiMid && maDead) {
        last_signal_ = SignalType::Sell;
    } else {
        last_signal_ = SignalType::Hold;
    }
}
```

---

## 九、参数速查表

| 参数 | 值 | 说明 |
|------|----|------|
| RSI 周期 | 9 | 短周期，日内灵敏度高 |
| RSI 信号区间 | 45 – 55 | 动能启动区 |
| MA 快线 | 5 | 5根K线均线 |
| MA 慢线 | 20 | 20根K线均线 |
| 止损幅度 | VWAP ± 0.3–0.5% | 贴近日内节奏 |
| 风险回报比 | 1 : 2 | 盈亏比下限 |
| 单次风险 | 账户 1% | 仓位管理上限 |
| 日内熔断 | 账户 2% | 当日最大亏损 |
| 强制离场 | 收盘前 30 分钟 | 不持仓过夜 |

---

## 十、策略局限性

- **震荡行情表现弱**：三重条件在横盘市场中难以同时触发，信号频率会大幅下降
- **快速跳空无效**：开盘跳空导致 VWAP 参考价值不足，开盘30分钟内不交易
- **依赖流动性**：成交量不足时 VWAP 被少量大单扭曲，需配合成交量过滤
- **参数敏感性**：RSI 的 45–55 区间在不同品种上可能需要微调（±5个点）
