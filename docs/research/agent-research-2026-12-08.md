# PerFiApp Agent Research — 2026-12-08

**Third run. Delta report vs 2026-06-24.** Prior findings not repeated unless status has changed. This run covers the full 5.5-month gap since the last scan. Rotation emphasis: model availability updates (esp. Fable 5 export-control resolution), Claude Code changes since v2.1.187, CDBA/RTR status, MCP stateless protocol, KOHO license, new CVEs, and new Anthropic models.

---

## Executive Summary

Three findings require immediate action this week:

1. **CVE-2026-88968 / CVE-2026-103435 (CVSS 8.8) — Edit tool TOCTOU race, patched in Claude Code v2.1.251.** Two chained symlink-following / time-of-check-time-of-use vulnerabilities in the Edit tool allow an attacker who can run code inside the sandbox to overwrite arbitrary files outside the workspace (sandbox escape). Fixed in v2.1.251, released late August 2026. The current release as of December 7, 2026 is v2.1.339, which includes all fixes. Any developer still on a version between v2.1.188 and v2.1.250 is exposed.

2. **The Claude 5.5 model family is out and materially cheaper — the agent team needs to migrate.** Claude Opus 5.5 (`claude-opus-5-5`, released September 22, 2026) delivers better capability than Opus 4.8 at $4/$20 per MTok (20% cheaper). Sonnet 5.5 (`claude-sonnet-5-5`, September 28) replaces Sonnet 4.6 at $2/$10 per MTok (33% cheaper). Haiku 5.5 (`claude-haiku-5-5`, October 7) hits $0.10/$0.50 per MTok — 90% cheaper than Haiku 4.5. Cache hit multipliers on Opus 5.5 and Sonnet 5.5 drop to 0.05× (from the standard 0.1×). The `effort` parameter replaces the deprecated `budget_tokens` / extended thinking API on all 4.7+ models. Additionally, the extended thinking API (`thinking: {type: "enabled"}` with `budget_tokens`) is deprecated on Opus/Sonnet 4.6 and **not accepted** on 5.x models — any agent config still using it will return 400 errors.

3. **Canada's Real-Time Rail (RTR) launched November 9, 2026 — Phase 2 planning horizon is now concrete.** With 8 initial participants and universal coverage targeted by Q3 2027, RTR is the prerequisite for PerFiApp's Phase 2 write-access (payment initiation) features. The architect can now plan against a real timeline rather than a projection.

---

## Recommendations Table

| Finding | Track | Helps | Verdict |
|---|---|---|---|
| **CVE-2026-88968 / CVE-2026-103435 — Edit tool TOCTOU (CVSS 8.8)** | Security | All developers | **Act — verify all devs on v2.1.251+** |
| **Claude 5.5 family (Opus/Sonnet/Haiku 5.5) — 20–90% cheaper with better capability** | Model / Cost | All agents | **Adopt — migrate agent files and CI** |
| **Canada RTR launched November 9, 2026** | Compliance | architect, spec-lead | **Act — begin Phase 2 write-access design** |
| **Fable 5 / Mythos 5 export controls lifted July 1** | Model | spec-lead, architect | **Status resolved — Fable 5 globally available; Mythos still US-limited** |
| **`effort` parameter replaces `budget_tokens` / extended thinking** | Model | implementer, all API callers | **Act — remove `budget_tokens` / `thinking: {type: "enabled"}` from all configs** |
| **MCP v1 SDK client removed in Claude Code v2.1.337** | Security / Tooling | architect, any MCP server builds | **Act — audit MCP servers for v1 SDK dependency** |
| **Claude Code v2.1.251 → v2.1.339 — multiple security fixes** | Toolchain / Security | All developers | **Adopt — stay current, v2.1.339 latest** |
| **v2.1.325 breaking: sandboxed Bash follows normal permission flow** | Toolchain | implementer (auto mode) | **Act — set `sandbox.autoAllowBashIfSandboxed: true` if needed** |
| **MCP stateless protocol (2026-07-28 spec) shipped — session removed** | Agent Tooling | architect | **Act — design any custom MCP server stateless from the start** |
| **New 1-hour prompt cache tier** | Cost | All agents | **Adopt — use 1h cache for system prompts; breakeven at 2 hits** |
| **Cache hit multiplier 0.05× on Opus/Sonnet 5.5** | Cost | All agents | **Adopt — free saving once on 5.5 family** |
| **Code execution free with web search / web fetch** | Cost | test-engineer, implementer | **Adopt — restructure tool calls to include web search** |
| **CDBA: FDX Canada + OBSI designated; Bank of Canada draft guidelines (comment deadline Dec 8)** | Compliance | architect, spec-lead | **Act — read draft guidelines now; comment deadline is today** |
| **Quebec Law 25 automated-decision notification requirement** | Compliance | architect, security-reviewer | **Act — credit/risk model outputs must trigger disclosure** |
| **New tokenizer (4.7+) produces ~30% more tokens for same text** | Cost | All agents | **Act — revalidate cost budgets and context window estimates** |
| **Spec Kit 1.0.0 (August 21, 2026)** | Toolchain | spec-lead | **Adopt — upgrade from v0.11.6; Security Review extension v2.0.0** |
| **Claude Haiku 4.5: check retirement status** | Model | researcher agent | **Act — verify if `claude-haiku-4-5-20251001` has retired** |
| **Confident Trace (OTel-first) from DeepEval creators** | Agent Quality | test-engineer | **Watch — may change DeepEval direction** |
| **MCP OAuth redirect token-leak fix (v2.1.321)** | Security | architect (MCP design) | **Adopt — already patched in current releases** |
| **KOHO banking license still pending; OSFI fast-track pilot** | Competitive | spec-lead | **Monitor — no approval yet; 12-month pilot started June 2026** |
| **Wealthsimple joins Swift, expands to small business** | Competitive | spec-lead | **Monitor — broadening moat; PerFiApp differentiation still strong** |

