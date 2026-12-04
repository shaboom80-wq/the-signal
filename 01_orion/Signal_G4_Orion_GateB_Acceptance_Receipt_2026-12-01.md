# THE SIGNAL | G4 Orion — Gate B Operator Acceptance

**Recorded:** 2026-12-01  
**Decision:** **GATE B ACCEPTED**  
**Operator's words:** “gate b accepted”

## Accepted object

- Package: `Signal_G4_Orion_GateB_Review_v01.zip`
- SHA-256: `7dc804dd75e43285b2746ce899557afc90f1469a675f62920d90ccd312b4d817`
- Governing Gate A design bytes: SHA-256 `255cb72ed1d2b3cbe97e33e8ef8213e4d3b2049b24e9d2f11f845e518bb610f6`
- Pinned inputs manifest: SHA-256 `d89eeed754588c8c2010a67a2eb8c2d921e3a96df2d2be7601ecfabae5faff8e`

## Basis of acceptance

Rio reported independent offline package review **PASS** in a separate environment, including package checksums, accepted engine identities, both delivered-order demonstrations using the real Clerk, 13/13 new offline tests, and rejection of unauthorized live execution. Lucia reported a clean static audit and independently identified the same package controls. These are attributed reviewer findings, not claimed as direct operator-run tests.

At receipt creation, the ZIP file and Gate A design available in this conversation recomputed to the hashes above; the ZIP passed structural integrity inspection. No model inference was performed as part of this receipt.

## Scope of operator ruling

Gate B is accepted as an **offline review and integrity milestone**. It permits preparation and review of a separate Gate C execution proposal. It **does not** authorize a canary, model preflight, live inference, API traffic, automatic retry, reopening a sealed run slot, fixture modification, or a change to the locked G4/Hydrogen evidence.

**Current project gate:** Gate C **NOT AUTHORIZED**. An explicit subsequent operator decision must set run IDs, finite budgets, canary policy, stop criteria and synthetic-data egress approval before any live attempt.

This is an append-only decision receipt associated with the approved package; it does not alter its bytes or claim to be a cryptographic operator signature.
