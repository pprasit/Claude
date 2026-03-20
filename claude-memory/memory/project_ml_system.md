---
name: ML System
description: ML system, signal service, backtesting engine details
type: project
---

# ML System — pprasit

## ML Components
- **MlBootstrapService** — โหลดและ initialize ML model
- **MlSignalService** — สร้าง trading signals จาก ML predictions

## Backtesting
- **GridBacktestRunner** — รัน backtest แบบ grid search
- **WalkForwardEvaluator** — ประเมินผล walk-forward validation

## Best Strategy
- **S01-TP205-M4-P60** — ผล backtest: profit 18-27%/ปี

## Signal Flow
```
Market Data → Feature Engineering → ML Model → Signal → TradePlan
```

**Why:** ช่วย AI เข้าใจ ML pipeline
**How to apply:** ใช้เมื่อต้องการแก้ไข ML components หรือเพิ่ม strategy ใหม่
