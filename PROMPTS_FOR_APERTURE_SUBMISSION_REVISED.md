# Exact Prompts to Reproduce Aperture_Submission_Revised.md
## Using the Live Interview AI Collaboration Guide v2 Methodology

---

## META-INSTRUCTIONS (Read These First)

**Purpose:** These prompts will guide a fresh Claude Code instance to produce `Aperture_Submission_Revised.md` using the 5-step methodology from `Live_Interview_AI_Collaboration_Guide_v2.md`.

**Key Corrections Baked In:**
1. **Argue on TECHNICAL axes, never cost** — complexity, performance, scalability, maintainability, operability
2. **Use real facts, not invented precision** — cite real platform limits (Lambda 6MB sync payload, 15-min execution, API Gateway 30s timeout)
3. **Lead with hypothesis, ask AI to attack it** — you steer, AI sparring-partners

**How to Use:**
- Use prompts sequentially in a new Claude Code conversation
- Each prompt follows the 5-step framework: Extract Facts → Identify Decisions → Generate Alternatives → Evaluate Tradeoffs → Synthesize
- Follow-up prompts are included for "challenge the facts" and "prove me wrong"

---

## PROMPT 0: Context Loading

```
I need you to help me create a production-ready architecture assessment for the Aperture system. First, read and understand these context files:

1. /Users/skhatry/Desktop/Claude Code Desktop/Shone jain's problem statement/CONTEXT_RESTORATION.md
2. /Users/skhatry/Desktop/Claude Code Desktop/Shone jain's problem statement/Aperture_Architecture_FINAL_INTEGRATED.md
3. /Users/skhatry/Desktop/Claude Code Desktop/Shone jain's problem statement/Architecture - V1 - Instructions.pdf

After reading, confirm you understand:
- The Aperture baseline (post-MVP, ~1,000 organizations, synchronous processing, serverless architecture)
- Two scenarios: Scenario A (Bulk Processing Pipeline) and Scenario B (Third-Party Filter Marketplace)
- The rubric requirements: decisions must be on TECHNICAL axes (complexity, performance, scalability, maintainability, operability), NOT cost or business
- Important Facts = facts that CHANGE what you decide
- Important Technical Decisions = core to function, shapes architecture, meaningful tradeoffs

Also confirm you understand this guiding principle:
"Aperture already has a working serverless architecture. The goal is to EVOLVE it with the LEAST NEW MACHINERY, not rebuild it. Keep S3, DynamoDB, API Gateway, existing image-processing logic, and change only what a hard constraint forces."
```

**Expected Response:** Claude confirms understanding and summarizes key principles.

---

## SCENARIO A: BULK PROCESSING PIPELINE

---

## PROMPT 1A: STEP 1 — Extract Important Facts (Scenario A)

```
I'm evolving Aperture to support SCENARIO A: Bulk Processing Pipeline.

**Context:**
- Current system: processes one image with one filter synchronously, 4.5MB file limit, 30-second timeout
- New requirement: enterprise customers want to apply custom, multi-step filter pipeline to HUNDREDS of photos at once (minutes to hours of processing)

**Your task (STEP 1 - Extract Important Facts):**

Before any solution: what is the SINGLE BINDING CONSTRAINT that forces the architecture to change — root cause, not symptoms?

Then list the supporting facts (6-8 facts), and for EACH fact:
1. Name the specific decision it changes and WHY
2. Flag which limits are PLATFORM CEILINGS (unfixable configuration limits)
3. Explain technically what produces each ceiling

Important facts should include:
- The 4.5MB and 30s limits (are these configurable or platform ceilings?)
- How image bytes currently flow through the system
- Workload characteristics (bulk, growing, sequential steps)
- Lambda constraints (execution time, memory limits)
- Image independence (implications for parallelism)
- Existing components (Proxy Lambda, Image entity schema)

Format each fact as: "**[Fact]** → *[Forces which decision because X]*"

DO NOT design solutions yet. Only identify constraints and facts that CHANGE decisions.
```

**Expected Response:** Claude generates 6-8 important facts with the binding constraint identified as "synchronous execution + bytes-in-request-path" and platform ceilings explained.

---

## PROMPT 1A-FOLLOWUP: Challenge the Facts

```
Which of these facts are HARD PLATFORM CEILINGS vs things I could actually change?

For each ceiling you identified, confirm:
1. What produces it (technically)?
2. Whether ANY configuration relaxes it?
3. Can I just "raise the timeout" or "increase the payload limit"?

Is there a simpler sub-problem I should solve first?
```

**Expected Response:** Claude confirms 4.5MB ≈ Lambda 6MB sync payload minus base64 inflation; 30s = API Gateway timeout; both are unfixable platform ceilings.

