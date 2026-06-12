# Aperture Architecture Assessment — Revised Submission

**Guiding principle (both scenarios):** Aperture already has a working, sensible serverless architecture. The goal is to *evolve it with the least new machinery*, not rebuild it. I keep S3, the DynamoDB single-table model, API Gateway, and the existing image-processing logic, and change only what a hard constraint forces. Decisions are argued on implementation concerns — complexity, performance, scalability, maintainability, operability — not cost. The async pipeline built in Scenario A is reused wholesale in Scenario B.

---

## Scenario A: Bulk Processing Pipeline

### Important Facts (each changes a specific decision)

- **The 4.5MB and 30s limits are platform ceilings, not configuration.** 4.5MB ≈ Lambda's ~6MB synchronous invocation payload minus base64 inflation (~33%); 30s = API Gateway HTTP API integration timeout. They cannot be tuned away. → *This is the fact that forces the architecture to change rather than be reconfigured (Decisions 1, 2).*
- **The workload is bulk and growing:** enterprise customers submit hundreds of images per batch, power users thousands, multi-step pipelines run minutes to hours, platform growth is ~20% MoM. → *Rules out anything synchronous and demands horizontal scalability (Decision 2).*
- **Image bytes currently traverse browser → API Gateway → Lambda.** This routing *is* the root cause of the size ceiling. → *Forces removing bytes from the request path (Decision 1).*
- **Pipeline steps are strictly sequential** (each step consumes the previous step's output: edge-detect → blur → sharpen → color-correct). → *No intra-image parallelism exists; the only parallelism is across images, which shapes the unit of work (Decision 3).*
- **Lambda caps: 15-min execution, 10GB memory.** → *Bounds how much work one execution can do and defines the trigger to graduate to Fargate/ECS (Decision 3).*
- **Images are independent units.** → *Makes image-as-unit processing and per-image failure isolation viable (Decisions 3, 4).*
- **The Proxy Lambda already performs filtering; the `Image` entity already has a `status` field.** → *Extend existing compute and schema rather than introduce a new datastore (all decisions).*

### Decision 1: Remove image bytes from the request path (direct-to-S3 presigned uploads)

**Problem:** The 4.5MB ceiling exists *because* images flow through API Gateway and Lambda. A batch of hundreds of large images cannot be pushed through a JSON request path bounded by an unraisable payload limit and a 30s timeout.

**Alternatives:**
- Multipart upload through API Gateway — still bounded by the same gateway/Lambda ceilings; adds client + server chunking logic.
- Stream bytes through Lambda — still bounded, and burns Lambda execution time on pure I/O.
- **Client uploads directly to S3 via presigned URLs** — the API never touches image bytes.

**Decision:** Client requests a batch; the API returns N presigned URLs + image IDs; the client uploads directly to S3 (parallelizable). A separate `POST /jobs` then enqueues processing.

**Rationale:** Removing the gateway from the data path eliminates the payload ceiling at its root (S3 objects scale to 5TB and S3 handles multipart for large files natively), and decouples upload throughput from compute. It reuses an existing component — least new machinery. **Tradeoff accepted:** a two-step client flow (get URLs, then upload) and added client-side concerns (CORS, upload retry/progress) in exchange for eliminating an otherwise-unfixable constraint. **Security:** short-TTL URLs scoped to a per-org key prefix (`org/{orgId}/uploads/{imageId}`); presigned POST adds a `content-length-range` condition where a server-enforced size cap is required. **Operationally:** the authoritative "upload complete" signal is the S3 `ObjectCreated` event, not a client callback (the client can disconnect or lie); a client confirm call is UX-only.

### Decision 2: Synchronous → asynchronous job model on SQS + Lambda

**Problem:** Multi-step processing over hundreds of images takes minutes to hours — categorically incompatible with a 30s synchronous response, and the browser cannot hold the connection. We need durable, horizontally scalable background processing with first-class retry and failure isolation.

**Alternatives:**
- **SQS + Lambda** — managed queue with native Lambda triggering, elastic concurrency, visibility timeouts, and dead-letter queues as first-class features.
- DynamoDB-as-queue with Lambda polling — requires custom polling loops; introduces poll-interval latency, wasted read capacity on empty polls, and hand-rolled visibility/locking logic that SQS provides natively. Rejected on operational complexity and reliability, not cost.
- Apache Kafka (MSK) — durable streaming with strong ordering, but ordering is irrelevant for independent images, and it adds a stateful cluster to operate (provisioning, patching, partition/consumer-group management) for no capability we need here.
- Step Functions — native per-step orchestration and visibility, but a 4-step linear, homogeneous pipeline doesn't need state-machine machinery; it adds a definition language and an orchestration surface for a problem a queue-consumer already solves.

**Decision:** `POST /jobs` returns `202 Accepted` + jobId immediately; images are enqueued to SQS; Lambda workers consume concurrently; client polls `GET /jobs/{jobId}` for status (webhooks added later as optional push).

**Rationale:** This is the canonical pattern for long-running work behind a request/response API: durable (survives client disconnect), elastically scalable (SQS+Lambda concurrency scales with queue depth — the property that carries the 20% MoM growth), and batch-native. **Tradeoff accepted:** SQS Standard gives at-least-once delivery and no ordering — both fine here because images are independent and workers are made idempotent — in exchange for far higher throughput and simpler operations than FIFO or a streaming platform. Polling is accepted over push for v1 because it needs no customer endpoint and suits browser clients. An idempotency key on submission prevents a double-clicked batch from running twice. **Operationally:** every job and image carries a correlation ID through structured logs, so one image's path is traceable end-to-end; job state lives in a new `Job` item in the existing single table, and completion is detected via atomic counter updates (DynamoDB `ADD` on completed/failed) so concurrent workers can't race the "job done" transition.

### Decision 3: Image as the unit of work (whole pipeline per execution)

**Problem:** We must decide the unit of work: run an image through all 4 steps in one execution (image-as-unit) or checkpoint between steps and run each step as its own invocation (step-as-unit). This shapes failure handling, state management, and operational complexity.

**Alternatives:**
- **Image-as-unit** — one worker runs the full sequential chain for one image; intermediate results stay in memory; only the final image is persisted.
- Step-as-unit — each step is a separate invocation; intermediate results checkpointed to S3; failed steps retried individually. Requires a state store to track per-image step progress and orchestrate the chain.
- Hybrid (batch steps, e.g. 1–2 then 3–4) — a partial checkpoint to balance the two.

**Decision:** Image-as-unit.

**Rationale:** The steps are strictly sequential and the whole chain is short relative to Lambda's 15-min ceiling, so a transient failure can be handled by re-running the image from scratch. **Tradeoff accepted:** on a retry I recompute the entire chain rather than resuming from a checkpoint — a small amount of wasted compute — in exchange for eliminating an entire class of complexity: no intermediate-state store, no partial-completion states, no orphaned-intermediate cleanup, and a single clear unit of work for monitoring (one image = one message = one execution = one log stream). Step-as-unit's granular retry only pays off when a *single step* is expensive enough that recomputing predecessors is wasteful, or when the full chain risks exceeding Lambda's execution limit. **Graduation triggers (stated explicitly):** move to step-as-unit / checkpointing when one step becomes individually expensive (e.g. a heavy ML step), and move workers from **Lambda to Fargate/ECS** when a single image's full chain can exceed 15 minutes or needs >10GB memory. Neither holds for the current OpenCV pipeline.

### Decision 4: Per-image failure isolation with retry + DLQ

**Problem:** In a batch of hundreds of images, individual images will fail — corrupt files, unsupported formats, transient faults. Failing the whole batch on any single failure wastes all successful work and is operationally unacceptable at scale.

**Alternatives:**
- Fail the whole job on any error — simple but discards successful work.
- **Per-image isolation: SQS retry + dead-letter queue**, each image tracked independently.
- Circuit breaker / saga patterns — distributed-transaction machinery aimed at coordinated multi-service rollback, which this independent-per-image workload doesn't have.

**Decision:** Each image is an independent message with its own status. SQS retries transient failures (bounded by `maxReceiveCount`); exhausted messages route to a DLQ and the image is marked `failed` with a reason. The job completes as **partial success** ("487 succeeded, 13 failed") with a "retry failed only" action.

**Rationale:** Independent images mean one corrupt file must not waste hundreds of successes. **Tradeoff accepted:** per-image state tracking and partial-success semantics instead of simple all-or-nothing, in exchange for resilience and recoverability. Crucially, **transient vs permanent failures are handled differently**: transient faults (throttling, timeouts) are retried; permanent faults (corrupt/unsupported image) fail fast with a reason rather than burning the retry budget. Retries are safe because workers are **idempotent by construction** — deterministic output for a given (image, pipeline) overwrites the same `processedS3Key`. Saga/circuit-breaker patterns are rejected because there is no cross-service transaction to coordinate or compensate — they would add orchestration code without addressing the actual failure model. **Operationally:** the DLQ is the debugging surface (inspect → fix → replay); CloudWatch alarms on queue depth, age-of-oldest-message, and DLQ depth surface a stalled or failing batch from metrics before a customer reports it. **Noisy-neighbor isolation:** per-org concurrency limits (reserved concurrency or per-tier queues) ensure one tenant's large batch cannot starve others of worker capacity.

### Decision 5: Linear JSON pipeline specification

**Problem:** Customers must declare multi-step pipelines. We need a specification that is validatable, safe, and simple to execute — without inventing a workflow DSL or enabling arbitrary code.

**Alternatives:**
- **Declarative JSON array** of `{filter, params}` steps, executed in order.
- DAG-based workflow — nodes/edges allowing parallel branches.
- Code-as-configuration — customers write functions composing filters.

**Decision:** Declarative linear JSON pipeline, validated against a schema before enqueue.

**Rationale:** The pipeline is inherently sequential (you can't sharpen before edge-detecting), so a DAG's parallel-branch capability solves a problem that doesn't exist — premature complexity. **Tradeoff accepted:** linear-only pipelines (no branching/conditionals) in exchange for a format that is trivially validatable and immediately understandable. Schema validation rejects unknown filters or invalid params *before* work is enqueued, turning a class of runtime failures into fast input-validation errors. Code-as-configuration is rejected outright: it means executing arbitrary customer code, which introduces the entire untrusted-execution problem (sandboxing, resource limits, isolation) — exactly the problem Scenario B exists to solve, and not one to take on for first-party pipeline definition. **Extensibility:** the schema can later grow conditionals/branching without changing the execution model. **Operationally:** per-step execution logs identify which step failed, with input/output artifacts in S3 for inspection.

### Decision 6: Platform operational boundaries (API versioning, quotas, and availability contract)

**Problem:** The platform exposes an external-facing API that customers integrate with, build tooling around, and depend on for business operations. We must handle three related challenges: (1) **evolving the API contract** without breaking existing integrations, (2) **protecting platform capacity** from abusive or misconfigured tenants, and (3) **defining the availability promise** and DR strategy. These are not independent concerns—they're three facets of the same customer-facing contract about what the platform guarantees and how it evolves.

#### Part A: API Versioning Strategy (contract evolution)

**Alternatives:**
- **URL-path versioning** (`/v1/jobs`, `/v2/jobs`) — explicit, supports concurrent versions, standard for RESTful APIs.
- Header-based versioning (`Accept: application/vnd.aperture.v2+json`) — keeps URLs stable but is less visible and harder to debug.
- Query-param versioning (`/jobs?api_version=2`) — easy to test but pollutes URLs and is easy to omit by accident.
- No versioning / additive-only changes — *rejected:* eventually a non-additive change is required (e.g., changing `POST /jobs` payload structure), and unversioned breaking changes force a flag day for all customers.

**Decision:** URL-path versioning with `/v{N}/` prefix. The initial async API launches as `/v1/jobs` and `/v1/jobs/{jobId}`. Breaking changes ship as a new version path (`/v2/`) while v1 remains supported during a documented **sunset window** (minimum 12 months, extended for high-traffic integrations). **Additive, backward-compatible changes** (new optional fields, new endpoints) ship within the same version without incrementing. Version-support lifecycle: Current → Maintenance (security/critical fixes only) → Deprecated (sunset date announced) → Retired.

**What customers depend on (the contractual surface):**
- Request/response schemas, status codes, error formats, polling semantics
- Job state transitions (`pending` → `running` → `completed`/`partial_success`/`failed` are terminal)
- Presigned-URL upload flow (two-step: get URLs → upload → submit job)
- Quota limits and throttling behavior (see Part B)
- Idempotency guarantees (24-hour window, same key returns original jobId)

#### Part B: Rate Limiting and Quotas (platform protection)

**Alternatives:**
- **API Gateway request throttling** + per-org rate limits in DynamoDB with Lambda authorizer checks.
- No limits / rely on AWS account-level quotas — *rejected:* one tenant's spike exhausts shared Lambda concurrency or SQS throughput before AWS throttles kick in, causing noisy-neighbor failures.
- WAF rate-limiting only — *rejected:* operates on IP, not tenant identity, so it can't enforce per-org quotas.
- Separate "internal" API with no limits — *rejected:* creates two surfaces to maintain, and an attacker who compromises internal credentials bypasses all controls.

**Decision:** **Tiered, per-org quotas** enforced at the API Gateway authorizer (before request processing): 

| Tier | Requests/sec | Jobs/hour | Images/job | Storage |
|------|--------------|-----------|------------|---------|
| Free | 10 | 100 | 50 | 5GB |
| Pro | 100 | 1000 | 500 | 50GB |
| Enterprise | Custom negotiated | Custom | Custom | Custom |

Quotas live in the `Organization` DynamoDB item; the Lambda authorizer increments counters and rejects over-quota requests with `429 Too Many Requests` + `Retry-After` header. **Burst allowance:** up to 2× sustained rate for 60s (API Gateway burst bucket). A **quota dashboard** shows current usage against limits. **Commitment:** limits are never *lowered* without 90-day notice; increases are silent.

**Why quotas are the multi-tenancy contract:** They prevent one customer's mistake or attack from exhausting the platform's capacity—the mechanism that makes multi-tenancy safe. **Tiered quotas serve dual purposes:** product revenue lever (upsell to Pro) *and* operational protection (Enterprise gets reserved concurrency). **Internal tools call the same versioned API** and count against a dedicated "internal" org with high but finite quotas—no special bypass, so the API's observed behavior matches its documented limits.

#### Part C: Multi-Region and Disaster Recovery (availability contract)

**Alternatives:**
- **Active-passive with cross-region replication** — S3 CRR, DynamoDB global tables, Lambda/API Gateway in standby region, Route 53 health-check failover.
- Active-active multi-region — *rejected for v1:* requires solving distributed writes with conflict resolution, cross-region SQS handling, and cross-region presigned-URL coordination. Consistency/coordination complexity outweighs availability gains unless contractual SLAs demand it.
- Single-region with multi-AZ — default AWS HA, survives AZ failures but not region-wide outages. **Accepted for v1.**

**Decision:** **Single-region (us-east-1) with multi-AZ for v1**, with a documented regional failover runbook and monitoring for cross-region upgrade triggers. Multi-AZ gives 99.99% availability for most failure modes (AZ loss, individual service instances). **Graduate to active-passive** when aggregate customer SLAs justify the operational cost—specifically, when 99.95% monthly uptime requirements (≤22 minutes downtime/month) make a 4-hour regional outage unacceptable, or when a post-mortem shows cost of downtime exceeded cost to build.

**Active-passive design (graduation target):**
- S3 CRR for image data
- DynamoDB global tables (last-writer-wins for job metadata—acceptable because jobs are immutable post-creation)
- Lambda/API Gateway in secondary region with warm "blue" deployment
- Route 53 health-check failover
- **Presigned URLs are region-scoped:** on failover, new jobs use secondary region's S3; in-flight jobs either complete before cutover or are marked `failed` ("region unavailable") and replayed

**Customer-visible contract:** The API's documented SLA explicitly states regional scope and DR RTO/RPO—**setting expectations rather than implying guarantees we don't implement.** V1 runbook: (1) Route 53 manual DNS cutover, (2) DynamoDB point-in-time restore (RPO ≤5 min), (3) Lambda redeploy from CI/CD, (4) customer notification.

#### Rationale (unified across A, B, C)

These three decisions form a **coherent external contract** about what the platform promises:

**API Versioning (A):** URL-based versioning makes the contract explicit in every request—logs, traces, and error messages carry the version without parsing headers. **Tradeoff accepted:** version sprawl (concurrent `/v1/`, `/v2/` implementations) and operational cost of maintaining older versions during sunset, in exchange for **zero-disruption evolution** and ability to fix early design mistakes. 12-month sunset accommodates enterprise quarterly release cycles. **Operationally:** each version is a separate API Gateway stage with independent Lambda integrations (per-version rollout/rollback). Usage metrics guide retirement (when v1 traffic <5%, safe to retire).

**Quotas (B):** Enforcing at the *authorizer* means over-quota requests never reach job-creation logic—rejected before any writes (cheaper, safer). **Tradeoff accepted:** operational cost of tracking quotas (DynamoDB reads/writes per request) and UX friction of 429 errors, in exchange for **blast-radius containment**. Quota overruns trigger alerts; repeated 429s suggest misconfigured client (support outreach) or attack (block + investigate).

**DR (C):** Over-engineering DR before revenue/SLAs justify it wastes capacity on a problem that may never materialize. **Tradeoff accepted:** regional AWS outages (rare but multi-hour) result in platform downtime, in exchange for *not* operating a distributed multi-region write system from day one. **Graduation is data-driven:** when contract SLAs or post-mortem analysis shows downtime cost exceeds build cost, we promote to active-passive.

**The coherence:** All three decisions answer the same question from different angles: *What does the platform promise externally, and how does it evolve those promises without breaking dependents?* Versioning lets the API contract evolve; quotas enforce the capacity contract; DR defines the availability contract. Together they form the **operational boundary** between Aperture and its customers.

---

## Scenario B: Third-Party Filter Marketplace

**Guiding principle (state this up front):** *A third-party filter is structurally just a Scenario-A pipeline step that happens to be untrusted.* So I reuse the entire Scenario-A pipeline (async jobs, SQS+Lambda orchestration, presigned-S3 data plane, per-image isolation, metering) and add exactly three new things: a **sandbox**, a **contract**, and a **lifecycle**. Every decision below is downstream of one fact: untrusted code runs against customer images we are legally responsible for.

### Important Facts (each changes a specific decision)

- **A third-party filter = an untrusted Scenario-A pipeline step.** → *Reuse the whole pipeline; add only a sandbox, a contract, a lifecycle (scope-limiting decision).*
- **Third-party code is untrusted** — potentially malicious (data exfiltration, resource abuse) or merely buggy. Image-parsing libraries are frequently memory-unsafe (e.g. the ImageMagick "ImageTragick" RCE class), so *even non-malicious filters are a threat.* → *Makes runtime isolation the dominant constraint (Decision 1).*
- **Multi-tenant:** the same filter runs against many orgs' images; a filter must never reach another org's data, our secrets, our infrastructure, or the open network. → *Drives in-our-infra, egress-controlled, ephemeral, per-invocation isolation (Decision 1) and a no-ambient-authority contract (Decision 3).*
- **Customers depend on reproducible output** — a pipeline built on a filter version must produce identical results later. → *Forces immutable versioning + pinning (Decision 4).*
- **Marketplace requires per-execution accounting** for revenue share. The technical question is *where the usage signal can be trusted to originate.* → *Forces trusted-runtime metering (Decision 5).*

### Decision 1: Run untrusted code in a sandbox we control, with no network egress (the security boundary)

**Problem:** Untrusted code must process a customer's image without being able to exfiltrate that image, reach other tenants' data, touch our infrastructure, or abuse resources. This is the single most important decision; everything else is downstream.

**Alternatives:**
- **Call the developer's hosted endpoint / run the developer's own function** — zero sandbox for us to operate, any language. *Rejected:* it ships a customer's (potentially sensitive) image **outside our trust boundary** to infrastructure we don't control, and inherits the developer's uptime and latency into our pipeline's reliability. Privacy is the decisive argument.
- **IAM / AWS sub-account boundaries around a Lambda** — *Rejected as the primary control, and this is the subtle trap:* IAM is an **authorization** boundary, not a **code-execution** boundary. It restricts which AWS APIs the code may call; it does **nothing** to stop malicious code from reading the image it was legitimately handed and exfiltrating it over the function's default internet egress. A per-filter sub-account also doesn't scale to a marketplace (AWS account-creation limits) and adds cross-account operational complexity. Sub-accounts are defense-in-depth *around* a sandbox, never the sandbox itself.
- **Hardened, network-isolated container** (gVisor / Firecracker-backed) — any language, kernel-level syscall/resource confinement, no egress, ephemeral. *Chosen for v1.*
- **WASM / V8 isolates** — strongest default-deny isolation and densest multi-tenancy, but forces compile-to-WASM, has immature native image-library support (OpenCV-to-WASM is heavy), and restricts syscalls/process model in ways that hurt native image-processing performance. *Held as a future direction, not v1.*
- **Nitro Enclaves (full microVM + attestation)** — strongest isolation with memory encryption/attestation, but the attestation/no-network model is aimed at protecting secrets *from the operator*, which isn't our threat; over-built unless a specific regulatory mandate appears.

**Decision:** Execute every third-party filter in a **hardened, network-isolated sandbox in our own infrastructure** — v1 = containers on isolated compute (Fargate, microVM-backed), with: **no network egress** (deny-all at the network layer, so the code physically cannot open a socket to the internet), **read-only filesystem, non-root, dropped capabilities**, hard **CPU/memory/wall-clock limits**, and an **ephemeral** environment destroyed after a single invocation. The sandbox receives image data via the *same scoped presigned-S3 mechanism from Scenario A* — a short-TTL GET for exactly one input object and a PUT for one output object, with **no standing AWS credentials**.

**Rationale:** Keeping execution inside our trust boundary is what keeps the customer's image from leaving it — the decisive technical argument against both hosted-endpoint and IAM-only models. **The sandbox is the security boundary; code review is only defense-in-depth**, because arbitrary code cannot be reliably audited (this is exactly Figma's hard-won conclusion after sandbox-escape vulnerabilities, and the model AWS uses for Lambda/Fargate via Firecracker microVMs). **No-egress** is what defeats exfiltration — not trust, not review. **Ephemeral + per-invocation** defeats cross-tenant leakage and persistence. **Hard resource limits** defeat cryptomining/fork-bombs/infinite loops. **Tradeoff accepted:** I take on the implementation and operational weight of running a sandbox fleet (image build pipeline, warm pools for latency, resource enforcement) in exchange for not exporting customer data and not inheriting third-party availability. Containers are chosen over WASM for v1 because any-language + mature native image libraries lowers developer friction and drives marketplace adoption; I'd move toward WASM when denser multi-tenancy or stronger default-deny isolation outweighs that reach. **Blast-radius / defense-in-depth:** even if the sandbox is escaped, no-egress + no-standing-credentials + ephemeral host + per-invocation S3 scoping mean a successful escape still cannot reach the network or another tenant's data. **Operationally:** every invocation emits a structured record (filter id+version, org, input key, resource usage, exit status) — this is simultaneously the debugging surface and the signal that the kill-switch and anomaly alerts (Decision 4) key off.

### Decision 2: A narrow filter contract — pure transform, no ambient authority

**Problem:** Arbitrary code must plug into the pipeline deterministically while presenting the smallest possible attack surface.

**Alternatives:**
- **Pure-transform contract**: the runtime injects the input image + validated params at known locations inside the sandbox; the filter writes output to a known location and exits with a structured status. No network, no request context, no tenant identity, no AWS SDK calls by the filter itself.
- Developer-implements-`process(s3_url, params)` that does its own S3 download/upload via the AWS SDK — *rejected:* handing the filter live S3 URLs and SDK access re-opens the egress/credential surface Decision 1 just closed, and couples every filter to AWS.
- HTTP endpoint contract — forces developers to run a server, adds a network hop, and (again) implies the code is reachable on a network.
- Event-driven (SNS) / gRPC contracts — add subscription management or schema/protobuf machinery and are harder to trace for a simple request/response transform.

**Decision:** A **pure, stateless single-image transform** contract. The *runtime* (trusted) handles all S3 I/O and hands the filter only bytes + validated params inside the sandbox; the filter never sees a URL, a credential, the network, or the tenant's identity. A **manifest** declares name, version, supported formats, a **JSON-Schema for params**, and resource hints.

**Rationale:** The narrowest possible contract is the smallest attack surface and composes as just-another-Scenario-A-pipeline-step. **Tradeoff accepted:** the rigid contract rules out filters that need external data or cross-image state, in exchange for a surface small enough to actually secure. Statelessness keeps retries/idempotency on *our* side, not the developer's. The params JSON-Schema lets us validate input *before* invoking untrusted code (turning bad input into a fast rejection) and auto-render the marketplace config UI. Withholding tenant identity prevents leaking *who the customer is* to developers. **Output is validated on the trusted side** (size cap, format check) before the result is accepted — never trust the filter's self-description of what it produced.

### Decision 3: Multi-language support via the sandbox image, not the Lambda runtime

**Problem:** Developers prefer different languages (Python/OpenCV, Node, Go, Rust, and performance-focused C/C++). The execution model must accommodate this without weakening isolation.

**Alternatives:**
- Restrict to Lambda's native runtimes — excludes C/C++ and arbitrary binaries, the exact performance-sensitive cases image developers care about, and (critically) Lambda-as-isolation reintroduces the egress problem from Decision 1.
- **Developer-provided code built into our hardened sandbox base image** — any language/binary, isolation preserved.
- WASM-only — universal target but immature native image-lib support.

**Decision:** Developers supply source/binary that we **build from our hardened base image** into the sandbox; any language is supported because the isolation lives in the sandbox, not the language runtime.

**Rationale:** Because Decision 1 already runs everything in a network-isolated container, language support is essentially free — a C++ filter is as isolated as a Python one. **Tradeoff accepted:** we own a build pipeline and a base image (and constrain developers to build *from* it rather than shipping arbitrary prebuilt images) in exchange for unlimited language support *and* a controlled supply chain. Building from our base — rather than accepting an arbitrary developer Docker image — shrinks supply-chain risk because we control the OS, runtime, and injected harness. WASM is rejected for v1 on native image-library maturity.

### Decision 4: Immutable, independently versioned filters + a runtime kill-switch + customer migration flows

**Problem:** Filters evolve, but customers depend on exact, reproducible output, and a filter that passes review can still misbehave at runtime. We need safe evolution *and* an incident response *and* a path to migrate customers off deprecated/vulnerable versions.

**Alternatives:**
- **Immutable semantic versions + customer pinning** + separate host-contract versioning.
- Mutable "latest"/branch aliases — *rejected:* silent updates break reproducibility (same input must yield same output).
- Auto-update-with-rollback — *rejected:* violates deterministic-processing expectations.

**Decision:** Publishing never mutates a version; each `name@major.minor.patch` is an immutable artifact. Customers pin (with optional latest-within-major). The **host-runtime contract is versioned separately** from filters so the platform can evolve without breaking published filters. Lifecycle: Active → Maintenance (security patches) → Deprecated (grace window + notify) → Archived. A **platform-wide kill-switch** can disable any filter version instantly, regardless of customer pins.

**Rationale:** Reproducibility is non-negotiable for image processing — a look built on `blur@1.2.3` must render identically tomorrow. **Tradeoff accepted:** supporting several concurrent immutable versions (and running multiple host-contract versions) instead of one mutable latest, in exchange for guaranteed reproducibility and independent platform evolution. Separating host-contract from filter versioning lets each evolve without forcing the other. **Submission gate (defense-in-depth, not the primary control):** static scan + manifest validation → build from our hardened base → run against a **test-image suite inside the sandbox** to verify the contract and resource behavior → optional human review on first publish → publish immutable version to a registry. **Operationally:** the kill-switch is the incident response for a filter that passes review then misbehaves — disable the version platform-wide, backed by the per-invocation anomaly signals from Decision 1 (resource spikes, repeated failures, output-validation failures), and contained because the sandbox already limits blast radius. A security-critical bug in a pinned version is force-disabled regardless of pins, with customer notification and a migration path.

**Migration & Deprecation (customer-facing contract):** When a filter version must be deprecated, the platform follows a **notification ladder**: (1) **T-90 days:** email to affected orgs + in-app banner + marketplace warning badge on the filter version + API response header (`X-Aperture-Filter-Deprecated: blur@1.2.3; sunset=2026-09-10; replacement=blur@1.3.0`), (2) **T-30 days:** repeat notification + dashboard shows affected pipelines with one-click migration tool that clones the pipeline and swaps the version, (3) **T-7 days:** warning on every job submission using the version, (4) **T-0:** version disabled; jobs using it fail-fast with a structured error pointing to the replacement. **Emergency kill-switch (security incident):** bypasses the ladder — immediate disable + email + incident-specific migration guidance (e.g., "blur@1.2.3 disabled due to CVE-XXXX; all pipelines auto-migrated to blur@1.2.4"). **Operationally:** the migration tool validates that the replacement version's params schema is backward-compatible (superset of the old version's schema) before offering auto-migration; breaking schema changes require manual customer intervention. Deprecated versions are *kept runnable* until the sunset date to avoid forced fire-drills, but new pipeline creation is blocked from selecting them.

