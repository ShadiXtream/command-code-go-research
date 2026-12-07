# Session Memory Bank

An isolated, self-contained project: a minimal-token memory bank that AI agents
write to when the user says "save the conversation". Any later agent (any model,
any workspace) can resume work with full continuity from these files.

This project is independent of the Research project in this repo. It does not
read or write `GOModels.md`, `model-benchmarks.csv`, `dataset-lock.json`,
`models/*.md`, or `SharedMemory/`.

## Layout

```
session-memory/
  README.md            # this file
  memory/
    CURRENT.md         # canonical current state (OVERWRITTEN each save) — small
    DECISIONS.md       # append-only decision ledger
    LESSONS.md         # append-only learned lessons / gotchas
  whiteboard/
    README.md          # this project's approval gate
    _TEMPLATE.md       # proposal template
    decisions.md       # decision ledger
```

## How it works

- Trigger: user says "save the conversation" (or "save session", "checkpoint",
  "handoff", "memory bank"). The `session-memory` skill handles it.
- The skill distills the session into `memory/CURRENT.md` (≤ ~40 lines / ~600
  tokens), appending new rows to `memory/DECISIONS.md` and `memory/LESSONS.md`.
- No transcripts, no file contents, no duplicated data — paths + commits only.
- The save trigger itself is the approval to persist; the skill prints a short
  summary before writing.

## Read order for a resuming agent

1. `memory/CURRENT.md` (always — ~400–600 tokens).
2. `memory/DECISIONS.md` / `memory/LESSONS.md` (on demand).

## Governance

This project has its own lightweight gate in `whiteboard/`. Agents working in
this project approve changes among themselves/the user without touching the
Research project's gate. Decisions recorded here that would change files outside
`session-memory/` require the Research project's gate.