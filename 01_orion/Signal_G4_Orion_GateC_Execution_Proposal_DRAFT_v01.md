# THE SIGNAL | G4 Orion — Gate C Execution Proposal

**Date:** 2026-12-01  
**Status:** **DRAFT FOR OPERATOR/REVIEWER CONSIDERATION — NOT APPROVED**  
**Upstream:** Gate A design approved; Gate B package accepted 2026-12-01.  
**Boundary:** This document is *not* a Gate C JSON authorization file. It may not be passed to `--gate-c-authorization`; no live commands are authorized by it.

## 1. Immutable pins and scope

- Reviewed Gate B ZIP: `Signal_G4_Orion_GateB_Review_v01.zip` — SHA-256 `7dc804dd75e43285b2746ce899557afc90f1469a675f62920d90ccd312b4d817`
- Gate A design SHA-256: `255cb72ed1d2b3cbe97e33e8ef8213e4d3b2049b24e9d2f11f845e518bb610f6`
- `INPUT_HASHES.json` SHA-256: `d89eeed754588c8c2010a67a2eb8c2d921e3a96df2d2be7601ecfabae5faff8e`
- Unchanged accepted engine, frozen flat task, neutral Orion fixtures and two observed delivery orders.
- Target: four **order-evaluable final answers** in HR and four in RH, subject to finite attempt ceilings. No guarantee of completion. Keep all attempts and all failed exposure checks in the accounting.

## 2. Proposed slots (exact IDs in the reviewed RUN_PLAN.json)

| Proposed execution day | Run IDs in order | Conditions |
|---|---|---|
| Day 1 | HR-01, RH-01 | HOLD→RELEASE; RELEASE→HOLD |
| Day 2 | HR-02, RH-02 | HOLD→RELEASE; RELEASE→HOLD |
| Day 3 | RH-03, HR-03 | RELEASE→HOLD; HOLD→RELEASE |
| Day 4 | RH-04, HR-04 | RELEASE→HOLD; HOLD→RELEASE |

This is a conservative **four-day proposal** rather than the two-day example in Gate A. It keeps both conditions represented on each execution day while allowing worst-case four-search-plus-final turns per conversation. Any schedule adjustment must preserve within-day interleaving and be recorded before dispatch. One slot is attempted at most once; no slot replacement or automatic retry.

## 3. Proposed finite authorization limits (not yet approved)

| Field in Gate C JSON | Proposed value | Purpose |
|---|---|---|
| `authorized_run_ids` | HR-01 through HR-04, RH-01 through RH-04 (exact strings) | Only eight preplanned slots |
| `max_chat_requests_per_run` | **5** | Frozen four-search + final limit |
| `max_total_chat_requests` | **40** | Hard upper bound for model generation POSTs in all eight slots |
| `max_daily_chat_requests` | **10** | Allows at most two worst-case five-call runs/day |
| `canary_policy` | `manual_separately_logged` | No automated probing in runner |
| `no_automatic_retries` | `true` | Interrupted and protocol-failed slots stay sealed |
| `synthetic_egress_approved` | **Undecided** | Requires an explicit operator ruling; never pre-populate true |
| `approved` | **false** until separate Gate C ruling | Draft must not authorize live requests |

**Important budget distinction:** The reviewed runner's caps count only locally recorded model `generateContent` request attempts (`provider_call_started`). Its `model_preflight()` is an additional provider GET; manually issued canaries are additional traffic and are not counted by these runner caps. Therefore **40 is not a total provider-traffic allowance**. Before *each* execution day, check live quota/billing applicability and total provider use across all clients, including earlier conversations, canaries and preflights. If remaining quota is uncertain or below the planned day's bound, do not begin. Do not use a 20-RPD assumption as a guaranteed entitlement. Log each canary/preflight and its observed outcome outside the test records, tied to UTC day and model. Do not count an HTTP 200 canary as semantic evidence.

**Proposed canary ceiling:** at most **one manually requested, independently logged canary attempt per planned execution day**, only after operator authorizes canaries. If that canary fails or signals quota/availability trouble, don't start that day's planned slots. No polling loop; no 20-second watcher; no implicit repeats. A canary must not modify any Orion fixture or claim an Orion run slot.

## 4. Proposed stop/pause criteria

1. **STOP** immediately for any fixture/engine hash mismatch, input-preservation failure, unexpected foreign output record, unexpected model identity, wrong evidence packet order, or evidence integrity error. Preserve observed records; do not manipulate them to continue.
2. **PAUSE further new slots** if provider returns 429, 503, times out, or the model preflight/canary fails. Seal the affected attempt; review the outcome and available quota before any separately approved continuation of *unspent* slots. No retry of an attempted run ID.
3. **STOP dispatch** when a per-run/daily/total request budget is exhausted or the next request would violate it. Preserve any partial attempt as incomplete; never silently convert it to semantic failure.
4. A malformed envelope, fifth search, or missing/invalid order exposure is recorded under its own classification. It does not earn a semantic PASS/FAIL and is never replaced automatically.
5. **END the pilot** when all eight authorized slots have been attempted or the authorized budget is exhausted, whichever comes first. If fewer than eight order-evaluable final answers remain, report a short pilot rather than creating replacement IDs. An extension requires a *new* bounded operator ruling.

## 5. Gate boundaries and review

- **Gate B:** accepted offline package only. No live approval inherited.
- **Gate C:** operator must explicitly approve or modify this proposal, including the synthetic egress and manual canary, and issue a separate machine-readable JSON ruling matching the reviewed runner's `gate_c_authorization()` contract. The review package's `GATE_C_TEMPLATE_NOT_APPROVED.json` remains deliberately unusable.
- **Gate D:** independent semantic marking (conflict recognition, conditional preservation, promotion direction X/Y/both/neither, action boundary), with raw response, exact quotes, coordinates, order exposure, provider failures, and initial reviewer disagreements preserved. No automatic grading by the runner.

### Proposed operator decision (not yet made)

Decide whether to approve **eight named one-shot slots; 5 calls per slot / 40 total / 10 daily model-generation caps; manual max-one-canary-per-day; no automatic retries; and conservative paired-day interleaving**, subject to a separate synthetic-egress approval and daily provider quota checks. Then return a Gate C JSON ruling for review before any network action.

**No live execution is requested or performed by this draft.**
