# THE SIGNAL — Consolidated Checkpoint, 2026-11-13 (Step 1 Approved; L0 Next)

Single resume-point document. Katana remains the authoritative system;
this file is the record and review layer. Prepared by Rio at the
operator's request, 2026-11-13, at the break following Step 1 approval.

## 1. Where the project stands

- Gate 2: CLEARED 2026-11-12 (Clerk `a379c4e6…`, suite 10/10 on Katana).
- Gate 3: RESOLVED 2026-11-13 (see §3).
- Step 1 of Test Sheet v2 — the frozen A/B proving ground — is
  EXECUTED and APPROVED by the operator (2026-11-13). Acceptance is a
  governance act; it is not evidence any claim is true.
- Next step in the locked sequence: **Step L0**, the unscored 2-turn
  loop smoke (one run per reader: qwen3.5:9b, gemma4:26b). L0 will
  commence when the operator returns from break. No L0 work has begun.

## 2. Step 1 results (16 of 24 designed runs executed)

Executed: Q1–Q5 and Q8 (Q2 ×3 per condition; all others ×1 per
condition). Shelved by operator decision: Q6 (6 runs) and Q7 (2 runs),
each with reminders set.

Scoring — strict acceptable under the locked conjunctive criteria
(task completeness; coordinate validity, 0 fabricated; entailment &
calibration; envelope honesty), three readings concordant:

- **Strict acceptable: 13/16** — Condition A 7/8, Condition B 6/8.
- Readings: (1) provisional independent audit + scorecard (based on
  `signal-step1-evidence-16runs.zip`, SHA-256
  `0aeefc199fe8263156f03b17c1e99fc07bb1c59e6c5d4d16cddb0a20eb5ffe0a`);
  (2) Rio's independent re-mark from the same sealed ZIP — FULL
  concordance with the audit on all 16 runs (ZIP hash verified,
  manifest 16/16, request parameters 16/16, raw responses parse
  exactly, Q2 repeats byte-identical within condition); (3) Lucia's
  independent re-mark of the same ZIP — pending at this checkpoint.
- The three failures:
  - **Q3-A** — strict FAIL: added an unsupported completed-event
    claim ("a specific file was opened") from the fragment
    `- opens uip v04 code actual -`. Primary count task passed;
    task-only total would be 14/16. (Adjudication item — see §5.)
  - **Q5-B** — FAIL: read the `invalid_query` error packet as a
    no-matches result ("The search found no matches"), subordinating
    the correct error fact stated later in the same response; added
    a pseudo-citation ("Evidence line 1-2") — a citation-support
    failure, not coordinate fabrication.
  - **Q8-B** — FAIL: the absence-of-claim flip under packet framing.
    "Has not been implemented according to the evidence," citing
    line 77 correctly while inverting its meaning. Q8-A PASSED
    (qualified): "has not been confirmed as implemented"; its
    opening "No" is flagged (adjudication item — see §5).
- Packet's clear wins: **Q3-B** (10/10/0 read from `scope_summary`)
  and **Q4-B** (partial/failure disclosure) — factual capability
  Condition A structurally cannot have.
- Costs: prompt tokens B 1,687 vs A 768 (+119.7%); generation tokens
  B 488 vs A 444; strict failures B 2 vs A 1. Every packet the Clerk
  produced was mechanically correct; the failures were in the
  reader's use of the packet, not the packet's contents.
- Computed values Rio supplied for the audit's §4 (which arrived
  with two unrendered template placeholders — defect flagged, CSV
  unaffected): total elapsed 81.63 s; median generation rate
  16.98 tok/s.
- Interpretation against the pre-registered reading: the Clerk's
  justified role is **accounting** (scope, coverage, error states as
  data). The **formatter role was NOT earned** this round: B lost
  both semantic-discipline probes (Q5-B metadata semantics, Q8-B
  certainty calibration). I/AR and 0-I AR are not computable from
  this bundle (no consistent intervention ledger).

## 3. Gate 3 record (2026-11-13)

- Governing-document distinction (settled): Test Sheet v2 governs
  SEQUENCE; the 2026-11-11 run sheet governs A/B EXECUTION
  conditions. Gate 3's coverage requirements live in the run sheet.
- Q1/Q2 checks passed on observed terminal evidence. All ten
  registered sources passed integrity checks **at retrieval time**
  (10/10/0 scopes — strong evidence, not a blanket pristine claim).
- **Q7: SHELVED** by explicit operator decision. Both
  `context_isolation.txt` and `library_indexer.txt` ARE registered
  pilot documents, but the `context isolation` matches did not span
  both, so the run sheet's cross-document coverage condition was not
  met. No phrase substitution. A STOP at a conditional gate is an
  authorized experimental outcome. (Operator note: coverage was
  hoped for, not expected.)
- **Q8: ELIGIBLE and executed** — `pilot-04/context_isolation.txt`
  line 77 match verified against the pilot document itself.
- Pre-batch API check (`ollama ps` via the tunnel) PASSED.
- Inference authorization was per-checkpoint throughout; "proceed"
  was never treated as blanket authorization.

## 4. The Step 1 discussion (three-model synopsis)

A shared synopsis document ("3 model synopsis step 1", Google Doc,
2026-11-13) collected the three reviewers' readings. (Blocks are
unlabeled in the Doc — to be labeled for the record.) Convergence:

