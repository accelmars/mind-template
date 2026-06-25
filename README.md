# Mind — Knowledge OS for AI-Era Work

This is a **Mind instance** — a structured knowledge repository that works with AI assistants (Claude, Gemini, ChatGPT) to give your work persistent memory, methodology, and lifecycle management.

## Quick Start

1. **Read `MIND.md`** — the protocol (30 seconds)
2. **Edit the WHO/WHAT/NOW** fields in MIND.md to make it yours
3. **Start working** — your AI assistant reads MIND.md and knows how to help

## How It Works

Mind turns your knowledge into a structured system:

```
MIND.md              → The protocol (read this first)
principles/          → What you believe (wisdom, rarely changes)
decisions/           → What you decided (immutable records)
patterns/            → What works (validated by real use)
harvest/             → Raw learnings (intake, pending validation)
portfolio/           → Current state (what you're doing now)
sessions/            → What happened (append-only history)
standards/           → How this system works (the rules)
archive/             → Cold storage (searchable, not auto-loaded)
```

Your AI assistant loads only `MIND.md` + `portfolio/STATUS.md` at the start of each session (~150 lines). Everything else is pulled on demand. This means your knowledge grows without slowing down your AI.

## Key Concepts

- **Hot/Warm/Cold tiers**: Not everything needs to be loaded. See `standards/CONTEXT-LOADING.md`
- **Harvest → Pattern pipeline**: Raw learnings enter `harvest/`. After 2+ validations, they graduate to `patterns/`
- **Hard limits**: MIND.md ≤ 80 lines, folders ≤ 20 files. Constraints prevent sprawl
- **Archive protocol**: Completed work moves to `archive/` with a pointer left behind. Nothing is deleted, just organized

## Canonical schema

This template is the **canonical, versioned shape of a mind** — declared machine-readably in
[`.mind/schema.toml`](.mind/schema.toml). It joins the template family beside guild's **org** and
**team** templates. Two version axes:

- **`schema_version`** (`1.0`) — the structure (folders, limits, the atom contract).
- **`profile`** — the variant: **`human`** (this template) or **`guild-person`** (a human mind plus
  guild workforce seats — role, competency, career, ratings). `human ⊂ guild-person`.

Every mind instance carries both in its `MIND.md` frontmatter. The schema is the contract through
which a mind **imports, exports, syncs, and shares** (the [portability hub](https://accelmars.com)).
See `os/decisions/260623-mind-portability-architecture.md`.

## Web UI

Visit [mind.accelmars.com](https://mind.accelmars.com) to manage your Mind instance visually — session tracking, contract generation, health monitoring, and more.

## Learn More

- [AccelMars](https://accelmars.com) — the company behind Mind
- [Documentation](https://mind.accelmars.com/docs) — full guides and tutorials

---

_AccelMars Co., Ltd. — Knowledge OS for AI-era work._
