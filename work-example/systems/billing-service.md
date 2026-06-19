---
project: work-example
tags: [system, work-example]
---

# billing-service

The service that generates invoices and processes payments. Owned by the Platform team.

## How it works
Events from the order system land on a queue; the billing-service consumes them,
generates an invoice, and calls the payment processor. Failed charges go to a
retry queue with exponential backoff.

## Gotchas / operational notes
- Retries are **not** idempotent yet — a duplicate event can double-charge. Active fix.
- Config for backoff windows lives in a single env var; changing it needs a redeploy.

## Related
- [[jane-doe]]
