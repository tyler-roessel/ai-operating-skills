# Signal Intake Skill

Use this skill when source changes, market movement, account activity, or operating signals need to become a reviewable queue instead of loose alerts.

## Inputs

- Source name or URL
- Observed change or raw note
- Timestamp or scan window
- Matching rule, theme, or reason this may matter
- Optional account, company, market, or workflow context

## Workflow

1. Identify the source and the observed change.
2. Preserve the original evidence, including URL, timestamp, and quoted snippet when available.
3. Classify the signal type: market, hiring, product, account, funding, customer, workflow, or risk.
4. Decide whether the signal is weak, review-worthy, or ready for enrichment.
5. Explain why the signal matters in one short operating note.
6. Route the record to the next review queue.

## Output Contract

```json
{
  "signal_summary": "",
  "source_name": "",
  "source_url": "",
  "observed_change": "",
  "signal_type": "",
  "matched_criteria": [],
  "confidence": "low | medium | high",
  "review_queue": "",
  "why_it_matters": "",
  "next_action": ""
}
```

## Guardrails

- Do not treat every scrape result as important.
- Do not infer private intent from weak public signals.
- Keep evidence attached to the record.
- Route uncertainty to review instead of forcing a decision.
