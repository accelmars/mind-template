---
id: PAT-001
state: accepted
created: 2026-08-18
---

# Retry idempotent operations with exponential backoff and jitter

## Pattern

For transient failures:

- retry only idempotent operations;
- use exponential backoff;
- add jitter;
- bound the maximum retry window.

## Evidence

Observed successfully in:

- billing retry recovery on 2026-08-11;
- worker failure handling on 2026-08-18.

## Limits

This is not permission to retry operations with unknown side effects.

## Related

- `DEC-003`
