---
description: ค้นหาประวัติ git และเชื่อมกับ context ปัจจุบัน — ใช้ $ARGUMENTS เป็น keyword
---

ค้นหาประวัติ git โดย:

1. รันคำสั่งเหล่านี้ตาม `$ARGUMENTS`:
   ```
   git log --oneline --all --grep="$ARGUMENTS"
   git log --oneline -20
   git log --all --oneline --diff-filter=M -- "**/$ARGUMENTS**"
   ```

2. ถ้า `$ARGUMENTS` ว่าง ให้แสดง 20 commits ล่าสุดพร้อม summary

3. สำหรับ commit ที่เกี่ยวข้อง ให้รัน `git show <hash> --stat` เพื่อดูไฟล์ที่เปลี่ยน

4. สรุปในรูปแบบ:

---
## 🔍 Git Trace: "$ARGUMENTS"

**Commits ที่เกี่ยวข้อง:**
| Hash | วันที่ | Message | ไฟล์สำคัญ |
|---|---|---|---|
| ... | ... | ... | ... |

**สิ่งที่เปลี่ยนแปลง:**
- [สรุปการเปลี่ยนแปลงหลัก]

**Pattern ที่เห็น:**
- [ถ้ามี pattern น่าสนใจ เช่น feature นี้แก้หลายครั้ง]
---
