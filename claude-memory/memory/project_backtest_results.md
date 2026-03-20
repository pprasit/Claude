---
name: Backtest Results และ Strategy Performance
description: ผลลัพธ์ backtest ล่าสุดและ strategy set ที่ดีที่สุด
type: project
---

**Backtest Run:** AutoBatch_StrategyLab_v39 (ข้อมูล ณ 16 มี.ค. 2026)

**ทุนปัจจุบัน:** $92.29 USDT = ฿2,985

**Backtest Period:** 2025-03-19 → 2026-03-12 (358 วัน)
**Walk-forward Windows:** 17 รวม, 7 active, 238 วัน test coverage

---

**Best Performing Set: S01-TP205-M4-P60**
- Trades: 35
- Win Rate: 68.6%
- Profit Factor: 5.378
- Max Drawdown: 2.13%

**Parameters ที่ tune:**
- `TP` — Take Profit level
- `M` — Model type (M4 = model 4)
- `P` — Position sizing (P60 = 60% of capital)

---

**Profit Projections (annualized 365 วัน):**
- Conservative: +18.17%/ปี = ฿542 profit → balance ฿3,527
- Optimistic (test period): +27.33%/ปี = ฿816 profit → balance ฿3,800
- Actual backtest: +17.82% ใน 358 วัน = ฿532 profit

**Why:** Walk-forward validation 17 windows ใช้ป้องกัน overfitting, conservative projection ใช้ actual backtest data ไม่ใช่ extrapolation

**How to apply:** เวลาเพิ่ม strategy set ใหม่ให้เปรียบเทียบกับ S01-TP205-M4-P60 เป็น baseline, ดู Profit Factor > 2 และ Win Rate > 60% เป็นเกณฑ์ขั้นต่ำ
