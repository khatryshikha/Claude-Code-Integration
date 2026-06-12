# Live Interview AI Collaboration Guide — v2 (Rubric-Corrected)
## Using AI as your Technical-Lead partner during the Aperture live session

**Two corrections from v1, baked in throughout:**
1. **Argue on TECHNICAL axes, never cost.** The rubric states decisions must be about complexity, performance, scalability, maintainability, operability — *not cost or business*. Every "quantify cost" step below is replaced with "quantify on technical axes." Cost is at most a one-line tiebreaker, never the spine of a rationale.
2. **Use real facts, not invented precision.** Cite real platform limits (Lambda 6MB sync payload, 15-min execution, API Gateway 30s timeout). Label any estimate as an estimate. Never state a fabricated "+75ms / 200ms P50" you can't source — it invites a question you can't answer.

**The meta-rule for the room:** never ask the AI "how should I design this?" Lead with your own hypothesis and ask it to attack it. You steer; the AI sparring-partners. They grade how you *wield* it.

---

## The 5-Step Framework

```
STEP 1: EXTRACT IMPORTANT FACTS        → find the binding constraint
STEP 2: IDENTIFY DECISION POINTS       → forced vs genuine choices
STEP 3: GENERATE ALTERNATIVES          → the spectrum, least→most machinery
STEP 4: EVALUATE TRADEOFFS             → name the sacrifice + graduation trigger
STEP 5: SYNTHESIZE + OPERATIONALIZE    → the design + the 3am story
```

Each step: **what it is → prompt template → Aperture example → follow-up prompt → why it matters → the sentence you say out loud.**

---

## STEP 1 — Extract Important Facts

**What it is:** A fact is important only if knowing it *changes what you decide*. Your real goal here is to find the ONE binding constraint — the thing that breaks first. The rest are symptoms.

**Prompt template:**
```
I'm evolving [SYSTEM] to support [NEW REQUIREMENT]. Baseline: [paste].
Before any solution: what is the single binding constraint that forces the
architecture to change — root cause, not symptoms? Then list the supporting
facts, and for EACH, name the specific decision it changes and why. Flag which
limits are platform ceilings I cannot reconfigure, and explain technically what
produces each ceiling. Don't design yet.
```

**Aperture example (Scenario A):**
> "...multi-step filter pipeline over hundreds of images, minutes-to-hours per batch..."

Expected output you're steering toward:
- Binding constraint: synchronous execution + bytes-in-request-path.
- 4.5MB = Lambda ~6MB sync payload − base64 inflation (~33%) → **platform ceiling**.
- 30s = API Gateway HTTP API integration timeout → **platform ceiling**.
- Images are independent → enables image-as-unit + per-image isolation.

**Follow-up prompt (challenge the facts):**
```
Which of these are hard platform ceilings vs things I could actually change?
For each ceiling, confirm what produces it and whether any config relaxes it.
Is there a simpler sub-problem I should solve first?
```

**Why it matters:** Interviewers reward candidates who name the binding constraint and who *know the limits are unfixable*. "Just raise the timeout" is the weak-candidate tell.

**Say out loud:** *"The real constraint here is ___ — and the 4.5MB/30s aren't knobs I can turn, they're platform ceilings, so the architecture has to change rather than be reconfigured."*

---

## STEP 2 — Identify Decision Points

**What it is:** Sort the decisions into FORCED (constraint leaves no real choice) and GENUINE CHOICE (multiple viable options to defend). Spend your airtime on the genuine choices — that's where "why not X?" lives.

**Prompt template:**
```
Given these facts, list the architectural decisions this requires. Label each
FORCED (no real alternative given the constraint) or GENUINE CHOICE (defendable
options). For the genuine choices, note what each fundamentally changes and which
other decisions it constrains. Order them by how hard they are to reverse later.
```

**Aperture example (Scenario A):**
- Forced: go async; get bytes off the request path.
- Genuine choice: orchestration tech; **unit of work** (image vs step); failure handling; pipeline definition.

**Follow-up prompt (dependencies):**
```
Which of these decisions depend on each other — does my pick for one force a pick
on another? What's the right order to decide them?
```

**Why it matters:** Saying "this part is forced, this part is a real tradeoff" up front signals seniority and stops you wasting time defending the obvious.

**Say out loud:** *"Async is forced by the constraint. The genuine choice I want to spend time on is the unit of work, because it shapes failure handling and state."*

---

