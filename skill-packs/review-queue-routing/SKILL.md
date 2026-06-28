# Review Queue Routing Skill

Use this skill when records need explicit review states before enrichment, drafting, CRM handoff, sending, or other downstream action.

## Inputs

- Record summary
- Current state
- Evidence and risks
- Owner or reviewer
- Available next states

## Workflow

1. Inspect the record and evidence.
2. Identify whether the record is ready, ambiguous, rejected, blocked, or approved.
3. Assign the next review state.
4. Record the reason for the route.
5. Assign owner, reviewer, or next action.
6. Preserve the decision for audit and later workflow stages.

## Output Contract

```json
{
  "record_id": "",
  "current_state": "",
  "next_state": "",
  "route_reason": "",
  "owner": "",
  "required_review": "",
  "next_action": "",
  "blocked_by": []
}
```

## Guardrails

- Do not skip review gates for ambiguous records.
- Do not route unsupported records to action.
- Do not overwrite approved work without an explicit reason.
- Keep the reason for every state transition visible.
