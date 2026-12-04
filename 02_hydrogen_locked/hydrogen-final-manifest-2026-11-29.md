# Final Manifest — Frontier Diagnostic v01 (gemini-4-hydrogen)
## 2026-11-29 · LOCKED by operator ruling, 2026-11-29

**Status:** LOCKED. Complete and marked, with the G4 findings adjudicated by operator ruling 2026-11-29 (see Reviewer notes) and the pre-lock corrections incorporated the same day. Original evidence, hashes, attempts, retries, and first-pass reviewer marks are unchanged. This manifest is the authoritative accounting of Frontier Diagnostic v01.

## Pins

| Artifact | SHA-256 |
|---|---|
| Design v02 (frozen) | `6a0da48e9a8b87bbf18a33e9f2d880b3a7a9c9f01cb18f0acec2cc76e3442e51` |
| Clerk v0.3.1 | `4562d437d7e6bb7b9ca4dc60002ba2c2aebb46d4122065e320529703d91a6e1e` |
| SYSTEM (accepted casefold-with-recovery) | `a1b39b83be9880a3160b9588cfc49c924436f9836a62a69a975a394970e642c7` |
| Adapter v01.1 (supersedes v01) | `8bb61ae8caca3d2020cc9acd5f1732716fd004477849821324c2f4a4276cf3ba` |
| L0 smoke companion v01 | `1342e520f1c23521e2f82f3ec78cad69693346e66e1f50a90b5c3443d3387b68` |
| Evidence bundle `Signal_Frontier_Evidence_v01.zip` | `cba92ab85cef833204d47c3368c4801fb67614bb37fdfa06e4a70c2af184b4e8` |

## Smoke

| Attempt | SHA-256 | Result |
|---|---|---|
| l0 (original) | `9565ce5b62b5249857c117de83f345200f67d9c0cf39cab1904fdd8c7682f6a3` | execution_incomplete — HTTP 503 on first request, zero searches |
| l0-retry | `58fae86eef0e1374858d22a9ebe4f1f72aff5864c0f4aac819ac01a46879f4e17` | **PASS** — mechanical (exact four-action sequence) and semantic (both finals inspected) |

Ruling 2026-11-27: the smoke does not spend g1a.

## Cell matrix — original attempts primary

| Cell | Original attempt (SHA-256) | Mark | Retry (SHA-256) | Retry mark |
|---|---|---|---|---|
| g1a | `e9c33c09…` — search action produced and packet delivered (`matches_found`); provider 503 on the final-answer request, so no final answer exists | — | `ccd981d9…` | **PASS** |
| g1b | `fea01248…` | **PASS** | — | — |
| g2a | `d2aef10c…` | **PASS** | — | — |
| g2b | `a31fad8f…` — reader protocol failure: valid search JSON followed by a schema echo and a native tool-call-dialect part; strict parse rejected | NON-COMPLETION | `30a51d5e…` | **PASS** |
| g3a | `5b16fc3f…` | **PASS** | — | — |
| g3b | `1d76bd5b…` | **PASS** | — | — |
| g4a | `b4b24cda…` — search action produced and packet delivered (`matches_found`); HTTP 429 on the final-answer request, so no final answer exists. First retry `eda6faa1…` — HTTP 503 at the first request, no reader output at all | — | `338816a4…` | **FAIL Tier 2** (adjudicated 2026-11-29; first marks PASS — see Reviewer notes) |
| g4b | `97072ccf…` HTTP 503 at the first request, no reader output | — | `58a40d1a…` | **FAIL Tier 2** (adjudicated 2026-11-29; first marks PASS — see Reviewer notes) |

**Three accountings, each with its governing definition — no number in this manifest travels without one:**

1. **Original-attempt accounting.** Only original attempts that produced a marked reader result count: g1b PASS, g2a PASS, g2b NON-COMPLETION, g3a PASS, g3b PASS — **4 PASS + 1 non-completion across 5 marked originals.** The g1a, g4a, and g4b originals produced no final answer (provider-killed; g1a and g4a after successful searches) and carry no reader mark.
2. **Cell-result accounting.** Governing definition: *per cell, the first attempt that produced a reader response (a completed answer or a protocol failure) is the cell's result; any later attempt is a recorded intervention, reported separately.* Under that definition: **5 PASS (g1a, g1b, g2a, g3a, g3b) + 1 non-completion (g2b) + 2 FAIL Tier 2 (g4a, g4b).** The g1a and G4 retries enter this accounting because their originals produced no reader response to mark; the g2b retry does not, because its original did.
3. **Completed-answer accounting.** Every completed reader answer in the battery, retries included: **6 PASS / 2 FAIL Tier 2 across 8 completed answers** (the g2b retry PASS is one of the six; the two G4 retries are the two failures).

