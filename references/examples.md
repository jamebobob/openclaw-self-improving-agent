# Entry Examples

Concrete examples of well-formatted entries. These are illustrations, not seed data. All entry IDs, dates, and details below are fictional. Create fresh entries from real events.

## Learning: Correction

```markdown
## [LRN-20260401-001] correction

**Logged**: 2026-04-01T14:30:00Z
**Priority**: high
**Status**: pending
**Area**: operations

### Summary
Scheduling assistant used UTC offsets instead of named timezones, producing wrong meeting times

### Details
When converting meeting times for users in different timezones, used
hardcoded UTC offsets (e.g. UTC-8) instead of named timezones (e.g.
America/Los_Angeles). DST transitions caused a one-hour error for two
weeks before it was caught. The offset was correct when originally
configured but became stale after the spring time change.

### Suggested Action
Always use IANA timezone names (America/Los_Angeles, Europe/Berlin) in
scheduling operations, never raw UTC offsets. Offsets change with DST;
timezone names handle transitions automatically.

### Metadata
- Source: user_feedback
- Related Files: memory/2026-04-01.md
- Tags: scheduling, timezones, dst
- Pattern-Key: scheduling.utc-offset-drift
- Recurrence-Count: 1
- First-Seen: 2026-04-01
- Last-Seen: 2026-04-01

---
```

## Learning: Knowledge Gap (Resolved)

```markdown
## [LRN-20260328-002] knowledge_gap

**Logged**: 2026-03-28T10:15:00Z
**Priority**: medium
**Status**: resolved
**Area**: operations

### Summary
API error code 429 requires exponential backoff, not immediate retry

### Details
When a third-party API returned HTTP 429 (rate limited), the agent
retried immediately three times, making the rate limit worse. The
correct behavior is exponential backoff with jitter, respecting the
Retry-After header if present. The agent's training data included
examples of immediate retry for transient errors (5xx), which it
incorrectly generalized to rate limits.

### Suggested Action
On HTTP 429: read the Retry-After header first. If present, wait that
long. If absent, use exponential backoff starting at 1 second with
random jitter. Never retry 429 immediately.

### Metadata
- Source: error
- Related Files: memory/2026-03-28.md
- Tags: api, rate-limiting, retry
- Pattern-Key: api.rate-limit-backoff
- Recurrence-Count: 2
- First-Seen: 2026-03-20
- Last-Seen: 2026-03-28

### Resolution
- **Resolved**: 2026-03-28T11:00:00Z
- **Notes**: Documented in daily notes. Using Retry-After header as standard approach.

---
```

## Error: Recurring Tool Failure

```markdown
## [ERR-20260405-A1B] web_fetch_timeout

**Logged**: 2026-04-05T16:45:00Z
**Priority**: high
**Status**: pending
**Area**: research

### Summary
web_fetch times out on pages with heavy client-side rendering

### Error
```
TimeoutError: web_fetch exceeded 30s for https://example.com/dashboard
Page requires JavaScript execution to render content.
```

### Context
- Operation: fetching documentation from a JS-heavy site
- Timeout config: 30 seconds (default)
- The page returns a shell HTML that populates via client-side JS

### Suggested Fix
Use the browser tool instead of web_fetch for JS-rendered pages.
web_fetch retrieves raw HTML without executing JavaScript. If the
target page relies on client-side rendering, the returned content
will be incomplete or empty.

### Metadata
- Reproducible: yes
- Related Files: memory/2026-04-05.md
- See Also: ERR-20260330-C2D
- Pattern-Key: web.js-render-timeout
- Recurrence-Count: 3
- First-Seen: 2026-03-25
- Last-Seen: 2026-04-05

---
```

## Feature Request

```markdown
## [FEAT-20260402-001] style_guide_checker

**Logged**: 2026-04-02T09:30:00Z
**Priority**: low
**Status**: pending
**Area**: writing

### Requested Capability
Automated check against the project style guide before publishing

### Context
The style guide was updated to prohibit certain formatting patterns
(e.g. excessive headers, bullet-only sections). The agent still uses
the old patterns because the style guide update happened after its
initial training. A pre-publish check would catch violations before
the maintainer has to review manually.

### Complexity Estimate
simple

### Suggested Implementation
Add a pre-publish step that reads the style guide from references/
and checks the draft against its rules. Warn on violations but do
not block publishing.

### Metadata
- Frequency: recurring
- Related Features: publishing workflow
- Related Files: references/style-guide.md

---
```

## Promotion Proposal

```markdown
## [PROMO-20260410-001] verify-api-backoff-after-config-change

**Proposed**: 2026-04-10T17:00:00Z
**Status**: proposed
**Target**: Standing orders or operational guidelines

### Proposed Rule
After any API integration configuration change, verify retry behavior
by triggering a rate limit (or simulating one) and confirming the agent
waits appropriately before retrying.

### Evidence
- Source entries: ERR-20260320-X1Y, ERR-20260325-C2D, LRN-20260328-002
- Recurrence count: 3 occurrences across 3 distinct tasks
- Date range: 2026-03-20 to 2026-03-28
- Pattern-Key: api.rate-limit-backoff

### Rationale
Rate limit handling failures are silent until they cascade. The agent
appears to be working (retrying) but is actually making the problem
worse. Each incident wastes API quota and delays the actual task. A
post-config verification step would catch misconfigured retry behavior
before it compounds in production.

### Maintainer Decision
_(Pending review)_

---
```

## Updating an Existing Entry (Recurrence Bump)

When you find a match during search-before-write, update the existing entry
instead of creating a new one. Change these fields:

**Before:**
```markdown
- Recurrence-Count: 2
- Last-Seen: 2026-03-15
```

**After:**
```markdown
- Recurrence-Count: 3
- Last-Seen: 2026-03-25
- See Also: LRN-20260325-004
```

If the recurrence count hits 3 across 2+ tasks, this entry now qualifies
for a promotion proposal.
