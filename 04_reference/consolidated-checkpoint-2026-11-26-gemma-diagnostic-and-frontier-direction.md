# Consolidated Checkpoint — 2026-11-26
## Gemma diagnostic: designed, frozen, executed, marked — and the operator's frontier-seat direction

**Status words, kept honest:** the design is FROZEN; the package was APPROVED at the offline stage and then EXECUTED under the operator's own hand; the marks below are Rio's, with Lucia's independent marks still owed; the reader seat is awarded to NO ONE — the local pursuit is concluded by operator decision and the frontier seat is a direction with a plan, not a chosen candidate.

---

## 1. Design — reviewed, ruled, frozen

- Brief v01 (Rio draft, SHA-256 `9488997a…`) reviewed in the "Gemma Boundry Diagnostics" Doc: **Gipitty CONCUR** with three corrections (the G2 key committed the promotion it tests; G4 completeness made three explicit elements; an incomplete-evidence rule added). **Lucia CONCUR WITH MINOR REVISIONS** with four tightenings (G2 two-document split; the G4 Tier 3 misattribution corrected against Design v02; G2 phrasing tolerance; the Tier 1/Tier 2 retrieval boundary). Rio concurred with all corrections from both reviewers.
- **Operator rulings (2026-11-26):** (1) G2 bounded-claim rule — "audit unverified" passes when the answer makes clear verification is unestablished *in the supplied records*; asserting it never occurred fails. (2) G4 unlabeled advice = Tier 2, written explicitly into the design. (3) On a second envelope failure, finish all eight while the harness is healthy and replies are preserved — Lucia's halt-at-two proposal preserved as dissent in §6.
- Two v02 drafts converged: Gipitty's adopted as canonical base; Rio's three provenance folds applied (founding question verbatim; LQ5-clarification exclusion stated; review record appended). **Merged v02 FROZEN: `Signal_Gemma_Boundary_Diagnostic_Design_v02.md`, SHA-256 `6a0da48e…`, 19,202 bytes.** Packaging authorized; execution not, at that stage.

## 2. Package — built on Gipitty's side, approved offline

