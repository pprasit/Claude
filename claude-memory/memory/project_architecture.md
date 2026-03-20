---
name: Project Architecture
description: Architecture, tech stack, data flow ของโปรเจค pprasit
type: project
---

# Project Architecture — pprasit

## Overview
WPF Desktop App สำหรับ Crypto Trading Analysis

## Tech Stack
- Language: C#, .NET
- UI: WPF
- Engine: GridBacktestRunner, WalkForwardEvaluator
- ML: MlBootstrapService, MlSignalService

## Data Flow
```
CandleBuffer → ChartDataService → UI visualization
ML Model → MlSignalService → TradePlan → PortfolioHolding
```

## Key Components
- **GridBacktestRunner** — รัน backtest แบบ grid
- **WalkForwardEvaluator** — ประเมิน walk-forward
- **MlBootstrapService** — bootstrap ML model
- **MlSignalService** — สร้าง ML signals
- **ChartDataService** — จัดการ chart data

**Why:** ช่วย AI เข้าใจ architecture โดยไม่ต้องอ่าน codebase ใหม่ทุกครั้ง
**How to apply:** ใช้เป็น reference เมื่อต้องการแก้ไขหรือเพิ่ม feature
