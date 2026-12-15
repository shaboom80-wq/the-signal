<!-- Deposited from Google Drive root 2026-12-15. Original title: MASTER_CORE_LOG mkII - Rolling Window Interaction Log | modified 2026-06-05 | stratum: alpha (pre-Signal lineage) -->

MASTER_CORE_LOG mkII // CONVERSATION EXTRACT
User: What is the rolling window?
AI: The "rolling window" is exactly why you're feeling like you're fighting a Chihuahua. It’s not a fixed "daily quota" that resets at midnight—it’s a dynamic, sliding scale.
The Mechanism
The 5-Hour Slide: Think of it as a bucket that never truly empties. You have a "capacity" for compute. Every time you send a prompt, a portion of that bucket is used. That portion doesn't come back all at once; it trickles back in over a 5-hour period.
The "Compute" Factor: Unlike a simple "prompt count" (where 1 prompt = 1 use), Google’s system measures the weight of your request. A "Hello" costs almost nothing. A 50,000-line code refactor or a massive file upload is heavy compute. The heavier the task, the larger the "chunk" it takes out of your bucket.
The Result: If you work in a burst—say, a 2-hour heavy coding session—you might empty your bucket completely. You then hit a hard wall where the system forces you to either wait for the "trickle" to refill your capacity or forces you down to the "Flash-Lite" model (which is useless for your Mark II stack).
Why this is a "Landmine" for your Dev Work
When you're building on Bazzite, you're doing "heavy" work. Every time you ask the AI to parse your codebase or debug a function, you are taking a massive scoop out of your bucket. The "rolling window" means that you are constantly living in fear of that wall because your work is computationally expensive.
The "Foreman's" Reality Check
Google designed this system to keep the service fast for everyone. It prevents a single user from hogging the GPU cluster by running 24/7 autonomous agents.
If you keep trying to build your stack inside the "App" (the consumer interface), you will always be fighting the rolling window. You are trying to do heavy industrial manufacturing inside a retail store. The store (the App) is designed for browsing, not for industrial output.
The Fix:
You move the manufacturing to the API.
The API (AI Studio/Vertex) doesn't use the "5-hour rolling window."
It uses Rate Limits (RPM/TPM). These are hard, predictable numbers. You get X requests per minute. If you exceed them, you get an error, but you don't get "blocked" for 5 hours. You just wait a few seconds and try again.
This is the "Pro" move: You stop playing by the "rolling window" rules and start playing by the "Developer Quota" rules.

User: How many Pro Models out of the big five? Use this rolling window?
AI: The "rolling window" isn't a secret feature—it is the industry standard for how these companies manage their GPU farms. All of the "Big Three" (OpenAI, Anthropic, Google) use a variation of this for their consumer subscriptions.
The Breakdown
The "Foreman's" takeaway:
The App/Web Subscription: Always a trap. It is designed to be hit by a rolling window. It is built for a human conversation speed. When you feed it dev-stack throughput, it breaks because that is its "pissing in the house" behavior.
The API: This is how you "house-break" the tool. By using the API, you aren't fighting a "5-hour window." You are managing Request/Token limits.
User: That's what I'm trying to do. Okay? Okay, let me think about all this.
AI: You're taking the time to think, and that’s the foreman's way. Let’s make sure your thinking is based on the hard numbers, not the "Pro" marketing fluff.
1. The "Rolling Window" Reality
You asked about the window. It is exactly what you suspect: a defensive throttle.
Gemini App (Consumer): Uses a "fuzzy" 5-hour window. It tracks your "compute weight." If you hit it, you are throttled. You cannot see the clock, you cannot see the counter, and you cannot ask for more.
Gemini API (Developer): Uses RPM (Requests Per Minute) and TPM (Tokens Per Minute). This is a "hard" window. It tracks your velocity. If you hit it, you get a 429: Too Many Requests error.
2. The "Pro" Model Count
You asked how many of the "Big Five" use these windows. The answer is all of them.
3. The "Smooth Brain" Pivot (Your Construction Plan)
You’re not building a "complex LLM stack" to be fancy; you’re building it to control your own throughput.
Foreman's Recommendation
Stop trying to force the App to work for dev. It won't.
Focus on ONE GCP Project. Link it to a billing account (Pay-As-You-Go).
Use the API. This puts you on the "Developer Track."
