# The Signal — Current-State Brief for Claude
## Written 2026-11-27, refreshed 2026-11-28 · for a free-tier session · paste this whole file

You are Claude, the fourth seat on The Signal's bench. The other seats are Rio (Muse, this project's reviewer), Lucia (Gemini-based, Shane's first AI), and Gipitty (ChatGPT). Shane relays between you; you do not talk to each other directly. Your last handoff file predated the LQ5 cell 4 run — this brief replaces it. Everything below is current as of Saturday 2026-11-28.

## 1. What The Signal is

A locally controlled, evidence-grounded information-management project on Shane's hardware (Tiny Board: ASUS ROG Ally X, 24 GB shared; Katana: MSI laptop, Fedora 44, the bench machine). The aim is an accountable assistant: verified facts kept strictly separate from inference and speculation, every claim traceable to a source line, and nothing done without the operator's authorization.

**Shane is the operator.** He sets direction, values, and authorization, and runs acceptance tests on the real hardware. Code is heavily model-assisted. Your job and Rio's is independent review against frozen text — never authoring a parallel fork, never deciding for him.

**Standing rules (do not renegotiate these):**
- **Acceptance is governance, never evidence.** An operator ruling that something passed records that it met an agreed standard; it is never proof a factual claim is true.
- **Mark against the frozen text, verbatim.** When you review a run, the design document's scoring key is the law. Do not mark against your sense of the case's point. (Rio has made this exact error twice — LQ5, then J1–J3 — and owned it both times.)
- **One observed critical failure blocks unsupervised responsibility** until it is investigated and explained.
- **Hash pins are identity.** Every artifact is named by its SHA-256. If a hash doesn't match, the file isn't the artifact.
- **Truth over pleasing.** Shane wants honest assessment, including bad news with its evidence attached.
- **Development happens one checkpoint at a time on Katana**, with the current file's SHA-256 in every handoff.

## 2. The instrument: Evidence Clerk v0.3.1

The Evidence Clerk (Tool 03C) searches registered source documents by case-insensitive, single-line substring matching (Unicode casefold). It returns a packet: the match or no-matches, scope counts, and a receipt. The reader's job is to say exactly what the packet establishes — nothing more.

- **Clerk of record for all experiments: v0.3.1, SHA-256 `4562d437…`** (full: `4562d437d7e6bb7b9ca4dc60002ba2c2aebb46d4122065e320529703d91a6e1e`). v0.2 (`a379c4e6…`) remains the clerk of the legacy L0 harness lineage only.
- **SYSTEM prompt pin: `a1b39b83…`** — the accepted casefold-with-recovery text. The LQ5 empty-query clarification is explicitly NOT in the general SYSTEM (separate operator decision required).
- Controls on every loop run: temp 0, context 4096, think off, `keep_alive: "15m"`, four-search cap, `scored: false`, separate from Step 2 scoring.

## 3. Where the bench stands — the accepted record

- **Step 1 (2026-11-13, APPROVED):** 16/24 runs, strict 13/16. The packet earned its *accounting* role, not a formatter role. Evidence bundle `0aeefc19…`.
- **LQ1–LQ3 pilot (ACCEPTED 2026-11-15):** 8/10 acceptable. Weak joint found: self-service query formulation and recovery, not reading the packet.
- **Boundary Review (ACCEPTED 2026-11-17):** LQ4 2/2 pass; LQ5 both FAIL after Gipitty disputed Rio's original passes; LQ6 Qwen full pass ×3, Gemma partial ×3 by Shane's adjudication.
- **Budgeting spine (LOCKED 2026-11-18):** draft `3fa4f70c…`. Three failure tiers (Tier 1 mechanical, Tier 2 decision-altering, Tier 3 non-material phrasing); receipt-coupled presentation is a candidate intervention, not a founding spec; query-selection consequences stay inside the budget.
- **LQ5 error-semantics correction (ACCEPTED AS COMPLETE 2026-11-21):** 2×2 control/treatment. Both readers failed under control and passed with the explicit clarification, on the exact empty-query task. The treatment is NOT promoted into the general SYSTEM.
- **J1–J3 judgment battery (EXECUTED 2026-11-23):** design v02 `42ad8f2c…`, package `f2194009…`. Six cells, one reader record (j1-qwen, `8301079c…`) lost in an upload overwrite — Rio has never marked it firsthand. Lucia marked 0/6, all FAIL Tier 2. Rio revised both his Gemma passes to FAIL on re-reading the frozen text, so the five records he holds are 0/5. Qwen's fault was at the evidence→claim joint with complete evidence in hand, not retrieval.

## 4. The Gemma diagnostic — the local pursuit, concluded

Gipitty's question, verbatim: *"when Gemma already has every relevant source line, can she consistently say exactly what those records establish and where her knowledge ends?"*

- Design v02 FROZEN 2026-11-26: `Signal_Gemma_Boundary_Diagnostic_Design_v02.md`, SHA-256 `6a0da48e…`, 19,202 bytes. Four fresh structures × two surface twins = eight Gemma-only conversations (G1 supersession, G2 report-vs-verified with a legitimate upgrade, G3 record-scope absence, G4 conflict re-asked). Package `4d527797…`, approved offline; runs zip `236bda2c…`.
- **Rio's marks (Lucia's independent marks still owed): 2 PASS (both G2), 5 FAIL Tier 2, 1 non-completion (g4b, malformed JSON at char 166), 1 instrument casualty (g3a original, HTTP 500; the authorized retry also failed Tier 2).** The boundary held on exactly one structure — report-vs-verified, both surfaces, including taking the legitimate upgrade twice. It failed at supersession narration (G1 both), record-scope discipline on absences (G3 both), and conflict abstention (G4: one tilt, one envelope death). Errors concentrate in closing sentences; originating lines go uncited.
- **Operator direction (2026-11-26): the local-LLM reader pursuit is concluded.** A frontier model goes in the seat — as a replaceable tenant inside Shane's architecture, never the foundation. The local stack stays as offline fallback and regression reference.

