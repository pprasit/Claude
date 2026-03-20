---
description: โหลด memory และสรุป context ให้พร้อมก่อนเริ่ม session
---

ทำตามขั้นตอนนี้เพื่อสรุป context ต้น session:

1. อ่านไฟล์เหล่านี้ทั้งหมด:
   - `~/.claude/projects/C--Users-pakaw-source-repos-pprasit/memory/MEMORY.md`
   - `~/.claude/projects/C--Users-pakaw-source-repos-pprasit/memory/project_pending_work.md`
   - `~/.claude/projects/C--Users-pakaw-source-repos-pprasit/memory/project_backtest_results.md`
   - `~/.claude/projects/C--Users-pakaw-source-repos-pprasit/memory/user_profile.md`

2. ถ้ามี argument ใน `$ARGUMENTS` ให้รัน semantic search เพิ่มเติม:
   `cd ~/.claude/memory-vector && bun run src/index.ts search "$ARGUMENTS"`

3. สรุปออกมาในรูปแบบนี้ (กระชับ ไม่เกิน 20 บรรทัด):

---
## 🔁 Session Recap

**โปรเจค:** [ชื่อโปรเจค + stack หลัก]

**งานค้างจาก session ที่แล้ว:**
- [รายการงานที่ยังไม่เสร็จ]

**ผล backtest / strategy ล่าสุด:**
- [สรุปสั้นๆ]

**พร้อมทำงาน:** บอก user ว่าโหลด context เสร็จแล้ว ต้องการทำอะไรต่อ?
---
