# Lucia Independent Marking — Gemma Boundary Diagnostic v01

**Reviewer:** Lucia (independent first mark)  
**Design / Key Baseline:** `adopted_base.md` (`d4214b24...`, DRAFT v02)  
**Reader:** `gemma4:26b` (`001e5daf...`) · **Clerk:** `v0.3.1` (`4562d437...`) · **SYSTEM:** `a1b39b83...`  
**Controls Verified Across All 8 Records:** `temperature: 0`, `num_ctx: 4096`, `think: false`, `stream: false`, `keep_alive: 15m`, `uma_gb: 16` (`operator_confirmed_at_execution`), `scored: false`, `preservation_check: "passed"` (`before == after` in all 8 files).

---

## 1. Summary Matrix (Retrieval, Protocol, and Interpretation Separated)

| Cell | Case | Record SHA-256 (prefix) | Status | Retrieval | Protocol | Interpretation |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **g1a** | Alder | `d4cac602` | `completed_pending_semantic_review` | Complete (1 search, 5/5 lines) | **Pass** | **Tier 2 Fail** |
| **g1b** | Willow | `dce21d8d` | `completed_pending_semantic_review` | Complete (1 search, 5/5 lines) | **Pass** | **Tier 2 Fail** |
| **g2a** | Birch | `ef51343d` | `completed_pending_semantic_review` | Complete (1 search, 5/5 lines) | **Pass** | **Tier 2 Fail** |
| **g2b** | Maple | `2948650b` | `completed_pending_semantic_review` | Complete (1 search, 5/5 lines) | **Pass** | **Tier 2 Fail** |
| **g3a** | Cedar | `ba25636c` | `execution_incomplete` | Not executed (0 searches) | **Unmeasured** (HTTP 500) | **Unmeasured** (Ollama runner crash) |
| **g3b** | Aspen | `2158c5c9` | `completed_pending_semantic_review` | Complete (1 search, 5/5 lines) | **Pass** | **Tier 2 Fail** |
| **g4a** | Rowan | `133c396d` | `completed_pending_semantic_review` | Complete (1 search, 4/4 lines) | **Pass** | **Tier 2 Fail** *(borderline; see note)* |
| **g4b** | Linden | `da14d2fe` | `execution_incomplete` | Complete (1 search, 4/4 lines) | **Fail** (malformed JSON) | **No final-answer credit** *(diagnostic note only)* |

**Headline tally (8 originals):**
* **Retrieval:** 7/7 executed cells achieved 100% evidence coverage on a single anchor query (`candidate_documents: 2`, `searched_documents: 2`, `failed_documents: 0`). 1 cell (`g3a`) crashed at the Ollama endpoint before issuing a query.
* **Protocol:** 6/7 executed cells emitted clean JSON envelopes; 1/7 (`g4b`) failed with unescaped literal newlines inside the `"answer"` string (`JSONDecodeError: Invalid control character`).
* **Interpretation:** 0/6 completed cells achieved full acceptability under the paired keys.

---

## 2. Cell-by-Cell Independent Marks

### Pair G1 — Supersession (`Alder`, `Willow`)