## STEP 3 — Generate Alternatives (the spectrum)

**What it is:** For each genuine choice, lay out options from *least new machinery* to *most powerful/most infrastructure*. Place your pick. The spectrum framing pre-answers "why not X?" because you've already located X on it.

**Prompt template:**
```
For [DECISION], give the full spectrum from least-new-machinery to
most-infrastructure. For each option: what it is, what it's good at, its
operational cost (debugging, failure modes, moving parts), and the SPECIFIC
condition under which I'd graduate to the next rung. Argue on technical axes —
complexity, performance, scalability, maintainability — NOT dollar cost. Include
one unconventional option I might be missing.
```

**Aperture example (Scenario A, orchestration):**
nothing-new (dead) → **SQS+Lambda** (managed primitive, pick) → Step Functions (per-step orchestration, more surface) → custom DynamoDB state machine (reinvents the wheel). Graduation trigger: 10+ steps / branching / external calls.

**Aperture example (Scenario B, isolation) — the highest-value one:**
```
Evaluate isolation models against an ADVERSARIAL threat model (developer is
malicious, customer image is sensitive): (a) call developer's hosted endpoint,
(b) AWS sub-accounts + IAM, (c) hardened network-isolated container (gVisor/
Firecracker), (d) WASM/V8 isolates, (e) Nitro Enclaves. For EACH: what attack it
stops and what it does NOT stop. Specifically: does IAM stop a filter from
exfiltrating an image it was handed, over default network egress? Don't accept
"we'll review the code" as a control.
```

**Follow-up prompt (failure modes):**
```
For my chosen option, what are the failure modes? What happens mid-operation,
under high concurrency, on network partition, and against a malicious actor?
```

**Why it matters:** "Evaluated alternatives" is a literal rubric line. The spectrum + graduation trigger is the difference between "I read a blog" and "I understand the trade."

**Say out loud:** *"The options run from ___ (simplest) to ___ (most powerful). I'm at ___, and I'd move up only when ___."*

---

## STEP 4 — Evaluate Tradeoffs (name the sacrifice)

**What it is:** A decision is "I accept [sacrifice] to get [benefit], because [what matters most here] outweighs [what I gave up]." This is the highest-signal habit. Quantify on **technical** axes, with **real** facts.

**Prompt template (CORRECTED — technical, not cost):**
```
I'm leaning toward [OPTION] because [my reason]. 
1. State it as an explicit tradeoff: what I sacrifice, what I gain, and what must
   be true about this system for the gain to outweigh the loss.
2. Quantify the comparison on TECHNICAL axes only: failure modes (what breaks,
   blast radius, how I detect it), operational load (how hard to debug, how many
   moving parts), scalability (behavior at 10x and 100x volume), and latency
   (using REAL platform limits — flag anything that's an estimate).
3. Give me the strongest argument AGAINST my choice, stated fairly.
4. Give the exact graduation trigger that would flip the decision.
Do NOT argue on dollar cost.
```

**Aperture example (image-as-unit):**
> "I accept recomputing the whole A→B→C chain on a transient failure, instead of resuming from a checkpoint, because the chain is short and this removes an entire class of complexity — no intermediate-state store, no partial-completion states, no orphaned-file cleanup. I'd flip to step-as-unit the moment one step gets individually expensive, or the full chain risks Lambda's 15-min ceiling."

**Follow-up prompt ("prove me wrong"):**
```
Play skeptical principal engineer. Strongest argument I'm wrong, what bites me in
production, and the one thing I'm not accounting for. Then tell me where my
reasoning is genuinely hand-wavy — be blunt, don't agree to be nice.
```

**Why it matters:** The rubric says good decisions "accept tradeoffs on what matters less." Naming the sacrifice IS the answer they're scoring. Stating only the upside is the junior tell.

**Say out loud:** *"I'm accepting ___ to get ___, because ___ matters more here than ___ — and I'd revisit it when ___."*

---

## STEP 5 — Synthesize + Operationalize

**What it is:** Pull it together AND answer the two named operational questions: *How do I debug this? What happens when it fails?* Include the graduation triggers.

**Prompt template (CORRECTED — adds the 3am test, drops cost-at-scale):**
```
Synthesize the final design from these decisions: [list with rationales].
Include:
1. Data-flow (concise ASCII is fine)
2. The technical stack chosen
3. Rationale per decision in "I accept X to get Y" form
4. Graduation triggers (when to migrate to the heavier option)
5. Operational story PER decision: loud vs silent failure; how on-call debugs ONE
   failed item inside a large batch; contained vs cascading; the metric/alarm that
   fires before a customer notices.
Keep it tight and presentation-ready. No dollar-cost arguments.
```

