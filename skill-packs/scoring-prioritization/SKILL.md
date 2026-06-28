# Scoring And Prioritization Skill

Use this skill when evidence needs to become a reviewable priority decision.

## Inputs

- Enriched record
- Fit criteria
- Signal evidence
- Risks and missing information

## Workflow

1. Review evidence and fit criteria.
2. Assign fit status.
3. Score priority with explicit drivers and risks.
4. Explain why the record should or should not move forward.
5. Route to draft preparation, hold, reject, or review.

## Output Contract

```json
{
  "fit_status": "",
  "priority_score": 0,
  "priority_tier": "",
  "score_drivers": [],
  "score_risks": [],
  "route": "",
  "reasoning": ""
}
```

## Guardrails

- Do not score without evidence.
- Do not hide score risks.
- Do not let numeric scores replace reasoning.
