# Source Registry Skill

Use this skill when a workflow needs an approved list of sources instead of ad hoc scraping or untracked discovery.

## Inputs

- Workflow or vertical
- Candidate sources
- Source type
- Query context
- Parser expectation
- Approval status

## Workflow

1. List sources that are allowed for the workflow.
2. Assign each source a type and purpose.
3. Define query context and parser expectations.
4. Mark active, inactive, experimental, or blocked status.
5. Record source-specific caveats and review needs.

## Output Contract

```json
{
  "source_id": "",
  "source_name": "",
  "source_url": "",
  "source_type": "",
  "workflow": "",
  "query_context": "",
  "parser_strategy": "",
  "status": "active | inactive | experimental | blocked",
  "review_notes": ""
}
```

## Guardrails

- Do not add sources without a clear purpose.
- Do not scrape sources that require private access unless authorized.
- Keep parser assumptions explicit.
