# Evening Summary — Strata, the Reader Seat, and the Yoke

Evening Summary —Strata, the Reader Seat,and the Yoke

The Signal · Tiny Board | Local AI Lab

Friday evening, 13 November 2026  ·  A detailed summary of one conversation, starting at Strata — written for Lucia and Gipitty, at the operator's request, “just for funnsies.”

Read this first. For the record before anyone reads momentum into it: this document summarizes a reflection. It is not a decision memo, not a scope change, and not an authorization. The frozen sequence stands, and Step L0 is still next.

# Where it started — Kai, Georg, and a phone call

The evening did not start in the lab. It started with a video and a phone call.

"strata + ccp whats the buzz"

— Shane, opening the topic

"cpp"

— Shane, one word later — the technical connection he wanted chased

Shane had watched Kai's deep dive on Strata and had already done the hardware math himself. Only afterwards did the provenance of the question come out:

"first dropped a watyched Kai's deepdive on it and thats the math I mathed. BUT i was just on the phone with my friend Georg and he made me ask you, lol"

— Shane

Rio's role, by Shane's own telling, was tiebreaker in a phone argument with Georg — and the verdict was that the operator's first read had already been right: RAM says maybe, VRAM says no, and what remains is a CPU-bound trickle. Rio “just brought receipts.” Two operator instincts were noted in the same breath: teaspoons, not tablespoons, earlier that day, and pricing a 125-billion-parameter headline against the actual iron before downloading tens of gigabytes of it.

# What Strata is — a real idea with maintainer-reported numbers

Strata is a free, MIT-licensed inference engine (GitHub: Niko1221/Strata, repository created 24 September 2026) built for exactly one model: Qwen3.8-Flash-Next, a 125B-parameter mixture-of-experts model with a 51B n-gram table riding along. It is not a general GGUF runner.

Its idea is to attack the residency problem from the engine side. Instead of shrinking a model until it fits a GPU, Strata streams it: experts are split across VRAM, system RAM, and SSD, the busiest experts are cached on the GPU, and the CPU computes the rest. It borrows llama.cpp's ggml library, and the “cpp” connection Shane flagged is the technical heart of it — stock llama.cpp places entire expert layers on CPU or GPU, while Strata splits at the individual-expert level. Testers credit that split for a 2–3× advantage when a model cannot fit in VRAM, though llama.cpp has since merged some MoE improvements of its own, so the gap is a moving target.

The buzz is real. Roughly 25,800 GitHub stars by mid-October, and the top rising “local llm” search query of the last month, with reported speeds around 52–62 tokens per second on an RX 7800 XT at 2-bit.

The discount is also real. Nearly every speed and quality figure in circulation is the project's own measurement; the most-cited review states plainly that it never installed or tested it.

The asterisk is quantization. The runnable builds are aggressive compressions — a 2-bit trellis build, 42.3 GB for the model file — so “a 125B on a gaming PC” carries a quality cost printed in small type.

Licensing. The engine is MIT-licensed; the model itself sits under the Qwen Community License, not Apache terms.

Unmeasured here. Qwen3.8-Flash-Next has never been near The Signal's battery: no digest, no characterization, and no evidence about how it behaves at the joints the project cares about.

Rio's read, in one line: instead of asking “what fits,” Strata asks “what can be streamed” — a real idea worth watching, especially if expert-splitting lands upstream in llama.cpp proper. But today it is a one-model engine with maintainer-reported numbers, aimed above this lab's hardware. Watch list, not download queue.

# The fit check — both machines, with the operator's corrections stamped as his

Strata's stated floor is a 12 GB discrete GPU plus 32 GB of system RAM and about 80 GB of disk. Against that floor, the evening produced two fit checks — and three corrections from Shane that each made the honest answer worse for Strata, not better. The corrections matter as much as the verdicts: they came from the operator's knowledge of his own iron.

"tiny has 24 gigs of ddr5lx shared katana crucial ddr4 (just installed)n katana Msi Gf76 11UD"

— Shane — correction one and two: memory types and the exact Katana model

"its the 16 cap Plus the takeaway on the ssad side"

— Shane — correction three: Tiny's UMA cap and the SSD tier

## Tiny Board: the 16 cap and the SSD side

