# Handoff inventory limits and Katana preservation checklist

This portable ZIP **contains** the exact accepted Gate B ZIP, Gate C JSON, design bytes, proposal, acceptance receipts, locked Hydrogen manifest, G4 record ZIP, and reviewer decision digest. Hashes of each copy are in `INVENTORY_SHA256.txt`.

**Not in this ZIP, although they may exist on Katana:**

- Orion canary output `~/Downloads/Hydrogen_Canary_Logs/orion_canary_20261202T042827950678Z.json` — its observed content is transcribed in the checkpoint, but the JSON bytes were never uploaded to this ChatGPT session.
- Entire raw Frontier Diagnostic evidence bundle (`Signal_Frontier_Evidence_v01.zip`) and all earlier failed retry logs, including raw provider failure records.
- Frozen merged Gemma design `6a0da48e…` as bytes; its reviewed clause is described in locked manifest only.
- Locally generated live Orion records — **none have yet been observed**, since all 8 run slots are unspent.
- API key or private credential material — **intentionally excluded**.

**Katana preservation recommendation (no shell action automatically performed):**

1. Download this ZIP onto Katana; do not unzip it on top of the accepted Gate B directory. Save it as a separate backup/workspace.
2. Keep current `~/Downloads/G4_Orion_GateB_Review_v01` folder intact. Preserve existing Gate B ZIP and Gate C JSON in Downloads; never overwrite accepted files to match this package unless an explicit new verification and operator decision warrants it.
3. Back up the *original* canary JSON and the relevant `~/Signal_Proving_Ground_Runs/` records separately. Their absence from the portable ZIP must not be mistaken for absence on Katana.
4. Preserve the SHA-256 identities of accepted artifacts during any file copy. The exact bytes, not filenames alone, establish identity.
5. No automatic sync with Google Drive, GitHub or Katana took place while creating this handoff.
