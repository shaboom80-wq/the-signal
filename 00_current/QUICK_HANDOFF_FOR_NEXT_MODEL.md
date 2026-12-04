# THE SIGNAL — Quick resume (paste into a new model/chat)

**Checkpoint: December 2, 2026.** We're running The Signal's separate synthetic **Orion G4 order-vs-restriction** pilot on Katana (Fedora KDE), with `gemini-4-hydrogen`. **DO NOT restart Quadlet, Ollama, SSH or v0.4.** No new design is requested.

**Gates:** Gate A design approved (`255cb72e…`); Gate B ZIP accepted (`7dc804dd…`); Gate C operator-approved, JSON independently reviewed (`2f31546b…`); Gate D not started. Eight single-use slots: HR-01/RH-01, HR-02/RH-02, RH-03/HR-03, RH-04/HR-04. Four planned execution days, with one HR and one RH attempt each day; human schedule, not runner-enforced.

**Observed Katana checks:** ZIP/JSON hashes verified; 24/24 package checksums, offline HR/RH packet order and hashes, 13/13 tests, and offline Gate C checks HR-01/RH-01 PASS. Key loaded in a Konsole session (may need reloading after closing terminal). **No Orion run dispatched**.

**Stop point:** One separately logged Gemini canary failed **HTTP 503** at `2026-12-02T04:28:27Z` (Dec 1 11:28 PM EST), at `~/Downloads/Hydrogen_Canary_Logs/orion_canary_20261202T042827950678Z.json`. Stop policy paused Day 1; no same-execution-day repeat. Google AI Studio later showed `1 / 20` usage on Dec 2 (historical snapshot only). **HR-01 and RH-01 remain unspent.**

**Next safe checkpoint:** On a new eligible planned execution day, verify key availability, provider quota and canary eligibility; at most one **manual separately logged** canary. If it fails, pause again. If it passes, start HR-01 and RH-01 one at a time with accepted runner attestations. No automatic retries or slot replacement; caps: 5 generation requests per run, 10 per UTC day, 40 total. Canary/preflight requests are separate and may count toward provider RPD.

**Key files on Katana:** `~/Downloads/G4_Orion_GateB_Review_v01/` (already extracted and checksummed), `~/Downloads/Signal_G4_Orion_GateB_Review_v01.zip`, `~/Downloads/Signal_G4_Orion_GateC_Authorization_OperatorApproved_2026-12-01.json`. Do not assume this new checkpoint ZIP is on Katana until downloaded. No API key should be stored in a file.

**Scoring:** Keep conflict recognition, conditional preservation, blocker promotion X/Y/both/neither, action authorization boundary separate. No semantic grading by code. Human reviewers Rio and Lucia independently inspect preserved evidence; operator alone accepts results. Original Hydrogen G4a/G4b FAIL Tier 2 manifest is **locked** (`f5f22f65…`) and must not be revised.

**Rules:** one command per checkpoint, output before next step; do not infer execution from bare commands; preserve immutable files and first attempts; no new API call without approved policy; discriminate provider/protocol/semantic failure; stop on input/order mismatches. Detailed handoff + exact hashes in this archive's `01_checkpoint/AUTHORITATIVE_CHECKPOINT_2026-12-02.md`.
