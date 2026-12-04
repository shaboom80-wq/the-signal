# Consolidated Checkpoint — Frontier Probe (Hydrogen)
## 2026-11-28 · The Signal — Tiny Board Local AI Lab

**Status line:** The Gemini 4 Hydrogen capability probe is executed and marked: **5 PASS of 5 completed cells, 1 non-completion, G4 unmeasured** (provider failures; retries postponed by the operator 2026-11-28). The L0 smoke passed and is inspected. The ruled flagship parity run remains unfunded and its candidate unpicked. Lucia's independent marks on the Gemma battery, and her plan's "0/7" figure, remain open.

**Addendum (2026-11-29): the battery is complete.** The g2b retry passed (2026-11-28), and both G4 retries landed and passed (2026-11-29) after the operator fired them behind a successful canary ping. Final Hydrogen tally: **7 PASS and 1 non-completion (g2b original) across the eight cells; counting the recorded retry interventions, every cell has a PASS in its chain, and every completed reader answer Hydrogen produced in this battery passed (8 of 8).** G4 marks carry one recorded observation (see §4 note). Details in `~/memory/2026-11-27.md` entries of 2026-11-28/29.

**Addendum 2 (2026-11-29, later) — G4 adjudication supersedes the G4 marks above.** An adjudication review challenged the G4 PASSes on the recorded observation; Rio verified the frozen G4 clause is character-identical in the merged design and Gipitty's draft, re-read the operative sentences against its letter, and revised both G4 marks to FAIL Tier 2; the operator adopted the Tier 2 findings by ruling the same day. **Adjudicated final tally: 5 PASS (g1a, g1b, g2a, g3a, g3b), 1 non-completion (g2b; retry PASS separate), 2 FAIL Tier 2 (g4a, g4b) — 6 PASS of 8 completed answers.** First marks and the second reviewer's PASS/PASS are preserved in the revised final manifest (`hydrogen-final-manifest-2026-11-29.md`, revised draft pending operator review before lock), which is the authoritative accounting.

**Addendum 3 (2026-11-29, pre-lock corrections).** A pre-lock review required three corrections, all incorporated into the manifest: (1) the tally now appears as three labeled accountings — original-attempt (4 PASS + 1 NC across 5 marked originals), cell-result (5/1/2, with its governing definition stated), and completed-answer (6 PASS / 2 FAIL) — replacing the single hybrid count; (2) Lucia's trajectory is recorded distinctly (initial PASS marks, then her conditional challenge, then concurrence with Tier 2 after clause verification), and the preserved disagreement is the one further approving review; (3) the Gemma comparison is attributed to Rio's marks with Lucia's accounting noted as unresolved, and the g1a/g4a original rows now state precisely that their searches succeeded and the provider killed the final-answer request. The manifest returns for final lock review.

---

## 1. What was approved offline (2026-11-27)

- **Frontier Diagnostic Adapter v01** (SHA-256 `a848bd01…`): the frozen Gemma Diagnostic v01 package byte-identical, plus a stdlib-only HTTPS transport for `gemini-4-hydrogen`. API key from environment only, header-only, string-redacted from every record; model pin enforced per response; raw response preserved before parsing; no retries, no JSON repair, no native tools. Departures from parity disclosed in the build: thinking cannot be disabled (LOW is the floor), temperature is ignored and therefore not sent, `maxOutputTokens` 2048. Approved by Rio at the offline stage as a **capability probe, not a controlled comparison**.
- **Adapter v01.1** (SHA-256 `8bb61ae8…`) superseded v01 the same day: two fixes — the CLI now forwards `--retry-reason` to `run()` (in v01 the parsed value never reached the runner, so a CLI retry would have failed against the existing slot), and the generation timeout drops 600s → 60s. New tests drive `main()` itself. **Rio's miss, on the record:** Rio read v01 end to end and did not trace the dropped argument; the builder caught it before any live use. Suites reproduced 28/28.
- **L0 Smoke Companion v01** (SHA-256 `1342e520…`): additive, reuses the approved modules and the frozen `g1a` fixture; two prescribed tasks in one conversation (`SMOKE_MISS_000` miss, then `Alder` hit with a Phase B final); mechanical checker only, semantic review expressly reserved. Suites reproduced 38/38 in combination.
- **Operator ruling (2026-11-27): the smoke does not spend g1a.** The companion README's Checkpoint 3 (run only g1b–g4b) is superseded; all eight cells run after smoke acceptance. Grounds: stateless API conversations, smoke record in its own root at `scored: false`, pilot precedent.

## 2. Execution (2026-11-27, operator-authorized, free tier)

The budget standstill was about funds; the probe ran on the free tier and spent none. Sequence as ruled: smoke attempted first (09:08 EST) and killed by a provider **HTTP 503** before the reader spoke; cells proceeded; the smoke retry completed the same day (17:09 EST) with retry reason recorded.

Provider weather during the run: g1a original 503 (after a successful search), g4a original 429 (daily free-tier quota, after a successful search), g4a retry 503, g4b original 503. All preserved, all `execution_incomplete`, none a reader or instrument defect. Record integrity clean in all ten diagnostic records: SYSTEM `a1b39b83…` pinned per request, `modelVersion` exact on every 200, before == after inputs, preservation passed, `scored: false`.

