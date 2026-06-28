# Context Intake Skill

Use this skill when messy names, URLs, notes, snippets, or source metadata need to become a structured review record.

## Inputs

- Raw company, account, person, or topic name
- Source URLs or snippets
- Notes or partial context
- Known risks or ambiguities

## Workflow

1. Normalize raw context into a structured record.
2. Preserve ambiguity instead of hiding it.
3. Attach source URLs and snippets.
4. Mark fields that need review.
5. Route to identity review, source review, or enrichment.

## Output Contract

```json
{
  "record_name": "",
  "record_type": "",
  "source_urls": [],
  "raw_context": "",
  "normalized_context": {},
  "ambiguities": [],
  "needs_review": true,
  "next_queue": ""
}
```

## Guardrails

- Do not pretend partial context is complete.
- Do not infer identity when names or domains are ambiguous.
- Keep raw context available for review.
