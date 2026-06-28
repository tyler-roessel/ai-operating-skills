# Draft Preparation Skill

Use this skill when approved context needs to become a grounded draft without sending anything.

## Inputs

- Approved or review-ready record
- Evidence and source URLs
- Audience and objective
- Voice or style constraints

## Workflow

1. Confirm the record is allowed to be drafted.
2. Identify approved claims and source context.
3. Draft the message, note, or brief.
4. Preserve claims used and evidence used.
5. Mark the draft status for review.

## Output Contract

```json
{
  "draft_title": "",
  "draft_body": "",
  "claims_used": [],
  "source_urls_used": [],
  "draft_risks": [],
  "draft_status": "needs_review | ready_for_review | approved"
}
```

## Guardrails

- Do not send.
- Do not invent urgency or unsupported personalization.
- Do not overwrite approved drafts without explicit instruction.
