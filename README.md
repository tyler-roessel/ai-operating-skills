# AI Operating Skills

Reusable operating skills for AI-assisted GTM, research, CRM, founder-ops, and workflow review systems.

These are not private prompts and they do not require environment variables, credentials, or live integrations. They are usable skill files: each skill includes trigger conditions, inputs, workflow steps, output contracts, and guardrails.

## Skill Index

| Skill | Description | Output |
|---|---|---|
| [Signal Intake](skill-packs/signal-intake/SKILL.md) | Collects source changes, market movement, account activity, and operating signals into a reviewable queue. | Signal summary, source evidence, matched criteria, confidence, next queue. |
| [Source Review](skill-packs/source-review/SKILL.md) | Turns source documents, links, notes, and research folders into grounded briefs with evidence boundaries. | Source brief, evidence list, unsupported claims, open questions. |
| [Evidence Contract](skill-packs/evidence-contract/SKILL.md) | Carries decisions, evidence, confidence, risks, and source URLs forward between workflow stages. | Structured claims, source URLs, confidence markers, risks, next-stage input. |
| [Review Queue Routing](skill-packs/review-queue-routing/SKILL.md) | Moves records through explicit review states before downstream action. | Queue state, owner, decision status, route reason, next action. |
| [CRM Handoff](skill-packs/crm-handoff/SKILL.md) | Converts client communication into structured CRM updates, follow-ups, account memory, and team handoffs. | CRM note, suggested field updates, follow-up task, owner routing. |
| [Founder Brief](skill-packs/founder-brief/SKILL.md) | Condenses company chat, updates, and operating context into founder-ready briefs. | Founder summary, decisions, risks, blockers, open questions, next actions. |
| [Decision Review](skill-packs/decision-review/SKILL.md) | Compares evidence, constraints, owners, and timing before recommending the next operating move. | Decision summary, constraint map, evidence review, recommendation, uncertainty notes. |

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
