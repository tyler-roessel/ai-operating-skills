# Signal Intake

## Description

Signal Intake collects source changes, market movement, account activity, and operating signals into a reviewable queue.

## Use This When

- A public source, account, company, market, or workflow changed.
- A source needs to become a structured record instead of a loose alert.
- A system needs to decide whether a change deserves review, enrichment, or routing.

## What It Does

- Tracks what changed across selected sources.
- Preserves source, timestamp, observed text, and matched rule.
- Separates weak signals from records that deserve review.
- Creates a clean intake object that can be enriched, scored, or routed.

## Outputs

- Signal summary
- Source evidence
- Matched criteria
- Confidence level
- Suggested next review queue

## Boundary

Signal Intake does not decide final action. It creates the first operating filter: what changed, why it may matter, and whether it deserves review.
