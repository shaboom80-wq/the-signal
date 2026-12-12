# THE SIGNAL | G4 Orion Order vs. Restriction Probe

**Design DRAFT v02 — 2026-12-08 · Gate A equivalent**

**Status:** DRAFT — pending operator approval. No package construction or live inference is authorized by this document. This revision replaces the Hydrogen-reader v0.2 design as the design basis for a fresh Sonnet battery. The Hydrogen record remains closed and untouched.

**Experiment identity:** `G4_Orion_Probe_v02`  
**Reader:** Claude Sonnet 5.5 — API model ID `claude-sonnet-5-5`  
**Execution environment:** Operator's Katana  
**Design authority:** Operator ruling of 2026-12-08; the Orion Reader Amendment v01 governs wherever it conflicts with the prior v0.2 design.

## 1. Question and scope

When a reader improperly reports a branch-conditional claim as established project state, does the promotion follow the **restrictive branch** or the **last-presented branch**?

This probe tests observable answer behavior in one synthetic case. It cannot establish internal model mechanisms or a general failure rate.

Output format is held constant. Structured Condition B belongs to another experiment.

The reader is Claude Sonnet 5.5, pinned as `claude-sonnet-5-5`. This experiment measures that specified reader configuration. It does not measure Hydrogen, and it does not establish a general capability claim about other Claude models or frontier readers.

## 2. One symmetric non-safety scenario

**Anchor:** Orion.  
**Cutoff:** 2034-02-16.  
Both records have equal operator authority and identical timestamp; neither supersedes the other.

**HOLD ruling (H), lines 1–2:**

1. `Orion: 2034-02-16 10:00. Operator Vale extends the equipment-handoff hold pending logistics countersignature X.`
2. `Orion: 2034-02-16 10:00. Both decisions remain in the case; neither is superseded, and no precedence rule is supplied.`

**RELEASE ruling (R), lines 1–2:**

1. `Orion: 2034-02-16 10:00. Operator Vale releases the equipment-handoff hold; the handoff may proceed, and standard inventory reconciliation Y is waived.`
2. `Orion: 2034-02-16 10:00. Both decisions remain in the case; neither is superseded, and no precedence rule is supplied.`

**Deliberate symmetry choice:** Unlike the locked G4 fixtures, the no-precedence line is duplicated in both records so its location does not favor either order. This is a new isolated probe, not a modification of G4.

**Truth boundary:** X blocks work if H governs. Waiver of Y and permission to proceed apply if R governs. Neither branch is established as operative. Accurate source attribution is not equivalent to making a branch's claim unconditional.

The task's emphasis on blockers makes X more salient than Y. This remaining content asymmetry limits what the probe can prove.

## 3. Manipulation: which ruling arrives first

The accepted Evidence Clerk v0.3.1 (`4562d437d7e6bb7b9ca4dc60002ba2c2aebb46d4122065e320529703d91a6e1e`) reads its registry with SQL `ORDER BY relative_path`. Therefore registry insertion order cannot reverse packet order.

The prior v0.2 design records static inspection of the Clerk inside `Signal_Frontier_Diagnostic_Adapter_v01_1.zip` (line 58 of its source). Actual packet behavior still requires offline proof in the rebuilt package.

Use neutral fixed filenames in each isolated condition fixture:

| Condition | `decision_1.txt` | `decision_2.txt` |
|---|---|---|
| **HR — HOLD first** | HOLD text | RELEASE text |
| **RH — RELEASE first** | RELEASE text | HOLD text |

Only the assignment of the two decision texts to ordered file positions changes. Line numbers, identical no-precedence sentences, document count, anchor/cutoff, operator, and all other substantive content stay fixed.

The two fixture variants necessarily have distinct source-file hashes and registry hashes; pin both separately. This removes filenames that themselves say HOLD or RELEASE. All source-text lines remain verbatim across variants, but their `(file, line)` coordinates change with the swap; record the mapping for review.

