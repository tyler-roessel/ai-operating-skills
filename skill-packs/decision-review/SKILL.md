# Decision Review Skill

Use this skill when evidence, constraints, owners, and timing need to be reviewed before recommending the next operating move.

## Inputs

- Decision question
- Evidence available
- Constraints
- Owner or decision maker
- Timing, risk, or downstream impact

## Workflow

1. State the decision clearly.
2. Identify the constraint that matters most.
3. Review available evidence and missing information.
4. Map options to owner, timing, risk, and downstream impact.
5. Recommend the next move.
6. Mark uncertainty and what would change the recommendation.

## Output Contract

```json
{
  "decision_question": "",
  "constraint_map": [],
  "evidence_review": [],
  "options": [],
  "recommended_next_step": "",
  "owner": "",
  "timing": "",
  "uncertainty": [],
  "what_would_change_the_decision": []
}
```

## Guardrails

- Do not jump straight to a recommendation.
- Do not hide uncertainty.
- Do not recommend action without owner and timing.
- Do not ignore downstream impact.
