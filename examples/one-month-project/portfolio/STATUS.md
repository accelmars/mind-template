# Project Status

## Authentication

Migration in progress.

- Admin endpoints: complete
- Public API: pending
- Service tokens: undecided
- Legacy session-cookie compatibility: retained during migration

## Billing

Retry infrastructure updated.

- Fixed-delay retries: retired
- Exponential backoff with jitter: current
- Retry only idempotent operations

## Background workers

Failure recovery investigation in progress.

- Crash-state preservation: implemented
- Duplicate side effects after retry: observed
- Universal idempotency-key requirement: not yet established

## Release

No planned downtime.

Current release work is focused on completing public API authentication.
