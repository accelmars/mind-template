# One-month project example

This is what a small Mind might naturally look like after one month of ordinary work with an AI assistant.

**Do not create all of these files on day one.**

They appeared gradually as the project progressed.

## What happened during the month

### Week 1 — Authentication migration starts

The project begins with a tiny working state:

- `portfolio/NOW.md`
- `portfolio/STATUS.md`
- `PRI-001-keep-deployments-zero-downtime.md`

Two project decisions are established:

- `DEC-001-use-postgres-for-job-state.md`
- `DEC-002-keep-session-cookies-during-migration.md`

### Week 2 — Retry behavior is investigated

Billing retries expose a weakness in the old fixed-delay retry approach.

A session records the observation, and a candidate learning is created.

Later evidence supports a stronger reusable pattern:

- `PAT-001-retry-idempotent-operations-with-jitter.md`

The old fixed-delay decision becomes historical:

- `archive/decisions/DEC-000-use-fixed-retry-delay.md`

A new current decision replaces it:

- `DEC-003-replace-fixed-retries-with-backoff.md`

### Week 3 — Worker failures reveal another possible lesson

A worker crash produces duplicate side effects.

That is not yet strong enough to become a pattern, so it stays a proposal:

- `PRP-005-background-jobs-need-idempotency-key.md`

### Week 4 — Release preparation

The current project state is updated.

The Mind now lets a fresh AI session answer:

- What are we working on?
- Where did we stop?
- What has already been decided?
- What remains open?
- What should happen next?

without replaying the month of conversations.

## Naming convention

Durable knowledge uses:

```text
TYPE-ID-short-readable-name.md
```

Examples:

```text
DEC-003-replace-fixed-retries-with-backoff.md
PAT-001-retry-idempotent-operations-with-jitter.md
PRP-005-background-jobs-need-idempotency-key.md
PRI-001-keep-deployments-zero-downtime.md
```

Sessions use:

```text
SES-YYYY-MM-DD-short-topic.md
```

IDs are stable. Filenames may improve later. Do not reuse IDs.

## Start here

Read these first:

1. `portfolio/NOW.md`
2. `portfolio/STATUS.md`
3. `decisions/DEC-002-keep-session-cookies-during-migration.md`

Then compare them with the older session files.

The point is visible immediately:

**Mind stores the durable result of the work, not the conversation that produced it.**
