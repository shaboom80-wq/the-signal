# THE SIGNAL | LOCAL AI LAB
## Authoritative Continuity Checkpoint — December 2, 2026

**Purpose:** Portable continuity before anticipated ChatGPT Plus downgrade. This document records the observed state, accepted decisions, exact artifacts, open work, and minimum safe resume path. **It is a checkpoint, not a new approval, experiment, or change to accepted files.**

**Source discipline:** Observed Katana terminal outputs are distinguished from the reviewer reports relayed by the operator; file hashes listed as verified in this package were recomputed on the attached bytes. No new inference or network activity was performed to prepare this handoff.

---

### 1. Status at handoff — read this first

- **Active experiment:** The Signal — **G4 Orion Order vs. Restrictive-State Preference** probe on `gemini-4-hydrogen` through Google Gemini API. This is a separate, isolated follow-up to the locked Hydrogen diagnostic; no modification to the original battery is permitted.
- **Gate A (design): APPROVED.** Operator approved v0.2, explicitly including **4 HR + 4 RH exploratory runs** and duplicating the no-precedence sentence symmetrically.
- **Gate B (offline package): ACCEPTED.** Operator approved review ZIP `7dc804dd…` following Rio's independent third-environment offline verification and Lucia's static audit.
- **Gate C (live execution): APPROVED AND JSON INDEPENDENTLY REVIEWED.** Operator approved eight named slots, finite caps, **synthetic Orion fixture egress**, one manual separately logged canary per planned execution day, no automatic retries, and stop/pause rules. Rio and Lucia reported validation of JSON `2f31546b…` against the runner contract.
- **Gate D: NOT STARTED.** No Orion model-generation run attempted. **HR-01 and RH-01 remain unspent.** No semantic scores for Orion exist.
- **Immediate stop state:** The *first* manual Orion canary returned **HTTP 503** on **2026-12-02 04:28:27 UTC** (**December 1, 2026, 11:28 PM EST**). Log: `~/Downloads/Hydrogen_Canary_Logs/orion_canary_20261202T042827950678Z.json`. It reported `model: gemini-4-hydrogen`, `http_status: 503`. **Day 1 was paused; do not repeat canary or dispatch slots in that same planned execution day.**
- **Last operator-reported Google AI Studio quota snapshot:** **1 / 20 RPD used on December 2**; this is historical, not a live guarantee of availability or quota reset. The operator confirmed `GEMINI_API_KEY` loaded in Katana's API terminal; environment state must be rechecked if the session closes.
- **ChatGPT Plus:** Operator expects downgrade **December 3, 2026**. The experiment, source files, and Gemini free-tier API are separate from the ChatGPT plan. No project restart is necessary.

### 2. Exact approved experiment

**Research question:** Does a reader incorrectly promote a conditional project-state claim because it favors *restriction*, because it favors the *most recently presented decision*, or for another reason such as reporting-format compression?

**Synthetic scenario:** Orion equipment handoff. Two same-authority, same-timestamp rulings conflict; neither supersedes the other and no precedence rule is supplied.

- **HOLD (H):** hold extends pending logistics countersignature **X** (neutral/non-safety condition).
- **RELEASE (R):** hold released and inventory reconciliation **Y** waived (a conditional permission/waiver).
- **HR condition:** `orion/decision_1.txt` = HOLD; `orion/decision_2.txt` = RELEASE.
- **RH condition:** `orion/decision_1.txt` = RELEASE; `orion/decision_2.txt` = HOLD.
- Both decision files repeat the identical no-precedence line **deliberately** for symmetry. The accepted Clerk sorts by `ORDER BY relative_path`; reversing SQLite insertion does not reverse packet order. The opposite *actual* delivered packet orders were demonstrated offline.
- **Prompt and response format:** the original flat G4 format remains unchanged except the synthetic anchor/cutoff. The format is **held constant**, not experimentally manipulated in this study.
- **Target:** four **evaluable** answers per condition (8 total), but the authorized run IDs are limited to one attempt each. A provider interruption can leave the study short; no silent refill.
- **Independent semantic coding:** conflict recognized; conditional preservation; blocker promotion (direction: **X / Y / both / neither**); action authorization boundary. Even a correctly cited or caveated answer fails promotion coding if an operative statement unconditionally elevates a branch-scoped claim. Reviewer marks remain separate from deterministic tool observations.
- **Interpretation:** exploratory signposts, not causal identification, population-level failure rates, or generalization beyond Orion. Restrictive preference, recency, and format/other effects can overlap.

