# Learnings

Corrections, insights, and knowledge gaps captured during development.

**Categories**: correction | insight | knowledge_gap | best_practice
**Areas**: frontend | backend | infra | tests | docs | config
**Statuses**: pending | in_progress | resolved | wont_fix | promoted | promoted_to_skill

## Status Definitions

| Status | Meaning |
|--------|---------|
| `pending` | Not yet addressed |
| `in_progress` | Actively being worked on |
| `resolved` | Issue fixed or knowledge integrated |
| `wont_fix` | Decided not to address (reason in Resolution) |
| `promoted` | Elevated to CLAUDE.md, AGENTS.md, or copilot-instructions.md |
| `promoted_to_skill` | Extracted as a reusable skill |

## Skill Extraction Fields

When a learning is promoted to a skill, add these fields:

```markdown
**Status**: promoted_to_skill
**Skill-Path**: skills/skill-name
```

Example:
```markdown
## [LRN-20250115-001] best_practice

**Logged**: 2025-01-15T10:00:00Z
**Priority**: high
**Status**: promoted_to_skill
**Skill-Path**: skills/docker-m1-fixes
**Area**: infra

### Summary
Docker build fails on Apple Silicon due to platform mismatch
...
```

---

## [LRN-20260313-001] correction

**Logged**: 2026-03-13T22:52:00+08:00
**Priority**: medium
**Status**: pending
**Area**: config

### Summary
When judging Feishu capabilities, do not rely only on the currently visible skill list; verify actual registered plugins/tools via runtime status when possible.

### Details
I initially told the user that Feishu chat/message communication was not clearly available because the loaded skill list only showed Feishu doc/drive/wiki/perm-related skills. Later, `openclaw status` and hook command output showed `feishu_chat` was actually registered and the Feishu channel was configured OK. The earlier answer was too conservative and incomplete.

### Suggested Action
For future Feishu capability checks, run `openclaw status` or inspect runtime plugin registration before claiming chat capability is unavailable.

### Metadata
- Source: user_feedback
- Related Files: .learnings/LEARNINGS.md
- Tags: feishu, capability-detection, correction

---

## [LRN-20260313-002] correction

**Logged**: 2026-03-13T23:12:30+08:00
**Priority**: high
**Status**: pending
**Area**: config

### Summary
When a pairing request is detected, immediately surface the approval path to the user instead of only reporting that a pairing event exists.

### Details
I found the Feishu pairing request in logs but initially only reported that a pairing event happened and focused on scope/config diagnosis. I did not proactively tell the user that they could approve it with `openclaw pairing list feishu` / `openclaw pairing approve feishu <code> --notify`, nor did I immediately check pending pairing requests. That created unnecessary confusion and delay.

### Suggested Action
For future channel pairing incidents: after detecting a pairing request, check `openclaw pairing list <channel>` right away and tell the user the exact next step (or offer to approve it immediately if they want).

### Metadata
- Source: user_feedback
- Related Files: .learnings/LEARNINGS.md
- Tags: pairing, feishu, workflow, correction

---

