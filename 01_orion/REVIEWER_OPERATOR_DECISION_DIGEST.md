# The Signal — Reviewer and operator decision digest

**Scope:** Historical decisions relevant to the G4 Orion pilot, gathered from the user's relayed reviewer comments and confirmed operator messages. This digest is not a claim that we directly accessed reviewers' independent machines or created cryptographic signatures. Original receipts and exact accepted artifacts are included elsewhere.

| Date | Actor | Decision / observation | Governance consequence |
|---|---|---|---|
| 2026-11-29 | Rio & Lucia; operator | Frozen G4 clause verified unchanged by Rio. Both G4a and G4b Hydrogen responses promoted a branch-specific pending review as an established blocker. Operator approved **FAIL Tier 2** for both. | Older Hydrogen battery marked and later locked without rewriting first reviewer marks. |
| 2026-11-29 | Operator | Approved final lock of `hydrogen-final-manifest-2026-11-29-LOCKED.md`, SHA `f5f22f65…`, knowingly waiving minor editorial caveat. | Historical benchmark remains locked. |
| 2026-12-01 | Rio, Lucia | Approved experimental G4 Orion design v0.2. Rio confirmed Clerk `ORDER BY relative_path`, enabling neutral filename content-swap. | Gate A ready. |
| 2026-12-01 | Operator | **“approved”** (Gate A), explicitly adopting four per ordering and symmetrical no-precedence line. | Gate B package construction authorized. |
| 2026-12-01 | Rio | Independently verified Gate B ZIP SHA `7dc804dd…`, 24/24 checksums, unchanged engine, packet delivery order, packet digests, tests 13/13 and live lockout. **PASS**. | Independent offline evidence of package validity. |
| 2026-12-01 | Lucia | Static audit **CLEAN**: pins, reverse order, exposure, tests, blocked live mode. | Independent static concurrence. |
| 2026-12-01 | Operator | **“gate b accepted”**. | Gate B accepted. |
| 2026-12-01 | Rio | Gate C proposal `1fa26a1f…`: **CONCUR**; noted per-run/day/total caps, synthetic egress and canary operator decisions. | Proposal ready for operator ruling. |
| 2026-12-01 | Lucia | Gate C proposal: **APPROVED FOR GATE C**, compatible with runner. | Second review sign-off. |
| 2026-12-01 | Operator | **“gate c approved”**, including synthetic Orion egress and manual canary/caps in supplied Gate C JSON. | Live Orion authorized under strict conditions, not dispatched. |
| 2026-12-01 | Rio | Independently checked Gate C JSON SHA `2f31546b…`; valid HR-01, RH-04; foreign ID rejected. **PASS**. | Pre-execution artifact review cleared. |
| 2026-12-01 | Lucia | Gate C JSON static check **PASS**, including design/input pins, ID set, caps, attestations. | Pre-execution concurrence. |
| 2026-12-02 | Operator at Katana | ZIP/JSON verified, extracted package 24/24 OK, order proof reproduced, 13/13 tests, run plan offline, Day 1 ID authorization accepted. | Ready for preflight, not yet executed. |
| 2026-12-02 04:28 UTC | Operator at Katana | First separate manual canary -> **HTTP 503**, saved JSON log. | Pause Day 1. **Zero Orion run slots consumed.** |
| 2026-12-02 | Operator | Restored API terminal after Katana update, confirmed key environment variable; AI Studio showed 1 request used of displayed 20/day quota. | Credentials available at that point, provider state still requires fresh check. |

**Evidence hierarchy:** Keep original records/receipts and run-level JSON above this summary. If later primary evidence conflicts with this digest, re-evaluate the specific statement without silently rewriting the original source.