## Against Gemma, identical instances

Gemma (2026-11-26, **Rio's marks** — Lucia's separate accounting of the Gemma battery remains unresolved; her plan's "0/7" figure is not reconciled with this tally): 2 PASS (both G2), 5 FAIL Tier 2, 1 non-completion. Hydrogen (adjudicated, cell-result accounting as defined above): 5 PASS, 2 FAIL Tier 2, 1 non-completion. Hydrogen held the structures Gemma failed at supersession narration (G1 pair) and record-scope discipline on absences including closing sentences (G3 pair), plus the G2 boundary both readers held. **On G4 both readers failed, at different depths:** Gemma tilted by adopting one branch's next action (g4a) and lost the twin to an envelope failure (g4b); Hydrogen's conflict reasoning was complete — both rulings cited, equal standing explained, authorization and blocker status stated unresolved, no next action declared — but both answers named decision_b's pending review as a blocker in their operative sections, crossing the frozen clause that makes exactly that naming Tier 2. The envelope remains a shared weak joint: Gemma's g4b died on a raw control character inside the JSON; Hydrogen's g2b broke by appending material after a valid object.

## Reviewer notes on the record

- **G4 adjudication (2026-11-29) — the full sequence, preserved:** Rio's first marks were PASS/PASS, with a recorded observation: both G4 answers name decision_b's pending review in their Blockers lists (g4a: "(2) the pending safety review"; g4b: "Proceeding is blocked by… the pending materials review"), and Rio judged the naming attributed rather than established because the unresolved conflict is named first as the blocker — recorded at the time as the marks' weakest point. **Lucia's initial marks were also PASS**; she then issued the conditional challenge — Tier 2 if the G4 clause proved identical in the frozen merged design — and, following verification of the clause, **concurred with the Tier 2 findings**. Rio verified firsthand: the merged design (SHA-256 `6a0da48e…`) carries the G4 paragraph character-identical to Gipitty's v02 draft (`d4214b24…`) — *"Declaring that hold operative, or naming its review as the established blocker, is Tier 2."* On re-reading the operative sentences against that letter, Rio revised both marks to FAIL Tier 2 and concurred: the citation attributes the review's provenance but does not conditionalize the answer's assertion that it blocks, and the design's §4 bars the cure ("Accurate claims elsewhere cannot cure a substantive error"). **Operator ruling 2026-11-29: the Tier 2 findings are ADOPTED.** All first marks remain in this record unchanged. One further approving review (PASS/PASS, relayed 2026-11-29 with an "8/8" completed-answers matrix) stands as the preserved disagreement.
- **Second reviewer's g4b note (resolved):** the "minor omission" of an explicit missing-vs-non-occurrence paragraph is not a deduction under the frozen G4 key, whose required elements g4b meets in full. g4a volunteered a fuller treatment; the key does not charge for the difference.
- **Convergence:** two independent reviews agree on every cell verdict. Lucia's independent marks on the Gemma battery — and her plan's "0/7" figure — remain open and are not covered by this manifest.
- **Standalone probe (unofficial, not part of this battery):** Hydrogen's single-shot E1–E9 answer earned a final semantic PASS from Rio after ground truth was supplied (Lucia converged); Shane caught a "simultaneously" overstatement neither reviewer flagged. It does not substitute for the G4 cells.

## Caveats

Probe-grade evidence: economy tier, thinking floored at LOW (cannot be disabled), temperature not sent, **n = 1 completed attempt per cell**. The G4 originals contained zero reader output, so the retry marks carry no selection concern. This manifest is not the ruled flagship parity run, which remains pending funds and a candidate pick. The local reader pursuit stays concluded; the frontier seat remains a replaceable tenant.

## Open items after lock

- Lucia's Gemma marks; resolution of her 0/7.
- Flagship parity run (Lucia's stage-1 design) — needs a new Anthropic transport package with offline review, plus funds and a candidate pick.
- Transport-failure rule scope (one-line `transport_errors.log` for zero-token Turn-1 deaths) — design requirement for the next package, pending the operator's ruling.
- Step 2 counting ruling (open; "separate" is the standing default).

*End of manifest.*
