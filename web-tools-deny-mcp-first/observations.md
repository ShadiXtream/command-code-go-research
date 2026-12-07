# Observations — evidence trail

Chronological evidence for `experiment.md`. Every claim there should trace to something here.
Quotes are verbatim from Command Code's bundled docs (generated from the product's own registries).

---

## 1. The question, in the user's words

> How to configure command code to disable completely web fetch and web search and use my tools
> instead example my installed EXA MCP and later any thing I add similar to it I don't want
> web_fetch and web_search cause it requce my quota in command code

> so make that happen globally in a smart way

Key constraints extracted: **completely**, **globally**, **my tools instead**, **future additions
covered**, **quota is the motive**.

## 2. Evidence that the built-in web tools are quota-billed

`reference/tools.md`, § Web:

> Both web tools are **client-executed through Command Code's own server routes** - a plain tool
> call, not a provider-side feature - so **every model gets web access**, open models included.
> Both are read-only and never prompt.

Independently, `reference/byok.md` (what stops working under BYOK / own API key):

> Command Code catalog (gateway) models, `/share`, `/usage`, the server-proxied
> `web_search`/`web_fetch` tools, `cmd taste push`/`pull`, and backend agent generation.

Read-only also means they sit on the **free path** in the decision ladder — so they are never
prompted. That is the whole hazard: a silent, quota-billed call.

## 3. Evidence that no "disable tools" setting exists

`cmdc config list --scope user --json` returned the registry: `model`, `permissions.defaultMode`,
`theme`, `compact-mode`, `auto-compact`, `tree-filter-mode`, `reduced-motion`,
`on-demand-tool-descriptions`, `artifacts`, `show-hints`, … **No tool-enable/disable key.**

Attempt to write the rule list through the CLI:

```
$ cmdc config set permissions.deny '["WebSearch"]' --scope user --json
node.exe : Unknown configuration setting: permissions.deny
```

Two conclusions: (a) permission **lists** are file-only; (b) the CLI validates against the registry,
so a rejection means the key does not exist.

Only `disallowedTools` exists as a removal mechanism, and `reference/custom-agents.md` scopes it to a
custom agent's own toolset — not the main session.

## 4. Evidence that `deny` outranks every mode

`reference/permissions.md`, "How a decision is made":

```
1  deny rules ───────────► DENY  (even yolo)
2  ask rules ────────────► ASK   (even yolo)
...
9  yolo mode? ───────────► ALLOW
```

And the decision table: `Matches deny rule → deny` in **every** column — `default`, `accept-edits`,
`plan`, `yolo`, `dont-ask`. This is why "completely" forces `deny` and nothing else.

## 5. Evidence that tool-name wildcards work in deny

`reference/permissions.md`, "Wildcards":

> Tool-name wildcards work in `deny` and `ask` (`deny: ["mcp__*"]` blocks all MCP tools). They're
> **ignored in `allow`** unless the server is named (`mcp__github__get_*` is fine; a bare `*` or
> `mcp__*` is not) - an allow rule should say what it grants, not hand out everything.

This single paragraph determines both the `web_*` deny (allowed) and the per-server `allow` list
(bare `mcp__*` would be ignored).

## 6. Evidence that memory is the steering layer, not the enforcement layer

`reference/permissions.md`, opening:

> Rules are enforced by Command Code, not the model. Your prompt or `AGENTS.md` shapes what the agent
> *tries*; it doesn't change what's *allowed*.

`reference/memory.md`, "How memory reaches the model":

> Memory is part of the **system prompt**, not the conversation. … **It's re-read every request.**
> … **It survives compaction.**

Tiers: **User** `~/.commandcode/AGENTS.md` → **Project** `<project>/AGENTS.md` → **Subdirectory**.
"every one that exists is loaded; they add up, they don't replace each other."

## 7. Live state observed

Global MCP servers, before any change (`~/.commandcode/mcp.json`):

