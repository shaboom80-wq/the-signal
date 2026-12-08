# TINY BOARD | LOCAL AI LAB Authoritative Project Checkpoint

# TINY BOARD | LOCAL AI LAB

## Authoritative Project Checkpoint

Date: October 25, 2026Current phase: Local LLM development and validationActive project: The SignalCurrent working version: signal-v03.py

### IMPORTANT: Resume from this checkpoint

All initial installation, GPU configuration, Ollama setup, Quadlet construction, reboot validation, SSH configuration, and remote API connectivity testing have been completed successfully.

DO NOT resume at Quadlet construction. DO NOT repeat completed infrastructure tasks unless a new failure occurs.

The active next objective is The Signal v0.4: targeted correctness fixes.

## 1. Architecture

### Tiny Board: ASUS ROG Ally X

Operating system: Bazzite Deck, stable release 44.20261023

AMD Ryzen Z1 Extreme with integrated Radeon GPU

24 GB shared LPDDR5X memory

BIOS UMA graphics allocation: 16 GB

Boots directly into KDE Desktop

Steam Gaming Mode remains available

Runs rootless Podman and Ollama

Primary local AI inference server and mobile DAW

### Katana: MSI Katana GF76 11UD

Linux Mint development environment

User: shaboom

Handles Python development, testing, prompts, and AI client scripts

Connects to Tiny Board using SSH port forwarding

Also runs its own separate local Ollama server

Division of labor: Tiny Board provides GPU inference; Katana handles development and control.

## 2. Ollama and GPU: VERIFIED WORKING

Ollama runs inside an official container managed by a rootless Podman Quadlet.

Quadlet file:

~/.config/containers/systemd/ollama.container

Systemd user service:

ollama.service

Important configuration:

OLLAMA_IGPU_ENABLE=1

OLLAMA_VULKAN=1

/dev/dri GPU access

GroupAdd=keep-groups

Persistent Podman volume: ollama-data

Ollama bound through Podman to 127.0.0.1:11434

User lingering enabled: Linger=yes

### Successfully verified after actual system reboot

KDE Desktop booted successfully.

Quadlet launched Ollama automatically at 21:05:50 EDT on October 25.

Boot journal confirmed container creation, initialization, and startup.

systemctl --user is-active ollama.service returned active.

Ollama version: 0.40.11.

Vulkan detected AMD Ryzen Z1 Extreme (RADV PHOENIX).

Qwen 14B generated the expected response REBOOT OK.

ollama ps reported:

Model: qwen2.5-coder:14b

Loaded size: 9.5 GB

Processor: 100% GPU

Context: 4096

Backend: llama.cpp

Installed models include:

qwen2.5-coder:14b

qwen2.5-coder:1.5b

Conclusion: GPU inference, automatic service startup, and inference after reboot have all passed.

Do not modify the functioning Quadlet without a demonstrated reason.

## 3. Remote Access: RESTORED

Tiny Board LAN address during verification:

192.168.86.30

Tiny Board SSH user:

smcdaniel

SSH server was initially inactive after reboot. It was repaired using:

sudo systemctl enable --now sshd

Systemd reported creation of the service-enable symlink.

Katana reconnects with:

ssh -N -o ExitOnForwardFailure=yes \

  -L 127.0.0.1:11435:127.0.0.1:11434 \

  smcdaniel@192.168.86.30

Leave the SSH tunnel terminal running.

On Katana:

127.0.0.1:11434 = Katana's own local Ollama

127.0.0.1:11435 = Tiny Board's remote Ollama through SSH

Latest verified result: Katana successfully requested the remote /api/version endpoint and confirmed Ollama version 0.40.11.

Remote inference connectivity works.

SSH persistence was configured but has not yet undergone a second reboot test.

## 4. Power Management: CURRENT STATUS

KDE AC-power settings:

Inactive session: Do Nothing

Physical power-button press: Lock Screen

Screen may turn off automatically

Battery behavior left unchanged

Critical correction: An earlier dark display was mistakenly interpreted as system suspension.

It was actually display power management.

Therefore:

Genuine system suspend has NOT been demonstrated.

Suspend/resume stability has NOT been tested.

Model retention across suspend/resume has NOT been tested.

Do not claim suspend testing passed or failed.

Actual reboot persistence was verified separately and successfully.

## 5. The Signal: ACTIVE DEVELOPMENT

The Signal is a narrowly scoped benchmark of Qwen 2.5 Coder 14B as a local programming assistant.

Project directory on Katana:

~/signal/

Files verified present:

signal-api-v01.py

signal-v02.py

signal-v03.py

signal-debug-prompt.txt

signal-regression-prompt.txt

signal-v02-response.txt

signal-v03-response.txt

Katana also has a standard-library Ollama API client:

~/Downloads/katana_ollama_mint.py

Its default API endpoint is the Tiny Board tunnel on port 11435.

### The Signal specification

Create a single-file, Python-standard-library-only note-analysis tool that:

Recursively discovers .txt and .md files using pathlib.Path.rglob().

Logs and skips unsupported file extensions.

Reads notes as UTF-8 and handles UnicodeDecodeError.

Calculates line and word counts.

Makes a simple title guess.

Creates a human-readable report.txt.

No additional dependencies, integrations, frameworks, or unnecessary abstractions.

### Completed development

v0.1: Original Qwen-generated implementation. Basic mixed-file test passed, but empty-directory handling crashed.

v0.2: Fixed the crash but did not write a report for an empty directory.

v0.3: Fixed empty-directory report generation. Previously passed syntax, empty-directory, mixed-extension, nested-file, and invalid-UTF-8 targeted tests.

The actual source of signal-v03.py was reviewed in the most recent conversation.

