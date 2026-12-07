# Lessons — distilled

Transferable reasoning from the 2026-12-06 session. Not a log; only what generalizes.

## 1. Classify the mechanism before choosing the control

The decisive fact was invisible from the tool names: both web tools are **"client-executed through
Command Code's own server routes"**. That one sentence reframes the problem:

- They are **gateway-billed**, not provider-side — confirmed independently by the BYOK page listing
  them among features that stop working with your own key.
- They are **read-only**, so they never prompt. Someone reading only "web access" assumes a prompt
  exists. It doesn't. Silence is the default, and silence spends quota.

**A cost problem is not a permission problem until you check how the tool is executed.** Assuming
"web tools prompt, so I'll just decline" would have changed nothing.

## 2. The registry is the proof; a rejected write is evidence, not a syntax error

There was no setting. The tempting move is to invent `"web": {"enabled": false}` — a key that parses
cleanly and does nothing, the worst failure mode because it *looks* configured.

Two cheap probes settled it:

- Enumerate the registry (`cmdc config list --json`) — no tool-disable key exists.
- Attempt the write (`cmdc config set permissions.deny …`) → **Unknown configuration setting**. The
  CLI validates against the registry, so rejection proves nonexistence, not bad syntax.

**Never invent a config key.** If it isn't in the registry, it's a comment in a JSON file.

## 3. "Completely" admits exactly one mechanism

The word rules out `ask` (still reachable under `--yolo`) and rules out a mode (`yolo` re-allows).
Only `deny` is evaluated above every mode — rung 1 of 13, and the decision table shows `deny` in every
mode's column. **If the requirement is "never, under any circumstances," deny is not one option among
several; it is the only option.**

## 4. Wildcard by class, not by name

The first edit listed `WebSearch`, `WebFetch` — two incidents, not a policy. The next built-in tool
would leak through silently.

Final: `deny: ["web_*"]`, matched on the tool-name prefix. **When asked to disable a class, match the
class.** Enumerate only when the members share no shape.

## 5. Deny alone under-delivers — policy is enforcement *plus* steering

Blocking without redirecting yields a model that bounces off a denial. Three layers, each covering a
distinct failure:

| Layer | Mechanism | Fails alone because |
|---|---|---|
| Enforcement | `deny: ["web_*"]` | Tool still advertised; the model may try it and waste a round |
| Friction | `allow: ["mcp__exa__*", …]` | Routing to a tool that then prompts is not a substitute |
| Steering | `~/.commandcode/AGENTS.md` | Prose can't block; only shapes what the model tries |

The docs state these are different authorities: rules are *"enforced by Command Code, not the model"*;
memory *"shapes what the agent tries; it doesn't change what's allowed."* **Either alone is half a
solution.**

## 6. Pick the memory tier by blast radius, not convenience

The need was "every project, forever" → **user tier** (`~/.commandcode/AGENTS.md`). Editing the
current repo's `AGENTS.md` was easier and wrong: it wouldn't follow the user to the next repo.

Order is user → project → subdirectory, later more specific. A *generic* rule belongs at the user
tier so projects can refine it; at the project tier it looks like a repo convention and protects
nothing else.

## 7. Allow the audited; gate the unknown

`mcp__*` is ignored in `allow` anyway. But even where it worked, breadth would be wrong: auto-allowing
an MCP server you haven't inspected deletes the only security review it will ever get — the first-run
prompt. **Allow the servers known read-only (search, fetch, code search, docs); let everything else
prompt once, then narrow explicitly.**

## 8. Static rules before hooks

