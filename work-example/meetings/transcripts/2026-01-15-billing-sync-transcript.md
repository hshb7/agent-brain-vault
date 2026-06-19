---
date: 2026-01-15
type: transcript
tags: [transcript, work-example]
---

# Billing sync — transcript

> Cleaned, speaker-attributed transcript. This is the raw source the meeting note is
> derived from. Example content below.

Jane: Okay, top of the list is the retry bug. Right now if an event gets redelivered we
generate a second invoice, which means some customers got double charged.

Chris: Yeah, there's no idempotency key on that path. I can add one — key off the order
ID plus the attempt number.

Jane: Let's make that P0 this sprint. Chris, pair with whoever has bandwidth. And the Q1
migration date is staying put, no change there.

You: I'll look at the backoff config — it's a single env var and changing it needs a
redeploy, want to make sure we're not blocked on that.
