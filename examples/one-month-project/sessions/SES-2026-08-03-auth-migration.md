# 2026-08-03 — Authentication migration

## Changed

Authentication migration started.

Admin endpoints are the first migration target.

## Established

- `PRI-001` — Keep deployments zero-downtime
- `DEC-001` — Use PostgreSQL for durable job state

## Open

Determine how long legacy session-cookie compatibility must remain.

## Next

Migrate the first admin authentication path.
