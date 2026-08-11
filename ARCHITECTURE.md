# 交易分析与策略平台

## 系统架构

```
┌─────────────────────────────────────────────────────────────────┐
│                         前端 (React + TypeScript)                │
├──────────┬──────────┬──────────┬──────────┬──────────┬──────────┤
│Dashboard │ Screener │  Chart   │ Strategy │  Signal  │ Options  │
└────┬─────┴────┬─────┴────┬─────┴────┬─────┴────┬─────┴────┬─────┘
     │          │          │          │          │          │
     └──────────┴──────────┴──────────┴──────────┴──────────┴──────────┘
                                    │
                         ┌──────────▼──────────┐
                         │   WebSocket / REST   │
                         └──────────┬──────────┘
                                    │
┌───────────────────────────────────▼───────────────────────────────────┐
│                        后端 (C++ Drogon Framework)                      │
├──────────────┬──────────────┬──────────────┬──────────────┬────────────┤
│EventBus      │ MarketData   │ Screener     │ Strategy     │ Risk       │
│(事件总线)    │ Service      │ Service      │ Engine       │ Manager    │
├──────────────┴──────────────┴──────────────┴──────────────┴────────────┤
│Execution     │ Portfolio    │ Backtesting  │ LongPort SDK             │
│Engine        │ Manager      │ Engine       │ (长桥行情/交易)           │
└──────────────┴──────────────┴──────────────┴───────────────────────────┘
```

## 事件驱动流程

```
MarketEvent → ScreenerEvent → SignalEvent → RiskEvent → OrderEvent → PortfolioEvent
     │                                                    ↑
     └────────────────────────────────────────────────────┘
                              (反馈)
```

## 目录结构

```
trader/
├── backend/                      # C++ 后端
│   ├── CMakeLists.txt
│   ├── config.yaml              # Drogon配置
│   ├── main.cpp                 # 入口
│   ├── controllers/            # 控制器
│   │   ├── MarketController.h
│   │   ├── StrategyController.h
│   │   ├── OrderController.h
│   │   └── PortfolioController.h
│   ├── services/               # 服务模块
│   │   ├── EventBus.h          # 事件总线
│   │   ├── MarketDataService.h
│   │   ├── ScreenerService.h
│   │   ├── StrategyEngine.h
│   │   ├── RiskManager.h
│   │   ├── ExecutionEngine.h
│   │   └── PortfolioManager.h
│   ├── events/                 # 事件定义
│   │   ├── BaseEvent.h
│   │   ├── MarketEvent.h
│   │   ├── ScreenerEvent.h
│   │   ├── SignalEvent.h
│   │   ├── RiskEvent.h
│   │   ├── OrderEvent.h
│   │   └── PortfolioEvent.h
│   ├── strategies/            # 策略实现
│   │   ├── IStrategy.h         # 策略接口
│   │   ├── MovingAverageStrategy.h
│   │   ├── RSIStrategy.h
│   │   └── MomentumStrategy.h
│   ├── longport/              # 长桥SDK封装
│   │   └── LongPortClient.h
│   └── websocket/              # WebSocket处理
│       └── WebSocketHandler.h
│
├── frontend/                    # React 前端
│   ├── package.json
│   ├── src/
│   │   ├── main.tsx
│   │   ├── App.tsx
│   │   ├── components/         # 组件
│   │   │   ├── Dashboard/
│   │   │   ├── Screener/
│   │   │   ├── Chart/
│   │   │   ├── StrategyPanel/
│   │   │   ├── SignalDashboard/
│   │   │   └── Options/
│   │   ├── hooks/             # 自定义hooks
│   │   ├── store/             # Zustand状态
│   │   ├── services/          # API服务
│   │   ├── types/             # TypeScript类型
│   │   └── utils/             # 工具函数
│   └── public/
│
└── README.md
```

## 核心事件定义

| 事件类型 | 说明 | 核心字段 |
|---------|------|---------|
| MarketEvent | 行情数据 | timestamp, symbol, price, volume, high, low |
| ScreenerEvent | 筛选结果 | timestamp, symbol, match_conditions |
| SignalEvent | 策略信号 | timestamp, symbol, signal(BUY/SELL/HOLD), confidence |
| RiskEvent | 风控结果 | timestamp, symbol, approved, reason |
| OrderEvent | 订单执行 | timestamp, symbol, order_id, status, filled_qty |
| PortfolioEvent | 持仓变化 | timestamp, account_id, positions, balance |

## 扩展性设计

1. **策略扩展**: 实现 `IStrategy` 接口即可添加新策略
2. **风控规则扩展**: 实现 `IRiskRule` 接口即可添加新规则
3. **数据源扩展**: 实现 `IDataSource` 接口即可接入新数据