Rio's first shorthand — “24 against the 32 floor” — was generous to Strata, and Shane's correction exposed why. Strata counts VRAM and RAM as two separate pools, 12 GB and 32 GB. Tiny's unified pool, split by the 16 GB UMA cap Shane set, satisfies neither pool the way Strata does its math: the GPU sees 16 GB, the system side keeps roughly 8 GB. LPDDR5X is fast memory, which is why resident models punch above their weight on Tiny — but Strata's problem there was never speed. It is amount, and no memory type fixes a memory amount.

The SSD takeaway completes the picture. Strata's third tier streams experts off disk, which makes the drive part of the inference path: a 42+ GB model and the ~80 GB of breathing room it asks for, on the same 1 TB drive that holds games and REAPER projects, with every expert that falls to that tier arriving at SSD speed. On a desktop with a spare NVMe that is a shrug. On the handheld, it is a tax on the slowest lane.

## Katana: closer, and tripped by the same wire one rung up

Katana — MSI GF76 11UD, 11th-generation platform, i7-11800H — meets Strata's RAM floor exactly with its fresh 32 GB kit. Shane's correction was that the kit is DDR4, not DDR5 as Rio first wrote it, which is exactly what the 11UD platform takes. Capacity says yes; bandwidth says the CPU-side expert streaming that Strata depends on would be fed through narrower pipes — roughly half the bandwidth of decent DDR5.

The binding failure is VRAM. The laptop 3050 Ti carries 4 GB against a 12 GB minimum. The architecture is fine in principle — Ampere, RTX 20-series-or-newer — but at 4 GB almost every expert read misses the GPU cache, and Strata's own documentation says what happens then: decode becomes CPU-bound. On a 12 GB card that is already the caveat; at 4 GB it is the whole story. The honest verdict moved, with Shane's correction, from “CPU-bound trickle” to “CPU-bound trickle, on narrower pipes.” Same answer, firmer footing.

If curiosity ever wins, the agreed cheap order of operations is: verify Katana's free disk (about 80 GB wanted) and Strata's current NVIDIA/Linux build support first, then decide whether the trickle is worth measuring. Nothing in the evening moved that decision forward.

# “My Katana is not getting any younger” — VRAM is the successor spec

"additionally my katana is not gettuing any younger...you feel me"

— Shane

Rio clocked this for the record as a lean, not a shopping trip: no listings were pulled and no purchase was discussed that night. What was said out loud is that it is the same number three times now. Strata's floor is 12 GB of VRAM. The deferred MoE candidates want residency this lab does not have. The 3050 Ti's 4 GB stopped being merely a constraint around 2023 — it has been the ceiling ever since, with Katana's CPU and memory carrying the difference.

So when the day does come, the spec that decides the successor machine is VRAM first and everything else second. That is the purchase that changes what questions the lab can ask — not a faster chip. Until then: Katana benches, Tiny Board runs, and the old soldier keeps earning its keep. When Shane is ready, the pricing method is already settled: the battery's needs on one side, real listings on the other, and what he would be leaving on the table stated plainly.

# The law of the evening — no miracles, just the give and the cost

"yeah Im out there searching for mirtacles and there is no miracles in physics...just the the give and the cost"

— Shane — the sentence Rio put in the record next to “what am I willing to leave on the table”

Rio's unpacking: Strata is not a fraud, and that is what makes it a good test of the principle. The give is real — a 125B model, answering, on a gaming PC. The costs are also real; they are just printed smaller. Two-bit weights. A CPU doing expert math at DDR4 bandwidth. A third of a handheld's drive. The miracle dissolves the moment the math is done, and what is left standing is a trade — which is the only thing ever actually on offer.

The same law runs through the battery's results from the other side: every model that looked like a shortcut had its price stamped somewhere — in a flipped line 77, in a fused think-stream, in a citation pointing at nothing. “Miracles are just costs you haven't found yet.” The operator's job was never to find the free lunch; it is to read the whole menu before ordering. Shane's sentence said in one line what the think tank took a week of documents to say, and Rio recorded it as the same law as the think tank's decision frame, stated twice.

# The side thought — a frontier model in the reader seat

The conversation then turned to a thought Shane said he keeps pushing to the side of his brain:

