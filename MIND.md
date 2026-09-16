---
schema_version: "1.0"
template: mind
profile: human
kind: Mind
---

# MIND.md — The Protocol

> Read this first. 30 seconds. Then you know how to work with this mind instance.

**WHO:** _(your name or team)_
**WHAT:** Knowledge OS — decisions, patterns, context, and lifecycle for AI-era work
**NOW:** _(what you're working on right now)_

---

## Workflows

| Action | How |
|--------|-----|
| **Start session** | Read MIND.md → check `portfolio/STATUS.md` → identify work |
| **End session** | Append `sessions/LOG.md` → update `portfolio/STATUS.md` → push |
| **Make decision** | Write `decisions/ADR-NNN.md` → link from relevant project |
| **Harvest learning** | Write `harvest/RAW-NNN.md` → promote when validated 2+ times |
| **Promote pattern** | Move from `harvest/` → `patterns/` with source attribution |
| **Archive** | Move stale doc → `archive/` → leave pointer at original location |

---

## Find

| What you need | Where it lives |
|---------------|---------------|
| What we believe | `principles/` |
| What we decided | `decisions/` |
| What works (proven) | `patterns/` |
| Raw learnings (unvalidated) | `harvest/` |
| What we're doing now | `portfolio/` |
| What happened | `sessions/` |
| How this system works | `standards/` |
| Cold storage | `archive/` |

---

## Hard Limits

| Layer | Budget | Why |
|-------|--------|-----|
| MIND.md | 80 lines max | Keeps orientation fast |
| Hot layer (MIND.md + STATUS.md) | 150 lines total | AI context budget |
| Any folder | 20 files max | Prevents sprawl |
| Harvest queue | 50 items max | Forces regular review |
| Session log (active) | 30 recent entries | Older → `sessions/archive/` |

---

## For LLMs

1. Load MIND.md (this file) — you now know the structure
2. Load `portfolio/STATUS.md` — you now know current state
3. Load folder-specific `_INDEX.md` only when working in that folder
4. Never read everything. Pull what you need, when you need it.
5. At session end: append `sessions/LOG.md`, update `portfolio/STATUS.md`

---

## For Humans

1. Check `portfolio/STATUS.md` — that is current state
2. Use your AI CLI or assistant for deep work sessions
3. Review `harvest/` weekly — promote, merge, or discard
4. When a limit above is hit, do the review it is asking for

---

_Protocol v1.0 — Mind Knowledge OS_