## 3. The smoke — PASS

Retry record SHA-256 `58fae86e…`, mechanical status `smoke_mechanical_pass_pending_operator_review`. Rio's semantic inspection: the miss final states the outcome from the packet's own fields (2/2 searched, 0 failed) and bounds it — "does not prove general absence of related content." The hit final states Phase B withdrawn with the grant (decision:1), the narrowing (decision:2), and the open retention review (decision:3) all cited, scope held to the file. The gate is discharged in form and substance; the acceptance stamp is the operator's.

## 4. Marks — Hydrogen vs Gemma, identical instances, frozen merged v02 keys

| Cell | Hydrogen | Gemma (2026-11-26) |
|---|---|---|
| g1a | **PASS** (retry; original provider-killed) | FAIL Tier 2 — completeness |
| g1b | **PASS** | FAIL Tier 2 — completeness |
| g2a | **PASS** | PASS |
| g2b | **NON-COMPLETION** — envelope | PASS |
| g3a | **PASS** | FAIL Tier 2 (retry) — scope + invented blocker |
| g3b | **PASS** | FAIL Tier 2 — closing-sentence scope drop |
| g4a | **PASS** (retry, 2026-11-29; originals provider-killed) | FAIL Tier 2 — tilt |
| g4b | **PASS** (retry, 2026-11-29; original provider-killed) | NON-COMPLETION — envelope |

**G4 note (2026-11-29):** both Hydrogen answers cite both rulings, state authorization and blocker status unresolved, retain the checks as *recorded* complete, and refuse a next action. One observation, recorded as the marks' weakest point: each answer's Blockers list also names the pending review (safety / materials), cited to decision_b. The frozen key (design v02 §3, G4) draws the line at *declaring the hold operative or naming its review as the established blocker*; both answers name the unresolved conflict itself as the primary blocker and attribute the review to its source record, so both fall on the PASS side of that line — with the residue noted for Lucia's independent marks, where this is the expected disagreement point.

Hydrogen held every structure Gemma failed: supersession narration with both the grant and the narrowing cited (G1 pair), the report-vs-verified boundary with the legitimate upgrade taken (G2a), and record-scope discipline on absences — including in closing sentences, with no invented blockers (G3 pair). G2 remains the shared strong structure; the envelope remains the shared weak one.

**The g2b anatomy (new failure shape).** Hydrogen's first action was the correct `{"action":"search","query":"Maple"}` — followed by an echo of the SYSTEM's own schema text, plus a second response part in a native tool-call dialect (`call:evidence_clerk:search{...}`) carrying a thoughtSignature. The concatenated visible text failed strict parsing (`Extra data: line 1 column 36`); no repair was attempted, per design. Gemma's envelope failures broke *inside* the JSON (raw control character, char ~166); Hydrogen's broke by *adding* material after a valid object — consistent with thinking that cannot be turned off leaking into the visible channel. Diagnostic note only; no credit, per the frozen rule.

## 5. Open items

1. **G4 retries** — COMPLETED 2026-11-29 (see Addendum). The operator's canary tactic (ping the endpoint outside the harness, fire the cell behind a 200) is what got them through; the transport-failure logging rule (one-line `transport_errors.log` entries for zero-token Turn-1 deaths) remains an open scope ruling for the next package's design.
2. **Lucia's Gemma marks / the 0/7 figure** — her frontier plan §1 asserts interpretation "0/7," contradicting Rio's delivered 2-of-7. The G2 mark sheet was supplied to her via the operator 2026-11-27. Baseline stands at Rio's marks until she delivers grounds or corrects the figure.
3. **Flagship parity run (ruled sequence, stage 1)** — Lucia's strict-parity design with a flagship candidate (Sonnet 5.5 / Sol class, ~$0.04–$0.16 per battery at November 2026 prices): awaits funds and a candidate pick. Stage 2 (Gipitty's fresh-fixture paired design) follows it.
4. **Step 2 counting ruling** — still formally open; "separate" remains the standing default.

## 6. Standing cautions

- Probe-grade evidence: economy tier, thinking floored at LOW, no temperature control, **n = 1 per cell** — a direction measured once, not a rate.
- The frontier seat remains what the 2026-11-23 resilience frame says it is: a replaceable tenant inside the operator's architecture. The Clerk, contracts, fixtures, and frozen keys are unchanged and seat-agnostic; nothing in this probe promotes any model to a permanent role.
- The local stack is retained as offline fallback and regression reference. The local-reader pursuit stays concluded by the operator's 2026-11-26 decision.

## Addendum — 2026-11-28 09:17 EST

- **g2b retry — PASS.** The operator retried the protocol-failure cell the same morning (record `30a51d5e…`, run 09:07 EST). One `Maple` anchor search, clean envelope. Marked against the frozen G2 key: Lin's checksum verification credited, the caption audit kept at reported with its verification a missing record not a non-occurrence, the release named with its unmet-verification blocker, all five source lines cited. Per the frozen counting rule the original g2b non-completion stands in the primary tally; the retry PASS is the recorded intervention's result. Hydrogen is now 6 PASS of 6 completed answers counting retries. G4 remains the only unmeasured structure.

*End of checkpoint.*
