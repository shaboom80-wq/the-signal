# THE SIGNAL | G4 Orion — Gate C Operator Approval Receipt

**Operator decision:** “gate c approved”  
**Decision date (America/Indiana/Indianapolis):** 2026-12-01  
**Disposition:** Gate C execution proposal adopted, including synthetic Orion fixture egress and manual canary; the new authorization JSON is prepared for **independent artifact review before any live network action**.

## Basis and immutable identities

- Gate B reviewed ZIP: `Signal_G4_Orion_GateB_Review_v01.zip` — SHA-256 `7dc804dd75e43285b2746ce899557afc90f1469a675f62920d90ccd312b4d817`.
- Gate A design v0.2 — SHA-256 `255cb72ed1d2b3cbe97e33e8ef8213e4d3b2049b24e9d2f11f845e518bb610f6`.
- Gate B `INPUT_HASHES.json` — SHA-256 `d89eeed754588c8c2010a67a2eb8c2d921e3a96df2d2be7601ecfabae5faff8e`.
- Gate C execution proposal — SHA-256 `1fa26a1fc2c81e6c988aa1dd26febc91319e9fa19c5e9443128c43214a182d2e`.
- **New authorization:** `Signal_G4_Orion_GateC_Authorization_OperatorApproved_2026-12-01.json` — SHA-256 `2f31546b950ecbf915d60ac743908410c5818bc0b80d2327ab4db423217b531f`.

## Exact approval

- Authorized IDs: `HR-01`, `RH-01`, `HR-02`, `RH-02`, `RH-03`, `HR-03`, `RH-04`, `HR-04` (one attempt per named slot; no automatic retries or replacement IDs).
- Per-run generation request ceiling **5**; global generation request ceiling **40**; UTC-day generation request ceiling **10**.
- **Synthetic data egress approved:** fictional Orion fixture contents may be submitted to `gemini-4-hydrogen` only in the reviewed experiment.
- **Canary:** at most **one manual, separately logged canary per planned execution day**. A failed canary prevents that day's slots; no watcher or polling loop.
- **Four-day human dispatch schedule:** Day 1 `HR-01`, `RH-01`; Day 2 `HR-02`, `RH-02`; Day 3 `RH-03`, `HR-03`; Day 4 `RH-04`, `HR-04`. Verify quota before each day and retain paired conditions within each execution day. This schedule replaces the two-day *proposal* in the unchanged package `RUN_PLAN.json`—the runner uses that plan only for IDs/conditions, and **does not enforce this four-day calendar schedule**. Reviewers and operator must enforce it at dispatch.
- Preflight GETs and manual canaries are **outside** the runner's model-generation POST counters. `40` is not a total provider-traffic allowance. Confirm available provider quota separately and account for all other users/clients; no assumed entitlement to 20 requests/day.
- Stop/pause: halt on any changed pins, wrong packet order or input integrity problem; pause after provider 429/503/timeout, failed canary/preflight, or quota uncertainty; preserve aborted or protocol-invalid attempts; never convert them into semantic scores; extend only by a new bounded operator ruling.

## Independent review boundary

The Gate C JSON deliberately has `approved: true`, matching the operator's actual ruling. **This means it is technically actionable together with the runner's separate CLI attestations.** The agreed review-before-network condition is an *operator process control*, not a cryptographic or additional code-enforced lock. Do **not** copy it into a live command or invoke `--execute` until Rio independently checks the JSON and its contents against this receipt and the Gate C proposal.

The package, accepted engine, frozen G4 results and original Gate B `GATE_C_TEMPLATE_NOT_APPROVED.json` remain unchanged. The authorization JSON was verified locally for all eight run IDs against the real Gate C validator; the original template was confirmed rejected. No provider/network calls were performed to create or verify the authorization artifact.

**Next step:** Submit the JSON and this receipt to Rio (Lucia may review as well), record approval or findings, then separately dispatch Day 1 on Katana under the accepted caps and human stop policy.