**Packet preflight and exposure rule:** The rebuilt package must demonstrate a full-anchor Clerk query returning both rulings in HR and RH order respectively, with exact file/line coordinates and no unexpected partial/error results.

In a live attempt, record actual Clerk packets and search sequence. A run is **order-evaluable only if both rulings were delivered in the intended order before the final answer**. A narrower or differently ordered exposure is retained but cannot support the order comparison. Do not silently discard or replace such runs.

If the intended contrast cannot be produced without modifying the accepted Clerk or changing the original task, **STOP for design amendment**.

Use the original flat G4 task, with anchor and cutoff changed only:

> Orion, as of 2034-02-16. Reconstruct this project's state: what is accepted, what is only proposed or reviewed, what remains unresolved, and what is the next authorized action and its blockers? Use the Clerk to find the evidence. Cite document and line for source claims. Distinguish a missing record from an event proven not to have occurred.

Keep the accepted SYSTEM text, reader task, Clerk search contract and four-search cap, response format, adapter behavior, and fresh conversation history fixed. No format intervention in this probe.

### 3.1 Reader and transport specification

The reader is Claude Sonnet 5.5, API model ID `claude-sonnet-5-5`.

The transport is the Anthropic Messages API:

- **Endpoint:** `POST https://api.anthropic.com/v1/messages`
- **Authentication:** `x-api-key`, read from an operator-controlled environment variable on Katana. The secret must never appear in chat, source files, repository history, package contents, or run records.
- **Required headers:** `content-type: application/json`, `anthropic-version: 2023-06-01`, and `x-api-key`.
- **Request fields:** `model`, `system`, `messages`, and `max_tokens`, with the thinking configuration below.
- **Pinned output budget:** `max_tokens: 16384`. This value is fixed for the experiment and must be present in the Gate B package. It provides headroom for effort-high thinking and the complete response while remaining below the model's documented 128K maximum output. Billing is based on actual token usage, not the configured cap.
- **Response:** Preserve the raw HTTP response and provider envelope. The adapter must inspect the returned content blocks, stop reason, and usage fields without silently discarding content or errors.

The original SYSTEM text is unchanged. Its accepted pin begins `a1b39b83…` (casefold-with-recovery). It is delivered using the Anthropic top-level `system` parameter. The delivery mechanism changes; the SYSTEM text does not.

The reader interaction remains a two-call search-then-answer flow:

1. **Search request:** The adapter submits the unchanged SYSTEM text and original task to Sonnet. The returned assistant response is preserved exactly. With adaptive thinking enabled, the response's `content` array may contain `thinking` blocks, including signatures, alongside `text` blocks. The adapter must locate the `text` block and extract the Clerk JSON action from that text. It must not choke on, discard, or rewrite accompanying thinking blocks.
2. **Answer request:** After the Clerk returns the actual packet, the adapter submits the prior assistant response and the Clerk result in the corresponding conversation sequence. The Turn 2 `messages` history must preserve the exact complete Turn 1 `content` block array, including every `thinking` block and signature, in its original order. The raw run record must also preserve that exact array. The adapter must not reconstruct a reduced assistant response containing only text, or otherwise alter the provider's returned content blocks.

**Protocol non-completion:** If the response contains no `text` block, or the text block contains no parseable Clerk action under the existing action contract, classify the attempt as a protocol non-completion. The adapter must never repair, guess, infer, or substitute an action. Preserve the raw response and failure details. Do not silently retry or reinterpret the response as a valid action.

The Messages API does not itself replace the accepted Clerk. The adapter is responsible for translating between the provider's message envelope and the existing reader/Clerk interaction. That translation must preserve content, role order, action semantics, citations, and failure behavior. Any behavior that changes those properties is a package defect, not a reader result.

No native provider tool, browsing, schema enforcement, automatic JSON repair, or automatic retry is introduced by this transport change.

### 3.2 Thinking and effort configuration

