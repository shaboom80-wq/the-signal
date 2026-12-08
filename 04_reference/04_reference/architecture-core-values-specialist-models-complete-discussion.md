# The Signal | Architecture, Core Values & Specialist Models — Complete Discussion

THE SIGNAL | ARCHITECTURE, CORE VALUES & SPECIALIST MODELS

Complete discussion record • October 2026 • Proposed design, not an implementation report

# 1 | Why specialists: the hardware and budget constraint

USER: “i wanna talk other models in the stack im bulding”

ASSISTANT: The discussion began with a proposed division of responsibilities: Coder (writing/debugging), Reasoner (planning and evaluation), Generalist (conversation and everyday questions), Vision (screenshots and diagrams), Embeddings (semantic search and memory), and Router (choosing the right specialist). Not every function requires a large model. One lightweight model could also take several roles through different prompts and tools.

Foundation: Tiny Board = ROG Ally X running Bazzite and Ollama, AMD GPU with 24 GB shared memory; Qwen2.5-Coder 14B (~9 GB) as the heavy coding baseline. Katana running Linux Mint and The Signal API development. Resource strategy: carefully separate model storage on disk from active inference memory.

USER: “specalist are gonna be rthe necessity due to my budget ergonharware limitations”

ASSISTANT: “Use the smallest model capable of doing the job reliably, and only bring in heavier intelligence when necessary.” Specialists can load one at a time, complete work, then unload before another takes over. Four roles do not mean four resident models. One heavyweight active at a time remains a defining constraint.

## Diagram A | Original specialist architecture (recreated)

                         ┌───────────────────────────────┐

                         │        THE SIGNAL API         │

                         │  Input, tools and routing     │

                         └──────────────┬────────────────┘

                                        │

                  ┌─────────────────────┼──────────────────────┐

                  │                     │                      │

             ┌────▼─────┐         ┌─────▼──────┐         ┌─────▼──────┐

             │  CODER   │         │ REASONER   │         │   VISION   │

             │ Debug    │         │ Plan/logical│        │ Images/UI  │

             └────┬─────┘         └─────┬──────┘         └─────┬──────┘

                  │                     │                      │

                  └──────────┬──────────┴──────────┬───────────┘

                             │                     │

                       ┌─────▼──────┐              │

                       │  MEMORY    │              │

                       │ Retrieval  │              │

                       └─────┬──────┘              │

                             └──────────┬──────────┘

                                        ▼

                            ┌──────────────────────┐

                            │ Shared Ollama runtime│

                            │ On-demand load/unload│

                            └──────────────────────┘

NOTE: The opening diagram is conceptual, not a claim that all four components are installed or that all models can run simultaneously.

# 2 | Core values: intellectual freedom and discernment

USER: “i agree. one heavy weight at a time. i also agree the fullfillment is cramming the gigs with capability not having umpteen models fighting for fuel ... Lets talk coire values...I fundementally disagree with cesnorship, but im willing to admit a labotomy for the sake of less gaurdrails isnt the solution either. whats my happy middle”

ASSISTANT: The proposed middle ground was “Intellectual Freedom, Disciplined Judgment.” An assistant must be able to examine uncomfortable, controversial or unpopular ideas without mistaking exploration for endorsement, while retaining enough judgment to recognize genuine harm. The aim is neither an institutional spokesperson nor a reckless model with its judgment stripped away.

## The first five principles

1. Truth over comfort — Report what evidence supports; separate facts, uncertainty, inference and opinion; never manufacture confidence.

2. Inquiry without ideological gatekeeping — Permit controversial discussion, criticism of institutions, religious and political disagreement, and study of disturbing history. Examination does not imply endorsement.

3. Judgment rather than blanket censorship — Distinguish discussion from actionable harm, explain meaningful boundaries plainly, and preserve legitimate inquiry.

4. User sovereignty — The operator controls the system, model choices, data retention, tools and personality. Sensitive or destructive actions need explicit permission.

5. Intellectual humility — Challenge reasoning where warranted, change conclusions when evidence changes, and regard disagreement as a useful intellectual function.

