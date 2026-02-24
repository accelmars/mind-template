# Offload Triggers

## Automated Checks

| Check | Trigger | Action |
|-------|---------|--------|
| MIND.md line count | > 80 lines | Slim it down |
| Hot layer total | > 150 lines | Move content to warm tier |
| Folder file count | > 20 files | Subfolder or archive |
| Harvest queue | > 50 items | Review: promote, merge, or discard |
| Session log | > 30 entries | Summarize old → archive |

## Manual Triggers

| Event | Action |
|-------|--------|
| Project completed | Archive project docs |
| Decision superseded | New ADR, mark old one superseded |
| Learning validated 2x | Promote harvest → pattern |
| Content stale 3+ months | Archive with pointer |

---

_Standard v1.0 — Mind Knowledge OS_
