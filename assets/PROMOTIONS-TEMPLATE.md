# Promotions Template

Proposals for promoting recurring patterns to boot files. Append entries to `memory/learnings/PROMOTIONS.md`.

The maintainer reviews and applies changes manually. This file is a recommendation queue, not an action queue.

**Off-limits targets:** Identity and personality files are off-limits for promotion. Route identity-related insights through your agent's existing identity review process, not through this skill.

**Statuses**: `proposed` | `approved` | `rejected` | `applied`

---

## Entry Template

```markdown
## [PROMO-YYYYMMDD-XXX] proposal_title

**Proposed**: YYYY-MM-DDTHH:MM:SSZ
**Status**: proposed
**Target**: (which file and section this would modify, e.g. "Standing Orders section")

### Proposed Rule
The concise rule or fact to add, written as it would appear in the target location.

### Evidence
- Source entries: LRN-YYYYMMDD-XXX, ERR-YYYYMMDD-XXX, ...
- Recurrence count: N occurrences across M distinct tasks
- Date range: YYYY-MM-DD to YYYY-MM-DD
- Pattern-Key: (from source entries)

### Rationale
Why this pattern is durable enough to warrant permanent placement. What it prevents.

### Maintainer Decision
_(Filled in by the maintainer after review)_
- **Decision**: approved | rejected
- **Date**: YYYY-MM-DD
- **Notes**:

---
```

## After Approval

When the maintainer approves a proposal:
1. Update status to `applied`
2. Record where the change was made in Maintainer Decision notes
3. The maintainer makes the actual edit to the target file