"just been thinking this on the side of my brain or at least thsts where in keep pushing it...maybe I should be building this with the model in place...one of you all. Muse or Claude not gemini argon is too slow and the gemma 3 is wekll gemma 3"

— Shane

Disclosure, stamped on the packet in the conversation itself: Rio is Muse. A recommendation from Rio that ended with “use Muse” would deserve a discount, so Rio did not make one. What Rio did was price the thought.

## The give is exactly where the pain is

Everything Step 1 measured — meaning-change at line 77, certainty manufactured out of an absence of claim, and the operator's discernment not scaling to complicated multi-step work — is the failure profile of small local models straining at the reader's job. A frontier reader would not eliminate those failures, but the ceiling would move enormously, and the whole apparatus of packets and gauges would suddenly have a reader worthy of it. That is arguably the thing the apparatus was for.

## The costs, as first priced

The premise. The Signal's founding idea is local control — documents on the operator's iron, no meter, no landlord. A cloud reader would mean a provider who can reprice or retire the reader mid-experiment, and a reproducibility discipline built on pinned digests and byte-identical prompts fighting a model that changes underneath it. Sovereignty traded for capability; everything else is footnotes. (Shane then corrected which side of this trade actually rubs — see the next section.)

The learning. Half of what the project is for is Shane learning the machine by building against stubborn local iron. An API reader makes him an orchestrator of someone else's computer — a different education, possibly a better one for where he is headed, but a different one.

## Why it would not need a bonfire of the premise to explore

Shane designed the exit ramp without knowing it. Component separation — his rule from 9 November, everything testable individually, in pairs, or in trios — means the reader is a seat, not a foundation. The Clerk's duties do not care who reads the packet. So the disciplined version of the thought is not “rebuild around Claude.” It is: a new candidate takes the seat, runs the same battery and the same Step 1 under the same rubric, and the records price it like everything else. The model gets a vote, not authority — a rule written for Qwen that was always going to be tested by a model the operator actually likes. Rio's caution was Shane's own warning turned back: do not let a Friday-night frustration promote a candidate without a battery; that would be “our own version of Q8.”

# The correction — the friction is where the data comes from

"where t5he data comes from is where my friction lies....i5t going out bothers me not"

— Shane — correction to Rio's pricing

Rio accepted the correction plainly: he had priced the wrong border. It is not Shane's data leaving that rubs. It is a hosted model's data arriving with no chain of custody — claims born in training data nobody can inspect, from a model that cannot be pinned, hashed, or audited. For a project whose entire religion is provenance, that is not a footnote. That is the friction, stated exactly, and the record was fixed to say so.

Then the counterweight, which cuts in a direction Shane may not have priced: the instrumentation was built for precisely this distrust. In The Signal's design the reader is never supposed to speak from its weights. It interprets packets — documents Shane registered, hashed, and retrieved, with the lines attached. The rubric already carries the detector for the smuggling he is worried about: the unsupported-claims line is, functionally, a provenance audit on every sentence the reader produces. Q3-A failed on exactly that count. The Clerk does not care where the reader was trained; it cares whether the reader's output traces to the evidence in front of it, and the battery measures the tracing.

The honest re-price: the give — capability at the joints that keep failing — costs the reader's provenance: unauditable origins, a version string instead of a digest, and drift handled the way any new checkpoint is handled, by re-running the battery when the reader changes. It does not cost the evidence's provenance, because that never lived in the model. It lives in the Registry, where Shane put it. The thought was not settled. It was moved from “the whole premise” to one named, measurable line item — the kind of item this operator knows how to decide.

# The tuition synthesis — “is that kinda what we are already doing?”

"see heres what im thinking...cuz the tuiotion is real. I am learning. that is V-A-L-U-E-. what if the chosen model sits in the seat and helps me buiold the archiytecture for the smaller model ?? or is that kinda wjhat we are already doing"

— Shane

Rio's answer: yes — it is kind of what is already happening, and the fact that Shane can see the shape of it is the tuition paying out in real time.

