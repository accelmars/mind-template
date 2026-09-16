---
id: DEC-000
state: superseded
created: 2026-07-22
superseded_by:
  - DEC-003
---

# Use a fixed retry delay

## Historical decision

Retry failed billing operations after a fixed delay.

## Why it changed

Testing showed synchronized retry bursts during transient failures.

## Superseded by

`DEC-003` — Replace fixed retries with exponential backoff.

This file remains for history. It is not current guidance.