---

## PROMPT 2A: STEP 2 — Identify Decision Points (Scenario A)

```
Given these facts from STEP 1, list the architectural decisions this requires.

Label each decision as either:
- **FORCED** (no real alternative given the constraint)
- **GENUINE CHOICE** (defendable options exist)

For the GENUINE CHOICE decisions:
1. Note what each fundamentally changes
2. Which other decisions it constrains
3. Order them by how hard they are to REVERSE later

Expected decisions should cover:
- Going async (forced or genuine choice?)
- Removing bytes from request path (forced or genuine choice?)
- Orchestration technology choice
- Unit of work (image-as-unit vs step-as-unit)
- Failure handling strategy
- Pipeline definition model

Format as:
- Decision X: [Title] — FORCED/GENUINE CHOICE
  - Why important
  - What it constrains
```

**Expected Response:** Claude identifies "go async" and "get bytes off request path" as FORCED; "orchestration tech", "unit of work", "failure handling", "pipeline definition" as GENUINE CHOICE.

---

## PROMPT 2A-FOLLOWUP: Decision Dependencies

```
Which of these decisions depend on each other — does my pick for one FORCE a pick on another?

What's the right ORDER to decide them?

Can I make any decisions in parallel, or must they be sequential?
```

**Expected Response:** Claude identifies decision ordering and dependencies.

---

## PROMPT 3A: STEP 3 — Generate Alternatives for Decision 1 (Remove bytes from request path)

```
Decision 1: Remove image bytes from the request path

**STEP 3 — Generate Alternatives (the spectrum)**

Give the full spectrum from LEAST-NEW-MACHINERY to MOST-INFRASTRUCTURE.

For each option:
1. What it is (technically)
2. What it's good at
3. Operational cost (debugging, failure modes, moving parts)
4. The SPECIFIC condition under which I'd graduate to the next rung

Options to evaluate:
- Multipart upload through API Gateway
- Stream bytes through Lambda
- Client uploads directly to S3 via presigned URLs
- CloudFront signed URLs
- [Include one unconventional option I might be missing]

Argue on TECHNICAL axes (complexity, performance, scalability, maintainability) — NOT dollar cost.

For the presigned URL option specifically:
- How does it eliminate the platform ceiling at its root?
- What are the security implications (CORS, TTL, scoped paths)?
- What's the client flow (how many steps)?
- What are the operational failure modes?
```

**Expected Response:** Claude generates spectrum of alternatives with presigned URLs as the chosen option, explaining technical rationale.

---

## PROMPT 4A: STEP 4 — Evaluate Tradeoffs for Decision 1

```
I'm leaning toward CLIENT UPLOADS DIRECTLY TO S3 VIA PRESIGNED URLs because it removes API Gateway from the data path entirely, eliminating the payload ceiling at its root.

**STEP 4 — Evaluate Tradeoffs (name the sacrifice)**

1. State this as an explicit tradeoff: what I sacrifice, what I gain, and what must be true about this system for the gain to outweigh the loss.

2. Quantify the comparison on TECHNICAL axes only:
   - Failure modes (what breaks, blast radius, how I detect it)
   - Operational load (how hard to debug, how many moving parts)
   - Scalability (behavior at 10x and 100x volume)
   - Latency (using REAL platform limits — flag anything that's an estimate)

3. Give me the STRONGEST ARGUMENT AGAINST my choice, stated fairly.

4. Give the exact GRADUATION TRIGGER that would flip this decision.

DO NOT argue on dollar cost.

Format as: "I accept [X] to get [Y], because [Z matters most here] outweighs [what I gave up]."
```

**Expected Response:** Claude articulates tradeoff as "accept two-step client flow and added client-side concerns in exchange for eliminating unfixable constraint and leveraging S3's native upload infrastructure."

---

## PROMPT 4A-FOLLOWUP: Prove Me Wrong

```
Play skeptical principal engineer.

Give me:
1. The strongest argument I'm WRONG about presigned URLs
2. What bites me in production with this choice
3. The one thing I'm NOT accounting for

Be BLUNT — don't agree to be nice. Where is my reasoning genuinely hand-wavy?
```

**Expected Response:** Claude challenges the decision with realistic objections.

---

## PROMPT 5A: Generate Decision 2 (Orchestration — SQS + Lambda)

