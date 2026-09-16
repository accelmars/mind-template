---
id: DEC-003
state: accepted
created: 2026-08-14
supersedes:
  - DEC-000
---

# Replace fixed retries with exponential backoff

## Decision

Replace fixed-delay billing retries with exponential backoff and jitter.

Retries are allowed only for idempotent operations.

## Why

Fixed-delay retries caused synchronized retry bursts and unnecessary load during transient failures.

## Evidence

- `SES-2026-08-11-billing-retries`
- `SES-2026-08-18-worker-failures`
- `PAT-001`

## Supersedes

`DEC-000` — Use fixed retry delay.
