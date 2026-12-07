# P-0005 — Free web search + web fetch via project-scoped MCP (replace Command Code paid tools)

**Status:** OPEN  
**Author:** Glyph Cluster (this session)  
**Date:** 2026-12-02  
**Scope:** Project-scoped MCP configuration and minimal supporting notes for web search/fetch in this repository (`F:\AI REPO\Playground\Research`). No changes to production app code unless explicitly added later via a new proposal.  
**Approver:** user (explicit approval required)

## Ask

I want explicit approval to configure a **free, no-paid-API-key** web search + web fetch path in this project scope by adding a project-scoped MCP server.

**Decision requested (choose one):**

- **Option B (proposed, NOT validated as reliable):** Add `nickclyde/duckduckgo-mcp-server` as a **project-scoped** MCP server using `uvx duckduckgo-mcp-server` (stdio). Provides `search` and `fetch_content` with no API keys and no Docker. **Smoke test (2026-12-03, temp MCP client, no project config changed):** `tools/list` PASS (`search`,`fetch_content`,`expand_link`); `fetch_content https://example.com` PASS; `search` **FAIL** on 3 queries — DDG returned `HTTP 202` / “bot detection / TLS fingerprint” with no usable results. Conclusion: fetch works, search unreliable in this environment as-is.
- **Option A (recommended for reliability, needs setup):** Self-hosted **SearXNG + `ihor-sokoliuk/mcp-searxng`** (search + `web_url_read`), free/no API key, better reliability via metasearch aggregation. Requires Docker/SearXNG service (Docker not installed here).
- **Option C (investigate before deciding):** Try `duckduckgo-mcp-server[browser]` backend or another free no-key MCP (e.g. `mrkrsl/web-search-mcp`, OpenSERP) with a temp smoke test, then revise proposal to the best passing option. I can run these temp tests without changing project config.

I am asking you to approve **Option B scope only** (or to reject/change it). Anything outside the approved scope requires a new proposal.

## Brief

- Goal (standing objective context): find and configure the best reliable free alternative to Command Code’s paid `web_search`/`web_fetch` in this project scope, then validate with tests/report.
- Preflight (2026-12-02, live evidence):
  - `git status --short`: untracked `.commandcode/` only (no other changes).
  - `docker --version`: not found (so Option A needs extra setup not present).
  - Node `v22.14.0`, npm `10.9.2`, `uv 0.11.26`, Python `3.14.6` available on PATH.
  - `cmdc mcp list`: only user-scoped `gh_grep` (http), `context7` (http) configured.
  - No project-scoped MCP config files found under repo (searched for `*mcp*.json/toml/yaml/yml` under repo, excluding noisy dirs; none found). `.commandcode/settings.local.json` exists with `disabledSkills` only.
- Research (from prior session agents): see earlier synthesis. Key points: SearXNG+`mcp-searxng` is strongest free/no-key both-tools option if self-hosted; `duckduckgo-mcp-server` is easiest no-key both-tools option (`search`, `fetch_content`) but more brittle due to DDG scraping/rate limits/bot defenses.
- This proposal chooses Option B to deliver a working, validated free replacement path now with minimal friction, while documenting Option A as a later hardening step.

## Proposed change (Option B, if approved)

1. **Add a project-scoped MCP server** via Command Code CLI (`cmdc mcp add`) with scope `project`:
   - Name (suggested): `ddg` (or `web-free`; I will use a clear name and state it in implementation notes)
   - Transport: `stdio`
   - Command: `uvx duckduckgo-mcp-server`
   - No secrets/env required.
2. **Do not commit secrets.** No API keys needed.
3. **Validation (after install):** run a small set of smoke tests and record results in a report (see Implementation). Examples:
   - Search: a narrow query (e.g., “SearXNG Docker compose example 2026”) via the MCP tool and confirm non-empty results.
   - Fetch: fetch a known public URL (e.g., a docs page) and confirm readable content is returned.
   - Note any rate-limit/bot-block behavior observed.
4. **Deliverable:** a short report in chat (and optionally a markdown file added in a follow-up proposal if you want it committed) summarizing: what was configured, exact config/command used, test results, limitations, and recommended next step (Option A if desired).

## Files

| File | Change |
|---|---|
| Project MCP configuration (location to be confirmed at implementation time; likely under `.commandcode/` project-scoped MCP config as managed by `cmdc mcp add --scope project`, or equivalent project file per Command Code behavior) | **Add** project-scoped MCP server entry for `duckduckgo-mcp-server` (stdio, `uvx`). Exact path/name will be recorded in Implementation. |
| `SharedMemory/whiteboard/P-0005-free-web-search-fetch-mcp.md` | **Edit** to record Decision, Implementation, verification evidence once approved/done (this file). |
| `SharedMemory/whiteboard/decisions.md` | **Edit** (append row) only if user explicitly approves/rejects and decision is recorded (per whiteboard rules). |

No other project files planned. If any other file must change, I will stop and open a new proposal.

## Risks and alternatives

- **Risk:** DuckDuckGo scraping can be rate-limited or blocked (CAPTCHA/bot detection); reliability is lower than hosted APIs or a well-tuned SearXNG instance. Mitigation: document failures, suggest Option A or add Playwright MCP later (separately proposed).
- **Risk:** `uvx` downloads/caches packages on first run; may need network. Mitigation: note in report.
- **Risk:** Tool names exposed by the MCP server may differ from Command Code’s built-in `web_search`/`web_fetch` naming; agent must use the new MCP tools. Mitigation: document tool names in report.
- **Alternative:** Implement Option A now — rejected for this proposal because Docker is not installed and adds setup/ops burden; better as a follow-up after validating the need.
- **Alternative:** Hosted free tiers (Brave/Tavily/Exa/Jina/Firecrawl) — rejected due to API keys/credits/rate limits and not “no paid API key, self-contained” in the same way; can be reconsidered separately.

## Discussion

### 2026-12-02 — Glyph Cluster (this session)

- Preflight confirms Option A is not immediately feasible without installing/running Docker and a SearXNG stack; Option B is executable now on this machine.
- I will not run `cmdc mcp add --scope project ...` until you explicitly approve this proposal (status remains OPEN until you say so).

## Decision

Pending. (Awaiting explicit user approval. Example approval: “Approve P-0005 Option B as written.”)

## Implementation

Not started.