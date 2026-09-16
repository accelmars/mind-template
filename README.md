# Mind — a knowledge repository your AI assistant can actually use

[![License: Apache 2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![Use this template](https://img.shields.io/badge/use%20this-template-brightgreen)](https://github.com/accelmars/mind-template/generate)

A **Mind** is a plain-Markdown repository laid out so that an AI assistant — Claude, Gemini,
ChatGPT, or a coding agent — can orient itself in about 150 lines and then pull only what it needs.
No database, no service, no runtime. Just files and a protocol.

Click **Use this template** to make one.

## The problem it solves

Assistants forget between sessions, so you re-explain. The obvious fix — a big `CONTEXT.md` — fails
the other way: it grows until it eats the context window and the assistant stops reading it
carefully. Dumping the whole repo into the prompt is the same failure with more tokens.

Mind splits the difference with **tiers and hard limits**. A fixed, tiny hot layer is always
loaded. Everything else is pulled on demand. The limits are the point: they are what stop the hot
layer from growing back.

## Quick start

1. **Use this template** → clone your new repository.
2. **Read [`MIND.md`](MIND.md)** — the whole protocol, about 30 seconds.
3. **Fill in the WHO / WHAT / NOW fields** at the top of `MIND.md`.
4. **Start working.** Point your assistant at `MIND.md` and it knows the structure.

Delete the two example files (`decisions/ADR-001-*`, `harvest/RAW-001-*`) once you have your own.

## The layout

```
MIND.md              → the protocol (read this first)
principles/          → what you believe (rarely changes)
decisions/           → what you decided (ADRs, append-only)
patterns/            → what works (validated by 2+ real uses)
harvest/             → raw learnings (intake, not yet validated)
portfolio/           → current state (STATUS.md)
sessions/            → what happened (append-only log)
standards/           → how this system works (the rules)
archive/             → cold storage (searchable, never auto-loaded)
```

## The three ideas

**Hot / warm / cold.** `MIND.md` + `portfolio/STATUS.md` are the hot layer — always loaded, 150
lines total. Folder indexes are warm, pulled when you work in that folder. `archive/` is cold and
never auto-loaded. See [`standards/CONTEXT-LOADING.md`](standards/CONTEXT-LOADING.md).

**Harvest → pattern.** A new learning lands in `harvest/` as a hypothesis. It graduates to
`patterns/` only after it has held up in two real uses. This is the filter that keeps `patterns/`
worth trusting.

**Hard limits.** `MIND.md` ≤ 80 lines. Any folder ≤ 20 files. Harvest queue ≤ 50 items. When you
hit a limit you must promote, merge, archive or discard — which is the review you would otherwise
never do. See [`standards/OFFLOAD-TRIGGERS.md`](standards/OFFLOAD-TRIGGERS.md).

## The schema

[`.mind/schema.toml`](.mind/schema.toml) declares the shape of a mind machine-readably — folders,
limits, and the knowledge-atom contract — so a mind can be validated and moved between tools
rather than being a convention that only lives in your head. Two version axes:

- **`schema_version`** (`1.0`) — the structure.
- **`profile`** — the variant. `human` is this template. Other profiles extend it.

Both are declared in `MIND.md`'s frontmatter.

## Scope

This is a **template and a convention**, not a product. There is no hosted UI, no sync service, and
no tooling you are required to install — it is your repository, in your git history, readable
without us. AccelMars runs software against this layout internally; that software is not public and
is not needed to use this template.

Contributions and issues are welcome; see
[SUPPORT.md](https://github.com/accelmars/.github/blob/main/SUPPORT.md) for what to expect.

## License

Apache 2.0 — see [LICENSE](LICENSE). Copyright 2026 AccelMars Co., Ltd.

---

_From [AccelMars](https://accelmars.com) — Rust-native infrastructure for AI-era work._
