设计并实现一个“可扩展的交易分析与策略平台”（前端 + C++后端），用于辅助股票与期权交易决策。系统需具备工程级架构设计能力，强调高扩展性、模块解耦和可复用性。

---

# 【一、总体目标】

构建一个支持以下能力的交易辅助平台：

1. 支持交易标的：

   * 股票（正股）
   * 期权（Option）

2. 支持交易类型（以策略形式抽象，不写死）：

   * 日内交易（高频/分钟级）
   * 趋势波段交易（中长周期）

3. 核心流程必须统一为：

   数据 → 筛选 → 策略 → 风控 → 执行 → 回测 → 展示

---

# 【二、核心架构要求（必须实现）】

## ✅ 1. 事件驱动架构（Event-Driven Architecture）

系统必须基于事件驱动模型构建：

* 引入 EventBus（事件总线）
* 模块之间禁止直接调用，必须通过事件通信
* 支持异步 + 可扩展

---

## ✅ 2. 标准事件定义（必须实现）

至少包含以下事件结构：

* MarketEvent（行情数据）
* ScreenerEvent（筛选结果）
* SignalEvent（策略信号）
* RiskEvent（风控结果）
* OrderEvent（订单执行）
* PortfolioEvent（账户/持仓变化）

每个事件必须包含：

* timestamp
* symbol
* account_id（支持多账户）

---

## ✅ 3. 核心模块职责

### MarketDataService

* 封装行情接口（模拟或对接长桥 C++ API）
* 推送 MarketEvent

---

### ScreenerService

* 对市场数据进行筛选
* 输出候选标的（ScreenerEvent）

---

### StrategyEngine

* 输入：MarketEvent / ScreenerEvent
* 输出：SignalEvent（Buy / Sell / Hold）
* 支持策略插件化（可扩展）

---

### RiskManager（风控模块）

* 输入：SignalEvent
* 输出：RiskEvent（是否允许交易）
* 支持规则：

  * 最大仓位
  * 最大回撤
  * 风险敞口

---

### ExecutionEngine

* 输入：RiskEvent
* 执行交易（模拟或真实）
* 输出 OrderEvent

---

### PortfolioManager

* 管理账户资金、持仓
* 输出 PortfolioEvent

---

### BacktestingEngine（回测模块）

* 使用历史数据重放事件流
* 输出收益曲线、最大回撤、胜率等

---

# 【三、技术选型要求】

## 前端：

* React + TypeScript
* UI：TailwindCSS + shadcn/ui
* 图表：

  * TradingView Lightweight Charts 或 ECharts
* 状态管理：Zustand 或 Redux Toolkit

要求：

* 组件化设计
* 支持扩展（策略 / 指标 / 模块）

---

## 后端（C++）：

* 框架：Drogon（推荐）或 Crow
* 必须实现：

  * REST API
  * WebSocket（实时数据推送）
* 使用现代 C++（C++17 或以上）

---

# 【四、前端功能模块】

## 1. Dashboard（总览）

* 市场概览
* 策略表现
* 账户资产

---

## 2. Screener（筛选器）

支持：

* 股票筛选
* 期权筛选（IV / Greeks）

条件包括：

* 技术指标（MACD / RSI / KDJ）
* 成交量 / 涨跌幅
* 波动率

---

## 3. Chart（图表系统）

* K线图（分钟 / 日线）
* 技术指标叠加
* 多标的对比
* 时间轴缩放/拖动

---

## 4. Strategy Panel（策略面板）

* 策略选择
* 参数调整
* 实时信号展示

---

## 5. Signal Dashboard（信号面板）

* 实时信号
* 历史信号
* 盈亏统计

---

## 6. Options 模块（期权）

* 期权链（Option Chain）
* Greeks 展示（Delta/Gamma等）
* IV 分析

---

# 【五、策略系统设计（关键）】

策略必须遵循统一接口：

Strategy:
input: 市场数据（MarketEvent）
params: 参数（可调）
output: SignalEvent

要求：

* 支持动态加载策略（插件式）
* 支持参数优化（可用于回测）

示例策略：

* 均线交叉策略
* RSI 超买超卖策略
* 动量突破策略

---

# 【六、扩展性要求（必须支持）】

系统必须支持未来无侵入扩展：

1. 新策略（无需修改核心代码）
2. 新风控规则
3. 多账户支持
4. 参数优化（Grid Search / 自动调参）
5. 新指标（技术分析）

