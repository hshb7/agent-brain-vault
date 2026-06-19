---
project: work-example
status: active
tags: [project, work-example]
---

# Payments reliability (epic)

## Goal
Eliminate double-charges and make the billing retry path safe to scale.

## Status
In progress — idempotency fix is the active P0 (see [[2026-01-15-billing-sync]]).

## Workstreams / tickets
- Idempotency keys on retry path — in progress (Chris)
- Backfill-dedup historical charges — not started, pending decision

## Related
- [[jane-doe]]
- [[billing-service]]
