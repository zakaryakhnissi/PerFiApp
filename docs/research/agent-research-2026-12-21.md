# PerFiApp Agent Research — 2026-12-21

**Third run. Delta report vs 2026-06-24.** Prior findings not repeated unless status has changed. This run resolves all four open items from June (Fable 5, Opus 4.1, MCP RC, RTR) and covers six months of new developments across all eight tracks. Rotation emphasis: model updates (inc. brand-new 5.6 family released today), Canadian open banking, Claude Code changelog v2.1.187→v2.1.353, MCP security post-RC, and toolchain upgrades.

---

## Executive Summary

Three findings demand immediate attention:

1. **Claude Opus 5.6 and Sonnet 5.6 released today (December 21, 2026).** The entire PerFiApp agent roster is still on 4.x and 5.5 models. Opus 5.6 leads Artificial Analysis's Intelligence Index v5.1 at 65 points; Sonnet 5.6 jumped from 52 to 59. Same pricing as 5.5 predecessors. Critical caveat: **thinking is now always on and cannot be disabled** — requests that set it to off return an error. This affects any agent YAML that suppresses thinking for cost control. The models also have new safeguard redirects on cybersecurity/cryptanalysis/biology/LLM-pretraining topics. Evaluate for all agents this week before the 5.5 family is eventually deprecated.

2. **`claude-opus-4-5-20251101` retiring January 22, 2027 — 32 days away.** Deprecated November 23, 2026. Recommended replacement is `claude-opus-5-6` or `claude-opus-5-5`. Scan all agent files and CI scripts. Use Claude Console Usage Export to verify no live traffic is hitting this model ID. This is the only Claude 4.x model in the deprecated/retiring state right now.

3. **Both official MCP SDKs had high-severity OAuth credential-hijacking vulnerabilities (September–October 2026).** CVE-2026-104850 (TypeScript SDK, CVSS 7.5) and a parallel Python SDK flaw (GHSA-6qxp-vccf-f47h / CVE-2026-115563, CVSS 7.5) allow a malicious MCP server to redirect OAuth client credentials to an attacker-controlled authorization server. Fixed in `@modelcontextprotocol/sdk 1.31.0` / Python `mcp 1.30.0+2.2.0`. Upgrading alone may not be sufficient for some configurations — check the official advisories.

---

## Recommendations Table

| Finding | Track | Helps | Verdict |
|---|---|---|---|
| **Claude Opus 5.6 + Sonnet 5.6 released TODAY** | Model | spec-lead, architect, all agents | **Act — evaluate upgrade this week; note thinking-always-on** |
| **claude-opus-4-5 retiring Jan 22, 2027 (32 days)** | Model | Any agent referencing this ID | **Act — audit and migrate before Jan 22** |
| **MCP OAuth SDK CVEs (TypeScript + Python, CVSS 7.5)** | Security | architect, any MCP server design | **Act — verify SDK versions before any MCP server work** |
| **API version 2026-10-21 — sampling params removed permanently** | Model / cost | All API wrappers, any CI using new SDK versions | **Act — confirm no sampling params in any call path** |
| **RESOLVED: Fable 5 / Mythos 5 export control lifted** | Model | spec-lead, architect | **RESOLVED — Fable 5.2 fully active; Mythos 5 US-only** |
| **RESOLVED: claude-opus-4-1-20250805 retired Aug 5** | Model | All agents | **RESOLVED — confirm no live traffic** |
| **RESOLVED: MCP stateless RC finalized July 28, 2026** | Toolchain | architect | **RESOLVED — stateless design required for new MCP servers** |
| **RESOLVED: Canada RTR launched November 9, 2026** | Compliance | architect, spec-lead | **RESOLVED — Phase 2 payment initiation planning can begin** |
| **Bank of Canada selects FAPI 2.0 for CDBA (Dec 11, 2026)** | Compliance | architect | **Act — open banking OAuth integration should target FAPI 2.0** |
| **Claude Duet proactive background agent (Oct 2026)** | Toolchain | All developers | **Watch — background token usage counts against plan limits** |
| **MCP Skills from servers now GA in Claude Code (v2.1.353)** | Toolchain | All agents | **Adopt — slash-menu skills expand agent capability** |
| **Claude Code v2.1.353 (Dec 18): per-parameter MCP tool rules** | Security | architect, code-reviewer | **Adopt — fine-grained permission rules for financial MCP tools** |
| **DeepEval v4.3.6 — AgentLoopDetection + ToolPermission metrics** | Quality | test-engineer | **Adopt — deterministic loop and tool policy checks for agents** |
| **DeepEval v4.2.0 breaking change: score direction flipped** | Quality | test-engineer | **Act — review all DeepEval metric thresholds before v4.2 upgrade** |
| **Spec Kit v1.5.1 (from v0.11.6) — 1.0 major milestone** | Toolchain | spec-lead | **Adopt — upgrade from v0.11.6; major version means stable API** |
| **APM v0.42.0 (from v0.21.0)** | Toolchain | All developers | **Adopt — 21 versions of fixes; verify *.context.md deprecation** |
| **APM v0.40.3 — *.context.md / *.memory.md DEPRECATED** | Toolchain | All developers | **Act — verify and migrate context files before v0.41.0** |
| **MCP 2026-07-28 finalized: GET stream, SSE resumability removed** | Toolchain | architect | **Act — Roots/Sampling/Logging deprecated (12-month clock)** |
| **Quebec Law 25 s.12.1 — automated decision disclosure** | Compliance | spec-lead, architect | **Act — PerFiApp's AI credit/spending recommendations need disclosure flow** |
| **CDBA Phase 1 — still no final regulations; FAPI 2.0 chosen** | Compliance | architect | **Monitor — final rules 2027 earliest; design to FAPI 2.0 now** |
| **RTR launched with 8 participants; big banks in 2027** | Compliance | architect | **Act — Phase 2 architecture timeline confirmed; plan for 2027 RTR** |
| **KOHO banking license still pending; not yet OSFI-approved** | Competitive | spec-lead | **Monitor — no confirmed approval found through Dec 2026** |

---

## Track 1 — Model & Capability Updates

### 1.1 NEW: Claude Opus 5.6 and Sonnet 5.6 — released today, December 21, 2026

**Released today.** Anthropic announced both models on its news page, and they are live on Claude Platform, AWS Bedrock, Google Cloud, and Microsoft Foundry.

