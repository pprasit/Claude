---
description: สำรวจ codebase อย่างเป็นระบบ และอัปเดต memory — ใช้ $ARGUMENTS ระบุ area ที่ต้องการเรียน
---

สำรวจ codebase เพื่อทำความเข้าใจโครงสร้าง:

**Target area:** `$ARGUMENTS` (ถ้าว่าง ให้ภาพรวมทั้งหมด)

ทำตามขั้นตอน:

1. **Map โครงสร้าง** — ค้นหาไฟล์ที่เกี่ยวกับ area นั้น:
   - ถ้า `$ARGUMENTS` ระบุ class/service ให้หาด้วย Grep
   - ถ้าไม่ระบุ ให้ list structure ระดับบนสุดก่อน

2. **อ่านและวิเคราะห์** — เข้าใจ:
   - dependencies ระหว่าง components
   - data flow
   - patterns ที่ใช้

3. **อัปเดต memory** — บันทึกสิ่งที่เรียนรู้ลงในไฟล์ที่เกี่ยวข้อง:
   - `project_architecture.md` สำหรับโครงสร้างใหม่
   - `project_ml_system.md` สำหรับ ML components

4. สรุปให้กระชับ:

---
## 📚 Codebase Learn: "$ARGUMENTS"

**สิ่งที่ค้นพบ:**
- [key findings]

**Components หลัก:**
- [รายการ + role]

**Data flow:**
```
[diagram]
```

**บันทึกลง memory:** [ไฟล์ที่อัปเดต]
---
