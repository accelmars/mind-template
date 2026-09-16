---
id: DEC-001
state: accepted
created: 2026-08-03
---

# Use PostgreSQL for durable job state

## Decision

Store durable background-job state in PostgreSQL.

## Why

PostgreSQL is already required by the service and gives us transactional state without adding another operational dependency.

## Applies to

Background jobs and retryable workflows.

## Revisit when

Job throughput or operational requirements exceed what PostgreSQL can reasonably support.