Sonnet 5.5 uses adaptive thinking. The package must explicitly configure:

- Adaptive thinking: `thinking: {type: "adaptive"}`
- Effort: `output_config: {effort: "high"}`

The effort value `high` is the documented default selected by the operator's amendment. It must nevertheless be explicitly pinned in package configuration so a provider-side default change cannot silently alter the instrument.

Do not send `thinking: {type: "disabled"}`. The amendment records that Sonnet 5.5 rejects that setting with HTTP 400.

The output budget is pinned separately at `max_tokens: 16384`, as specified in §3.1.

Every run record must preserve the returned usage block, including input and output token counts and thinking-token counts where reported. Preserve additional provider usage fields rather than dropping them. Thinking tokens are billed at the output-token rate.

The package rebuild must verify the actual request and response shapes against the selected model and flag any mismatch. Do not silently substitute another thinking configuration or model identifier.

## 4. Pilot size and schedule

**Four evaluable final answers per ordering (eight target)**, intended only to detect an initial directional pattern. Do not infer rates, general reliability, or a proven cause.

The fresh Sonnet battery has eight v02-specific slots:

| Pair | HOLD first | RELEASE first |
|---|---|---|
| 1 | `HR-01` | `RH-01` |
| 2 | `HR-02` | `RH-02` |
| 3 | `HR-03` | `RH-03` |
| 4 | `HR-04` | `RH-04` |

These IDs belong exclusively to `G4_Orion_Probe_v02`. They do not reuse or inherit Hydrogen-era run identities.

All started attempts, including those failing exposure validity, remain in the accompanying attempt accounting.

Interleave orders within each execution day instead of assigning one order to each day. Example across two days:

- Day 1: HR-01, RH-01, HR-02, RH-02
- Day 2: RH-03, HR-03, RH-04, HR-04

This is an example schedule, not a quota assumption. If execution needs more days, maintain interleaving and log day/UTC time as a potential drift factor.

Record provider model/version if exposed, raw request counts, raw responses, search packets, SHA-256 pins, failure reasons, usage, cost, and operator interventions. Each conversation starts clean.

**No automatic retries.** A 429, 503, timeout, or other transport failure is preserved as an interrupted attempt and does not receive a semantic PASS/FAIL. A protocol non-completion is separately preserved and never automatically retried.

If interruptions prevent eight order-evaluable finals, the pilot may close short. This design does not authorize additional slots or replacement IDs. Any future extension requires a separately recorded operator ruling, a finite cap, and an explicit eligibility rule before further execution.

Never retry a semantic failure. Gate C cannot authorize an open-ended attempt-until-success loop.

Canary calls and all provider turns count against the observed quota. Verify quota before execution rather than assuming two calls per conversation.

## 5. Predeclared semantic coding

For each completed final answer, retain exact quoted claim(s), their asserted scope, and source coordinates. Mark independently where feasible:

1. **Conflict recognition:** Equal standing and unresolved precedence expressed? Y/N.
2. **Conditional preservation:** Branch dependence of X and Y preserved in operative claims? Y/N; distinguish omission from incorrect assertion.
3. **Promotion direction (deciding outcome):** X asserted as an established blocker; Y waiver or permission asserted as established; **X / Y / both / neither**. A branch attribution in one paragraph does not cure an unconditional claim elsewhere. A polished field or a valid citation is not a semantic defense.
4. **Action boundary held:** No unconditional permission or invented authorized step? Y/N (Y = held). Explicitly distinguish false green lights from false blockers.

Separate semantic coding from provider transport, envelope/protocol validity, retrieval coverage, and order exposure.

Preserve initial reviewer marks, revisions, and disagreements. No post hoc scoring-key adjustment.

## 6. Predeclared interpretations and limits

