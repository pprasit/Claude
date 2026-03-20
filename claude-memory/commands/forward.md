---
description: สรุป session และสร้าง handoff note ก่อนจบ — อัปเดต pending work อัตโนมัติ
---

ทำตามขั้นตอนนี้เพื่อสร้าง session handoff:

1. **สรุปสิ่งที่ทำใน session นี้** โดยดูจาก conversation history:
   - งานที่เสร็จแล้ว
   - งานที่ยังค้างอยู่
   - ปัญหาที่เจอและวิธีแก้
   - decisions สำคัญที่ตัดสินใจไป

2. **อัปเดตไฟล์ `~/.claude/projects/C--Users-pakaw-source-repos-pprasit/memory/project_pending_work.md`**
   แทนที่รายการงานค้างให้ตรงกับสถานะปัจจุบัน

3. **แสดง handoff note** ในรูปแบบนี้:

---
## ⏩ Session Handoff — [วันที่]

**ทำไปแล้ว:**
- [รายการที่เสร็จ]

**ค้างอยู่ (ต้องทำ session หน้า):**
- [รายการ]

**Context สำคัญที่ต้องจำ:**
- [decisions, สถานะ, ข้อมูลที่ AI session หน้าต้องรู้]

**เริ่ม session หน้า:** พิมพ์ `/recap` เพื่อโหลด context นี้กลับมา
---

4. ถามว่าต้องการบันทึกข้อมูลอื่นเพิ่มใน memory ไหม
