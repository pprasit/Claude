---
description: Daily standup — สรุปวานนี้ วันนี้ และ blockers
---

สร้าง daily standup โดย:

1. อ่าน `~/.claude/projects/C--Users-pakaw-source-repos-pprasit/memory/project_pending_work.md` เพื่อดูงานค้าง

2. ถ้าโปรเจคมี git ให้รัน: `git log --oneline --since="1 day ago"` เพื่อดูว่าทำอะไรไปเมื่อวาน

3. แสดงผลในรูปแบบ standup:

---
## 📋 Daily Standup — [วันที่]

**เมื่อวาน (ทำอะไรไป):**
- [จาก git log หรือ memory]

**วันนี้ (แผน):**
- [จาก pending work ที่เหลือ]

**Blockers:**
- [อุปสรรค ถ้ามี / ไม่มีก็บอก]
---

ถาม user ว่าต้องการปรับแผนวันนี้ไหม หรือเริ่มงานอะไรก่อนดี