### Decision 5: Trusted-runtime metering with entitlement-gated invocation

**Problem:** Revenue share requires per-execution accounting. The core technical question is *where the usage signal can be trusted to originate* — untrusted code cannot be trusted to report its own usage.

**Alternatives:**
- **Emit one metering event per invocation from the trusted runtime** (not from filter code), recorded to an append-only store; aggregate asynchronously.
- Trust the filter to self-report — *rejected:* it's untrusted and would under/over-report.
- Parse CloudWatch logs — *rejected:* logs can be sampled/dropped/delayed; not audit-grade.
- Billing-platform call on the hot path — *rejected:* adds an external dependency and latency to every invocation.

**Decision:** The trusted runtime emits a metering event per invocation (filter id+version, org, timestamp, resource usage, terminal status) to an append-only store; entitlement is checked **before** invocation (does this org hold a license for this filter version?); events aggregate asynchronously to bill customers and accrue developer share. Metering is **idempotent on terminal success**, keyed by `(image, filter-version, job)`.

**Rationale:** Metering integrity is a correctness problem: the count is only trustworthy when produced inside our trust boundary, so untrusted code must never produce it. **Tradeoff accepted:** asynchronous aggregation means usage counts are *eventually consistent* rather than instantly reflected — accepted to keep metering off the request hot path and to make it durable/auditable via an append-only log (mutable counters can't settle developer payout disputes). Entitlement-gating *before* invocation is the enforcement point — we never run code an org hasn't been granted. **Idempotent keying is what makes this safe on top of Scenario A's at-least-once retries** — the same retry that reprocesses an image must not double-bill it. (Note: there is no shared transaction across Lambda and DynamoDB/SQS, so correctness comes from idempotent terminal-success metering, not from a transactional write.) This rides the *same* metering rail introduced for Scenario A — one coherent platform story across both scenarios.

---

## Cross-Scenario Coherence

Scenario A builds an **async, horizontally scalable, per-image-isolated, metered** image pipeline forced by a hard platform ceiling. Scenario B observes that a third-party filter is just an *untrusted* step in that same pipeline, and reuses all of it — adding only a **sandbox** (the security boundary), a **narrow contract** (the smallest attack surface), and a **lifecycle** (immutable versioning + kill-switch + trusted metering). Both scenarios optimize for operational simplicity and incremental evolution over premature infrastructure: the least new machinery that solves the actual problem.

---

## Platform Boundary Summary: External Dependencies and Guarantees

This section makes explicit the external-facing contracts where other teams, customers, and developers depend on Aperture's behavior remaining stable and predictable.

### What Customers Depend On (must remain stable or evolve compatibly)

1. **HTTP API contract (`/v1/jobs`, `/v1/jobs/{jobId}`):** Request/response schemas, status codes, error formats, polling semantics. **Evolution path:** additive changes within `/v1/`; breaking changes ship as `/v2/` with 12-month sunset for `/v1/`. Documented in OpenAPI spec versioned alongside the API.

2. **Presigned-URL upload flow:** The two-step pattern (get URLs → upload → submit job) is customer-visible integration work. **Commitment:** TTL, CORS headers, S3 key structure (`org/{orgId}/uploads/{imageId}`), and error responses are contractual. Changes (e.g., switching to batch manifest upload) require a new API version.

3. **Pipeline JSON schema:** The declarative format for `{filter, params}` steps is how customers express their workflows. **Commitment:** schema is backward-compatible (new optional fields, new filter types) within a major version. Breaking schema changes (e.g., required params, renamed fields) require customer migration and advanced notice.

4. **Job status semantics and partial-success model:** `pending`, `running`, `completed`, `partial_success`, `failed` are load-bearing states that customer UIs and retry logic key off. **Commitment:** terminal states are final (a `completed` job never transitions to `failed`), and `partial_success` guarantees a `results` payload with per-image status. New states (e.g., `canceling`) can be added without breaking clients that don't recognize them.

5. **Quota limits and throttling behavior:** Customers rely on published rate limits (10 req/s, 100 jobs/hour for free tier) to size their integrations. **Commitment:** limits are never *lowered* without 90-day notice; increases are silent. 429 responses include `Retry-After`, and SDKs implement exponential backoff.

6. **Idempotency guarantees:** Resubmitting a job with the same idempotency key is safe. **Commitment:** within a 24-hour window, duplicate submissions return the original jobId without reprocessing. After 24h, the key expires and the request is treated as new.

### What Third-Party Developers Depend On (marketplace contract)

1. **Filter execution contract (sandbox interface):** Inputs (image bytes + params at `/input/image.png` and `/input/params.json`), outputs (`/output/result.png` + `/output/status.json`), exit codes, resource limits. **Commitment:** contract is versioned independently from filters (host-contract v1, v2, etc.); filters declare their required host-contract version in the manifest. A new host-contract version is introduced *before* retiring the old one, with a 6-month overlap.

2. **Manifest schema (filter metadata):** `name`, `version`, `params` JSON-Schema, `supportedFormats`, `hostContractVersion`. **Commitment:** backward-compatible additions only (new optional fields); breaking changes ship as a new manifest schema version, with build-time validation rejecting mismatched schemas.

3. **Lifecycle and deprecation process:** Active → Maintenance → Deprecated → Archived, with minimum 90-day notice before a version is archived. **Commitment:** the notification ladder (T-90, T-30, T-7, T-0) is followed except for emergency security kill-switches, which are disclosed immediately with incident details and a replacement version.

4. **Metering and payout timing:** Usage events are append-only and aggregate within 24 hours; developer payouts accrue monthly and settle within 15 days of month-end. **Commitment:** once a metering event is recorded, it cannot be deleted or adjusted (dispute resolution adds a separate credit/debit record). Developers get a daily usage report for reconciliation.

5. **Build and deployment pipeline:** Developers push source; the platform builds from the hardened base image and runs the test suite. **Commitment:** build logs are available for 90 days; failed builds include actionable error messages (e.g., "params schema invalid: field 'threshold' missing type"). The base image is versioned and pinned per filter version (immutable builds).

### What Internal Teams Depend On (stable operational interfaces)

1. **Metering events (for billing/analytics):** The append-only log of `(filter-id, version, org, timestamp, status)` is the source of truth for revenue, marketplace health dashboards, and abuse detection. **Commitment:** schema is versioned; new fields are additive; breaking changes (e.g., renaming `org` to `tenantId`) require dual-writes during migration.

2. **Structured logs and correlation IDs:** Every job and image carries `jobId`, `imageId`, `orgId`, `correlationId` through all Lambda invocations, SQS messages, and S3 events. **Commitment:** log schema is stable; these fields are always present and correctly propagated for cross-service tracing (used by on-call for incident response).

3. **Metrics and alarms (for SRE/on-call):** CloudWatch metrics (`QueueDepth`, `DLQDepth`, `LambdaDuration`, `JobCompletionRate`, `FilterInvocationFailureRate`) drive auto-scaling and incident detection. **Commitment:** metric names/units are stable; deprecated metrics have a 6-month overlap with replacements.

4. **Kill-switch API (for security/support):** Internal API (`POST /admin/filters/{name}/{version}/disable`) to emergency-disable a filter. **Commitment:** idempotent (repeated disables are safe), includes `reason` and `notifyCustomers` params, audited to a separate log.

### Evolution Without Breaking: Patterns Used Throughout

- **Versioning by resource:** API versions (`/v1/`), host-contract versions, manifest schema versions evolve independently; no flag-day changes.
- **Additive-only within a version:** new optional fields, new filters, new endpoints are safe; required fields or renamed fields force a version bump.
- **Dual-write/read during migrations:** when changing a fundamental field (e.g., moving from `orgId` to `tenantId`), both are written/read during a transition period; cutover is staged.
- **Graceful degradation over fail-fast:** unknown enum values (e.g., new job status) are passed through rather than rejected, so old clients tolerate new server behavior.
- **Explicit sunset timelines:** breaking changes are announced with dates; customers can plan migrations rather than react to outages.
- **Immutability where correctness demands it:** filter versions, metering events, host-contract versions, processed images in S3 — once written, never mutated — eliminates a class of "we changed it and didn't realize who depended on it" incidents.

This platform-boundary thinking is the difference between an internal tool (where you can SSH in and fix state) and a platform (where customers and developers depend on contracts remaining stable across deployments, regions, and years).
