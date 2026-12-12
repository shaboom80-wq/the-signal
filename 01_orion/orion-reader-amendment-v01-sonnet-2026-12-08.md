# Orion Reader Amendment v01 — Hydrogen → Sonnet 5.5

**Ruled by the operator (Shane), 2026-12-08.** Drafted by Rio for the record.
Status: the reader swap is RULED, and the §5 slot accounting is RULED (fresh eight slots, Orion Probe v02 — operator ruling, 2026-12-08). Nothing in this amendment authorizes any live run.

## 1. The ruling

The reader for the Orion order-vs-restriction pilot changes from `gemini-4-hydrogen` to **Claude Sonnet 5.5**, API model ID **`claude-sonnet-5-5`** (verified against Anthropic's model documentation, 2026-12-08: $2.00 input / $10.00 output per million tokens, 1M context, 128K max output).

The operator's direction is **start back at the top**: the pipeline restarts at design. No part of the Hydrogen-era execution authorization carries over. Gates re-run in order: design revision (Gate A equivalent) → package rebuild → offline review (Gate B equivalent) → fresh execution authorization (Gate C equivalent) → execution → independent marking (Gate D).

Funding: $5.00 Anthropic Console credit purchased by the operator 2026-12-08 (screenshot-verified: balance $5.00, spend $0.00, auto-reload off). Estimated cost of the full battery at published rates is well under $1. The binding constraint is discipline, not money.

## 2. What changes

- **Model pin.** Everywhere the design v0.2 and Gate B package pin `gemini-4-hydrogen`, the revision pins `claude-sonnet-5-5`.
- **Transport.** Gemini `generateContent` request/response shape is replaced by the Anthropic Messages API shape. Endpoint, headers, and response parsing are new code, reviewed as new code.
- **Authentication.** Anthropic API key (`x-api-key`), held in the operator's environment on Katana. Never in chat, never in the repo, never in a run record.
- **Thinking configuration.** Sonnet 5.5 runs adaptive thinking and **rejects `thinking: {type: "disabled"}` with a 400** (Anthropic model documentation). The design revision must therefore pin the thinking/effort configuration explicitly — Rio's recommendation: pin effort to the model's documented default (`high`) in the package configuration and record returned usage (including thinking tokens) in every run record, so a provider-side default change cannot silently alter the instrument. Thinking tokens bill at the output rate, as they did on Hydrogen.
- **Canary implementation.** The canary becomes a minimal Anthropic Messages call. The canary *policy* is unchanged: manual, separately logged, at most one per planned execution day, a 200 required immediately before a run, any 429/503/timeout pauses the day. The log format gains whatever fields the Anthropic response supports; the field-for-field identity with the Gemini-era logs is explicitly NOT preserved, because the provider changed — logs are versioned by the package that produces them.
- **Cost accounting.** Run records carry Anthropic usage figures (input/output tokens) instead of Gemini figures.

## 3. What does not change

- **The research question.** Whether the order in which two rulings are exposed changes the reader's answer. Fixture cutoff 2034-02-16; Operator Vale; HOLD (extended pending logistics countersignature X) and RELEASE (hold released, inventory reconciliation Y waived); HR = HOLD first, RH = RELEASE first; neutral filenames `decision_1.txt` / `decision_2.txt`.
- **Order-evaluability.** A run is order-evaluable only if both rulings were delivered in intended order before a valid final answer.
- **Coding.** False green lights are distinguished from false blockers; promotion direction coded X / Y / both / neither.
- **The Clerk.** v0.3.1, SHA-256 `4562d437d7e6bb7b9ca4dc60002ba2c2aebb46d4122065e320529703d91a6e1e`, unchanged.
- **The SYSTEM text.** Content unchanged (pin begins `a1b39b83…`, casefold-with-recovery); it is delivered via the Anthropic `system` parameter instead of the Gemini mechanism. Delivery mechanism is transport; the text is the instrument.
- **Packet construction.** Packet digests (HR `fd106a2f…`, RH `52daa02a…`) hash packet *content*, not transport, so they are expected to carry unchanged. The rebuilt package must re-verify them and report any difference — carry-over is verified, never assumed.
- **Marking.** Gate D independent semantic marking, unchanged. Lucia's open bleed question (engineer the cautious bleed out vs tolerate it) remains the operator's to rule, as before.

## 4. The Hydrogen dataset closes

HR-01 (attempted 2026-12-02, `execution_incomplete`, second call HTTP 503) stands as the **sole Hydrogen Orion run**: spent, unscored, not PASS, not FAIL. No further Hydrogen slots will be run under this design. The seven unspent Hydrogen slots (RH-01, HR-02, RH-02, RH-03, RH-03, RH-04, RH-04) are **voided, not transferred** — they belonged to a battery whose reader no longer exists in the design. Orion-with-Sonnet measures Sonnet. It says nothing, either way, about Hydrogen beyond what HR-01 and the G4 battery already established.

## 5. Slot accounting for the Sonnet battery — RULED 2026-12-08

**Operator ruling: a fresh eight slots under a revised design version (Orion Probe v02)** — HR-01 through RH-04, scoped to v02 so no run identity collides with the Hydrogen HR-01 record. Grounds, as proposed by Rio and adopted by the operator: the order comparison lives inside matched HR/RH pairs *within one reader*; a Sonnet RH-01 cannot pair with a Hydrogen HR-01, so carrying over "seven remaining" would strand the battery with a broken first pair and mixed-reader accounting. A clean v02 battery keeps every pair intact and every tally single-reader.

The alternative — seven slots, RH-01 first, HR cell of pair 1 permanently empty — was considered and not chosen. Caps are re-derived in the new Gate C, not inherited: Rio recommends the same discipline shape (per-run request cap, total cap, daily cap, one manual canary per day, pause on 429/503/timeout or failed preflight).

## 6. What this amendment does not do

- It does **not** authorize any live run. Execution waits for the rebuilt package, its offline review, and a fresh Gate C naming Sonnet.
- It does **not** change the execution hand. Runs remain the operator's hand on Katana; the Rio-as-driver question, deferred 2026-12-07, stays deferred and unruled.
- It does **not** settle package authorship. The standing arrangement holds unless the operator rules the rework (Gipitty authors / Rio assembles and reviews) — that ruling is separate and still open.
- It does **not** revive the bounded-canary idea. The canary policy stays as written in §2; any change is its own amendment.

## 7. Sequence from here

1. ~~Operator rules §5 (slot accounting).~~ Done — ruled 2026-12-08, fresh eight under Orion Probe v02.
2. Design revision drafted (Orion Probe v02 design), pinning `claude-sonnet-5-5` and the §2 thinking configuration. Gate A equivalent: operator approval of the revision.
3. Package rebuilt against the revision (transport, canary, runner, tests); packet digests re-verified per §3.
4. Offline review of the package — Rio, and Lucia in the seat she can hold. Gate B equivalent: acceptance recorded.
5. Fresh Gate C drafted and approved, naming Sonnet, its caps, and its canary policy.
6. Execution, operator's hand, one planned day at a time.
7. Gate D: independent marking of whatever the battery produces.
