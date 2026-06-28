# Source Review Skill

Use this skill when documents, links, notes, transcripts, or research folders need to become grounded briefs with clear evidence boundaries.

## Inputs

- Source text, URL, file, notes, or folder summary
- Intended audience
- Public or internal use context
- Questions the review should answer

## Workflow

1. Identify what the source actually says.
2. Separate facts, interpretations, unsupported claims, and missing evidence.
3. Preserve important source links and excerpts without over-quoting.
4. Identify claims that should not be made from the available evidence.
5. Produce a concise brief focused on decisions, risks, and next actions.

## Output Contract

```json
{
  "source_brief": "",
  "supported_facts": [],
  "interpretations": [],
  "unsupported_claims": [],
  "open_questions": [],
  "evidence_links": [],
  "recommended_use": ""
}
```

## Guardrails

- Do not convert weak evidence into certainty.
- Do not collapse conflicting evidence into a clean story.
- Do not publish private or sensitive source details.
- Mark assumptions clearly.
