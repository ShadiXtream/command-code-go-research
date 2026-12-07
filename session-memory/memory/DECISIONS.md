# Decisions — Session Memory Bank

Append-only. Never edit or delete a row — add a correction row referencing it.

| ID | Date | Decision | Rationale | Evidence (file/commit/URL) | Status |
| D-001 | 2026-12-04 | Location = top-level `session-memory/` (isolated), not `SharedMemory/session/` | Isolation from Research project; own gate | plan §Storage layout | active |
| D-002 | 2026-12-04 | Skill name = `session-memory` | Noun for artifact; triggers cover invocation | plan §Skill | active |
| D-003 | 2026-12-04 | Isolation = own lightweight gate in `session-memory/whiteboard/`; no Research SharedMemory edits | Honors "no related thing to original project" | plan §Governance | active |
| D-004 | 2026-12-04 | Plan stress-tester = `grill-me` (mattpocock), not `drill-me` (tutor) | `drill-me` (timini) is a tutor variant; `grill-me` stress-tests plans | Exa search; installed `.agents/skills/grill-me` | active |
| D-005 | 2026-12-04 | Bank schema = CURRENT.md (overwrite, ≤600 tok) + DECISIONS.md + LESSONS.md | Minimal tokens for resuming agent; history where it matters | plan §Schemas | active |
| D-006 | 2026-12-04 | Save trigger = approval to persist (summary shown first) | Taste: explicit approval gate before saving learnings | plan §Skill | active |