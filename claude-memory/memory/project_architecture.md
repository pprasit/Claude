---
name: Crypto Dashboard Architecture
description: โครงสร้างและ architecture ของโปรเจค Crypto-Main-UI WPF
type: project
---

WPF Desktop Application สำหรับ Cryptocurrency Trading Analysis เขียนด้วย C# / .NET

**Layered Architecture:**
- **UI Layer**: WPF Controls และ Windows
- **Services Layer**: Business logic และ data access
- **Engine Layer**: Core trading, ML, backtesting

**โฟลเดอร์หลัก:**
- `Engine/Backtest` — GridBacktestRunner, WalkForwardEvaluator
- `Engine/Config` — AppSettings, configuration management
- `Engine/Data` — CandleBuffer, data pipeline
- `Engine/Evaluation` — performance metrics, strategy evaluation
- `Engine/ML` — MlBootstrapService, MlModels, MlSignalService
- `Engine/Signals` — signal generation logic
- `Engine/Trading` — TradePlan, PortfolioHolding, TradeLot, PositionManagement

**UI Components หลัก:**
- `PriceChartControl` — chart visualization ราคา crypto
- `PortfolioControl` — portfolio overview
- `TradePlannerControl` — trade planning UI
- `ModelEvalWindow` — ML model evaluation dashboard

**Services หลัก:**
- `SettingsService` — dynamic configuration
- `CandleStorageService` — OHLCV data persistence
- `ChartDataService` — data pipeline สำหรับ chart
- `MlSignalService` — ML-based trading signal

**Data Flow:**
```
CandleBuffer → ChartDataService → UI visualization
ML Model → MlSignalService → TradePlan → PortfolioHolding
```

**Why:** WPF เลือกเพราะรองรับ real-time charting และ data visualization ได้ดี, modular design ช่วยให้ test แต่ละ component แยกกันได้

**How to apply:** เวลาแก้ไข feature ใดๆ ให้ระวัง data flow จาก CandleBuffer และไม่ทำลาย candle storage / ML signal chain
