# Capability Catalog

This catalog expands the seven showcased skills into smaller reusable capabilities.

| Capability | What it does | Reusable pattern | Boundary |
|---|---|---|---|
| Source registry | Defines approved sources for each vertical or workflow. | Source metadata, source type, query context, parser strategy. | New sources are added through a registry instead of ad hoc scraping. |
| Source scraping | Pulls public company, hiring, and signal evidence from approved sources. | Public pages, job boards, source-specific parsers. | Preserves source URLs and avoids flattening evidence too early. |
| Context intake | Converts messy context into a structured review record. | Raw names, URLs, notes, snippets, source metadata. | Keeps ambiguity and review flags visible. |
| Dedupe and history | Prevents repeated records and tracks prior scans. | Domain-first dedupe, exact-name fallback, scan history. | Avoids over-deduping ambiguous records. |
| Identity review assist | Checks whether an entity is real and correctly matched. | Identity status, confidence, reasoning, canonical domain. | Runs before enrichment so bad identities do not get amplified. |
| Review queue routing | Moves records into explicit human-review states. | `needs_review`, `rejected`, `identity_confirmed`, `draft_ready`, `approved`. | Human review remains the gate for ambiguous transitions. |
| Evidence contract | Requires each stage to pass evidence, decision, confidence, and source URLs forward. | Structured claims, risks, confidence markers, source URLs. | Later stages do not re-infer from a thin prose summary. |
| Enrichment | Adds company summaries, fit signals, and opportunity context. | Website context, claim extraction, vertical interpretation. | Runs only after identity confirmation. |
| Scoring and prioritization | Turns evidence into priority and fit decisions. | ICP status, priority score, tier, signal reasoning. | Scores explain why a record should move forward. |
| Draft preparation | Produces evidence-grounded drafts. | Claims used, source URLs used, draft angle, draft risk. | Draft-only; no automatic sending. |
| Draft quality review | Checks whether a generated draft is usable. | No invented urgency, no unsupported claims, preserve approved drafts. | Approved drafts are not overwritten by reruns. |
| CRM handoff validation | Builds a minimal downstream payload after approval. | Stage gate, minimal payload, retryable sync status. | Sync only approved records. |
| MCP tool-call wrapping | Wraps approved payloads for connector-style execution. | Server, tool name, arguments, approval metadata. | MCP does not bypass the approval gate. |
| Sync reconciliation | Compares review-state records against downstream system state. | Dry-run reports, candidate counts, queue status. | Preview-first before live writes. |
| Structured logging | Records decisions and actions in machine-readable form. | Run ID, event type, decision, outcome, reviewer. | Logs status, not secrets. |
| Reporting and digesting | Produces operator-ready summaries. | Daily/weekly summaries, exception reports, review packets. | Reports decisions and paths without raw sensitive data. |
| Context filing | Files answers, notes, or learnings into the smallest correct destination. | Inbox -> canonical note -> status log. | Prevents hidden memory from becoming the source of truth. |
| Secret-safe handoff | Produces setup or review packets without printing secrets. | Present/missing state, placeholders, examples. | Never echo keys, tokens, or credential-bearing URLs. |
| No-send boundary | Allows drafting and preparation without outbound transmission. | Draft-only states, approval gates, explicit send exclusions. | Sending is never implied by draft generation. |
| Control surface | Lets a human trigger, preview, or review automation from a safer interface. | Dry-run commands, status reports, review queues. | Control surfaces cannot skip approval states. |
