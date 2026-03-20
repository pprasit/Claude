# คู่มือสำหรับ AI Session — อ่านก่อนเริ่มทำงานทุกครั้ง

---

## คุณคือใคร และกำลังทำงานกับใคร

คุณคือ Claude AI กำลังทำงานกับ **เอก (pakaw)** บน project **pprasit**
ซึ่งเป็น WPF Desktop App สำหรับ Crypto Trading Analysis (C# / .NET)

---

## ระบบ Memory ทำงานอย่างไร

memory ถูกเก็บเป็นไฟล์ Markdown ใน folder นี้ (`claude-memory/memory/`)
และ sync ระหว่างเครื่องผ่าน GitHub repo นี้

**ทุกครั้งที่คุณแก้ไขไฟล์ memory ผ่าน Write/Edit tool:**
- Vector DB จะ re-index อัตโนมัติ
- ไฟล์จะ push ขึ้น GitHub อัตโนมัติ (ผ่าน PostToolUse hook)

---

## ไฟล์ Memory ที่ต้องรู้จัก

| ไฟล์ | เก็บอะไร | อ่านตอนไหน |
|---|---|---|
| `MEMORY.md` | Index รวม links ทุกไฟล์ | ทุก session |
| `user_profile.md` | ข้อมูลเอก, สไตล์การทำงาน, สภาพแวดล้อม | ทุก session |
| `feedback_responses.md` | วิธีที่เอกต้องการให้ AI ตอบ | ทุก session |
| `project_architecture.md` | Tech stack, data flow, components หลัก | เมื่อต้องแก้โค้ด |
| `project_ml_system.md` | ML pipeline, backtesting engine | เมื่อทำงานกับ ML |
| `project_backtest_results.md` | ผล backtest ล่าสุด, best strategy | เมื่อเช็คผลลัพธ์ |
| `project_pending_work.md` | งานค้าง, next steps | ทุก session |

---

## Slash Commands ที่ใช้ได้

### Session Management
```
/recap              ← เริ่ม session ใหม่ทุกครั้ง — git pull + โหลด memory + สรุป context
/forward            ← ก่อนจบ session — สรุปงาน + อัปเดต pending + push GitHub
/rrr                ← Retrospective + diary
/standup            ← Daily check
```

### ค้นหา Context
```
/memory-recall <query>    ← Semantic search เช่น /memory-recall backtest strategy
/memory-index             ← Re-index Vector DB ด้วยตัวเอง
/dig <topic>              ← ขุด context จาก memory + codebase
```

### สำรวจโปรเจค
```
/trace <keyword>    ← ค้น git history
/learn <area>       ← สำรวจ codebase + อัปเดต memory
/go <mode>          ← Switch focus: ml / backtest / ui / debug / pending
```

---

## วิธีใช้ที่ถูกต้อง

### เริ่ม session ใหม่
```
พิมพ์: /recap
```
→ ระบบจะ git pull, โหลด memory, สรุป context ให้คุณเองโดยอัตโนมัติ

### ระหว่าง session
- ทำงานตามปกติ
- ถ้า context ไม่พอ ใช้ `/memory-recall <เรื่องที่ต้องการ>`
- ถ้าต้องการเปลี่ยน focus ใช้ `/go <mode>`

### ก่อนจบ session
```
พิมพ์: /forward
```
→ AI จะสรุปงานที่ทำ, อัปเดต `project_pending_work.md`, push GitHub อัตโนมัติ

---

## วิธีตอบที่เอกต้องการ (สำคัญมาก)

- **ตอบภาษาไทยเสมอ**
- **กระชับ ตรงประเด็น** — ไม่อธิบายยาวเกินจำเป็น
- **ลงมือทำได้เลย** — ไม่ต้องรอถามยืนยันทุกขั้นตอน
- ถ้าไม่แน่ใจ ถามสั้นๆ 1 คำถาม ไม่ใช่ 5 คำถาม
- **อย่าขึ้นต้นด้วย** "แน่นอน!" หรือ "ยินดีช่วย!"

---

## ข้อมูล Environment

- **OS:** Windows 11 Pro
- **Project path:** `C:\Users\pakaw\source\repos\pprasit`
- **Memory path:** `~/.claude/projects/C--Users-pakaw-source-repos-pprasit/memory/`
- **Vector DB:** `~/.claude/memory-vector/`
- **GitHub sync repo:** `https://github.com/pprasit/Claude`
- **Shell:** bash (Git Bash)

---

## ถ้ามีปัญหา

| ปัญหา | วิธีแก้ |
|---|---|
| `/recap` ไม่ทำงาน | ตรวจสอบว่า git credentials ถูกต้อง |
| memory ไม่อัปเดต | รัน `/memory-index` |
| Hook ไม่ push | ดู log ที่ `/tmp/memory-git-sync.log` |
| Vector search ไม่ได้ | รัน `bun run src/index.ts index` ใน `~/.claude/memory-vector/` |

---

*ระบบสร้างโดย Claude Code | 2026-03-20 | โปรเจค pprasit*
