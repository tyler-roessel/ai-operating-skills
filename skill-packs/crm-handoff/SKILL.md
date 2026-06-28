# CRM Handoff Skill

Use this skill when calls, emails, notes, or account context need to become structured CRM updates, follow-ups, account memory, or team handoffs.

## Inputs

- Client or account communication
- Account/company name
- Relevant source context
- Current CRM state when available
- Owner or team routing rules

## Workflow

1. Extract client asks, blockers, buying signals, objections, and next steps.
2. Separate activity notes from field-change recommendations.
3. Identify owner, team, due date, and follow-up action.
4. Build the CRM-ready note.
5. Propose field updates with evidence and confidence.
6. Mark which updates require human review before write.

## Output Contract

```json
{
  "account": "",
  "crm_note": "",
  "suggested_field_updates": [],
  "follow_up_tasks": [],
  "owner_routing": "",
  "source_context": [],
  "review_required": true,
  "write_recommendation": "do_not_write | ready_for_review | approved"
}
```

## Guardrails

- Do not mutate CRM state automatically.
- Do not invent client intent.
- Do not turn transcript summary into field truth without review.
- Keep source context attached to every recommendation.