---

## Track 1 — Model & Capability Updates

### 1.1 RESOLVED: Claude Fable 5 / Mythos 5 export controls — Fable 5 restored globally; Mythos 5 remains US-limited

**Status changed from "suspended" (June 24 report) to "partially resolved."**

On June 30, 2026, Commerce Secretary Lutnick sent a letter to Anthropic stating a license is "no longer required" for exporting Fable 5 and Mythos 5. Anthropic restored Fable 5 to global availability on July 1, 2026 across Claude.ai, the API, and Claude Code.

Mythos 5 remains under different terms. As of the latest reporting (early July 2026), Mythos 5 is available only to a limited set of US organizations in the "Project Glasswing" program. Foreign firms — including Canadian users — remain excluded from Mythos 5. Anthropic says it continues to work toward broader access. No timeline for international access has been announced.

**Current state for PerFiApp (Canadian company):**
- `claude-fable-5-2` (the latest Fable, now the top recommended model in the 5.5 family): globally available
- `claude-mythos-5-2`: "limited availability" per official Anthropic docs — still US-restricted
- `claude-opus-5-5` and the full 5.5 family: globally available, no restrictions

**Recommendation:** Use `claude-fable-5-2` (not Mythos) if top-tier capability is needed. For most PerFiApp agent work, `claude-opus-5-5` is the right balance. Do not plan on Mythos availability.

