# Now

## Working on

Authentication migration.

## Where we are

Admin endpoint migration is complete.

Public API authentication remains.

Billing retry work is complete enough for the current release.

## Open

- Decide whether service tokens migrate in this release.
- Validate whether all long-running background jobs need idempotency keys.

## Next

Implement authentication for the public API routes.

## Relevant knowledge

- `DEC-002` — Keep session cookies during migration
- `PRI-001` — Keep deployments zero-downtime
- `PRP-005` — Background jobs may need idempotency keys
