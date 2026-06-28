# Control Surface Skill

Use this skill when a human needs a safer interface to trigger, preview, inspect, or review automation.

## Inputs

- Available actions
- User role or owner
- Current workflow state
- Approval requirements
- Preview or execution mode

## Workflow

1. List available actions and their risk level.
2. Separate preview actions from mutating actions.
3. Require approval for external, destructive, or state-changing steps.
4. Return status, dry-run output, or review queue links.
5. Keep control actions auditable.

## Output Contract

```json
{
  "available_actions": [],
  "preview_actions": [],
  "mutating_actions": [],
  "approval_required": [],
  "current_state": "",
  "recommended_next_action": ""
}
```

## Guardrails

- A convenient interface cannot skip approval gates.
- Do not hide action risk.
- Default to preview when state is unclear.