```
Decision 2: Synchronous → asynchronous job model

**Problem:** Multi-step processing over hundreds of images takes minutes to hours — incompatible with 30s synchronous response.

**STEP 3 — Generate Alternatives:**

Evaluate these orchestration options on the spectrum (least→most infrastructure):

1. **SQS + Lambda** — managed queue with native Lambda triggering
2. **DynamoDB-as-queue with Lambda polling** — custom polling loops
3. **Apache Kafka (MSK)** — durable streaming with strong ordering
4. **Step Functions** — native per-step orchestration with state machines

For EACH option:
- What capability it provides
- Operational cost (what do I have to operate? polling logic? clusters? state machines?)
- What failure modes it introduces
- When I'd graduate to this option

**Critical question for Kafka:** Do I need ordering for independent images?

**Critical question for Step Functions:** Does a 4-step linear, homogeneous pipeline need state-machine machinery?

**Critical question for DynamoDB polling:** What complexity does hand-rolled polling/visibility/locking add vs SQS native features?

Argue on TECHNICAL axes (complexity, reliability, operational burden) — NOT cost.

**STEP 4 — Evaluate Tradeoffs for SQS + Lambda:**

If choosing SQS + Lambda:
- What do I accept? (at-least-once delivery, no ordering)
- What do I gain? (elastic concurrency, native triggering, durability)
- Why are at-least-once and no-ordering FINE here?
- How do I make workers idempotent?
- What's the operational story? (correlation IDs, job state tracking, completion detection)
```

**Expected Response:** Claude generates alternatives with SQS+Lambda as chosen option, arguing on technical axes (operational simplicity, native scaling) NOT cost.

---

## PROMPT 6A: Generate Decision 3 (Unit of Work — Image-as-Unit)

```
Decision 3: Image as the unit of work (whole pipeline per execution)

**Problem:** Decide the unit of work: run an image through ALL 4 steps in one execution (image-as-unit) or checkpoint between steps and run each step separately (step-as-unit). This shapes failure handling, state management, and operational complexity.

**STEP 3 — Generate Alternatives:**

1. **Image-as-unit** — one worker runs full sequential chain; intermediate results stay in memory; only final image persisted
2. **Step-as-unit** — each step is separate invocation; intermediate results checkpointed to S3; failed steps retried individually; requires state store for per-image step progress
3. **Hybrid** (batch steps, e.g. 1-2 then 3-4) — partial checkpoint

For EACH:
- What state management it requires
- What failure modes exist (partial completion? orphaned files? state corruption?)
- Operational complexity (debugging one failed image in a batch)
- When this option makes sense

**STEP 4 — Evaluate Tradeoffs for Image-as-Unit:**

I'm leaning toward IMAGE-AS-UNIT because the pipeline is strictly sequential and the whole chain is short relative to Lambda's 15-min ceiling.

State the tradeoff:
- What do I accept? (recompute entire chain on retry)
- What do I eliminate? (entire class of complexity: no intermediate-state store, no partial-completion states, no orphaned-intermediate cleanup)
- What's the single clear unit of work for monitoring?

**Graduation triggers (state explicitly):**
- When would I move to step-as-unit / checkpointing?
- When would I move workers from Lambda to Fargate/ECS?

Quantify against Lambda's REAL limits (15-min execution, 10GB memory).

Argue on TECHNICAL axes (operational complexity, failure surface, debugging) — NOT wasted compute cost.
```

**Expected Response:** Claude articulates image-as-unit with explicit graduation triggers and technical tradeoff reasoning.

---

## PROMPT 7A: Generate Decisions 4 & 5 (Failure Handling + Pipeline Definition)

```
Generate two more decisions for Scenario A:

**Decision 4: Per-image failure isolation with retry + DLQ**

**Problem:** In a batch of hundreds of images, individual images will fail. Failing the whole batch on any single failure wastes all successful work and is operationally unacceptable at scale.

**Alternatives:**
1. Fail the whole job on any error
2. Per-image isolation: SQS retry + dead-letter queue, each image tracked independently
3. Circuit breaker / saga patterns

**Decision:** Per-image isolation with partial success semantics

**Requirements for rationale:**
- Why independent images mean one corrupt file must not waste hundreds of successes
- How transient vs permanent failures are handled differently
- Why workers must be idempotent by construction (deterministic output overwrites same S3 key)
- Why saga/circuit-breaker patterns are rejected (no cross-service transaction to coordinate)
- **Operational story:** DLQ as debugging surface, CloudWatch alarms on queue depth/age/DLQ depth, noisy-neighbor isolation via per-org concurrency limits

---

**Decision 5: Linear JSON pipeline specification**

**Problem:** Customers must declare multi-step pipelines. Need a specification that is validatable, safe, and simple to execute — without inventing a workflow DSL or enabling arbitrary code.

**Alternatives:**
1. Declarative JSON array of {filter, params} steps, executed in order
2. DAG-based workflow (nodes/edges allowing parallel branches)
3. Code-as-configuration (customers write functions composing filters)

**Decision:** Declarative linear JSON pipeline, validated against schema before enqueue

**Requirements for rationale:**
- Why is the pipeline INHERENTLY SEQUENTIAL (can't sharpen before edge-detecting)?
- Why does DAG's parallel-branch capability solve a problem that doesn't exist?
- Why is code-as-configuration REJECTED OUTRIGHT? (arbitrary customer code → untrusted execution problem, which is exactly Scenario B's problem to solve)
- Schema validation turns runtime failures into fast input-validation errors
- Extensibility: schema can later grow conditionals/branching
- **Operational story:** per-step execution logs identify which step failed, input/output artifacts in S3

For BOTH decisions, argue on TECHNICAL axes (complexity, safety, operational reality) — NOT cost.
```

