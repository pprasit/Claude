---
description: Search Vector DB for relevant memories by semantic query
---

รับ argument เป็น query string แล้ว search:
`cd ~/.claude/memory-vector && bun run src/index.ts search "$ARGUMENTS"`

แสดงผลลัพธ์ที่เกี่ยวข้องและสรุปให้กระชับ พร้อมระบุว่า memory ไหนเกี่ยวข้องและทำไม
