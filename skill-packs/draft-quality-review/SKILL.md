# Draft Quality Review Skill

Use this skill when a generated draft needs to be checked before approval, handoff, or sending.

## Inputs

- Draft text
- Claims used
- Source evidence
- Audience and objective
- Approval criteria

## Workflow

1. Check whether claims are supported.
2. Identify invented urgency, unsupported personalization, or weak reasoning.
3. Check fit with audience and objective.
4. Recommend approve, revise, hold, or reject.
5. List exact changes required.

## Output Contract

```json
{
  "review_status": "approve | revise | hold | reject",
  "supported_claims": [],
  "unsupported_claims": [],
  "quality_notes": [],
  "required_changes": [],
  "approval_reason": ""
}
```

## Guardrails

- Do not approve drafts with unsupported claims.
- Do not rewrite approved drafts unless asked.
- Do not treat polish as evidence quality.