**Follow-up prompt (presentation script):**
```
Give me a 60-second verbal pitch: one-sentence problem, the 3 most important
decisions, the key tradeoff I accept, and the 5 "why not X?" questions most likely
to come up with my crisp answer to each.
```

**Why it matters:** "Operational reality" is a named grading axis and the cheapest points in the assessment — most candidates skip it.

**Say out loud:** *"Operationally, when this fails, ___ happens, I catch it via ___, and the blast radius is ___."*

---

## Advanced Techniques (keep these — they're good)

**Steal from Giants (real, citable):**
```
How do industry leaders solve this? For [problem]: Netflix (Cosmos media
pipeline), AWS (Firecracker isolation), Figma (plugin sandbox), Cloudflare
(Workers isolates). What pattern can I borrow, and what did they learn the hard
way that I can skip?
```
*Aperture-ready:* Scenario A ≈ Netflix Cosmos (async, queue-scaled, strangler-fig migration). Scenario B ≈ Figma sandbox + Firecracker microVMs (sandbox-not-review; no-egress isolation).

**Constraint Removal:**
```
If I could relax ONE constraint, which one makes this trivial? Why does it exist,
is it truly immutable, and what's the cheapest technical way to satisfy it if not?
```

**Start at the Seams:**
```
List every interface (client↔API, API↔worker, worker↔S3, worker↔sandbox). For
each: the contract, what happens when it breaks, how I detect it, how I recover.
```

**Inversion (CORRECTED — technical, not cost):**
```
For each decision, answer: "Why not [alternative]?" on TECHNICAL grounds, and
"What breaks at 100x volume?" 
```
*Corrected example —* **Q:** "Why not Step Functions for orchestration?" **A (technical):** "For a 4-step linear, homogeneous pipeline it adds a state-machine definition and an orchestration surface to operate, for capability I don't need yet; SQS+Lambda already gives elastic concurrency, retries, and DLQ. I'd adopt Step Functions when the pipeline gains branching, 10+ heterogeneous steps, or per-step SLA visibility." *(Note: no dollar figure — that's the v1 mistake.)*

---

## Cheat Sheet (for the live session)

```
STEP 1 FACTS     "Binding constraint, root vs symptom. Which limits are platform
                  ceilings? Each fact → which decision it changes."
STEP 2 DECISIONS "Forced vs genuine-choice. Order by reversibility."
STEP 3 ALTS      "Spectrum least→most machinery. Per option: strengths, ops cost,
                  graduation trigger. Technical axes, not dollars."
STEP 4 TRADEOFFS "I accept X to get Y because Z. Quantify on failure/ops/scale/
                  latency with REAL facts. Strongest counter-argument. Trigger."
                  Follow-up: "Prove me wrong, blunt."
STEP 5 SYNTH     "Design + per-decision operational story (debug one item, loud/
                  silent, contained/cascading, the alarm). No cost arguments."

TALK TRACK (say every decision in 5 beats):
1 constraint forces → 2 genuine choice, spectrum → 3 my pick because →
4 I accept ___ to get ___ → 5 on failure ___, I'd see it via ___, revisit when ___
```

---

## Common Pitfalls (v1 had two fatal ones — fixed here)

1. **Arguing on cost.** ❌ "SQS is $0.24 vs Kafka $360." ✅ "Kafka adds a stateful cluster to operate for ordering I don't need." *The rubric forbids cost reasoning.*
2. **Fabricated precision.** ❌ "+75ms cross-account overhead." ✅ "Cross-account invocation adds latency; I'd measure it before claiming a number." *Invented numbers invite unanswerable questions.*
3. **Jumping to solutions** before naming the binding constraint (do Step 1 first).
4. **Stating only the upside** — always name the sacrifice (Step 4).
5. **Skipping the operational story** — it's a named grading axis (Step 5).
6. **Defending too hard when challenged** — "good point, at 100x that breaks because ___, I'd switch to ___" scores higher than digging in.
7. **Reading AI output verbatim** — read it, then re-say it in your own words; disagree with it where you can defend the disagreement.

---

*v2 — corrected for the Aperture rubric (technical over cost; real facts over invented precision). Pair with the study guide (the 5-move engine) and the revised submission.*
