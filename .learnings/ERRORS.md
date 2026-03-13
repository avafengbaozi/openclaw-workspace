# Errors Log

Command failures, exceptions, and unexpected behaviors.

---

## [ERR-20260313-001] clawhub inspect

**Logged**: 2026-03-13T22:50:00+08:00
**Priority**: medium
**Status**: pending
**Area**: config

### Summary
`clawhub inspect pskoett/self-improving-agent` failed with "Skill not found", while installing by plain slug `self-improving-agent` succeeded.

### Error
```
- Fetching skill
✖ Skill not found
Error: Skill not found
```

### Context
- Command attempted: `clawhub inspect pskoett/self-improving-agent`
- Related install then succeeded with: `clawhub install self-improving-agent`
- Indicates the public page URL/owner path does not map directly to the installable CLI slug in this case

### Suggested Fix
When a ClawHub page uses an owner-prefixed URL, verify the actual install slug with `clawhub search` or try the plain slug before assuming the package is unavailable.

### Metadata
- Reproducible: unknown
- Related Files: skills/self-improving-agent/SKILL.md

---
