# Mind — a knowledge repository your AI assistant can actually use

[![License: Apache 2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![Use this template](https://img.shields.io/badge/use%20this-template-brightgreen)](https://github.com/accelmars/mind-template/generate)

**Stop re-explaining your project to your AI.**

Mind gives ongoing work continuity across AI sessions using ordinary Markdown files.

A fresh AI can recover where you left off, remember important decisions, retrieve only the context it needs, and continue working without requiring a recap.

No database.
No hosted service.
No required runtime.

Just files and a tiny working protocol.

---

## The whole idea

Your AI session ends.

Your work does not.

Mind keeps the useful parts of your accumulated project context so the next session can continue.

The normal workflow is:

```text
mind start
    ↓
work
    ↓
mind save
    ↓
work
    ↓
mind end
```

That is enough to use Mind.

---

## Quick start

### 1. Create a Mind

Use this repository as a template or copy it into an existing project.

You do not need to understand every folder before starting.

`examples/` and `templates/` are reference material, not part of your Mind.
Read them, then delete them whenever you like — nothing depends on them.

---

### 2. Open `portfolio/NOW.md`

Fill in three things:

```text
Working on:
-

Where we are:
-

Next:
-
```

Keep it short.

---

### 3. Start working

Tell your AI:

```text
mind start
```

Then give it your actual task:

```text
mind start

Let's finish the auth migration.
```

---

### 4. Save meaningful progress

When something important has changed:

```text
mind save
```

Do not save every little action.

---

### 5. End cleanly

Before finishing:

```text
mind end
```

Mind prepares the project so a fresh session can continue later.

That's it.

---

## The four Mind commands

### `mind start`

Use when beginning or reorienting a session.

Mind should:

```text
load the Mind protocol
read current state
understand your task
retrieve relevant knowledge
check prior decisions
start working
```

It should not load everything.

---

### `mind save`

Use after meaningful progress.

Mind looks for things worth carrying forward:

```text
decisions
changed state
important facts
useful lessons
changed constraints
open questions
next actions
```

Mind does **not** save the conversation.

It saves what future work needs to know.

---

### `mind status`

Use whenever you want to inspect what your AI currently understands.

For example:

```text
mind status
```

might return:

```text
Working on:
Authentication migration

Current:
Admin endpoints complete
Public API pending

Open:
Service-token migration

Next:
Implement public API authentication

Relevant decisions:
DEC-002 — Keep session cookies during migration
```

`mind status` is read-only unless you ask for a correction.

---

### `mind end`

Use when wrapping up.

Mind:

```text
performs a final save
updates the handoff
records unfinished work
records the next useful action
leaves the project ready for a fresh session
```

Think:

> handoff

not:

> meeting notes

---

## These are protocol commands

`mind start`, `mind save`, `mind status`, and `mind end` do not require an installed `mind` program.

They are simple phrases defined by the Mind protocol.

Any capable AI that can read the repository can follow them.

Future tooling may expose them as real CLI or slash commands, but the files remain sufficient.

---

## With compatible AI agents, even `mind start` can disappear

Some AI tools automatically read repository instruction files such as:

```text
AGENTS.md
CLAUDE.md
```

Mind uses those files as a **memory bootloader**.

A compatible agent can automatically learn:

* that this project has a Mind;
* where current state lives;
* how to retrieve relevant knowledge;
* how to save durable progress;
* what must not be treated as established truth.

So instead of:

```text
mind start

We're migrating authentication.
Last time we finished the admin API.
We decided to keep session cookies...
```

you can often simply say:

```text
Let's finish the auth migration.
```

The agent recovers the rest.

That is the experience Mind is trying to create.

---

## Manual mode

Mind works without special agent integration.

With any AI that can read and edit files:

```text
mind start
work
mind save
work
mind end
```

You explicitly trigger the lifecycle.

---

## Automatic mode

With agents that automatically load repository instructions:

```text
new session
    ↓
AGENTS.md / CLAUDE.md
    ↓
MIND.md
    ↓
current state
    ↓
relevant knowledge
    ↓
work
```

You normally just work.

Automatic mode is an enhancement.

Manual mode is the specification.

---

## What Mind stores

Mind stores:

> **what the next session needs to know**

not:

> everything the previous session said

Bad:

> We talked about authentication for a while. Then we tried the admin endpoints. After some debugging we got those working and discussed what to do next.

Useful:

```text
Current:
Admin authentication migration is complete.
Public API migration remains.

Decision:
Keep legacy session-cookie compatibility during migration.

Next:
Implement public API authentication.
```

This is one of Mind's most important rules:

> **Store what the next session needs to know, not what the previous session happened to say.**

---

## What a Mind looks like

A small Mind might eventually grow into:

```text
MIND.md          the protocol
AGENTS.md        what an AI agent reads
CLAUDE.md        points at AGENTS.md

portfolio/
    NOW.md       what you're doing right now
    STATUS.md    where the project stands

principles/      PRI-  stable ways of working
decisions/       DEC-  what was decided
patterns/        PAT-  reusable knowledge with evidence
proposals/       PRP-  candidate knowledge, not yet established

sessions/        SES-  compact handoffs
archive/               cold material
```

That is the whole system. There is no config file, no schema to learn, and no
folder whose meaning you have to look up.

You do **not** create all of this knowledge on day one.

The Mind grows as you work.

---

## See a real example

If you want to understand Mind without reading the specification, start here:

```text
examples/one-month-project/
```

It shows what a small Mind might naturally look like after one month of ordinary work:

```text
examples/one-month-project/
├── README.md          ← what happened week by week
├── MIND.md
├── AGENTS.md
├── CLAUDE.md
│
├── portfolio/
│   ├── NOW.md
│   └── STATUS.md
│
├── principles/
│   └── PRI-001-keep-deployments-zero-downtime.md
│
├── decisions/
│   ├── DEC-001-use-postgres-for-job-state.md
│   ├── DEC-002-keep-session-cookies-during-migration.md
│   └── DEC-003-replace-fixed-retries-with-backoff.md
│
├── patterns/
│   └── PAT-001-retry-idempotent-operations-with-jitter.md
│
├── proposals/
│   ├── PRP-004-add-auth-migration-smoke-test.md
│   └── PRP-005-background-jobs-need-idempotency-key.md
│
├── sessions/
│   ├── SES-2026-08-03-auth-migration.md
│   ├── SES-2026-08-11-billing-retries.md
│   ├── SES-2026-08-18-worker-failures.md
│   └── SES-2026-08-27-release-prep.md
│
└── archive/
    └── decisions/
        └── DEC-000-use-fixed-retry-delay.md
```

The example is intentionally small.

It is not a checklist of files you must create.

It is what a Mind can gradually grow into.

## Try it on the example

You can check whether your AI actually follows Mind before trusting it with your
own work. Point a fresh session at `examples/one-month-project/` and ask:

```text
What should I work on next?
```

A conforming agent answers from `portfolio/NOW.md` — implement authentication for
the public API routes — and can say that keeping session cookies was already decided
(`DEC-002`), without being told and without reading all four session files.

If it asks you to recap the project, or treats `PRP-005` as settled fact, it is not
following the protocol.

---

## File naming

Mind uses boring filenames on purpose.

Durable knowledge:

```text
TYPE-ID-short-readable-name.md
```

Examples:

```text
DEC-012-use-postgres-advisory-locks.md
PAT-007-retry-with-exponential-backoff.md
PRP-021-cache-user-permissions.md
PRI-003-prefer-simple-operational-design.md
```

Sessions use dates:

```text
SES-YYYY-MM-DD-short-topic.md
```

For example:

```text
SES-2026-09-03-auth-migration.md
SES-2026-09-04-release-debugging.md
```

IDs are stable.

Names may improve later.

Do not reuse IDs.

---

## Templates

If you want to create Mind files manually, copy one of the templates:

```text
templates/
├── decision.md
├── pattern.md
├── proposal.md
├── principle.md
└── session.md
```

You should not need to memorize file formats.

---

## `portfolio/NOW.md`

This is the most important beginner-facing file.

It answers:

```text
What am I working on?

Where did I stop?

What should happen next?
```

A useful `NOW.md` can be extremely small:

```text
# Now

## Working on

Authentication migration.

## Where we are

Admin endpoints complete.
Public API remains.

## Next

Implement authentication for the public API.

## Open

Decide whether service tokens migrate in this release.
```

If you manually maintain only one Mind file, start here.

---

## `portfolio/STATUS.md`

`STATUS.md` describes the broader established state of the project.

For example:

```text
Authentication
- Admin migration: complete
- Public API migration: pending

Billing
- Retry infrastructure: complete

Workers
- Failure recovery investigation: active
```

Think:

```text
NOW
= what we're doing

STATUS
= where the project stands
```

---

## Decisions

`decisions/` contains things that have been deliberately decided.

For example:

```text
DEC-002-keep-session-cookies-during-migration.md
```

Before reopening an old question, a Mind-aware AI should check whether it has already been decided.

---

## Patterns

`patterns/` contains reusable knowledge that has earned enough evidence to be worth carrying forward.

Patterns are not raw observations.

They are things that have demonstrated usefulness beyond one moment.

---

## Principles

`principles/` contains stable constraints or ways of working.

Examples:

```text
Keep deployments zero-downtime.

Prefer reversible migrations.

Do not introduce infrastructure without a clear operational reason.
```

Principles should change rarely.

---

## Proposals

`proposals/` contains knowledge that may be worth remembering but is not yet established.

For example:

```text
PRP-005-background-jobs-need-idempotency-key.md
```

This distinction matters because:

> **Something written by an AI does not become true merely because the AI wrote it into a file.**

A proposal can later be accepted, corrected, rejected, or superseded.

---

## Sessions

`sessions/` contains compact historical handoffs when useful.

A session file should look more like:

```text
Changed:
Worker retry handling now preserves job state after crashes.

Learned:
Retries can duplicate partially completed side effects.

Created:
PRP-005

Next:
Test the same failure mode in billing workers.
```

and not:

```text
User said...
Assistant said...
Then we discussed...
```

Mind is not a transcript archive.

---

## Archive

`archive/` contains cold material.

It remains searchable but is not normally loaded.

Archive means:

> probably not needed right now

not:

> false

---

## Hot, warm, and cold

Mind controls how much context enters an AI session.

### Hot

Tiny context needed almost every time.

For example:

```text
MIND.md
portfolio/NOW.md
```

### Warm

Knowledge retrieved because the current task needs it.

For example:

```text
an authentication decision
a deployment pattern
a project constraint
```

### Cold

Historical or rarely needed material.

Still available.

Normally not loaded.

The goal is not:

> give the AI everything we know

The goal is:

> **give the AI the smallest amount of knowledge needed to continue correctly**

---

## Loaded does not mean true

Mind separates two ideas:

```text
How trustworthy is this knowledge?

How likely are we to need it right now?
```

They are not the same.

Something may be:

```text
accepted + hot
accepted + cold
proposed + hot
superseded + cold
```

Being in the current context does not make information true.

Being old does not automatically make information wrong.

---

## Mind does not treat AI output as truth

AI can misunderstand, infer too much, repeat an old mistake, or confidently fill in missing context.

So durable knowledge has a lifecycle.

Conceptually:

```text
observation
    ↓
proposal
    ↓
review / evidence
    ↓
accepted knowledge
    ↓
superseded later if needed
```

The workflow can remain lightweight.

The distinction should not disappear.

---

## Retrieval before repetition

Before asking you to explain previous work, a Mind-aware AI should look for it.

Roughly:

```text
current state
    ↓
relevant decisions
    ↓
relevant patterns and principles
    ↓
history if necessary
    ↓
ask only if still missing
```

This is what creates continuity.

---

## Mind belongs to you

Mind is ordinary files.

You can:

* read it;
* edit it;
* search it;
* version it with Git;
* move it;
* use it with another AI;
* stop using Mind whenever you want.

There is no export step.

The files already belong to you.

```text
                your Mind
                   │
         ┌─────────┼─────────┐
         ▼         ▼         ▼
      Claude     Codex     Gemini
         │         │         │
         └── same project context ──┘
```

The model can change.

The continuity stays with you.

---

## When should I use Mind?

Mind is useful when:

* your work lasts longer than one AI session;
* you repeatedly explain the same context;
* old decisions keep getting reopened;
* a single `CONTEXT.md` is becoming too large;
* multiple AI tools work on the same project;
* you want project memory independent of an AI vendor.

For one-off work, you probably do not need Mind.

For a tiny project, one context file may be enough.

Mind becomes useful when:

> **continuity itself becomes work**

---

## When should I not use Mind?

Do not use Mind just because it exists.

If this works:

```text
CONTEXT.md
```

keep using it.

Mind should remove maintenance, not create it.

A useful rule:

> **Mind must save more explanation than it creates maintenance.**

---

## Protocol version

Every Mind declares the protocol version it follows.

For example:

```text
mind_version: 1
```

This allows the protocol to evolve without silently changing the meaning of older repositories.

---

## Design principles

### Continuity over history

Memory exists to help future work continue.

### Retrieval over dumping

Load what matters.

### Synthesis over transcripts

Preserve meaning, not conversational exhaust.

### Small hot context

Anything loaded every session must earn its place.

### Explicit knowledge state

Observation, proposal, accepted knowledge, and superseded knowledge are different things.

### Human-readable first

A text editor must remain enough to understand the Mind.

### Tools are optional

Automation may improve Mind.

It must not become necessary to understand it.

### Boring is good

Users should not need to understand knowledge-management theory to use Mind.

### Every new concept must remove more thinking than it adds

If a feature makes Mind harder to understand or maintain, it needs to justify itself.

---

## What Mind is not

Mind is not:

* a vector database;
* a chat-history archive;
* an automatic recording system;
* a replacement for Git;
* a requirement to use a particular model;
* a reason to dump every document into context;
* a guarantee that AI-generated information is correct.

It is a small protocol for maintaining useful continuity across AI sessions.

---

## The 60-second test

A new user should be able to:

1. understand what Mind does;
2. create one;
3. fill in `NOW.md`;
4. say `mind start`;
5. begin useful work;

without reading the full specification.

If that becomes difficult, Mind has become too complicated.

---

## The success test

Open a completely fresh AI session.

Say:

```text
Let's finish the auth migration.
```

Do not recap yesterday.

If the AI can recover:

```text
where you are
what has already been decided
what matters to this task
what should happen next
```

and continue correctly, Mind is working.

If you still have to say:

```text
Last time we...
Remember that...
We already decided...
Don't forget...
```

Mind still has work to do.

---

## In one sentence

> **Mind lets a fresh AI session recover the smallest useful amount of your accumulated project knowledge and continue where you left off.**

Or even shorter:

> **Boring files. Boring commands. Surprisingly good continuity.**

## Scope

This is a **template and a protocol**, not a product. There is no hosted UI, no sync service, and
no tooling you are required to install — it is your repository, in your git history, readable
without us, and useful with any AI that can read files.

`mind_version: 1` is the first version of this protocol. It will change as the idea is used in
anger; the version field exists so that a change never silently alters what an older repository
meant.

Contributions and issues are welcome; see
[SUPPORT.md](https://github.com/accelmars/.github/blob/main/SUPPORT.md) for what to expect.

## License

Apache 2.0 — see [LICENSE](LICENSE). Copyright 2026 AccelMars Co., Ltd.

---

_From [AccelMars](https://accelmars.com) — Rust-native infrastructure for AI-era work._