---

# 【七、数据接口（长桥 API）】

* 后端封装长桥 C++ API
* 提供统一数据接口
* 支持：

  * 实时行情
  * 历史数据
  * 期权链数据

（如果无法直接接入，可模拟数据）

---

# 【八、输出要求】

请输出完整工程设计与示例代码，包括：

1. 系统整体架构（文字说明）

2. 事件驱动流程图（文字描述）

3. 前端项目目录结构

4. 后端 C++ 项目目录结构

5. 核心代码示例：

   * EventBus 实现（线程安全）
   * 一个策略实现（如均线策略）
   * 一个风控模块
   * 一个 REST API
   * 一个 WebSocket 推送
   * 一个前端图表组件

6. 说明系统如何支持扩展（策略/风控/多账户）

---

# 【九、质量要求】

* 代码结构清晰
* 模块解耦
* 易于维护
* 可扩展性优先于短期实现
* UI 简洁但专业（类似交易终端）

---

# 【十、加分项（如能实现更好）】

* 事件回放系统（用于调试）
* 策略性能分析（Sharpe Ratio等）
* 插件系统（策略热加载）
* 简单权限系统（多用户）

### ============================================================
### 长桥开放平台 API 配置
### ============================================================

### API 配置（行情和交易使用相同的密钥）
LONGPORT_APP_KEY=42852f29afe3b3228a6ecfbbaa819684
LONGPORT_APP_SECRET=6df67588ff5ccf295bab97b2db62b968153145866fc1254f3ee1f752193fea56
LONGPORT_ACCESS_TOKEN=m_eyJhbGciOiJSUzI1NiIsImtpZCI6ImQ5YWRiMGIxYTdlNzYxNzEiLCJ0eXAiOiJKV1QifQ.eyJpc3MiOiJsb25nYnJpZGdlIiwic3ViIjoiYWNjZXNzX3Rva2VuIiwiZXhwIjoxNzg1Njg3ODA1LCJpYXQiOjE3Nzc5MTE4MDYsImFrIjoiNDI4NTJmMjlhZmUzYjMyMjhhNmVjZmJiYWE4MTk2ODQiLCJhYWlkIjoyMDcxNTkzOCwiYWMiOiJsYl9wYXBlcnRyYWRpbmciLCJtaWQiOjE0NzgzMzUwLCJzaWQiOiJoQ21kVVlQTjZKeUhSOXpDd01PazZ3PT0iLCJibCI6MywidWwiOjAsImlrIjoibGJfcGFwZXJ0cmFkaW5nXzIwNzE1OTM4In0.mDdyVNL4M10HJY-hRz4WCGtQbePnFuWwLjNsQR6n_Do8DAd84Yn_BZ0myhvEuHlsTRhluK5T398q14CVIYigJIULxOfBVG8Q_CFIUDOpokKeak6uy0bmKNwvl19QYb0GUaDFwbnakn8gIwK8FkrtVNELUYCjjqcCXQvczm_-6VzBUWU1p1Y7L-_vJ5KwSp7fzGBsgmHSAANk-gAxJpWXAd2cED4m8qO35XoKYwsogoWYluLWmsoEXpb0TTN2_1VhmOHp3I34rdC4y_00zV5JVSBaZGCFTtt1lrjkRqER9mlj0nbUuqSI_uBiGdteBGfx6Tj6LUDvlJ3rB47AS2fZ4yd37FVjda_xipPMwooOA-zs_Y7vTVCs7BqKR8kD8Egl29U_TAMYGymW-2PUiuxf__0EDfVe3wI519nqw3b4LkmY-aaSqMHMxZdqTQXD8orfbQfJcgcShQjJe_XlZxup1kjdFTm4nBri-OYIAD00qIaDkYJV7EBuOraxtshkmx3QNerqnl63OT2tWd3SNbsGtH7b_k8jqu3bnLQf2BSxCMqCyE-iWb74ZVJK0vOeuR3PIwo-V_Hfh-_aPpAMW9IKmckzLCSU8oN_Mzq4dgme276bELoFdMx2QO2wqcBhAv1XRBAmP_hay4wu1VnoolnFfScHG2VyDXDJTdSqrtHcZvA

### 注意：长桥开放平台中，行情API和交易API使用相同的密钥
### 系统会自动使用上述密钥初始化行情上下文和交易上下文
### 无需单独配置交易API密钥
