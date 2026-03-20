# Claude Memory & Session Sync System

> สำหรับ AI Session ใหม่ — อ่านไฟล์นี้ก่อนเริ่มงาน

---

## ระบบนี้คืออะไร

ระบบจำ context ข้าม session อัตโนมัติ ประกอบด้วย:
- **Markdown memory files** — เก็บ project context, user profile, งานค้าง
- **Vector DB (LanceDB)** — semantic search หา memory ที่เกี่ยวข้อง
- **GitHub sync** — sync memory ระหว่างเครื่องและ account ต่างกันได้
- **Slash commands** — `/recap`, `/forward`, `/memory-recall` ฯลฯ

---

## โครงสร้างไฟล์

```
~/claude-sync/                          ← git repo: github.com/pprasit/Claude
└── claude-memory/
    ├── memory/                         ← junction → ~/.claude/projects/.../memory/
    │   ├── MEMORY.md                   ← index (โหลดทุก session อัตโนมัติ)
    │   ├── user_profile.md
    │   ├── project_architecture.md
    │   ├── project_ml_system.md
    │   ├── project_backtest_results.md
    │   ├── project_pending_work.md
    │   └── feedback_responses.md
    └── commands/                       ← junction → ~/.claude/commands/
        ├── recap.md
        ├── forward.md
        ├── rrr.md
        ├── standup.md
        ├── trace.md
        ├── learn.md
        ├── dig.md
        ├── go.md
        ├── memory-index.md
        └── memory-recall.md

~/.claude/memory-vector/                ← Vector DB system (ไม่อยู่ใน git)
├── package.json
├── auto-index.sh                       ← triggered by PostToolUse hook
├── src/index.ts                        ← CLI: index / search / sync
└── lancedb/                            ← vector data (auto-generated)
```

---

## Flow การทำงานอัตโนมัติ

```
AI แก้ memory file (Write/Edit tool)
        ↓
PostToolUse Hook → auto-index.sh
        ↓
1. bun run src/index.ts index   (re-index Vector DB)
2. git add -A
3. git commit -m "auto: sync memory ..."
4. git push origin main
```

**สำคัญ:** Hook ทำงานเฉพาะเมื่อ AI เป็นคนแก้ไขผ่าน Write/Edit tool เท่านั้น
ถ้า user แก้ไฟล์เองด้วย text editor ต้องรัน `/memory-index` + push เอง

---

## Slash Commands

| Command | ใช้ทำอะไร |
|---|---|
| `/recap` | **เริ่ม session** — git pull + โหลด memory + สรุป context |
| `/forward` | **จบ session** — สรุปงาน + อัปเดต pending + push GitHub |
| `/rrr` | Retrospective — ทบทวน บันทึกบทเรียน |
| `/standup` | Daily check — วานนี้ / วันนี้ / blockers |
| `/memory-recall <query>` | Semantic search หา memory ที่เกี่ยวข้อง |
| `/memory-index` | Re-index Vector DB ด้วยตัวเอง |
| `/trace <keyword>` | ค้น git history |
| `/learn <area>` | สำรวจ codebase + อัปเดต memory |
| `/dig <topic>` | ขุด context จาก memory + codebase |
| `/go <mode>` | Switch focus: `ml`, `backtest`, `ui`, `debug`, `pending` |

---

## วิธีใช้ประจำวัน

```
เริ่ม session ใหม่  →  /recap
ทำงาน ...
ก่อนจบ session     →  /forward
```

---

## ข้อมูลโปรเจค (pprasit)

- **โปรเจค:** WPF Crypto Trading Analysis App (C# / .NET)
- **Project path:** `C:\Users\pakaw\source\repos\pprasit`
- **Claude project ID:** `C--Users-pakaw-source-repos-pprasit`
- **Memory path:** `~/.claude/projects/C--Users-pakaw-source-repos-pprasit/memory/`
- **Vector DB:** `~/.claude/memory-vector/`
- **GitHub repo:** `https://github.com/pprasit/Claude`

---

## ติดตั้งบนเครื่องใหม่

```bash
# 1. Clone repo
git clone https://github.com/pprasit/Claude ~/claude-sync

# 2. สร้าง junction (Windows — รันใน cmd.exe as Admin)
mklink /J "%USERPROFILE%\.claude\commands" "%USERPROFILE%\claude-sync\claude-memory\commands"
mklink /J "%USERPROFILE%\.claude\projects\<project-folder>\memory" "%USERPROFILE%\claude-sync\claude-memory\memory"

# 3. ติดตั้ง dependencies
cd %USERPROFILE%\.claude\memory-vector
bun install

# 4. Initial index
bun run src/index.ts index
```

> **หมายเหตุ:** `~/.claude/memory-vector/` ต้องติดตั้งแยกในแต่ละเครื่อง
> ดูโค้ดเต็มได้จาก `~/.claude/memory-vector/src/index.ts` บนเครื่องต้นทาง

---

## Troubleshooting

| ปัญหา | วิธีแก้ |
|---|---|
| `/recap` ไม่ pull | เช็คว่า git credentials ถูกต้อง |
| Hook ไม่ push | ดู log ที่ `/tmp/memory-git-sync.log` |
| Vector search ไม่ได้ | รัน `bun run src/index.ts index` ใน `~/.claude/memory-vector/` |
| Conflict ตอน pull | รัน `git pull --rebase origin main` |
