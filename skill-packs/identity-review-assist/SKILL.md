# Identity Review Assist Skill

Use this skill when a discovered entity needs to be checked before enrichment or downstream action.

## Inputs

- Candidate entity
- Website or domain
- Source evidence
- Known aliases or conflicting names

## Workflow

1. Check whether the entity appears real.
2. Compare name, domain, source, and context.
3. Identify risks such as aliases, stale pages, or wrong company matches.
4. Assign identity status and confidence.
5. Route confirmed records forward and uncertain records to review.

## Output Contract

```json
{
  "identity_status": "confirmed | needs_review | rejected",
  "canonical_name": "",
  "canonical_domain": "",
  "confidence": "low | medium | high",
  "reasoning": "",
  "identity_risks": [],
  "next_action": ""
}
```

## Guardrails

- Do not enrich unconfirmed identities when the match is risky.
- Do not assume similarly named entities are the same company.
- Keep identity risks visible.
