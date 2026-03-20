---
name: ML System และ Backtesting Engine
description: รายละเอียดระบบ ML และ walk-forward backtesting engine
type: project
---

**ML System:**
- `MlBootstrapService` — load/train model ตั้งแต่ startup (async, มี bootstrap window)
- `MlModels` — model definitions
- `MlSignalService` — แปลง model output เป็น trading signal

**Backtesting Engine:**
- `GridBacktestRunner` — รัน backtest แบบ grid search ข้าม parameter combinations
- `WalkForwardEvaluator` — แบ่ง data เป็น windows แล้ว evaluate แต่ละช่วง

**Performance Metrics ที่ใช้:**
- Win Rate (%)
- Profit Factor
- Max Drawdown (%)
- Net Return (%)
- Trade Count

**Entry/Exit Logic:**
- Entry confirmation mode
- Exit strategy modes
- Trade expansion logic

**ปัญหาที่เคยแก้:**
- Candle storage bug — fixed การ store/retrieve OHLCV data ผิดพลาด
- ML model loading — เพิ่ม bootstrap window เพื่อรอ async training ก่อนใช้งาน

**How to apply:** เวลาแก้ backtesting code ระวัง WalkForwardEvaluator window boundary, อย่าให้ข้อมูล future leak เข้า training window
