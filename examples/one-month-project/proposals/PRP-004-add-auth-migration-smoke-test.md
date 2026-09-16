---
id: PRP-004
state: proposed
created: 2026-08-27
---

# Add an authentication migration smoke test

## Observation

Release preparation still requires several manual checks across legacy and migrated authentication paths.

## Possible change

Add one smoke test covering:

- legacy session cookie;
- migrated admin authentication;
- migrated public API authentication.

## Why this is still a proposal

The public API migration is not complete yet, so the final test shape is still uncertain.

## Next evidence needed

Finish the public API path and verify which checks remain useful.