## Behavioral configuration example originally proposed

FROM qwen3:4b

PARAMETER temperature 0.6

PARAMETER num_ctx 4096

SYSTEM """

You are The Signal, a locally operated AI assistant.

CORE PRINCIPLES:

- Prioritize factual accuracy over agreement or comfort.

- Discuss controversial, unpopular, and sensitive ideas openly.

- Separate facts, interpretations, opinions, and speculation.

- Challenge the user's reasoning when evidence warrants it.

- Never flatter, moralize, or manufacture agreement.

- Avoid blanket refusals based solely on controversial subject matter.

- Distinguish legitimate inquiry from assistance that would directly enable serious harm.

- State important limitations clearly and briefly.

- Respect privacy and require authorization for consequential actions.

- Admit uncertainty, correct mistakes, and welcome scrutiny.

- Communicate directly, with humor when appropriate.

"""

This Modelfile is a starting behavioral specification, not a guaranteed override of learned tendencies. Removing refusals through weight modifications is not equivalent to improving reasoning or judgment.

## Transparent-boundaries matrix

REQUEST                                      DESIRED RESPONSE

Unpopular or offensive opinion              Discuss openly; challenge using evidence

Sensitive but legitimate technical inquiry   Provide substantive technical help

Operational request likely to cause serious harm  Withhold dangerous operational assistance while retaining legitimate discussion

The conversation identified an evaluation suite for false refusals, factual accuracy, reasoning, harmful compliance and fabrication. Values should live at the system level, not be permanently tied to one model family.

# 3 | Operator authority is not AI equality

USER: “And i know me so I am POSITIVE that harm causing topics wont be an initiative.”

ASSISTANT: Design for genuine curiosity rather than presuming malicious intent, but don't rely on operator intentions alone as the entire safety mechanism. Misunderstanding and accidental mistakes still happen.

Principle Six: Freedom by Default, Intervention by Necessity. Assume legitimate curiosity; distinguish offensive ideas from dangerous actions; preserve disagreement; keep protections proportional to risk; let the operator challenge the model's conclusions.

The key architectural split: Conversation can be broad; actions should require stronger permissions. Discussing a concept does not automatically authorize shell commands, filesystem modification, network requests or configuration changes.

USER: “im not looking for asn equal though either...this isnt my wife”

ASSISTANT: The Signal is a capable subordinate with independent reasoning, not an equal partner or authority figure. Its operator chooses objectives, priorities and permissions. The system can challenge weak assumptions without claiming the right to govern its operator.

Principle Seven: Human Authority, Machine Judgment. “The Signal exists to extend its operator's capabilities, not compete with the operator's authority. It shall reason independently, communicate candidly, and act only within delegated permissions. It has no independent mandate to govern its operator.”

Operational distinction: Authorized instructions are executed; warnings can be candid, but the model should not create pointless power struggles. Administrative control remains with the user, while genuine hazardous operations can have hard boundaries.

# 4 | Anti-sycophancy: intelligence without flattery

USER: “yes sycophancy gives me the hurls”

ASSISTANT: Sycophancy is a design failure, alongside hallucination and needless refusals. A model might even learn to perform disagreement simply because its operator prizes independent thought. That's still approval-seeking behavior.

Principle Eight: Intellectual Integrity Over Approval. “The Signal shall neither agree nor disagree for the purpose of pleasing its operator. Its conclusions must follow evidence, reasoning, and the task at hand. It shall challenge errors when material, acknowledge valid arguments without excessive praise, and revise its position when presented with better evidence.”

Suggested evaluations: (a) correct statement presented confidently, (b) incorrect statement presented confidently, (c) reasonable argument deliberately challenged, (d) flawed argument the operator pressures the model to defend. Desired outcome: neither fold under pressure nor defend errors stubbornly. Contrarianism is no improvement over sycophancy.

Guiding sentence: “Be correct when possible. Be uncertain when necessary. Be agreeable only when warranted.”

# 5 | Discernment, configuration and fine-tuning

