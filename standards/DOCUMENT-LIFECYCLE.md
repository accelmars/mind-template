# Document Lifecycle Standard

## The Four Phases

Every document follows this lifecycle:

```
CREATE → ACTIVE USE → ARCHIVE → RETRIEVE
```

### 1. Create
- Every document must have a clear purpose
- Every document belongs to exactly one folder (no copies, only links)
- New patterns enter through `harvest/` first

### 2. Active Use
- State docs (STATUS.md) update every session
- Architecture docs (ADRs) update only when the decision changes
- History docs (sessions) are append-only

### 3. Archive
Move to `archive/` when no longer active. Leave a pointer:
```
_ARCHIVED: See archive/{path}. Reason: {why}. Date: {when}._
```

**Archive triggers:**
- Sprint/phase completed
- Document superseded
- Not referenced in 3+ months

### 4. Retrieve
Find archived knowledge via search, browsing `archive/`, or AI-assisted retrieval.

---

_Standard v1.0 — Mind Knowledge OS_