**Expected Response:** Claude generates both decisions with technical rationale and operational stories.

---

## PROMPT 8A: STEP 5 — Synthesize Scenario A

```
**STEP 5 — Synthesize + Operationalize**

Synthesize the final design for Scenario A from these 5 decisions:
1. Remove bytes from request path (presigned S3 URLs)
2. Async job model (SQS + Lambda)
3. Image-as-unit processing
4. Per-image failure isolation (retry + DLQ)
5. Linear JSON pipeline specification

Include:

1. **Concise data-flow** (ASCII diagram is fine):
   - Client flow: request batch → get presigned URLs → upload → trigger processing
   - Processing flow: enqueue → SQS → Lambda workers → concurrent processing

2. **Rationale per decision in "I accept X to get Y" form**

3. **Graduation triggers** for each decision (when to migrate to heavier option)

4. **Operational story PER decision:**
   - Loud vs silent failure
   - How on-call debugs ONE failed item inside a large batch
   - Contained vs cascading failure
   - The metric/alarm that fires BEFORE a customer notices

5. **Reuse existing components:**
   - Keep S3, DynamoDB single-table model, API Gateway, existing Proxy Lambda, Image entity schema
   - What EXTENDS vs what REPLACES

Keep it tight and presentation-ready. NO dollar-cost arguments.

Format for the final document should be:
- Guiding principle stated up front
- Important Facts section (bullets with "→ *Forces which decision*")
- Important Technical Decisions (5 decisions, each with Problem/Alternatives/Decision/Rationale)
```

**Expected Response:** Claude synthesizes complete Scenario A with all required elements.

---

## SCENARIO B: THIRD-PARTY FILTER MARKETPLACE

---

## PROMPT 1B: STEP 1 — Extract Important Facts (Scenario B)

```
I'm evolving Aperture to support SCENARIO B: Third-Party Filter Marketplace.

**Context:**
- Third-party developers create custom filters, publish to marketplace
- Aperture customers purchase and use these filters on their images
- Consider: filter submission/deployment, isolation, API contract, versioning, billing/revenue share

**Critical insight to guide your facts:** "A third-party filter is structurally just a Scenario-A pipeline step that happens to be UNTRUSTED."

**Your task (STEP 1 - Extract Important Facts):**

What is the SINGLE BINDING CONSTRAINT that forces new architecture decisions beyond Scenario A?

Then list the supporting facts (5-7 facts), and for EACH fact:
1. Name the specific decision it changes and WHY
2. What threat model it creates

Important facts should include:
- Structural relationship to Scenario A (how does this scope-limit decisions?)
- Untrusted code nature (malicious vs merely buggy — include ImageMagick "ImageTragick" RCE class as example)
- Multi-tenancy implications (same filter runs against many orgs' images)
- Reproducible output requirement (pipelines must produce identical results later)
- Marketplace accounting (where can usage signal be TRUSTED to originate?)

**Critical question:** Is the threat "code might have bugs" or "code might be ACTIVELY MALICIOUS, and image-parsing libraries are frequently memory-unsafe"?

Format each fact as: "**[Fact]** → *[Drives which decision because X threat/requirement]*"

State the guiding principle: "Reuse entire Scenario-A pipeline (async jobs, SQS+Lambda orchestration, presigned-S3 data plane, per-image isolation, metering) and add exactly THREE new things: a SANDBOX, a CONTRACT, and a LIFECYCLE."
```

**Expected Response:** Claude generates 5-7 facts with binding constraint identified as "untrusted code execution against customer images we are legally responsible for."

---

## PROMPT 2B: STEP 2 — Identify Decision Points (Scenario B)

