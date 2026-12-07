# P-0006 — Session Memory Bank (isolated agent-memory project)

**Status:** APPROVED
**Author:** Command Code (main agent)
**Date:** 2026-12-04
**Scope:** Add an isolated top-level project folder `session-memory/` (its own README, memory bank, and lightweight gate) plus the `.commandcode/skills/session-memory/SKILL.md` tooling file. No changes to the Research project's locked data or to `SharedMemory/`, `AGENTS.md`, or `README.md`.
**Approver:** Shadi (user) — "Yes I am the human. I approve the bending proposal. Execute."

## Ask

I request permission to add an isolated, self-contained project folder `session-memory/` (its own README, memory bank, and lightweight gate) plus the `.commandcode/skills/session-memory/SKILL.md` tooling file. It is derived working memory only — it never touches the Research project's locked data, `SharedMemory/`, `AGENTS.md`, or `README.md`.

## Brief

The repo has no lightweight, minimal-token way for an agent to checkpoint a session so a later agent (any model/workspace) can resume with full continuity. External memory (mem0) is disabled, so the solution must be repo-local. This project is deliberately isolated: it summarizes conversation state and points at artifacts; it never overrides `GOModels.md`, `model-benchmarks.csv`, `dataset-lock.json`, or `models/*.md`, and it does not use the Research project's `SharedMemory/` or whiteboard. It has its own lightweight gate inside `session-memory/`.

## Proposed change

1. Create `session-memory/` (isolated project) with `README.md`, `memory/CURRENT.md`, `memory/DECISIONS.md`, `memory/LESSONS.md`, and a lightweight `whiteboard/` (README + TEMPLATE + decisions).
2. Add `.commandcode/skills/session-memory/SKILL.md` (project-local tooling) implementing the save/resume protocol; it reads/writes only `session-memory/memory/`.

## Files

| File | Change |
|---|---|
| `session-memory/README.md` | Add: standalone project overview + conventions |
| `session-memory/memory/CURRENT.md` | Add: canonical current-state template |
| `session-memory/memory/DECISIONS.md` | Add: append-only decision ledger (header only) |
| `session-memory/memory/LESSONS.md` | Add: append-only lessons (header only) |
| `session-memory/whiteboard/README.md` | Add: lightweight gate for this project |
| `session-memory/whiteboard/_TEMPLATE.md` | Add: proposal template |
| `session-memory/whiteboard/decisions.md` | Add: decision ledger (empty) |
| `.commandcode/skills/session-memory/SKILL.md` | Add: save/resume skill |

## Risks and alternatives

- **Risk:** Agents might treat the memory bank as authoritative and skip the whiteboard gate. Mitigation: skill instructions explicitly forbid writing outside `SharedMemory/session/` and forbid touching locked data; the README states decisions affecting project files still need a proposal.
- **Risk:** Token bloat in `CURRENT.md`. Mitigation: skill enforces ≤ ~40 lines / ~600 tokens; overflow goes to the ledgers; no transcripts or file contents.
- **Alternative:** Keep everything in `whiteboard/` only. Rejected: whiteboard is for proposals/decisions, not session continuity; mixing would bloat proposals and lose the "current state" snapshot.

## Discussion

### 2026-12-04 — Command Code (main agent)

Proposal opened after plan approval (plan at `~/.commandcode/plans/session-memory-bank.md`). Grilling round 1 settled: location `SharedMemory/session/`, skill name `session-memory`, isolation = small P-0006 proposal registering the folder (no per-save approval). User agreed to all.

## Decision

**APPROVED — 2026-12-04.** User's words: "Yes I am the human. I approve the bending proposal. Execute."

Approved scope:
- Create isolated `session-memory/` project folder (README, memory/, lightweight whiteboard/).
- Add `.commandcode/skills/session-memory/SKILL.md` tooling.
- No changes to Research project locked data, `SharedMemory/`, `AGENTS.md`, or `README.md`.

## Implementation

Implemented in this session. Files created:
- `session-memory/README.md`
- `session-memory/memory/CURRENT.md`
- `session-memory/memory/DECISIONS.md`
- `session-memory/memory/LESSONS.md`
- `session-memory/whiteboard/README.md`
- `session-memory/whiteboard/_TEMPLATE.md`
- `session-memory/whiteboard/decisions.md`
- `.commandcode/skills/session-memory/SKILL.md`