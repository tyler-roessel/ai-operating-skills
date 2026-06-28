# Context Filing Skill

Use this skill when answers, notes, lessons, or review decisions need to be filed into the smallest correct source of truth.

## Inputs

- New note or lesson
- Source context
- Candidate destination
- Existing canonical docs or logs

## Workflow

1. Identify the smallest correct destination.
2. Separate durable rule, temporary note, and raw source.
3. File the context with a source reference.
4. Update status or review log when appropriate.
5. Avoid duplicating canonical records.

## Output Contract

```json
{
  "context_summary": "",
  "destination": "",
  "filing_type": "canonical_note | status_log | raw_source | follow_up",
  "source_reference": "",
  "dedupe_notes": "",
  "next_action": ""
}
```

## Guardrails

- Do not let hidden memory become the source of truth.
- Do not duplicate context across many places.
- Preserve source references.