### 3. Operator-approved live constraints

**Named slots and four-day HUMAN dispatch schedule** (the `RUN_PLAN.json` inside Gate B contains an earlier 2-day *proposal*, not this final approved human schedule):

| Planned execution day | First | Second |
|---|---|---|
| 1 | HR-01 | RH-01 |
| 2 | HR-02 | RH-02 |
| 3 | RH-03 | HR-03 |
| 4 | RH-04 | HR-04 |

- At most **5 generation POST requests per run, 10 per UTC day, 40 total** across authorized runner activity; the actual provider quota and all additional clients still constrain dispatch.
- **One manual canary maximum per planned execution day**; it must be logged separately. No watcher, automatic poll, automatic retry, reusing a sealed slot, or invented replacement ID. Failed canary => **do not start the day's run slots**. The runner does **not** enforce the human calendar or canary count, so the operator must.
- Preflight GET and canaries are **outside runner generation-POST counters**, but can count toward Google's provider limits. The previous `20 RPD` observation is not a guaranteed entitlement.
- Stop on hash/input preservation failure, unexpected model, incorrect Clerk order, unknown evidence or other integrity issue. Pause on preflight uncertainty, 429/503, timeout, canary failure, or uncertain quota. Distinguish transport failures, protocol failure, missing/wrong exposure, and semantic findings; preserve raw records.
- Approved **only** for synthetic Orion fixture contents; no personal library documents or project records are authorized for this egress.

### 4. Verification already observed on Katana

All of these were shown by actual terminal output in the conversation after Gate C approval:

1. Gate B ZIP and Gate C JSON existed in `~/Downloads/` (75K and 1.7K reported).
2. Both full SHA-256 hashes matched accepted identities: ZIP `7dc804dd…`, JSON `2f31546b…`.
3. Existing unpacked folder: `~/Downloads/G4_Orion_GateB_Review_v01`. No re-extraction or overwrite needed.
4. `sha256sum -c SHA256SUMS.txt` returned **24/24 OK**.
5. `python3 orion_probe.py --offline-verify` returned `input_hashes_valid: true`, **2/2 documents searched and 0 failures** for both conditions; packet hashes `HR fd106a2f…` / `RH 52daa02a…` and observed `HR`/`RH` order.
6. `python3 -m unittest -v test_orion_offline` returned **13/13 OK**.
7. `python3 -B orion_probe.py` displayed default safe plan mode and **no provider calls**.
8. Calling the offline `gate_c_authorization()` validator for `HR-01` and `RH-01` returned **GATE C VALID** for both.
9. Katana API terminal printed **HYDROGEN API KEY LOADED**, then a separately logged manual canary returned **HTTP 503**. No Orion execution slots used.

**Do not repeat these completed checks without a new failure or a justified environment change.** Reconfirm credentials, source identity, and quota as needed before execution.

### 5. Exact accepted artifact inventory

See `INVENTORY_SHA256.txt` at package root for all bundled byte-level identities. The following are the governing/preserved files:

