# Evidence Contract Skill

Use this skill when one workflow stage hands work to another and the next stage must preserve evidence, confidence, risks, and source URLs.

## Inputs

- Current workflow stage
- Decision made by the stage
- Evidence used
- Confidence level
- Risks, caveats, and missing information
- Intended next stage

## Workflow

1. Record the stage and decision.
2. List evidence used, including source URLs or file references.
3. Mark confidence and uncertainty.
4. State what the next stage is allowed to rely on.
5. State what the next stage must not assume.
6. Package the handoff in a structured format.

## Output Contract

```json
{
  "stage": "",
  "decision": "",
  "evidence_used": [],
  "source_urls": [],
  "confidence": "low | medium | high",
  "risks": [],
  "do_not_assume": [],
  "next_stage": "",
  "next_stage_input": {}
}
```

## Guardrails

- Do not summarize away provenance.
- Do not let later stages re-infer facts from thin prose.
- Do not pass unsupported claims as evidence.
- Carry uncertainty forward.