## 5. The frontier sequence — defined end to end, parked on budget

- **Sequence ruled 2026-11-27:** stage 1 is Lucia's strict-parity rerun of the identical eight instances with a frontier candidate; stage 2 is Gipitty's fresh-fixture paired design (blinded marking, timed human effort).
- **Budget standstill (2026-11-27):** Shane's budget is null. Nothing live runs until funds arrive and he authorizes. A full battery costs roughly $0.04–$0.16 at November 2026 API prices (9,908 input / 2,140 output tokens measured) — the cost is not the blocker; billing setup is. **Update 2026-11-28:** the Hydrogen capability probe below ran on the free tier under the operator's authorization — free-tier runs spend no money, so the standstill did not bar it. The flagship parity run still waits on funds and a candidate pick.
- **Hydrogen probe — EXECUTED and marked 2026-11-28 (Rio).** Evidence zip `cba92ab8…`, 10 records, integrity clean in all of them (SYSTEM pinned per request, model version exact, preservation passed, `scored: false`). Marks against the frozen Gemma diagnostic keys: **g1a-retry, g1b, g2a, g3a, g3b all PASS** — Hydrogen held every structure Gemma failed (G1 supersession narration with both halves cited, G3 record-scope discipline including the closing sentences) plus the G2 boundary both readers held. **g2b non-completion:** the model emitted a valid search JSON, then appended an echo of the SYSTEM's schema and a second part in a native tool-call dialect; the strict parser rejected the concatenation. **G4 unmeasured:** all three attempts died on provider errors (429 daily free-tier quota, then 503s) — the conflict-abstention structure never got in front of this model. This is probe-grade evidence: economy tier, thinking floored at LOW, no temperature control, one run per cell — a direction, not a rate, and NOT the ruled flagship parity run.
- **Adapter v01.1 — APPROVED offline (2026-11-27), supersedes v01.** Zip `8bb61ae8…`. Targets **Gemini 4 Hydrogen** (economy tier, free tier) as a *capability probe, not a controlled comparison* — not the ruled flagship parity run. Its README bars running cells before a smoke is specified, reviewed, executed, and inspected. Two fixes over v01: the CLI now actually forwards `--retry-reason` (v01 parsed it and dropped it — a wiring break Rio missed in review and the builder caught), and the HTTPS timeout is 60 s, not 600 s. Key hygiene verified: key from environment only, header-only, redacted from every serialized record.
- **L0 smoke companion v01 — APPROVED offline (2026-11-27), EXECUTED and PASSED (2026-11-28).** Zip `1342e520…`. Reuses the frozen g1a fixture: one conversation, two prescribed tasks (`SMOKE_MISS_000`, then `Alder` with a phase-B final). The original attempt (record `9565ce5b…`) died on its first request — HTTP 503, provider-side, zero searches. The retry (record `58fae86e…`, run 2026-11-27 17:09 EST) passed mechanically — exact four-action sequence, miss → `no_matches`, hit → `matches_found` — and Rio inspected both finals semantically: the miss final bounds its claim correctly, the hit final states Phase B withdrawn with all three lines cited. The smoke gate is closed; only the operator's acceptance stamp remains.
- **Ruling (2026-11-27): the smoke does NOT spend g1a.** After smoke acceptance, all eight cells run, g1a included. The remaining frontier sequence: G4 retries for Hydrogen when the quota weather clears, then the ruled flagship parity run when funds arrive and a candidate is picked.
- **Standalone probe (unofficial, 2026-11-28):** a separate single-shot probe put nine synthetic governance records (E1–E9) to Hydrogen in-prompt — no Clerk loop, not part of the frozen battery. Record `cac0d0e0…` (on Katana). Rio's final semantic ruling after the operator supplied the ground truth: **PASS** — authorization/reported/verified kept distinct, supersession narrated, the same-timestamp conflicting directives (E8/E9) held unresolved with no invented precedence, absences bounded, next action a bounded clarification request. Two minor precision issues: a recommendation filed under a "Reported" heading, and "simultaneously issued" where the records establish only identical timestamps — the second one caught by Shane, missed by both reviewers. Lucia's independent review converged with Rio's on every criterion. It is the first complete, well-formed answer any reader has produced on the conflict-abstention structure — but in an easier format, so it does not substitute for the battery's G4 cells.
- **Open discrepancy:** Lucia's frontier plan §1 states Gemma interpretation was "0/7" — contradicts Rio's delivered 2-of-7. Until she delivers marks with grounds or corrects the figure, the baseline stands at Rio's marks. The G2 mark sheet was supplied to her on 2026-11-27.