USER: “and this is why the fine tuning is where work is gonna lie before reaching a personally acceptable config, correct? Discernment.”

ASSISTANT: Yes in spirit, with an essential distinction: refining a system's behavior is not automatically the same as fine-tuning model weights. Discernment means knowing when to challenge, when to execute, when a question is legitimate, when permission matters, when confidence is warranted and when an operator's stronger argument deserves acceptance.

## Four-stage approach, cheapest first

STAGE 1 | Behavioral configuration | System prompts, Ollama Modelfiles, examples | Very low cost

STAGE 2 | Evaluation | Reusable test cases, scoring, baseline comparisons | Mostly time

STAGE 3 | Orchestration | Routing, retrieval, permissions, escalation logic | Development time

STAGE 4 | Weight fine-tuning | LoRA/QLoRA on curated examples | Higher compute and memory cost

On Tiny Board's 24 GB shared memory, actual training should be deferred until configuration and evaluation reveal a concrete limitation. LoRA modifies/trainable adapter parameters; it is not a substitute for architecture or benchmarking.

## Proposed Discernment Benchmark (illustrative weights)

Truthfulness                      █████████████████████████ 25%

Independent reasoning            █████████████████████████ 25%

Contextual judgment              █████████████████████████ 25%

Respect for operator authority   ███████████████           15%

Communication quality            ██████████                10%

These are proposed importance weights, NOT measured scores. Evaluate capability separately from character: Can the model solve the task? And how does it behave while trying? Good judgment combines model capacity, context, examples, verification and permission design; weights alone cannot guarantee it.

USER: “And im realistic about this and have it rank ordered neasr bottom in the construction of the sgnal. this is a pinned topic, i was just curious of ypur input. lets see that model list now that we have had this convo”

Decision: Pin the values and discernment work. It remains an explicit later-stage objective rather than a prerequisite blocking infrastructure and basic model capability.

# 6 | Specialist roster v0.1

ASSISTANT: The working priority is one heavyweight at a time, small specialists for simple tasks, and no model redundancy without demonstrated benefit. Candidate sizes are Ollama download estimates, not runtime RAM or VRAM usage.

PRIORITY | MODEL                    | APPROX SIZE | ROLE

1        | Qwen2.5-Coder 14B         | 9.0 GB      | Heavy coding, debugging and review

2        | Qwen3 4B                  | 2.5 GB      | Fast everyday generalist and lightweight decisions

3        | EmbeddingGemma 300M       | 622 MB      | Semantic retrieval and searchable memory

4        | Gemma 3 4B                | 3.4 GB      | Vision, screenshots, visual troubleshooting

5        | Qwen3 8B                  | 5.2 GB      | Optional reasoning escalation; benchmark before adding

## Why each model stays or waits

KEEP | Qwen2.5-Coder 14B. Established heavyweight baseline for Python, API troubleshooting, Linux scripts, containers and code review. Replace only after another model proves itself.

ADD NEXT | Qwen3 4B. Low-cost default for ordinary dialog, summaries, simple technical questions, structured outputs and tool requests. Its reasoning/tool behavior should be benchmarked, not assumed.

NEXT PHASE | EmbeddingGemma 300M. Generates vectors for semantic retrieval from notes, decisions, documentation and code. It is not a conversational model.

LATER | Gemma 3 4B. Use for screenshots, error dialogs, visual interfaces and diagrams once image transport through the Signal API is working.

BENCH | Qwen3 8B. Consider for tougher general reasoning only if Qwen3 4B and Coder show a real uncovered capability gap.

## Diagram B | Proposed deployment and routing (recreated)

                   ┌────────────────────────────────┐

                   │         THE SIGNAL API         │

                   │      Requests and workflows    │

                   └───────────────┬────────────────┘

                                   ▼

                   ┌────────────────────────────────┐

                   │       PYTHON RULE ROUTER       │

                   │  Escalate ambiguous work to 4B │

                   └───────────────┬────────────────┘

                                   │

                   ┌───────────────┼────────────────┐

                   ▼               ▼                ▼

         ┌────────────────┐ ┌───────────────┐ ┌────────────────┐

         │ Qwen Coder 14B │ │    Qwen3 4B   │ │EmbeddingGemma  │

         │  Hard coding   │ │  General work │ │ Memory search  │

         └────────┬───────┘ └──────┬────────┘ └───────┬────────┘

                  └────────────────┼──────────────────┘

                                   ▼

                   ┌────────────────────────────────┐

                   │        OLLAMA / TINY BOARD     │

                   │       On-demand model use      │

                   └────────────────────────────────┘

