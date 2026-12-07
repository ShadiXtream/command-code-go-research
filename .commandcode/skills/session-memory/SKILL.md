---
name: session-memory
description: Save the conversation as a minimal-token memory bank so any AI agent can resume with full continuity. Use when the user says "save the conversation", "save session", "checkpoint", "handoff", "memory bank", or "resume from session memory".
argument-hint: [optional note]
---

# session-memory

You are maintaining a minimal-token memory bank for this isolated project at
`session-memory/`. The bank lives in `session-memory/memory/`:
- `CURRENT.md` — canonical current state (OVERWRITTEN each save), ≤ ~40 lines / ~600 tokens.
- `DECISIONS.md` — append-only decision ledger.
- `LESSONS.md` — append-only learned lessons / gotchas.

## Save ("save the conversation")

1. Review the conversation. Do NOT paste transcripts or file contents.
2. Extract into the schema in `session-memory/memory/CURRENT.md`.
3. Print a short summary of what will be persisted (files + key items). The
   save trigger itself is the approval; still show the summary for transparency.
4. Write `CURRENT.md` (overwrite). Append new rows to `DECISIONS.md` and
   `LESSONS.md` — dedupe by ID; update status instead of re-adding.
5. Report files written and the approximate token size of `CURRENT.md`.

Token rules:
- No transcripts, no file contents, no duplicated data — paths + commits only.
- `CURRENT.md` ≤ ~40 lines / ~600 tokens; overflow goes to the ledgers.
- Dedupe before append.

## Resume ("resume from session memory")

1. Read `session-memory/memory/CURRENT.md` (always).
2. Read `DECISIONS.md` / `LESSONS.md` only if the task needs history.
3. Never read full transcripts.

## Guardrails

- Write ONLY inside `session-memory/memory/`. Never write to `session-memory/whiteboard/` except via its own gate.
- Never read or write the Research project's locked data (`GOModels.md`,
  `model-benchmarks.csv`, `dataset-lock.json`, `models/*.md`) or `SharedMemory/`.
- Never include secrets, tokens, or personal data.