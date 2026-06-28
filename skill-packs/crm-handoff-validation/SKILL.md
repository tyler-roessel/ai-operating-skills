# CRM Handoff Validation Skill

Use this skill when a record may be ready for CRM handoff but must pass approval gates first.

## Inputs

- Draft or CRM payload
- Approval status
- Source URLs
- Current sync status
- Required CRM fields

## Workflow

1. Check whether required approval states are present.
2. Validate required CRM fields and source context.
3. Identify missing data or blocked conditions.
4. Build a minimal handoff payload only if the gate passes.
5. Mark retryable errors separately from blocked records.

## Output Contract

```json
{
  "handoff_status": "blocked | ready_for_review | approved_for_sync",
  "missing_requirements": [],
  "crm_payload": {},
  "retryable_errors": [],
  "review_notes": ""
}
```

## Guardrails

- Do not sync unapproved records.
- Do not include unnecessary fields.
- Do not hide missing requirements.
