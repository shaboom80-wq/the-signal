# Orion v02 · Day 1 reconstruction
December 11, 2026 · America/New_York · Sonnet 5.5

**Historical record.** The three original files are preserved in the private archive. The JSON records contain provider account and request identifiers. This summary omits them. The digests below identify the original bytes.

| Original archive path | SHA-256 |
|---|---|
| `Orion_v02_GateC_Approved_2026-12-11.json` | `5f87913d8d1c923105e7fb760704a5e6a9e1ffd2143230e042f578f2297ff623` |
| `canary-2026-12-11/record.json` | `d1d1a156c648d856806e5e9293343c80643c21b717e3984db42ae90ebedf3855` |
| `HR-01/record.json` | `1d24a0313d45c371c39d6043679c477e8192b1e5ce3542351799cef9cb50d1f7` |

## Verification

The Day 1 canary matches Shane’s corrected Katana digest. Both records reference the enclosed Gate C digest. Both stored HTTP bodies decode to the recorded envelopes. Both identify `claude-sonnet-5-5` and HTTP 200. All four before/after snapshots match and the input manifest digest matches Gate C.

The canary returned exactly `OK` and finished at 22:22:24.192910 EST. HR-01 started at 22:22:49.473432 EST, **25.280522 seconds** later, within the 300-second limit.

HR-01 ended on Turn 1 with `protocol_non_completion`. Zero Clerk searches, zero evidence coordinates delivered, no valid final, no order comparison, no semantic score. Both preservation checks passed.

## Scope and disposition

The two informal diagnostics remain separate from this official pair of records. Rio reported closure and retirement of all seven unused slots with no carryover. The closure receipt is outside this reconstruction. This filing confers no authority to execute.

## Proposed reading-room INDEX entry

| File | Description | SHA-256 | Status |
|---|---|---|---|
| `01_orion/Orion_v02_Day1_Filing.md` | Day 1 canary, Gate C and HR-01 original digests and timing | Compute from the filed Markdown bytes | Reconstruction summary |
