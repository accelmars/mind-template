---
id: DEC-002
state: accepted
created: 2026-08-05
---

# Keep session cookies during authentication migration

## Decision

Maintain backwards-compatible session cookies until the authentication migration is complete.

## Why

Changing authentication and session semantics simultaneously makes rollback harder.

## Applies to

The current authentication migration.

## Revisit when

All API authentication paths have migrated successfully.
