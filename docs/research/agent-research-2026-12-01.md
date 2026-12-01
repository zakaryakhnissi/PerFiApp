# PerFiApp Agent Research — 2026-12-01

**Third run. Delta report vs 2026-06-24.** Prior findings not repeated unless status has changed. Rotation emphasis this run: Canadian compliance (RTR launched, CDBA draft regulations, bank AI-agent blocks), major model generation shift (5.x family), and two imminent model retirements.

---

## Executive Summary

Five findings demand immediate attention:

1. **`claude-sonnet-4-5-20250929` retired November 30, 2026 — yesterday.** Any agent or CI script still pointing at this model is broken right now. The recommended replacement is `claude-sonnet-5-5`.

2. **`claude-opus-4-5-20251101` deprecated November 23, 2026 — retires January 22, 2027 (52 days).** Audit and migrate now.

3. **API version `2026-10-21` removes `temperature`, `top_p`, `top_k` from the API entirely** — not just for specific models as June's report flagged, but across the board in this version. Any client pinned to this API version will return 400 errors on any call that sets these fields.

4. **Canada's major banks (RBC, TD, BMO) blocked third-party AI agents from banking data access in October 2026.** This directly affects PerFiApp's aggregation-first architecture: until CDBA Phase 1 is live with mandated bank APIs, agentic data access through screen scraping is blocked both technically (bank countermeasures) and legally (Bill C-15 prohibition).

5. **Canada's Real-Time Rail launched November 9, 2026 (Q4 2026 as predicted).** RTR is live with phased onboarding (8 initial participants); universal access expected in 2027. This is the prerequisite for PerFiApp's Phase 2 write-access design. The architecture window is now open.

---

## Recommendations Table

| Finding | Track | Helps | Verdict |
|---|---|---|---|
| `claude-sonnet-4-5` retired Nov 30 | Model | Any agent using this ID | **Act — broken today** |
| `claude-opus-4-5` retires Jan 22, 2027 | Model | Any agent using this ID | **Act — 52 days** |
| API v2026-10-21 removes sampling params | Model / Security | All API callers | **Act — breaking change** |
| Full 5.x model family now active | Model | All agents | **Adopt — major capability + cost improvement** |
| Fable 5 export control lifted | Model | spec-lead, architect | **Resolved — Fable 5/5.1/5.2 available; adopt per prior recommendation** |
| Mythos 5.x limited to Cyber Verification Program | Model | — | **Monitor — not relevant to PerFiApp unless cybersec use case** |
| `claude-haiku-4-5-20251001` retirement commitment expired Oct 15 | Model | test-engineer, researcher routing | **Watch — no deprecation date yet but could come anytime** |
| Agent SDK billing split still paused, no new date | Cost | CI research runs, automation | **Monitor — status unchanged from June** |
| Fable 5.1/5.2 prompt cache reads at 2.5% (not 10%) | Cost | spec-lead, architect | **Adopt — cheapest cached inference at top capability tier** |
| Canada RTR launched November 9, 2026 | Compliance | architect (Phase 2 design) | **Act — begin Phase 2 RTR architecture design now** |
| Canadian banks blocking AI agents | Compliance | architect, spec-lead | **Act — redesign aggregation layer for CDBA-ready OAuth-only** |
| CDBA draft regulations published June 27 | Compliance | architect, spec-lead | **Monitor — final regulations TBD; implementation ~2027** |
| Bill C-15 screen-scraping prohibition | Compliance | architect, spec-lead | **Act — legal review needed; Flinks screen-scraping may be illegal** |
| OSFI July 2026 AI agents bulletin | Compliance | architect, security-reviewer | **Act — least privilege, non-human identity, short-lived credentials for agents** |
| Wealthsimple Penny + Claude/ChatGPT account links | Competitive | spec-lead | **Act — direct competitive threat; PerFiApp differentiation narrative needs updating** |
| Spec Kit v1.0.0+ (from v0.11.6) | Toolchain | spec-lead | **Adopt — major milestone; new commands and governance presets** |
| Expo SDK 58 (Oct 2026, React Native 0.88) | Toolchain | implementer | **Adopt — iOS 27 support, production-ready Expo UI** |
| Claude Code v2.1.333 (Nov 30, 2026) | Toolchain | All agents | **Adopt — MCP skills beta, REVIEW.md, 30-day scheduled tasks** |
| MCP 2026-07-28 shipped (stateless) | Toolchain / Security | architect | **Act — build any custom MCP server stateless from day one** |
| Skills from MCP servers (Claude Code v2.1.332 beta) | Agent tooling | All agents | **Trial — MCP skills appear in / menu; evaluate for PerFiApp workflows** |
| DeepEval v4.3.5 + Confident Trace (Sep 2026) | Agent quality | test-engineer | **Adopt — OTel-first tracing SDK is new, complements prior v4.0 adoption** |
| Marketplace auto-update default change (Nov 30) | Security | All developers | **Act — set autoUpdate: false on extraKnownMarketplaces to maintain change control** |
| CLAUDE_CODE_OAUTH_TOKEN oat02- prefix | Security | CI / proxy rules | **Act — update log scrubbers to mask oat02- pattern** |

---

## Track 1 — Model & Capability Updates

### 1.1 RESOLVED: Fable 5 export-control suspension lifted June 30, 2026

**Status changed from "Suspended" (June 24 report) to "Active."**

The US Department of Commerce withdrew the emergency export-control directive on June 30, 2026 — 18 days after it was issued. Access was restored July 1, 2026 across Claude.ai, the Claude Platform, Claude Code, and Claude Cowork. Anthropic stated it had implemented new safety guardrails to address the jailbreak that Amazon researchers had reported.

