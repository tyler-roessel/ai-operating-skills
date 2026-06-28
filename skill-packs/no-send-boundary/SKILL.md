# No-Send Boundary Skill

Use this skill when a workflow can draft or prepare outbound material but must not send it.

## Inputs

- Draft or outbound candidate
- Recipient or audience
- Approval status
- Send channel

## Workflow

1. Confirm whether sending is allowed.
2. If not approved, mark draft-only status.
3. Prepare review packet instead of transmission.
4. Record what approval is required before sending.
5. Preserve send channel and owner separately from draft content.

## Output Contract

```json
{
  "draft_status": "draft_only | ready_for_review | approved_to_send",
  "send_allowed": false,
  "approval_required": "",
  "review_packet": "",
  "owner": "",
  "channel": ""
}
```

## Guardrails

- Draft generation is not permission to send.
- Do not trigger outbound messages without explicit approval.
- Keep send approval separate from content approval.
