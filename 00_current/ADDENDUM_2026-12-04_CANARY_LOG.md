# Addendum — 2026-12-04: the afternoon canary log, closing the correction note's open item

**Status of this note:** reviewer addendum by Rio, 2026-12-04. It closes the open item in `CORRECTION_2026-12-04_HR-01_ATTEMPT.md` ("whether a manual canary preceded the HR-01 attempt is not established"). It is now established.

## Evidence

- Canary log file: `orion_canary_20261202T214641457639Z.json`, SHA-256 `6861d48c06e01f256ab6006a3b73fd3767389fb9dc8d3d567610c36a0b24b274` (hash supplied by the operator; recomputed by Rio — exact match).
- Contents: timestamp `20261202T214641457639Z`, model `gemini-4-hydrogen`, purpose `Orion_Day1_preflight`, **http_status 200**.
- HR-01 started at 2026-12-02T21:48:19Z — 98 seconds after this canary. The sequence prescribed by Gate C (manual, separately logged canary, then the day's slots) was followed.

## Resulting state

- The HR-01 attempt was preceded by a passing manual canary, as authorized. The relayed account of the day (afternoon canary 200, then the run) is confirmed in full by the two records' own bytes.
- Two canaries now stand in the record for the pilot: 2026-12-02T04:28:27Z (503, SHA-256 `93ade6e3…`) and 2026-12-02T21:46:41Z (200, SHA-256 `6861d48c…`).

## The day-boundary question — RULED 2026-12-04

The two canaries share a UTC day (2026-12-02) but fall on different local days (Dec 1, 23:28 EST and Dec 2, 16:46 EST). The operator ruled on 2026-12-04: **the local planned execution day governs the one-canary-per-day rule.** Under that ruling, each canary stands on its own planned day — the 503 canary on Dec 1 local, the 200 canary on Dec 2 local — and the execution of 2026-12-02 was compliant with the canary rule as run. The facts above stand under either reading; the characterization follows the ruling.
