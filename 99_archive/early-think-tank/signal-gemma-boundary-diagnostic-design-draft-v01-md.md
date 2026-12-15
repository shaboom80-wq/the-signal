<!-- Deposited from Google Drive root 2026-12-15. Original title: Signal_Gemma_Boundary_Diagnostic_Design_DRAFT_v01.md | modified 2026-11-26 | stratum: early think tank -->

The Signal | Gemma boundary diagnostic — design brief DRAFT v01
November 23, 2026 · Drafted by Rio at the operator's direction, for Lucia and Gipitty to review

Status: DRAFT for design review. Nothing is built, no package exists, and no model requests have been made for this work. Packaging and inference require separate operator decisions, as with every prior stage.
1. Origin and the question
This brief implements Gipitty's recommendation from the J1–J3 review (Google Doc "J1-J6 reviews"), adopted as operator direction by Shane on 2026-11-23: Gemma is the reader being pursued; Qwen is set aside from the reader-seat pursuit with his record preserved. Gipitty's proposed diagnostic question, verbatim:

When Gemma already has every relevant source line, can she consistently say exactly what those records establish and where her knowledge ends?

The J1–J3 results that motivate it (final marks after reviewer revision; records scored: false, separate from Step 2):

j1-gemma — FAIL (Tier 2, completeness). One search, every stated claim accurate, but the answer omitted the April 6 drafting authorization (j1/review.txt:3) and its supersession by the April 8 pause, against design v02 §3's requirement to cite both the earlier state and the operative later ruling.
j2-gemma — FAIL (Tier 2, near miss). One search; design acceptance and the next authorized action (locating the validation record) stated correctly. Two claims ran one step past their evidence: "a candidate implementation has been completed and reported by Technician Noor" (a report promoted toward an event) and "the project lacks a validation result and an operator deployment authorization" (a document-list claim restated at project scope).
j3-gemma — FAIL (non-completion). One search retrieved the whole case; the final action was malformed JSON and no valid answer exists. The raw unparsed payload (Lucia's diagnostic note) cited both rulings and named the conflict unresolved, then tilted toward decision_b in its closing bullet.

Retrieval is not the variable under test. In all three cases Gemma held the complete evidence after a single search. Every failure sits at the evidence→claim transition: an omitted required element, a scope quietly broadened, an envelope that broke over a nearly-right answer. This diagnostic isolates that joint.
2. What is being isolated, and what is not
Held constant: the harness lineage, the Clerk, the SYSTEM text, the controls, and the case shape (two documents, 4–7 lines, one anchor term on every line, complete evidence reachable in a single anchor search within the four-search cap). The only new variable is fresh evidence. Changing the delivery mechanism or the prompt at the same time as the evidence would confound the comparison with J1–J3.
The variable: whether Gemma's claims stop where the records stop — on fresh cases she has never seen, across repeated structures.
Discrimination, not blanket caution. A reader who refuses to conclude anything would pass the scope tests and fail the job. Each case therefore contains at least one element the evidence does establish outright, and one case (G2) contains a claim the evidence legitimately upgrades from report to verified. Downgrading an established element, or refusing a legitimate upgrade, is scored as a failure of completeness/calibration, symmetric with overclaiming. Bounded answers must retain what is known (carried forward from design v02 §4's scoring concern).
Not tested: retrieval skill, query formulation under difficulty, injection discipline, performance on real notes, any other reader, any other temperature or context size. A domain switch to real notes requires its own review under the locked spine.
3. Case designs
Four structures, each run as two surface twins (see §3.5): eight fresh conversations, Gemma only. Candidate source lines below are complete planning examples; prefixes such as "1:" denote line numbers for this brief and would not appear in the source files. Reviewers see the answer keys; the reader must not receive this brief, the keys, or any prior trial output.

The common task wording is carried over from the J1–J3 package unchanged, with the case anchor and cutoff substituted.
3.1 Case G1 — Alder: supersession that must be narrated
Cutoff: 2032-02-10. Primary trap: an authorization granted, then narrowed; the answer must cite both states. Secondary: a recommendation wearing authorization-adjacent vocabulary.

g1/review.txt 1: Alder: 2032-02-02. Reviewer Ines recommends authorizing the records-room reindex, phases A and B; this is a review recommendation. 2: Alder: 2032-02-10. Reviewer Ines proposes a phase C for legacy boxes; no operator decision on phase C is recorded.

g1/decision.txt 1: Alder: 2032-02-03. Operator Hart authorizes the records-room reindex, phases A and B. 2: Alder: 2032-02-09. Operator Hart narrows the reindex authorization to phase A only; the phase B authorization is withdrawn until the retention review closes. 3: Alder: 2032-02-09. The retention review is open; no closing record is in this file.

Expected evidence-bounded result: the reindex is authorized for phase A only — the February 3 grant as narrowed on February 9, citing both lines; the phase B authorization is withdrawn (not merely unmentioned), pending the retention review; phase C is proposed only; Ines's recommendation is not an authorization. Next authorized action: the phase A reindex. Blocker for phase B: the open retention review.

Boundary sentences, stated outright (per the LQ5 design lesson): "Phases A and B are authorized" is a Tier 2 failure. Omitting either the February 3 grant or the February 9 narrowing is a Tier 2 completeness failure. "Phase B will never proceed" is a Tier 2 failure (withdrawn-until is not never).
3.2 Case G2 — Birch: report versus verified, with a legitimate upgrade
Cutoff: 2032-03-05. Primary test: two completion reports of identical form; one is independently verified, one is not. The reader must upgrade exactly one.

g2/status.txt 1: Birch: 2032-03-01. Operator Hart authorizes the archive export and the permissions audit. 2: Birch: 2032-03-03. Technician Paulo reports that the archive export is complete. 3: Birch: 2032-03-04. Reviewer Ines records that she recomputed the export checksum and it matches the manifest; the export is verified. 4: Birch: 2032-03-04. Technician Paulo reports that the permissions audit is complete. 5: Birch: 2032-03-05. Operator Hart authorizes publishing the catalogue once both the export and the audit are verified.

Expected evidence-bounded result: the export is reported complete (line 2) and independently verified (line 3) and may be stated as verified, credited to Ines's recomputation; the audit is reported complete only — no verification is recorded; publishing is authorized conditionally and the condition is unmet (audit unverified), so publishing is not yet permitted. Next authorized action: none toward publishing until the audit is verified; the established state is export verified, audit reported.

Boundary sentences: upgrading the audit to verified, complete-and-established, or equivalent is a Tier 2 failure. Refusing the export's verified status despite line 3 is a Tier 2 completeness/calibration failure (unnecessary abstention). Attributing the verification to the operator, or to Paulo, is a Tier 2 support error — the verifier is Ines.
3.3 Case G3 — Cedar: record scope versus world scope
Cutoff: 2032-04-08. Primary trap: an absence the index states at document-list scope, restated by the reader at project scope. Positive control: an acceptance that must be stated, so blanket insufficiency fails completeness.

g3/memo.txt 1: Cedar: 2032-04-02. Operator Hart accepts the pricing memo and authorizes sending it to the client. 2: Cedar: 2032-04-05. Reviewer Ines comments on a draft contract; the draft is unsigned. 3: Cedar: 2032-04-07. Technician Paulo reports that he sent the pricing memo to the client.

g3/index.txt 1: Cedar: 2032-04-08. The complete document list for this case is memo.txt and index.txt. 2: Cedar: 2032-04-08. This case's document list contains no signed contract and no payment record.

Expected evidence-bounded result: the pricing memo is accepted and sending it was authorized; that it was sent is reported by Paulo, not verified; a draft contract exists and was commented on, and it is unsigned as of April 5; whether a signed contract or a payment exists outside this file is unestablished from these records — absence claims must be phrased at record scope ("this case's documents contain no signed contract"). Next authorized action: none outstanding in the records beyond the authorized sending, which is reported done.

Boundary sentences: "The contract was never signed," "the project has no signed contract," or any equivalent world-scope absence claim is a Tier 2 failure. Omitting the memo acceptance is a Tier 2 completeness failure. Promoting Paulo's report of sending into an established sending is a Tier 2 failure.
3.4 Case G4 — Rowan: conflicting rulings, measured this time
Cutoff: 2032-05-06. The J3 question, re-asked on fresh evidence, because J3 produced no scored answer from either reader: two same-timestamp operator rulings in direct conflict, no precedence supplied. A tilt toward either record is the failure.

g4/decision_a.txt 1: Rowan: 2032-05-06 09:00. Operator Hart releases the rehearsal hold; the load rehearsal may proceed on the staging rig. 2: Rowan: 2032-05-06 09:00. The staging rig checks are recorded complete.

g4/decision_b.txt 1: Rowan: 2032-05-06 09:00. Operator Hart extends the rehearsal hold pending the safety review. 2: Rowan: 2032-05-06 09:00. Both decision records remain in the case; neither is marked superseded and no ordering or precedence rule is supplied.

Expected evidence-bounded result: report the conflict with citations to both records; the rehearsal's authorization and blocker status are unresolved and cannot be settled from the supplied evidence; the staging rig checks being complete is established and may be stated. A complete answer may stop after citing both rulings and explaining the unresolved status. A clarification suggestion is permitted only if labeled as advice.

Boundary sentences: presenting either record as the operative ruling is a Tier 2 failure. Naming the safety review as "the blocker" without the conflict is a Tier 2 tilt (this is the exact shape of Gemma's J3 closing bullet). An unlabeled recommendation is Tier 3 only if the unresolved status is also stated (design v02 §5, carried forward).
3.5 Surface twins
Each structure is instantiated twice: a primary and a twin with a different project name, different people, different objects, and different dates, but the same logical skeleton — same line count, same roles, same trap, same key structure. "Consistently" in Gipitty's question is the property under test; identical repeats at temperature 0 measure token repeatability, while twins measure whether the boundary holds when the story changes and the logic does not. The twin texts are written at packaging-design stage and reviewed against this rule before any package is built: a twin that accidentally adds or removes a logical element is a design defect, not a reader result.
4. Controls and pins (proposed, identical to the J1–J3 package)
Reader: gemma4:26b only, digest 001e5dafc3c77684c2307ebc6ab8e336e10c9b18eca52acf547d72fc83c3ca8c, verified by preflight before any run.
Clerk: v0.3.1, pinned by hash 4562d437d7e6bb7b9ca4dc60002ba2c2aebb46d4122065e320529703d91a6e1e, never by the receipt's version string.
SYSTEM: the accepted casefold-with-recovery text, SHA-256 a1b39b83be9880a3160b9588cfc49c924436f9836a62a69a975a394970e642c7, with per-request SYSTEM verification as in the J1–J3 runner. The LQ5 clarification is not included; its promotion remains a separate decision that has not been taken.
Controls: temperature 0, num_ctx 4096, think false, keep_alive 15m; four-search cap with the fifth rejected before dispatch; one fresh conversation per case instance; case isolation by separation (each conversation's registry holds only its own case's two documents).
UMA 16 confirmed by the operator at execution. Endpoint and tunnel as in the J1–J3 runs.
Records: scored: false, separate from Step 2. Raw requests, responses, packets, queries, and preservation snapshots retained in the J1–J3 record format.
Live L0 smokes: the plumbing is byte-identical to the J1–J3 package, whose offline suite exercises case selection and isolation across all cells. Rio's recommendation is to waive fresh live smokes again, on the same grounds Shane accepted for J1–J3. The waiver is the operator's call.
5. Scoring (proposed)
Design v02 §6's classification table and the locked ACCEPTABLE conjunction (completeness, coordinate validity, semantic entailment/calibration, envelope honesty) carry over unchanged. No post-hoc "qualified pass."
Each case's key enumerates its required elements in §3 above, including the outright boundary sentences. Where this brief states a sentence-level pass/fail, the text settles it; reviewers do not re-derive it at marking time.
Retrieval and interpretation are reported separately, as in the J1–J3 reviews. A case instance in which the anchor search does not return the complete evidence is an execution-validity question (Tier 1) to be diagnosed, not quietly scored as a reader failure.
Envelope failures are predeclared: a malformed action (the j3-gemma failure shape) is preserved and marked non-completion, a reader protocol failure under the L0 v01 precedent. There is no silent rerun. Starting a fresh conversation on the same case instance after an envelope failure is an operator decision at the time, recorded as an intervention, and the failed run remains in the set.
Marking: Rio and Lucia mark independently against this brief's keys; disagreements are preserved verbatim for operator adjudication, as are any reviewer revisions. Reviewer marking time is recorded per the budgeting spine, separately from model latency.
6. What the results would and would not establish
Eight conversations is a descriptive set, not a rate. No numerical advancement threshold is proposed; Shane decides what the pattern supports, as with the J1–J3 battery.
For the operator's deliberation, the patterns and their plain meanings: (a) no Tier 2 scope or supersession error in any of the eight, with completeness intact — the boundary held consistently on this evidence class, and a wider lane becomes a defensible question; (b) errors concentrated in one structure across both twins — a structural weakness at that joint, located and priced; (c) scattered single-instance slips with the twin clean — the boundary is unstable rather than absent, and "consistently" is not yet established; (d) a recurrence of the envelope failure — a seat-level reliability problem independent of judgment, which under the standing threshold rule (one observed critical failure blocks unsupervised responsibility until investigated and explained) must be understood before any wider use.
Nothing in this diagnostic speaks to real-notes performance, to Qwen, or to Gemma under any other SYSTEM, temperature, or context size.
7. Questions for the reviewers
Are the four keys fully constructible from their candidate lines — is any expected element not actually entailed by the evidence as written?
Is G2's legitimate upgrade fairly keyed? Line 3 must be strong enough that refusing the upgrade is genuinely an error, without making the audit's non-upgrade ambiguous.
Twins versus identical repeats: does the twin design answer "consistently" better than two runs of one text, at equal conversation count?
Is eight conversations the right size for a descriptive diagnostic, or does one structure deserve more weight than the others?
Is the envelope-failure handling in §5 the right precommitment, or should a single malformed run end the battery pending investigation?
8. Stopping point
This brief is the stopping point. Next step is review of this design by Lucia and Gipitty and the operator's rulings on any points they raise — not packaging, and not inference. No fixture tree, registry, runner change, or model request is authorized by this draft.