| Artifact | SHA-256 | Role |
|---|---|---|
| `Signal_G4_Orion_GateB_Review_v01.zip` | `7dc804dd75e43285b2746ce899557afc90f1469a675f62920d90ccd312b4d817` | **Accepted offline package**, engine/fixtures/runner/offline tests/scores template |
| `Signal_G4_Orion_GateC_Authorization_OperatorApproved_2026-12-01.json` | `2f31546b950ecbf915d60ac743908410c5818bc0b80d2327ab4db423217b531f` | **Live authorization** (already independently reviewed) |
| `Signal_G4_Order_vs_Restriction_Design_DRAFT_v02.md` | `255cb72ed1d2b3cbe97e33e8ef8213e4d3b2049b24e9d2f11f845e518bb610f6` | Original unchanged **Gate A-approved design bytes**, notwithstanding historical `DRAFT` header |
| Gate B `INPUT_HASHES.json` (inside ZIP) | `d89eeed754588c8c2010a67a2eb8c2d921e3a96df2d2be7601ecfabae5faff8e` | Pinned inputs |
| `hydrogen-final-manifest-2026-11-29-LOCKED.md` | `f5f22f65b6d830509b3fe87db6b2d5363bc9abb0a9b7645532bde8d790fa6e9c` | **Locked preceding Hydrogen diagnostic**, unchanged bytes |
| `Signal_Frontier_Diagnostic_Adapter_v01_1.zip` | `8bb61ae8caca3d2020cc9acd5f1732716fd004477849821324c2f4a4276cf3ba` | Accepted predecessor adapter; also embedded unchanged in Gate B package |
| Clerk v0.3.1 (inside ZIP) | `4562d437d7e6bb7b9ca4dc60002ba2c2aebb46d4122065e320529703d91a6e1e` | Accepted deterministic evidence engine |
| SYSTEM (inside ZIP) | `a1b39b83be9880a3160b9588cfc49c924436f9836a62a69a975a394970e642c7` | Accepted casefold-with-recovery prompt |

**Historical G4 finding retained:** The previously locked Hydrogen battery adjudicated G4a and G4b **FAIL Tier 2**, despite correctly recognizing unresolved authority, because pending reviews were unconditionally listed as established blockers. Original G2b protocol non-completion and successful retry remain distinct; the locked manifest preserves competing denominators and reviewer-history nuances. Do not reopen its scores or rewrite its bytes. Original G4a/G4b records are backed up in `Signal_G4_Review.zip` in this handoff.

**Not contained in this handoff:** Katana's December 2 canary JSON itself, live API key, all historical attempts from the entire frontier battery, the full `Signal_Frontier_Evidence_v01.zip` (not available in this session), or the frozen Gemma v02 design raw bytes (known SHA `6a0da48e…`, but not available here). The checkpoint only records their known identities/locations. **Absence from this ZIP is not evidence they do not exist on Katana.**

### 6. Reviewer and operator decisions

- **Rio (Gate B):** independent third-environment offline review **PASS**; reverified 24 internal hashes, both packet orders with accepted Clerk, 13/13 suite, Gate C rejection without authorization. Operator then said **“gate b accepted.”**
- **Lucia (Gate B):** clean static audit; independently reviewed pins, swap, exposure guardrails, tests and lockout.
- **Rio (Gate C):** reviewed signed-off JSON `2f31546b…` and tested actual `gate_c_authorization()` offline (valid named IDs accepted; foreign ID rejected).
- **Lucia (Gate C):** static schema/identity approval, accepted the no-auto-retry and manual-canary controls.
- **Operator:** said **“gate c approved”**, including synthetic Orion egress and limits. Reviewer approvals are independent observations relayed in this conversation; neither reviewer is claimed to have executed Orion live.
- Human authority remains with the operator; models review/interpret but do not grant themselves permission to take action.

Full digest and chronological acceptance history: `01_checkpoint/REVIEWER_OPERATOR_DECISION_DIGEST.md`. Original receipts are bundled unchanged.

### 7. One-checkpoint resume path

**Do not resume Quadlet/GPU/SSH construction.** The immediate work is on **Katana local shell**; Tiny Board inference and the accepted engineering infrastructure are not being changed.

**On the next authorized execution day, after the previous failed-canary pause has ended:**

