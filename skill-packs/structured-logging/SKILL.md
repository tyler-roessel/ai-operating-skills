# Structured Logging Skill

Use this skill when workflow actions and decisions need to be auditable in machine-readable form.

## Inputs

- Run ID
- Event type
- Record identifier
- Action or decision
- Outcome
- Reviewer or actor

## Workflow

1. Assign a stable run ID.
2. Record the action, decision, and outcome.
3. Include record key and reviewer when available.
4. Store status and references, not secret values.
5. Make logs useful for later review and debugging.

## Output Contract

```json
{
  "run_id": "",
  "event_type": "",
  "record_key": "",
  "action": "",
  "decision": "",
  "outcome": "",
  "reviewer": "",
  "secret_values_logged": false
}
```

## Guardrails

- Do not log secrets.
- Do not log raw private transcripts unnecessarily.
- Keep events structured enough for later review.
