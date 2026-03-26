# Entry Format Reference

Complete field reference for all entry types. SKILL.md has the quick version; this is the full standalone reference. Look things up here without needing to bounce between files.

## Common Fields (all entry types)

### Entry ID

Format: `TYPE-YYYYMMDD-XXX`

| Component | Values |
|-----------|--------|
| TYPE | `LRN` (learning), `ERR` (error), `FEAT` (feature request), `PROMO` (promotion) |
| YYYYMMDD | Date the entry was created |
| XXX | Sequential number (001, 002...) or random 3 alphanumeric chars (A7B) |

IDs must be unique within their file. When archiving, preserve the original ID.

### Logged / Proposed

ISO-8601 timestamp: `YYYY-MM-DDTHH:MM:SSZ`

Use the current time when creating the entry.

### Priority

| Value | Use When |
|-------|----------|
| `critical` | Blocks core functionality, data loss risk, security issue |
| `high` | Significant impact, affects common workflows, recurring issue |
| `medium` | Moderate impact, workaround exists |
| `low` | Minor inconvenience, edge case, nice-to-have |

Priority can be bumped when an entry recurs. Document the bump in the entry.

### Status

**Learning, Error, Feature Request statuses:**

| Status | Meaning |
|--------|---------|
| `pending` | Not yet addressed |
| `in_progress` | Actively being worked on |
| `resolved` | Fixed or knowledge integrated |
| `wont_fix` | Decided not to address (add reason in Resolution) |
| `promoted` | Elevated via promotion proposal |
| `archived` | Moved to archive/ during periodic review |

**Promotion statuses:**

| Status | Meaning |
|--------|---------|
| `proposed` | Awaiting maintainer review |
| `approved` | Maintainer approved, pending implementation |
| `rejected` | Maintainer declined (reason in Decision notes) |
| `applied` | Change made to target file by maintainer |

### Area

Freeform tag describing the domain. Convention list:

| Tag | Scope |
|-----|-------|
| `operations` | System admin, crons, services, monitoring |
| `writing` | Blog, social posts, creative writing |
| `research` | Market analysis, scouting, domain research |
| `social` | Group chats, social interactions |
| `memory` | Memory systems, daily notes, recall, indexer |
| `privacy` | Privacy rules, data handling, public content |
| `build-process` | Websites, tools, deployment |

Not a fixed enum. Use whatever tag fits. Multiple tags separated by commas.

## Learning-Specific Fields

### Category (in the entry heading)

| Category | Trigger |
|----------|---------|
| `correction` | The maintainer corrected something you stated or did |
| `knowledge_gap` | You discovered your knowledge was wrong or outdated |
| `best_practice` | You found a better approach to something done before |

### Suggested Action

A concrete, actionable fix. Not "investigate further" but a specific change to make.

## Error-Specific Fields

### Error Block

The actual error message, stack trace, or unexpected output. Use a fenced code block.

### Context Block

Bullet list: command attempted, input/parameters, environment details.

### Reproducible

`yes` | `no` | `unknown`

## Feature Request-Specific Fields

### Complexity Estimate

`simple` | `medium` | `complex`

Rough sizing. Simple = hours, medium = a day, complex = multiple days or architectural changes.

### Frequency

`first_time` | `recurring`

## Promotion-Specific Fields

### Target

Which file and section the proposed rule would modify. Be specific enough that the maintainer knows where to look. Identity and personality files are off-limits for promotion. Route identity-related insights through your agent's existing identity review process, not through this skill.

### Proposed Rule

Write the rule exactly as it should appear in the target file. The maintainer should be able to copy-paste it.

### Evidence

- Source entry IDs
- Total recurrence count and how many distinct tasks
- Date range of occurrences
- Pattern-Key from source entries

## Metadata Fields (all entry types)

### Source

How the learning originated:
- `conversation` - emerged during normal interaction
- `error` - triggered by a command/tool failure
- `user_feedback` - the maintainer explicitly pointed it out

### Related Files

Paths to files involved. Use workspace-relative paths. Link to daily notes when the event is logged there too.

### Tags

Freeform comma-separated keywords for search.

### See Also

Entry IDs of related entries. Format: `TYPE-YYYYMMDD-XXX`

Used to link recurring issues and track patterns across entries.

### Pattern-Key

Stable dedupe key for recurring patterns. Format: `domain.specific-issue`

Examples: `memory.stale-recall`, `api.rate-limit-backoff`, `deploy.config-drift`, `scheduling.utc-offset-drift`

Used by search-before-write to find existing entries. Once assigned, do not change it.

### Recurrence-Count

Integer. Starts at 1. Increment each time the same pattern is observed.

When this reaches 3 across 2+ distinct tasks, the entry qualifies for a promotion proposal.

### First-Seen / Last-Seen

Dates (YYYY-MM-DD) of the first and most recent occurrence.

## Resolution Block

Appended to any entry when resolved:

```markdown
### Resolution
- **Resolved**: YYYY-MM-DDTHH:MM:SSZ
- **Notes**: Brief description of what was done
```

For wont_fix entries, explain why in the Notes field.
