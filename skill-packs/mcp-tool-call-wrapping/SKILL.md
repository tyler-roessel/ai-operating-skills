# MCP Tool-Call Wrapping Skill

Use this skill when an approved workflow payload needs to be wrapped for connector-style execution.

## Inputs

- Approved payload
- Target server or connector
- Tool name
- Arguments
- Approval metadata

## Workflow

1. Confirm the payload is approved for the target action.
2. Map fields into tool arguments.
3. Preserve approval metadata and source context.
4. Set execution mode: preview, dry-run, or approved.
5. Return a structured tool-call envelope.

## Output Contract

```json
{
  "transport": "mcp",
  "server": "",
  "tool": "",
  "arguments": {},
  "approval_gate": {},
  "mode": "preview | dry_run | approved"
}
```

## Guardrails

- MCP does not bypass approval gates.
- Do not include secrets in arguments.
- Use preview mode when approval is incomplete.
