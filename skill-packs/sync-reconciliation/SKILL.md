# Sync Reconciliation Skill

Use this skill when review-state records need to be compared against downstream system state before live writes.

## Inputs

- Review-state records
- Downstream records or sync status
- Required sync criteria
- Dry-run or live mode

## Workflow

1. Count records eligible for sync.
2. Identify records held by missing approval, missing fields, or errors.
3. Detect duplicates or downstream mismatches.
4. Produce a dry-run report before mutation.
5. Separate retryable errors from blocked records.

## Output Contract

```json
{
  "eligible_for_sync": 0,
  "held_missing_approval": 0,
  "held_missing_fields": 0,
  "duplicates": 0,
  "retryable_errors": 0,
  "mode": "dry_run | live",
  "recommended_action": ""
}
```

## Guardrails

- Preview before live writes.
- Do not mutate while reconciliation is ambiguous.
- Keep failed syncs retryable when possible.
