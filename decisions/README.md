# Decisions

Architecture Decision Records (ADRs). What you decided and why. Immutable once written.

## How to use

When you make a significant decision, record it here.

**Format:** `ADR-NNN-short-title.md`
**Template:**

```markdown
# ADR-NNN: Title

**Status:** Accepted | Superseded by ADR-XXX
**Date:** YYYY-MM-DD
**Context:** What prompted this decision?
**Decision:** What did you decide?
**Consequences:** What follows from this decision?
```

**Rules:**
- ADRs are append-only. Never edit a past decision — write a new ADR that supersedes it.
- Number sequentially (ADR-001, ADR-002, ...)
- Keep the _INDEX.md updated when adding new ADRs
