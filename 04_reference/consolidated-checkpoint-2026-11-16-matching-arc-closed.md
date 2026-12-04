# Consolidated Checkpoint — 2026-11-16: The Matching-Policy Arc, Closed

Operator: Shane. Reviewers: Rio, Lucia. Bench: Gipitty.
All results below are separate from Step 2 totals unless a ruling says otherwise.

## The Clerk

- **v0.2** — `signal_evidence_clerk_v02.py`, SHA-256 `a379c4e69a419dd7ccf173415c622156f4bde824f9d276473623294497196930`. Clerk of record for every experiment through the case replay. Strict substring matching; receipt method `exact_substring`, `clerk_version` 0.2. Unchanged and preserved.
- **v0.3** — `signal_evidence_clerk_v03.py`, SHA-256 `2ae91c538820f43004d05950af2f958853ead569d4bb1a8c72cd2b62ad141610`. **Accepted by the operator 2026-11-16.** Contract: `search(query, *, case_sensitive=False)` — Unicode casefold matching by default (receipt method `unicode_casefold_substring_v1`), strict on explicit request (`strict_substring_v1`), `clerk_version` 0.3 stamped on every packet including errors; invalid mode returns `invalid_matching_mode` (method/case_sensitive null; query_text, scope, clerk_version retained), validated before query emptiness; only `query == ""` query validation, as in v0.2 (no strip, no type validation). Diff vs v0.2 confined to matching support and receipts.
- Live harnesses remain pinned to the Clerk of their own experiments. v0.3 has not been repointed into any harness outside the reviewed matching-comparison runner.

## Experiments accepted since the Step 1 checkpoint (2026-11-13)

1. **L0 + LQ1–LQ3 pilot** (v0.2, pilot harness `ffa815f9…`). Accepted 2026-11-15 as a completed experiment, failures intact: **8/10 acceptable** (Qwen 4/5, Gemma 4/5), counted separately from Step 2. LQ1 failed for both readers on self-service query formulation with no recovery attempt; LQ2 6/6; LQ3 2/2. Headline: the weak joint was choosing the search, not reading the packet.
2. **Recovery-guidance comparison** (v0.2, runner `be824a42…`; six conversations incl. two unscored L0 smokes). Accepted 2026-11-16. Fresh baselines reproduced the pilot LQ1 failures exactly for both readers (determinism confirmed). Treatment (explicit recovery guidance; Clerk, question, controls, cap unchanged): **task success 0/2 → 0/2; recovery behavior 0/2 → 2/2**. Both readers reformulated after the miss; neither ever varied case; Gemma calibrated throughout; Qwen's absence claim narrowed to the searched strings (qualified calibration pass). Rio's three initial overstatements were corrected by the bench and the corrections accepted and recorded: no general "shortening prior" (Qwen lengthened first); call count tripled but elapsed rose only ~1/3 (Qwen 9.59→13.66 s, Gemma 12.92→16.86 s); stopping in-cap is compliance, not proven restraint.
3. **Case replay diagnostic** (read-only; record `431fd718…`). Accepted. Strict predicate reproduced every recorded packet. Under Unicode casefold, `UIP`, `UIP v04`, and `UIP v04 code` each select exactly one line in the corpus — `pilot-01/katana_bash.txt` line 2 — with zero collateral hits in 438 lines; `opening the UIP v04 code` selects nothing under either rule (morphology, not case). Decomposition: Qwen's LQ1 failures were attributable to the matching contract on his chosen queries; Gemma's baseline failure to formulation plus stopping.
4. **Matching specification + v0.3 candidate.** Specification draft v01 (Gipitty, SHA-256 `91460773…`); Rio concurred with two additions (invalid-mode receipt retention; exact replay agreement required), both incorporated. Candidate verified: 20/20 offline tests (reproduced independently by Rio and on Katana, Python 3.14); real-snapshot verification (record `bba4d663…`) cross-checked firsthand — candidate strict equals v0.2 on the real corpus apart from the two declared receipt fields, candidate casefold equals the replay's selections exactly, before/after hashes identical.
5. **Live matching comparison** (v0.3 both arms, runner `18de18c6…`; flag + one truthful disclosure sentence the only condition differences; recovery guidance held fixed). Accepted 2026-11-16. Strict controls reproduced the recovery-treatment trajectories (Qwen identical sequence and calibration profile; Gemma identical, final answer word-for-word) — pause rule not triggered. **Strict 0/2; casefold 2/2.** Qwen hit on his first search (1 search total); Gemma's wording-bound first query missed under both rules and her second search hit. Both casefold finals cited the real document and line; zero fabricated coordinates. n=1 per cell; these runs characterized, no general rate claimed.

## Standing findings that survive this checkpoint

- Step 1's marks stand (strict 13/16; packet's accounting role supported, formatter role not earned), under the contract then in force.
- The crux is unchanged: reliability is decided at the evidence→claim transition. On the two live casefold runs, that transition was clean — with hit packets in hand, both readers cited exactly what the packets held.
- Determinism observations: identical prompts reproduced identical action sequences across runners and days in the pilot baselines and again in the matching strict controls. Formulation behavior remains condition-sensitive, not a stable trait.
- A tool can execute correctly and still be too brittle to be useful; instrument usefulness is a property of clerk × model × task. The strict contract's cost was measured, priced, and removed without touching the evidence chain (hashes, quotations, coordinates unchanged).

## Process notes

- **Inspect-before-proceeding compression (pattern, twice):** in both comparisons, the full schedule ran at the bench within minutes, before Rio's inspection of the gating step. Both times the pause trigger was absent and the comparisons stand; the protection is nevertheless operating after the fact. Future schedules should name bench-side inspection as the gate explicitly, or hold the gated step for reviewer inspection.
- **Connection-lifecycle finding (open):** the Clerk's `with sqlite3.connect(...)` pattern does not close connections; Python 3.12+ emits ResourceWarnings on garbage collection (12 captured in the snapshot verification). Inherited byte-identically from v0.2; no effect on any result; not repaired; any fix is a separate decision outside a matching-confined diff.
- **One unperformed verification:** Rio's local reproduction of the matching package's 26 offline tests was not done (a batch of package output tripped an automated safety flag; contents were treated strictly as review material). The captured 26/26 output and the Katana reproduction stand in its place.
- Lucia's concurrence on the specification and candidate is as reported through the bench; Rio's reviews were firsthand throughout.

## Open items

- **Step 2 counting ruling** for the pilot (and, by extension, the follow-up comparisons): still formally open; "separate" remains the standing default everywhere, including the runners' stamped `counting_disposition`.
- **LQ5 and LQ8 rulings** for the full Step 2 derivation (LQ1–LQ10) under the now-current contract — unaddressed by this arc.
- **Lucia's Step 1 re-mark** — pending, informational only.
- **Glenn / Circle of Logres thread** — parked: three-way production-prompt question and the re-check basis (warrants checkable against stored renderings, not against pages, per the WebFetch finding) await Glenn; the independent re-check of the 193 awaits Shane's go.
- **Bed-bug trap monitoring** — log numbers still unreported; Night 1 row remains open in the trap log.

## Not authorized

No new inference of any kind; no Step 2 derivation runs; no harness repointing to v0.3 outside a separately reviewed package; no Tool 04 work; no gauges 2–4; no new-model trials (LFM2.5-1.2B-Instruct and Qwen3.5-4B remain unevaluated candidates); no connection-lifecycle repair; no Clerk change beyond the accepted v0.3.
