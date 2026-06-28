# Reporting And Digesting Skill

Use this skill when raw workflow output needs to become an operator-ready summary.

## Inputs

- Run output
- Review queue status
- Errors and exceptions
- Time window
- Audience

## Workflow

1. Count meaningful workflow outcomes.
2. Summarize records discovered, held, rejected, approved, or synced.
3. Highlight exceptions and blocked items.
4. Identify decisions needed from the operator.
5. Keep the digest action-oriented.

## Output Contract

```json
{
  "time_window": "",
  "summary": "",
  "counts": {},
  "exceptions": [],
  "decisions_needed": [],
  "recommended_next_actions": []
}
```

## Guardrails

- Do not produce vanity metrics without decisions.
- Do not expose raw sensitive data in reports.
- Keep exceptions visible.