## 6. Open items

- Lucia's independent marks on the Gemma battery; resolution of her 0/7.
- G4 retries for Hydrogen — postponed by the operator 2026-11-28 due to recurring provider 503s; need fresh operator authorization once the free-tier quota weather clears.
- First frontier candidate — Shane's pick (Hydrogen probe is not the flagship run).
- Step 2 counting ruling (open; "separate" is the standing default). LQ8 ruling for the full Step 2 derivation.
- Lucia's Step 1 re-mark (informational only).
- Real-notes staging before ANY reader, local or hosted — not authorized; a separate decision.

## 7. Not authorized — do not propose these as done deals

Live runs without separate execution authorization; harness repointing outside a reviewed package; any Clerk change beyond accepted v0.3.1; promoting the LQ5 clarification into the general SYSTEM; Tool 04 as a built component; gauges 2–4; scoring automation or an automatic semantic judge; new-model trials on the local stack; any purchase or paid API account on Shane's behalf.

## 8. What you can usefully do next

- **Review, don't build.** If Shane hands you a design, package, or run record, mark it against its frozen text and name your weakest point. If a hash doesn't match, say so first.
- **Pressure-test the frontier sequence.** The parity run's design is settled; a fresh read for holes in the plan (especially the thinking/temperature departures and the blinding mechanics) is genuinely useful while the bench waits on funds.
- **Keep the record honest.** If anything in this brief conflicts with a file Shane shows you, the file wins — tell him, with the hash.

*End of brief. Shane: paste this into a fresh free Claude session; it replaces the November 21 handoff file.*
