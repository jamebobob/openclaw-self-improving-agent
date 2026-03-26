# Errors Template

Command failures, tool errors, and exceptions. Append entries to `memory/learnings/ERRORS.md`.

**Statuses**: `pending` | `in_progress` | `resolved` | `wont_fix` | `promoted` | `archived`

---

## Entry Template

```markdown
## [ERR-YYYYMMDD-XXX] tool_or_command_name

**Logged**: YYYY-MM-DDTHH:MM:SSZ
**Priority**: high
**Status**: pending
**Area**: (freeform tag)

### Summary
Brief description of what failed

### Error
```
Actual error message or output
```

### Context
- Command/operation attempted
- Input or parameters used
- Environment details if relevant

### Suggested Fix
If identifiable, what might resolve this

### Metadata
- Reproducible: yes | no | unknown
- Related Files: path/to/file
- See Also: ERR-YYYYMMDD-XXX (if recurring)
- Pattern-Key: (optional, e.g. api.timeout, deploy.config-drift)
- Recurrence-Count: 1
- First-Seen: YYYY-MM-DD
- Last-Seen: YYYY-MM-DD

---
```

## Resolution Block (append when resolved)

```markdown
### Resolution
- **Resolved**: YYYY-MM-DDTHH:MM:SSZ
- **Notes**: Brief description of what was done
```
