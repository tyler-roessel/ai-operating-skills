# Capability Catalog

This catalog expands the seven showcased skills into smaller reusable capabilities.

| Capability | What it does | Reusable pattern | Boundary |
|---|---|---|---|
| [Source registry](skill-packs/source-registry/SKILL.md) | Defines approved sources for each vertical or workflow. | Source metadata, source type, query context, parser strategy. | New sources are added through a registry instead of ad hoc scraping. |
| [Source scraping](skill-packs/source-scraping/SKILL.md) | Pulls public company, hiring, and signal evidence from approved sources. | Public pages, job boards, source-specific parsers. | Preserves source URLs and avoids flattening evidence too early. |
| [Context intake](skill-packs/context-intake/SKILL.md) | Converts messy context into a structured review record. | Raw names, URLs, notes, snippets, source metadata. | Keeps ambiguity and review flags visible. |
| [Dedupe and history](skill-packs/dedupe-history/SKILL.md) | Prevents repeated records and tracks prior scans. | Domain-first dedupe, exact-name fallback, scan history. | Avoids over-deduping ambiguous records. |
| [Identity review assist](skill-packs/identity-review-assist/SKILL.md) | Checks whether an entity is real and correctly matched. | Identity status, confidence, reasoning, canonical domain. | Runs before enrichment so bad identities do not get amplified. |
| [Review queue routing](skill-packs/review-queue-routing/SKILL.md) | Moves records into explicit human-review states. | `needs_review`, `rejected`, `identity_confirmed`, `draft_ready`, `approved`. | Human review remains the gate for ambiguous transitions. |
| [Evidence contract](skill-packs/evidence-contract/SKILL.md) | Requires each stage to pass evidence, decision, confidence, and source URLs forward. | Structured claims, risks, confidence markers, source URLs. | Later stages do not re-infer from a thin prose summary. |
| [Enrichment](skill-packs/enrichment/SKILL.md) | Adds company summaries, fit signals, and opportunity context. | Website context, claim extraction, vertical interpretation. | Runs only after identity confirmation. |
| [Scoring and prioritization](skill-packs/scoring-prioritization/SKILL.md) | Turns evidence into priority and fit decisions. | ICP status, priority score, tier, signal reasoning. | Scores explain why a record should move forward. |
| [Draft preparation](skill-packs/draft-preparation/SKILL.md) | Produces evidence-grounded drafts. | Claims used, source URLs used, draft angle, draft risk. | Draft-only; no automatic sending. |
| [Draft quality review](skill-packs/draft-quality-review/SKILL.md) | Checks whether a generated draft is usable. | No invented urgency, no unsupported claims, preserve approved drafts. | Approved drafts are not overwritten by reruns. |
| [CRM handoff validation](skill-packs/crm-handoff-validation/SKILL.md) | Builds a minimal downstream payload after approval. | Stage gate, minimal payload, retryable sync status. | Sync only approved records. |
| [MCP tool-call wrapping](skill-packs/mcp-tool-call-wrapping/SKILL.md) | Wraps approved payloads for connector-style execution. | Server, tool name, arguments, approval metadata. | MCP does not bypass the approval gate. |
| [Sync reconciliation](skill-packs/sync-reconciliation/SKILL.md) | Compares review-state records against downstream system state. | Dry-run reports, candidate counts, queue status. | Preview-first before live writes. |
| [Structured logging](skill-packs/structured-logging/SKILL.md) | Records decisions and actions in machine-readable form. | Run ID, event type, decision, outcome, reviewer. | Logs status, not secrets. |
| [Reporting and digesting](skill-packs/reporting-digesting/SKILL.md) | Produces operator-ready summaries. | Daily/weekly summaries, exception reports, review packets. | Reports decisions and paths without raw sensitive data. |
| [Context filing](skill-packs/context-filing/SKILL.md) | Files answers, notes, or learnings into the smallest correct destination. | Inbox -> canonical note -> status log. | Prevents hidden memory from becoming the source of truth. |
| [Secret-safe handoff](skill-packs/secret-safe-handoff/SKILL.md) | Produces setup or review packets without printing secrets. | Present/missing state, placeholders, examples. | Never echo keys, tokens, or credential-bearing URLs. |
| [No-send boundary](skill-packs/no-send-boundary/SKILL.md) | Allows drafting and preparation without outbound transmission. | Draft-only states, approval gates, explicit send exclusions. | Sending is never implied by draft generation. |
| [Control surface](skill-packs/control-surface/SKILL.md) | Lets a human trigger, preview, or review automation from a safer interface. | Dry-run commands, status reports, review queues. | Control surfaces cannot skip approval states. |
