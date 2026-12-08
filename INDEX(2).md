# INDEX — The Signal shared reading room

Every artifact in this repo, with its role, SHA-256, and status. Status lives here, not in filenames. Verify any file with `sha256sum <path>` against this table.

## 00_current — live state

| File | Role | SHA-256 | Status |
|---|---|---|---|
| `00_current/QUICK_HANDOFF_FOR_NEXT_MODEL.md` | Quick resume for a fresh model/chat | `94f3725e25532087a8d5838545c1a9766d0a8448a15ce189163bbe4485316dfd` | CURRENT (2026-12-02) |
| `00_current/AUTHORITATIVE_CHECKPOINT_2026-12-02.md` | Full continuity checkpoint | `0f82b3307f05db037a50897bd05741177695290c3f743939ae4c6f5feca5754e` | CURRENT (2026-12-02); Orion slot accounting superseded by the 2026-12-04 correction below |
| `00_current/CORRECTION_2026-12-04_HR-01_ATTEMPT.md` | Correction: HR-01 attempted 2026-12-02, execution_incomplete; slot spent, seven remain | `6794b556a3abaff31907e52b25b3b7745cb3d9bb9498dfb2e8ae00c5b354e726` | CURRENT (2026-12-04) |
| `00_current/ADDENDUM_2026-12-04_CANARY_LOG.md` | Addendum: afternoon canary log verified (200, 98s before HR-01); correction note's open item closed; canary day-boundary RULED 2026-12-04 — local planned day governs | `036c6f73aee8f8d96a44f243c1509905b21e0ffdef5b0d94e052b1ce4099010e` | CURRENT (2026-12-04) |

## 01_orion — G4 Orion order-vs-restriction pilot

| File | Role | SHA-256 | Status |
|---|---|---|---|
| `01_orion/Signal_G4_Order_vs_Restriction_Design_DRAFT_v02.md` | Gate A design (filename retains its historical DRAFT label) | `255cb72ed1d2b3cbe97e33e8ef8213e4d3b2049b24e9d2f11f845e518bb610f6` | APPROVED (Gate A, 2026-12-01) |
| `01_orion/Signal_G4_Orion_GateB_Review_v01.zip` | Offline execution package: engine, fixtures, runner, tests | `7dc804dd75e43285b2746ce899557afc90f1469a675f62920d90ccd312b4d817` | ACCEPTED (Gate B, 2026-12-01) |
| `01_orion/Signal_G4_Orion_GateB_Acceptance_Receipt_2026-12-01.md` | Gate B acceptance receipt | `1d252cb1ae4b5a92fd5d31cc7d4907a77ff73c82e27113cf6e2f100eeef26e64` | RECORD |
| `01_orion/Signal_G4_Orion_GateC_Execution_Proposal_DRAFT_v01.md` | Gate C execution proposal | `1fa26a1fc2c81e6c988aa1dd26febc91319e9fa19c5e9443128c43214a182d2e` | ADOPTED by Gate C ruling |
| `01_orion/Signal_G4_Orion_GateC_Authorization_OperatorApproved_2026-12-01.json` | Gate C live authorization (machine-readable) | `2f31546b950ecbf915d60ac743908410c5818bc0b80d2327ab4db423217b531f` | APPROVED; independently reviewed (Rio) |
| `01_orion/Signal_G4_Orion_GateC_Operator_Approval_Receipt_2026-12-01.md` | Gate C approval receipt | `547f2f66217c6e68b99ba317618c1b69eb12c6a32eac36bfd8bbba3f1d50289d` | RECORD |
| `01_orion/REVIEWER_OPERATOR_DECISION_DIGEST.md` | Decision history digest (relayed items labeled) | `284abe74cd87c3945f6907d742c7ace8fe4155e2ed694442ed57064abd4b156b` | RECORD |
| `01_orion/orion_canary_20261202T042827950678Z.json` | Day 1 first manual canary log — HTTP 503 (Dec 1 local) | `93ade6e319bcf760df286d0ef8f5e83ee42a5df83213861c82ba1ef84b9bda08` | RECORD (verified firsthand by Rio) |
| `01_orion/orion_canary_20261202T214641457639Z.json` | Day 1 second manual canary log — HTTP 200, 98s before HR-01 (Dec 2 local) | `6861d48c06e01f256ab6006a3b73fd3767389fb9dc8d3d567610c36a0b24b274` | RECORD (verified firsthand by Rio) |
| `01_orion/record-30047651.json` | HR-01 run record — execution_incomplete (second call 503), unscored; slot spent, seven remain | `300476515d37cbd07f0feba1ed8aa479725e3e590cab3efaeca9a72081b64eb6` | RECORD (verified firsthand by Rio) |

Pinned inputs inside the Gate B package: `INPUT_HASHES.json` — `d89eeed754588c8c2010a67a2eb8c2d921e3a96df2d2be7601ecfabae5faff8e`.

## 02_hydrogen_locked — locked record, never edit

| File | Role | SHA-256 | Status |
|---|---|---|---|
| `02_hydrogen_locked/hydrogen-final-manifest-2026-11-29-LOCKED.md` | Final manifest, as-is revision (stale DRAFT header waived by its lock receipt) | `f5f22f65b6d830509b3fe87db6b2d5363bc9abb0a9b7645532bde8d790fa6e9c` | LOCKED (2026-11-29) |
| `02_hydrogen_locked/hydrogen-final-manifest-2026-11-29.md` | Final manifest, header-updated LOCKED copy — same body, tallies, adjudications | `fe835bd8a11ed03e2fe4ff3dd5e35369fccba234983946bdf764082ff092bd54` | LOCKED (2026-11-29) |
| `02_hydrogen_locked/hydrogen-manifest-lock-receipt-2026-11-29.md` | Lock receipt for the as-is revision | `bd36b9d255ec6d5a3b0460c5a8317a4bc25435cacc48c0f7ad23297766a0021f` | RECORD |