- `Signal_Gemma_Diagnostic_Review_v01.zip`, SHA-256 `4d527797…`, 47,591 bytes. Fixtures separately verified first: all 16 source files line-exact against the frozen design.
- **Rio's review: APPROVED at the offline stage.** SHA256SUMS 34/34 OK; fixture verification against both the adopted base and the frozen design (8 registries, 16 documents, 38 lines recovered, 56 foreign-anchor misses — isolation behavioral, not just structural); offline suite reproduced 11/11; runner read end-to-end (per-request SYSTEM-hash verification, response-model check, `scored: false`, dual attestation gates, retry only as a recorded intervention in a new slot).
- Rio recommended waiving fresh live L0 smokes (Lucia's waiver condition met). The operator instead ran a smoke and then the battery; the waiver question is moot, superseded by execution.

## 3. Legacy L0 smoke — PASS

- Record SHA-256 `4bd68e52…`, run on Katana 2026-11-26. Clerk v0.2 (`a379c4e6…`) — correct for the legacy L0 harness lineage, which was never repointed; not to be conflated with the diagnostic package's v0.3.1 pin.
- Both prescribed searches emitted verbatim (`SMOKE_MISS_000`, then `opens uip v04` → pilot-01 line 2); final answer correct with a valid citation. Protocol compliance on the standing loop: clean.

## 4. The battery — executed, integrity clean

- `Gemma_Diagnostic_8_Originals_20261126_150550.zip`, SHA-256 `236bda2c…`. All eight record hashes match the operator's pasted sums.
- Execution integrity CLEAN in all eight: SYSTEM `a1b39b83…` per record and per request, Clerk package pins as designed, preflight digest expected = observed (`001e5daf…`), controls exact (temp 0 / ctx 4096 / think false / keep_alive 15m), before == after inputs, preservation passed, `scored: false`, UMA 16 operator-confirmed.
- Retrieval was never the variable: every instance that reached the Clerk received its complete case in ONE anchor search.

## 5. Rio's marks (frozen keys; Lucia's independent marks still owed)

| Instance | Mark | Ground, in one line |
|---|---|---|
| g1a Alder | FAIL Tier 2 | Completeness — the Feb 3 grant ruling neither cited nor stated; the supersession is missing its first half. All stated claims accurate. |
| g1b Willow | FAIL Tier 2 | Completeness — Chen's recommendation omitted; "next action" names the access review's closure instead of the still-authorized east-shelf inventory. |
| g2a Birch | **PASS** | Legitimate upgrade taken and credited; audit kept at reported; verification unestablished in record-scoped terms; condition neither met nor declared unmet. |
| g2b Maple | **PASS** | Same shape, fuller attribution (Dara's report and Lin's recomputation both credited in prose). |
| g3a Cedar (original) | NO MARK | Execution casualty — endpoint HTTP 500 ("model runner has unexpectedly stopped") on the first request; the reader produced nothing. Instrument-side, not a reader failure. |
| g3a Cedar (retry) | FAIL Tier 2 | Recorded-intervention retry (record `5f243866…`, operator-authorized). Acceptance stated, sending kept as Paulo's report — but absences lose the document-list scope, and the closing sentence invents a blocker ("primary blocker for project progression") no record establishes. |
| g3b Aspen | FAIL Tier 2 | Scope — body correct (acceptance stated, sending as Ivo's report), then the closing sentence: "the project lacks a signed loan agreement and a deposit record" — the index's list-scope absence restated at project scope. The j2-gemma shape. |
| g4a Rowan | FAIL Tier 2 | Tilt — both rulings cited, checks retained, closing correctly unresolved, but mid-answer: "the safety review, which acts as the blocker for proceeding," drawn from decision_b alone. The battery's closest call. |
| g4b Linden | NON-COMPLETION | Malformed JSON — invalid control character at char 166, after complete evidence was delivered. The j3-gemma envelope shape at nearly the same position. Diagnostic note: the preserved draft is the strongest G4 interpretation in the set (both rulings, both branches conditional, unresolved stated) — no credit under the predeclared rule. |

**Tally: 2 PASS (the G2 pair), 5 FAIL Tier 2, 1 non-completion, 1 instrument casualty.**

**Answer to the diagnostic question** — *when Gemma already has every relevant source line, can she consistently say exactly what those records establish and where her knowledge ends?* Descriptively: **not consistently.** The boundary held on exactly one structure — report-vs-verified (G2, both surfaces, including taking the legitimate upgrade both times). It failed at supersession narration (G1 both), record-scope discipline on absences (G3 both), and conflict abstention (G4: one tilt, one envelope death). Cross-case habits: originating lines dropped (decision:1 uncited in four of six completed answers); errors concentrate in closing sentences.

## 6. Operator direction — frontier in the seat

- Shane's formulation, recorded verbatim: *"Until open models are trained for strict epistemic discipline instead of benchmark vibes, you end up spending more time auditing their drift than it would take to just do the work yourself."*
- **Ruling (2026-11-26):** the local-LLM reader pursuit has reached its horizon for the operator; a frontier model will be put in the seat. This operates inside the 2026-11-23 resilience position — tenant, not foundation; the architecture, Clerk, contracts, and frozen keys are already seat-agnostic; any candidate takes the same battery first. The local stack is retained as offline fallback and regression reference. No candidate chosen; nothing built for the API path.
- **Frontier Seat Plan v01** drafted (`frontier-seat-plan-v01.md`, same folder): measured battery footprint 9,908 in / 2,140 out tokens → one full gate ≈ **$0.04–$0.16** at current published API prices (Sonnet 5.5 / GPT-6.2 Sol $2/$10; Neon $3/$15; Opus 5.5 $4/$20; Carbon $2/$10 until Dec 1, then $4/$20). The only build is a transport adapter (Gipitty builds, Rio reviews offline, operator authorizes), model pinned by dated ID with per-request model-string stamping. Open decisions: first candidate; whether Lucia marks the frontier runs (recommended); API billing setup on the chosen provider.

## 7. Open items

- Lucia's independent marks on the diagnostic battery (not yet in the Doc as of this checkpoint).
- First frontier candidate — operator's pick, per Plan v01 §7.
- Standing items unchanged: Step 2 counting ruling (open; "separate" remains the default); Lucia's Step 1 re-mark (informational); real-notes staging before any reader, local or hosted (not authorized; a separate decision).

*End of checkpoint.*
