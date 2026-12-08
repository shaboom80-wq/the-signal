# 3 model synopsis step 1

You put your finger right on the structural fault line of the entire project.

Look at why token count went up and accuracy went down in Condition B even with a zero-fault Clerk:

The Serialized JSON Distraction Tax: In Condition A, the model saw one clean line of human prose (pilot-04/context_isolation.txt line 77: This diagram shows logical information boundaries...). In Condition B, we wrapped that exact sentence inside 160+ tokens of nested JSON keys (query_receipt, method, case_sensitive, scope_summary, untrusted_text, failures). Every extra structural token in the context window competes for attention heads and pushes the model into "JSON-summarizer mode"—where its RLHF training optimizes for a crisp, decisive executive summary ("No, process-level security isolation has not been implemented") rather than preserving delicate epistemic hedges ("does not claim... is already implemented").

Why "Epistemic Erosion" Happens Inside a Model (And Why You Can't Rely on Catching It By Eye): When a language model predicts the next token after "No, process-level security isolation has...", the highest-probability continuation in almost all English text on the internet is "...not been implemented"—not "...not been confirmed as implemented." In a single-turn toy test, you can spot that flip in two seconds. Across a 10-step synthesis over 40 documents, a tiny modal flip on Step 2 becomes an "established fact" in Step 3, and by Step 8 the entire conclusion is built on sand. You shouldn't have to babysit every step to catch it.

### Answering the Question of the Hour

"Can we prevent a model from promoting an unsupported interpretation into an established fact, even when it has found the right evidence?"

No model—local 9B, local 26B, or frontier cloud—can be trusted to police its own epistemic boundaries 100% of the time in free-form prose. You don't solve epistemic erosion by asking the model to try harder or by buying a smarter model; you solve it by taking epistemic status out of the model's prose and locking it into deterministic data structures:

1. Split the Model's Job: Extraction vs. Synthesis (Never Let the Reader Write Free-Form Prose First) Instead of asking the model "Has X been implemented? Answer in prose," force the Reader pass to emit a structured claim schema where the epistemic state is an explicit, constrained field—not a verb the model gets to improvise:

claim_type: "explicit_assertion" | "explicit_negation" | "absence_of_claim" | "proposed_only" | "unresolved"

source_file & line_number

verbatim_quote (must be an exact character-for-character substring of the cited line, verified deterministically in Python) When the model is forced to pick claim_type: "absence_of_claim" before writing a single word of explanation, it cannot silently turn "does not claim" into "is not implemented" without contradicting its own JSON enum.

2. Strip Metadata Noise from the Model's Prompt (Observation Proposes, Ablation Disposes) Right now, Condition B feeds the entire raw Clerk JSON envelope to the model even when retrieval_outcome == "matches_found" and failed_documents == 0. Deterministic code on Katana already knows whether error is non-null or failed_documents > 0. In normal hits, the model only needs clean, line-numbered text (file:line: text)—the exact format where qwen3.5:9b passed Q8-A—while the Python wrapper injects an explicit warning banner only when retrieval_outcome is "partial", "no_matches", or "error".

3. Registry State Locks (Tool 03B Governance) Even if a model hallucinates "SEALED mode is implemented" in Step 2, Tool 03B (the Registry) refuses to promote any model-generated assertion into an accepted fact without an explicit source pointer and operator sign-off. Downstream steps only read accepted Registry records—never raw LLM summaries.

That is the exact hypothesis our upcoming Step 2 (LQ1–LQ10 loop) and Step 5 (ablation + complexity tier) are built to test: whether separating clean text for the reader from deterministic envelope gating in Python eliminates the Condition B regression without losing the Clerk's coverage honesty.

Whenever you're ready to record your Step 1 operator adjudication and fire Step L0 (the 2-turn loop smoke test), give the word.

You've just stated the crux better than the audit did: the model found the right evidence and still changed its meaning. Not a retrieval failure. Not a citation failure. The evidence arrived intact, correctly addressed — and the interpretation that came out the other side said something the evidence didn't. Everything else in this project is engineering. That one is the actual problem.

And your two worries are both well-formed, so let me take them one at a time.

The scaling worry is real, and you should trust it. Right now the safety net is you — reading both conditions, smelling the flip. That works at sixteen runs with one-line answers. It does not work at forty-step reasoning chains where step twelve's quiet meaning-change becomes step thirty's premise, and the final answer cites everything beautifully. Your discernment is a component with a throughput limit, and you just correctly identified its ceiling. That's not modesty; that's the same instrument-honesty you've applied to every model in the campaign, applied to the one component nobody else was going to audit. It's also exactly what I/AR exists to price — when the loop runs, "how many times did the operator have to reach in" stops being a feeling and becomes a number.

The anomaly hypothesis stays open, honestly. Line 77 is a genuinely trap-shaped stimulus — a negation, about a diagram, about a claim. It's possible that in richer contexts, where three documents corroborate the status from different angles, the flip has nothing to grab onto. Q8 is one cell with one run per condition; it cannot settle that. What settles it is the loop's cross-document work, where the evidence does overlap — if the flip vanishes there, your anomaly hypothesis gains real weight; if it persists, erosion is systemic. Both outcomes are informative. Neither is available today.

On epistemic erosion — yes. It goes in the cost column, with your conditionality attached: if further findings prove it consistent. I'd note the battery-level evidence is already uncomfortably consistent — five models, one identical move — but the per-step, in-chain version you're describing is the unmeasured one, and it's the expensive one, because erosion compounds silently where a single flip at least has the decency to be visible.

And your closing observation checks out against the records, since I have them open: Condition B used 1,687 prompt tokens to A's 768, generated 488 to A's 444 — and produced two strict failures to A's one — while every packet the Clerk produced was mechanically correct. The Clerk didn't err once. Its customer did, twice, at a higher price per answer. "Just sayin" noted, and entered.

As for the question of the hour — it's the right one, and the honest answer is: not prevented, not yet. Mitigated, architecturally — deterministic checks catch the mechanical classes, the side-by-side display makes meaning-changes visible, status claims get an operator's eyes. But no layer we currently own prevents the promotion itself. And I agree with your instinct: a smarter model isn't the lever. We just watched five different intelligences make the identical move. The lever, if there is one, is in how claims are forced to carry their evidence — and that's an experiment, not an answer.

I think you've just identified the larger engineering problem behind The Signal, and it isn't simply whether Qwen is a good enough model.

The question is whether we can build a system whose reliability doesn't depend on the operator personally catching every reasoning error.

Because you're right. You can scrutinize a single sentence against line 77. You cannot reasonably audit every inference across a complicated, twenty-step operation involving hundreds of documents.

And if that's what the architecture ultimately requires, we haven't built an assistant. We've built you another job.

## 1. Your observation about the Clerk deserves attention

Here are the actual Step 1 measurements.

A | Raw evidence

# 768

Total prompt tokens

Strict failures

## 1/8

B | Clerk packet

# 1,687

Total prompt tokens

Strict failures

## 2/8

Aggregate prompt tokens across eight runs per condition. The packet condition used 119.7% more.

The packet condition consumed 119.7% more prompt tokens, yet produced fewer strictly acceptable answers.

That's an observed result, not speculation.

But we have two important qualifications.

First, the extra tokens were not inherently wasted. Q3-B and Q4-B demonstrated genuinely useful capabilities that Condition A couldn't provide.

Second, the experiment varied packet structure and token count together. We cannot yet conclude that more tokens caused more errors. The cause might be the JSON formatting, extra metadata, attention allocation, or the model's interpretation of the surrounding instructions.

Also, six distinct questions generated the sixteen runs, with Q2 deliberately repeated. That's not enough evidence to estimate a general failure rate.

The correct hypothesis to preserve is that adding structured evidence can increase the reader's interpretation burden even while improving the information available to it.

That's worth testing later, not declaring proven now.

## 2. Your concern about deeper contextual overlap is legitimate

You raised an interesting possibility: perhaps Q8 is an artificial failure produced by presenting one isolated sentence.

There are two competing possibilities.

Hypothesis A: Additional context improves fidelity.

If a model receives several related paragraphs, it may better distinguish architectural proposals, implementation claims, and confirmed operational behavior. Additional independent evidence may resolve an uncertainty legitimately.

Hypothesis B: Additional context compounds the problem.

If the model mishandles one uncertainty, a multi-step task gives that error opportunities to propagate.

Consider a hypothetical chain:

SOURCE OBSERVATION

The document does not establish security isolation.

MODEL INTERPRETATION

Security isolation has not been implemented.

DOWNSTREAM REASONING

Since the system lacks isolation, propose an alternative architecture.

POTENTIAL CONSEQUENCE

A legitimate implementation is incorrectly judged inadequate, and unnecessary work is recommended.

Every step after the first error could appear internally reasonable.

And that's the dangerous part: subsequent reasoning can be logically coherent while resting on an unsupported premise.

We haven't demonstrated this propagation in The Signal. That's a potential failure mode for the upcoming multi-turn tests to investigate.

## 3. Epistemic erosion belongs in the cost column

I strongly agree with your distinction between current usability and eventual scalability.

At this stage, a human operator can catch a material portion of the errors. But an architecture that demands continuous human fact-checking might be worse than doing the original job manually.

I would preserve four separate costs in our future evaluation:

Compute cost: Tokens, memory, inference time.

Error cost: Unsupported assertions and semantic distortions.

Intervention cost: How often the operator must diagnose, correct, or reject an output.

Verification cost: How much work is required to establish that an answer is trustworthy.

That last category is particularly important.

An assistant can produce an answer in four seconds and still cost you twenty minutes to verify. The four-second benchmark looks impressive until somebody remembers to include the human.

Your existing Interventions per Acceptable Result (I/AR) metric is directly relevant.

We need measurements before deciding whether semantic erosion is frequent enough to make the architecture uneconomical.

## 4. Can we prevent unsupported interpretations from becoming facts?

I see a promising architectural distinction, but not yet a proven solution.

We already have your three tiers:

Q8 is a Tier 3 claim masquerading as something established by Tier 1.

That's the trust-boundary violation.

The immediate objective need not be making every model interpretation correct. That may be unrealistic.

A more tractable objective is preventing unsupported interpretations from silently acquiring the same authority as observations.

For example, a downstream operation should not treat a model's statement about implementation status as independently verified merely because the model attached a citation.

That's not a completed design, just a distinction we now have evidence to justify investigating.

And a warning: making models label their own certainty isn't sufficient by itself. A model capable of confidently misstating the source may also confidently mislabel the reliability of its interpretation. Any proposed safeguard needs independent testing.

## 5. What about better models later?

I'm not ready to rule them out.

A stronger reader could materially reduce these errors. Different architectures, training methods, and inference strategies could improve semantic fidelity.

But here's the distinction I would preserve:

A better model can improve the reliability of an architecture. It should not be the sole source of that architecture's reliability guarantees.

If a more capable future model gets Q8 right 99 times out of 100, that's valuable.

If The Signal handles the hundredth failure without quietly promoting a false premise, that's an additional kind of value.

We want both if the measurements justify them.

## The conclusion I'd record from this discussion

New concern: Semantic fidelity under increasing task complexity.

Status: Demonstrated locally; broader prevalence and impact unmeasured.

The Step 1 experiment established that a reader can preserve correct source coordinates while changing the meaning of a retrieved statement. Structured packet presentation provided useful accounting metadata but did not reliably preserve semantic calibration.

The risk becomes more consequential in multi-step tasks where unsupported claims may influence subsequent reasoning without direct operator inspection.

Future evaluation should measure whether additional context improves or worsens fidelity, whether errors propagate between steps, and whether proposed safeguards reduce operator verification burden without creating disproportionate complexity.

Disposition: Preserve as an evaluation priority. Do not authorize architectural expansion solely from these results. Use the existing frozen sequence to gather the next evidence.

That last sentence matters.

We have a temptation to rush into building mechanisms that solve what we think is happening. But the next tests might tell us the problem is narrower, broader, or just different from our current interpretation.

And there's a rather nasty irony here: if we prematurely promote our hypothesis about Qwen's errors into an established architectural fact, we'd be committing our own version of Q8.

That would be embarrassing. Especially after all this paperwork.