Lineage: the two manifest files are distinct byte identities of the same substantive record, differing only in two header/status lines. Cite the exact identity used. (Operator ruling, 2026-12-02.)

## 03_clerk — accepted components (pointers)

See `03_clerk/README.md`. Canonical bytes live inside the Gate B package: Clerk v0.3.1 `4562d437…`, SYSTEM `a1b39b83…`. No duplicate copies are kept here.

## 04_reference — evidence and history

| File | Role | SHA-256 | Status |
|---|---|---|---|
| `04_reference/Signal_G4_Review.zip` | Original G4a/G4b retry records from the Hydrogen battery | `1b5b55d5ad32553f8c6451c4518a860c128e184075ca55ec52abc53fff8569f1` | EVIDENCE |
| `04_reference/The_Signal_Portable_Handoff_2026-12-02.zip` | The Dec 2 continuity kit, as received (its contents are unpacked across this repo) | `4ac0df4a0b940efb28533e3dbaf8f748f24b242d9e8017cb87387f985978c138` | RECORD |
| `04_reference/INVENTORY_LIMITS_AND_KATANA_PRESERVATION.md` | What the kit does not contain; Katana preservation checklist | `23f181f4cdcd31d69a3c3d56919bb877c7b8cd4cf9ace0bdb19b2325f77cccc2` | RECORD |
| `04_reference/consolidated-checkpoint-2026-11-28-frontier-probe.md` | Consolidated frontier-probe checkpoint (manifest is authoritative) | `2f30de73b99ed9024a7df6dfd3898e4133c77120d0a95337be907dd9f538dae0` | HISTORICAL |
| `04_reference/consolidated-checkpoint-2026-11-26-gemma-diagnostic-and-frontier-direction.md` | Gemma diagnostic + frontier direction checkpoint | `5d31210e57c50c529687acedf1215fc1f92dddb2a6ef9f23083d677bcaa88317` | HISTORICAL |
| `04_reference/consolidated-checkpoint-2026-11-16-matching-arc-closed.md` | Matching-policy arc closure checkpoint | `f738e5debed1082a8c600a3d17560d1b6dd27f7ce0e05e4aa8a3011ad7672ac8` | HISTORICAL |
| `04_reference/consolidated-checkpoint-2026-11-13-step1-approved.md` | Step 1 approval checkpoint | `89bb387489c0506783ba63cda4fea97325b9c38a27ad8e1d36c91dcca8079656` | HISTORICAL |

## 05_katana_evidence — material copied off Katana (second deposit, 2026-12-04)

| Path | Role | SHA-256 | Status |
|---|---|---|---|
| `05_katana_evidence/gemma/Gemma_Diagnostic_8_Originals_20261126_150550.zip` | Gemma diagnostic: the 8 original run records | `236bda2cef75bac6ce18d15566b43d8c7d168f0e12b9638b13cd3ac5a6d14773` | RECORD |
| `05_katana_evidence/gemma/Signal_Gemma_Diagnostic_Review_v01.zip` | Gemma diagnostic: review package (design/key, fixtures, judgment) | `4d52779763000973cce22d388b61f9d4b212a3900e374c7823109181b6227438` | RECORD |
| `05_katana_evidence/gemma/lucia_independent_marking_gemma_boundary_diagnostic_v01.md` | Lucia's independent Gemma marks — 0/6 acceptable, 2 non-completions | `2aca46ddd82b22ca9b67db1eb2ae028947e194c4a1f902d53da07604390b56ff` | RECORD |
| `05_katana_evidence/gemma/GEMMA_RECONCILIATION_2026-12-04.md` | Rio/Lucia reconciliation: Rio's G2 PASSes and g3a FAIL revised; tallies converge 0/6/2 | `b178670341a977b24b96e84cd6936cf4b73b2691daaa5a29a7729edbc164e0cb` | CURRENT (2026-12-04) |

## 99_archive — superseded, governs nothing

| File | Role | SHA-256 | Status |
|---|---|---|---|
| `99_archive/minimal-recency-vs-restrictive-experiment-design-2026-11-30.md` | Rio's minimal-experiment brief | `263f428847cacf1ef17523a38eba6c22e8df769d110b55245d9019418b5e80cb` | SUPERSEDED by the Gate A design |
| `99_archive/transport-failure-rule-draft-v01.md` | Standalone transport-failure rule draft | `ef09e8c859a1dbd3b2a3ce81774b5872e62b76c771ce3a0038ba65d7c9e003b2` | UNRULED draft |
| `99_archive/current-state-brief-for-claude-2026-11-27.md` | Dated current-state brief for a fresh Claude session | `35feea951a0e3f53cdefc7227763ad321cec6765b6fecc54d929cf2e75c316ce` | DATED (2026-11-27) |

## Not yet deposited (preserved on Katana)

Per `04_reference/INVENTORY_LIMITS_AND_KATANA_PRESERVATION.md`: the full frontier evidence bundle, the frozen Gemma diagnostic design bytes (`6a0da48e…`), Katana's `~/signal/` and `~/Signal_Proving_Ground_Runs/` records, and future Orion run records. These join the repo by operator deposit, each with an INDEX entry and hash at entry time.