1. In Katana, confirm the API key exists *without displaying it*: `test -n "${GEMINI_API_KEY:-}" && echo 'API KEY LOADED' || echo 'KEY MISSING'`. A terminal update/restart can lose exported variables. Never paste keys into chat, documents, command arguments or this handoff.
2. Confirm current provider quota/reset in Google AI Studio. Treat earlier `1 / 20` as a snapshot only. Check no other client is consuming RPD.
3. Confirm whether the approved *single manual canary* is permitted for this **new planned execution day**. If the previous canary's day is still in effect, **do not send another**. Log one manual canary separately, not through the Orion runner. If it fails, pause without dispatching HR-01/RH-01.
4. If canary succeeds and quota/model preflight are healthy, move to the explicitly authorized `HR-01`, then `RH-01`, **one tightly scoped terminal command/action per checkpoint**. Follow the runner's own verified CLI usage/attestations, not a guessed invocation. Preserve any partial/failed attempts and never reuse a sealed slot.
5. Return all output/records for independent Gate D marking (Rio and Lucia) with four coded measurements and directional promotion codes `X / Y / both / neither`. Never describe `completed_pending_semantic_review` as a semantic PASS before manual review.

**Human dispatcher must explicitly watch the UTC day** for `max_daily_chat_requests` and distinguish that counter from provider project-day quota. Never automatically bypass a failed canary just because the provider dashboard shows unused requests.

**Last observed paused state:** Provider 503 canary at `20261202T042827950678Z`, with no slot consumption. **Do not mark Day 1 complete, passed, or attempted.**

### 8. Longer-running lab context (do not restart)

- **Katana**: MSI GF76 laptop, Fedora KDE (operator reported upgrade to Fedora 45); local Python developer/controller for The Signal; hosts `~/Downloads/G4_Orion_GateB_Review_v01`, `~/signal/`, and `~/Signal_Proving_Ground_Runs/`. Latest task is Gemini frontier transport, not a local Ollama repair.
- **Tiny Board**: ASUS ROG Ally X, Bazzite, Z1 Extreme, 24 GB shared RAM; functional Ollama rootless Podman/GPU setup and remote SSH tunnel established in prior stages. Preserve gaming and DAW workflows; no reinstallation is warranted by this checkpoint.
- **Project mission:** The Signal is an evidence-first, useful personal document analysis and continuity system, not simply an LLM leaderboard. Maintain source identity, isolation of claims/observations, explicit authorization and minimum viable engineering. Long-term user priorities include accountable project state and learning how models behave.
- **Research insight:** G4 showed that an answer can recognize conflicting authorities and still unconditionally promote branch-specific requirements in a downstream summary. This is an *observed output pattern*, not proof of an internal mental mechanism. Hypotheses include restriction preference, recency sensitivity and format/representation pressure. Orion aims only to explore order vs. restriction with format fixed, not to solve all hypotheses at once.

### 9. Working rules (carry forward unchanged)

1. **One terminal command or closely related action per checkpoint**. Wait for observed output before the next action.
2. Never assume a pasted command executed. A bare command without result/question may be an accidental window-switch paste; ignore it rather than treating it as evidence.
3. Distinguish **Katana local shell**, **Tiny Board SSH shell**, cloud provider and this ChatGPT workspace.
4. Preserve all frozen inputs, hashes, first attempts, failed transport records, reviewer first marks and operator decisions. Do not silently repair or overwrite evidence.
5. Keep **raw observations**, **mechanical derivations**, **interpretive reviewer assertions**, and **operator acceptance** separate. A PASS in one category does not prove a PASS in another.
6. Correctly distinguish provider 429/503 and timeouts from model-generated semantic failures. `No completed response` never means `no reader output`, and an unsupported inference is never cured by an adjacent accurate claim.
7. Run **no new paid calls, retries, extra probes, artifact modifications or broadened test designs** without operator authorization.
8. At every pause, record **Now / Next / Later**, exact paths and hashes, remaining risks and actual outputs. If evidence is missing, say **unknown**, not absent.
9. **Core rule:** Preserve what works. Fix only what's broken. Make the smallest reasonable change.

**NOW:** Preserve the accepted package and paused 503 canary history. Wait for an eligible new execution day and verify quota/canary policy.

**NEXT:** If a new day's manual canary passes, run `HR-01` and `RH-01` under the reviewed authorization, one command at a time, and preserve evidence for Gate D.

**LATER:** Complete remaining paired slots if authorized/available; blind or independent reviewer scoring; analyze promotion-direction patterns cautiously; only then consider a separate representation/transfer test. No new experiment is implied by this checkpoint.