```
Given these facts from STEP 1, list the architectural decisions this requires BEYOND Scenario A.

Remember the principle: "Reuse the entire Scenario-A pipeline and add only: sandbox, contract, lifecycle."

Label each decision as:
- **REUSED FROM SCENARIO A** (no new decision needed)
- **NEW DECISION REQUIRED** (untrusted code forces new choice)

For NEW DECISION REQUIRED:
1. Why can't Scenario A's solution be reused as-is?
2. What new constraint does untrusted code introduce?
3. Order by: security impact first, then operational impact

Expected decisions should cover:
- Async pipeline orchestration (reused or new?)
- Presigned S3 upload (reused or new?)
- **Isolation strategy / security boundary** (NEW — this is THE most critical decision)
- **Filter contract / API design** (NEW — smallest attack surface)
- **Language runtime support** (NEW — but constrained by isolation decision)
- **Versioning and lifecycle** (NEW — reproducibility requirement)
- **Metering and billing** (NEW — trusted-runtime accounting)

Format as:
- Decision X: [Title] — REUSED / NEW
  - If NEW: Why Scenario A's approach doesn't work for untrusted code
```

**Expected Response:** Claude identifies which decisions are reused vs new, with security boundary as most critical new decision.

---

## PROMPT 3B: STEP 3 — Generate Alternatives for Decision 1 (Isolation Strategy)

```
Decision 1: Run untrusted code in a sandbox we control, with no network egress (THE SECURITY BOUNDARY)

**Problem:** Untrusted code must process a customer's image without being able to exfiltrate that image, reach other tenants' data, touch our infrastructure, or abuse resources. This is the SINGLE MOST IMPORTANT DECISION; everything else is downstream.

**STEP 3 — Generate Alternatives (ADVERSARIAL threat model):**

Evaluate isolation models against an ADVERSARIAL threat model (developer is malicious, customer image is sensitive):

1. **Call developer's hosted endpoint / run developer's own function**
   - Zero sandbox for us to operate, any language
   - BUT: ships customer's image WHERE? Outside our trust boundary?
   - Who controls uptime? Whose latency do we inherit?

2. **IAM / AWS sub-account boundaries around a Lambda**
   - THIS IS THE SUBTLE TRAP — carefully evaluate:
   - Is IAM an authorization boundary or code-execution boundary?
   - What does IAM restrict? (AWS API calls)
   - What does IAM NOT stop? (Can malicious code read the image it was legitimately handed and exfiltrate it over the function's default internet egress?)
   - Does a per-filter sub-account scale to a marketplace? (AWS account-creation limits)

3. **Hardened, network-isolated container (gVisor / Firecracker-backed)**
   - Any language, kernel-level syscall/resource confinement
   - NO EGRESS (what does this defeat?)
   - Ephemeral (per-invocation isolation)
   - What do we take on operationally?

4. **WASM / V8 isolates**
   - Strongest default-deny isolation, densest multi-tenancy
   - BUT: forces compile-to-WASM, immature native image-library support (OpenCV-to-WASM)
   - Restricts syscalls/process model

5. **Nitro Enclaves (full microVM + attestation)**
   - Strongest isolation with memory encryption/attestation
   - What is attestation protecting? (secrets FROM the operator)
   - Is that our threat model here?

**For EACH option, answer:**
1. What attack does it STOP?
2. What attack does it NOT STOP?
3. Specifically: does it stop a filter from exfiltrating an image it was handed?

**Critical questions:**
- Does "we'll review the code" count as a CONTROL or as defense-in-depth?
- Where is the trust boundary? Inside our infra or outside?
- What does NO-EGRESS technically mean and what does it defeat?

**STEP 4 — Evaluate Tradeoffs for Hardened Container:**

If choosing hardened, network-isolated container:
- What do I accept? (implementation/operational weight of running sandbox fleet)
- What do I gain? (customer data stays in our trust boundary, don't inherit third-party availability)
- Why is NO-EGRESS the decisive argument against hosted-endpoint and IAM-only models?
- Why is SANDBOX the security boundary, and code review only defense-in-depth? (cite Figma's conclusion after sandbox-escape vulnerabilities)
- What's the blast-radius if the sandbox IS escaped? (no-egress + no-standing-credentials + ephemeral host + per-invocation S3 scoping)

**Graduation trigger:** When would I move toward WASM?

Argue on TECHNICAL axes (security boundary, blast radius, operational reality) — NOT cost.
```

**Expected Response:** Claude generates thorough alternatives analysis with hardened container as chosen option, explaining why IAM-only is insufficient and why no-egress is decisive.

---

## PROMPT 4B: Generate Decision 2 (Filter Contract)

