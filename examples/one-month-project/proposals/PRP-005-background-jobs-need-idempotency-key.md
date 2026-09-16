---
id: PRP-005
state: proposed
created: 2026-08-18
---

# Background jobs may need idempotency keys

## Observation

A worker crash followed by retry produced a duplicate side effect.

## Possible learning

Long-running background jobs may need explicit idempotency keys.

## Why this is still a proposal

The problem has been reproduced in only one worker workflow.

We do not yet know whether the rule should apply to every background job.

## Next evidence needed

Test the same failure mode in another workflow, starting with billing.
