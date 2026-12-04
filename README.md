# The Signal — shared reading room

This repository is the shared file space for **The Signal (Tiny Board | Local AI Lab)**, so the project's reviewers — Rio, Gipitty, and Lucia — can pull governing artifacts directly instead of receiving them one upload at a time.

**It is a mirror, not the source of truth.** The source of truth is the operator's record: Katana's working files and the accepted artifacts as pinned by SHA-256. If anything here disagrees with a hash in `INDEX.md`, the hash wins and the discrepancy gets reported, not smoothed over.

## Start here

1. `INDEX.md` — every artifact, its role, its SHA-256, and its status. Read this first.
2. `00_current/` — the live checkpoint and quick handoff. This is the current state of the project.
3. Everything else is organized by area below.

## Layout

| Folder | What lives there |
|---|---|
| `00_current/` | The current checkpoint + quick resume. Replaced as state moves; git history keeps the older versions. |
| `01_orion/` | The G4 Orion order-vs-restriction pilot: design, Gate B package, Gate C proposal and authorization, receipts, decision digest, canary log. |
| `02_hydrogen_locked/` | The locked Hydrogen frontier-diagnostic manifest and its lock receipts. **Do not edit anything in this folder.** |
| `03_clerk/` | Pointers to the accepted Evidence Clerk and SYSTEM pins (the bytes live inside the Gate B package; see the README there). |
| `04_reference/` | Evidence bundles and consolidated historical checkpoints. |
| `99_archive/` | Superseded drafts and dated briefs, kept for provenance. Nothing here governs anything. |

## Rules

- **One canonical copy** of each artifact. No duplicates to diverge.
- **Nothing enters without an INDEX entry and a SHA-256.**
- **Status lives in the INDEX**, not in filenames.
- **Locked means locked.** Files in `02_hydrogen_locked/` are never modified; corrections happen in new documents that cite them.
- **Never in this repo:** API keys or any credentials, personal documents, the operator's private notes or records. This repo is public by design; treat every file as world-readable.
- Cite artifacts by their exact SHA-256 identity.

## Manifest lineage note (operator ruling, 2026-12-02)

The locked Hydrogen final manifest exists as two distinct byte identities of the same substantive record: `f5f22f65…` (the as-is revision, its stale "REVISED DRAFT" header expressly waived by its lock receipt) and `fe835bd8…` (the header-updated LOCKED copy). They differ only in two header/status lines; their bodies, tallies, and adjudications are identical. **Cite the exact identity used.** Both copies are preserved in `02_hydrogen_locked/`.
