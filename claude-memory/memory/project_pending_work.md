---
name: งานที่ค้างอยู่และ Next Steps
description: สิ่งที่ยังไม่เสร็จหรือต้องทำต่อในโปรเจค
type: project
---

**งานที่ค้างอยู่ (ณ 2026-03-18):**

1. **Strategy Set Selection** — ยังต้องตัดสินใจว่า set ไหนจะ deploy จริง (ปัจจุบัน S01-TP205-M4-P60 เป็น best)
2. **ML Model Enhancement** — model evaluation dashboard ยังต้องการ analysis เพิ่มเติม
3. **Additional Backtesting** — ต้องการ test scenarios เพิ่มเพื่อ validate strategy robustness
4. **ROI Optimization** — user ต้องการ maximize profit margin ให้สูงกว่า 18-27%/ปี

**Thai Speech Recognition** (ปัญหา UX ไม่ใช่โปรเจค):
- Claude Code ใช้ Web Speech API ของ browser
- Windows ไม่มี native Thai speech recognition
- Workaround: ใช้ Chrome + เพิ่ม Thai ใน Chrome language settings
- สรุป: ใช้ text input แทนดีกว่าจนกว่าจะมี native support

**How to apply:** เวลาเริ่ม session ใหม่ ให้ถามว่าต้องการทำงานต่อจากจุดไหน — strategy optimization หรือ ML enhancement
