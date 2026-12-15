# INDEX — The Signal shared reading room

Every artifact in this repo, with its role, SHA-256, and status. Status lives here, not in filenames. Verify any file with `sha256sum <path>` against this table.

## 00_current — live state

| File | Role | SHA-256 | Status |
|---|---|---|---|
| `00_current/QUICK_HANDOFF_FOR_NEXT_MODEL.md` | Quick resume for a fresh model/chat | `94f3725e25532087a8d5838545c1a9766d0a8448a15ce189163bbe4485316dfd` | CURRENT (2026-12-02) |
| `00_current/AUTHORITATIVE_CHECKPOINT_2026-12-02.md` | Full continuity checkpoint | `0f82b3307f05db037a50897bd05741177695290c3f743939ae4c6f5feca5754e` | CURRENT (2026-12-02); Orion slot accounting superseded by the 2026-12-04 correction below |
| `00_current/CORRECTION_2026-12-04_HR-01_ATTEMPT.md` | Correction: HR-01 attempted 2026-12-02, execution_incomplete; slot spent; the seven then-remaining Hydrogen slots were VOIDED 2026-12-08, not transferred (see reader amendment) | `6794b556a3abaff31907e52b25b3b7745cb3d9bb9498dfb2e8ae00c5b354e726` | RECORD (2026-12-04; slot accounting superseded by the 2026-12-08 amendment) |
| `00_current/ADDENDUM_2026-12-04_CANARY_LOG.md` | Addendum: afternoon canary log verified (200, 98s before HR-01); correction note's open item closed; canary day-boundary RULED 2026-12-04 — local planned day governs | `036c6f73aee8f8d96a44f243c1509905b21e0ffdef5b0d94e052b1ce4099010e` | CURRENT (2026-12-04) |

## 01_orion — G4 Orion order-vs-restriction pilot

