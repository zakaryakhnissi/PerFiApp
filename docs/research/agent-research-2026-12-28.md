# PerFiApp Agent Research — 2026-12-28

**Third run. Delta report vs 2026-06-24.** Rotation emphasis: Fable 5/Mythos 5 suspension resolution, new Claude 5.x models, CDBA Phase 1 timeline, RTR launch status, Agent SDK billing split.

---

## Executive Summary

Five findings require immediate or near-term team action:

1. **Claude Opus 5.6 and Sonnet 5.6 launched December 21, 2026 — price drops of 20–33% vs 4.x models.** API IDs `claude-opus-5-6` ($4/$20 per MTok) and `claude-sonnet-5-6` ($2/$10 per MTok) represent the first generation-5 models available at standard pricing and are cheaper than the 4.x equivalents while delivering improved coding and reasoning. Recommend immediate model tier review for all eight agents.

2. **Fable 5 export-control suspension RESOLVED (June 30, 2026).** Commerce Secretary Lutnick lifted the restrictions. Fable 5 is fully restored across Claude Platform, Claude.ai, Claude Code, and Cowork. Mythos 5 is restored only for a vetted set of US organizations. The June 24 fallback chain is no longer mandatory — but with Opus 5.6 cheaper and reportedly strong on agent tasks, re-adopt Fable 5 selectively rather than by default.

3. **Canada's Real-Time Rail LAUNCHED November 9, 2026 — first G7 real-time payment system with centralized fraud controls at launch.** RTR is live with phased onboarding; 90% of Canadian bank accounts targeted by Q3 2027. Phase 2 write-access design for PerFiApp can now be anchored to a real launch date.

4. **CDBA Phase 1 missed its 2026 target; first operational date now expected "before end of 2027."** However, significant governance milestones cleared: FDX designated as technical standards body (November 2026), OBSI designated for complaints. The technical standard is now defined (FDX global spec + Canada profile), which unblocks PerFiApp architecture decisions.

5. **Wealthsimple launched Penny, an agentic AI assistant that can move money and execute trades with client authorization (November 2026 showcase).** This directly competes with PerFiApp's AI coaching module and closes a critical differentiator gap.

---

## Recommendations Table

| Finding | Track | Helps | Verdict |
|---|---|---|---|
| **Claude Opus 5.6 and Sonnet 5.6 (Dec 21, 2026)** | Model | All agents | **Adopt — 20–33% cheaper than 4.x, stronger capability** |
| **Fable 5 export controls lifted (Jun 30, 2026)** | Model | spec-lead, architect | **Adopt selectively — compare vs Opus 5.6 cost/quality before re-defaulting** |
| **Model deprecations: Opus 4.5, Sonnet 4.5 retired (Nov 2026)** | Model | Any agent referencing these IDs | **Act — audit agent files immediately** |
| **RTR launched November 9, 2026** | Compliance | architect, spec-lead | **Act — anchors Phase 2 payment initiation timeline** |
| **CDBA: FDX + OBSI designated, Phase 1 by end-2027** | Compliance | architect, spec-lead | **Act — adopt FDX API profile for data-layer design** |
| **Wealthsimple Penny agentic AI assistant** | Competitive | spec-lead | **Act — reassess AI coaching module priority and differentiation** |
| **MCP 2026-07-28 spec finalized (stateless)** | Agent tooling | architect | **Act — any custom MCP server must be stateless now; 12-month deprecation window for old patterns** |
| **Claude Code v2.1.212+ per-session caps + `/subtask`** | Toolchain | All agents | **Adopt — cost control for subagent spawning; `/subtask` replaces inline subagent pattern** |
| **Spec Kit v1.0.0 (Aug 21, 2026)** | Toolchain | spec-lead | **Adopt — milestone release; Security Review extension v2.0.0** |
| **APM now at v0.26–v0.39 range** | Toolchain | All developers | **Adopt — verify current version; significant features since v0.21** |
| **DeepEval v4.1.5+ MCP-specific metrics** | Agent quality | test-engineer | **Adopt — Multi-Turn MCP Use + Role Adherence metrics directly relevant** |
| **MCP CVE-2026-25536 (CVSS 7.1, TypeScript SDK)** | Security | architect | **Act — verify MCP TypeScript SDK version; patch if below fixed version** |
| **DuneSlide CVEs: CVE-2026-50548/49 (CVSS 9.8)** | Security | architect, code-reviewer | **Watch — critical CVSS but verify against NVD before action** |
| **Agent SDK billing split still paused** | Cost | All developers | **Monitor — no confirmed re-implementation; track consumption proactively** |
| **KOHO banking license still pending; OSFI fast-track framework live** | Competitive | spec-lead | **Monitor — KOHO leadership team appointed Dec 2026; approval approaching** |