A `PreToolUse` hook can return `permissionDecision: "allow"` and would auto-approve every MCP call.
Rejected: it adds an executable, a restart requirement, and a fail-open mode (hook crashes → "no
opinion" → allow). The requirement was fully met by static rules.

**Hooks are for logic (conditional, computed, cross-call); static rules are for policy.** Reach for a
hook only when the decision needs information a static rule cannot see.

## 9. For questions about the tool itself, read the reference tree

Four independent reference files had to agree before the write was safe: `permissions.md` (syntax,
precedence), `tools.md` (execution path), `byok.md` (billing path), `memory.md` (tiers). These are
generated from the same registries that drive the product. Grepping the codebase or answering from
memory would have been slower and less reliable.

## 10. Write settings by validated transform, with backups

The CLI refuses permission lists, so a manual edit is unavoidable. The safe shape:

1. **Back up first** — a dated `.bak` next to the file.
2. Read → parse → **mutate the object** → serialize. Never string-replace JSON.
3. Re-parse to prove the file is still valid.
4. Print the resulting lists so the diff is visible.

The failure mode of hand-edited JSON is silent: no syntax error at launch, just **no rules loaded**.

## 11. Isolation is a boundary, not a location

The record was written inside the parent, moved to a sibling folder, then moved back in. The content
was correct the whole time; only the framing was wrong. Two mistakes, opposite directions:

- **Too loose:** files dropped in the parent root look like parent-repo content and fall under its
  approval gate.
- **Too far:** a sibling folder outside the parent breaks the rule that every chat with its own goal
  is a **sub-research session inside** the parent.

The right shape is a **named, self-contained subfolder** under the parent: `Research/<kebab-name>/`,
owning everything below it and touching nothing outside it. Siblings of the repo were the wrong
reading of "isolated". **Isolation is a boundary you draw, not a distance you travel.**

## 12. Verify with the same parser the product uses — not a forgiving one

The config was silently discarded for an hour and every test "passed". PowerShell's `ConvertFrom-Json`
accepts a UTF-8 BOM; Node's `JSON.parse` throws on it, and Command Code runs on Node. The verification
used the tolerant parser and validated exactly the wrong thing.

**Test with the consumer's parser.** `node -e "JSON.parse(...)"` costs one command and would have caught
it immediately. A green check from a different implementation means nothing.

Corollary: **write files with the encoding the original had.** The user's file was LF, no BOM;
PowerShell 5.1's `-Encoding UTF8` is BOM+CRLF. That is not cosmetic — it changed whether the file
loaded at all.

## 13. A passing test on a broken system is the most dangerous result

The first test round showed `web_search` succeeding and an explicitly denied `echo` running. The
correct reading was "**nothing is enforced**", which is what led to the BOM. The wrong reading was
"the rule syntax is unsupported, try other syntaxes" — which is what actually happened first, wasting
a round adding literal rules to a file that was never being read.

**When a deny rule appears ignored, test a rule you know is trivial** (`Shell(echo x)`) before
reworking the rule you care about. It separates "rules broken" from "this rule's pattern is wrong" in
one step.

## 14. Fresh session, not "next round" — for permissions

Docs claim a running session adopts settings at its next model round. In this build, permissions did
not: the session that made the edit kept allowing `web_search`, while parallel fresh `cmdc -p` sessions
denied it.

**Never test a permissions change inside the session that made it.** The change is where it was made;
the test must be a new process. Headless `cmdc -p` is the cheapest honest test — it also proved
print mode blocks shell while allowing read-only tools, which is enough to test a deny.

## 15. Sub-agent allowlists fail silently and route the agent into the block

`tools: "web_search_exa"` looks right and grants **nothing**, because the id is
`mcp__exa__web_search_exa`. Worse than being absent: the same list also granted the built-in
`web_search`/`web_fetch`, so the "Exa-enabled" agent had no Exa at all and only had the denied tools.
The failure surfaced as a generic `a required tool permission was denied` with no output.

**A sub-agent's tool list is a security boundary and a capability boundary at once.** Two rules:

1. Use canonical ids verbatim; check the reference (`MCP tools go in by their raw name`).
2. When you deny a tool class globally, **audit every agent frontmatter that lists it.** A deny is a
   global change with sub-agent consequences, and the deny's own tests will all pass.

## 16. Deny the built-ins, then supply the route

The end state needed four pieces, not one: the `web_*` deny, MCP `allow` rules, user-tier memory, and
**an agent definition that actually holds the MCP tools**. The last one was pre-existing and broken;
the deny merely revealed it. **Enforcement exposes latent capability gaps that were invisible while
the fallback worked.**

## Open questions

- Does a fresh session attempt the denied tool once before switching to MCP, or does memory suppress
  the attempt? Needs observation, not config.
- If a session-level tool allowlist/denylist ever ships, this three-layer stack collapses to one key.
- Could `disallowedTools` on a custom agent be the supported path for trimming the main toolset, with
  the session delegating to that agent by default? Untested.
