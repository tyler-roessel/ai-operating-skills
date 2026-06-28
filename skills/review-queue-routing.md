# Review Queue Routing

## Description

Review Queue Routing moves records through explicit review states before downstream action.

## Use This When

- Discovered records need human review before enrichment, drafting, CRM handoff, or sending.
- A workflow has ambiguous, rejected, confirmed, draft-ready, or approved states.
- Automation needs a state model instead of a pile of alerts.

## What It Does

- Assigns records to review states.
- Preserves why the record was routed.
- Holds ambiguous or risky transitions for human review.
- Lets repeatable, low-risk work move forward without skipping approval gates.

## Outputs

- Queue state
- Route reason
- Owner or reviewer
- Required next action
- Decision status

## Boundary

Review Queue Routing does not bypass human approval. It makes approval explicit and auditable.
