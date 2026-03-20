---
name: Oracle Skills and Vector Memory Setup
description: Installation status of oracle-skills-cli and memory-vector system
type: project
---

**Oracle Skills CLI** was installed on 2026-03-18 from https://github.com/Soul-Brews-Studio/oracle-skills-cli

**Why:** User wanted session-aware context management to avoid losing conversation details between sessions.

**Installation method:** Cloned repo to `~/.oracle-skills-src`, installed via `bun run src/cli/index.ts init -y` since the install script does not support Windows natively.

**Installed 12 skills (standard profile):**
- /recap, /forward, /rrr, /standup — session management
- /trace, /learn, /dig — codebase exploration
- /go — profile switching
- /talk-to, /about-oracle, /oracle-family-scan, /oracle-soul-sync-update

**Vector Memory DB** was set up on 2026-03-18 at `~/.claude/memory-vector/`

**Tech stack:** Bun + LanceDB + @xenova/transformers (all-MiniLM-L6-v2 local embeddings)

**CLI commands:**
- `bun run src/index.ts index` — index all memories
- `bun run src/index.ts search "<query>"` — semantic search
- `bun run src/index.ts list` — list indexed memories

**Slash commands:** /memory-recall, /memory-index

**How to apply:** Run `/memory-index` after adding new memories. Use `/memory-recall <topic>` to retrieve relevant context at the start of sessions.