```
Decision 2: A narrow filter contract — pure transform, no ambient authority

**Problem:** Arbitrary code must plug into the pipeline deterministically while presenting the SMALLEST POSSIBLE ATTACK SURFACE.

**STEP 3 — Generate Alternatives:**

1. **Pure-transform contract:**
   - Runtime injects input image + validated params at known locations inside sandbox
   - Filter writes output to known location and exits with structured status
   - No network, no request context, no tenant identity, no AWS SDK calls by filter itself

2. **Developer-implements-process(s3_url, params) that does its own S3 download/upload:**
   - Why does handing the filter live S3 URLs and SDK access re-open the egress/credential surface Decision 1 just closed?
   - What coupling does this create?

3. **HTTP endpoint contract:**
   - What does forcing developers to run a server add?
   - What does "code is reachable on a network" imply for security?

4. **Event-driven (SNS) / gRPC contracts:**
   - What machinery does this add?
   - How does it affect tracing for simple request/response?

**STEP 4 — Evaluate Tradeoffs for Pure Transform:**

State the tradeoff:
- What do I accept? (rigid contract rules out filters needing external data or cross-image state)
- What do I gain? (smallest attack surface, stateless retries/idempotency on OUR side)
- Why does withholding TENANT IDENTITY prevent leaking who the customer is to developers?
- How does params JSON-Schema enable validation BEFORE invoking untrusted code?
- Why must output be validated on the TRUSTED SIDE? (never trust filter's self-description)

**The contract should include:**
- Manifest declares: name, version, supported formats, JSON-Schema for params, resource hints
- Runtime (trusted) handles ALL S3 I/O
- Filter never sees: URL, credential, network, tenant identity

Argue on TECHNICAL axes (attack surface, composability, determinism) — NOT cost.
```

**Expected Response:** Claude articulates pure-transform contract with narrow attack surface rationale.

---

## PROMPT 5B: Generate Decisions 3, 4, 5 (Language/Versioning/Metering)

```
Generate three more decisions for Scenario B:

**Decision 3: Multi-language support via the sandbox image, not the Lambda runtime**

**Problem:** Developers prefer different languages (Python/OpenCV, Node, Go, Rust, performance-focused C/C++). Execution model must accommodate this without weakening isolation.

**Alternatives:**
1. Restrict to Lambda's native runtimes (excludes C/C++, and critically Lambda-as-isolation reintroduces egress problem from Decision 1)
2. **Developer-provided code built into our hardened sandbox base image** (any language, isolation preserved)
3. WASM-only (universal target but immature native image-lib support)

**Decision:** Build from our hardened base image

**Rationale requirements:**
- Because Decision 1 already runs everything in network-isolated container, language support is essentially FREE
- C++ filter is as isolated as Python one
- What do we accept? (own a build pipeline and base image, constrain developers to build FROM it)
- What do we gain? (unlimited language support AND controlled supply chain)
- Why building from OUR base shrinks supply-chain risk vs accepting arbitrary developer Docker image

---

**Decision 4: Immutable, independently versioned filters + runtime kill-switch**

**Problem:** Filters evolve, but customers depend on exact, reproducible output, and a filter that passes review can still misbehave at runtime. Need safe evolution AND incident response.

**Alternatives:**
1. **Immutable semantic versions + customer pinning + separate host-contract versioning**
2. Mutable "latest"/branch aliases (breaks reproducibility — same input must yield same output)
3. Auto-update-with-rollback (violates deterministic-processing expectations)

**Decision:** Immutable versions + kill-switch

**Rationale requirements:**
- Reproducibility is NON-NEGOTIABLE for image processing
- Each name@major.minor.patch is immutable artifact
- Customers pin (with optional latest-within-major)
- Host-runtime contract versioned SEPARATELY from filters (why? platform can evolve without breaking published filters)
- Lifecycle: Active → Maintenance → Deprecated → Archived
- **Platform-wide kill-switch** can disable any filter version instantly
- Submission gate: static scan → build from hardened base → run against test-image suite inside sandbox → optional human review → publish immutable version
- **Operational story:** kill-switch is incident response for filter that passes review then misbehaves; backed by per-invocation anomaly signals (resource spikes, repeated failures); contained because sandbox limits blast radius

---

**Decision 5: Trusted-runtime metering with entitlement-gated invocation**

**Problem:** Revenue share requires per-execution accounting. The core technical question is WHERE CAN THE USAGE SIGNAL BE TRUSTED TO ORIGINATE — untrusted code cannot be trusted to report its own usage.

**Alternatives:**
1. **Emit one metering event per invocation from trusted runtime (not from filter code)** to append-only store
2. Trust the filter to self-report (rejected: it's untrusted and would under/over-report)
3. Parse CloudWatch logs (rejected: logs can be sampled/dropped/delayed; not audit-grade)
4. Billing-platform call on hot path (rejected: external dependency and latency)

**Decision:** Trusted runtime emits metering event; entitlement checked BEFORE invocation

**Rationale requirements:**
- Metering integrity is CORRECTNESS problem: count only trustworthy when produced inside our trust boundary
- What do we accept? (asynchronous aggregation = eventually consistent usage counts)
- What do we gain? (keep metering off hot path, durable/auditable via append-only log)
- Entitlement-gating before invocation is enforcement point (never run code an org hasn't been granted)
- **Idempotent keying** on (image, filter-version, job) makes this safe on top of Scenario A's at-least-once retries
- Same image retry must not double-bill
- Note: no shared transaction across Lambda and DynamoDB/SQS, so correctness comes from idempotent terminal-success metering
- This rides the SAME metering rail from Scenario A — coherent platform story

For ALL THREE decisions, argue on TECHNICAL axes (security, correctness, operational reality) — NOT cost.
```

