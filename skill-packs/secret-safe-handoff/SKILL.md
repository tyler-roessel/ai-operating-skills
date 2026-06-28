# Secret-Safe Handoff Skill

Use this skill when setup, review, or implementation packets need to discuss credentials or integrations without exposing secret values.

## Inputs

- Integration or setup context
- Required credentials or services
- Present/missing status
- Safe placeholders

## Workflow

1. Identify credential-bearing fields.
2. Replace values with placeholders.
3. Report present, missing, or unknown status only.
4. Remove webhook URLs, tokens, and live IDs.
5. Preserve setup steps and review questions.

## Output Contract

```json
{
  "handoff_summary": "",
  "credentials": [
    {
      "name": "",
      "status": "present | missing | unknown",
      "placeholder": ""
    }
  ],
  "redacted_fields": [],
  "setup_steps": [],
  "review_questions": []
}
```

## Guardrails

- Never echo keys, tokens, webhook URLs, or credential-bearing IDs.
- Do not store secrets in docs.
- Use placeholders and present/missing status only.
