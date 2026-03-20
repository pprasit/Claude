---
description: ขุด session history และ memory เพื่อหาข้อมูลที่ต้องการ — ใช้ $ARGUMENTS เป็น topic
---

ขุดหาข้อมูลจาก session และ memory ที่ผ่านมา:

**Topic:** `$ARGUMENTS`

ทำตามขั้นตอน:

1. **Semantic search** ใน Vector DB:
   ```
   cd ~/.claude/memory-vector && bun run src/index.ts search "$ARGUMENTS"
   ```

2. **อ่าน memory files ที่เกี่ยวข้อง** ที่ search เจอ

3. **ถ้า $ARGUMENTS เกี่ยวกับ code** ให้ grep ใน codebase:
   ```
   grep -r "$ARGUMENTS" . --include="*.cs" -l
   ```

4. **รวบรวมและสรุป** ทุก context ที่เจอ:

---
## ⛏️ Dig: "$ARGUMENTS"

**จาก Memory:**
- [สิ่งที่ AI จำได้เกี่ยวกับ topic นี้]

**จาก Codebase:**
- [ไฟล์และ context ที่เกี่ยวข้อง]

**Timeline:**
- [ถ้ามีข้อมูลว่าเรื่องนี้เกิดขึ้นเมื่อไหร่]

**สรุป:**
- [คำตอบที่ user น่าจะต้องการ]
---