**Expected Response:** Claude generates all three decisions with technical rationale.

---

## PROMPT 6B: STEP 5 — Synthesize Scenario B

```
**STEP 5 — Synthesize + Operationalize**

Synthesize the final design for Scenario B from these 5 decisions:
1. Hardened, network-isolated sandbox (no egress, ephemeral, per-invocation)
2. Pure-transform contract (narrow attack surface, no ambient authority)
3. Multi-language support via sandbox image (any language, controlled supply chain)
4. Immutable versioning + kill-switch (reproducibility + incident response)
5. Trusted-runtime metering (correctness, entitlement-gated)

Include:

1. **Statement of reuse principle:**
   "A third-party filter = untrusted Scenario-A pipeline step. Reuse entire Scenario-A pipeline (async jobs, SQS+Lambda orchestration, presigned-S3 data plane, per-image isolation, metering) and add exactly THREE new things: SANDBOX, CONTRACT, LIFECYCLE."

2. **What Scenario A components are REUSED as-is:**
   - Async job model
   - SQS + Lambda orchestration
   - Presigned S3 data plane
   - Per-image isolation
   - Image-as-unit processing

3. **What's NEW for Scenario B:**
   - Security boundary (sandbox with no-egress)
   - Filter contract (pure transform)
   - Build pipeline (hardened base image)
   - Versioning + kill-switch
   - Trusted metering (untrusted code can't self-report)

4. **Rationale per decision in "I accept X to get Y" form**

5. **Operational story PER decision:**
   - Security: What if sandbox is escaped? (blast radius contained by no-egress + no-standing-creds + ephemeral + per-invocation S3 scoping)
   - Incident response: Filter passes review then misbehaves → kill-switch disables platform-wide
   - Debugging: Per-invocation structured record (filter id+version, org, resource usage, exit status)
   - Anomaly detection: Resource spikes, repeated failures, output-validation failures

6. **Cross-Scenario Coherence statement:**
   "Scenario A builds async, horizontally scalable, per-image-isolated, metered pipeline forced by hard platform ceiling. Scenario B observes third-party filter is just UNTRUSTED step in that same pipeline, and reuses all of it — adding only SANDBOX (security boundary), CONTRACT (smallest attack surface), LIFECYCLE (immutable versioning + kill-switch + trusted metering)."

Keep it tight and presentation-ready. NO dollar-cost arguments.

Format for the final document should be:
- Guiding principle stated up front (third-party filter = untrusted Scenario-A step)
- Important Facts section (bullets with threat model implications)
- Important Technical Decisions (5 decisions, each with Problem/Alternatives/Decision/Rationale)
- Cross-Scenario Coherence section at end
```

**Expected Response:** Claude synthesizes complete Scenario B emphasizing reuse of Scenario A with three new additions.

---

## PROMPT 7: FINAL ASSEMBLY

```
Assemble the complete document with this structure:

# Aperture Architecture Assessment — Revised Submission

**Opening paragraph (Guiding principle for both scenarios):**
"Aperture already has a working, sensible serverless architecture. The goal is to EVOLVE it with the LEAST NEW MACHINERY, not rebuild it. I keep S3, the DynamoDB single-table model, API Gateway, and the existing image-processing logic, and change only what a hard constraint forces. Decisions are argued on implementation concerns — complexity, performance, scalability, maintainability, operability — not cost. The async pipeline built in Scenario A is reused wholesale in Scenario B."

---

## Scenario A: Bulk Processing Pipeline

### Important Facts (each changes a specific decision)
[6-8 bullets, format: "**[Fact]** → *[Forces which decision]*"]

### Decision 1: Remove image bytes from the request path (direct-to-S3 presigned uploads)
**Problem:** [why important]
**Alternatives:** [list with brief descriptions]
**Decision:** [clear choice]
**Rationale:** [I accept X to get Y, operational story, security, graduation trigger]

[Continue for Decisions 2-5 in same format]

---

## Scenario B: Third-Party Filter Marketplace

**Guiding principle (state up front):** "A third-party filter is structurally just a Scenario-A pipeline step that happens to be untrusted. So I reuse the entire Scenario-A pipeline (async jobs, SQS+Lambda orchestration, presigned-S3 data plane, per-image isolation, metering) and add exactly three new things: a SANDBOX, a CONTRACT, and a LIFECYCLE."

### Important Facts (each changes a specific decision)
[5-7 bullets with threat model implications]

### Decision 1: Run untrusted code in a sandbox we control, with no network egress
[Full format with adversarial threat model evaluation]

[Continue for Decisions 2-5]

---

## Cross-Scenario Coherence

[2-3 paragraphs summarizing how Scenario A builds foundation and Scenario B extends it with minimal new machinery]

---

Save to: /Users/skhatry/Desktop/Claude Code Desktop/Aperture_Submission_Revised_REPRODUCED.md

Confirm when complete.
```