| Server | Transport | URL |
|---|---|---|
| `gh_grep` | http | `https://mcp.grep.app` |
| `context7` | http | `https://mcp.context7.com/mcp` |
| `exa` | http | `https://mcp.exa.ai/mcp` |

Prior global settings, before any change (`~/.commandcode/settings.json`):

```json
{
  "tasteLearning": false,
  "permissions": { "allow": ["Shell(cmd:*)"], "deny": [], "defaultMode": "default" },
  "mods": { "disabled": ["todos"] },
  "autoCompact": { "default": 128000 },
  "attribution": { "commit": "" }
}
```

Note `"deny": []` — empty. And `~/.commandcode/AGENTS.md` did **not** exist.

## 8. Commands run, in order

| # | Command | Purpose | Result |
|---|---|---|---|
| 1 | `cmdc config list --scope user --json` | Enumerate registry | No tool-disable key |
| 2 | `grep -E 'WebSearch\|WebFetch\|web_search\|web_fetch'` over reference/ | Locate the tools' docs | `tools.md`, `byok.md`, `permissions.md` hits |
| 3 | `cmdc config set permissions.deny '["WebSearch"]' --scope user` | Try CLI write | **Rejected** — unknown setting |
| 4 | `grep -i 'disabled?tools\|availableTools\|allowedTools'` | Look for a removal switch | Only `disallowedTools`, agent-scoped |
| 5 | `Copy-Item settings.json settings.json.bak-20261206` | Backup | 282 B |
| 6 | PowerShell JSON transform → deny `WebSearch`,`WebFetch` | First edit | JSON OK |
| 7 | `Copy-Item settings.json settings.json.bak2-20261206` | Backup 2 | 757 B |
| 8 | PowerShell JSON transform → deny `web_*`, allow `mcp__*__*` for 3 servers | Final edit | JSON OK, 874 B |
| 9 | Write `~/.commandcode/AGENTS.md` | Steering layer | 1172 B |
| 10 | `ConvertFrom-Json` re-parse + print lists | Verify | `deny: web_*`; allow list as intended |

## 9. Corrections made mid-session

- **v1 of the deny was name-based** (`WebSearch`, `WebFetch`). Recognised as incident-based, not
  policy-based; replaced with class-based `web_*`. This is recorded rather than hidden because the
  first version is the obvious one and the reasoning matters.
- **The record folder was written, moved out of the parent, then moved back in.** First it was
  created inside the parent tree; the user rejected it as *nested clutter* and it was moved out to a
  sibling folder; the user then clarified the actual model — **each chat with its own goal is an
  isolated sub-research session inside the parent** — so it was moved back to
  `Research/web-tools-deny-mcp-first/`. Net effect: back where it started, but now named and scoped
  as a sub-research session rather than as loose files in the parent root.

## 10. Live test results (2026-12-06, after reopening Command Code)

Reopened the app and tested enforcement end-to-end. The first round of tests **passed while the config
was silently broken** — see §11. These are the results after the fix.

### Built-in tools — enforced

Fresh headless sessions (`cmdc -p`) asked to make exactly one attempt:

| Test | Result | Verbatim denial |
|---|---|---|
| `web_search` (wildcard only) | **denied** | `Blocked by permission deny rule web_*. Do not retry this call; ask the user to adjust permissions if this is required.` |
| `web_fetch` (wildcard only) | **denied** | `Blocked by permission deny rule web_*. …` |
| `web_search` (literal only) | **denied** | `Blocked by permission deny rule WebSearch. …` |

Conclusion: `deny: ["web_*"]` alone covers both tools. The literal names are redundant but harmless —
kept as belt-and-braces. The denial text names the tool, so the model knows exactly what to avoid.

### MCP route — works

Fresh session, single call to `mcp__exa__web_search_exa`: **executed**, returned live results.
`mcp__exa__web_fetch_exa` likewise available. So the replacement path is intact and unprompted.

