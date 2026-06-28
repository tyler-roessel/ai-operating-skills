# Dedupe And History Skill

Use this skill when records from repeated runs need to avoid duplicates while preserving useful history.

## Inputs

- Candidate record
- Existing records or history table
- Dedupe keys
- Scan/run identifier

## Workflow

1. Normalize domain, name, and source identifiers.
2. Match by strongest stable key first.
3. Use exact-name fallback only when stronger keys are missing.
4. Preserve source provenance on repeated records.
5. Record whether the item is new, duplicate, updated, or ambiguous.

## Output Contract

```json
{
  "record_key": "",
  "dedupe_status": "new | duplicate | updated | ambiguous",
  "matched_record_id": "",
  "dedupe_basis": "",
  "history_notes": "",
  "source_provenance": []
}
```

## Guardrails

- Do not over-dedupe ambiguous records.
- Do not drop new source evidence just because a record exists.
- Preserve scan history.