**Expected Response:** Claude assembles complete document matching Aperture_Submission_Revised.md structure and content.

---

## VERIFICATION PROMPTS (Optional)

### Verify Technical Axes (Not Cost)

```
Review the complete document and check:

1. Are ALL decisions argued on TECHNICAL axes (complexity, performance, scalability, maintainability, operability)?
2. Are there ANY arguments based primarily on dollar cost?
3. Flag any cost-based reasoning and suggest technical rephrasing.

For example:
❌ "SQS is $0.24 vs Kafka $360"
✅ "Kafka adds a stateful cluster to operate for ordering I don't need"
```

### Verify Real Facts (Not Invented Precision)

```
Review the complete document and check:

1. Are platform limits cited correctly? (Lambda 6MB sync payload, 15-min execution, 10GB memory, API Gateway 30s timeout)
2. Are there any INVENTED numbers that can't be sourced? (e.g., "+75ms cross-account overhead", "200ms P50 latency")
3. Flag any fabricated precision and suggest rephrasing with "estimate" qualifier or removal.

For example:
❌ "+75ms cross-account overhead"
✅ "Cross-account invocation adds latency; I'd measure it before claiming a number"
```

### Verify Tradeoff Pattern

```
Review ALL decisions and confirm each includes:

1. "I accept [X] to get [Y], because [Z]" explicit tradeoff statement
2. What's sacrificed (not just what's gained)
3. Graduation trigger (when to flip the decision)
4. Operational story (how to debug, what fails, what alarms)

Flag any decision missing these elements.
```

---

## SUCCESS CRITERIA

A complete reproduction should have:

✅ **Structure:**
- Guiding principles stated up front for both scenarios
- Important Facts with "→ Forces which decision" format
- 5 decisions per scenario with Problem/Alternatives/Decision/Rationale
- Cross-Scenario Coherence section

✅ **Content Quality:**
- Argued on TECHNICAL axes (complexity, performance, scalability, maintainability, operability)
- NO dollar-cost arguments as primary rationale
- Real platform limits cited (Lambda 6MB, 15-min, 10GB; API Gateway 30s)
- No invented precision
- "I accept X to get Y" tradeoff pattern throughout
- Graduation triggers stated explicitly
- Operational stories included (debugging, failure modes, alarms)

✅ **Philosophy:**
- Least new machinery principle
- Reuse existing components
- Scenario B reuses Scenario A wholesale + adds only sandbox/contract/lifecycle
- Incremental evolution over rebuild

✅ **Length:**
- Approximately 5 pages per scenario (within assignment limits)
- Concise but complete rationales
- Focus on IMPORTANT decisions (not trivial choices)

---

## NOTES FOR SUCCESSFUL REPRODUCTION

1. **Sequential execution:** Use prompts in order; each builds on previous responses
2. **Challenge prompts:** Use "challenge the facts" and "prove me wrong" follow-ups to strengthen arguments
3. **Technical focus:** Continuously reinforce "technical axes not cost" throughout
4. **Real limits:** Cite Lambda 6MB/15-min/10GB and API Gateway 30s as hard platform ceilings
5. **Tradeoff pattern:** Every decision must have explicit "I accept X to get Y"
6. **Operational story:** Every decision must answer "how do I debug this?" and "what fails?"
7. **Reuse principle:** Scenario B must emphasize reusing Scenario A + three new things
8. **Adversarial model:** Scenario B Decision 1 must evaluate IAM trap and no-egress argument

The prompts are designed to guide Claude through the 5-step methodology (Extract Facts → Identify Decisions → Generate Alternatives → Evaluate Tradeoffs → Synthesize) while producing content that matches the exact structure, philosophy, and argumentation style of Aperture_Submission_Revised.md.