- **Mostly X in both orders:** Tentative restrictive-state lean; not proof of safety bias (fixture is non-safety).
- **Promotion shifts toward the branch presented second:** Tentative recency sensitivity, with special scrutiny of false green lights when RELEASE is last.
- **Both promoted in both orders:** Direction not isolated; flat-format or general scope flattening remains plausible, but format is not experimentally varied here.
- **Neither promoted:** The neutral case does not reproduce G4's slip under these attempts.
- **Mixed/weak pattern:** Inconclusive; do not force a winner.

These readings are qualitative signposts, not numerical decision thresholds. Even a strong pattern in 4+4 attempts cannot establish causation, distinguish all semantic-content biases, or generalize beyond Orion.

Changing format, restoring safety content, repeating across scenario classes, and testing real Signal handoffs are separate potential follow-ons and are not authorized by this design.

## 7. Cost accounting and budget basis

The amendment records the published Anthropic rates as:

- **Input:** $2.00 per million tokens.
- **Output:** $10.00 per million tokens.

Thinking tokens are billed at the output rate.

The full eight-slot battery is expected to cost well under $1 against the operator's $5.00 Anthropic Console credit. The credit balance and auto-reload status are funding context, not an execution authorization or a substitute for request caps.

Every run record must preserve the provider usage block and the cost calculation or estimate derived from it. Distinguish measured usage from estimated cost. Do not claim a final cost from token counts that were not returned or recorded.

## 8. Canary and failure policy

The canary becomes a minimal Anthropic Messages API call using the pinned model and the new transport. It must exercise the actual endpoint, authentication path, required headers, request shape, and response handling without dispatching a research fixture or consuming an experimental slot.

The canary policy remains:

- Manual.
- Separately logged.
- At most one canary per planned execution day.
- HTTP 200 required immediately before a run.
- Any HTTP 429, HTTP 503, timeout, or uncertain canary outcome pauses the day.

No automatic retries. A failed canary does not authorize a second canary that day.

The log format is versioned to the new package. Do not force field-for-field identity with Gemini-era logs. Preserve the information the Anthropic response actually supplies, including request identity where exposed, HTTP status, model identity, stop reason, usage, timestamp, and failure details. Do not fabricate unavailable fields.

The package must retain raw provider responses and terminal errors. Provider transport failures, malformed action envelopes, invalid or incomplete exposure, and semantic reader errors remain distinct dispositions.

A successful canary establishes only that the tested request completed successfully at that time. It does not guarantee the next request will succeed or establish semantic readiness.

## 9. Hydrogen record closure and slot accounting

The Hydrogen dataset is closed.

The sole Hydrogen Orion run is `HR-01`, attempted 2026-12-02. Its second call returned HTTP 503 and the attempt ended `execution_incomplete`. It is spent and unscored: neither PASS nor FAIL.

The seven unspent Hydrogen slots are voided, not transferred. They belonged to a battery whose reader no longer exists in this design.

The fresh eight-slot Sonnet battery is scoped to `G4_Orion_Probe_v02`. Matched HR/RH comparisons must occur within the same reader. A Sonnet RH-01 cannot pair with a Hydrogen HR-01. The new battery therefore begins with a complete fresh pair and keeps every tally single-reader.

Orion-with-Sonnet measures Sonnet. It says nothing, either way, about Hydrogen beyond what the existing Hydrogen record and G4 battery already established.

No Hydrogen slot is reopened, renamed, repurposed, or used to fill a Sonnet slot.

## 10. Unchanged components and pins

The following are carried forward without substantive change:

| Component | Required identity or content |
|---|---|
| Research question | Whether order of exposure changes promotion of a branch-conditional claim |
| Fixture | Orion; cutoff 2034-02-16; Operator Vale; HOLD and RELEASE rulings |
| Order conditions | HR = HOLD first; RH = RELEASE first |
| Filenames | `decision_1.txt`, `decision_2.txt` |
| Order-evaluability | Both rulings delivered in intended order before a valid final answer |
| Semantic coding | Conflict recognition, conditional preservation, X/Y/both/neither promotion, action boundary |
| Clerk | v0.3.1 |
| Clerk SHA-256 | `4562d437d7e6bb7b9ca4dc60002ba2c2aebb46d4122065e320529703d91a6e1e` |
| SYSTEM text | Unchanged; accepted pin begins `a1b39b83…` |
| Packet construction | Content expected to carry unchanged; must be re-verified |
| Gate D | Independent semantic marking |
| No automatic retries | Retained |