The original directive came after Amazon engineers reported a jailbreak to the US government; Anthropic described it as "a misunderstanding" of the model's risk profile.

**Mythos 5 status differs:** Mythos 5, 5.1, and 5.2 remain limited-availability models accessible only to organizations verified through Anthropic's Cyber Verification Program (a defensive cybersecurity use-case programme). This is not relevant to PerFiApp.

**For PerFiApp:** The spec-lead and architect agents can now use Fable 5, 5.1, or 5.2 (see model table below). The fallback chain from June is still a good pattern — keep it as a failsafe — but Fable 5.2 is the recommended primary for top-tier reasoning tasks.

Sources: [Axios — restrictions lifted](https://www.axios.com/2026/06/30/trump-anthropic-ai-model-fable-restrictions) / [VentureBeat — restoration detail](https://venturebeat.com/ai/anthropic-is-bringing-back-claude-fable-5-globally-after-us-lifts-export-control-order-where-can-enterprises-access-it/) / [Al Jazeera](https://www.aljazeera.com/economy/2026/7/1/us-lifts-restrictions-on-powerful-ai-models-fable-mythos-anthropic-says)

### 1.2 New 5.x model generation — full lineup active

The recommended model family has advanced significantly since June. The current baseline (as of December 1, 2026):

| Model ID | Use case | Pricing (in / out per MTok) | Cache read cost | Context | Retirement |
|---|---|---|---|---|---|
| `claude-fable-5-2` | Demanding reasoning, long-horizon agentic work | $8 / $40 | 2.5% of input | 1M | Not before Nov 9, 2027 |
| `claude-opus-5-5` | Long-running agentic coding, knowledge work | $4 / $20 | 5% of input | 1M | Not before Sep 22, 2027 |
| `claude-sonnet-5-5` | Speed + intelligence balance | $2 / $10 | 5% of input | 1M | Not before Sep 28, 2027 |
| `claude-haiku-5-5` | High-volume, latency-sensitive, classification | From $0.10 / $0.50 | 10% of input | 1M | Not before Oct 7, 2027 |
| `claude-fable-5-1` | Same tier as 5.2, predecessor | $10 / $50 | 2.5% of input | 1M | Not before Sep 1, 2027 |

Thinking is "Adaptive (always on)" for Fable 5.2 and Opus 5.5 — the model decides how much to think, steered by the `effort` parameter. `temperature`, `top_p`, `top_k` are not accepted on these models and are removed from API version `2026-10-21` entirely. All models have 1M-token context windows and 128K max output.

**Agent model routing recommendation for PerFiApp:**

| Agent | Recommended model | Rationale |
|---|---|---|
| spec-lead | `claude-fable-5-2` | Long-horizon reasoning for constitution and spec work |
| architect | `claude-fable-5-2` | Complex technical design decisions |
| implementer | `claude-opus-5-5` | Long-running agentic coding sessions |
| code-reviewer | `claude-sonnet-5-5` | Speed + accuracy for diff review |
| security-reviewer | `claude-sonnet-5-5` | Thorough but fast; most reviews are targeted |
| test-engineer | `claude-sonnet-5-5` | Test generation doesn't require top-tier reasoning |
| debugger | `claude-sonnet-5-5` | Most debugging is mechanical pattern matching |
| researcher | `claude-opus-5-5` | Research requires synthesis but not demanding reasoning |

Source: [Claude Models overview](https://platform.claude.com/docs/en/models/overview)

### 1.3 URGENT: claude-sonnet-4-5 retired November 30, 2026

`claude-sonnet-4-5-20250929` was retired **yesterday** (November 30, 2026). Any agent file, CI script, or API call pointing at `claude-sonnet-4-5` or `claude-sonnet-4-5-20250929` returns a 404 `not_found_error` today. The recommended replacement is `claude-sonnet-5-5`.

Check Claude Console Usage Export (Usage > Export > CSV) immediately to verify no live traffic is hitting this model ID.

Source: [Model deprecations](https://platform.claude.com/docs/en/about-claude/model-deprecations)

### 1.4 URGENT: claude-opus-4-5 deprecated November 23 — retires January 22, 2027

`claude-opus-4-5-20251101` (and the dateless alias `claude-opus-4-5`) was deprecated November 23, 2026. **Retirement date: January 22, 2027 — 52 days from this report.** Recommended replacement: `claude-opus-5-5`.

If any agent is using this model (it may have been adopted between June and November), migrate now.

Source: [Model deprecations](https://platform.claude.com/docs/en/about-claude/model-deprecations)

### 1.5 CONFIRMED: claude-opus-4-1 retired August 5, 2026

The June report's deadline has passed. Confirmed retired as of August 5, 2026. If any script missed this migration, it has been returning 404s for four months.

### 1.6 Breaking: sampling parameters removed in API version 2026-10-21

**Status changed from "400 on specific models" (June report) to "API-level removal."**

API version `2026-10-21` removes `temperature`, `top_p`, and `top_k` from the API entirely for all models. Earlier API versions still return 400 errors for these fields on Claude 4.7+ models. The new API version also makes this a universal error.

**For PerFiApp:** Any API client pinned to `api-version: 2026-10-21` or later must have these fields removed from every request. Scan all agent YAML/JSON frontmatter and any API client wrappers. This was flagged in June as a model-level 400 error; it is now an API-contract-level removal.

Source: [Model deprecations — API parameter deprecations](https://platform.claude.com/docs/en/about-claude/model-deprecations) / [Migration guide](https://platform.claude.com/docs/en/api/migration-2026-10-21)

### 1.7 Watch: claude-haiku-4-5-20251001 retirement commitment expired October 15

Anthropic's commitment to not retire `claude-haiku-4-5-20251001` before October 15, 2026 has expired. The model appears still active on the deprecations page, but no new commitment date is stated. If any agent uses this model for routing (researcher, test-engineer in tiered mode), the model could be deprecated with 60 days' notice at any time. Plan a migration path to `claude-haiku-5-5` now.

---

## Track 2 — AI Cost & Token Optimization

### 2.1 Agent SDK billing split — still paused, no new date

**Status unchanged from June 24 report.**

Anthropic paused the Agent SDK billing split on June 15, 2026 (the day it was due to take effect) and has not announced a rescheduled date. Subscription usage limits remain unchanged. Agent SDK, `claude -p`, and third-party app usage still draw from your subscription's limits as before.

Anthropic has committed to advance notice before any future change. No evidence of a fall 2026 rescheduling was found.

**For PerFiApp:** Continue tracking Agent SDK token consumption for future break-even analysis. The CI research runs remain cost-free under a Pro/Max subscription.

Sources: [The New Stack — pause](https://thenewstack.io/anthropic-pauses-claude-agent-sdk-subscription-change/) / [Anthropic support](https://support.claude.com/en/articles/15036540-use-the-claude-agent-sdk-with-your-claude-plan)

### 2.2 Prompt cache reads significantly cheaper on 5.x models

The 5.x model family has differentiated prompt cache read pricing:

- **Fable 5.1 and 5.2**: cache reads at **2.5%** of base input price. For Fable 5.2 at $8/MTok input, cached reads cost $0.20/MTok.
- **Opus 5.5 and Sonnet 5.5**: cache reads at **5%** of base input price. For Opus 5.5 at $4/MTok input, cached reads cost $0.20/MTok.
- **Haiku 5.5**: cache reads at **10%** of base input price (same as 4.x models).

This means the system prompt caching already recommended (5-min TTL) is more valuable at the 5.x tier. For the spec-lead using Fable 5.2 with a large constitution in its system prompt, repeated calls within the cache window cost a fraction of earlier models.

**For PerFiApp:** Priority on ensuring system prompt caching is active for all agents using 5.x models. The spec-lead's constitution (~2K tokens estimated) would cost $0.016/MTok in cached reads on Fable 5.2 — essentially negligible.

Source: [Claude Models overview — pricing footnotes](https://platform.claude.com/docs/en/models/overview)

### 2.3 Batch API: 128K output with standard pricing on 5.x models

5.x models support up to 128K output tokens synchronously. The Batch API still provides 50% input/output discount on 5.x models. For the researcher agent's weekly CI runs, the Batch API remains the right tool for long-output tasks.

---

## Track 3 — Agent Tooling (MCP & Claude Code)

### 3.1 MCP 2026-07-28 shipped — stateless protocol now final

**Status changed from "planned RC" (June 24 report) to "shipped and final."**

The MCP specification update shipped July 28, 2026, on schedule. Key changes:

- **Sessions removed entirely**: the `initialize`/`initialized` handshake and `Mcp-Session-Id` header are gone. Protocol is now fully request/response (stateless). Servers can deploy on serverless and edge infrastructure.
- **New required headers on Streamable HTTP**: `Mcp-Method` and `Mcp-Name` are now required on Streamable HTTP requests (for load balancer routing and audit). Requests missing these headers are rejected.
- **Breaking changes**: the RC description flagged breaking changes. Deprecated features from before the RC remain functional for at least 12 months.
- **Cloudflare blog confirmed**: Cloudflare published a detailed migration guide for their MCP hosting.

**For PerFiApp:** Any custom MCP server design (e.g., a Flinks adapter when CDBA Phase 1 goes live) must be stateless from the start. The June report's recommendation to design stateless now has been validated — servers built stateless for the RC are forward-compatible with the final spec. Any MCP server built before July 28 that relied on `Mcp-Session-Id` needs a migration path.

Sources: [MCP 2026-07-28 blog](https://blog.modelcontextprotocol.io/posts/2026-07-28-release-candidate/) / [Cloudflare MCP v2](https://blog.cloudflare.com/mcp-v2/) / [The Register](https://www.theregister.com/a/5276722)

### 3.2 Claude Code v2.1.333 (November 30, 2026) — 146 versions since June 24

Claude Code has shipped continuously since June. The most actionable changes for PerFiApp since v2.1.187:

**v2.1.332 — Skills from MCP servers (beta, Nov 25)**
MCP servers can now expose "skills" that appear as `server:skill` in the Claude Code `/` command menu. This is a significant new surface for integrating domain-specific tools (e.g., a Flinks adapter skill or a Plaid skill). Marked beta. Also in this release: `PreSkillShellCommand` hook; model defaults updated (Foundry now defaults to `claude-sonnet-5-5`).

**v2.1.333 — REVIEW.md, stop-one-agent control, spend limits (Nov 30)**
`/code-review` now reads a `REVIEW.md` file at the repo root to customize review focus — PerFiApp can add financial-specific review criteria (money precision, bilingual coverage, auth checks). The `spend_limit_reached` error code is now returned in 429 responses (`error.details.error_code`), enabling programmatic spend-limit handling in the researcher's CI loop. OpenTelemetry spans for plugin events are now emitted.

**v2.1.330 — Scheduled tasks up to 30 days (Nov 20)**
`/loop` and recurring tasks now run up to 30 days (up from 7). The weekly researcher CI run fits comfortably.

**v2.1.331 — Code Mode on Bedrock/Google Cloud/Foundry (Nov 23)**
Code Mode (the structured agentic coding mode) is available across cloud providers. `optionalDependencies` for plugins added.

**v2.1.329 — Trust dialog hook disclosure (Nov 19)**
The trust dialog now shows where a folder's hooks are declared — directly relevant to the June report's concern about malicious hooks in `.claude/settings.json`.

**Security changes since v2.1.187:**
- More `rm` commands targeting root/home directories now require approval and are blocked when no one can respond (v2.1.330).
- `PermissionDenied` hook `retry: true` now means retry only if the user asked for that exact call (v2.1.331).
- On Windows, `HKLM` registry policy outranks `managed-settings.json`; a broken registry value stops startup — verify before upgrading Windows environments.
- Gateway startup warns at every start when `access_control.allow_cidrs` is empty.

**CLAUDE_CODE_OAUTH_TOKEN token format update:**
Tokens can now have `oat02-` prefix in addition to `oat01-`. Update log scrubbers and proxy rules to mask both prefix patterns. The full token value must be masked, not just the prefix.

**Fable 5.1 in Claude Code (from Week 36 digest, late August):**
Fable 5.1 became available in Claude Code with its full 1M-token context window.

Sources: [Claude Code changelog](https://code.claude.com/docs/en/changelog) / [Claude Code weekly digest](https://code.claude.com/docs/en/whats-new/index)

### 3.3 Flinks: Still no MCP server

**Status unchanged from June 24 report.**

A June 2026 inquiry into Flinks' MCP status found no official MCP server. As of this report, the apis.io agentic catalog confirms: "MCP Server: no" for Flinks. Flinks' API catalog shows an "Agentic Access" collection (12 operations) but no MCP implementation.

**For PerFiApp:** The recommendation from June stands: direct inquiry to Flinks about their MCP roadmap. Given CDBA Phase 1 is now on a concrete timeline (final regulations expected ~Q4 2026 or early 2027, implementation by ~Q4 2027), Flinks has strong incentive to build an MCP adapter. This conversation should happen now.

Source: [Flinks API catalog](https://apis.io/providers/flinks/)

---

## Track 4 — Agent Quality & Evaluation

### 4.1 DeepEval v4.3.5 and Confident Trace (OTel-first tracing)

**Status: DeepEval adoption recommendation from June stands. New addition: Confident Trace.**

DeepEval has reached at least v4.3.5 (Python 3.10–3.14 support confirmed). The most significant new capability is **Confident Trace**, launched September 11, 2026 as an open-source, OpenTelemetry-first tracing SDK for AI systems. Confident Trace:

- Instruments AI calls with OTel spans automatically
- Integrates with DeepEval's existing metric suite for per-span scoring
- Works alongside the `deepeval inspect` terminal UI from v4.0

**For PerFiApp's test-engineer:** Confident Trace pairs with Claude Code v2.1.333's new OpenTelemetry plugin event spans. The combination enables end-to-end tracing: OTel spans from Claude Code plugin calls + DeepEval metric scores on each span. For debugging financial data workflows (e.g., the implementer's Plaid/Flinks API call sequence), this is a meaningful observability stack.

**For CI integration:** Wire Confident Trace's OTel export to a collector alongside the existing `deepeval test run` integration. The researcher agent's weekly CI run itself is a candidate for tracing.

Sources: [DeepEval changelog 2026](https://deepeval.com/changelog/changelog-2026) / [Confident AI changelog — Sep 11](https://www.confident-ai.com/docs/changelog/2026/9/11)

---

## Track 5 — Toolchain Releases

### 5.1 Spec Kit v1.0.0 — major milestone (August 21, 2026)

**Status changed from v0.11.6 (June 24 report) to v1.0.0+.**

Spec Kit crossed the 1.0 milestone on August 21, 2026, six weeks after the June report's v0.11.6 finding. At least v1.0.6 was available by September 14, 2026 (per third-party guide). Key changes from v0.11.6 to v1.0.0:

- **Semantic versioning guarantee**: 1.0 signals stable CLI and extension API — no more breaking changes within the 1.x line without major version bump.
- **v0.16.4/v0.16.5 releases (Aug 19)** immediately preceded 1.0, suggesting a significant polish pass.
- **1.0.0 release (Aug 21)**: described as the project's one-year anniversary release.

**For PerFiApp:** Upgrade from v0.11.6 to the latest 1.x release. The stable API means the spec-lead agent's `/speckit-specify`, `/speckit-plan`, and `/speckit.converge` commands are now on a stable surface. Use the GitHub releases page for the exact latest tag.

Sources: [Spec Kit GitHub releases](https://github.com/github/spec-kit/releases) / [Spec Kit history page](https://github.github.com/spec-kit/history.html)

### 5.2 APM: at least v0.28.0 (June 2026)

The last confirmed APM release from primary sources is v0.28.0, with the last release tracker entry dated June 4, 2026. No major announcements were found after v0.21.0. Verify the current version at the GitHub releases page before upgrading.

Source: [APM GitHub releases](https://github.com/microsoft/apm/releases) (verify directly)

### 5.3 Expo SDK 58 — iOS 27 + React Native 0.88 (October 15, 2026)

Expo has shipped three SDK releases since June 24:

**SDK 56 (May 21, 2026)**:
- Expo Router overhaul: drops React Navigation and gains new features
- **Expo UI is production-ready** (was experimental). This is the component library for native-looking financial UIs
- React Native 0.85, React 19.2
- Note: Hermes V1 memory regression in SDK 56 affecting `react-native-worklets` and `react-native-reanimated` — fixed in SDK 57

**SDK 57** (small release):
- React Native 0.86 (no breaking changes from 0.85)
- Fixes the Hermes V1 memory regression

**SDK 58 (October 15, 2026)** — current:
- **iOS 27 support** (required for App Store submissions to iOS 27 devices)
- React Native 0.88 (includes 0.87 and 0.88 changes)
- Expo is exploring a new release cadence (may change to twice/year)

**For PerFiApp:** When implementation begins, start on SDK 58. Expo UI being production-ready is relevant to PerFiApp's financial data display components (account balances, transaction lists, charts). The Expo Router overhaul in SDK 56 (now in SDK 58) affects navigation architecture — the architect should use SDK 58's routing model in the technical design.

Sources: [Expo SDK 56 changelog](https://expo.dev/changelog/sdk-56.md) / [Expo SDK 57 changelog](https://expo.dev/changelog/sdk-57.md) / [Expo SDK 58 changelog](https://expo.dev/changelog/sdk-58.md)

---

## Track 6 — AI & Supply-Chain Security

### 6.1 Act: marketplace auto-update default change (November 30, 2026)

As of November 30, 2026 — today — plugin marketplaces listed in Claude Code's managed `extraKnownMarketplaces` setting auto-update by default. Previously, updates required explicit action. This is a supply-chain risk: a compromised marketplace package could now automatically propagate to all developer environments.

**For PerFiApp:** Set `"autoUpdate": false` on all entries in `extraKnownMarketplaces` to maintain explicit change control over plugin updates. This is especially important for a financial app where a malicious plugin update could target payment API credentials or financial data.

Source: [Claude Code changelog v2.1.333](https://code.claude.com/docs/en/changelog)

### 6.2 Act: CLAUDE_CODE_OAUTH_TOKEN log scrubber update

Claude Code v2.1.332 added support for `oat02-` token prefixes alongside the existing `oat01-` prefix. Any log scrubber, proxy rule, or secret scanner that only matches `oat01-` will now miss tokens with the new prefix. The full token value (not just prefix) must be masked.

**For PerFiApp's CI:** Update the GitHub Actions workflow that uses `CLAUDE_CODE_OAUTH_TOKEN` to verify any log-scrubbing or redaction rules cover both prefix patterns.

Source: [Claude Code changelog v2.1.332](https://code.claude.com/docs/en/changelog)

### 6.3 Watch: OSFI July 2026 AI agents bulletin — applies to vendors of regulated institutions

OSFI issued a technology risk bulletin in July 2026: "Generative and Agentic Artificial Intelligence: Implications for Technology, Cyber Security, and Operational Resilience." This applies to federally regulated financial institutions (banks, insurers), not to fintechs directly. However, it creates indirect obligations for PerFiApp:

- If PerFiApp becomes a third-party technology provider to any regulated institution (e.g., through the CDBA accreditation framework), OSFI's B-10 (third-party risk) guideline applies to that relationship.
- The bulletin requires institutions to give each AI agent its own non-human identity, limit it to least-privilege scoped permissions, and use short-lived credentials. PerFiApp's own agent team should model these practices regardless — it is both good security hygiene and signals readiness for regulated institution partnerships.
- Key risk flagged: AI increases concentration risk through reliance on common third-party model providers (Anthropic). This is a supply-chain concentration concern worth noting in architecture documentation.

**For PerFiApp's security-reviewer:** Review the agent team's permission model against the OSFI bulletin's recommendations. Each Claude Code agent should have a scoped tool allowlist and not share credentials across agents.

Sources: [OSFI bulletin (English)](https://www.osfi-bsif.gc.ca/en/risks/technology-cyber-risk-management/technology-risk-bulletin/generative-agentic-artificial-intelligence-implications-technology-cyber-security-operational) / [McCarthy Tetrault analysis](https://www.mccarthy.ca/en/insights/blogs/techlex/managing-the-ai-risks-in-the-financial-sector-osfi-s-bulletin-on-generative-and-agentic-artificial-intelligence)

### 6.4 Still active: MCP server security vetting requirements from June

The two items added to the MCP vetting checklist in June remain valid:
1. Does the server have authentication? (CVE-2026-32211 root cause — Azure MCP shipped without auth)
2. Does the server pass tool output through unsanitized `exec()` calls? (OX Security RCE root cause)

The MCP 2026-07-28 stateless spec does not add built-in authentication — each server still must implement its own. The vetting requirement stands.

---

## Track 7 — Fintech Domain & Canadian Compliance

### 7.1 LAUNCHED: Canada Real-Time Rail — November 9, 2026

**Status changed from "targeting Q4 2026" (June 24 report) to "live."**

Payments Canada launched the Real-Time Rail on November 9, 2026 — Q4 2026, as anticipated. The RTR delivers:
- Instant, irrevocable payments
- 24/7 availability
- ISO 20022 data-rich messaging
- Mandatory centralized fraud services at launch (Canada is reportedly the first G7 nation to include this)

Launch is phased: 8 initial participants, with all participants onboarded by 2027.

**For PerFiApp:** RTR is the prerequisite for Phase 2 write-access open banking (payment initiation). The architecture design for PerFiApp's Pay & Payment Optimization and Cash Safety modules should now begin actively — the infrastructure is live. Universal participant access in 2027 aligns with CDBA Phase 2's mid-2027 target.

Sources: [IBTimes — RTR launch](https://www.ibtimes.co.uk/canada-real-time-rail-instant-payments-launch-1831406) / [Payments Canada RTR page](https://www.payments.ca/canadas-future-real-time)

### 7.2 CDBA: Draft regulations published, final regulations pending

**Status changed from "timeline slipping" (June 24 report) to "draft regulations in force, final TBD."**

Significant progress since June:

- **June 27, 2026**: Finance Canada published the proposed Consumer-Driven Banking Regulations in Canada Gazette, Part I.
- **August 26, 2026**: 60-day consultation closed.
- **Final regulations**: Not yet published in Canada Gazette, Part II as of this report (December 1, 2026). Once published, full implementation is due within one year — meaning Phase 1 (read access) could go live as early as Q4 2027.

**Key technical requirements from the draft regulations:**
- API availability: **99.5% per month**, excluding planned outages
- Minimum consumer data: **24 months** of transaction history on request
- Accreditation fee: **$2,500** one-time (four pathways; banks mandated to participate skip accreditation)
- Requirements for fintech accreditation: place of business in Canada; insurance covering open banking risks; integrity policy for key personnel

**Screen scraping prohibition:** Bill C-15 (Royal Assent March 26, 2026) includes a prohibition on screen scraping under the CDBA. The provision is enacted in law. Whether it is currently in force or only triggers when the full regulations are live requires legal review — but the trajectory is clear: screen scraping is on a legally prohibited path regardless of timing. **PerFiApp and its data providers (Flinks) must transition to OAuth-based API access.**

Sources: [Canada Gazette Part I — draft regulations](https://gazette.gc.ca/rp-pr/p1/2026/2026-06-27/html/reg3-eng.html) / [DLA Piper analysis](https://www.dlapiper.com/en/insights/publications/2026/08/preparing-for-open-banking-key-takeaways-from-canadas-draft-consumer-driven-banking-regulations) / [Finance Canada press release](https://www.canada.ca/en/department-finance/news/2026/06/government-pre-publishes-regulations-to-prevent-fraud-and-facilitate-the-next-phase-of-consumer-driven-banking.html)

### 7.3 URGENT: Canadian banks blocking AI agents from banking data

In late October 2026, Canada's major banks began blocking third-party AI agents from accessing banking systems:

- **RBC**: blocking third-party personal AI agents from all authenticated digital properties, including online banking
- **TD**: blocking all third-party personal AI agents from direct access to banking information wherever authentication is required
- **BMO**: does not permit AI agents to access its digital properties or execute transactions
- **Scotiabank**: limiting third-party AI agents while monitoring concerns
- **CIBC**: does not support personal AI agents directly opening or accessing accounts
- **National Bank**: monitoring consumer AI agent developments (most open stance)

OSFI's July 2026 AI agents bulletin (Track 6.3) is cited as background for the banks' positions. The moves follow reports of unauthorized agent activity at some US banks.

**For PerFiApp — architectural impact:**

1. **Aggregation layer design**: The current aggregation approach (via Flinks) relies on Flinks' connections to bank APIs or legacy credential-based access. The bank AI-agent blocks, combined with the CDBA screen-scraping prohibition, mean the only sustainable path is CDBA-mandated bank APIs (Phase 1 OAuth). This confirms the architect's June recommendation to design OAuth-only.

2. **Timing gap**: CDBA Phase 1 is not live yet. Banks are blocking AI agents now. Flinks has OAuth-based live programs with National Bank, EQ Bank, and FirstOntario — these are the banks to target first for PerFiApp's data layer.

3. **User consent flow design**: The CDBA framework requires explicit user consent for each data-sharing relationship. Wealthsimple's Penny (Track 8.1) uses a model where "each order needs user approval." PerFiApp's consent UX must be designed to meet CDBA requirements from the first implementation.

4. **Agent architecture boundary**: PerFiApp's internal agent team (implementer, test-engineer, etc.) must not have direct access to real user banking credentials. The architecture must maintain a strict separation between the development agent team and any production data access layer.

Sources: [BNN Bloomberg — banks blocking agents](https://www.bnnbloomberg.ca/business/artificial-intelligence/2026/10/28/some-canadian-banks-blocking-personal-ai-agents-amid-security-concerns/) / [The Logic — RBC blocks](https://thelogic.co/briefing/rbc-blocks-third-party-ai-agents-from-accessing-systems-over-unacceptable-customer-risk/) / [MoneySense](https://www.moneysense.ca/?p=377865)

### 7.4 Quebec Law 25 — fully in force, federal reform pending

Quebec's Law 25 (Act 25) is fully in force across all three phases as of September 2024. No new phase implementations occurred in the June–December 2026 period.

Federal PIPEDA reform (the proposed Consumer Privacy Protection Act / PPCDA) was expected in spring 2026. No bill confirmed passed as of this report. PIPEDA continues to govern cross-border and interprovincial commercial transfers; Quebec Law 25 governs intra-provincial processing for Quebec businesses.

**For PerFiApp:** Law 25 is the stricter of the two regimes: opt-in consent required for non-essential cookies/tracking; breach notice trigger is "risk of serious injury" (lower threshold than PIPEDA's "real risk of significant harm"). Since PerFiApp targets Canada-wide users including Quebec, Law 25's stricter standard is the design floor.

Sources: [IAPP — 2026 federal reform prospects](https://iapp.org/news/a/what-2026-may-bring-for-canadas-privacy-reform-efforts) / [Bennett Jones — Law 25 comparison](https://www.bennettjones.com/Insights/Blogs/2026/07/A-Comparison-of-the-PPCDA-PIPEDA-Quebecs-Privacy-Act-and-PIPA)

---

## Track 8 — Competitive & Product Intel

### 8.1 Act: Wealthsimple launches Penny + Claude/ChatGPT account connections

**Status changed from "not monitored in June report" to "direct competitive threat."**

On November 5, 2026, Wealthsimple announced "Penny" — an AI banking assistant — alongside 11 other product releases. This is the most significant competitive development since the June report:

**What Penny does:**
- Initiates e-transfers, bill payments, wire transfers, and securities trades
- Flags duplicate credit card charges
- Operates inside Wealthsimple (no open internet access)
- **Requires user sign-off on every action** — Penny cannot act unilaterally

**ChatGPT and Claude account connections (early 2027):**
Wealthsimple announced it will allow users to connect their Wealthsimple accounts to ChatGPT and Claude, with users controlling how much access each assistant gets and approving each action. This is a direct "AI coaching on your own financial data" feature — the core of PerFiApp's planned offering — but built by the leading Canadian fintech at $13.8B valuation.

**Other November 5 announcements:** Canadian-dollar stablecoin; Wealthsimple Pay (instant transfers up to $100,000); advanced trading platform; rebuilt mobile app.

**For PerFiApp — spec-lead must assess:**

1. Wealthsimple's Penny covers AI-driven financial action plus Claude/ChatGPT integration. PerFiApp's differentiation must be clearly articulated: bilingual (FR-CA first-class, not just translated), Canada-native data sources (not Plaid-first), deeper credit coaching + rewards optimization, and full module breadth (Due-Date Coach, Rewards & Loyalty, Cash Advance Lite). Wealthsimple's focus is wealth management + trading; PerFiApp's is everyday financial health.

2. The consent model Wealthsimple is using (user approves each action, scoped access per assistant) is likely to become the industry standard under CDBA. PerFiApp should adopt the same pattern from day one.

3. PerFiApp's French-Canadian depth is now a sharper differentiator — Wealthsimple's bilingual support exists but is not its primary focus.

Sources: [BNN Bloomberg — Penny launch](https://www.bnnbloomberg.ca/business/artificial-intelligence/2026/11/05/wealthsimple-launches-ai-banking-assistant-that-can-help-move-place-trades/) / [Advisor.ca — Claude connection](https://www.advisor.ca/industry-news/industry/wealthsimple-embraces-ai-with-new-chatbot-connections-to-chatgpt-and-claude/) / [MoneySense](https://www.moneysense.ca/news/wealthsimple-launches-ai-banking-assistant-that-can-help-move-money-place-trades/)

### 8.2 KOHO banking license — still pursuing, no approval confirmed

**Status unchanged from June 24 report: pursuing, not yet approved.**

As of the latest available coverage (mid-to-late 2026), KOHO has not received final OSFI/ministerial approval for its Schedule 1 bank licence. The June 2026 raise ($130M at $1.33B) was described by the CEO as "imminent" but no approval announcement was found through December 2026 searches.

Notably, OSFI introduced a **Targeted Fast-Track Framework** for fintech bank licence applications in June 2026, which could accelerate KOHO's application.

**For PerFiApp:** KOHO without a banking licence is a prepaid card + budgeting product. If KOHO receives its licence, it becomes a full-stack competitor with CDIC deposit insurance, broader product scope, and 2.5M existing Canadian users. Monitor OSFI's public registry for a KOHO approval notice.

Sources: [BNN Bloomberg — KOHO raise](https://www.bnnbloomberg.ca/press-releases/2026/06/11/koho-raises-130-million-at-133b-valuation-to-fund-growth-and-continue-pursuit-of-bank-license/) / [Betakit — CEO comments](https://betakit.com/koho-on-the-verge-of-securing-a-banking-licence-and-months-from-launching-telco-product-ceo-says/)

### 8.3 Neo Financial — Interac direct participant, layoffs, valuation down

Neo Financial joined Interac e-Transfer as a direct participant in April 2026 (fourth fintech after Wealthsimple, KOHO, and one other). This is positive for Neo's payments capability. However:
- September 2026: Neo cut 102 jobs (~10% of workforce) to simplify operations
- Multiple sources note Neo's valuation has declined from earlier highs despite $68.5M raised in February 2026

**For PerFiApp:** Neo's product focus remains credit cards + chequing + savings + mortgages — adjacent to but not directly competing with PerFiApp's coaching and aggregation focus. The layoffs and valuation decline suggest execution challenges despite product breadth.

Sources: [Betakit — Neo Interac](https://betakit.com/neo-financial-becomes-second-fintech-to-join-interac-payment-system/) / [Fintech.ca — Neo news](https://www.fintech.ca/tag/neo-financial/)

### 8.4 Brim Financial — $85M for US expansion

Brim closed an $85M deal to fund US expansion alongside a Mastercard partnership for North American growth. Brim is a co-branded credit card infrastructure play (B2B). Not a direct consumer competitor to PerFiApp.

---

## Recommended Next Steps

### Immediate (this week)

1. **Check for `claude-sonnet-4-5` traffic in Claude Console.** Export Usage CSV from Console and filter for `claude-sonnet-4-5-20250929` or `claude-sonnet-4-5`. Any hits mean broken calls today. Replace with `claude-sonnet-5-5`.

2. **Audit for `claude-opus-4-5` usage.** Same process. Retirement is January 22, 2027 — 52 days. Migrate to `claude-opus-5-5` now to avoid a scramble in January.

3. **Verify no API calls set `temperature`, `top_p`, or `top_k`.** This is now a universal API-level removal in version `2026-10-21`. Grep all agent YAML frontmatter, settings files, and API client wrappers. Omit these fields entirely across the board.

4. **Set `autoUpdate: false` on `extraKnownMarketplaces` in Claude Code settings.** The marketplace auto-update default changed November 30. Opt out to maintain explicit change control over plugin updates — required for a financial app environment.

5. **Update log scrubbers to mask `oat02-` token prefix** (and full token value) in addition to `oat01-`. Update GitHub Actions workflows and any proxy rules.

### Short-term (this sprint)

6. **Migrate agent model configurations to 5.x family.** Upgrade the agent team's model assignments per the routing table in Track 1.2: Fable 5.2 for spec-lead/architect, Opus 5.5 for implementer/researcher, Sonnet 5.5 for code-reviewer/security-reviewer/test-engineer/debugger, Haiku 5.5 for classification/routing tasks.

7. **Upgrade Spec Kit to current 1.x release** (from v0.11.6). The 1.0 milestone brings stable CLI and extension API. Install the latest 1.x tag from the GitHub releases page.

8. **Begin CDBA accreditation preparation work.** Engage legal counsel on the screen-scraping prohibition in Bill C-15 and confirm whether Flinks' current data access methods are legally compliant during the transition period. Begin the accreditation documentation process ($2,500 fee, Canada place of business, insurance, integrity policy). Do not wait for final regulations — the accreditation pathway is defined in the draft.

9. **Adopt REVIEW.md for `/code-review`.** Create a `REVIEW.md` at the repo root that directs the code-reviewer and security-reviewer agents to check: money precision (integer cents, never floats), bilingual coverage (all user-facing strings have EN/FR keys), auth boundaries (no agent credential access to production systems), and CDBA consent flow requirements. This is a one-file addition with immediate ongoing value.

10. **Target National Bank / EQ Bank / FirstOntario for initial aggregation integration.** These three banks have live Flinks OAuth programs today, pre-CDBA. They are the only banks not fully blocking AI-agent-based data access right now. Design the first Phase 1 integrations around these three before CDBA mandates the other Big 5.

### Medium-term (next 4–6 weeks)

11. **Begin RTR architecture design for Phase 2.** RTR is live as of November 9. The architect should produce a technical design document for PerFiApp's payment initiation layer: RTR transaction model, ISO 20022 message structure, payment confirmation UX, and the user consent flow for payment initiation under CDBA Phase 2.

12. **Upgrade to Expo SDK 58** when implementation begins. iOS 27 support, React Native 0.88, production-ready Expo UI. Align the initial mobile app scaffold with SDK 58's Expo Router model (which dropped React Navigation in SDK 56).

13. **Evaluate MCP skills (beta, Claude Code v2.1.332) for the PerFiApp agent workflow.** The new `server:skill` surface in the `/` menu enables domain-specific tool exposure. When a Flinks or Plaid MCP adapter is built (or if Flinks builds one), its skills could appear directly in the spec-lead and implementer agents' command palette. Begin the evaluation with a simple internal MCP server.

14. **Add Confident Trace to the test-engineer's evaluation stack.** Wire it alongside `deepeval test run` for OTel-based per-span scoring. Prioritize tracing the implementer agent's future Flinks/Plaid data-fetch call sequences — these are the highest-risk paths for data leakage or precision errors.

15. **Update PDR competitive positioning narrative.** Wealthsimple's Penny + Claude/ChatGPT account connections, launching in early 2027, is a direct overlap with PerFiApp's planned AI coaching module. The spec-lead should update `docs/PDR_PerFiApp.md`'s competitor analysis and sharpen PerFiApp's differentiation: bilingual-first (FR-CA depth), everyday financial health (not wealth management), CDBA-compliant from day one, and full module breadth (rewards, credit, cash advance, due-date coaching) beyond what Wealthsimple covers.

---

*Report generated 2026-12-01. Findings verified against primary sources where available. Delta report vs 2026-06-24 — prior findings not repeated unless status changed. Fable 5 export control, RTR launch, CDBA progress, model deprecations, and Claude Code changelog verified against official Anthropic documentation and credible secondary sources. KOHO banking license status and CDBA final regulations publication date could not be confirmed through December 2026 primary sources — treat as "still pending" with the caveat that updates may exist beyond search coverage.*

Sources consulted:
- [Claude Models overview](https://platform.claude.com/docs/en/models/overview)
- [Model deprecations](https://platform.claude.com/docs/en/about-claude/model-deprecations)
- [Claude Code changelog](https://code.claude.com/docs/en/changelog)
- [MCP 2026-07-28 blog](https://blog.modelcontextprotocol.io/posts/2026-07-28-release-candidate/)
- [Cloudflare MCP v2](https://blog.cloudflare.com/mcp-v2/)
- [Canada Gazette Part I — draft CDBA Regulations](https://gazette.gc.ca/rp-pr/p1/2026/2026-06-27/html/reg3-eng.html)
- [Finance Canada — CDBA regulations pre-publication](https://www.canada.ca/en/department-finance/news/2026/06/government-pre-publishes-regulations-to-prevent-fraud-and-facilitate-the-next-phase-of-consumer-driven-banking.html)
- [DLA Piper — CDBA draft regulations analysis](https://www.dlapiper.com/en/insights/publications/2026/08/preparing-for-open-banking-key-takeaways-from-canadas-draft-consumer-driven-banking-regulations)
- [Payments Canada RTR](https://www.payments.ca/canadas-future-real-time)
- [OSFI AI agents bulletin](https://www.osfi-bsif.gc.ca/en/risks/technology-cyber-risk-management/technology-risk-bulletin/generative-agentic-artificial-intelligence-implications-technology-cyber-security-operational)
- [BNN Bloomberg — Canadian banks blocking AI agents](https://www.bnnbloomberg.ca/business/artificial-intelligence/2026/10/28/some-canadian-banks-blocking-personal-ai-agents-amid-security-concerns/)
- [BNN Bloomberg — Wealthsimple Penny launch](https://www.bnnbloomberg.ca/business/artificial-intelligence/2026/11/05/wealthsimple-launches-ai-banking-assistant-that-can-help-move-place-trades/)
- [Advisor.ca — Wealthsimple Claude/ChatGPT connections](https://www.advisor.ca/industry-news/industry/wealthsimple-embraces-ai-with-new-chatbot-connections-to-chatgpt-and-claude/)
- [Expo SDK 58 changelog](https://expo.dev/changelog/sdk-58.md)
- [Spec Kit GitHub releases](https://github.com/github/spec-kit/releases)
- [DeepEval changelog 2026](https://deepeval.com/changelog/changelog-2026)
- [Confident AI changelog — Sep 11](https://www.confident-ai.com/docs/changelog/2026/9/11)
- [Axios — Fable 5 restrictions lifted](https://www.axios.com/2026/06/30/trump-anthropic-ai-model-fable-restrictions)
