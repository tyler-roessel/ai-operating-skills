# Founder Brief Skill

Use this skill when company chat, notes, calls, or operating updates need to become a founder-ready brief.

## Inputs

- Chat messages, notes, meeting context, or operating updates
- Time window
- Team, function, or topic filter
- Optional founder voice or briefing style

## Workflow

1. Identify decisions, risks, blockers, priorities, and unresolved questions.
2. Group updates by owner, team, account, product area, or operating theme.
3. Preserve what is known and what is not known.
4. Highlight what needs founder attention.
5. Produce a concise daily brief or weekly meeting prep.

## Output Contract

```json
{
  "brief_title": "",
  "time_window": "",
  "executive_summary": "",
  "decisions": [],
  "risks": [],
  "blockers": [],
  "open_questions": [],
  "recommended_next_actions": []
}
```

## Guardrails

- Do not invent hidden work.
- Do not overstate certainty from low-signal chat.
- Do not expose private employee details unless the audience is authorized.
- Keep unresolved context visible.