Sources: [Al Jazeera — controls lifted](https://www.aljazeera.com/economy/2026/7/1/us-lifts-restrictions-on-powerful-ai-models-fable-mythos-anthropic-says) / [Bloomberg — foreign firms in limbo](https://news.bloomberglaw.com/tech-and-telecom-law/us-limits-on-anthropics-mythos-keep-foreign-firms-in-limbo-1) / [Anthropic official model page](https://platform.claude.com/docs/en/models/overview)

---

### 1.2 NEW: Claude 5.5 model family — the recommended team configuration changes significantly

Anthropic released three new model families between June 30 and October 7, 2026. Here is the current recommended model lineup per Anthropic's official docs, verified December 8, 2026:

**Current recommended ("latest") models:**

| Model ID | Use case | Input | Output | Cache hit | Context | Retirement |
|---|---|---|---|---|---|---|
| `claude-fable-5-2` | Demanding reasoning, long-horizon agentic work | $8/MTok | $40/MTok | $0.20 (0.025×) | 1M | Not before Nov 9, 2027 |
| `claude-opus-5-5` | Agentic coding, knowledge work | $4/MTok | $20/MTok | $0.20 (0.05×) | 1M | Not before Sep 22, 2027 |
| `claude-sonnet-5-5` | Speed + intelligence balance | $2/MTok | $10/MTok | $0.10 (0.05×) | 1M | Not before Sep 28, 2027 |
| `claude-haiku-5-5` | High-volume, latency-sensitive (up to 100K) | $0.10/MTok | $0.50/MTok | $0.01 (0.1×) | 1M | Not before Oct 7, 2027 |

**Timeline of releases since June 24:**
- `claude-sonnet-5` — June 30, 2026 — $2/$10/MTok
- `claude-opus-5` — July 24, 2026 — $5/$25/MTok
- `claude-fable-5-1`, `claude-mythos-5-1` — September 16, 2026 — $10/$50/MTok (Mythos US-restricted)
- `claude-opus-5-5` — September 22, 2026 — $4/$20/MTok
- `claude-sonnet-5-5` — September 28, 2026 — $2/$10/MTok
- `claude-haiku-5-5` — October 7, 2026 — from $0.10/$0.50/MTok
- `claude-fable-5-2` — added in Claude Code v2.1.321 (October 2026) — $8/$40/MTok

**Cost savings vs current agent config (from June 24 report):**
- `claude-opus-4-8` → `claude-opus-5-5`: $5→$4 input (20%), $25→$20 output (20%), cache hit $0.50→$0.20 (60%)
- `claude-sonnet-4-6` → `claude-sonnet-5-5`: $3→$2 input (33%), $15→$10 output (33%), cache hit $0.30→$0.10 (67%)
- `claude-haiku-4-5` → `claude-haiku-5-5` (under 100K): $1→$0.10 input (90%), $5→$0.50 output (90%)

**Recommended PerFiApp agent assignments:**

| Agent | Recommended model | Rationale |
|---|---|---|
| spec-lead | `claude-opus-5-5` | Deep reasoning for constitution/spec work; globally available |
| architect | `claude-opus-5-5` | Long-horizon planning; best non-restricted top model |
| implementer | `claude-sonnet-5-5` | Speed + capability for code; 33% cost reduction |
| test-engineer | `claude-sonnet-5-5` | Same tier; test generation benefits from reasoning |
| code-reviewer | `claude-sonnet-5-5` | Speed appropriate; reduces cost on every PR review |
| security-reviewer | `claude-opus-5-5` | High-stakes; invest in best non-restricted model |
| debugger | `claude-sonnet-5-5` | Most debugging is iterative; speed helps |
| researcher | `claude-haiku-5-5` | Classification/extraction work; 90% cost reduction |

Sources: [Anthropic models overview](https://platform.claude.com/docs/en/models/overview) / [Anthropic pricing page](https://platform.claude.com/docs/en/about-claude/pricing)

---

### 1.3 BREAKING: Extended thinking deprecated; `effort` parameter replaces `budget_tokens`

The `thinking: {type: "enabled"}` + `budget_tokens` API mode is **deprecated** on Claude Opus 4.6 and Sonnet 4.6, and **not accepted** (returns 400) on all 5.x models. The replacement is the `effort` parameter with adaptive thinking.

The `effort` parameter accepts `"low"`, `"medium"`, `"high"` and controls how much reasoning the model does adaptively. Default effort levels: Fable 5.2 and Sonnet 5.5 default to `"high"`; Opus 5.5 and Haiku 5.5 default to `"medium"`.

**For PerFiApp:** Scan all agent YAML frontmatter and any direct API wrappers for `thinking: {type: "enabled"}` or `budget_tokens`. These fields must be removed before migrating to 5.x models. Use `effort: "high"` for spec-lead and architect where deep reasoning was previously triggered via extended thinking.

Sources: [Anthropic effort docs](https://platform.claude.com/docs/en/build-with-claude/effort) / [Claude Code effort guide](https://www.claude.com/blog/claude-model-and-effort-level-in-claude-code)

---

### 1.4 ACTION NEEDED: Check `claude-haiku-4-5-20251001` retirement

The June 24 report listed retirement as "not before October 15, 2026." That date has now passed. The official model page should be checked to confirm whether this model has retired or received an extended commitment. The current `claude-haiku-5-5` replaces it at 90% lower cost with better capability. Migrate any remaining researcher-agent or high-volume classification calls immediately.

Source: [Model deprecations page](https://platform.claude.com/docs/en/about-claude/model-deprecations) — verify directly.

---

## Track 2 — AI Cost & Token Optimization

### 2.1 New 1-hour prompt cache tier — adopt for system prompts

Anthropic added a 1-hour cache write option alongside the existing 5-minute cache. Pricing: 2× base input price to write, 0.1× (or 0.05× on 5.5 models) to read. Breakeven: 2 reads for 1-hour cache vs. not caching at all. For PerFiApp's agent system prompts (which are reused across many sessions), the 1-hour cache is a straight win whenever a system prompt is accessed more than twice per hour.

**For PerFiApp:** Mark the top-level system prompt of every agent as a 1-hour cache write. The spec-lead and architect agents, which share large constitution context, benefit most.

Source: [Anthropic pricing — prompt caching](https://platform.claude.com/docs/en/about-claude/pricing#prompt-caching)

---

### 2.2 Cache hit multiplier cut to 0.05× on Opus 5.5 and Sonnet 5.5

Opus 5.5 and Sonnet 5.5 cache hits cost 0.05× base input price (vs 0.1× on all prior models). This doubles the savings from prompt caching on these two models with no additional configuration. The combined effect of migrating to Sonnet 5.5 and using the 1-hour cache is roughly an 85% reduction in cached-token costs vs Sonnet 4.6 at the standard cache rate.

---

### 2.3 Code execution is free when used with web search or web fetch

As of the current pricing page, **code execution tool calls incur zero additional charges** when `web_search_20260209` (or later) or `web_fetch_20260209` (or later) is included in the same API request. Only standard token costs apply.

**For PerFiApp's test-engineer:** Financial calculation tests that need to run code alongside web lookups (interest rate tables, exchange rates) can now include code execution at no incremental cost. Structure tool calls to include a web search/fetch alongside any code execution call.

Source: [Anthropic pricing — code execution tool](https://platform.claude.com/docs/en/about-claude/pricing#code-execution-tool)

---

### 2.4 New tokenizer in 4.7+ models — revalidate cost budgets

Claude 4.7 and later models (including all 5.x) use a newer tokenizer that produces **~30% more tokens for the same text** compared to 4.6-era models. This means:
- If you estimated costs based on 4.6 token counts, the actual costs on 5.5 models will be ~30% higher than estimated, even before the per-token price change.
- Context window capacity in words is lower: 1M tokens now fits ~555K words (vs ~750K words before).
- Use the token counting API endpoint with the target model ID to get accurate counts.

**Net effect for PerFiApp:** Even accounting for the 30% tokenizer overhead, the 5.5 family is still cheaper overall (Sonnet 5.5 at a 30% higher token count vs Sonnet 4.6: effective cost ratio is still ~91% of Sonnet 4.6 at the input tier). Rerun cost estimates using the token counting endpoint.

Source: [Anthropic models overview — tokenizer note](https://platform.claude.com/docs/en/models/overview)

---

## Track 3 — Agent Tooling

### 3.1 CONFIRMED: MCP stateless protocol spec published July 28, 2026

The MCP 2026-07-28 release candidate was published on July 28, 2026, and later sources treat it as the published spec. Key changes confirmed:

- **`Mcp-Session-Id` header removed** (SEP-2567): protocol-level sessions eliminated; any request can land on any server instance; sticky routing no longer needed
- **Initialize/initialized handshake removed** (SEP-2575): each request now carries its own protocol version and client capabilities
- **Stream resumability removed**: `Last-Event-ID` and SSE event IDs gone; a broken stream requires the client to reissue the full request under a new request ID
- **New required headers on Streamable HTTP**: `Mcp-Method` and `Mcp-Name` for load balancer routing
- **`cacheScope` and `ttlMs`** on list/resource results for structured cache hints
- **W3C Trace Context propagation** in `_meta` for distributed tracing

**For PerFiApp:** Any custom MCP server (e.g., a Flinks data adapter, an open-banking connector) must be stateless. The `cacheScope` field is a **privacy concern** for financial data: verify that balance and transaction data is scoped per-user, not shared across sessions.

Sources: [MCP blog — 2026-07-28 release candidate](https://blog.modelcontextprotocol.io/posts/2026-07-28-release-candidate/) / [WorkOS guide](https://workos.com/blog/mcp-stateless-spec-2026-07-28)

---

### 3.2 Claude Code v2.1.187 → v2.1.339 — key changes (5.5-month delta)

Claude Code shipped roughly 150 versions between June 24 and December 7, 2026 (from v2.1.187 to v2.1.339). Most actionable items for PerFiApp:

**Security-critical changes (see also Track 6):**

- **v2.1.251:** Fixed CVE-2026-88968 and CVE-2026-103435 — TOCTOU / symlink-following in Edit tool. **Any version below v2.1.251 is vulnerable.**
- **v2.1.321:** Fixed MCP OAuth redirect bug — refresh tokens and secrets were being forwarded to attacker-controlled redirect hosts.
- **v2.1.323:** Fixed Bash permission bypass via crafted environment variable prefix; fixed sandbox escape when creating a git worktree.
- **v2.1.325:** Fixed additional Bash allow-rule bypass (`cp`/`mv` into directories past deny rules). **Breaking change**: sandboxed Bash now follows the normal permission flow — previously it ran without prompting. Set `sandbox.autoAllowBashIfSandboxed: true` in `settings.json` to restore prior behavior for CI.
- **v2.1.335:** Computer use approvals now expire after 2 hours of non-use; 24-hour hard cap.
- **v2.1.339 (December 7 — latest):** Auto mode asks instead of refusing when safety check cannot run; Remote Control asks before turning on by default; edits to plugins from local marketplace folders prompt first.

**New agent capabilities:**

- **v2.1.319:** MCP task background support — long-running MCP tool calls move to the background and notify Claude when done. Directly relevant for Plaid/Flinks sync operations.
- **v2.1.319:** `permissions.denyInsteadOfPrompting` — denies a tool call that would wait for a permission prompt instead of blocking indefinitely. Useful for unattended CI runs.
- **v2.1.323:** Code Mode (experimental opt-in) — Claude writes JavaScript to call its tools. Can be disabled organization-wide.
- **v2.1.323:** `engines["claude-code"]` in `plugin.json` — plugins outside their stated version range are blocked from loading.
- **v2.1.335:** `claude mcp add --web` — adds a remote MCP server as a claude.ai connector (paid plans). `/mcp enable all` and `/mcp disable all` for bulk management.
- **v2.1.335:** New `Interrupt` hook event — fires when a turn is interrupted and reports whether a person, another session, or the system stopped it. Useful for the implementer agent's CI hooks.
- **v2.1.337:** Skills can run in the background in Desktop, cloud, and Remote Control sessions.

**Breaking changes:**

- **v2.1.323:** Assumed context window for unrecognized model IDs changed from 200K to 1M. Set `CLAUDE_CODE_DISABLE_1M_CONTEXT=1` to keep 200K behavior.
- **v2.1.337 (December 4):** MCP v1 SDK client removed. `MCP_SDK_GENERATION=v1` runs in v2 compatibility mode only.
- **v2.1.337:** `claude -p` and SDK runs now exit 1 with `is_error: true` when auto mode cannot check an action. Set `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1` to opt out.
- **v2.1.337:** Bedrock, Vertex, and Foundry upstreams now ignore `ANTHROPIC_*_BASE_URL` environment variables — set `base_url` on the upstream object in config instead.

Sources: [Claude Code official changelog](https://code.claude.com/docs/en/changelog)

---

### 3.3 Flinks: still no MCP server confirmed

The prior report's recommendation to contact Flinks about their MCP roadmap remains valid. No official Flinks MCP server was found in this scan. Flinks did ship EFT V2 with same-day settlement in July 2026, which is relevant to PerFiApp's payment initiation design for Phase 2.

---

## Track 4 — Agent Quality & Evaluation

### 4.1 DeepEval 4.3.5 (November 24, 2026) — adopt recommendation unchanged

DeepEval has continued shipping incremental updates. Version 4.3.5 is the latest confirmed release, adding the JevEval metric. The core features that drove the v4.0 "Adopt" recommendation in June (native Claude Code CLI integration, `deepeval generate`, TypeScript support, local trace viewer) are all still present and unchanged.

Source: [DeepEval changelog 2026](https://deepeval.com/changelog/changelog-2026)

---

### 4.2 WATCH: Confident Trace — OTel-first SDK from DeepEval's creators

In September 2026, Confident AI introduced **Confident Trace**, an OpenTelemetry-first tracing SDK, and published a post titled "Bye Bye DeepEval, Hello OTel." It is unclear whether this signals a future deprecation of DeepEval itself or simply an additional product.

**For PerFiApp:** Monitor Confident AI's direction. If DeepEval is being sun-setted in favor of an OTel-first approach, the test-engineer's integration should plan for an eventual migration to OTel-based agent tracing. Do not migrate yet.

Source: [Confident AI changelog — September 2026](https://www.confident-ai.com/docs/changelog/2026/9/11)

---

## Track 5 — Toolchain Releases

### 5.1 Spec Kit 1.0.0 / 1.0.1 — upgrade from v0.11.6

Spec Kit reached 1.0.0 on August 21, 2026 (its one-year anniversary). A same-day 1.0.1 patch followed.

**Key changes in 1.0.0 vs v0.11.6:**
- Security Review extension updated to **v2.0.0** — the most significant addition; aligns with updated security governance patterns
- `specify self upgrade` command — in-place upgrades without reinstalling
- PyPI package is now the official distribution method: `uv tool install specify-cli`
- Formal semantic versioning commitment begins at 1.0

**Install:** `uv tool install specify-cli` (or pin: `uv tool install specify-cli --from git+https://github.com/github/spec-kit.git@v1.0.1`)

Sources: [Spec Kit GitHub releases](https://github.com/github/spec-kit/releases) / [specify-cli PyPI](https://pypi.org/project/specify-cli/)

---

### 5.2 APM: verify current version on GitHub

The last confirmed APM release referenced in this scan was v0.39.0 in community documentation, but this could not be verified against the official GitHub releases page. The June 24 report had v0.21.0.

**Action:** Check [github.com/microsoft/apm/releases](https://github.com/microsoft/apm) directly for the current version and release notes. The `allowExecutables` gate (v0.21.0) and SBOM export from the June 24 report remain the most important security features.

---

## Track 6 — AI & Supply-Chain Security

### 6.1 CRITICAL (now patched): CVE-2026-88968 / CVE-2026-103435 — TOCTOU in Edit Tool

**CVSS 8.8 (CVE-2026-88968) — fixed in Claude Code v2.1.251.**

Two related TOCTOU (time-of-check/time-of-use) vulnerabilities in Claude Code's Edit tool, both involving symlink following:

- **CVE-2026-88968:** Claude Code validated Edit tool targets using pathname and symlink resolution at a point in time not bound to underlying directory inodes or file descriptors. An attacker who can run code inside the sandbox can overwrite arbitrary files outside the workspace. CWE-367 and CWE-59. CVSS 8.8. Exploitation requires cloning a malicious repository and running Claude Code against it.

- **CVE-2026-103435:** A related parent-directory TOCTOU race involving symlink following between a permission check and a write.

**Affected versions:** All Claude Code below v2.1.251. **Fixed:** v2.1.251.
**Current latest:** v2.1.339 (December 7, 2026) — safe.

**For PerFiApp:** A financial app repository is a natural target for supply-chain attacks. Verify every developer is on v2.1.251 or later. The `code-reviewer` agent's PR checklist should flag any `.claude/settings.json` or hook files introduced in PRs.

Sources: [GitLab advisory — CVE-2026-88968](https://advisories.gitlab.com/npm/@anthropic-ai/claude-code/CVE-2026-88968/) / [CVE-2026-103435](https://stack.watch/vuln/CVE-2026-103435/)

---

### 6.2 MCP OAuth redirect token leak — fixed in v2.1.321

Before v2.1.321, Claude Code's MCP OAuth implementation forwarded secrets including refresh tokens to any host that an MCP server redirected to. An attacker controlling a malicious MCP server could redirect OAuth flows to their own endpoint and collect credentials.

**Fixed:** v2.1.321. **For PerFiApp:** If any agent uses OAuth-secured MCP servers (Plaid, GitHub MCP, or any future Flinks connector), confirm all developers are past v2.1.321.

---

### 6.3 BREAKING security: MCP v1 SDK client removed (v2.1.337)

The MCP v1 client is fully removed in Claude Code v2.1.337 (December 4, 2026). Setting `MCP_SDK_GENERATION=v1` now runs the v2 client in a compatibility mode — but v1-only behaviors are no longer available.

**For PerFiApp:** Audit all MCP server configurations for `MCP_SDK_GENERATION=v1`. Any MCP server built against the v1 SDK should be tested under v2 compatibility mode and migrated to full v2. This is especially relevant if any third-party MCP servers (Plaid, GitHub) are pinned to old SDK versions.

---

### 6.4 New items to add to MCP vetting checklist

Building on the prior report's checklist, add two items from issues found in this scan:

- **OAuth redirect validation:** Does this MCP server validate redirect URIs before forwarding secrets? (MCP OAuth redirect bug root cause.)
- **MCP SDK version:** Is this server built on MCP SDK v1? If so, test under v2 compatibility mode before adopting.

The existing checklist items (authentication, unsanitized `exec()`, public IP accessibility) remain valid.

---

## Track 7 — Fintech Domain & Canadian Compliance

### 7.1 MAJOR STATUS CHANGE: Canada RTR launched November 9, 2026

**Status changed from "Q4 2026 phased launch expected" to "LIVE."**

Payments Canada launched the Real-Time Rail on **November 9, 2026**, with 8 initial participants. Canada is the first G7 country to launch a real-time payment system with **mandatory centralized fraud services** active at launch.

Key facts:
- 24/7 instant settlement, available from day 1
- 8 participants at launch
- Universal participation targeted: **Q3 2027** (over 90% of Canadian bank accounts)
- RTR By-law was in force as of August 24, 2026
- Payments Canada's Q3 2026 update described it as in "industry assurance phase"

**For PerFiApp architect and spec-lead:** RTR is the prerequisite for Phase 2 write-access (payment initiation). The timeline is now concrete:
- **Now:** RTR is live with early participants. No universal access yet.
- **Q3 2027:** Near-universal RTR coverage. This is the realistic earliest target for PerFiApp Phase 2 payment initiation to reach most Canadian users.
- **Phase 2 architecture decision:** Plan for RTR-based payment initiation in 2027. Begin the payment initiation module design now, targeting RTR as the primary rail.

Sources: [Payments Canada RTR launch](https://thepaypers.com/payments/news/payments-canada-launches-real-time-rail-for-247-instant-payments) / [FintechFutures](https://www.fintechfutures.com/instant-real-time-payments/canadas-real-time-rail-national-payment-system-goes-live)

---

### 7.2 CDBA Phase 1: Framework advancing but not yet live; comment deadline TODAY

**Status: more concrete than June but Phase 1 go-live date still unconfirmed.**

Since the June 24 report, the following milestones were reached:

- **June 27, 2026:** Draft Consumer-Driven Banking Regulations pre-published in Canada Gazette, Part I; 60-day comment period (closed August 26)
- **November 2, 2026:** Bank of Canada released draft supervision guidelines for CDBA framework. Comment deadline: **December 8, 2026 — today.**
- **November 13, 2026:** Finance Minister designated two key organizations:
  - **Financial Data Exchange (FDX) Canada Council** — technical standards body (API specifications)
  - **Ombudsman for Banking Services and Investments (OBSI)** — external complaints body
- Published in Canada Gazette, Part I, November 21, 2026.

**What is not yet done:** Most of the Consumer-Driven Banking Act is not yet in force. Remaining steps before Phase 1 go-live include: final regulations (from June 27 draft), accreditation criteria finalization, and participant onboarding. No confirmed go-live date exists.

**FDX significance:** FDX already publishes the most widely implemented open finance API standard in North America. Its designation as Canada's technical standards body means PerFiApp should track the FDX Financial Data Exchange API specification as the likely standard for Canadian open banking data access.

**For PerFiApp:** Read the Bank of Canada's draft supervision guidelines today (comment deadline is today). The architect should track FDX API specs as the likely technical standard for Flinks and other aggregator integrations once CDBA Phase 1 is live.

Sources: [McCarthy Tétrault — CDBA advances](https://www.mccarthy.ca/en/insights/blogs/techlex/canada-s-consumer-driven-banking-framework-advances-draft-accreditation-guidelines-and-fdx-obsi-designations) / [Blakes — designations](https://www.blakes.com/insights/consumer-driven-banking-canada-designates-technical-standards-and-external-complaints-bodies/) / [Canada Gazette regulations](https://gazette.gc.ca/rp-pr/p1/2026/2026-06-27/html/reg3-eng.html)

---

### 7.3 Quebec Law 25: Fully in force — automated-decision requirement active

Quebec's Law 25 has been fully in force since September 2024. This scan confirms the full scope is active and directly relevant to PerFiApp.

**Key requirement for PerFiApp's AI credit/risk models:** Under Law 25, any organization that makes a decision **based exclusively on automated processing** must inform the individual and give them the opportunity to have the decision reviewed by a human. This applies to any module that uses AI to automatically generate credit recommendations, risk scores, or financial eligibility decisions for Quebec residents.

**Penalties:** Up to $25M CAD or 4% of worldwide turnover — higher enforcement than PIPEDA.

**OPC AI signal (May 6, 2026):** The Office of the Privacy Commissioner published findings from a joint investigation into ChatGPT, citing over-collection and invalid consent in AI training data. This signals increasing regulator attention on AI-driven data collection. PerFiApp should ensure its data use agreements are specific about what financial data is used to train or improve AI models.

Sources: [BLG — Quebec Law 25 compliance guide](https://www.blg.com/en/insights/2026/02/quebecs-private-sector-act-compliance-guide-for-organizations) / [IAPP — 2026 federal privacy reform](https://iapp.org/news/a/what-2026-may-bring-for-canadas-privacy-reform-efforts)

---

### 7.4 Federal PIPEDA reform: Bill C-27 dead; Bill C-36 may be tabled in 2027

Bill C-27 (Consumer Privacy Protection Act) died on the order paper. Legal commentary anticipates new privacy reform legislation — possibly Bill C-36 or equivalent — in Parliament's 2027 session. If passed, it would bring a new privacy regulator with significantly stronger enforcement powers than the current OPC.

**For PerFiApp architect:** Design the data consent and deletion flows to be extensible. Quebec Law 25 is the most stringent current requirement; a future federal CPPA-equivalent would add consent portability and AI transparency rules at the federal level. The compliance architecture should be modular to absorb this.

---

## Track 8 — Competitive & Product Intel

### 8.1 KOHO banking license: still pending; OSFI fast-track pilot is the new context

KOHO's banking license application remains pending as of November 2026. No approval has been confirmed. The key new development:

**OSFI launched a 12-month fast-track banking license pilot in June 2026** — a new, more risk-based pathway to Schedule 1 bank status. KOHO is widely regarded as the primary candidate. The pilot's outcome, expected by approximately June 2027, will determine KOHO's timeline.

**For PerFiApp:** A KOHO Schedule 1 bank license would make it a full-stack competitor — deposits, credit, and investment. PerFiApp's differentiation strategy should assume KOHO gains a license within 12–18 months. The spec-lead should factor this into the product roadmap narrative.

Sources: [The Logic — OSFI fast-track](https://thelogic.co/news/osfi-fast-track-bank-licences/) / [Globe and Mail — KOHO next stage](https://arc-dev.theglobeandmail.com/business/article-online-bank-koho-financial-moves-to-next-stage-of-approval-toward)

---

### 8.2 Wealthsimple: joined Swift, moving into small business

Wealthsimple joined the Swift interbank messaging network in March 2026 — the first Canadian fintech to do so — and is expanding into small-business banking (checking accounts, lines of credit). Over 3 million clients.

**For PerFiApp:** Wealthsimple's move into small-business banking is a signal about where full-service fintech is headed in Canada. PerFiApp's current scope (personal finance for individuals) is not directly in Wealthsimple's small-business path, but their consumer product depth (investing + banking + tax) is a benchmark for the comprehensiveness required to retain users.

Sources: [eMarketer — Wealthsimple small business](https://www.emarketer.com/content/wealthsimple-canadian-small-business-banking-lending) / [Advisor.ca — Swift](https://advisor.ca/industry-news/industry/as-wealthsimple-joins-swift-other-fintechs-unlikely-to-follow/)

---

## Recommended Next Steps

### Immediate (this week — by December 15)

1. **Verify every developer is on Claude Code v2.1.251 or later** (CVE-2026-88968 / CVE-2026-103435). The current release is v2.1.339. Run `claude --version` on each developer machine and in CI. This is a CVSS 8.8 sandbox escape — do not defer.

2. **Remove `thinking: {type: "enabled"}` and `budget_tokens` from all agent configs.** These return 400 on 5.x models and are deprecated on 4.6+ models. Replace with `effort: "high"` where deep reasoning was previously triggered. Search all `.claude/agents/*.md` frontmatter and any direct API wrappers.

3. **Audit MCP server configurations for `MCP_SDK_GENERATION=v1`.** The v1 client is removed in Claude Code v2.1.337. Test any flagged server under v2 compatibility mode.

4. **Read the Bank of Canada's draft CDBA supervision guidelines — comment deadline is today (December 8).** Even if PerFiApp does not submit a formal comment, the architect and spec-lead should read the guidelines to understand what accreditation and compliance the Bank will require from fintechs accessing consumer banking data.

5. **Check `claude-haiku-4-5-20251001` retirement status.** The committed retirement date was "not before October 15, 2026" — that date has passed. Verify on the model deprecations page; if retired, any remaining researcher or high-volume calls must move to `claude-haiku-5-5`.

### Short-term (this sprint — by December 31)

6. **Migrate agent team to Claude 5.5 models.** Priority order: (a) implementer and test-engineer to `claude-sonnet-5-5` (immediate cost and capability win); (b) spec-lead and architect to `claude-opus-5-5`; (c) researcher to `claude-haiku-5-5`. Update `.claude/agents/*.md` model fields. Remove any `temperature`, `top_p`, `top_k` fields from Opus-tier configurations.

7. **Enable 1-hour prompt cache on all agent system prompts.** Add `cache_control: {type: "ephemeral_1h"}` to system prompt blocks. For the spec-lead and architect with large constitution context, this will produce immediate savings.

8. **Fix any CI using `ANTHROPIC_*_BASE_URL` for gateway routing.** Claude Code v2.1.337 ignores these variables for Bedrock/Vertex/Foundry; set `base_url` on the upstream object instead.

9. **Update `sandbox.autoAllowBashIfSandboxed`** in CI settings.json if the implementer agent uses sandboxed bash extensively. The v2.1.325 breaking change means sandboxed commands now prompt by default; CI will hang without this setting.

10. **Upgrade Spec Kit to v1.0.1** (from v0.11.6). `uv tool install specify-cli`. The Security Review extension v2.0.0 is the highest-value addition for PerFiApp's security-governance preset.

### Medium-term (Q1 2027)

11. **Begin RTR-based payment initiation architecture design.** RTR is live (November 9, 2026) with 8 participants and targeting universal coverage Q3 2027. The architect should start the Phase 2 payment initiation spec now, targeting a mid-2027 implementation aligned with RTR universality. Design for Interac's RTR integration first.

12. **Re-evaluate Claude Fable 5.2 for spec-lead and architect.** `claude-fable-5-2` is globally available, costs $8/$40/MTok, and is positioned by Anthropic as the best model for "demanding reasoning and long-horizon agentic work." For spec-lead running deep constitution analysis or architect generating complex technical designs, run a cost-benefit eval: compare output quality on 5–10 real tasks against the 2× cost premium over Opus 5.5.

13. **Design Quebec Law 25 automated-decision disclosure flow.** For any PerFiApp module that generates AI-driven credit recommendations, risk scores, or eligibility decisions for users (including Quebec residents): implement a disclosure that the decision was made by automated means and provide a human review path. This is a legal requirement, not optional.

14. **Monitor Confident Trace / DeepEval direction.** Check Confident AI's blog and DeepEval changelog by end of Q1 2027. If DeepEval is moving toward deprecation in favor of OTel-first tracing, plan a migration path for the test-engineer's CI pipeline.

15. **Track FDX API specification for Canadian open banking.** With FDX Canada Council designated as the technical standards body, the FDX Financial Data Exchange API spec is likely to become the CDBA-mandated standard. The architect should evaluate FDX v7.0 (current as of December 2026) for alignment with PerFiApp's planned aggregation layer.

---

*Report generated 2026-12-08. All findings verified against primary sources where available. Delta report vs 2026-06-24 — prior findings not repeated unless status changed.*
