# 2026-08-11 — Billing retries

## Changed

Billing retry behavior was tested under transient database failures.

## Observed

Fixed-delay retries synchronized under failure and produced avoidable load spikes.

Exponential backoff with jitter behaved better.

## Candidate learning

Retry only idempotent operations using exponential backoff and jitter.

## Next

Validate the same approach in another real workflow before treating it as a reusable pattern.
