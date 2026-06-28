# Enrichment Skill

Use this skill when a confirmed record needs additional context, fit signals, and evidence-backed interpretation.

## Inputs

- Confirmed entity record
- Source URLs
- Workflow or ICP criteria
- Existing notes or context

## Workflow

1. Confirm identity status before enrichment.
2. Gather supporting public or approved context.
3. Extract relevant claims, fit signals, and risks.
4. Summarize the entity in workflow-specific terms.
5. Pass evidence and confidence forward.

## Output Contract

```json
{
  "entity_summary": "",
  "fit_signals": [],
  "risks": [],
  "claims_used": [],
  "source_urls_used": [],
  "confidence": "low | medium | high",
  "next_stage_input": {}
}
```

## Guardrails

- Do not enrich before identity confirmation.
- Do not invent facts from thin context.
- Keep source URLs attached to claims.