**Capabilities:**
- **Opus 5.6:** Substantial improvement over Opus 5.5 in coding, vision, spatial awareness, front-end web work, dense chart and document reading, and 3D/image generation through code. Leads Artificial Analysis Intelligence Index v5.1 at 65 points (up from Opus 5.5's prior position).
- **Sonnet 5.6:** "Greatly improved intelligence" over Sonnet 5.5; Artificial Analysis index score rose from 52 to 59. New default model for the Free tier. "More dependable on high-volume work."

**Pricing (unchanged from 5.5):**
- Opus 5.6: $4 / $20 per million input/output tokens on Claude Platform
- Sonnet 5.6: $2 / $10 per million input/output tokens
- Opus 5.6 Fast Mode: $8 / $40 (up to 2.5x speed; available on Google Cloud, coming soon to Claude Platform)

**Model IDs:** `claude-opus-5-6`, `claude-sonnet-5-6`
**Retirement floor:** Not sooner than December 21, 2027.

**Critical change — thinking is always on and cannot be disabled:**
Both 5.6 models use preserved thinking. Requests that attempt to disable thinking return an error. This is a **breaking change for any agent YAML or API wrapper that sets `thinking: false`** or passes `budget_tokens: 0`. All thinking tokens count at standard token pricing.

**Safeguard redirects (not a deprecation, but operationally relevant):**
Requests on cybersecurity, biology, cryptanalysis, and LLM pretraining topics may be routed to an earlier model or declined. For PerFiApp specifically: the security-reviewer agent should be tested on common security prompts to verify responses are not unexpectedly redirected. Cryptographic operation questions in financial security contexts could trigger this.

**For PerFiApp's agent team:**
- **spec-lead and architect**: Evaluate upgrade from `claude-opus-4-8` to `claude-opus-5-6`. Thinking-always-on will increase per-session cost but reduces need to explicitly request reasoning steps.
- **implementer and code-reviewer**: Consider `claude-sonnet-5-6` — same price as current `claude-sonnet-4-6` with substantially higher capability.
- **test-engineer**: `claude-haiku-5-5` remains the right choice for high-volume testing. The 5.6 pair has no Haiku equivalent yet.
- **researcher (this agent)**: Upgrade to `claude-sonnet-5-6`; the 4.6 version is active until February 17, 2027, but 5.6 offers meaningfully better intelligence at the same price.

Sources: [Anthropic announcement](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) / [MacRumors coverage](https://www.macrumors.com/2026/12/21/anthropic-claude-opus-5-6/) / [The Decoder](https://the-decoder.com/anthropic-launches-claude-opus-5-6-and-sonnet-5-6-with-improved-computer-use-and-spatial-reasoning/) / [AWS announcement](https://aws.amazon.com/blogs/machine-learning/introducing-claude-opus-5-6-and-claude-sonnet-5-6-on-aws/)

---

### 1.2 Earlier 2026 — Claude 5.5 family (Sep–Oct 2026)

The 5.5 family shipped between the June and December reports. Active and not yet deprecated.

| Model ID | Released | Retirement floor | Notes |
|---|---|---|---|
| `claude-opus-5-5` | Sep 22, 2026 | Sep 22, 2027 | 40% lower cost vs Opus 5; 1M token context |
| `claude-sonnet-5-5` | Sep 28, 2026 | Sep 28, 2027 | Ties Opus 5.5 on many benchmarks at half the price |
| `claude-haiku-5-5` | Oct 7, 2026 | Oct 7, 2027 | Fastest small model; ideal for subagents and test-engineer |

All 5.5 models: 1M-token context window, support text, images, PDFs. Pricing: Opus 5.5 = $4/$20, Sonnet 5.5 = $2/$10, Haiku 5.5 not confirmed from primary source.

For PerFiApp: `claude-haiku-5-5` is the recommended workhorse for the test-engineer agent and high-volume code-reviewer passes. `claude-sonnet-5-5` is the transition step if any agent cannot yet support the 5.6 thinking-always-on requirement.

Sources: [Anthropic Opus 5.5](https://www.anthropic.com/claude-opus-5-5) / [Anthropic Haiku 5.5](https://www.anthropic.com/claude-haiku-5-5) / [DeepLearning.ai batch](https://www.deeplearning.ai/the-batch/claude-fills-out-its-model-family)

---

### 1.3 Earlier 2026 — Fable 5.1 and Fable 5.2 (Sep and Nov 2026)

Fable 5.1 released ~September 2026. Fable 5.2 released November 9, 2026. Both active (retirement floor: Sep 1, 2027 and Nov 9, 2027 respectively). Mythos 5.2 also released November 9, 2026 — but Mythos remains US-only access per post-restoration controls.

For PerFiApp: Fable 5.2 is now the top-of-class model for agents that need maximum capability on complex tasks (architecture decisions, constitution analysis). However, the new Opus 5.6 launched today now leads Fable 5.2 on the Artificial Analysis index. Recommend evaluating both for spec-lead before committing.

Sources: [Claude model deprecations — primary source](https://platform.claude.com/docs/en/about-claude/model-deprecations)

---

### 1.4 RESOLVED: Claude Fable 5 export control lifted — July 1, 2026

**STATUS: RESOLVED.**

Access to `claude-fable-5` was restored globally on July 1, 2026 — 19 days after the June 12 suspension. The US Department of Commerce lifted the export controls around June 30, and Anthropic redeployed on July 1 across Claude Platform, Claude.ai, Claude Code, and cloud integrations. Claude Mythos 5 was not fully restored: access remains limited to a set of approved US organizations as of the restoration date.

**Post-restoration subscription changes:** Fable 5 became a standard feature of Pro/Max/Ultra plans on July 20. The fallback chain from the June report is no longer needed for Fable 5 specifically.

Sources: [9to5Mac restoration coverage](https://9to5mac.com/2026/07/01/claude-fable-5-cleared-to-return-as-us-lifts-anthropics-export-control-restriction/) / [BrewedOps timeline](https://brewedops.com/blog/claude-fable-5-redeployed) / [Go-To Agency summary](https://go-to-agency.com/en/blog/anthropic-redeploys-fable-5-after-suspension)

---

### 1.5 RESOLVED: claude-opus-4-1-20250805 retired August 5, 2026

**STATUS: RESOLVED.** Confirmed retired per Anthropic's deprecations page. Requests return 404. If any agent or CI script still references this model ID, it is currently broken.

Source: [Model deprecations — primary source](https://platform.claude.com/docs/en/about-claude/model-deprecations)

---

### 1.6 URGENT: claude-opus-4-5-20251101 retiring January 22, 2027

Deprecated November 23, 2026. **Retirement: January 22, 2027 — 32 days from this report.**

Recommended replacement: `claude-opus-5-6` (preferred) or `claude-opus-5-5` (if data retention requirements preclude 5.6). The ID `claude-opus-4-5` (without date suffix) is included in this retirement.

For PerFiApp: Run the Claude Console Usage Export now to verify no live traffic hits `claude-opus-4-5` or `claude-opus-4-5-20251101`. Even if no agent YAML explicitly references this ID, an older API wrapper or hardcoded fallback could be sending traffic here.

Source: [Model deprecations — primary source](https://platform.claude.com/docs/en/about-claude/model-deprecations)

---

### 1.7 RETIRED: claude-sonnet-4-5-20250929 — retired November 30, 2026

Also retired since the June report. The ID `claude-sonnet-4-5` (without date) is included. Requests return 404. Verify not referenced anywhere.

Source: [Model deprecations — primary source](https://platform.claude.com/docs/en/about-claude/model-deprecations)

---

### 1.8 New Anthropic API version 2026-10-21 — sampling parameters permanently removed

**Status change:** This formalizes the June report's finding that `temperature`, `top_p`, `top_k` cause 400 errors on Opus 4.7+ into a permanent, API-version-level removal.

October 21, 2026: Anthropic released API version `2026-10-21`, the first new API version since `2023-06-01`. The new version rejects `temperature`, `top_p`, or `top_k` **even when set to their default values**, on both the Messages API and Message Batch API.

**Breaking behavior with new SDK defaults:** Python SDK 2.0.0 and TypeScript SDK 1.0.0 (released alongside the new API version) **send `anthropic-version: 2026-10-21` by default**. Any code that upgraded to these SDK majors without reviewing sampling parameter usage will now hit 400 errors — even on requests that were previously passing with Opus 4.6 or earlier models.

For PerFiApp: Scan all API wrappers and agent YAML frontmatter for `temperature`, `top_p`, or `top_k`. If using the new Python 2.0.0 or TypeScript 1.0.0 SDK, these fields must be absent (not just set to default values). This applies to all models, not just Opus.

Sources: [Codersera migration guide](https://codersera.com/blog/anthropic-api-2026-10-21-sdk-migration-guide-2026/) / [AlphaSignal coverage](https://alphasignal.ai/news/anthropic-rewrites-claude-api-after-3-years-removing-temperature-controls) / [Official versioning docs](https://platform.claude.com/docs/en/api/versioning)

---

### 1.9 Updated model status table (December 21, 2026)

Sourced directly from [platform.claude.com/docs/en/about-claude/model-deprecations](https://platform.claude.com/docs/en/about-claude/model-deprecations).

| Model ID | Status | Retirement floor / date |
|---|---|---|
| `claude-opus-5-6` | Active | Not before Dec 21, 2027 |
| `claude-opus-5-5` | Active | Not before Sep 22, 2027 |
| `claude-opus-5` | Active | Not before Jul 24, 2027 |
| `claude-fable-5-2` | Active | Not before Nov 9, 2027 |
| `claude-fable-5-1` | Active | Not before Sep 1, 2027 |
| `claude-fable-5` | Active | Not before Jun 9, 2027 |
| `claude-mythos-5-2` | Active (US-only) | Not before Nov 9, 2027 |
| `claude-opus-4-8` | Active | Not before May 28, 2027 |
| `claude-opus-4-7` | Active | Not before Apr 16, 2027 |
| `claude-opus-4-6` | Active | Not before Feb 5, 2027 |
| **`claude-opus-4-5-20251101`** | **Deprecated** | **January 22, 2027** |
| `claude-opus-4-1-20250805` | Retired | August 5, 2026 |
| `claude-sonnet-5-6` | Active | Not before Dec 21, 2027 |
| `claude-sonnet-5-5` | Active | Not before Sep 28, 2027 |
| `claude-sonnet-5` | Active | Not before Jun 30, 2027 |
| `claude-sonnet-4-6` | Active | Not before Feb 17, 2027 |
| `claude-sonnet-4-5-20250929` | Retired | November 30, 2026 |
| `claude-haiku-5-5` | Active | Not before Oct 7, 2027 |
| `claude-haiku-4-5-20251001` | Active | Not before Oct 15, 2026 (floor, no scheduled date) |
| `claude-mythos-preview` | Deprecated | To be announced |

---

## Track 2 — AI Cost & Token Optimization

### 2.1 Thinking-always-on on 5.6 models — cost planning required

As noted in Track 1, Opus 5.6 and Sonnet 5.6 have thinking always on and it cannot be disabled. For PerFiApp's agent team this means:

- Agents doing short, transactional tasks (code-reviewer checking a 20-line diff) will now pay thinking-token overhead that was previously optional.
- Multi-step implementer sessions (which previously benefited from cached thinking blocks across tool calls) will continue to benefit — the extended thinking cache behavior from the June report's section 2.2 is unchanged.
- Mitigation: use `claude-haiku-5-5` for high-volume low-complexity tasks (test runner loops, format checkers, translation review) rather than Sonnet 5.6 or Opus 5.6.
- **Opus 5.6 Fast Mode** at $8/$40 delivers up to 2.5x speed at 2x cost — relevant for the architect agent when time-to-plan matters more than token cost.

Recommendation: profile the researcher and code-reviewer agents on 5.6 before committing, specifically measuring thinking-token overhead versus the value gained.

---

### 2.2 OpenTelemetry cost tracking now available in Claude Code (v2.1.349)

Claude Code v2.1.349 added per-request `cost_usd` events on `api_request` spans, plus `canonical_model` and per-request context-window data. This is now the proper way to track token consumption per agent in preparation for the eventual Agent SDK billing split (still deferred from the June report's section 2.1 — no update on when this will be rescheduled).

For PerFiApp: wire OpenTelemetry cost events into a dashboard now. The June report's recommendation to begin tracking Agent SDK token consumption is no longer aspirational — the data is available. This will also be needed to validate the cost/capability trade-off when upgrading agents from 4.x to 5.6.

Source: [Claude Code changelog](https://code.claude.com/docs/en/changelog) (v2.1.345–v2.1.353 entries)

---

### 2.3 Claude Duet background token consumption

Claude Duet (launched October 2026 — see Track 3) runs background tasks against Pro/Max plan usage limits. For developers using Pro/Max subscriptions to run PerFiApp's CI research runs (via `CLAUDE_CODE_OAUTH_TOKEN`), Duet background activity on that same account will consume quota. If Duet is used by the account holder running CI, monitor for unexpected quota consumption that displaces the weekly research run.

Sources: [BetaNews Duet coverage](https://betanews.com/article/proactive-ai-agent-claude-duet/) / [9to5Google waitlist piece](https://9to5google.com/2026/10/21/claude-duet-anthropic-ai-agent-waitlist/)

---

## Track 3 — Agent Tooling (MCP Servers & Claude Code Features)

### 3.1 RESOLVED: MCP stateless protocol 2026-07-28 finalized as scheduled

**STATUS: RESOLVED.** The MCP 2026-07-28 specification was finalized on schedule. All key changes confirmed:

- **`Mcp-Session-Id` header removed** (SEP-2567). Protocol-level sessions gone. Servers on this revision should ignore incoming session IDs from older clients and must not create or echo session IDs.
- **Initialize/initialized handshake removed** (SEP-2575). Replaced with per-request `_meta` fields — no session setup step.
- **GET stream endpoint removed.** SSE resumability removed.
- **New required headers on Streamable HTTP:** `Mcp-Method` and `Mcp-Name` for load balancer routing.
- **Deprecation clock started (12-month):** Roots, Sampling, and Logging are deprecated. Removal expected July 2027.
- `ttlMs` and `cacheScope` on list/resource read results (caching hints).

**For PerFiApp:** Any custom MCP server planned (e.g., Flinks adapter) must be designed stateless from the start. This is no longer a future concern — it is the current specification. The `cacheScope` field remains a privacy risk: verify that account balance or transaction data is not configured with a cross-user cache scope.

Sources: [MCP blog 2026-07-28 RC post](https://blog.modelcontextprotocol.io/posts/2026-07-28-release-candidate/) / [Digital Applied migration guide](https://www.digitalapplied.com/blog/mcp-2026-07-28-spec-stateless-migration-guide) / [SkyCloak stateless summary](https://skycloak.io/blog/stateless-mcp-2026-07-28-spec/)

---

### 3.2 MCP Skills from servers — now in beta (Claude Code v2.1.347–2.1.353)

Since the June report, a major new MCP capability shipped:

- **v2.1.332:** MCP Skills entered beta in Claude Code. MCP servers can now ship a `SKILL.md` file alongside tools; each skill's instructions load only when invoked.
- **v2.1.347:** MCP Tasks (long-running tool calls) added.
- **v2.1.353 (Dec 18):** Per one changelog aggregator, Skills from MCP servers are described as GA; per the official Claude.ai changelog (Nov 24), MCP Skills are still labeled Beta. The discrepancy likely reflects GA on claude.ai / Claude Code but continued beta status for Enterprise (HIPAA/ZDR orgs excluded).

Skills appear in the slash menu as `server:skill` (e.g., `/plaid:analyze-transactions`). **This is directly relevant to PerFiApp:** a Flinks or Plaid MCP server that ships skills for common financial analysis tasks (spending breakdown, cash flow projection) would allow any agent to invoke those procedures without redundant prompt engineering.

Also note: Tools marked `_meta.ui.visibility: ["app"]` in v2.1.353 are hidden from the model (app-only). This is a security mechanism relevant to PerFiApp: administrative MCP tools (e.g., API key rotation, webhook management) can be hidden from the model while remaining accessible to the app layer.

**For PerFiApp:** When evaluating Plaid or Flinks MCP servers, check whether they ship skills. A skills-capable MCP server provides more value than a tools-only one for agentic financial workflows.

Sources: [Claude.ai changelog — MCP skills beta](https://claude.com/changelog/mcp-servers-now-deliver-skills) / [VentureBeat coverage](https://venturebeat.com/technology/mcp-servers-can-now-deliver-ai-agent-skills-changing-what-companies-approve-when-they-connect-one) / [Claude Code changelog](https://code.claude.com/docs/en/changelog)

---

### 3.3 Claude Code v2.1.187 to v2.1.353 — key changes for PerFiApp

The changelog now spans approximately 166 versions since the June report. The most actionable changes:

**Security and sandboxing:**
- **v2.1.352 (Dec 17):** Per-parameter MCP tool permission rules. Example: `mcp__github__create_pull_request(repo:acme*)` matches specific parameter values. For a financial app, this enables rules like `mcp__plaid__get-transactions(account_id:sandbox*)` to block non-sandbox account access in development.
- **v2.1.347 (Dec 14, breaking):** TLS now rejects root/intermediate certificates not marked as CAs. `Bash(rm *)` allow rules no longer cover commands run through `xargs`. Home-folder and top-level system-folder deletion refused on macOS/Linux/WSL. **Check any CI scripts that use `xargs` with allowed bash patterns — they may now require permission prompts.**
- **v2.1.346 (Dec 11):** Claude Code's own program is kept read-only in the sandbox. `OTEL_LOG_SYSTEM_PROMPTS` defaults off.
- **v2.1.349 (Dec 16):** Sandbox network prompt for unapproved site fails the command immediately. `sandbox.network.allowLocalPorts` added for macOS (v2.1.352).
- **v2.1.345 (Dec 10):** `sandbox.allowManagedExcludedCommandsOnly` — only admins can exclude commands from sandbox (closes a gap where developers could bypass sandbox restrictions).

**MCP changes:**
- **v2.1.349:** Opt-in beta for subscribing to events from MCP servers (Pro/Max/Ultra).
- **v2.1.353:** `mcp_tool` hooks now block the guarded action when the server connection is lost (unless hook sets `"onFailure": "continue"`). MCP sign-ins require explicit browser-confirmation from the user.
- **v2.1.352:** `pluginRedirects` as managed setting — organizations can redirect users to a vetted copy of a plugin. Relevant for PerFiApp if it wants to enforce a specific Plaid MCP version.

**Agent teams and subagents:**
- **v2.1.349:** Default concurrent subagent limit raised from 20 to 64. Set `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` to customize.
- **v2.1.353:** Workflows continue on their own after restart in cloud/Remote Control sessions. Added `claude self-hosted-agent-proxy` for Claude Tag (public beta, Linux).

**Enterprise and authentication:**
- **v2.1.345:** Workforce Identity (Vertex AI) and Microsoft Entra ID (Foundry) sign-in. Relevant if PerFiApp's CI moves to enterprise credentials.
- **v2.1.352:** `code-review --stack` to review stacked branches in one run.

Sources: [Claude Code changelog — official](https://code.claude.com/docs/en/changelog) / [v2.1.353 release notes (Classmethod)](https://dev.classmethod.jp/en/articles/20261219-cc-updates-v2-1-353/) / [Havoptic version summary](https://www.havoptic.com/r/claude-code-2.1.353)

---

### 3.4 Claude Duet — proactive background agent (October 2026)

Anthropic launched Claude Duet on October 21, 2026 as a proactive background agent. Currently available to Pro/Max subscribers in 150+ countries (EEA/UK/Switzerland pending).

- Runs on `claude-opus-5-5`. Monitors connected apps, produces morning briefs, executes background tasks.
- Sensitive actions (sending messages, making payments) require explicit user approval.
- Checks accounts every few hours, not continuously.
- Uses memory/skills/connected apps from the user's existing Claude account.
- Background activity counts against plan usage limits.

**For PerFiApp:** Duet itself is not directly usable as a development tool yet. It is relevant as a competitive signal — Anthropic is positioning Claude as a financial-actions agent. PerFiApp's own AI coaching and payment initiation modules are conceptually adjacent to what Duet does. The "sensitive actions require approval" pattern is worth studying for PerFiApp's own UX design for payment initiation.

Sources: [AndroidHeadlines launch coverage](https://www.androidheadlines.com/2026/10/anthropic-claude-duet-ai-agent-launch.html) / [9to5Google waitlist](https://9to5google.com/2026/10/21/claude-duet-anthropic-ai-agent-waitlist) / [AlphaSignal GA coverage](https://alphasignal.ai/news/anthropic-ships-claude-duet-to-150-countries-as-a-proactive-ai-work-agent)

---

### 3.5 STATUS CHANGE: cc-safe-setup — hook count now 914+, named plugin bundles added

**Status changed from "Trial" to "Adopt" for financial-app autonomous operation.**

The repo has grown from 890+ hooks (June report) to 914+ hooks. The more significant change is the addition of four named plugin bundles that can be installed inside Claude Code from the slash menu:

- `safety-essentials` — core destructive-operation blocks
- `git-protection` — push-to-main and force-push guards
- `credential-guard` — API key pattern detection before git
- `token-guard` — token spike detection and throttling

The `credential-guard` plugin is the most relevant for PerFiApp: it catches API key patterns (Plaid `client_secret`, Flinks tokens, Equifax credentials) before they reach git commits or logs.

**Security note:** The repo is MIT, zero npm dependencies, but the hook count at 914 warrants reviewing the bundle manifest before installing in production developer environments. Hooks execute on every bash command. The named plugin bundles allow selective installation rather than the full set.

Source: [cc-safe-setup repo](https://github.com/yurukusa/cc-safe-setup) / [cc-safe-setup hub](https://yurukusa.github.io/cc-safe-setup/hub.html)

---

### 3.6 Flinks MCP server — still no official offering; architectural preview only

No official Flinks MCP server has been announced. A November 24, 2026 Flinks blog post discusses how banks could publish their own MCP servers using Flinks infrastructure. A third-party API catalog (apis.io) lists an unofficial remote MCP server at `docs.flinks.com` with three tools — this is not an official Flinks product and should not be used without vetting.

The June report recommendation to contact Flinks about MCP roadmap remains open. The November post signals Flinks is thinking about MCP, but has not shipped anything.

Sources: [Flinks MCP blog post](https://www.flinks.com/blog/agentic-banking-canadian-banks-blocking-ai-agents) / [apis.io Flinks listing](https://apis.io/providers/flinks/)

---

## Track 4 — Agent Quality & Evaluation

### 4.1 STATUS CHANGE: DeepEval v4.3.6 — new deterministic agent metrics

**Status changed: v4.3.6 (November 2026) adds two deterministic evaluation metrics.**

Since the June report's adoption of v4.0:

**New deterministic metrics (v4.0.8) — no LLM or API key required:**
- `AgentLoopDetectionMetric`: scores agent traces from 0.0 (severe looping) to 1.0 (clean execution). Zero cost to run; directly applicable to PerFiApp's implementer agent in multi-step Plaid API workflows.
- `ToolPermissionMetric`: checks tool calls against allowlist/denylist policies. Can gate CI — if the implementer calls a production Plaid endpoint in a test environment, this catches it.

**MCP support (v4.1.8):** Evaluations now accept official MCP server instances as test targets.

**TypeScript support expanded:** Multi-turn, arena, and multimodal metric support added. `Vitest`-based unit test setup for trace-based assertions (v4.1.7).

**BREAKING CHANGE — v4.2.0:** Bias, Hallucination, Misuse, and Toxicity metrics reversed score direction (higher is now better for all metrics). Any existing CI pass/fail threshold using these metrics must be updated. If the test-engineer has already adopted v4.0.x, review thresholds before upgrading to v4.2.0.

**Latest version:** v4.3.6 (November 25, 2026) / v4.3.7 (December 1, 2026).

Sources: [DeepEval 2026 changelog](https://deepeval.com/changelog/changelog-2026) / [AI Toolchain tracker](https://aitoolchain.io/tools/deepeval/)

---

## Track 5 — Toolchain Releases

### 5.1 Spec Kit v1.5.1 — major version milestone and stable API (from v0.11.6)

**Status changed from v0.11.6 to v1.5.1.** Approximately 80 releases since the June report.

Key milestones:
- **v1.0.0 (August 21, 2026):** One-year anniversary release. The major version signals stable CLI API — `speckit-*` slash commands should not break without migration notice.
- **v1.0.6 (~September 2026):** Current stable release as of several guides.
- **v1.4.8 (~December 4, 2026):** Fixed boolean workflow comparisons and CLI dry-run flags.
- **v1.5.1 (December 15, 2026):** Current latest on PyPI.

**Notable feature (November 17, 2026):** Spec Kit now stamps version provenance on every skill it generates. This is directly relevant for PerFiApp's compliance story: specs and plans generated by the spec-lead agent will carry a version identifier, enabling audit trails for decisions made during specification.

**Upgrade path:** From v0.11.6:
```
specify self upgrade
```
Or: `uv tool install specify-cli==1.5.1` (or `--from git+https://github.com/github/spec-kit.git@v1.5.1`)

The move from v0.11.x to v1.0 likely introduced breaking changes. Review the [upgrade guide](https://github.github.com/spec-kit/upgrade.html) before upgrading the spec-lead's environment.

Sources: [specify-cli PyPI](https://pypi.org/project/specify-cli/) / [GitHub Spec Kit releases](https://github.com/github/spec-kit/releases) / [Spec Kit overview history](https://github.github.com/spec-kit/overview/history.html)

---

### 5.2 APM v0.42.0 — 21 versions of changes (from v0.21.0)

**Status changed from v0.21.0 to v0.42.0.** Security improvements and one important deprecation:

**Security improvements in v0.36.1 (November 18, 2026):**
- Registry redirects are now followed only within the configured registry origin (closes a redirect-chain attack path).
- All Azure DevOps egress goes through one authentication chain owner.
- Authenticated HTTP requests and credential headers are guarded.

**Breaking deprecation in v0.40.3 (December 14, 2026):**
Per the What's New tracker: `*.context.md` and `*.memory.md` context files are deprecated in v0.40.3 and will **stop working in v0.41.0**. If PerFiApp has any APM-managed context files using these suffixes, they must be migrated before upgrading to v0.41.0+. Verify this against the official APM changelog at [github.com/microsoft/apm/releases](https://github.com/microsoft/apm/releases) — the What's New source is secondary.

**Other changes (selected):**
- v0.31.0: Reports outdated registry versions beyond pins.
- v0.33.0: Explains skipped symlinked agent sources.
- v0.35.0: Renders nested hook metadata as plain JSON.

**Upgrade:**
```
apm upgrade
```
Or: `pip install apm-cli==0.42.0`

Sources: [APM v0.36.1 release](https://github.com/microsoft/apm/releases/tag/v0.36.1) / [APM v0.40.3 What's New](https://whatsnew.fyi/product/microsoft-apm/releases/v0.40.3) / [PyPI apm-cli](https://pypi.org/project/apm-cli/0.42.0/)

---

## Track 6 — AI & Supply-Chain Security

### 6.1 CRITICAL: MCP OAuth credential-hijacking in both official SDKs (Sep–Oct 2026)

Both the official MCP TypeScript and Python SDKs had high-severity (CVSS 7.5) vulnerabilities allowing a malicious MCP server to redirect a client's OAuth credentials to an attacker-controlled authorization server.

**CVE-2026-104850 (TypeScript SDK):**
- **Fixed in:** `@modelcontextprotocol/sdk 1.31.0` / `@modelcontextprotocol/client 2.2.0`
- Attack: malicious server causes the SDK to trust an attacker-supplied OAuth endpoint.

**Python SDK flaw (CVE-2026-115563 / GHSA-6qxp-vccf-f47h):**
- **Fixed in:** Python `mcp 1.30.0` / `mcp 2.2.0`
- Attack: when the standard OAuth discovery endpoint returns 404, the SDK falls back to fetching OAuth configuration from the server itself — which the malicious server can supply.

**Critical caveat:** Advisories for both explicitly state that **upgrading alone is insufficient for certain configurations**. Two machine-to-machine providers remain exposed post-upgrade unless an `issuer` setting is added. Review the official advisories before assuming a version bump is sufficient.

**FastMCP CVE-2026-27124:** OAuthProxy consent-validation flaw in FastMCP. Fixed in FastMCP 3.2.0.

**LiteLLM CVE-2026-59822 (CVSS 8.8):** Auth bypass, in CISA's Known Exploited Vulnerabilities catalog since September 2, 2026. If PerFiApp uses LiteLLM as an API gateway, patch immediately.

**For PerFiApp:** Add to the MCP vetting checklist: "What SDK version does this server use? Has it patched CVE-2026-104850 / Python OAuth flaw? Has the issuer setting been configured?" Any MCP server that handles OAuth flows (Plaid, Flinks, credit bureau APIs) is in scope.

Sources: [TuxCare CVE-2026-104850](https://tuxcare.com/cve-tracker/cve/details/cve-2026-104850/) / [OSV.dev Python advisory](https://osv.dev/GHSA-6qxp-vccf-f47h) / [CSA research note (PDF)](https://labs.cloudsecurityalliance.org/wp-content/uploads/2026/09/CSA_research_note_mcp_python_sdk_oauth_flaw_20260930-csa-styled.pdf) / [WorkOS OAuth bug analysis](https://workos.com/blog/mcp-auth-bugs-trusting-the-other-side) / [The Hacker News coverage](https://thehackernews.com/2026/09/official-mcp-python-sdk-flaw-can-let.html)

---

### 6.2 Ongoing MCP CVE accumulation (post-July 2026)

The OX Security advisory from the June report opened a floodgate. Post-July advisories worth tracking for PerFiApp:

- **October 27 NVD batch:** Multiple command-injection CVEs in smaller open-source MCP servers where tool arguments reach a shell. Prompt-injected agents can run commands as the MCP server process user. No fixed versions listed for some. Architecture implication: never run a financial MCP server as a privileged user; run as a minimal-privilege service account.
- **Kong Konnect (CVE-2026-13341):** Indirect prompt injection drove unintended API requests. Demonstrates that MCP servers sitting in front of API gateways (the pattern PerFiApp would use for a Plaid adapter) are a prompt-injection target.

For PerFiApp: The evolving CVE landscape confirms that any custom MCP server must be treated as a security-critical component from day one. The June report's MCP vetting checklist items (authentication, unsanitized exec) remain necessary; add: (c) is the server running as a minimal-privilege user? (d) are tool parameter values validated against an allowlist before any shell or external API call?

Sources: [MCP security CVE timeline (Authzed)](https://authzed.com/blog/timeline-mcp-breaches) / [AgentLair 2026 MCP vulnerabilities](https://agentlair.dev/blog/mcp-security-vulnerabilities-2026/) / [MCP security guide](https://ghost.securitywall.co/mcp-security-testing-guide/)

---

### 6.3 Claude Code v2.1.347 breaking TLS change — check CI pipelines

As noted in Track 3: Claude Code v2.1.347 now rejects root and intermediate certificates not marked as certificate authorities. Any CI environment using a corporate proxy or custom CA bundle must verify the CA certificates have the CA basic constraint. This would affect PerFiApp's GitHub Actions runner if it runs behind a proxy with a self-signed CA.

Source: [Claude Code changelog](https://code.claude.com/docs/en/changelog) (v2.1.347 entry)

---

## Track 7 — Fintech Domain & Canadian Compliance

### 7.1 RESOLVED: Canada RTR launched November 9, 2026 — ahead of Q4 target

**STATUS: RESOLVED.**

Payments Canada's Real-Time Rail launched on November 9, 2026 — ahead of the Q4 2026 target from the June report. Key facts from the launch:

- **Initial participants:** 8 (none of the Big Six banks at launch). Banks expected to join throughout 2027.
- **Coverage:** ~90% of Canadians accessible within the first year.
- **Operator:** Interac is the technical operator of the RTR Exchange.
- **Fraud controls:** First G7 instant payment system to launch with mandatory centralized fraud services on day one.
- **Bank of Canada designation:** Designated a prominent payment system under the Payment Clearing and Settlement Act, effective November 8, 2026.
- **Interac e-Transfer migration:** Existing Interac e-Transfer transactions will begin systematic migration to RTR settlement in early 2027.

**For PerFiApp:** This resolves the Phase 2 prerequisite. RTR is live. Universal participation arrives in 2027 as expected. Architecture for PerFiApp's Pay & Payment Optimization and Cash Safety modules should now target:
- Phase 1 (read): targeting design against FAPI 2.0 (see section 7.2)
- Phase 2 (payment initiation): realistically 2027 when Big Six join RTR and CDBA Phase 2 framework is live

Sources: [Payments Canada RTR launch](https://www.payments.ca/canada-launches-real-time-rail-bringing-247-payment-infrastructure-national-economy) / [Yahoo Finance RTR launch](https://finance.yahoo.com/news/payments-canada-launches-real-time-094202458.html) / [Forbes RTR fintechs analysis](https://www.forbes.com/sites/zennonkapron/2026/11/12/canada-switched-on-real-time-payments-this-week-and-fintechs-can-move-money-instantly-while-the-big-banks-wait/)

---

### 7.2 NEW: Bank of Canada selects FAPI 2.0 as security profile for Consumer-Driven Banking (December 11, 2026)

**This is new since the June report and directly actionable for PerFiApp's architect.**

On December 11, 2026, the Bank of Canada [announced](https://www.bankofcanada.ca/2026/12/the-bank-of-canada-has-chosen-fapi-2-0-as-the-security-profile-for-the-consumer-driven-banking-framework/) it has chosen **FAPI 2.0** (Financial-grade API Security Profile 2.0) as the security standard for Canada's Consumer-Driven Banking framework.

Key details from the Bank of Canada's own announcement:
- The Bank is working with FDX (recently designated as the technical standards body) to integrate FAPI 2.0 into the technical standard.
- Announced now specifically so "prospective participating entities can begin their implementation work."
- Starting with FAPI 2.0 avoids a costly migration when Phase 2 (payment initiation) goes live.
- Detailed implementation guidance still to come.

**What FAPI 2.0 means for PerFiApp:**
FAPI 2.0 is the high-security OAuth 2.0 profile designed specifically for financial APIs. It requires, among other things:
- Authorization Code Flow with Proof Key for Code Exchange (PKCE) mandatory
- PAR (Pushed Authorization Requests) required
- mTLS or DPoP for sender-constrained tokens
- Short-lived access tokens
- Stronger client authentication requirements

**For PerFiApp's architect:** Any OAuth integration planning for open banking data access (Flinks, Plaid, future direct bank access) should now be designed to FAPI 2.0 specifically. This is not a "watch" item — the Bank has told prospective participants to begin implementation now.

Also note: an Open Banking Tracker post (December 2026, not independently verified) reports that draft rules include 1,500ms response times and 99.5% uptime requirements, with comments closing January 31, 2027. If this is accurate, there is a comment period open now.

Sources: [Bank of Canada FAPI 2.0 announcement (primary)](https://www.bankofcanada.ca/2026/12/the-bank-of-canada-has-chosen-fapi-2-0-as-the-security-profile-for-the-consumer-driven-banking-framework/) / [OpenID Foundation confirmation](https://openid.net/bank-of-canada-chooses-fapi-2-0-for-consumer-driven-banking/) / [FF News coverage](https://ffnews.com/news/the-bank-of-canada-has-chosen-fapi-2-0-as-the-security-profile-for-the-consumer--68a2cd03/)

---

### 7.3 CDBA Phase 1 — no final regulations yet; 2027 earliest realistic

**Status: still slipping.**

Timeline update since June report:
- **June 27, 2026:** Proposed Consumer-Driven Banking Regulations published in Canada Gazette Part I (60-day comment period closed August 26, 2026).
- **October 2026:** No final regulations published as of then.
- **December 11, 2026:** FAPI 2.0 security profile selected (see 7.2).
- **FDX:** Recently designated as technical standards body. Working with Bank of Canada to integrate FAPI 2.0.

The full Phase 1 rules are expected to come into force within one year of final publication. With no final regulations as of October, final publication is likely 2027 Q1–Q2 at earliest, pushing Phase 1 enforcement to 2027 Q2–2028.

**Positive signal:** Plaid and Flinks are already running OAuth-based API access with select institutions (National Bank, EQ Bank, FirstOntario). PerFiApp can test against real OAuth flows today through these providers even before the mandated framework goes live.

For PerFiApp: the FAPI 2.0 selection (7.2) is now the concrete technical specification to design toward. The timeline pressure for Phase 1 compliance is real but not immediate — 2027 is the realistic activation window.

Sources: [Open Banking Tracker — Canada status](https://www.openbankingtracker.com/country/canada) / [DEV.to "open banking law just turned on"](https://dev.to/hash02/canadas-open-banking-law-just-turned-on-nobody-will-say-when-the-apis-do-5hdh) / [Issuant rollout analysis](https://www.issuant.com/articles/canada-open-banking-rollout-consumer-driven-banking)

---

### 7.4 Quebec Law 25 — automated-decision disclosure obligations affect PerFiApp's AI features

This is not new law, but it surfaces now as an action item now that PerFiApp's AI coaching and recommendation modules are being spec'd.

**Law 25, Section 12.1 (fully in force since September 2023):** Any organization that makes a decision based **exclusively** on automated processing must:
1. Inform the affected person before or at the time of the decision.
2. Explain the main factors used, on request.
3. Allow the person to submit observations to a human who can reconsider the decision.

Once a human intervenes meaningfully in the decision-making process, these obligations no longer apply.

**For PerFiApp's architect and spec-lead:**
- **Credit monitoring module:** If PerFiApp's AI generates a credit score assessment or recommendation based solely on automated analysis (no human in the loop), and the user is in Quebec, this triggers Law 25 s.12.1 obligations. Design the UX to surface a disclosure at the point of the AI output.
- **Best-card recommender / rewards optimization:** If the app automatically recommends a credit card or financial product using only algorithmic analysis, the same obligation applies.
- **AI coaching module:** If a coaching nudge is entirely automated (e.g., "you should reduce dining spending"), this may be in scope depending on how it is framed.
- **Human review pathway:** The spec must include a way for Quebec users to request human review of any AI-driven financial recommendation. This can be as simple as a support contact pathway, but it must be surfaced at the decision point.
- **Bilingual:** The disclosure must be in the user's language (Law 25 operates in French in Quebec).

This is not a future compliance issue — it is active law now. First features that include AI-driven financial decisions must include the s.12.1 disclosure flow from initial build.

Sources: [SecurePrivacy Law 25 automated decisions](https://secureprivacy.ai/blog/quebec-law-25-automated-decision-making) / [SiLaws Law 25 AI disclosure](https://silaws.com/2026/05/31/automated-decision-ai-disclosure-loi25/) / [Gowling WLG CAI quinquennial report](https://gowlingwlg.com/en/insights-resources/articles/2026/cai-2026-quinquennial-report-and-its-implications-for-quebec-private-sector)

---

## Track 8 — Competitive & Product Intel

### 8.1 KOHO banking license — still pending as of available sources

No confirmed OSFI Schedule 1 bank licence approval found through December 2026 search results. Most recent coverage is from June–July 2026 (around the $130M raise). The OSFI fast-track pilot (targeting 16–18 months from launch) was slated to start June 2026, so KOHO could receive approval in late 2027 at the earliest if accepted into the pilot.

PerFiApp differentiation note: KOHO at unicorn scale (2.5M+ users, $200M+ revenue) with a possible banking licence is the clearest near-term threat. PerFiApp's response — bilingual depth, AI coaching, credit optimization — becomes more important as KOHO deepens its product. Watch for KOHO OSFI announcements; if approved, it becomes a full-stack competitor within 18 months.

Sources: [Yahoo Finance KOHO raise](https://finance.yahoo.com/markets/stocks/articles/koho-raises-130-million-1-090000153.html) / [Money.ca banking licence analysis](https://money.ca/banking/koho-schedule-1-bank-licence)

---

### 8.2 RTR enables instant-payment competitive parity — first-mover window closes

The RTR's November 9 launch with 8 fintech participants (not Big Six banks) creates a temporary window where fintechs — including potential PerFiApp partners — can offer instant payment features before the major banks are onboard. KOHO, Wealthsimple, and Neo Financial already have direct Interac access (since before the RTR); they will likely be among the early RTR participants.

For PerFiApp: the Phase 2 payment initiation feature is now on a credible 2027 timeline. Consider whether the early RTR deployment creates a partnership opportunity with an already-connected fintech (e.g., offering instant payment functionality through a Flinks API integration with an RTR participant) rather than waiting for direct participation.

Sources: [Payments Canada RTR launch](https://www.payments.ca/canada-launches-real-time-rail-bringing-247-payment-infrastructure-national-economy) / [Forbes RTR fintechs analysis](https://www.forbes.com/sites/zennonkapron/2026/11/12/canada-switched-on-real-time-payments-this-week-and-fintechs-can-move-money-instantly-while-the-big-banks-wait/)

---

## Recommended Next Steps

### Immediate (this week)

1. **Audit agent files for claude-opus-4-5 references.** The model `claude-opus-4-5-20251101` retires January 22, 2027 — 32 days. Run Claude Console Usage Export. Search all `.claude/agents/*.md` files for `opus-4-5`. Recommended replacement: `claude-opus-5-6` (or `claude-opus-5-5` if the data retention requirement in 5.6's migration guide is not met).

2. **Audit for thinking-always-on breakage before trialing Opus 5.6 or Sonnet 5.6.** Both 5.6 models require thinking to be on; requests to disable it return an error. Before pointing any agent at a 5.6 model ID, search all agent YAML frontmatter and API wrappers for `thinking: false`, `budget_tokens: 0`, or any explicit thinking-suppression configuration. Remove those fields.

3. **Verify MCP SDK versions if any MCP server work has started.** CVE-2026-104850 (TypeScript) and the Python OAuth flaw affect both official SDKs. Required versions: `@modelcontextprotocol/sdk >= 1.31.0`, Python `mcp >= 1.30.0+2.2.0`. Add issuer configuration per the official advisories — upgrading alone is insufficient for some configurations.

4. **Review all API calls for sampling parameter fields against API version 2026-10-21.** If using Python SDK 2.0.0 or TypeScript SDK 1.0.0, those SDKs now send the new API version header by default. Any call containing `temperature`, `top_p`, or `top_k` — even at default values — will return 400. This applies to all models, not just Opus.

5. **Check CI scripts for xargs + bash-allow-rule interaction (Claude Code v2.1.347 breaking change).** Any allowed bash pattern like `Bash(rm *)` no longer covers commands run through `xargs` after v2.1.347. Test CI pipeline bash patterns to verify no unexpected permission prompts appear.

### Short-term (this sprint)

6. **Evaluate Claude Opus 5.6 for spec-lead and architect.** Run the spec-lead agent on a representative spec task against both `claude-opus-4-8` (current) and `claude-opus-5-6`. The 5.6 model costs the same but leads the Artificial Analysis intelligence index. The main tradeoff is thinking-always-on token overhead — measure actual token usage on representative tasks before committing.

7. **Upgrade agent roster mid-tier to Sonnet 5.6.** The researcher, implementer, code-reviewer, and debugger agents are on `claude-sonnet-4-6` (active until February 17, 2027 — not urgent yet, but Sonnet 5.6 offers substantially better capability at the same price). Plan the upgrade before the February 2027 deadline.

8. **Upgrade test-engineer to claude-haiku-5-5.** For high-volume testing loops, `claude-haiku-5-5` is faster and more capable than any current 4.x Haiku model while remaining the cheapest tier. No thinking-always-on constraint for Haiku 5.5.

9. **Upgrade Spec Kit to v1.5.1.** From v0.11.6 this is a major version boundary (1.0 was August 21, 2026). Read the [upgrade guide](https://github.github.com/spec-kit/upgrade.html) before running `specify self upgrade`. Key benefit: version provenance stamped on generated skills supports PerFiApp's audit trail requirements.

10. **Upgrade APM to v0.42.0 and verify context.md deprecation.** Run `apm upgrade`. Specifically check: does PerFiApp's APM setup contain any `*.context.md` or `*.memory.md` files? Per the What's New tracker, these are deprecated in v0.40.3 and stop working in v0.41.0. Verify this against the official changelog before upgrading.

11. **Add Quebec Law 25 s.12.1 disclosure flow to spec backlog.** Any feature spec that introduces AI-driven financial decisions (Best-Card Recommender, Credit Monitor, AI coaching nudges) must include a disclosure UX for Quebec users and a human-review pathway. Brief the spec-lead to add this as a spec requirement for all AI-output features before the first implementation sprint.

### Medium-term (next 4–6 weeks)

12. **Design open banking OAuth integration to FAPI 2.0.** The Bank of Canada has formally selected FAPI 2.0 and explicitly asked prospective participants to begin implementation work now. Have the architect spec PerFiApp's OAuth integration layer targeting FAPI 2.0: PAR, PKCE, DPoP or mTLS for sender-constrained tokens. This is the right foundation for both Flinks/Plaid integration today and direct bank API access when CDBA Phase 1 goes live.

13. **Add AgentLoopDetectionMetric and ToolPermissionMetric to CI via DeepEval 4.3.x.** Both are deterministic (no LLM cost). AgentLoopDetection catches infinite planning loops in the architect and implementer agents. ToolPermission catches unauthorized API calls in test environments. Wire both metrics into the CI pipeline alongside the existing DeepEval suite.

14. **Upgrade DeepEval to v4.3.6 — but review v4.2.0 breaking changes first.** The score direction reversal in v4.2.0 (Bias, Hallucination, Misuse, Toxicity now score higher = better) means existing thresholds need review. Audit all CI pass/fail DeepEval thresholds before upgrading past v4.1.x.

15. **Evaluate MCP Skills-capable servers for Plaid/Flinks.** Now that MCP Skills (slash-menu invocable via `server:skill`) are in beta on Pro/Max, assess whether Plaid's MCP server or any third-party Flinks wrapper ships skills. A skills-capable financial data MCP server would allow agents to invoke standardized procedures (spending analysis, cash flow projection) without duplicating prompt logic in each agent.

16. **Follow up with Flinks directly about MCP roadmap.** The November 2026 Flinks blog post signals active thinking about MCP servers but no official product. With FAPI 2.0 now selected and FDX designated as standards body, an official Flinks MCP server becomes the highest-ROI external dependency PerFiApp could onboard. A direct inquiry to Flinks' developer relations is now more actionable than in June.

17. **Monitor RTR participant expansion.** Check Payments Canada's participant list quarterly. When a major bank joins RTR (expected 2027), PerFiApp's Phase 2 payment initiation roadmap becomes executable. The early-access partnership opportunity (routing through an already-connected fintech) is worth evaluating before that happens.

---

*Report generated 2026-12-21. All findings verified against primary sources where available. Specific items flagged as secondary-source-only: APM v0.40.3 context.md deprecation (verify against official changelog), Open Banking Tracker draft rules with 1,500ms/99.5% uptime requirements (verify against Bank of Canada consultation page). Delta report vs 2026-06-24 — prior findings not repeated unless status changed. Four prior open items (Fable 5, Opus 4.1, MCP RC, RTR) are RESOLVED.*
