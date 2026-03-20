---
description: Switch focus/context ไปที่ area ที่ต้องการ — ใช้ $ARGUMENTS ระบุ mode เช่น "ml", "ui", "backtest", "debug"
---

เปลี่ยน focus ไปที่: **`$ARGUMENTS`**

ทำตามขั้นตอน:

1. **โหลด context ที่เกี่ยวข้อง** กับ mode นั้น:

   - `go ml` → อ่าน `project_ml_system.md` + search "ML model signal"
   - `go backtest` → อ่าน `project_backtest_results.md` + search "backtest strategy"
   - `go ui` → อ่าน `project_architecture.md` + search "WPF UI chart"
   - `go debug` → search "error bug fix" + อ่าน git log ล่าสุด
   - `go pending` → อ่าน `project_pending_work.md` ทั้งหมด
   - mode อื่นๆ → search ด้วย `$ARGUMENTS` ใน Vector DB

2. **รัน semantic search:**
   ```
   cd ~/.claude/memory-vector && bun run src/index.ts search "$ARGUMENTS"
   ```

3. **แสดง context ที่โหลดมา** แบบกระชับ แล้วบอกว่าพร้อมช่วยเรื่องนั้นแล้ว:

---
## 🚀 Context: $ARGUMENTS mode

**โหลดแล้ว:**
- [memory files ที่อ่าน]

**Key info:**
- [bullet points ที่สำคัญสำหรับ mode นี้]

**พร้อมแล้ว** — จะทำอะไรต่อ?
---
