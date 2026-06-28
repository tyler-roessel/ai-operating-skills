# AI Operating Skills

Reusable operating skills for AI-assisted GTM, research, CRM, founder-ops, and workflow review systems.

These are not private prompts and they do not require environment variables, credentials, or live integrations. They are usable skill files: each skill includes trigger conditions, inputs, workflow steps, output contracts, and guardrails.

## Featured Skill Index

| Skill | Description | Output |
|---|---|---|
| [Signal Intake](skill-packs/signal-intake/SKILL.md) | Collects source changes, market movement, account activity, and operating signals into a reviewable queue. | Signal summary, source evidence, matched criteria, confidence, next queue. |
| [Source Review](skill-packs/source-review/SKILL.md) | Turns source documents, links, notes, and research folders into grounded briefs with evidence boundaries. | Source brief, evidence list, unsupported claims, open questions. |
| [Evidence Contract](skill-packs/evidence-contract/SKILL.md) | Carries decisions, evidence, confidence, risks, and source URLs forward between workflow stages. | Structured claims, source URLs, confidence markers, risks, next-stage input. |
| [Review Queue Routing](skill-packs/review-queue-routing/SKILL.md) | Moves records through explicit review states before downstream action. | Queue state, owner, decision status, route reason, next action. |
| [CRM Handoff](skill-packs/crm-handoff/SKILL.md) | Converts client communication into structured CRM updates, follow-ups, account memory, and team handoffs. | CRM note, suggested field updates, follow-up task, owner routing. |
| [Founder Brief](skill-packs/founder-brief/SKILL.md) | Condenses company chat, updates, and operating context into founder-ready briefs. | Founder summary, decisions, risks, blockers, open questions, next actions. |
| [Decision Review](skill-packs/decision-review/SKILL.md) | Compares evidence, constraints, owners, and timing before recommending the next operating move. | Decision summary, constraint map, evidence review, recommendation, uncertainty notes. |

## Full Skill Library

| Skill | Description |
|---|---|
| [Source Registry](skill-packs/source-registry/SKILL.md) | Defines approved sources for each vertical or workflow. |
| [Source Scraping](skill-packs/source-scraping/SKILL.md) | Pulls public evidence from approved sources while preserving provenance. |
| [Context Intake](skill-packs/context-intake/SKILL.md) | Converts messy names, URLs, notes, snippets, and metadata into structured review records. |
| [Dedupe And History](skill-packs/dedupe-history/SKILL.md) | Prevents repeated records while preserving useful source and scan history. |
| [Identity Review Assist](skill-packs/identity-review-assist/SKILL.md) | Checks whether an entity is real and correctly matched before enrichment. |
| [Enrichment](skill-packs/enrichment/SKILL.md) | Adds context, fit signals, evidence-backed claims, and risks to confirmed records. |
| [Scoring And Prioritization](skill-packs/scoring-prioritization/SKILL.md) | Turns evidence into priority, fit, route, and review decisions. |
| [Draft Preparation](skill-packs/draft-preparation/SKILL.md) | Produces evidence-grounded drafts without sending anything. |
| [Draft Quality Review](skill-packs/draft-quality-review/SKILL.md) | Reviews drafts for supported claims, weak reasoning, and approval readiness. |
| [CRM Handoff Validation](skill-packs/crm-handoff-validation/SKILL.md) | Validates approval gates and required fields before downstream CRM sync. |
| [MCP Tool-Call Wrapping](skill-packs/mcp-tool-call-wrapping/SKILL.md) | Wraps approved payloads for connector-style execution without bypassing gates. |
| [Sync Reconciliation](skill-packs/sync-reconciliation/SKILL.md) | Compares review-state records against downstream state before live writes. |
| [Structured Logging](skill-packs/structured-logging/SKILL.md) | Records workflow actions and decisions in auditable machine-readable form. |
| [Reporting And Digesting](skill-packs/reporting-digesting/SKILL.md) | Turns raw run output into operator-ready summaries and exception reports. |
| [Context Filing](skill-packs/context-filing/SKILL.md) | Files notes, lessons, and decisions into the smallest correct source of truth. |
| [Secret-Safe Handoff](skill-packs/secret-safe-handoff/SKILL.md) | Produces setup or review packets without exposing credentials. |
| [No-Send Boundary](skill-packs/no-send-boundary/SKILL.md) | Keeps drafting separate from outbound transmission and approval. |
| [Control Surface](skill-packs/control-surface/SKILL.md) | Defines safer interfaces for previewing, reviewing, and triggering automation. |

## Operating Model

The skills fit together as a workflow:

```text
Signal intake
  -> source review
  -> evidence contract
  -> review queue routing
  -> CRM handoff / founder brief / decision review
```

The point is not to make every action automatic. The point is to make repeatable work inspectable: what changed, what evidence supports it, what is uncertain, who owns review, and what should happen next.

## How To Use

1. Open the relevant `skill-packs/<skill-name>/SKILL.md` file.
2. Provide the inputs listed in that file.
3. Follow the workflow steps.
4. Return the output contract as structured JSON or a clearly labeled brief.
5. Respect the guardrails before sending, writing to CRM, or taking external action.

The files are written to be readable by both humans and AI coding/ops agents.

## Boundaries

- No secrets, API keys, webhook URLs, private client data, or private transcripts.
- No automatic sending.
- No automatic CRM mutation.
- No pretending thin context is complete.
- Human approval remains the gate for risky transitions.

## Related Public Builds

- [GTM Agent Infrastructure](https://github.com/tyler-roessel/gtm-agent-infrastructure)
- [AI Opportunity Discovery](https://github.com/tyler-roessel/ai-opportunity-discovery)
- [Client Communication CRM Agent](https://github.com/tyler-roessel/client-communication-crm-agent)
- [Founder Brief Agent](https://github.com/tyler-roessel/founder-brief-agent)
