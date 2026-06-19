---
date: 2026-01-15
project: work-example
attendees: [Jane Doe, Chris Smith, You]
attendees_source: ingest-inferred
source: manual
tags: [meeting, work-example]
---

# Billing sync

## Summary
Weekly Platform sync. Focused on the [[billing-service]] retry bug and the Q1 migration.
Invoice retries can double-charge; fixing idempotency is the sprint's top priority.

## Decisions
- Idempotency fix is P0 this sprint. [[Chris Smith]] and [[jane-doe|Jane]] to pair on it.
- Q1 migration date holds (no change).

## Action items
- Implement idempotency keys on the retry path. (assignee: Chris)
- Review the backoff-config redeploy risk. (assignee: You)

## How things work (extracted explanations)
Retries currently replay raw events with no dedup key, so a redelivered event creates a
second charge.
> Merge target: work-example/systems/billing-service.md

## Open questions
- Do we backfill-dedup historical double charges, or only prevent new ones?

## Related
- [[jane-doe]]
- [[Chris Smith]]
- [[billing-service]]

## Raw transcript
- [[2026-01-15-billing-sync-transcript|transcript]]
