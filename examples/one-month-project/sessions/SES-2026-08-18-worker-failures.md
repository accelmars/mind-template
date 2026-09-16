# 2026-08-18 — Worker failures

## Changed

Worker retry handling now preserves durable job state after process crashes.

## Learned

The retry-with-jitter approach worked again in a separate workflow.

This supports:

- `PAT-001`
- `DEC-003`

## Observed

One retry duplicated a partially completed side effect.

Created:

- `PRP-005`

## Next

Test whether idempotency keys are needed in another background-job workflow.
