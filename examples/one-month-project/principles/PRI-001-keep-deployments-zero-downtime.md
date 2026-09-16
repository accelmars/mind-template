---
id: PRI-001
state: accepted
created: 2026-08-03
---

# Keep deployments zero-downtime

## Principle

Production changes should preserve zero-downtime deployment unless there is an explicit reason not to.

## Why

Operational continuity matters more than saving a small amount of migration complexity.

## Applies to

- database changes
- authentication migration
- worker rollout
- release sequencing
