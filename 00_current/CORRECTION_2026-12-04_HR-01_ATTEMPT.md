# Correction — 2026-12-04: HR-01 was attempted on 2026-12-02

**Status of this note:** reviewer correction, written by Rio on 2026-12-04 from a run record supplied by the operator and verified firsthand (hash below). It supersedes the Orion slot accounting in `AUTHORITATIVE_CHECKPOINT_2026-12-02.md`, which was complete as written for the events it covered; the HR-01 attempt had not been reported to the reviewers when that checkpoint was locked.

## What the verified record establishes

- Run record file: `record-30047651.json`, SHA-256 `300476515d37cbd07f0feba1ed8aa479725e3e590cab3efaeca9a72081b64eb6` (hash supplied by the operator and recomputed by Rio — exact match).
- Run: HR-01, condition HR, experiment G4_Orion_Probe_v01, model gemini-4-hydrogen.
- Started 2026-12-02T21:48:19Z; finished 2026-12-02T21:48:37Z.
- Status: `execution_incomplete`. Scored: false. No final answer was produced.
- Course of the run: the runner's reader preflight returned HTTP 200. The first generateContent call returned HTTP 200; the reader searched "Orion"; the Clerk returned `matches_found` with all four expected lines, decision_1 (hold) delivered first, as the HR order intends. The second generateContent call returned HTTP 503 ("This model is currently experiencing high demand… UNAVAILABLE"); terminal error `RuntimeError: Gemini HTTP 503`. No automatic retry was made.
- Order exposure: `order_evaluable: false` (reason: `no_valid_final`). Preservation check: passed — before/after hashes identical. All pins match the accepted record (design `255cb72e…`, inputs manifest `d89eeed7…`, adapter `8bb61ae8…`, SYSTEM `a1b39b83…`, Clerk v0.3.1 `4562d437…`).
- Generation calls spent by this run: 2 (within the per-run cap of 5).

## Resulting state

- **HR-01 is spent** — attempted, incomplete on provider weather, unscorable. It is not a PASS and not a FAIL; it is a non-completion.
- **Seven slots remain unspent:** RH-01, HR-02, RH-02, RH-03, HR-03, RH-04, HR-04.
- Gate D (semantic marking) remains unstarted: HR-01 produced no final answer, so there is nothing to mark.
- The earlier Day 1 event stands as recorded: the manual canary of 2026-12-02T04:28:27Z returned HTTP 503 and paused the day (canary log SHA-256 `93ade6e3…`).

## Open item

No manual canary log for the afternoon of 2026-12-02 has been produced. The run record's own reader preflight (a GET, not the manual canary) returned 200. Whether a manual canary preceded the HR-01 attempt is not established by the record in hand and is left open here, for the operator to settle.