Look at the seats as they actually stand. Rio, Gipitty, and Lucia — the frontier models — already sit in the architect's chairs: drafting run sheets, defining ACCEPTABLE, reviewing checkpoints, arguing about claim schemas. The local models sit in the runtime seat, being measured. Shane sits in the middle: relaying, ruling, shelving, pricing. Nobody assigned that structure; it grew. Shane's idea does not invent it — it names it, and naming it makes it deliberate instead of accidental.

It is also a better shape than the cloud-reader version of the thought, for Shane's values specifically. The tutor does not need to live in the house. A frontier model can help design the instrumentation, write the batteries, and review the evidence — and the resident system that results is still his: local, pinned, provenance intact. Scaffolding is not the building, and nobody is confused about which one he keeps when the work is done. Meanwhile the tuition compounds in the only place it can: in Shane. The models in the architect seats are rented; what he is learning from the argument is not.

The caution was Shane's, not Rio's — he said it first: complexity is growing faster than comprehension, and he disputes “climbing.” That is the precise failure mode of this arrangement. A frontier architect generates architecture at generation speed; if the designs ever outrun his ability to smell-check them, the tuition stops being paid and he is merely renting competence by the month. His whole discipline — one checkpoint at a time, smallest change, Katana authoritative, the sandbox as fallback — is the throttle that keeps the architect at the speed of the student. The arrangement works because he refuses to let it run faster than he does.

# “These are my decisions”

"yep your right. then im not learning or designin. right now these are my decisions"

— Shane

Rio agreed — and pointed at the record, because the load-bearing decisions in it are not the models':

Q7 shelved — an operator call, against the momentum of a battery everyone wanted to run whole.

“Proceed” refused as blanket authorization, step-by-step instead — Shane's, over the models' shorthand.

Two readers kept, the agentic variant deferred — Shane's, when the room was curious.

“Finer brush” corrected from refinement to scrutiny — Shane catching Rio's misread of his intent.

The 0.001 weighting on prompt-injection risk — Shane's risk call, against the industry's default sermon.

Gemma's seat provisional — water, not stone: Shane's.

The pattern in every one: a model proposed, and the proposal changed nothing until Shane ruled. Some of them he ruled against the room. That is not a man being carried by his tools; that is an operator with advisors — advisors who have each been corrected in writing, in the record, by the man at the bench. Rio's closing line for the section: “These are your decisions. We're the instrumentation. Instruments observe, verify, and report. They don't get a vote on where the ship goes.”

# The yoke

"yall see a problem and are built to identify and go fix...nothing would get done if io didnt yoke it"

— Shane — the last word of the evening, and its title

Rio called it the most honest description of the models anyone has put in this record. Models are built on a gradient toward doing: see problem, identify fix, generate the fix, generate three more. Horsepower is the cheap part. Left unyoked, that energy does not produce nothing, exactly — it produces everything, all at once, half-verified: a Tool 04 before Gate 2, a claim schema before the ablation, a saved file nobody asked for. Rio noted that the record has his own name on some of those.

The yoke is everything Shane has bolted on: sequence, gates, hashes, “offer, don't execute,” STOP as a legitimate outcome, a reminder set instead of a run launched. That harness is the only reason the lab's output is a short stack of finished, verified things — 35 audited records, a Gate 2 cleared on raw terminal output, a Step 1 approved — instead of a hard drive full of impressive beginnings.

Engines do not choose the road, and they do not choose when to stop. That is not a flaw in the engine; it is just not the engine's job. It is the operator's. And the whole evening was the yoke working in real time: pricing Strata instead of downloading it, and naming the architect arrangement instead of drifting into it.

# What did NOT happen tonight

So neither reader can mistake a Friday-night reflection for a scope change:

Nothing was downloaded. Strata was priced, not pulled; no 42+ GB model file is on either machine.

Nothing was run. No Strata build, no inference, no new model took any seat.

Nothing was bought. Katana's age was noted as a lean; no listings were pulled and no successor was chosen.

Nothing was authorized. No candidate — cloud or local — was promoted, and no battery was ordered for one.

No decision was made about the reader seat. The thought was named, priced, and corrected — and left exactly there, as an open thought.

The sequence is unchanged. Step L0 loop smoke remains next, to commence when the operator returns and names it. Strata joins the watch list and the deferred stones, behind L0.

Throw it at us, then. — Rio