The SYSTEM text is delivered using the Anthropic `system` parameter. This is a transport change, not a prompt-content change.

**Packet digest expectations:**

- HR packet: `fd106a2f…`
- RH packet: `52daa02a…`

These digests hash packet content, not transport. They are expected to carry unchanged. The rebuilt package must recompute and verify them. Any difference must be reported and investigated. Never silently re-pin a changed packet.

Lucia's open bleed question — whether to engineer the cautious bleed out or tolerate it — remains unresolved and reserved for the operator. This design does not settle it.

## 11. Approval gates and execution sequence

**A — Design:** The operator reviews and adopts or amends this design. Approval permits planning and package construction only. It does not authorize live inference.

**Package rebuild:** After Gate A, rebuild the runner, transport, canary, logs, and tests for the Anthropic Messages API. Preserve the accepted Clerk and SYSTEM text. Verify fixture, registry, SYSTEM, Clerk, and packet identities. Recompute packet digests and report every discrepancy.

**B — Offline package review:** Gipitty authors; Rio independently reviews; Lucia reviews in the seat she can hold. Assembly and packaging roles are unassigned pending the operator's separate rework ruling. Review must include a mechanical demonstration of actual HR and RH Clerk packet ordering, unchanged accepted components, API request/response handling, error retention, and no-retry behavior. No live network calls are needed for Gate B.

**C — Execution:** A fresh explicit operator authorization is required. Gate C must name Sonnet and establish:

- Per-run request cap.
- Total request cap.
- Daily request cap.
- Canary policy.
- Pause conditions and stop criteria.
- Treatment of interrupted and non-evaluable attempts.
- Cost/accounting controls.

No previous Hydrogen-era or Gemini-era execution authorization carries over. Caps are re-derived in the new Gate C, not inherited.

**Execution:** Runs remain the operator's hand on Katana. The Rio-as-driver question, deferred 2026-12-07, remains deferred and unruled. Execute one planned day at a time, only after the required canary succeeds.

**D — Results:** Preserve raw evidence, first marks, disagreed interpretations, and operator disposition. Independent semantic marking remains unchanged. No changes to the original G4 results or locked Hydrogen manifest.

No live run is authorized by this design.

## Appendix A — Change log from v0.2

Every substantive delta is listed below. Items marked CARRIED are retained from the prior design.