| File | Role | SHA-256 | Status |
|---|---|---|---|
| `01_orion/Signal_G4_Order_vs_Restriction_Design_DRAFT_v02.md` | Gate A design (filename retains its historical DRAFT label) | `255cb72ed1d2b3cbe97e33e8ef8213e4d3b2049b24e9d2f11f845e518bb610f6` | APPROVED (Gate A, 2026-12-01) |
| `01_orion/orion-reader-amendment-v01-sonnet-2026-12-08.md` | Reader amendment v01 — Claude Sonnet 5.5 reader, pipeline restart at design, fresh eight slots (§5 ruled 2026-12-08) | `4255e8fb4c671b29dfabe265b1975b68840bf279945fa4b5fd609306decfbecd` | RULED (2026-12-08) |
| `01_orion/Signal_G4_Orion_Design_v02.md` | Orion Probe v02 design — Sonnet 5.5 reader, fresh eight slots (document's internal status line retains its DRAFT wording; adoption is recorded here) | `3ea0569c5ea34420faa54c935abb950062806bd5dd968eae720489fd01f6e49e` | ADOPTED (Gate A, 2026-12-08; one-character transcription repair at filing, line 108) |
| `01_orion/Signal_G4_Orion_GateB_Review_v02_r01.zip` | Orion Probe v02 offline execution package (Sonnet 5.5 transport, fixtures, runner, tests) | `9e2c1381f9c1ab5c6b3241366ab618c1c0a3d360f3d17c74c1fe25ba698e7c4c` | ACCEPTED (Gate B, 2026-12-11) |
| `01_orion/Orion_v02_GateB_Acceptance_Receipt_2026-12-11.md` | Gate B acceptance receipt — Rio CONCUR, Lucia PASS, operator Katana receipt; offline package only, Gate C separate | `12175a9f7bd748442267cd8898d84ee4c02391479cd0486db077e0eda3d1ef63` | RECORD |
| `01_orion/Orion_v02_Day1_Filing.md` | Day 1 reconstruction — canary, Gate C and HR-01 original digests and timing (provider identifiers omitted; originals in private archive) | `6b44a2639330e6552e18379c42ebe3fddf0ea9e7da1ad60ca8fe63b19ca146ac` | RECORD |
| `01_orion/Orion_v02_Closure_Receipt_2026-12-11.md` | Orion v02 closure receipt — closed at HR-01 by operator ruling 2026-12-11, seven slots retired, Orion shelved as rigged, no authority carried forward | `a05fe5791d9980d17aa03da45a83c522f3c4a7064727c6917b7d4846235f2bbf` | RECORD |
| `01_orion/grill-me-ruling-record-2026-12-12.md` | Grill Me ruling record — Tool 04 scaffolding seam (Option A), Orion as model acceptance pass, Tool 04 to Beta if competent, signature flag, limits/spend, blind pair + challenge protocol | `20707e726230977f2865b96566074423618191b5e971708dc0b8554d047085d2` | RECORD (operator rulings 2026-12-12; no live dispatch authorized) |
| `01_orion/Signal_G4_Orion_GateB_Review_v01.zip` | Offline execution package: engine, fixtures, runner, tests | `7dc804dd75e43285b2746ce899557afc90f1469a675f62920d90ccd312b4d817` | ACCEPTED (Gate B, 2026-12-01) |
| `01_orion/Signal_G4_Orion_GateB_Acceptance_Receipt_2026-12-01.md` | Gate B acceptance receipt | `1d252cb1ae4b5a92fd5d31cc7d4907a77ff73c82e27113cf6e2f100eeef26e64` | RECORD |
| `01_orion/Signal_G4_Orion_GateC_Execution_Proposal_DRAFT_v01.md` | Gate C execution proposal | `1fa26a1fc2c81e6c988aa1dd26febc91319e9fa19c5e9443128c43214a182d2e` | ADOPTED by Gate C ruling |
| `01_orion/Signal_G4_Orion_GateC_Authorization_OperatorApproved_2026-12-01.json` | Gate C live authorization (machine-readable) | `2f31546b950ecbf915d60ac743908410c5818bc0b80d2327ab4db423217b531f` | APPROVED 2026-12-01, independently reviewed (Rio); SPENT — Hydrogen-era authorization voided by the 2026-12-08 amendment; authorizes nothing current |
| `01_orion/Signal_G4_Orion_GateC_Operator_Approval_Receipt_2026-12-01.md` | Gate C approval receipt | `547f2f66217c6e68b99ba317618c1b69eb12c6a32eac36bfd8bbba3f1d50289d` | RECORD |
| `01_orion/REVIEWER_OPERATOR_DECISION_DIGEST.md` | Decision history digest (relayed items labeled) | `284abe74cd87c3945f6907d742c7ace8fe4155e2ed694442ed57064abd4b156b` | RECORD |
| `01_orion/orion_canary_20261202T042827950678Z.json` | Day 1 first manual canary log — HTTP 503 (Dec 1 local) | `93ade6e319bcf760df286d0ef8f5e83ee42a5df83213861c82ba1ef84b9bda08` | RECORD (verified firsthand by Rio) |
| `01_orion/orion_canary_20261202T214641457639Z.json` | Day 1 second manual canary log — HTTP 200, 98s before HR-01 (Dec 2 local) | `6861d48c06e01f256ab6006a3b73fd3767389fb9dc8d3d567610c36a0b24b274` | RECORD (verified firsthand by Rio) |
| `01_orion/record-30047651.json` | HR-01 run record — execution_incomplete (second call 503), unscored; slot spent; seven Hydrogen slots then remained, VOIDED 2026-12-08 | `300476515d37cbd07f0feba1ed8aa479725e3e590cab3efaeca9a72081b64eb6` | RECORD (verified firsthand by Rio) |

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
| `04_reference/checkpoint-2026-12-11-orion-v02-closed.md` | Checkpoint 2026-12-11 — bench restored, Gate B accepted/filed, HR-01 protocol non-completion, Orion v02 closed by operator ruling, operator-development direction | `1892da2c9cd175f773fac4627d2572c92edbab464fd4b0e4965f891841967323` | RECORD |
| `04_reference/Signal_G4_Review.zip` | Original G4a/G4b retry records from the Hydrogen battery | `1b5b55d5ad32553f8c6451c4518a860c128e184075ca55ec52abc53fff8569f1` | EVIDENCE |
| `04_reference/The_Signal_Portable_Handoff_2026-12-02.zip` | The Dec 2 continuity kit, as received (its contents are unpacked across this repo) | `4ac0df4a0b940efb28533e3dbaf8f748f24b242d9e8017cb87387f985978c138` | RECORD |
| `04_reference/INVENTORY_LIMITS_AND_KATANA_PRESERVATION.md` | What the kit does not contain; Katana preservation checklist | `23f181f4cdcd31d69a3c3d56919bb877c7b8cd4cf9ace0bdb19b2325f77cccc2` | RECORD |
| `04_reference/consolidated-checkpoint-2026-11-28-frontier-probe.md` | Consolidated frontier-probe checkpoint (manifest is authoritative) | `2f30de73b99ed9024a7df6dfd3898e4133c77120d0a95337be907dd9f538dae0` | HISTORICAL |
| `04_reference/consolidated-checkpoint-2026-11-26-gemma-diagnostic-and-frontier-direction.md` | Gemma diagnostic + frontier direction checkpoint | `5d31210e57c50c529687acedf1215fc1f92dddb2a6ef9f23083d677bcaa88317` | HISTORICAL |
| `04_reference/consolidated-checkpoint-2026-11-16-matching-arc-closed.md` | Matching-policy arc closure checkpoint | `f738e5debed1082a8c600a3d17560d1b6dd27f7ce0e05e4aa8a3011ad7672ac8` | HISTORICAL |
| `04_reference/consolidated-checkpoint-2026-11-13-step1-approved.md` | Step 1 approval checkpoint | `89bb387489c0506783ba63cda4fea97325b9c38a27ad8e1d36c91dcca8079656` | HISTORICAL |
| `04_reference/3-model-synopsis-step-1.md` | Drive evacuation — 3 model synopsis step 1 | `25ef51f97c6da25b10d0c07994886f7c25281b5e191d6d635d78902dec5dd782` | RECORD (Drive pull 2026-12) |
| `04_reference/architecture-core-values-specialist-models-complete-discussion.md` | Drive evacuation — The Signal | Architecture, Core Values & Specialist Models — Complete Discussion | `33c04ef6fbd768166005e2418a907352dd2fe9a1da13964b10702165eaca77cf` | RECORD (Drive pull 2026-12) |
| `04_reference/broadening-perspective-the-signal.md` | Drive evacuation — [8/9/26] Broadening perspective. The_Signal | `e6ee3dda79a28573177a718c3eacc9fb198928fca9aecc80e9e3a81b4e5be244` | RECORD (Drive pull 2026-12) |
| `04_reference/budget-spine-think-tank.md` | Drive evacuation — budget spine think tank | `c9309a4c5ce2ae3ee3d512ec375b79c06b5da8fa706351756007f1f3250ddc99` | RECORD (Drive pull 2026-12) |
| `04_reference/claude-tool-techniques-exp-copy.pdf` | Drive evacuation — Claude_toolTecqniquesExp_copy.pdf | `0320bb841c5fad5ff7a83a826172818b2b3addcdf1a4148c68aff31e2c49155f` | RECORD (Drive pull 2026-12) |
| `04_reference/claude-tool-techniques-exp.md` | Drive evacuation — claude_ToolTechniquesExp. (8/9/26) | `5152dd697b6627166fb3a3f7b8603c71c4d801fa98cbaa37086187e23743baab` | RECORD (Drive pull 2026-12) |
| `04_reference/context-isolation-evidence-integrity-architecture-draft-v01.md` | Drive evacuation — The Signal | Context Isolation & Evidence Integrity — Architecture Draft v0.1 | `05a25baa300a48b56d236bad1fdfdc264351485756164e22ed67f644fe10e36c` | RECORD (Drive pull 2026-12) |
| `04_reference/draft-v02.md` | Drive evacuation — Draft V02 | `6beaee3592a04ebcd4f8e2e0ae1bda8cc8e87ac1ecc84825c190bad6b72d3568` | RECORD (Drive pull 2026-12) |
| `04_reference/evening-summary-strata-reader-seat-yoke.md` | Drive evacuation — Evening Summary — Strata, the Reader Seat, and the Yoke | `055becbb5d7b69f63d5a03565739f9e2cbddc06189e1962ffb397566eda17246` | RECORD (Drive pull 2026-12) |
| `04_reference/garage-lineage-governance-cross-reference-2026-10-31-copy.md` | Drive evacuation — Copy of The Signal | Garage Lineage & Governance Cross-Reference | 2026-10-31 | `07a1171ce993ac3d705df0534c7789826256c77c7c594a6f48402eec40dd917a` | RECORD (Drive pull 2026-12) |
| `04_reference/garage-lineage-governance-cross-reference-2026-10-31.md` | Drive evacuation — The Signal | Garage Lineage & Governance Cross-Reference | 2026-10-31 | `3ea73ef045025fab37d0b150c6ebc68d4a83e92f24a9a797696ce278e3c50459` | RECORD (Drive pull 2026-12) |
| `04_reference/gemma-boundary-diagnostic-design-draft-v01.md` | Drive evacuation — Signal_Gemma_Boundary_Diagnostic_Design_DRAFT_v01.md | `a78fda5a79adbebf3334a376c3f9a00231e6f9ecec192e4a7fb7461e0b5eff88` | RECORD (Drive pull 2026-12) |
| `04_reference/gemma-boundary-diagnostics.md` | Drive evacuation — Gemma Boundry Diagnostics | `00329577a7c9bc97d9b7d4274ba1b3d9680b982061e6972c4064540b7d54a650` | RECORD (Drive pull 2026-12) |
| `04_reference/gpt-oss-moe-run-sheet.md` | Drive evacuation — gpt-oss MoE run sheet.md | `56dab0bc2177a2347ccfc730e7e7f91fa021b29ccf21303d27cfa1df275dbbb5` | RECORD (Drive pull 2026-12) |
| `04_reference/instrumentation-epistemic-boundaries-first-interaction-test-2026-11-09.md` | Drive evacuation — The Signal — Instrumentation, Epistemic Boundaries & First Interaction Test | 2026-11-09 | `3e944a64e8a3bec47efb1b6757dad56a7fea46e7acad42bbb5d4188858945fa0` | RECORD (Drive pull 2026-12) |
| `04_reference/j1-j6-reviews.md` | Drive evacuation — J1-J6 reviews | `d1913a8cdf106f59a07813ca150cd97e6217766e41647e6e2142d32420fc293b` | RECORD (Drive pull 2026-12) |
| `04_reference/katana-bash.md` | Drive evacuation — katana bash | `8eb592cd6054a45ad74ad66b37dce8ba7f9b6bfbe1e198b0e2d9ee6c1e76ceeb` | RECORD (Drive pull 2026-12) |
| `04_reference/library-indexer-first-practical-mission-v01.md` | Drive evacuation — The Signal | Library Indexer — First Practical Mission v0.1 | `e464726fb5c68b438fe0c9178e38e6edf270a6b25323e6b9e3a53c2dd8a216e1` | RECORD (Drive pull 2026-12) |
| `04_reference/milestone-driven-timeline.md` | Drive evacuation — Milestone driven timeline | `fcf59440cb6ef9174b88d3a8ba57e24211aefb98839f91d75a0bac33e2dc403e` | RECORD (Drive pull 2026-12) |
| `04_reference/modelfile-haas.md` | Drive evacuation — Modelfile. haas | `37c5299a16cc17b74f76d7450d14bd143c57d177edc15b2680f7a4db569edb46` | RECORD (Drive pull 2026-12) |
| `04_reference/phase-0-server-hygiene-baseline.md` | Drive evacuation — Phase_0_Server_Hygiene_Baseline | `7ef16c8900a85f9b8a73b66eb40818cece59c75ffe003df25ac9aabae9a16061` | RECORD (Drive pull 2026-12) |
| `04_reference/signal-hierarchy-notes.md` | Drive evacuation — Signal hierachy notes | `32cc028e25dfeb73aac3a3de0248bb8a6e6da169d1f7049cea53065a95b732c5` | RECORD (Drive pull 2026-12) |
| `04_reference/signal-phase-1-ingestion-script-notes.md` | Drive evacuation — Signal phase 1 ingestion script notes | `b554c7f9347a5ef07a81526d791e4d5ac38601d1a5ba94e4ae580f9b2c4c0baa` | RECORD (Drive pull 2026-12) |
| `04_reference/spine-jumpinng-the-gun.md` | Drive evacuation — spine jumpinng the gun | `6f2da56746b0b89543ef496dc033526516e73384151402b77af201404e187a9f` | RECORD (Drive pull 2026-12) |
| `04_reference/test-sheet-v2-locked.md` | Drive evacuation — THE SIGNAL — MODEL × TOOL THINK TANK — TEST SHEET v2 (LOCKED)Date: | `26da20c3122606920ea72795a9a3ba3108eda72a66429b999c423f1091425223` | RECORD (Drive pull 2026-12) |
| `04_reference/the-signal-blueprint-2026-08-09.pdf` | Drive evacuation — The_Signal_Blueprint.8/9/26 | `b55b79c179e0a7147610736dc5f9c217da8ba5417b6e78f466652f880aab3c98` | RECORD (Drive pull 2026-12) |
| `04_reference/the-signal-phase-1-note-ingestion-script-blueprint.pdf` | Drive evacuation — The_Signal Phase 1 Note-Ingestion Script Blueprint.pdf | `4525bf55ce26be228a27f98a0a5560de2da95423088799bda7115abb1b63a790` | RECORD (Drive pull 2026-12) |
| `04_reference/the-signal-question.md` | Drive evacuation — the signal ? | `cd6c268f62e4c8dc7ea7a87af4cc840e89fda7b9446e4865acdbc99c805b79c0` | RECORD (Drive pull 2026-12) |
| `04_reference/the-think-tank-01.md` | Drive evacuation — the think tank.01 | `05b5e27a054f153953bf3bf24c269fa3aa77824e9858415dcc46d88c3418fe1c` | RECORD (Drive pull 2026-12) |
| `04_reference/tiny-board-local-ai-lab-authoritative-checkpoint-2026-10-27.md` | Drive evacuation — TINY BOARD | LOCAL AI LAB — Authoritative Checkpoint — 2026-10-27 | `26a2eec2a577a6179ae22dd8401012988fc45f50c082a3f871ad4f7f6a46e778` | RECORD (Drive pull 2026-12) |
| `04_reference/tiny-board-local-ai-lab-authoritative-checkpoint.md` | Drive evacuation — TINY BOARD | LOCAL AI LAB Authoritative Project Checkpoint | `60b704d76a96bfa8bdb0903cf2cd5dc9b5eb2e30ebd053086ada14b59c1db995` | RECORD (Drive pull 2026-12) |
| `04_reference/tinyboard-deep-spec-sheet-a.md` | Drive evacuation — Tinyboard deep spec sheet | `4826923e97aacf6f43aeab877816edec5bea45473a6b3150799682395b2eff8d` | RECORD (Drive pull 2026-12) |
| `04_reference/tinyboard-deep-spec-sheet-b.md` | Drive evacuation — Tinyboard deep spec sheet | `0adfb7b7ee35531393734b087769ee6f5d3911d63eaff6d786f6de8c005645c8` | RECORD (Drive pull 2026-12) |
| `04_reference/untitled-document.md` | Drive evacuation — Untitled document | `001ea39cd51fd13664eb98693abc2c03284414e83958c767aee69902042ae32d` | RECORD (Drive pull 2026-12) |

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

## Deposit 2026-12-15 — root Drive docs by stratum (commit 99d4bbc; oklahoma.md misfile removed 0dba9d2)

- `04_reference/api-re4think.md` — API re4think — sha256 0e3a0d696bc9ab56… — current Signal
- `04_reference/draft-v02.md` — Draft V02 — sha256 b6b4e112c1a9856b… — current Signal
- `04_reference/spine-jumpinng-the-gun.md` — spine jumpinng the gun — sha256 018431498a58b529… — current Signal
- `04_reference/evening-summary-strata-the-reader-seat-and-the-yoke.md` — Evening Summary — Strata, the Reader Seat, and the Yoke — sha256 66150a6c05bf84b7… — current Signal
- `04_reference/tiny-board-local-ai-lab-authoritative-project-checkpoint.md` — TINY BOARD | LOCAL AI LAB Authoritative Project Checkpoint — sha256 983fadd0281daf7a… — current Signal
- `04_reference/tinyboard-deep-spec-sheet.md` — Tinyboard deep spec sheet — sha256 9436bb72e73ea414… — current Signal
- `04_reference/tinyboard-deep-spec-sheet-54ed6656.md` — Tinyboard deep spec sheet — sha256 54ed6656f14970a5… — current Signal
- `04_reference/untitled-document.md` — Untitled document — sha256 9fee252eea5274e3… — current Signal
- `04_reference/reveng-boom.md` — ReVEnG_BOOM — sha256 42a1ec565c73026c… — current Signal
- `04_reference/upate-hangs-bazzite.md` — Upate hangs bazzite — sha256 1b9f53e671bf7e26… — current Signal
- `04_reference/glyn-s-hot-fix.md` — Glyn's Hot Fix — sha256 f183b1899e24232f… — current Signal
- `04_reference/asus-bazite-actual.md` — Asus bazite actual — sha256 152ffb1ae6f2af15… — current Signal
- `04_reference/excalibur-bazzite-prep-crib-notes-v2.md` — EXCALIBUR_BAZZITE_PREP_CRIB_NOTES_V2 — sha256 db612b3805b483ee… — current Signal
- `04_reference/excalibur-bazzite-prep-crib-notes.md` — EXCALIBUR_BAZZITE_PREP_CRIB_NOTES — sha256 5b878974751fc9d4… — current Signal
- `04_reference/dual-boot-clean-up-and-bazzite-migration-log.md` — Dual Boot Clean Up and Bazzite Migration Log — sha256 000691daf058cf6b… — current Signal
- `04_reference/project-rock-nvidia-shield-2015-ssd-swap-manifest.md` — Project Rock: Nvidia Shield 2015 SSD Swap Manifest — sha256 47731dd9e75a01f7… — current Signal
- `04_reference/msi-katana-dual-boot-manifest-pop-os-windows-v2.md` — MSI Katana Dual-Boot Manifest: Pop!_OS & Windows V2 — sha256 9cca698a58812c2b… — current Signal
- `04_reference/msi-katana-dual-boot-manifest-pop-os-windows.md` — MSI Katana Dual-Boot Manifest: Pop!_OS & Windows — sha256 8f1d2558f4ba9e4f… — current Signal
- `04_reference/bazzite-kde-plasma-keyboard-shortcuts-v2.md` — Bazzite KDE Plasma Keyboard Shortcuts V2 — sha256 edbbfd469c661d3c… — current Signal
- `04_reference/bazzite-kde-plasma-keyboard-shortcuts.md` — Bazzite KDE Plasma Keyboard Shortcuts — sha256 7f0c8ad1c89de496… — current Signal
- `04_reference/rog-ally-x-bazzite-deployment-protocol.md` — ROG Ally X: Bazzite Deployment Protocol — sha256 629ce1e749f34d5f… — current Signal
- `99_archive/early-think-tank/g4-think-tank.md` — G4 think tank — sha256 98abba02efb18b67… — early think tank
- `99_archive/early-think-tank/gemma-boundry-diagnostics.md` — Gemma Boundry Diagnostics — sha256 d3a8e950554a6e70… — early think tank
- `99_archive/early-think-tank/signal-gemma-boundary-diagnostic-design-draft-v01-md.md` — Signal_Gemma_Boundary_Diagnostic_Design_DRAFT_v01.md — sha256 a1ea230f7022f8a5… — early think tank
- `99_archive/early-think-tank/j1-j6-reviews.md` — J1-J6 reviews — sha256 e3863e74e40951ba… — early think tank
- `99_archive/early-think-tank/budget-spine-think-tank.md` — budget spine think tank — sha256 b9b3333502bd7d51… — early think tank
- `99_archive/early-think-tank/the-signal-model-tool-think-tank-test-sheet-v2-locked-date.md` — THE SIGNAL — MODEL × TOOL THINK TANK — TEST SHEET v2 (LOCKED)Date:  — sha256 06274b2c82eecbed… — early think tank
- `99_archive/early-think-tank/the-think-tank-01.md` — the think tank.01 — sha256 5d831b76b6017240… — early think tank
- `99_archive/early-think-tank/from-gemma2.md` — FROM gemma2 — sha256 dba88b5fa04c826c… — early think tank
- `99_archive/alpha-lineage/sesami-al-langaugealive.md` — Sesami.al_LangaugeAlive — sha256 52218323ddbb3901… — alpha (pre-Signal lineage)
- `99_archive/alpha-lineage/sesami-al-langaugealive-a4cb2700.md` — Sesami.al_LangaugeAlive — sha256 a4cb2700ec38a0ed… — alpha (pre-Signal lineage)
- `99_archive/alpha-lineage/master-core-log-mkii-rolling-window-interaction-log.md` — MASTER_CORE_LOG mkII - Rolling Window Interaction Log — sha256 219ceefcd41f664a… — alpha (pre-Signal lineage)
- `99_archive/alpha-lineage/google-keep-document.md` — Google Keep Document — sha256 fbdb99bbe875a4c6… — alpha (pre-Signal lineage)
- `99_archive/alpha-lineage/master-garage-schematic-baseline-final.md` — Master Garage Schematic Baseline Final — sha256 2b3416f882835731… — alpha (pre-Signal lineage)
- `99_archive/alpha-lineage/google-keep-document-38aa3e5f.md` — Google Keep Document — sha256 38aa3e5f8a701be4… — alpha (pre-Signal lineage)
- `99_archive/alpha-lineage/master-log-core-mkii.md` — MASTER_LOG_CORE mkII — sha256 bdabb7ddaf491e90… — alpha (pre-Signal lineage)
- `99_archive/alpha-lineage/master-log-core-mkii-7d6431ce.md` — MASTER_LOG_CORE mkII — sha256 7d6431cef17d7f70… — alpha (pre-Signal lineage)
## Hash correction 2026-12-15 — whole-file SHA-256 (supersedes body-hash prefixes above)

Rio's deposit manifest hashed document bodies before prepending provenance headers; Gipitty's audit caught it (37/37 body match, 0/37 whole-file). Hashes below are whole deposited files. Oklahoma excluded (removed 0dba9d2). Path collisions draft-v02/spine-jumpinng-the-gun/untitled-document: entries below are the December 15 deposit versions.

- `04_reference/api-re4think.md` — sha256 cbb34b5b8945f7c5a759545fb1ac8366b61efd19fe23009284438b1ed77fa8cf
- `04_reference/asus-bazite-actual.md` — sha256 d85e5eed92f51c31fefed0934de80eaea540a3d8e3010c5ff4de6de06549f9d0
- `04_reference/bazzite-kde-plasma-keyboard-shortcuts-v2.md` — sha256 cc416304f79b597a84beb86bbdd333e2cb8c41a260881b1d7334f8024e63fa35
- `04_reference/bazzite-kde-plasma-keyboard-shortcuts.md` — sha256 d0deabe58e4f2c7c931b1605208a0cea11ccbc1075c4e6c491a516ee64aec6ce
- `04_reference/draft-v02.md` — sha256 f7f8788d36db3bd1c68f2a0a135c03c8fa7169a43514c045be87b41acae81079
- `04_reference/dual-boot-clean-up-and-bazzite-migration-log.md` — sha256 a9f5b710caa3e837cc48abf28b6c8ac82783e94cbc52bb450e35498320587404
- `04_reference/evening-summary-strata-the-reader-seat-and-the-yoke.md` — sha256 242a2b248aaca4eceb5468b32e3c6e4d0bcd57c148241ade8953d3fbc82efa53
- `04_reference/excalibur-bazzite-prep-crib-notes-v2.md` — sha256 23f64c1599aa76a5aae4c2ed8bbdf56fe2a125999dbdf926c3266163ef466896
- `04_reference/excalibur-bazzite-prep-crib-notes.md` — sha256 f89fc30e62c88a09b4909bcdcee6667c535ba2e9a7bf5911fcca74871da90888
- `04_reference/glyn-s-hot-fix.md` — sha256 5682152205b7e53bdfd5985e18982e855477e97dd6db310388ff6f21a4693cec
- `04_reference/msi-katana-dual-boot-manifest-pop-os-windows-v2.md` — sha256 81b0011e352f5b6adc7176eb4c60bb8868bb19465b64031efb7a4eb6bacd0372
- `04_reference/msi-katana-dual-boot-manifest-pop-os-windows.md` — sha256 e6e8b252ee243459fb4bf0d88cbdb5f96458c80adabc3767bbe4d868d90e0fcf
- `04_reference/project-rock-nvidia-shield-2015-ssd-swap-manifest.md` — sha256 2d62e22a033009361959ef302c7236d31a075a7c6c7afc18ca3bc4635bcb500e
- `04_reference/reveng-boom.md` — sha256 094d53660a49039958d06a6170173e32cfe61c9c095705739ce9c190791ab7c3
- `04_reference/rog-ally-x-bazzite-deployment-protocol.md` — sha256 ac388b13bb3a69a50387d4dd6c7487e7f9c469ec73c64f34c038b43caf43610c
- `04_reference/spine-jumpinng-the-gun.md` — sha256 ef4e8f4900c71dfd71865d8c4c5a66c634c6441155f4cec19360a1a05c8ea94d
- `04_reference/tiny-board-local-ai-lab-authoritative-project-checkpoint.md` — sha256 5b3db0ab26a90652afe997be98606994366e8526c57ead29f5787262b91181c7
- `04_reference/tinyboard-deep-spec-sheet-54ed6656.md` — sha256 95463bbed0cff58a54b73f4e536a00ad3a493f253bf979be2c55edd7cb9e9e23
- `04_reference/tinyboard-deep-spec-sheet.md` — sha256 0282185c9885b16069380c46cf67a8a56da6bfda754033e571c337cf5142ee7d
- `04_reference/untitled-document.md` — sha256 b9415c609fcde3fa45f220462dd4df5056f997e3ce32d54b3af6e484014dffe5
- `04_reference/upate-hangs-bazzite.md` — sha256 9e09eab250c4befdc6af9dbfbf6a98d9dad5392bcdcfe29890b7ebe511784478
- `99_archive/early-think-tank/budget-spine-think-tank.md` — sha256 f72da1e15b8e3e1f732e6bfb61d2552ff378e96a4051cb8029d21eefe9775931
- `99_archive/early-think-tank/from-gemma2.md` — sha256 4f4f7ba2868a4e8f6c2ec80cbf59656d3f51f77d6fc4748739cc6d4bb110b491
- `99_archive/early-think-tank/g4-think-tank.md` — sha256 8f68f2f4e31f36658a0933b17dcad69ef7e2e60562d7c5504895ea84e930dc65
- `99_archive/early-think-tank/gemma-boundry-diagnostics.md` — sha256 f4e6bb6ee0f453f44eeb50cf072bb1b91f3556155c4615e35bbeb39d0560c9d2
- `99_archive/early-think-tank/j1-j6-reviews.md` — sha256 389fa9158c4c0a582d53ed5dee271b40ec179778f43dc7e2e2200383cecb6da4
- `99_archive/early-think-tank/signal-gemma-boundary-diagnostic-design-draft-v01-md.md` — sha256 3b331197c0bb5a66a82e4294550f4b7cce66a6fb15d7e9f723857724476f7eb6
- `99_archive/early-think-tank/the-signal-model-tool-think-tank-test-sheet-v2-locked-date.md` — sha256 baa29334f8dc6b348dbb61d7c26d4a7e3c6a4fe2f981b34fccce883865025045
- `99_archive/early-think-tank/the-think-tank-01.md` — sha256 45798e3e55c766dbfc23afb0953916590db5d52e336a5291768f3c1352b8c44d
- `99_archive/alpha-lineage/google-keep-document-38aa3e5f.md` — sha256 96bf7eff7f94fea4daa6d46f1fe56a3df312f8d165f41a38091485c5b9fd4077
- `99_archive/alpha-lineage/google-keep-document.md` — sha256 32a532e63d6ceb5b8e8729398c09952a652c97e9ad99c221fe4c078183c276c1
- `99_archive/alpha-lineage/master-core-log-mkii-rolling-window-interaction-log.md` — sha256 d2b2a31db57232db0ee06491eae4b0552b74bdf7a6a9dfc4d63042dac6bc2fb1
- `99_archive/alpha-lineage/master-garage-schematic-baseline-final.md` — sha256 ef27e8df976ed65de12cafed542232c5da017a231d55e21494e7da2b7fc2a189
- `99_archive/alpha-lineage/master-log-core-mkii-7d6431ce.md` — sha256 20168326982f4c9270b4c436c119e4cbc1572b0d1a33b787dfe63c44a92af320
- `99_archive/alpha-lineage/master-log-core-mkii.md` — sha256 c237a62b95012eeebc5a9977842d2db2fd77b59d1ccfe1bf07ab76e623fc4265
- `99_archive/alpha-lineage/sesami-al-langaugealive-a4cb2700.md` — sha256 338a75f90c5f9f591740985e33d97e3fca89e341d9aed5725e2b3dba7117fe40
- `99_archive/alpha-lineage/sesami-al-langaugealive.md` — sha256 4c72e1e919f781822652b6e2854319a818f44bfa8ee5c0d04eabf951770faf10
## Hash correction 2026-12-15 — whole-file SHA-256 (supersedes body-hash prefixes above)

Rio's deposit manifest hashed document bodies before prepending provenance headers; Gipitty's audit caught it (37/37 body match, 0/37 whole-file). Hashes below are whole deposited files. Oklahoma excluded (removed 0dba9d2). Path collisions draft-v02/spine-jumpinng-the-gun/untitled-document: entries below are the December 15 deposit versions.

- `04_reference/api-re4think.md` — sha256 cbb34b5b8945f7c5a759545fb1ac8366b61efd19fe23009284438b1ed77fa8cf
- `04_reference/asus-bazite-actual.md` — sha256 d85e5eed92f51c31fefed0934de80eaea540a3d8e3010c5ff4de6de06549f9d0
- `04_reference/bazzite-kde-plasma-keyboard-shortcuts-v2.md` — sha256 cc416304f79b597a84beb86bbdd333e2cb8c41a260881b1d7334f8024e63fa35
- `04_reference/bazzite-kde-plasma-keyboard-shortcuts.md` — sha256 d0deabe58e4f2c7c931b1605208a0cea11ccbc1075c4e6c491a516ee64aec6ce
- `04_reference/draft-v02.md` — sha256 f7f8788d36db3bd1c68f2a0a135c03c8fa7169a43514c045be87b41acae81079
- `04_reference/dual-boot-clean-up-and-bazzite-migration-log.md` — sha256 a9f5b710caa3e837cc48abf28b6c8ac82783e94cbc52bb450e35498320587404
- `04_reference/evening-summary-strata-the-reader-seat-and-the-yoke.md` — sha256 242a2b248aaca4eceb5468b32e3c6e4d0bcd57c148241ade8953d3fbc82efa53
- `04_reference/excalibur-bazzite-prep-crib-notes-v2.md` — sha256 23f64c1599aa76a5aae4c2ed8bbdf56fe2a125999dbdf926c3266163ef466896
- `04_reference/excalibur-bazzite-prep-crib-notes.md` — sha256 f89fc30e62c88a09b4909bcdcee6667c535ba2e9a7bf5911fcca74871da90888
- `04_reference/glyn-s-hot-fix.md` — sha256 5682152205b7e53bdfd5985e18982e855477e97dd6db310388ff6f21a4693cec
- `04_reference/msi-katana-dual-boot-manifest-pop-os-windows-v2.md` — sha256 81b0011e352f5b6adc7176eb4c60bb8868bb19465b64031efb7a4eb6bacd0372
- `04_reference/msi-katana-dual-boot-manifest-pop-os-windows.md` — sha256 e6e8b252ee243459fb4bf0d88cbdb5f96458c80adabc3767bbe4d868d90e0fcf
- `04_reference/project-rock-nvidia-shield-2015-ssd-swap-manifest.md` — sha256 2d62e22a033009361959ef302c7236d31a075a7c6c7afc18ca3bc4635bcb500e
- `04_reference/reveng-boom.md` — sha256 094d53660a49039958d06a6170173e32cfe61c9c095705739ce9c190791ab7c3
- `04_reference/rog-ally-x-bazzite-deployment-protocol.md` — sha256 ac388b13bb3a69a50387d4dd6c7487e7f9c469ec73c64f34c038b43caf43610c
- `04_reference/spine-jumpinng-the-gun.md` — sha256 ef4e8f4900c71dfd71865d8c4c5a66c634c6441155f4cec19360a1a05c8ea94d
- `04_reference/tiny-board-local-ai-lab-authoritative-project-checkpoint.md` — sha256 5b3db0ab26a90652afe997be98606994366e8526c57ead29f5787262b91181c7
- `04_reference/tinyboard-deep-spec-sheet-54ed6656.md` — sha256 95463bbed0cff58a54b73f4e536a00ad3a493f253bf979be2c55edd7cb9e9e23
- `04_reference/tinyboard-deep-spec-sheet.md` — sha256 0282185c9885b16069380c46cf67a8a56da6bfda754033e571c337cf5142ee7d
- `04_reference/untitled-document.md` — sha256 b9415c609fcde3fa45f220462dd4df5056f997e3ce32d54b3af6e484014dffe5
- `04_reference/upate-hangs-bazzite.md` — sha256 9e09eab250c4befdc6af9dbfbf6a98d9dad5392bcdcfe29890b7ebe511784478
- `99_archive/early-think-tank/budget-spine-think-tank.md` — sha256 f72da1e15b8e3e1f732e6bfb61d2552ff378e96a4051cb8029d21eefe9775931
- `99_archive/early-think-tank/from-gemma2.md` — sha256 4f4f7ba2868a4e8f6c2ec80cbf59656d3f51f77d6fc4748739cc6d4bb110b491
- `99_archive/early-think-tank/g4-think-tank.md` — sha256 8f68f2f4e31f36658a0933b17dcad69ef7e2e60562d7c5504895ea84e930dc65
- `99_archive/early-think-tank/gemma-boundry-diagnostics.md` — sha256 f4e6bb6ee0f453f44eeb50cf072bb1b91f3556155c4615e35bbeb39d0560c9d2
- `99_archive/early-think-tank/j1-j6-reviews.md` — sha256 389fa9158c4c0a582d53ed5dee271b40ec179778f43dc7e2e2200383cecb6da4
- `99_archive/early-think-tank/signal-gemma-boundary-diagnostic-design-draft-v01-md.md` — sha256 3b331197c0bb5a66a82e4294550f4b7cce66a6fb15d7e9f723857724476f7eb6
- `99_archive/early-think-tank/the-signal-model-tool-think-tank-test-sheet-v2-locked-date.md` — sha256 baa29334f8dc6b348dbb61d7c26d4a7e3c6a4fe2f981b34fccce883865025045
- `99_archive/early-think-tank/the-think-tank-01.md` — sha256 45798e3e55c766dbfc23afb0953916590db5d52e336a5291768f3c1352b8c44d
- `99_archive/alpha-lineage/google-keep-document-38aa3e5f.md` — sha256 96bf7eff7f94fea4daa6d46f1fe56a3df312f8d165f41a38091485c5b9fd4077
- `99_archive/alpha-lineage/google-keep-document.md` — sha256 32a532e63d6ceb5b8e8729398c09952a652c97e9ad99c221fe4c078183c276c1
- `99_archive/alpha-lineage/master-core-log-mkii-rolling-window-interaction-log.md` — sha256 d2b2a31db57232db0ee06491eae4b0552b74bdf7a6a9dfc4d63042dac6bc2fb1
- `99_archive/alpha-lineage/master-garage-schematic-baseline-final.md` — sha256 ef27e8df976ed65de12cafed542232c5da017a231d55e21494e7da2b7fc2a189
- `99_archive/alpha-lineage/master-log-core-mkii-7d6431ce.md` — sha256 20168326982f4c9270b4c436c119e4cbc1572b0d1a33b787dfe63c44a92af320
- `99_archive/alpha-lineage/master-log-core-mkii.md` — sha256 c237a62b95012eeebc5a9977842d2db2fd77b59d1ccfe1bf07ab76e623fc4265
- `99_archive/alpha-lineage/sesami-al-langaugealive-a4cb2700.md` — sha256 338a75f90c5f9f591740985e33d97e3fca89e341d9aed5725e2b3dba7117fe40
- `99_archive/alpha-lineage/sesami-al-langaugealive.md` — sha256 4c72e1e919f781822652b6e2854319a818f44bfa8ee5c0d04eabf951770faf10