### Latest identified correctness issues

Issue 1: Misleading directory header

build_report(notes) uses the parent directory of the first discovered note for the report header.

This can incorrectly report a nested folder instead of the user-selected root, and it loses the selected directory when no notes exist.

Issue 2: Generated report can be ingested as a note

The script writes report.txt into its current working directory. If that directory is also scanned, later runs can include the generated report as input, contaminating the results.

These are the next two candidate fixes, subject to the original scope requirements.

## 6. IMMEDIATE NEXT TASK

Resume development at The Signal v0.4.

Use signal-v03.py as the baseline.

Create a narrowly scoped prompt for the local Qwen 14B model requesting minimal corrections for the two identified issues.

Do not implement unrelated improvements.

Then:

Generate the revised candidate.

Save it as signal-v04.py, without overwriting v0.3.

Run syntax checks and targeted regression tests.

Compare behavior against v0.3.

Accept the change only if the original working behavior is preserved and the identified defects are corrected.

### Working rules

One terminal command or closely related action per checkpoint.

Never assume a pasted command actually executed.

Bare commands sent without results or an explicit question are likely accidental window-switch mistakes: ignore them rather than repeating instructions.

Distinguish Katana's local shell from Tiny Board's SSH shell.

Preserve working configurations.

Avoid unnecessary infrastructure changes or scope expansion.

Confirm results using observed output, not assumptions.

Core development principle:

Preserve what works. Fix only what's broken. Make the smallest reasonable change.

CURRENT RESUME POINT: THE SIGNAL v0.4. NOT QUADLET CONSTRUCTION.

## 7. THE SIGNAL v0.4: FINALIZED AND ACCEPTED

Status: Accepted and Verified (October 25, 2026)Accepted Code File: signal-v04-accepted.py (identical to signal-v04-corrected.py)

### Targeted Fixes Implemented in v0.4:

Selected Directory Header Fix: build_report(notes, root_directory) now correctly reports the user-selected root directory even when zero notes are discovered or when notes are nested.

Generated Report Exclusion: Added a path resolution check (path.resolve() != Path('report.txt').resolve()) to explicitly exclude report.txt from being ingested as a note during recursive scanning, preventing recursive contamination.

### Validation Summary:

Python Syntax: Passed (py_compile clean).

Targeted Tests: Successfully passed empty directory report generation, nested .txt/.md discovery, unsupported .json skipping, invalid UTF-8 decoding error handling, line/word/title metrics analysis, and nested report.txt exclusion.

Scope Discipline: Strictly adhered to minimal changes without expanding project scope or introducing extra dependencies.

8. PROJECT DIRECTION UPDATE — OCTOBER 26, 2026

The Signal's first practical application goal is local-LLM-assisted Google Docs library inventory, identification, summarization, categorization, local storage, search and eventually review-approved organization. Build a small ten-document read-only pilot first, with Drive IDs, explicit errors, source provenance and local SQLite storage. The eventual Obsidian organization objective from older ingestion notes is preserved as an undecided downstream destination. DO NOT alter the accepted v0.4 baseline or resume completed Quadlet/infrastructure setup; implement future functionality incrementally with tests. Current accepted implementation remains v0.4; no Drive ingestion, summary database or automatic organization is claimed to be running. Context isolation and evidence integrity are candidate design constraints; behavioral fine-tuning remains deferred. See the mission plan: https://docs.google.com/document/d/1ZCyfA5ZPnjdra278vxhKV6skRjvhtkeA11C6yKwKbyY/edit

# 9. SIGNAL MASTER ARCHIVE PRESERVATION — OCTOBER 31, 2026

Status: COMPLETED for the selected, discovered files. This is a preservation checkpoint, not a claim of exhaustive discovery of all Signal-related material on either computer.

Local archive location (Katana / Linux Mint): ~/The_Signal_Master/

Manifest: ~/The_Signal_Master/Inventory/SHA256SUMS.txt

Observed archive inventory: 178 regular files; approximately 12 MB total (du -sh displayed 12M). All 178 entries passed sha256sum --check --quiet, producing MASTER ARCHIVE INTEGRITY VERIFIED.

Source organization: TinyBoard/home-smcdaniel/ and Katana/home-shaboom/, retaining source-relative paths. Files include early ingestion scripts and Git history from Tiny Board; Katana's accepted signal-v04-accepted.py, earlier versions, correction prompts, raw model responses, test artifacts, and the 10-document pilot material; and selected historical Gemini/Grok records.

Transfer and verification: Tiny Board files were copied to Katana over the existing SSH connection. Read-only checksum comparisons passed for Tiny Board's ~/signal/ and the other selected transfers, Katana's selected development/pilot files, and nine historical Signal records. Originals on both devices remained in place. Working infrastructure and accepted v0.4 code were not changed.

Separate staging area: ~/The_Signal_Transfer_Staging/ contains 20 Katana development files and 10 Tiny Board ingestion/test files. The two staging directories were compared against their selected master sources and verified. An initial credential-keyword scan reported no matching filenames; this is NOT a comprehensive privacy or security audit.

Privacy and distribution: The private master also includes unrelated personal material copied with Tiny Board's notes_phase1 directory. Do not distribute the full master without a content review. Warpinator was not needed because SSH completed the transfer. No shareable package or external distribution was required.

Cloud-versus-local distinction: This Google Doc records the checkpoint only. The 178 archive files and SHA-256 manifest remain on Katana; they were not uploaded to Google Drive or placed under automatic cloud synchronization.

Project continuity: The Signal v0.4 remains the accepted baseline. The approved ten-document ingestion pilot remains the next active development milestone. Preserve the archive; do not restart completed infrastructure or promote historical designs into mandatory specifications.