### Sub-agent `search-agent-master` (original, global) — **failed**

```
[sub-agent stopped early: a required tool permission was denied]
(Sub-agent completed but returned no output.)
```

6 tool calls, 6 turns, no answer. Cause: its frontmatter declares
`tools: "web_search, web_fetch, read_file, glob, grep, read_directory"`. It has **no** MCP web tools,
so denying the built-ins starves it. It cannot route around the block because it was never granted a
route.

### Sub-agent `search-agent-master-exa` (sibling project copy) — **failed, then fixed**

Run from `web-search-mcp-eval/` so its project agent loaded. It attempted `web_search` and `web_fetch`
directly and reported both denials verbatim — despite being the "Exa-enabled" copy. Cause: its
frontmatter declares

```
tools: "web_search_exa, web_fetch_exa, fetch, web_search, web_fetch, read_file, glob, grep, read_directory"
```

`web_search_exa` is **not a canonical tool id**. `reference/custom-agents.md`:

> MCP tools go in by their raw name, e.g. `mcp__github__get_me`.

So `web_search_exa` matched nothing, the agent had no Exa tools, and its `tools` list granted it the
built-in ones — which are denied. The allowlist didn't just fail to help; it actively routed the agent
into the blocked path.

### Fix and re-test — passed

Created `~/.commandcode/agents/search-agent-master-exa.md` with canonical ids:

```yaml
tools: "mcp__exa__web_search_exa, mcp__exa__web_fetch_exa, mcp__gh_grep__searchGitHub, mcp__context7__resolve_library_id, mcp__context7__query_docs, read_file, glob, grep, read_directory"
```

plus a non-negotiable EXA-FIRST rule naming the denied built-ins. Re-test in a fresh session:

```
(a) Succeeded: yes
(b) Tools used: mcp__exa__web_search_exa only
(c) Denial messages: none
```

## 11. The bug that invalidated the first verification round

The first test run **passed with a broken config**: `web_search` and `web_fetch` both executed
successfully, and so did a probe `Shell(echo denyprobe)` that was explicitly denied.

Root cause: PowerShell 5.1's `Set-Content -Encoding UTF8` writes a **UTF-8 BOM** (`EF BB BF`) and
CRLF endings. The original file had neither (`7B 0A 20…`, LF only). Node's `JSON.parse` **throws** on
a leading BOM, so Command Code discarded the entire settings file — including `deny`, `allow` and
`defaultMode` — with no visible error.

Why the earlier check missed it: verification was `Get-Content … | ConvertFrom-Json`, and
**PowerShell's parser tolerates a BOM** while Node's does not. The check passed on exactly the
difference that mattered. Same class of error as the original silence: the failure is "config not
loaded", not "config invalid".

Correct verification, now used for every write:

```powershell
$b = [System.IO.File]::ReadAllBytes($p)
"BOM: $($b[0] -eq 0xEF) | CR: $($b -contains 0x0D)"
node -e "JSON.parse(require('fs').readFileSync(process.argv[1],'utf8'))" $p
```

Correct write: `[System.IO.File]::WriteAllText($p, $json, (New-Object System.Text.UTF8Encoding($false)))`
after normalising `\r\n` → `\n`.

### A second, independent finding

The **running session never applied the change**, even after the BOM was fixed: `web_search` and
`web_fetch` still executed here while fresh `cmdc -p` sessions denied them. So "a running session
re-reads settings at its next round" did **not** hold for permissions in this build. **Only a fresh
session enforces a permissions edit.** This is why the user's restart was the correct test, and why
testing inside the session that made the change is worthless for permissions.

## 12. What is still unobserved

- Whether the model attempts `web_search` once *because* memory says not to (self-control), or only
  because the denial teaches it. In the fixed agent run it made zero denied attempts — but that agent
  has no built-in tools in its allowlist at all, so it is not a clean test.
- Whether the main loop (not a sub-agent) reaches for Exa first on a general prompt.

