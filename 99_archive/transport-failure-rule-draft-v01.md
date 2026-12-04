# Transport-Failure Rule — DRAFT v01
## For operator ruling · 2026-11-29

**Status:** DRAFT — not adopted, not built. This is the rule the operator
proposed ("why not one of these", 2026-11-29) for separating transport
failures from diagnostic runs. It applies to **future packages only**
(flagship parity run, stage 2) unless the operator separately rules that a
patch version of the current adapter adopts it mid-battery.

## The rule

A **transport death** is an attempt in which the first conversation turn
dies on an HTTP 429 or 503 (or a network-level failure) **before any
response containing model tokens is received**. No search was dispatched, no
reader output exists, nothing was scored. A transport death is not a run.

- It is recorded as **one line** in `transport_errors.log` beside the run
  root: a single JSON object per event — `timestamp`, `cell`, `attempt`
  (slot name had one been reserved), `http_status`, `elapsed_seconds`,
  `retry_reason`.
- It writes **no `record.json`** and appears in **no MANIFEST.json** entry.
  The log itself is the denominator: every transport death is countable,
  so a later PASS cannot be cherry-picked out of silent retries.
- Nothing else changes: the full record discipline stands for every other
  attempt.

## What still gets a full record (boundary cases)

- Any attempt that received an HTTP 200 response containing model tokens,
  even if the action failed to parse (the g2b original shape: valid 200,
  unparseable action — a reader event, full record).
- Any attempt that dispatched a Clerk search before dying (the g1a original
  and g4a original shapes: search through, final killed — a partial run,
  full record).
- Any transport failure with a **new error shape** (a status code or failure
  mode not seen before in the battery) — the first instance gets a full
  record so the new shape is preserved in detail; repeats go to the log.

## Why this shape

The preservation discipline has two jobs: evidence (learn from failures)
and accounting (keep the denominator honest so a retry-to-pass cannot be
silent). Transport deaths carry no evidence after the first few, so the
evidentiary job saturates; the accounting job is what the one-line log
preserves. The boundary is drawn where reader output begins — nothing the
reader said, or the Clerk returned, is ever reduced to a log line.

## Adoption

One decision, two scopes (operator's choice):
1. **Design it into the next package** (recommended) — the flagship runner
   ships the rule from the start, reviewed as part of that package.
2. **Patch it now as adapter v01.2** — a reviewed patch to the current
   adapter for the two remaining G4 cells; the current battery's earlier
   transport deaths keep their full records (no rewriting history).

*End of draft v01.*
