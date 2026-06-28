# Evidence Contract

## Description

Evidence Contract carries decisions, evidence, confidence, risks, and source URLs forward between workflow stages.

## Use This When

- One AI or workflow stage hands work to another stage.
- A later step needs to know what evidence supported an earlier decision.
- A system is at risk of compressing too much context into a thin prose summary.

## What It Does

- Records the decision each stage made.
- Preserves source URLs and claims used.
- Marks confidence, ambiguity, and risks.
- Creates the next-stage input without losing provenance.

## Outputs

- Structured decision
- Evidence list
- Source URLs used
- Confidence marker
- Risks and unresolved questions
- Next-stage input

## Boundary

Evidence Contract prevents later AI steps from re-inventing facts, dropping source context, or acting on unsupported summaries.
