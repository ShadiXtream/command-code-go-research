# Research — Web Tools: Deny Built-ins, MCP First

An **isolated sub-research session** inside the parent `Research` repository, recording the
2026-12-06 experiment: **disable Command Code's built-in `web_search` / `web_fetch` globally, and
route all web access through MCP servers instead.**

Each chat with its own goal is a sub-research project under `Research/`, isolated from the parent's
own workstream. This folder is that boundary for this session: it owns everything below it and touches
nothing outside it.

- **Parent repository:** `F:\AI REPO\Playground\Research` (model-benchmark work)
- **This sub-research session:** `F:\AI REPO\Playground\Research\web-tools-deny-mcp-first`
- **Subject machine:** Windows, Command Code CLI (`cmdc`)
- **Scope of change:** user-global config only (`~/.commandcode/`). No repo files outside this folder.

## Status

| Item | State |
|---|---|
| Global deny of `web_*` | Applied; **live-tested**, both tools denied |
| Global allow for read-only MCP servers | Applied; Exa search executes unprompted |
| Global memory (`~/.commandcode/AGENTS.md`) | Written |
| `search-agent-master-exa` (global) | **Fixed** — was granting no Exa tools; re-test passed |
| Files outside this folder modified | No repo files; `~/.commandcode/` only |

> **Test result:** `web_search` and `web_fetch` are denied in fresh sessions
> (`Blocked by permission deny rule web_*`), and the Exa MCP route works. Getting there exposed three
> bugs — a UTF-8 BOM that made the whole settings file silently ignored, a running session that never
> applied the edit, and a pre-existing agent whose `tools` list named non-canonical MCP ids. See
> `observations.md` §10–§11 and `lessons.md` §12–§16.

## How to read this

| File | Contents |
|---|---|
| [`experiment.md`](./experiment.md) | What was done: objective, exact config, rollback, verification, gaps |
| [`observations.md`](./observations.md) | Evidence trail — doc quotes, command outputs, file states, decision timeline |
| [`lessons.md`](./lessons.md) | Distilled, transferable lessons (the durable output) |
| [`evidence/`](./evidence/) | Frozen snapshots of live config and the resulting state |

## Isolation rules for this sub-research

1. This folder is self-contained: it imports nothing and is imported by nothing in the parent.
2. It is not parent-repo content — do not treat it as a package, benchmark, or shared library.
3. The parent's approval gate (`SharedMemory/whiteboard`) is not engaged, because nothing outside
   this folder changes. If this work ever needs to touch parent files, it stops and opens a proposal.
4. Not under version control. If it should be, `git init` **here** — never re-root the parent.
