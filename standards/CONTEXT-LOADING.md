# Context Loading Standard

## The Problem

AI context windows are finite cognitive budgets. Loading everything wastes budget on irrelevant content. Loading nothing wastes time re-deriving context. The solution: explicit tiers with hard limits.

## Three Tiers

### Hot (Always Loaded — Every Session)

**Budget:** 150 lines total across all hot files.

| File | What | Lines |
|------|------|-------|
| MIND.md | Protocol, orientation | ~75 |
| portfolio/STATUS.md | Current state | ~70 |

**Rule:** If a hot file exceeds its budget, content must be moved to warm or cold tier.

### Warm (Loaded on Demand)

**Budget:** 500 lines per topic. Loaded when you start working on a specific area.

| File | When to load |
|------|-------------|
| Folder _INDEX.md | When working in that folder |
| Active project docs | When starting project work |

### Cold (Archive — Never Auto-Loaded)

**Budget:** Unlimited storage, but never auto-loaded.

| Category | How to load |
|----------|------------|
| Decision records (ADRs) | Read when relevant decision is questioned |
| Archived sessions | Search when historical context needed |
| Old harvest items | Weekly review |

## Anti-Patterns

| Don't | Do Instead |
|-------|------------|
| Load everything "just in case" | Load on demand |
| Copy content between tiers | Link, never copy |
| Keep session details in hot layer | Summarize to 1-line in LOG.md |

---

_Standard v1.0 — Mind Knowledge OS_