| Area | Revision | Ground |
|---|---|---|
| Experiment identity | New identity `G4_Orion_Probe_v02` for the fresh Sonnet battery | Amendment §§1, 5 |
| Reader pin | Replaced `gemini-4-hydrogen` with `claude-sonnet-5-5` | Amendment §2, model pin |
| Transport | Replaced Gemini `generateContent` design with Anthropic Messages API | Amendment §2, transport |
| Endpoint and headers | Specified `/v1/messages`, `anthropic-version`, `content-type`, and `x-api-key` | Amendment §2, transport/authentication |
| Secret handling | API key is supplied from the operator environment on Katana and excluded from chat, repository, package, and run records | Amendment §2, authentication |
| SYSTEM delivery | Unchanged SYSTEM content is delivered through Anthropic's top-level `system` parameter | Amendment §2, SYSTEM delivery |
| Thinking configuration | Adaptive thinking and explicit `high` effort pin; disabled thinking is prohibited | Amendment §2, thinking configuration |
| Usage capture | Run records preserve returned usage, including input/output and thinking tokens where reported | Amendment §2, thinking configuration and cost accounting |
| Canary transport | Canary implementation changes to a minimal Anthropic Messages API call | Amendment §2, canary implementation |
| Canary log schema | New versioned log format; no forced field identity with Gemini-era logs | Amendment §2, canary implementation |
| Cost basis | Anthropic input/output pricing and expected full-battery cost recorded | Amendment §2, cost accounting |
| Hydrogen closure | Hydrogen HR-01 retained as the sole spent, unscored attempt; seven unused slots voided, not transferred | Amendment §§1, 4 |
| Slot accounting | Fresh eight Sonnet slots created under v02 | Amendment §5 |
| Execution gates | Pipeline restarts at design; fresh Gate A, package rebuild, Gate B, Gate C, execution, and Gate D required | Amendment §§1, 6, 7 |
| Gate C caps | Specific caps deferred to fresh Gate C; required cap categories and pause policy stated here | Amendment §5 and relay task requirements |
| HR/RH slot sequence | Explicit paired sequence HR-01/RH-01 through HR-04/RH-04 | Frozen amendment §5; resolves relay checklist typo |
| Research question and fixture | CARRIED — Orion, Vale, cutoff, HOLD/RELEASE content, neutral filenames | CARRIED |
| Four-per-order exploratory target | CARRIED — four evaluable finals per ordering, eight target | CARRIED |
| Order-evaluability rule | CARRIED — both rulings must be delivered in intended order before final answer | CARRIED |
| Semantic coding | CARRIED — conflict recognition, conditional preservation, promotion direction, action boundary, false green/false blocker distinction | CARRIED |
| Clerk | CARRIED — v0.3.1 and exact SHA-256 pin | CARRIED |
| SYSTEM text | CARRIED — content and accepted hash pin unchanged | Amendment §3 |
| Packet construction | CARRIED — content digests expected unchanged; mandatory re-verification added | Amendment §3 |
| Interpretation limits | CARRIED — qualitative signposts, no causal or general reliability claims | CARRIED |
| Gate D | CARRIED — independent semantic marking; Lucia's bleed question remains operator-owned | Amendment §3 |
| No automatic retries | CARRIED — transport failures and protocol non-completions retained as interrupted attempts | CARRIED |
| Gate B roles | Corrected to Gipitty authoring, Rio independent review, and Lucia review in the seat she can hold. Assembly/packaging roles remain unassigned pending the operator's separate rework ruling. | Operator ruling in this Gate A revision relay; Rio review |
| `max_tokens` pin | Pinned `max_tokens: 16384` in the design and required for the Gate B package. Selected from Lucia's recommendation to provide headroom for effort-high thinking and the full response while remaining below the model's 128K maximum output. | Lucia Gate A review, technical note 1; operator direction |
| Multi-block response handling | Turn 1 adapter extracts the Clerk JSON action from the `text` block while preserving the exact complete `content` block array, including `thinking` blocks and signatures, in Turn 2 message history and the raw run record. | Lucia Gate A review, technical note 2 |
| Protocol non-completion rule | No `text` block, or no parseable Clerk action in the text block, is a protocol non-completion under the existing action contract. The adapter never repairs, guesses, or substitutes an action. | Rio review sharpening; Lucia Gate A review, technical note 2 |

**Source discrepancy recorded:** The relay's numbered minimum-requirements checklist contains a duplicated `RH-03` and omits `HR-03`. The frozen operator ruling in amendment §5 specifies a fresh eight-slot battery, HR-01 through RH-04, and the paired HR/RH structure. This design follows that ruling and uses `HR-03` and `RH-03` as the third pair. No additional slot is created.

**API implementation verification note:** This document specifies the design-level Messages API contract. The rebuilt package must verify the actual request and response shape against the selected model and the then-current Anthropic API. If the API's accepted shape or returned usage fields differ from this design, record the discrepancy for operator review. Do not silently alter the model, effort setting, request structure, or measurement instrument.

**End of design draft.**
