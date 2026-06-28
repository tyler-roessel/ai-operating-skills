# Source Scraping Skill

Use this skill when public source evidence needs to be collected while preserving provenance.

## Inputs

- Approved source from registry
- Query or scan window
- Target entities or signal types
- Parser strategy

## Workflow

1. Confirm the source is approved.
2. Collect public evidence from the source.
3. Preserve source URL, observed text, and timestamp.
4. Extract records without flattening evidence too early.
5. Pass records to signal intake or context intake.

## Output Contract

```json
{
  "source_id": "",
  "source_url": "",
  "scan_window": "",
  "records_found": [],
  "evidence_preserved": true,
  "parser_notes": "",
  "next_queue": ""
}
```

## Guardrails

- Do not bypass source approval.
- Do not scrape private or authenticated material without permission.
- Do not remove source URLs from extracted records.