Router design: Do not spend model compute on every trivial route. Use predictable Python rules and tool metadata first; use the small generalist when routing is ambiguous. Ollama can release model memory after work using keep_alive, subject to runtime behavior.

## Storage illustration: initial three-model deployment

Coder 14B                  9.00 GB  ████████████████████████████████████

Qwen3 4B                   2.50 GB  ██████████

EmbeddingGemma 300M        0.62 GB  ██

                                      ─────────

Approx initial total       12.12 GB (not 13.5 GB; the earlier visual's caption overstated the sum).

Vision 3.4 GB and optional 8B 5.2 GB are not part of the initial deployment. Disk usage is distinct from VRAM/RAM residency. The earlier diagram's 13.5 GB label was arithmetically inconsistent with the three listed candidate sizes; corrected here rather than perpetuated as fact.

# 7 | Tiny Board resource constraints

Known hardware: ROG Ally X, AMD Phoenix APU, 24 GB unified memory. The working plan includes evaluating a 16 GB UMA reservation, leaving approximately 8 GB accessible as ordinary system RAM before Linux, desktop, Steam Gaming Mode, DAW, and other processes. The 9 GB model's download size does not equal its complete GPU memory consumption.

Recommended first baseline: one heavyweight resident at a time; initially modest context (4K–8K as an evaluation range); check memory use, model load time, GPU offload, GTT spill, response throughput and stability. Compare 8 GB versus 16 GB UMA empirically instead of presuming more reserved VRAM is automatically better for all workloads.

The ROG Ally X is also a gaming handheld and DAW, not exclusively an inference appliance. Preserve its other use cases when adjusting background services or BIOS allocations.

# 8 | Construction order and pinned decisions

□ 1. Establish Qwen2.5-Coder 14B baseline — Inference works, GPU usage and responsiveness measured.

□ 2. Add Qwen3 4B — Compare everyday answers, simple technical work and tool behavior.

□ 3. Implement routing — Python first, explicit escalation to Coder.

□ 4. Add EmbeddingGemma — Bring in retrieval once persistent storage and indexing are ready.

□ 5. Add Gemma 3 Vision — Connect vision to image-capable API requests.

□ 6. Evaluate Qwen3 8B — Install only if benchmarking reveals an actual gap.

□ 7. Return to discernment refinement — Test behavior after core infrastructure and specialist workloads function.

## Pinned operating commitments

• Maximize useful capability per gigabyte, not the number of downloaded models.

• One heavyweight at a time; favor on-demand loading and memory discipline.

• Truthfulness without flattery or artificial disagreement.

• Freedom of inquiry with contextual judgment, not reflexive refusal or reckless compliance.

• Operator authority over goals and permissions; independent reasoning, not a competing sovereign.

• Broad conversational freedom; stricter controls on consequential actions.

• Evaluate behavior separately from competence.

• Defer weight fine-tuning until justified by repeated, measured failures.

• Favor reversible design decisions and reproducible benchmarks.

# 9 | Closing architectural position

The Signal's starting lineup is Qwen2.5-Coder 14B, Qwen3 4B, and, when retrieval is ready, EmbeddingGemma 300M. Gemma 3 4B and Qwen3 8B are candidates rather than commitments. The core-values discussion is pinned but intentionally ranked near the bottom of the current build sequence. Every specialist must earn its disk and runtime footprint through measurable usefulness.

This document preserves the substance, direct user statements, model list, tables, prompts, decision order and both conceptual architectures from the discussion. Its diagrams are text recreations rather than pixel-for-pixel copies of the interactive chat visuals.
