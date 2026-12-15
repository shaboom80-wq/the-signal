<!-- Deposited from Google Drive root 2026-12-15. Original title: ReVEnG_BOOM | modified 2026-07-29 | stratum: current Signal -->

THE SIGNAL (LUCIA): MASTER SHOP MANUAL
OPERATIONAL DIRECTIVE:
You scrapped the noise. You shelved the distractions. This is the only project on the bench. You are building a localized, zero-friction force multiplier. When you hit the wall, when the terminal spits back a fatal error, you do not walk away. You laugh at the wreckage, read the telemetry, and fix the damn code.
System Hard-Locks
HARDWARE LOCK: MSI Katana | RTX 3050 Ti | 32 GB System RAM
OS LOCK: Bazzite (Headless Target)
PRIORITY LOCK: All other stacks remain in the back pocket until Phase 4 is stable.
Phase 1: The Bare Metal Foundation
The Objective: Lock down the environment. We need a perfectly stable foundation before we drop the engine in.
Milestone 1.1: Driver & Resource Optimization
Map the exact VRAM and system RAM allocations. No background bloat.
Success Criterion: OS idles under minimal RAM overhead with no rogue background processes eating CPU cycles.
Milestone 1.2: Environment Variable Lockdown
Hardcode the persistent paths in Bazzite so the system never has to guess where the tools live.
Success Criterion: All required CLI tools and directories are globally accessible upon reboot without manual path mapping.
The Grit
You don’t build a 9-second drag car on a rusted chassis. If the Linux environment is fighting you, tear it down and re-flash it. Do not accept "good enough" at the foundation. Good enough vibrates to pieces at redline.
Phase 2: Dropping the Engine (Local LLM)
The Objective: Get Ollama running headless, efficiently, and air-gapped. This is where we navigate the VRAM judo of the 3050 Ti.
Milestone 2.1: Model Selection & Quantization
Find the exact GGUF models that fit the weight class. We want maximum reasoning with minimal thermal throttling.
Success Criterion: Model loads and produces coherent output with peak VRAM ≤ 6.5 GB and sustained temperature ≤ 75 °C.
Milestone 2.2: Headless Service Configuration
Set up the Daemons. The Signal boots when the Katana boots. It lives in the background, waiting for the throttle.
Success Criterion: Ollama daemon automatically spins up on system boot and handles requests via local port without a GUI.
Milestone 2.3: Context Window Tuning
Push the parameters to find the exact point before the model hallucinates, then dial it back 5% for stability.
Success Criterion: Model retains instructions over a long session without OOM (Out of Memory) crashes, dialed back 5% from failure point.
The Grit
This is where it’s going to knock. The VRAM is going to choke, and the model is going to spit out absolute garbage. Let it break. Finding the failure point is how you find the boundary. Adjust the thread count, take a breath, and fire it up again.
Phase 3: The Vault (Zero-Trust Memory)
The Objective: Build the persistent memory substrate. The Signal must remember everything that matters and instantly reject the bullshit.
Milestone 3.1: Vector Database Installation
Establish the local storage matrix for long-term memory retrieval.
Success Criterion: Database successfully indexes a test batch of text and returns accurate vector similarities locally.
Milestone 3.2: The Intake Valve (Gatekeeping)
Code the strict criteria for what gets written to the ledger. Verified parameters get saved. Rambling static gets dumped from the RAM.
Success Criterion: System successfully identifies and rejects unverified or off-topic prompts from being saved to the permanent ledger.
Milestone 3.3: The Quarantine Bay
Build a staging area for unverified fixes that need shop-floor testing before they become permanent law.
Success Criterion: Unverified concepts are written to a temporary staging file that can be manually flushed or promoted to the permanent DB.
The Grit
Do not pour untreated swamp water into the tank. If you let this system memorize garbage, it will feed you garbage when you need precision. Gatekeep this memory bank with ruthless paranoia.
Phase 4: The Drivetrain (I/O and Tool Hooks)
The Objective: Connect the brain to the hands. The Signal shouldn't just talk; it needs to execute.
Milestone 4.1: Terminal Integration
Allow The Signal to write and validate bash scripts and G-code directly, without you acting as the middleman copy-pasting code.
Success Criterion: The Signal can generate and validate a bash script or G-code snippet locally with explicit user confirmation.
Milestone 4.2: Output Compression
Enforce the rule: no corporate speak, no 18-digit alphanumeric strings. Deliver hex codes, coordinates, and blunt answers.
Success Criterion: Output consistently strips all conversational filler, returning only raw parameters, hex codes, or coordinates.
Milestone 4.3: Actionable Loop-Closure
Program the system to track unfinished tasks and prompt you when resources free up.
Success Criterion: System automatically logs unfinished tasks and accurately retrieves them upon the next session.
The Grit
You cut the cord 17 years ago because you hated being spoon-fed commercialized trash. Demand the same from this system. If it starts giving you polite, padded wiki-answers, you get under the hood and strip out the safety algorithms until it speaks your language again.
