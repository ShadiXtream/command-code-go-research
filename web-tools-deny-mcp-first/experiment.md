# Experiment record

**Date:** 2026-12-06
**Question:** How do I disable Command Code's built-in `web_fetch` and `web_search` completely, and
use my own MCP tools (Exa, gh_grep, context7 — plus anything similar I add later) instead, because
the built-in tools consume my Command Code quota?
**Answer applied:** user-global `deny` rule for the whole `web_*` tool class, `allow` rules for the
known read-only MCP servers, and a user-tier memory file that steers every agent to MCP.

---

## 1. Objective, stated precisely

Two requirements, and the second is the one that shapes the solution:

1. **Completely** disable `web_search` and `web_fetch` — not "ask first", not "only in some modes".
2. Make **my** tools the replacement, now and for anything I add later, without editing config again.

"Completely" and "later" are the load-bearing words. A solution that names two tools, or that only
holds in the default permission mode, fails both.

## 2. Why the built-in tools are the wrong tool for this machine

From Command Code's own reference (`reference/tools.md`):

> Both web tools are **client-executed through Command Code's own server routes** - a plain tool call,
> not a provider-side feature - so **every model gets web access**, open models included. Both are
> read-only and never prompt.

Independently confirmed by `reference/byok.md`, which lists what stops working under BYOK:

> the server-proxied `web_search`/`web_fetch` tools

Two consequences:

- **They are gateway-billed.** They cost Command Code quota by design; there is no local equivalent.
- **They never prompt.** Being read-only, they are on the free path. A user is never asked before a
  call that spends quota. This is why "just say no at the prompt" was never an option.

## 3. Why no setting exists

`cmdc config list --scope user --json` enumerates the registry. There is **no** tool-enable key:
no `tools.disabled`, no `availableTools`, no `web.enabled`. The only permission-related key is
`permissions.defaultMode` (an enum of modes).

Attempting to write the rule list through the CLI is rejected:

```
Unknown configuration setting: permissions.deny
```

So permission **lists** are file-only, and the file is `~/.commandcode/settings.json`.

There is also no session-level tool-removal switch. `disallowedTools` exists, but only in
**custom-agent** frontmatter (`reference/custom-agents.md`) — it trims a sub-agent's toolset, not the
main session's.

## 4. What was configured

All three layers are **user-global**. Nothing in any project was changed.

### Layer 1 — enforcement: `~/.commandcode/settings.json`

```json
{
  "permissions": {
    "allow": [
      "Shell(cmd:*)",
      "mcp__exa__*",
      "mcp__gh_grep__*",
      "mcp__context7__*"
    ],
    "deny": ["web_*"],
    "defaultMode": "default"
  }
}
```

- `deny: ["web_*"]` — prefix wildcard over the tool name. Covers `web_search`, `web_fetch`, and any
  built-in beginning `web_` that ships later. Deny is evaluated before every mode; it survives
  `--yolo`, `accept-edits`, `plan`, and `dont-ask` alike.
- `allow: ["mcp__exa__*", "mcp__gh_grep__*", "mcp__context7__*"]` — the read-only MCP servers already
  configured no longer prompt, so substituting an MCP call costs nothing in friction.

### Layer 2 — steering: `~/.commandcode/AGENTS.md` (new file)

User-tier memory. Loaded into the system prompt in **every project**, and inherited by sub-agents.
It names the exact MCP tools per task and forbids working around the denial via `curl`/`wget`/headless
browser. It loads before project memory, so any repo's own `AGENTS.md` still refines it.

### Layer 3 — supply: `~/.commandcode/mcp.json` (pre-existing, unchanged)

`gh_grep` (http → mcp.grep.app), `context7` (http), `exa` (http → mcp.exa.ai). No API keys.

## 5. Rollback

| Artifact | Purpose |
|---|---|
| `~/.commandcode/settings.json.bak-20261206` | Original file, before any edit (282 B) |
| `~/.commandcode/settings.json.bak2-20261206` | After edit 1 — literal `WebSearch`/`WebFetch` deny (757 B) |
| `~/.commandcode/settings.json` | Final state (874 B) |
| `~/.commandcode/AGENTS.md` | New file; delete it to revert the steering layer only |

Revert = copy a backup over `settings.json`, delete `AGENTS.md`. Deny is additive across settings
files, so a **user-global** deny cannot be cancelled by any project file — a project can only add more.

## 6. Verification actually performed

- Deny/allow lists printed back from disk and matched intent.
- Both backups confirmed present, with sizes.
- Docs cross-checked in four independent files before writing:
  `permissions.md` (rule shape, wildcards, precedence, decision ladder), `tools.md` (execution path),
  `byok.md` (billing path), `memory.md` (three memory tiers).
- **Live end-to-end test after reopening Command Code** (see `observations.md` §10–§11):
  - Fresh sessions deny `web_search` and `web_fetch` with `Blocked by permission deny rule web_*`.
  - Fresh sessions execute `mcp__exa__web_search_exa` successfully.
  - Every write now verified BOM-free and Node-parseable.

## 6a. Two bugs found by testing — and what they cost

**Bug 1: the settings file was silently discarded.** PowerShell 5.1 `Set-Content -Encoding UTF8` wrote a
UTF-8 **BOM**; Node's `JSON.parse` throws on a BOM, so the whole file — `deny`, `allow`,
`defaultMode` — was ignored. Every web tool ran, and so did an explicitly denied probe command. The
first test round "passed" while nothing was enforced. Verification was `ConvertFrom-Json`, which
tolerates a BOM; **the check passed on exactly the difference that mattered.**

**Bug 2: the running session never applied the edit.** Even BOM-free, this session kept allowing
`web_search`/`web_fetch` while fresh `cmdc -p` sessions denied them. Permissions need a **fresh
session**, not merely the next round.

**Bug 3 (pre-existing, not mine): the Exa agent had no Exa tools.** Both `search-agent-master`
definitions declared non-canonical tool ids (`web_search_exa` instead of
`mcp__exa__web_search_exa`), so the allowlist matched nothing and granted the *built-in* web tools
instead — routing the agent straight into the denial. Fixed with a global
`~/.commandcode/agents/search-agent-master-exa.md` using raw MCP names plus a non-negotiable EXA-FIRST
clause; re-test succeeded using `mcp__exa__web_search_exa` only.

## 7. Known gaps

1. **Deny ≠ removal from context.** The tools remain advertised to the model. It may try once, hit the
   denial, and adapt. There is no main-session removal switch.
2. **`allow` cannot use bare server wildcards.** `mcp__*` is ignored in `allow` (deny/ask only), so
   each server must be named. A newly added server therefore prompts once — by design.
3. **Reload timing.** A running session adopts most settings at the start of its next round; a clean
   confirmation requires a restart.