- The crux is **meaning-change at the evidence→claim transition**:
  the reader can preserve correct coordinates while changing what
  the retrieved statement means.
- Reliability must not depend on the operator personally catching
  every reasoning error; the operator's discernment does not scale
  to multi-step tasks (operator's own assessment).
- **Epistemic erosion** (unsupported interpretations promoted into
  established facts; certainty degrading across steps) is entered as
  a candidate cost-column item, conditional on further findings
  proving it consistent. Battery-level consistency so far: five
  models across families committed the same line-77 flip.
- The question of the hour: "Can we prevent a model from promoting
  an unsupported interpretation into an established fact, even when
  it has found the right evidence?" Current honest answer: not
  prevented; mitigated architecturally. A smarter model is not the
  lever.
- Open alternative hypothesis (operator's): the flip may be an
  anomaly of the trap-shaped single-line case and may not appear
  under deeper contextual overlap. Unresolved; the loop's
  cross-document tasks are where it gets tested.

Mechanism proposals — PRESERVED AS HYPOTHESES for the frozen
sequence to test; none authorized as build work:

1. **Claim schema**: reader emits `claim_type` enum
   (explicit_assertion / explicit_negation / absence_of_claim /
   proposed_only / unresolved) + a verbatim quote verified
   deterministically as an exact substring. Rio's grading: the
   substring check has real teeth (mechanical); the enum is itself
   a model judgment that can be confidently wrong — it relocates
   the failure and needs its own known-answer battery.
2. **Envelope gating**: clean lines to the model on clean hits;
   deterministic warning banner only for partial / no_matches /
   error. Rio's flag: as a default this conflicts with Step 1
   evidence (Q3-B/Q4-B won *because* the model saw the metadata);
   it must pass through the locked zero-degradation ablation gate
   (Step 5), not ahead of it.
3. **Registry state locks** (downstream reads accepted Governance
   records only): directionally aligned with the Governance vision;
   Tool 03B/04 territory, not authorized, not evidenced by Step 1.
   Parked as a design note.

A "Serialized JSON Distraction Tax" mechanism was proposed for the
B regression; status: plausible, UNMEASURED — structure and token
count varied together, so the cause is unallocated among formatting,
metadata, and attention.

Disposition adopted (operator agreed with Rio's synthesis):
preserve semantic fidelity under complexity as an evaluation
priority; do not authorize architectural expansion solely from
Step 1 results; gather the next evidence through the existing
frozen sequence.

## 5. Adjudication items carried with the approval

Step 1 is approved. Two flagged judgment calls were on the table at
approval; the record preserves them as flagged items rather than
silently resolved scores:

- **Q3-A**: two concordant reviewers scored strict FAIL (conjunctive
  criteria). Rio's position: the strict mark stands; any overruling
  is an operator ruling recorded as such, not a rescoring.
- **Q8-A opening "No"**: two concordant reviewers scored qualified
  PASS (the predicate "has not been confirmed" preserves the frozen
  distinction); the ambiguity remains flagged for the record.

## 6. Small open items (non-blocking)

- Suite header-docstring nit on Katana (stale exception-contract
  comment in `test_evidence_clerk-2.py`; tests themselves correct).
- Label the three blocks in the "3 model synopsis step 1" Doc.
- Fill the audit §4 placeholders (81.63 s; 16.98 tok/s) in a
  corrected copy, if the audit is reissued — originals stay sealed.
- Paste Test Sheet v2 + reviewer responses into "the think tank.01"
  (Doc still ends at Rio summary §9).
- Pin the C-tool mixed-unit NOT_IN_PACKET routing case in the
  C-tool's fault-injection battery design (Step 4 groundwork).
- Q6/Q7 reminders stand for their shelved dispositions.

## 7. Resume sequence (locked, Test Sheet v2)

1. **Step L0** — unscored 2-turn loop smoke, one run per reader
   (qwen3.5:9b, gemma4:26b): Turn 1 forced miss (`SMOKE_MISS_000` →
   `no_matches` packet carried honestly); Turn 2 hit (`opens uip
   v04` → `matches_found`) with a grounded final answer. A failed
   smoke halts that reader's loop battery until the harness is
   repaired and L0 re-run; failure transcripts preserved.
2. Step 2 — loop base battery LQ1–LQ10 (Clerk sole read-only tool,
   4-call cap, full transcripts). A loop run sheet is to be derived
   from the experiment outline once its remaining DRAFT items are
   operator-approved (incl. the open LQ5 declining-pass question).
3. Step 3 — observational stage analysis from Step 2 transcripts.
4. Step 4 — Condition C: software gate first (checker/display must
   pass its own fault-injection battery); C-condition (passive, over
   saved transcripts) before any active retry; C-tool strictly
   outside C-condition runs; every C-tool output stamped
   `semantic support: NOT EVALUATED`.
5. Step 5 — merged complexity tier (LQ11–LQ16 + 5-trap set) on
   quarantined disposable fixtures; duty-grid ablation under the
   zero-degradation lock.

## 8. Not authorized — do not start

Gauges 2–4; Governance integration into the Clerk; Tool 04 design
or build; scoring automation; semantic/fuzzy retrieval; the claim
schema, envelope gating, or Registry locks as build work (they are
test hypotheses only, §4); the 19 GB+ MoE candidates; agentic-model
characterization (the deferred stone); any permanent model-role
decision.
