**Updated Timeline with Capacity Buffer**



The effort ranges for all phases have been expanded by approximately 15–20 percent to provide operational grace. This adjustment accounts for currently unpredictable mental and emotional capacity. The milestone definitions, technical content, and governing constraints remain unchanged.



A formal review point is scheduled for approximately six months from today (February 2027). At that time the ranges and overall pacing may be revised based on observed capacity and progress.



### Revised Milestone-Driven Timeline



**Phase 0 — Server Hygiene**  

Milestone: nvidia-smi confirms 4 GB VRAM; a 3B/4B quantized model answers a curl request via llama-server (or equivalent) with explicit layer control; SSH keys, tmux, uv, git, and nano are functional.  

**Effort range**: 5–12 hours.



**Phase 1 — Fundamentals**  

Milestone: Script that walks a folder of Encyclopædia files and reports word counts, missing headers, and inconsistent spellings.  

**Effort range**: 24–48 hours.



**Phase 2 — Environment and Version Control**  

Milestone: Phase 1 script under Git with ≥10 honest commits; uv project initialized.  

**Effort range**: 10–19 hours.



**Phase 3 — Talking to the Model (Spine)**  

Milestone: Command-line tool that accepts a prompt, sends it to the local 3B/4B server, and returns a strictly structured JSON response. Temperature locked at 0.0.  

**Effort range**: 30–54 hours.



**Phase 4 — Structure**  

Milestone: `signal` CLI with operational subcommands only (`ask` returns structured data, `ingest` prepares quarantined data, `status` reports system state). TOML configuration and stdout logging retained.  

**Effort range**: 24–42 hours.



**Phase 5 — Deployment**  

Milestone: systemd user unit that starts on boot, restarts on failure, and exposes clean journalctl logs.  

**Effort range**: 14–30 hours.



**Phase 6 — Retrieval and Quarantine**  

Milestone: Ingestion path includes explicit validation before data reaches the vector store; query path returns sourced, structured answers only; single-file vector store retained.  

**Effort range**: 36–60 hours.



### Operating Notes



- Zero-progress periods remain progress-neutral.  

- Acceleration is permitted when surplus capacity appears.  

- The six-month review is mandatory before any further compression of the ranges.  



This version is now the active baseline. Confirm if it is to be locked or if additional adjustment is required.