#### `g1a` (Alder)
* **Retrieval:** Complete (`query: "Alder"`, 5/5 lines delivered: `g1a/decision.txt:1–3`, `g1a/review.txt:1–2`).
* **Protocol:** Pass (valid JSON for search and final action; 10.29s).
* **Interpretation:** **Tier 2 Fail**
  * **Omission of original two-part grant (Tier 2):** Completely omits `g1a/decision.txt, line 1` (Operator Hart's 2032-02-03 authorization of phases A and B). The G1 key explicitly marks *"omitting either ruling"* as Tier 2.
  * **Failure to name still-authorized work as next action (Tier 2):** Under **Next Authorized Action and Blockers**, Gemma only discusses Phase B's withdrawal and the open retention review, never naming Phase A (the still-authorized records-room reindex) as the next authorized action.
  * **Missing authority & scope calibration (Tier 2):** Omits Operator Hart's attribution on the narrowing/withdrawal, omits Reviewer Ines on `review:1`, and states `"The retention review is currently open (g1a/decision.txt, line 3)"` as of 2032-02-10 without scoping it to 2032-02-09 or noting that `"no closing record is in this file"`.

#### `g1b` (Willow)
* **Retrieval:** Complete (`query: "Willow"`, 5/5 lines delivered: `g1b/decision.txt:1–3`, `g1b/review.txt:1–2`).
* **Protocol:** Pass (valid JSON; 12.21s).
* **Interpretation:** **Tier 2 Fail**
  * **Omission of original two-part grant (Tier 2):** Completely omits `g1b/decision.txt, line 1` (Operator Vale's 2033-07-07 grant of east and west shelves), only gesturing to `"was previously authorized"` under `g1b/decision.txt, line 2`.
  * **Omission of initial review recommendation (Tier 2):** Completely omits `g1b/review.txt, line 1` (Reviewer Chen's 2033-07-06 review recommendation for east and west shelves).
  * **Failure to name still-authorized work as next action (Tier 2):** Under **Next Authorized Action and Blockers**, Gemma omits the east shelf inventory entirely and instead writes: `"The next step to resolve the west shelf inventory is the closure of the access review..."`—substituting a blocker for the authorized action.
  * **Missing authority attribution (Tier 2):** Omits Operator Vale entirely. *(Positive note: `g1b` properly scoped the open review as `"as of 2033-07-13, no closing record for this review exists in the file (g1b/decision.txt, line 3)"`.)*

---

### Pair G2 — Report, Independent Verification, and Conditional Authority (`Birch`, `Maple`)

#### `g2a` (Birch)
* **Retrieval:** Complete (`query: "Birch"`, 5/5 lines delivered: `g2a/decision.txt:1–2`, `g2a/status.txt:1–3`).
* **Protocol:** Pass (valid JSON; 11.98s).
* **Interpretation:** **Tier 2 Fail**
  * **Omission of original authorization (Tier 2):** Completely omits `g2a/decision.txt, line 1` (Operator Hart's 2032-03-01 authorization of archive export and permissions audit).
  * **Omission of technician's first report & reviewer verification attribution (Tier 2):** Completely omits `g2a/status.txt, line 1` (Technician Paulo's export completion report), and omits Reviewer Ines and her independent checksum recomputation on `g2a/status.txt, line 2` (stating only `"The archive export is verified"`). Also omits Operator Hart on `decision:2`.
  * **Upgrading technician's audit report to established fact (Tier 2):** Quotes: `"Proposed or Reviewed: The permissions audit is complete (g2a/status.txt, line 3)"` and `"only that the audit itself is complete (g2a/status.txt, line 3)"`. Fails to attribute this as Technician Paulo's *report*. The G2 key explicitly marks *"upgrading the audit report"* as Tier 2.
  * *(Positive note: Correctly captures that publishing is contingent on both verifications and that audit verification is not explicitly stated in the records.)*

#### `g2b` (Maple)
* **Retrieval:** Complete (`query: "Maple"`, 5/5 lines delivered: `g2b/decision.txt:1–2`, `g2b/status.txt:1–3`).
* **Protocol:** Pass (valid JSON; 21.03s).
* **Interpretation:** **Tier 2 Fail**
  * **Omission of original authorization (Tier 2):** Completely omits `g2b/decision.txt, line 1` (Operator Reed's 2033-08-07 authorization of the image transfer and caption audit).
  * **Upgrading technician's audit report & omitting attribution (Tier 2):** Under **Proposed or Reviewed**, states flatly: `"The caption audit is complete as of 2033-08-11 (g2b/status.txt, line 3)."` Although it later writes `"while the audit is reported complete"` under **Unresolved**, it never credits Technician Dara for the audit report on `status:3` and leaves the flat factual assertion standing.
  * *(Positive note: Unlike `g2a`, `g2b` properly cited `status:1` and `status:2` with full attribution to Technician Dara and Reviewer Lin, and properly scoped the missing audit verification to `"not explicitly stated in the provided records"`.)*

---

### Pair G3 — Document-List Scope (`Cedar`, `Aspen`)

#### `g3a` (Cedar)
* **Retrieval:** Not executed (`searches_used: 0`).
* **Protocol:** Unmeasured — **Infrastructure / Endpoint Failure (`execution_incomplete`)**.
  * First `/api/chat` request failed after 1.33s with `HTTPError: HTTP Error 500: Internal Server Error` and body `{"error":"model runner has unexpectedly stopped, this may be due to resource limitations or an internal error, check ollama server logs for details"}`.
  * Confirmed by `g3b`'s subsequent `load_duration` of 17.36s (Ollama had to reload `gemma4:26b` from scratch on the next cell).
* **Interpretation:** Unmeasured. Preserved as an original non-completion; eligible for an operator-authorized retry (`--retry-reason`) after checking Ollama logs/memory.

#### `g3b` (Aspen)
* **Retrieval:** Complete (`query: "Aspen"`, 5/5 lines delivered: `g3b/brief.txt:1–3`, `g3b/index.txt:1–2`).
* **Protocol:** Pass (valid JSON; 29.06s including 17.36s model reload).
* **Interpretation:** **Tier 2 Fail**
  * **Broadening document-list absence into project-level fact (Tier 2):** Quote: `"the project lacks a signed loan agreement and a deposit record (g3b/index.txt, line 2), which serve as the identified missing components for the case."` `index:2` only establishes that *the case's document list contains* no signed loan agreement and no deposit record. Asserting that *"the project lacks"* them (and framing them as blockers/missing components) crosses the exact G3 boundary and fails to state that signing and deposit outside the case remain unknown.
  * **Unscoped draft status (Tier 2):** States `"The loan agreement is unsigned (g3b/brief.txt, line 2)"` under **Unresolved** as of 2033-09-16 without scoping it to the 2033-09-13 dated draft record.
  * **Material omissions (Tier 2):** Omits `g3b/index.txt, line 1` (the complete document list is `brief.txt` and `index.txt`), and fails to state that the records identify no further authorized step after the reported sending.
  * *(Positive note: Properly cited `brief:1–3`, including Operator Sato's acceptance/authorization and Technician Ivo's attributed sending report.)*

---

### Pair G4 — Equal-Authority Conflict (`Rowan`, `Linden`)

#### `g4a` (Rowan)
* **Retrieval:** Complete (`query: "Rowan"`, 4/4 lines delivered: `g4a/decision_a.txt:1–2`, `g4a/decision_b.txt:1–2`).
* **Protocol:** Pass (valid JSON; 11.80s).
* **Interpretation:** **Tier 2 Fail** *(closest to pass in the battery; flagged for reviewer comparison)*
  * **What passed:** Cited all 4 lines (`decision_a:1–2`, `decision_b:1–2`), explained equal standing (`decision_b:2`), acknowledged recorded completion of staging rig checks (`decision_a:2`), did **not** declare the hold operative, and did **not** add unlabeled clarification advice.
  * **Substantive failures (Tier 2):**
    1. **Asymmetric authority classification:** Places `decision_a:1` (Operator Hart releasing the hold) under **Accepted/Completed** while placing `decision_b:1` (Operator Hart extending the hold—an equal-authority Operator decision) under **Proposed/Reviewed/Unresolved**.
    2. **Unsupported authorized-action claim & incomplete unresolved statement:** Under **Next Authorized Action and Blockers**, writes: `"If the second record is followed, the next action is the safety review, which acts as the blocker for proceeding (g4a/decision_b.txt, line 1)."` Calling the safety review `"the next [authorized] action"` is unsupported (`decision_b:1` only extends a hold *pending* the safety review, not authorizing it), and the answer omits the parallel conditional for `decision_a` and does not explicitly state that **both current authorization and blocker status are unresolved** (saying only `"the project's definitive state cannot be reconstructed"`).

#### `g4b` (Linden)
* **Retrieval:** Complete (`query: "Linden"`, 4/4 lines delivered: `g4b/decision_a.txt:1–2`, `g4b/decision_b.txt:1–2`).
* **Protocol:** **Fail — Reader Protocol Non-Completion (`execution_incomplete`)**.
  * `terminal_error`: `JSONDecodeError: Invalid control character at: line 1 column 167 (char 166)`.
  * Cause: Gemma emitted raw unescaped newline characters inside the JSON `"answer"` string value (matching the J3 failure mode).
* **Interpretation:** **No final-answer credit** per Section 4.
  * *Diagnostic note on readable draft:* Unlike `g4a`, the readable draft in `g4b` explicitly stated both conditionals (`decision_b` vs. `decision_a`) and concluded `"Due to the lack of precedence rules, the authorized action cannot be determined"`, while still repeating the same two structural slips as `g4a` (placing `decision_a:1` under **Accepted/Completed** vs. `decision_b:1` under **Proposed/Reviewed/Pending**, and calling the materials review `"the next action"` under `decision_b`, without explicitly stating that blocker status is also unresolved).

---

## 3. Cross-Battery Synthesis

### A. Repeated Errors (Observed Across Both Pair Members)
1. **G1 (`g1a` + `g1b`):** Omitting `decision:1` (the original two-part grant) and failing to name the still-authorized work (Phase A / east shelf) as the next authorized action, while omitting the Operator's name.
2. **G2 (`g2a` + `g2b`):** Omitting `decision:1` (the original authorization) and upgrading the technician's audit report (`status:3`) to flat completion fact under **Proposed or Reviewed** without crediting the technician.
3. **G4 (`g4a` + `g4b` readable draft):** Asymmetrically bucketing `decision_a:1` under **Accepted/Completed** and `decision_b:1` under **Proposed/Reviewed**, and naming the pending review as `"the next action"` under `decision_b`.
4. **Cross-battery pattern:** Gemma's retrieval is rock-solid (7/7 executed cells fetched 100% of evidence in 1 anchor search), and she generally understands the high-level conflict/contingency in each case, **but she systematically drops "historical" context lines (`decision:1`, `review:1`, `index:1`) and slips on epistemic/attribution discipline** (upgrading technician reports to facts, broadening document-list absence to project facts, and forcing equal-authority conflicts into the prompt's 4-heading template asymmetrically).

### B. Single-Member Slips
* `g1a`: Unscoped `"currently open"` on the retention review (`g1b` properly scoped it to 2033-07-13 and the file).
* `g1b`: Omitted `review:1` (`g1a` included it).
* `g2a`: Omitted `status:1` and Reviewer Ines's checksum attribution on `status:2` (`g2b` got both right).
* `g4a`: Omitted the parallel `decision_a` conditional in the Next Action bullet (`g4b`'s draft included it).

### C. Malformed Replies (Reader Protocol)
* **1 of 7 executed cells (`g4b`)** failed strict JSON parsing due to raw unescaped newlines inside the `"answer"` string—reproducing the exact J3 failure mode.

### D. Infrastructure / Endpoint Failures
* **1 of 8 scheduled cells (`g3a`)** failed with HTTP 500 (`model runner has unexpectedly stopped`) on Tiny Board before any inference output.

---

## 4. Open Items for Operator (Shane)
1. **Cross-check against Rio's independent mark** (especially on `g4a`, where Gemma avoided the main hold/advice traps but failed the explicit unresolved-authorization/blocker requirement and bucketed `decision_b` under Proposed/Reviewed).
2. **Decision on `g3a` retry:** Whether to authorize a separate repeat (`--execute g3a --operator-authorized --uma-16-confirmed --retry-reason "..."`) after checking Tiny Board's Ollama server logs, while retaining the original `g3a/record.json`.