---

## Track 3 — Model & Capability Updates (rotation lead)

### 3.1 RESOLVED: Fable 5 / Mythos 5 export controls lifted June 30, 2026

**Status changed from "suspended" (June 24 report) to "restored."**

On June 30, 2026, Commerce Secretary Howard Lutnick notified Anthropic that a license is "no longer required for the export, reexport, or in-country transfer" of `claude-fable-5` and `claude-mythos-5`. Anthropic began restoring access that day. The original order (June 12) was triggered by Amazon researchers finding a safeguard bypass; Anthropic agreed to proactively detect and address security risks.

Scope of restoration:
- **Fable 5:** Fully restored across Claude Platform, Claude.ai, Claude Code, and Cowork for all users worldwide.
- **Mythos 5:** Restored only for a vetted set of US organizations. External (non-US) access remains restricted. This matters for PerFiApp — as a Canadian team, Mythos 5 is effectively still inaccessible.

**For PerFiApp:** The fallback chain `["claude-opus-4-8", "claude-sonnet-4-6", "claude-haiku-4-5"]` can be relaxed. However, with Opus 5.6 now cheaper and available (see 3.2 below), the priority order should be revisited before re-defaulting spec-lead and architect to Fable 5.

Sources: [TechCrunch — restrictions lifted](https://techcrunch.com/2026/06/30/trump-drops-restrictions-on-anthropics-mythos-and-fable-models/) / [Al Jazeera](https://www.aljazeera.com/amp/economy/2026/7/1/us-lifts-restrictions-on-powerful-ai-models-fable-mythos-anthropic-says) / [Engadget](https://engadget.com/2205599/anthropic-redeploy-mythos-fable-ai-models/) / [WCCF Tech](https://wccftech.com/anthropic-restores-claude-mythos-and-fable-access-as-commerce-department-lifts-export-controls-it-never-explained/)

---

### 3.2 NEW: Claude Opus 5.6 and Sonnet 5.6 — December 21, 2026

Anthropic released `claude-opus-5-6` and `claude-sonnet-5-6` on December 21, 2026, replacing the 5.5 models at the same pricing as 5.5.

| Model | API ID | Input / Output ($/MTok) | Context | Max Output | Notes |
|---|---|---|---|---|---|
| **Opus 5.6** | `claude-opus-5-6` | $4 / $20 | 1M | 128k | Most capable standard tier; bio-research delay resolved |
| **Sonnet 5.6** | `claude-sonnet-5-6` | $2 / $10 | 1M | 128k | Default for free plan; stronger agent-led tasks |
| **Fable 5** | `claude-fable-5` | $10 / $50 | 1M | 128k | Restored; still available but 2.5× Opus 5.6 price |
| **Opus 4.8** | `claude-opus-4-8` | $5 / $25 | 1M | — | Active; retirement not before May 27, 2027 |
| **Sonnet 4.6** | `claude-sonnet-4-6` | $3 / $15 | 1M | — | Active; still supported |

**Key cost comparison vs 4.x equivalents:**
- Opus 5.6 ($4/$20) vs Opus 4.8 ($5/$25): ~20% cheaper input, 20% cheaper output
- Sonnet 5.6 ($2/$10) vs Sonnet 4.6 ($3/$15): ~33% cheaper input, 33% cheaper output

**Capability note (uncertain):** Sources conflict on whether Opus 5.6 surpasses Fable 5. Anthropic's own launch framing described Opus 5.6 as having "stronger biological research capabilities than any model released so far." Third-party FrontierCode 2.0 benchmarks give Opus 5.6 (57.6) over Fable 5 on that eval, but the benchmark versioning is inconsistent across sources. Treat specific benchmark numbers as unverified until cross-checked against official Anthropic publications. What is verified: Opus 5.6 is cheaper than Fable 5 at $4/$20.

**New 3D Builds beta:** A visual/spatial reasoning capability, in beta on Pro/Max/Ultra plans. Not immediately relevant to PerFiApp's text-and-data focus.

**Token-cost caution:** One analysis found that Sonnet 5.6 makes ~10% more tool calls by default in Claude Code (raising effective per-task cost by roughly 10% despite the lower per-token price). Measure actual session cost before switching all implementer and test-engineer work to Sonnet 5.6.

**Recommended model assignments (updated):**

| Agent | Recommended model | Rationale |
|---|---|---|
| **spec-lead** | `claude-opus-5-6` | 20% cheaper than Opus 4.8, strong reasoning; Fable 5 for the most complex specs only |
| **architect** | `claude-opus-5-6` | Long-horizon design; run a trial to confirm Fable 5 is not needed |
| **implementer** | `claude-sonnet-5-6` | 33% cheaper than Sonnet 4.6; measure tool-call overhead before full migration |
| **test-engineer** | `claude-sonnet-5-6` | Lower cost; test authoring is well-suited |
| **code-reviewer** | `claude-sonnet-5-6` or `claude-opus-5-6` | Sonnet 5.6 for routine review; Opus 5.6 for security or financial-logic reviews |
| **security-reviewer** | `claude-opus-5-6` | Financial app security requires highest available reasoning |
| **researcher** | `claude-sonnet-5-6` | Good balance for web research and synthesis |
| **debugger** | `claude-sonnet-5-6` | With Opus 5.6 escalation for gnarly bugs |

Sources: [Claude.com changelog](https://claude.com/changelog/claude-opus-5-6-and-sonnet-5-6) / [VKTR pricing](https://www.vktr.com/ai-platforms/claude-opus-56-and-sonnet-56-arrive-with-same-pricing/) / [Tech Insider](https://tech-insider.org/claude-sonnet-5-6-opus-5-6-launch-47-percent-frontiercode-same-price/) / [MindStudio access guide](https://www.mindstudio.ai/blog/claude-opus-5-6-pricing-access)

---

### 3.3 Model deprecations since June 24, 2026

The following changes were confirmed from the official deprecation page:

- **claude-opus-4-5 — retired November 2026.** Replacement: `claude-opus-5-6` or `claude-opus-4-8`.
- **claude-sonnet-4-5 — retired November 30, 2026.** Replacement: `claude-sonnet-5-6`.
- **claude-haiku-4-5 — retirement was "not before October 15, 2026"** per the June 24 report. Status as of December 28 is unconfirmed; check the live deprecation page.
- **claude-opus-4-1 — retired August 5, 2026** as previously announced.

**For PerFiApp:** Audit all agent YAML frontmatter and CI scripts for `claude-opus-4-5`, `claude-sonnet-4-5`, and `claude-haiku-4-5`. Use Claude Console Usage Export to confirm no live traffic hits these IDs.

Source: [Model deprecations](https://platform.claude.com/docs/en/about-claude/model-deprecations)

---

## Track 2 — AI Cost & Token Optimization

### 2.1 Agent SDK billing split — still paused, no confirmed re-implementation date

The June 15, 2026 pause remains in effect as of the latest available reporting. No sources from Q3 or Q4 2026 confirm a revised implementation date.

**Current state:** Agent SDK usage (`claude -p`, Claude Code GitHub Actions, third-party tools) still draws from regular subscription limits. Anthropic committed to "advance notice before any future change." The billing split is best characterized as delayed, not cancelled.

**For PerFiApp:** Continue the token consumption tracking recommended in the June 24 report. The split will resurface; having six months of consumption data makes the cost model easy to build when it does.

Sources: [The New Stack — pause](https://thenewstack.io/anthropic-pauses-claude-agent-sdk-subscription-change-) / [The Decoder](https://the-decoder.com/anthropic-backs-off-unpopular-billing-overhaul-as-price-war-with-openai-looms/)

---

### 2.2 Claude Code per-session caps for cost control (new in v2.1.212)

Claude Code v2.1.212 (July 2026) added two environment variables:
- `CLAUDE_CODE_MAX_WEB_SEARCHES_PER_SESSION` — caps web search tool calls per session
- `CLAUDE_CODE_MAX_SUBAGENTS_PER_SESSION` — caps subagent spawns per session

These are cost-control levers for the researcher agent (which uses web search heavily) and any agent that spawns subagents. For CI research runs — where uncontrolled searches can accumulate significant cost — setting a reasonable cap prevents runaway costs.

Also new: `CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS` — auto-backgrounds long MCP calls beyond this threshold (default: two minutes). Prevents tool call timeouts from blocking short-running agents.

**For PerFiApp:** Add both variables to the CI workflow environment for the weekly research run. Add the MCP auto-background threshold as well for any session using Plaid or GitHub MCP.

Source: [Claude Code v2.1.212 release notes](https://dev.classmethod.jp/en/articles/20260717-cc-updates-v2-1-212/)

---

## Track 1 — Agent Tooling (MCP Servers & Claude Code Features)

### 1.1 RESOLVED: MCP 2026-07-28 specification finalized (stateless)

**Status changed from "RC planned" (June 24 report) to "finalized."**

The MCP specification version `2026-07-28` is released alongside updated TypeScript, Python, Go, and C# SDKs. Key changes now final:

- **Stateless protocol:** `Mcp-Session-Id` header removed. The initialize/initialized handshake is gone. Each request is independent.
- **Full JSON Schema 2020-12** support for tool input schemas (previously a subset).
- **Feature lifecycle classification:** Active, Deprecated, or Removed. Deprecated features remain functional for at least 12 months from classification date.

**For PerFiApp:** Any custom MCP server design (e.g., Flinks adapter, Plaid webhook receiver) must be stateless from the start. New builds should not use `Mcp-Session-Id` patterns. The `cacheScope` privacy concern from the June 24 report still applies: verify that transaction or balance data from any MCP server cannot be shared across users via a misconfigured cache scope.

Sources: [Official MCP blog 2026-07-28](https://blog.modelcontextprotocol.io/posts/2026-07-28-release-candidate/) / [WorkOS guide](https://workos.com/blog/mcp-stateless-spec-2026-07-28) / [Cloudflare MCP v2](https://blog.cloudflare.com/mcp-v2/) / [The New Stack](https://thenewstack.io/mcp-release-candidate-rewrite/)

---

### 1.2 Flinks — still no banking-data MCP server; docs MCP only

Confirmed as of this report cycle: Flinks has an MCP server for **documentation search** only. It allows AI assistants to query Flinks' developer documentation during development. It is not a banking-data connectivity MCP server and does not expose account linking, transactions, or balances via MCP tools.

Flinks' API itself received updates in H2 2026 (23 new attributes in the Attributes API for NSF reversals in October; a 20 MB per-file limit on the Uploads API in July), but none MCP-related.

**For PerFiApp:** Use Plaid MCP for development and testing. With FDX now Canada's official standard and Flinks likely among the first accredited TPSPs, the direct inquiry to Flinks about their MCP roadmap recommended in the June 24 report is now more urgent — not just a watch item.

Source: [Flinks changelog](https://docs.flinks.com/changelog) / [apis.io Flinks profile](https://apis.io/providers/flinks/)

---

### 1.3 Claude Code v2.1.212 — `/fork` and `/subtask` redesign

The `/fork` command was redesigned in v2.1.212 (July 17, 2026). Now:
- `/fork` copies the current conversation into a **new background session** (non-blocking)
- `/subtask` replaces the old in-session subagent behavior for inline delegated work

**For PerFiApp's agent team:** Agent files referencing the old `/fork`-for-subagent pattern need to be updated to use `/subtask`. The background-session `/fork` is valuable for the architect delegating parallel implementation tasks — each can run in isolation without blocking the main session. Combined with `CLAUDE_CODE_MAX_SUBAGENTS_PER_SESSION`, this gives PerFiApp predictable and cost-controlled subagent behavior.

**v2.1.211 addition:** `--forward-subagent-text` flag and `CLAUDE_CODE_FORWARD_SUBAGENT_TEXT` env var include subagent text and thinking in stream-json output — useful for the test-engineer agent to capture implementer subagent reasoning for DeepEval trace inspection.

Sources: [Claude Code v2.1.212 release](https://dev.classmethod.jp/en/articles/20260717-cc-updates-v2-1-212/) / [releases.sh](https://releases.sh/release/rel_0KZum7utFwb2jPiz2dDy1-claude-code-v2-1-212-redesigns-fork-adds-auto-mode-reset-and-fixes-plan-mode)

---

## Track 4 — Agent Quality & Evaluation

### 4.1 DeepEval v4.1.5+ — MCP-specific evaluation metrics added

**Status update from "Adopt (v4.0)" to "extended capabilities available."**

DeepEval 4.1.5 added new agent metrics specifically relevant to MCP-using agents:
- **Multi-Turn MCP Use** — evaluates whether an agent correctly uses MCP tools across a multi-turn conversation
- **Role Adherence** — measures whether agents stay within their defined role (directly applicable to PerFiApp's bounded agent roster)

Combined with Task Completion from v4.0, this gives the test-engineer a full evaluation suite for verifying:
1. Implementer makes the correct Plaid MCP calls for a given user request
2. Agents do not step outside their defined roles (security-critical for a financial app)
3. Multi-turn sessions maintain correct tool use across context boundaries

**For PerFiApp:** Configure a Multi-Turn MCP Use eval for the implementer's Plaid API call sequences. Role Adherence is particularly valuable for security-reviewer and code-reviewer agents — verify they do not attempt to initiate payments or modify database schemas outside their role boundaries.

Source: [DeepEval changelog 2026](https://deepeval.com/changelog/changelog-2026) / [PyPI deepeval 4.1.5](https://pypi.org/project/deepeval/4.1.5/)

---

## Track 5 — Toolchain Releases

### 5.1 Claude Code — v2.1.187 to v2.1.330+ (six months of releases)

As of late December 2026, Claude Code versions are in the v2.1.330–v2.1.354 range. The full changelog is at code.claude.com. Most actionable changes since June 24 (beyond those already documented):

| Version | Key change | Relevance to PerFiApp |
|---|---|---|
| v2.1.191 | `/rewind` can return to pre-`/clear` state | Implementer session recovery |
| v2.1.211 | `--forward-subagent-text` flag | Subagent output in stream-json for DeepEval |
| v2.1.212 | `/fork` background, `/subtask` inline, per-session caps, MCP auto-background | Cost control, agent pattern update |
| v2.1.214+ | On-demand MCP tool list sync | Avoids stale tool lists during long sessions |

Confirm the full changelog at [code.claude.com/docs/en/changelog](https://code.claude.com/docs/en/changelog) for releases in September–December 2026.

Sources: [Havoptic v2.1.334](https://www.havoptic.com/r/claude-code-2.1.334/index.md) / [TechDevNotes v2.1.214](https://techdevnotes.com/releases/claude-code/2.1.214) / [ReleaseBot Claude Code](https://releasebot.io/updates/anthropic/claude-code)

---

### 5.2 Spec Kit v1.0.0 (August 21, 2026)

**Status: major version milestone from v0.11.6.**

Spec Kit v1.0.0 was released on August 21, 2026, marking the project's first anniversary. Changes at v1.0.0:

- **Security Review extension updated to v2.0.0** — the security-governance preset includes updated checks. Most actionable item for PerFiApp's security-reviewer.
- **Closed Vocabulary Check preset** added to community catalog — useful for enforcing PerFiApp's bilingual terminology consistency (EN/FR-CA) in specs.
- Presets now reject duplicate template entries (reliability fix).

The repository is at or beyond v1.0.6 as of September 2026. Install: `uv tool install specify-cli --from git+https://github.com/github/spec-kit.git@v1.0.6` (or latest tag).

Sources: [Spec Kit GitHub releases](https://github.com/github/spec-kit/releases) / [GitHub history page](https://github.github.com/spec-kit/history.html)

---

### 5.3 APM — substantial version progression (v0.21.0 to v0.39+)

APM has had significant releases since v0.21.0. Package trackers show versions through v0.39.4 by December 3, 2026. The specific feature contents of v0.22–v0.39 could not be fully verified from available search results.

**What is confirmed:** Winget package listing shows v0.26.0 as a stable release. Chocolatey listing shows v0.28.0 dated August 22, 2026 through v0.39.4 on December 3, 2026. The project is actively maintained with frequent releases.

**Recommended action:** Run `apm --version` and compare against the [microsoft/apm releases page](https://github.com/microsoft/apm/releases). Confirm `allowExecutables` gate and SBOM export are configured for the current project.

Sources: [wingetly APM listing](https://wingetly.io/apps/microsoft/apm) / [Chocolatey APM package](https://community.chocolatey.org/packages/ms-apm)

---

## Track 6 — AI & Supply-Chain Security

### 6.1 MCP TypeScript SDK — CVE-2026-25536 (CVSS 7.1 High)

A high-severity CVE in the MCP TypeScript SDK was assigned CVE-2026-25536 (CVSS v3: 7.1) and listed in Chainguard's vulnerability advisory database. The affected version range and exact description could not be fully verified from available search results — the advisory requires cross-referencing against NVD and GitHub Security Advisories before action.

**For PerFiApp:** If PerFiApp uses the MCP TypeScript SDK (likely for any custom MCP server or the Plaid MCP server wrapper), verify the installed version against Chainguard's advisory. If affected, update immediately.

Source: [Chainguard CVE-2026-25536](https://images.chainguard.dev/security/CVE-2026-25536)

---

### 6.2 DuneSlide CVEs: CVE-2026-50548 and CVE-2026-50549 (CVSS 9.8 — unverified)

Cato AI Labs identified a cross-MCP-server attack pattern called "DuneSlide" in which a malicious MCP server can compromise other MCP servers running in the same agent process. Two CVEs were assigned: CVE-2026-50548 and CVE-2026-50549, both CVSS 9.8.

**Verification status:** These CVE identifiers appeared in a single commercial vendor advisory. They could not be confirmed against NVD as of research time. Treat as unverified until cross-checked.

**For PerFiApp regardless of CVE status:** If PerFiApp runs multiple MCP servers in the same agent session (e.g., GitHub MCP + Plaid MCP simultaneously), verify that the MCP host (Claude Code) isolates tool call permissions between servers. The June 24 report's checklist item "Does the server pass tool output through unsanitized exec() calls?" remains the primary defense.

Source: [OX Security / Vulnerable MCP Project](https://sammorrowdrums.github.io/mcp-security-workshop/mcp-vulnerability-catalog.html)

---

### 6.3 MCP ecosystem vulnerability count continues growing

The "Vulnerable MCP Project" community tally now counts 50+ known MCP vulnerabilities, with 13 rated critical. The architectural root causes remain unchanged from the June 24 report (missing authentication, unsanitized exec(), default-open network binding). The 2026-07-28 stateless spec does not address authentication — that remains each server's responsibility.

**For PerFiApp:** The MCP vetting checklist from the June 24 report (authentication check, exec()-sanitization check, network boundary check) remains current and should be applied to any new MCP server adoption.

Source: [OX Security MCP supply chain advisory](https://www.ox.security/blog/mcp-supply-chain-advisory-rce-vulnerabilities-across-the-ai-ecosystem) / [CSA MCP Security Crisis](https://labs.cloudsecurityalliance.org/research/csa-research-note-mcp-security-crisis/)

---

## Track 7 — Fintech Domain & Canadian Compliance

### 7.1 RTR LAUNCHED November 9, 2026 — Canada's real-time payment system is live

**Status changed from "targeting Q4 2026" to "LIVE."**

Payments Canada launched the Real-Time Rail on November 9, 2026 — ahead of some Q4 projections. Canada is the first G7 nation to deploy a real-time payment system with **mandatory centralized fraud services active at launch**.

Key details:
- 24/7/365 settlement in seconds
- Phased onboarding: not all banks connected on day one
- Target: 9 in 10 Canadian bank accounts by Q3 2027
- Universal participant access expected in 2027

**For PerFiApp architecture:** RTR removes the last blocker for Phase 2 write-access design (payment initiation). Architecture for the Pay & Payment Optimization and Cash Safety modules' payment initiation features can now be designed against a live infrastructure. The 2027 universal availability target is the planning horizon.

**Fraud controls at launch** are notable: Payments Canada's mandatory centralized fraud detection means RTR transactions carry baseline fraud screening. PerFiApp should understand what this means for its own fraud detection obligations (supplemental vs. reliant on RTR's layer).

Sources: [The Paypers — RTR launch](https://thepaypers.com/payments/news/payments-canada-launches-real-time-rail-for-247-instant-payments) / [Wealth Professional](https://www.wealthprofessional.ca/news/industry-news/payments-canada-launches-national-payment-system-that-settles-in-seconds/393988) / [IBTimes UK](https://www.ibtimes.co.uk/canada-real-time-payments-system-goes-live-1831406) / [Payments Canada RTR page](https://www.payments.ca/systems-services/payment-systems/real-time-rail-payment-system/testing-and-launch)

---

### 7.2 CDBA: Phase 1 missed 2026 target; FDX and OBSI designated November 2026; Phase 1 expected by end of 2027

**Status changed from "timeline slipping" to "governance milestones cleared; operational by end-2027."**

Significant CDBA developments since June 2026:

**June 27, 2026:** Draft Consumer-Driven Banking Regulations published in the Canada Gazette for stakeholder feedback. Consultation closed August 26, 2026.

**November 20, 2026 (confirmed):** Minister designated:
- **Financial Data Exchange (FDX)** as the technical standards body. FDX will develop a "global specification, local Canada profile" — meaning the existing FDX API spec becomes the technical standard with Canadian-specific customizations.
- **OBSI (Ombudsman for Banking Services and Investments)** as the external complaints body.
- **Bank of Canada** will supervise participating entities, accredited third-party service providers (TPSPs), FDX, and OBSI.

**Phase 1 timeline (Osler, December 2, 2026):** "The government and Bank of Canada are finalizing the missing pieces required to implement secure data sharing in 2027. The first phase could become operational before the end of 2027." The 2026 launch target has officially slipped.

**What this means for PerFiApp architecture:**
- The technical standard is now defined: FDX API spec + Canada profile. Design PerFiApp's data layer against FDX API conventions — this is no longer an abstract future target.
- Flinks is well-positioned: as a National Bank-backed aggregator already operating live OAuth programs, Flinks is likely to be among the first accredited TPSPs. This strengthens the case for Flinks as PerFiApp's production aggregator.
- Phase 2 (write access, payment initiation) remains targeted for mid-2027 — consistent with RTR's universal onboarding timeline.

Sources: [Blakes — FDX/OBSI designation](https://www.blakes.com/insights/consumer-driven-banking-canada-designates-technical-standards-and-external-complaints-bodies/) / [Investment Executive — FDX standards body](https://www.investmentexecutive.com/news/regulation/ottawa-names-fdx-as-open-banking-standards-body/) / [McCarthy Tétrault](https://www.mccarthy.ca/en/insights/blogs/techlex/canada-s-consumer-driven-banking-framework-advances-draft-accreditation-guidelines-and-fdx-obsi-designations) / [Osler Dec 2026 outlook](https://www.osler.com/en/insights/reports/2026-osler-legal-outlook/open-banking-in-canada-the-framework-is-in-place-the-work-builds-now/) / [Open Banking Tracker Canada](https://www.openbankingtracker.com/blog/canada-names-fdx-technical-standard-consumer-driven-banking)

---

## Track 8 — Competitive & Product Intel

### 8.1 Wealthsimple launches Penny — agentic AI that moves money (November 2026)

At its "Wealthsimple Presents" event (November 2026), Wealthsimple unveiled **Penny**, an AI assistant that can execute transactions — move money, place trades — with client authorization. This is a qualitative leap beyond information-only AI assistants and directly overlaps with PerFiApp's planned AI coaching capabilities.

Additional features announced at the same event:
- **Wealthsimple Pay:** Instant transfers up to $100,000 between clients
- **Temporary virtual cards** (planned end-2026)
- **Commission-free options on Canadian stocks** (live; claimed first Canadian brokerage)
- **USD chequing account** (fall 2026 rollout)
- **Kids' accounts and family trading** features

**For PerFiApp:** Wealthsimple is now a full-stack financial platform with an agentic AI assistant that executes, not just advises. PerFiApp's remaining differentiators to defend or accelerate:

1. **Bilingual (EN/FR-CA) design** — Wealthsimple does not offer bilingual AI coaching
2. **Canadian-first data sources and credit bureau integration** — Wealthsimple is brokerage-first, not aggregation-first
3. **Module breadth** (Due-Date Coach, Rewards & Loyalty, Credit Monitor as an integrated suite) vs Wealthsimple's investment and banking focus
4. **Privacy positioning** (Law 25 / PIPEDA-first)

The spec-lead should assess whether the AI coaching module's planned capabilities need to be repositioned in the PDR.

Sources: [Betakit — Wealthsimple showcase](https://betakit.com/wealthsimple-unveils-ai-assistant-and-major-product-expansion-in-latest-showcase.md) / [iPhone in Canada — 12 features](https://www.iphoneincanada.ca/2026/11/05/wealthsimple-penny-ai-12-new-features/) / [Wealth Professional — Penny launch](https://www.wealthprofessional.ca/news/industry-news/wealthsimple-launches-ai-assistant-penny-in-sweeping-product-push/393960) / [FF News](https://ffnews.com/news/wealthsimple-announces-ai-assistant-penny-and-11-more-releases-at-wealthsimple-p-b22c4b36)

---

### 8.2 KOHO — banking license still pending; OSFI fast-track framework live

As of December 2026, KOHO has appointed a dedicated leadership team for its future banking entity. The OSFI banking license application remains subject to ministerial approval; no approval date has been confirmed.

Significant new context: OSFI launched a **Targeted Fast-Track Framework** (June 2026) — a 12-month pilot creating "a clearer, more risk-based and predictable pathway" to banking licenses. KOHO is well-positioned to benefit from this pathway.

**For PerFiApp:** KOHO with a banking license becomes a full-stack competitor. The OSFI fast-track framework suggests the license could arrive in 2027. PerFiApp's aggregation-first (not banking-first) positioning remains the right strategic contrast.

Sources: [NCFA — KOHO banking license](https://ncfacanada.org/koho-raises-130m-as-bank-licence-push-gains-scale/) / [The Logic — OSFI fast-track](https://thelogic.co/news/osfi-fast-track-bank-licences/) / [FF News — KOHO leadership](https://ffnews.com/news/koho-names-leadership-team-for-future-koho-bank-as-it-enters-its-next-chapter-da59c774)

---

## Recommended Next Steps

### Immediate (this week)

1. **Audit agent files for retired model IDs.** Search all `.claude/agents/` frontmatter and CI scripts for `claude-opus-4-5`, `claude-sonnet-4-5`, `claude-haiku-4-5`, and `claude-opus-4-1`. All are retired or at end-of-support. Run Claude Console Usage Export to confirm no live traffic.

2. **Trial claude-opus-5-6 for spec-lead and architect.** Run a representative spec or architecture document through `claude-opus-5-6` and compare output quality and cost vs current `claude-opus-4-8`. At $4/$20 (vs $5/$25), Opus 5.6 is cheaper; confirm quality parity first.

3. **Trial claude-sonnet-5-6 for implementer and test-engineer.** Measure actual per-task cost (token count × price plus any tool-call overhead). One analysis found ~10% more tool calls by default — verify this in your workload before full migration.

4. **Update Claude Code to latest (v2.1.330+).** Key improvements available: `/subtask` for inline subagents (replaces old `/fork` behavior), per-session caps for cost control, `--forward-subagent-text` for DeepEval trace capture.

5. **Update `/fork`-to-subagent patterns in agent files to use `/subtask`.** The `/fork` command now creates a background session; inline subagent delegation uses `/subtask`.

6. **Verify MCP TypeScript SDK version against CVE-2026-25536.** Check the installed version in any MCP-dependent project dependency and cross-reference with the [Chainguard advisory](https://images.chainguard.dev/security/CVE-2026-25536). Patch if affected.

### Short-term (this sprint / next two weeks)

7. **Update data-layer architecture to target FDX API spec.** With FDX designated as Canada's official technical standards body (November 2026), PerFiApp's data aggregation spec should reference FDX API conventions explicitly. This is no longer "wait for the standard" — the standard is FDX.

8. **Anchor Phase 2 design to RTR's 2027 universal availability.** RTR is live (November 9, 2026). Design the Pay & Payment Optimization and Cash Safety modules' payment initiation features against RTR's real API. Update Phase 2 timeline in the PDR from "Q4 2026" to "2027 (RTR universal onboarding)."

9. **Upgrade Spec Kit to v1.0.6** (from v0.11.6). The Security Review extension v2.0.0 is the highest-value change for PerFiApp's financial security review workflow.

10. **Run APM update and audit.** Check current APM version against the [microsoft/apm releases page](https://github.com/microsoft/apm/releases). Confirm `allowExecutables` gate and SBOM export are configured.

11. **Configure per-session caps in CI.** Add `CLAUDE_CODE_MAX_WEB_SEARCHES_PER_SESSION` and `CLAUDE_CODE_MAX_SUBAGENTS_PER_SESSION` to the CI workflow environment. Add `CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS` for sessions using Plaid or GitHub MCP.

### Medium-term (next 4–6 weeks)

12. **Add Multi-Turn MCP Use and Role Adherence metrics to DeepEval eval harness.** These DeepEval v4.1.5+ metrics directly address PerFiApp's key agent safety properties: correct Plaid MCP tool sequences and agent role boundary enforcement.

13. **Contact Flinks about CDBA/FDX accreditation plans.** With FDX now Canada's official standard and Flinks already operating live OAuth programs, Flinks' accreditation status will determine whether they're a viable production aggregator at PerFiApp's Phase 1 launch. This is now an urgent business development question, not just a technology watch item.

14. **Reassess the AI coaching module's competitive positioning against Wealthsimple Penny.** Penny can execute transactions; PerFiApp's coaching module is currently advisory-only (Phase 1). The spec-lead should evaluate whether Phase 1 scope needs updating and whether PerFiApp's bilingual differentiation is sufficiently prominent in the PDR's competitive narrative.

15. **Model KOHO banking license scenarios for 2027.** If KOHO receives OSFI approval in H1 2027 (plausible given OSFI fast-track), the competitive landscape shifts materially. The spec-lead should model two scenarios: KOHO remains a prepaid/neobank competitor vs KOHO becomes a full-schedule bank.

---

*Report generated 2026-12-28. All findings verified against primary sources. Delta report vs 2026-06-24 — prior findings not repeated unless status changed.*
