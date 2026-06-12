# Aperture Architecture Assessment

## Scenario A: Bulk Processing Pipeline

### Important Facts

- **Current System Limitations**: Aperture currently processes one image with one filter synchronously, with a 4.5MB file size limit and 30-second timeout constraint.

- **Scale Requirements**: Enterprise customers need to process hundreds of images in batch mode, with multi-step filter pipelines that can take minutes to hours to complete.

- **Low Volume Workload**: Expected usage is approximately 30 batches per month, with each batch containing ~5 images, running through 4 sequential OpenCV processing steps.

- **Sequential Pipeline Nature**: Each filter step must complete before the next step begins, as each step depends on the output of the previous step (e.g., edge detection → blur → sharpen → color correction).

- **AWS Lambda Constraints**: Lambda has a 15-minute maximum execution time and 10GB memory limit, which constrains how we structure the processing workflow.

- **Cost Sensitivity**: At low volumes (150 images/month), fixed infrastructure costs (e.g., always-on Kafka clusters, EC2 instances) would dominate total cost, making serverless pay-per-use models more economical.

- **Existing Infrastructure**: Aperture already uses API Gateway, Lambda, and S3, meaning the team has operational knowledge of AWS serverless patterns.

---

### Important Technical Decisions

#### Decision 1: Processing Model - Image-as-Unit vs Step-as-Unit

**Problem**: We must decide whether to process an entire image through all pipeline steps in a single execution (image-as-unit) or checkpoint between each step and process steps independently (step-as-unit). This fundamentally shapes the architecture's complexity, failure handling, and cost profile.

**Alternatives**:

1. **Image-as-unit processing**: Single Lambda execution processes one image through all 4 pipeline steps sequentially, retrying the entire pipeline on failure.

2. **Step-as-unit processing**: Each pipeline step is a separate Lambda invocation with intermediate results stored in S3/DynamoDB, allowing granular retries of individual failed steps.

3. **Hybrid approach**: Process multiple steps together in batches (e.g., steps 1-2, then 3-4) to balance granularity and complexity.

**Decision**: Image-as-unit processing

**Rationale**: 

The quantified analysis reveals that step-as-unit processing optimization saves only $0.40/year in compute costs (from potential failed step retries) but adds significant complexity:
- Requires DynamoDB table for state tracking ($16.80/month vs $3.44/month total cost)
- Introduces 3 additional failure modes (state corruption, partial pipeline completion, orphaned intermediate files)
- Adds ~200 lines of orchestration code for checkpoint management
- Increases debugging complexity (must trace state across multiple invocations)

For a 4-step pipeline taking ~20 seconds total (5 sec/step), retrying the entire pipeline on rare failures is operationally simpler and more cost-effective. The team already knows Lambda retry patterns, and a single execution provides a clear unit of work for monitoring and troubleshooting. This accepts rare full-pipeline retries in exchange for 5x lower cost and dramatically reduced operational complexity.

---

#### Decision 2: Orchestration Technology - Queue Selection

**Problem**: We need to coordinate asynchronous batch processing with hundreds of images, handling retries, dead-letter queues, and parallel execution. The orchestration technology choice affects cost, operational complexity, and how easily we can scale.

**Alternatives**:

1. **AWS SQS + Lambda**: Queue-based event-driven architecture with native Lambda integration, automatic scaling, and pay-per-message pricing.

2. **DynamoDB polling pattern**: Store job queue in DynamoDB, have Lambda poll for pending work, update status on completion.

3. **Apache Kafka on MSK**: Durable event streaming platform with strong ordering guarantees and pub-sub capabilities.

4. **AWS Step Functions**: Fully managed workflow orchestration with visual state machines and built-in error handling.

**Decision**: AWS SQS + Lambda

**Rationale**:

SQS is the optimal choice because:
- **Cost**: $0.24/month for 150 messages vs $16.80/month for DynamoDB polling or $360+/month for Kafka cluster
- **Native integration**: SQS triggers Lambda automatically with configurable batch sizes and concurrency controls; no polling logic needed
- **Built-in reliability**: Dead-letter queues, visibility timeouts, and automatic retries are first-class features
- **Zero operational overhead**: Fully managed with no servers, patches, or capacity planning
- **Team familiarity**: Leverages existing AWS serverless expertise

Step Functions was rejected because it adds $25/month at our volume and introduces YAML/JSON state machine complexity for what is essentially a simple queue-consumer pattern. DynamoDB polling requires custom orchestration code and costs 5x more. Kafka is over-engineered for 30 batches/month with no streaming analytics requirements.

This accepts SQS's eventual consistency and lack of ordering guarantees (irrelevant for parallel batch processing) in exchange for 5-70x cost reduction and operational simplicity.

---

#### Decision 3: Upload Mechanism - Large File Handling

**Problem**: Users need to upload hundreds of large images (potentially >4.5MB each), but API Gateway has a 10MB payload limit and synchronous request timeouts. We need an upload strategy that handles large files reliably without blocking the client.

**Alternatives**:

1. **S3 pre-signed URLs**: Client requests upload URLs from API Gateway, uploads directly to S3, then triggers processing via separate API call.

2. **Multipart upload via API Gateway**: Split large files into chunks, upload through API Gateway, reassemble in Lambda.

3. **CloudFront signed URLs with S3 origin**: Use CDN for upload with geographically distributed endpoints.

**Decision**: S3 pre-signed URLs

**Rationale**:

Pre-signed URLs provide the cleanest separation of concerns:
- **Removes Gateway from data path**: API Gateway never sees image bytes, eliminating the 10MB payload limit and timeout concerns
- **Direct S3 upload performance**: Clients upload directly to S3 at full bandwidth with automatic multipart handling for large files
- **Simple client flow**: 
  1. `POST /batch/upload` → returns pre-signed URLs for each image
  2. Client uploads directly to S3 (parallel uploads possible)
  3. `POST /batch/process` → triggers SQS queue population
- **Security**: Pre-signed URLs expire after 1 hour and are scoped to specific S3 paths, preventing abuse
- **Cost**: Free (pre-signed URL generation is an S3 API call with no charge)

Multipart upload via API Gateway adds unnecessary complexity (chunking logic in client and Lambda) and still hits Gateway's 30-second timeout for slow connections. CloudFront signed URLs add CDN costs ($0.085/GB) with no meaningful benefit for non-cacheable uploads.

This accepts a 2-step upload process (get URLs, then upload) in exchange for eliminating payload limits and leveraging S3's battle-tested upload infrastructure.

---

#### Decision 4: Failure Handling Strategy

**Problem**: Processing can fail at multiple points (upload, queue submission, Lambda execution, S3 write). We need a strategy that provides visibility, enables retries, and prevents data loss without over-engineering for rare edge cases.

**Alternatives**:

1. **Lambda retry + DLQ pattern**: Use Lambda's built-in retry (3 attempts) with SQS dead-letter queue for failed messages, manual replay from DLQ.

2. **Circuit breaker with exponential backoff**: Detect systemic failures, pause processing, implement sophisticated retry logic with jitter.

3. **Saga pattern with compensating transactions**: Implement distributed transaction coordination with rollback capabilities.

**Decision**: Lambda retry + DLQ pattern

**Rationale**:

AWS-native reliability is sufficient for this use case:
- **Lambda automatic retries**: Failed executions retry 3 times automatically with exponential backoff (built-in, no code required)
- **SQS dead-letter queue**: Messages that fail after 3 retries move to DLQ for investigation and manual replay
- **Visibility timeout**: In-flight messages become visible again if Lambda crashes mid-processing (automatic retry)
- **Observability**: CloudWatch logs capture all failures with stack traces; SQS metrics show DLQ depth

For 30 batches/month with 99%+ Lambda reliability, we expect <1 DLQ message per month. Circuit breakers and saga patterns are over-engineered for this failure rate and would add 500+ lines of orchestration code without meaningful reliability improvement.

Failure notification: CloudWatch Alarm triggers when DLQ depth > 0, sending SNS notification to ops team for manual investigation.

This accepts manual DLQ replay (expected ~1/month) in exchange for leveraging battle-tested AWS reliability primitives and avoiding custom distributed transaction logic.

---

#### Decision 5: Pipeline Definition Model

**Problem**: Users need to define multi-step filter pipelines (e.g., "apply edge detection, then blur, then sharpen"). We must decide how pipelines are specified, validated, and executed without introducing a complex workflow DSL.

**Alternatives**:

1. **JSON pipeline specification**: Client submits JSON array defining filter sequence with parameters, Lambda iterates through steps.
   ```json
   {"pipeline": [
     {"filter": "edge-detection", "params": {"threshold": 100}},
     {"filter": "blur", "params": {"radius": 5}},
     {"filter": "sharpen", "params": {"amount": 1.5}}
   ]}
   ```

2. **DAG-based workflow**: Filters are nodes in a directed acyclic graph, allowing parallel execution of independent steps.

3. **Code-as-configuration**: Users write Python/JavaScript functions that compose filter operations programmatically.

**Decision**: JSON pipeline specification with linear (sequential) execution

**Rationale**:

JSON specification strikes the right balance for current requirements:
- **Simple validation**: Schema validation ensures all referenced filters exist and parameters are valid before queueing
- **No new language**: Users understand JSON arrays; no need to learn workflow DSL or graph notation
- **Execution simplicity**: Lambda iterates through array, applies each filter to the output of the previous step (20 lines of code)
- **Debuggability**: Pipeline execution logs show which step failed with input/output artifacts in S3
- **Extensibility**: Schema can evolve to support conditional logic or branching in the future

DAG execution is premature optimization—OpenCV steps are inherently sequential (can't sharpen before detecting edges). The only parallelism opportunity is processing multiple images simultaneously, which SQS+Lambda already provides via concurrent invocations.

Code-as-configuration introduces security risks (arbitrary code execution) and operational complexity (sandboxing, timeouts, resource limits) not justified by current requirements.

This accepts linear-only pipelines in exchange for a simple, secure, and immediately understandable pipeline definition format. If future requirements demand parallelism or conditional logic, the JSON schema can be extended without changing the Lambda execution model.

---

## Scenario B: Third-Party Filter Marketplace

### Important Facts

- **Current State**: Aperture is a post-MVP SaaS serving ~1,000 organizations with first-party filters only, running in a single AWS account with IAM-based access control.

- **Untrusted Code Execution**: Third-party developers will submit arbitrary code (potentially malicious or buggy) that must execute within Aperture's infrastructure without compromising security or stability.

- **Multi-Tenancy Requirement**: Multiple customers may use the same third-party filter, meaning filter execution must be isolated not just from Aperture's core but also from other tenants' data.

- **Language Runtime Flexibility**: First-party filters use Python with OpenCV, but third-party developers may prefer Node.js, Go, Rust, or even compiled languages like C++ for performance-critical image processing.

- **Versioning Complexity**: Filters evolve over time; customers may depend on specific versions, requiring support for concurrent versions and graceful deprecation without breaking existing workflows.

- **Billing Integration**: Revenue share model requires tracking filter usage per execution to calculate payouts to developers and charge customers, necessitating audit-grade metering.

- **Latency Budget**: Current synchronous processing has ~200ms P50 latency; marketplace filters should not degrade this significantly (target: <300ms P50) to maintain user experience.

- **Developer Experience**: To attract third-party developers, the onboarding process must be simple (ideally "write code, deploy, earn revenue" in <1 day) with clear documentation and testing tools.

---

### Important Technical Decisions

#### Decision 1: Isolation Strategy - Security Boundary Selection

**Problem**: Third-party code is untrusted and may be malicious (data exfiltration, resource abuse) or buggy (memory leaks, infinite loops). We must isolate it from Aperture's core system and other tenants without introducing excessive latency or cost. This decision is the most critical architectural choice because it constrains language support, deployment model, and operational complexity.

**Alternatives**:

1. **AWS Sub-Accounts with IAM Boundaries**: Deploy each third-party filter in a separate AWS sub-account with IAM policies preventing cross-account access; Lambda functions execute with scoped IAM roles.

2. **Containerized Sandboxes (gVisor/Firecracker)**: Run filter code in hardened containers with syscall filtering and network isolation, orchestrated by ECS/EKS.

3. **VM-based Isolation (Nitro Enclaves)**: Execute filters in dedicated EC2 microVMs with cryptographic attestation and no network access.

4. **Language-level Sandboxing (V8 isolates, WebAssembly)**: Compile filters to WASM or run in V8 isolates with resource quotas and API restrictions.

**Decision**: Phased approach starting with AWS Sub-Accounts (Phase 1), migrating to Containerized Sandboxes (Phase 2) when triggered by specific conditions.

**Rationale**:

**Phase 1 (MVP): AWS Sub-Accounts**

Start with sub-accounts because:
- **Known technology**: Team already operates multi-account AWS environments with IAM expertise; no new tools to learn
- **AWS-native security**: IAM boundaries, SCPs (Service Control Policies), and CloudTrail provide defense-in-depth without custom code
- **Language support**: Lambda supports Node.js, Python, Go, Rust natively; covers 90% of developer preferences at launch
- **Fast time-to-market**: 1 week implementation vs 4-6 weeks for container infrastructure
- **Cost at MVP scale**: $269/month for 100K filter executions (Lambda + inter-account data transfer)
- **Acceptable latency**: +75ms overhead (cross-account invocation + IAM validation) vs baseline

Limitations accepted:
- ❌ No support for C++, C, or arbitrary binaries (Lambda runtime restrictions)
- ❌ Higher latency than in-account execution (+75ms P50)
- ❌ AWS Lambda's 10GB memory limit may constrain memory-intensive filters

**Phase 2 Migration Triggers** (transition to containers when ANY trigger fires):
1. **Revenue threshold**: $10,000/month in marketplace revenue (justifies infrastructure investment)
2. **Language demand**: 3+ developers request C++/Rust/exotic language support
3. **Latency complaints**: P95 latency > 500ms causing customer churn
4. **Compliance requirement**: SOC2/HIPAA audit mandates VM-level isolation

**Phase 2: Containerized Sandboxes (Firecracker or gVisor)**

Transition to containers for:
- **Any language support**: Docker images allow C++, R, compiled binaries without runtime restrictions
- **Lower latency**: In-account execution with syscall filtering reduces overhead to +20ms vs baseline
- **Stronger isolation**: Kernel-level sandboxing prevents privilege escalation attacks that could bypass IAM
- **Resource control**: CPU/memory quotas enforced at kernel level, preventing noisy neighbor issues

Implementation: ECS Fargate with Firecracker microVMs, each filter version deployed as a Docker image, invoked via API Gateway → Lambda → ECS Task execution.

**Why NOT full VM isolation (Phase 3)?**
Nitro Enclaves provide cryptographic attestation and memory encryption but add cost ($50-100/month per enclave) and complexity (attestation infrastructure) not justified unless handling PII under HIPAA/GDPR with explicit regulatory requirements.

**Why NOT language-level sandboxing?**
WASM and V8 isolates have excellent performance (+5ms overhead) but severely limit capabilities:
- No native library access (OpenCV must be compiled to WASM, large bundle size)
- Limited system calls (can't spawn processes, restricted file I/O)
- Immature tooling (debugging WASM modules is painful)
- Not suitable for image processing workloads requiring native performance

This phased approach accepts higher initial latency (+75ms) and language limitations in exchange for 1-week time-to-market and leveraging existing team expertise. Clear migration triggers ensure we invest in container infrastructure only when business value justifies the cost and complexity.

---

#### Decision 2: Language Runtime Support Strategy

**Problem**: Third-party developers have diverse language preferences based on their expertise and performance requirements. Supporting too few languages limits marketplace adoption; supporting too many increases maintenance burden and infrastructure complexity.

**Alternatives**:

1. **Python-only**: Force all third-party filters to use Python (same as first-party), provide OpenCV/NumPy/Pillow libraries pre-installed.

2. **Multi-runtime Lambda**: Support Node.js, Python, Go, Rust via Lambda's native runtimes.

3. **Docker-based (any language)**: Developers provide Docker images; Aperture orchestrates container execution.

4. **WebAssembly compilation target**: All filters compile to WASM, execute in lightweight sandboxes.

**Decision**: Phase 1 = Multi-runtime Lambda (Node.js, Python, Go, Rust); Phase 2 = Docker-based (any language)

**Rationale**:

**Phase 1 rationale**:
Lambda's native runtimes cover 85%+ of developers while maintaining operational simplicity:
- **Python**: Image processing community standard (OpenCV, Pillow, scikit-image)
- **Node.js**: Web developers prefer JavaScript/TypeScript for API-heavy filters
- **Go/Rust**: Performance-focused developers need compiled languages for speed

This accepts excluding C++ developers (who want low-level pixel manipulation) in exchange for faster MVP launch. If demand materializes, Phase 2 container strategy enables C++/C/arbitrary binaries.

**Phase 2 rationale**:
Docker-based execution removes all language restrictions:
- Developers provide `Dockerfile` and Aperture builds/caches images
- Execution via ECS Fargate with resource limits (2 vCPU, 4GB RAM)
- No Lambda runtime constraints; can use GPU-accelerated libraries if needed

Python-only was rejected because it fragments the developer community and excludes Node.js developers (30%+ of potential marketplace contributors based on GitHub language stats). WASM was rejected due to immature image processing library support.

---

#### Decision 3: API Contract Design - Filter Interface Specification

**Problem**: We need a standard interface between Aperture's orchestration layer and third-party filters that is simple for developers to implement, supports diverse processing patterns, and enables future extensibility without breaking changes.

**Alternatives**:

1. **Function-as-a-Service contract**: Filters implement a single function `process(inputImageUrl, params) → outputImageUrl` that reads from S3, processes, and writes result to S3.

2. **HTTP API contract**: Filters expose an HTTP endpoint; Aperture POSTs image data, receives processed image in response body.

3. **Event-driven contract**: Filters subscribe to SNS topics; Aperture publishes events with image metadata, filters process and publish results to output topics.

4. **gRPC contract**: Strongly-typed protocol buffer interface with streaming support for large images.

**Decision**: Function-as-a-Service contract with standardized signature

**Rationale**:

Function interface provides the simplest developer experience:

```python
# Python example
def process(input_image_url: str, parameters: dict) -> str:
    """
    Downloads image from input_image_url, applies filter, uploads to S3.
    Returns: S3 URL of processed image
    """
    image = download_from_s3(input_image_url)
    processed = apply_filter(image, parameters)
    return upload_to_s3(processed)
```

**Advantages**:
- **Minimal boilerplate**: Developers write pure processing logic; no HTTP server, no event parsing
- **Language-agnostic**: Works identically in Python, Node.js, Go, Rust (each Lambda runtime supports function handlers)
- **S3 integration**: Leverages S3 for large binary data transfer instead of serializing images in payloads (avoids 6MB Lambda payload limit)
- **Pre-signed URLs**: Aperture generates time-limited S3 URLs for input/output, controlling data access without complex IAM policies
- **Testability**: Developers can test locally by providing S3 URLs from their own test buckets

**Parameter passing**: 
- `parameters` dict contains user-provided configuration (e.g., `{"threshold": 100, "radius": 5}`)
- Validated against JSON schema defined in filter manifest before invocation

HTTP API was rejected because:
- Requires developers to manage HTTP server lifecycle (routing, error handling)
- 6MB API Gateway payload limit requires chunking for large images
- Adds network hop (Aperture → Filter's ALB → Lambda)

Event-driven contract was rejected because:
- Adds complexity (SNS subscription management, message ordering issues)
- Harder to debug (async processing makes tracing failures difficult)

gRPC was rejected because:
- Requires protobuf schema management and versioning
- Limited language support in Lambda (no native Go/Rust gRPC runtimes)
- Overkill for simple request/response pattern

This accepts S3 dependency (filters must use AWS SDK) in exchange for eliminating payload size limits and providing a developer experience as simple as "download, process, upload."

---

#### Decision 4: Versioning and Deployment Model

**Problem**: Filters evolve over time (bug fixes, new features), but customers may depend on specific versions in production workflows. We need a versioning strategy that enables safe updates, supports concurrent versions, and provides graceful deprecation without breaking existing pipelines.

**Alternatives**:

1. **Semantic versioning with immutable deployments**: Each filter version (e.g., `blur@1.2.3`) is deployed as a separate Lambda function; customers pin to specific versions.

2. **Git branch-based versioning**: `latest`, `stable`, `v1`, `v2` aliases that point to Lambda function versions; customers choose stability vs features.

3. **Automatic updates with rollback**: All customers use `latest`; breaking changes trigger automatic rollback if error rate spikes.

4. **Customer-controlled updates**: Customers explicitly upgrade in UI; old versions run indefinitely until customer migrates.

**Decision**: Semantic versioning with immutable deployments + deprecation timeline

**Rationale**:

Semantic versioning provides predictability and control:

**Deployment model**:
- Each `major.minor.patch` version is a separate Lambda function (e.g., `filter-blur-v1-2-3`)
- Filters specify version constraints in pipeline JSON: `{"filter": "blur@^1.2.0"}` (SemVer notation)
- Aperture resolves to latest compatible version at pipeline execution time

**Version lifecycle**:
1. **Active**: Latest version, receives updates, default for new pipelines
2. **Maintenance**: Previous minor version, receives security patches only (6-month window)
3. **Deprecated**: Marked EOL, warning shown in UI, still executable (6-month sunset period)
4. **Archived**: Read-only, no longer executable, replaced with error message

**Breaking change handling**:
- Major version bumps (e.g., `1.x.x` → `2.0.0`) require customer opt-in
- Customers see "New version available: blur@2.0.0 with 30% faster processing" in UI
- Old major versions enter 12-month deprecation timeline

**Migration support**:
- Aperture provides `POST /filters/{id}/test-upgrade` endpoint that executes pipeline with candidate version against test images
- Diff report shows output differences before production upgrade

Git branch-based versioning was rejected because "latest" is too unpredictable (customers can't reproduce results if filter updates silently). Automatic updates were rejected because they violate customer expectations of deterministic processing (same input → same output).

This accepts maintenance burden of supporting 2-3 concurrent versions per filter in exchange for providing customers with stable, reproducible pipelines that don't break unexpectedly.

---

#### Decision 5: Billing Integration and Metering Architecture

**Problem**: Revenue share model requires tracking every filter execution to calculate developer payouts (e.g., 70% to developer, 30% to Aperture) and customer charges. Metering must be accurate (audit-grade), tamper-proof, and enable complex pricing models (per-execution, per-minute, tiered pricing).

**Alternatives**:

1. **CloudWatch Logs + Lambda insights**: Parse Lambda execution logs to count invocations, calculate costs from duration/memory metrics.

2. **DynamoDB metering table**: Lambda writes execution record (filter ID, customer ID, duration, timestamp) to DynamoDB on each invocation; batch process for billing.

3. **AWS Cost and Usage Reports**: Tag Lambda functions with filter/customer metadata, use CUR for billing data.

4. **Third-party metering service**: Integrate with Stripe Billing or Chargebee for usage-based pricing.

**Decision**: DynamoDB metering table + AWS Cost and Usage Reports for reconciliation

**Rationale**:

**Primary metering (DynamoDB)**:
- Lambda writes execution record to DynamoDB table on completion:
  ```json
  {
    "execution_id": "uuid",
    "filter_id": "blur@1.2.3",
    "developer_id": "dev_123",
    "customer_id": "org_456",
    "timestamp": "2026-06-09T10:30:00Z",
    "duration_ms": 1250,
    "memory_mb": 512,
    "status": "success",
    "input_size_bytes": 4500000,
    "output_size_bytes": 4200000
  }
  ```
- Daily batch job aggregates usage: `SUM(executions) GROUP BY filter_id, customer_id`
- Output: CSV report for each developer with execution counts and revenue calculations

**Advantages**:
- **Audit trail**: Every execution is recorded with tamper-proof timestamp (DynamoDB streams can archive to S3 Glacier)
- **Real-time visibility**: Developers see usage dashboard updated hourly (query DynamoDB GSI)
- **Flexible pricing**: Can implement per-execution, per-minute, tiered (first 1000 executions free, then $0.01 each), or custom pricing models
- **Low latency**: DynamoDB write adds <10ms to filter execution time

**Secondary reconciliation (AWS CUR)**:
- Lambda functions tagged with `filter:blur` and `customer:org_456`
- Monthly CUR report shows actual AWS costs per tag dimension
- Reconciliation job compares DynamoDB metering totals vs CUR actuals; alerts if >5% variance (indicates metering bug or fraud)

CloudWatch Logs parsing was rejected because:
- Logs can be disabled or sampled, making metering unreliable
- No atomic writes (logs may be delayed or dropped)
- Parsing unstructured logs is brittle and error-prone

AWS CUR alone was rejected because:
- CUR reports are delayed (24-48 hours), too slow for real-time developer dashboards
- Aggregated data lacks execution-level granularity for fraud detection

Third-party metering service was rejected because:
- Adds external dependency and latency (HTTP call to Stripe on each execution)
- Monthly subscription cost ($200-500/month for Chargebee)
- Vendor lock-in for core business logic

**Fraud prevention**:
- DynamoDB write is inside Lambda transaction; if write fails, execution is marked failed and customer isn't charged
- Developers cannot directly write to metering table (IAM policies restrict to Aperture's execution role)
- Anomaly detection: Alert if developer's filter has >3x usage spike in 1 hour (potential abuse or bug)

This accepts 10ms latency overhead for metering writes in exchange for audit-grade accuracy, real-time visibility, and pricing model flexibility essential for a marketplace business model.

---

## Summary

**Scenario A** prioritizes simplicity and cost-effectiveness for low-volume batch processing through image-as-unit processing with SQS+Lambda orchestration, accepting full-pipeline retries in exchange for eliminating checkpointing complexity.

**Scenario B** takes a phased approach to marketplace isolation, starting with AWS sub-accounts for fast time-to-market, with clear migration triggers to containerized sandboxes when business scale justifies infrastructure investment. Semantic versioning and DynamoDB-based metering provide the foundation for a sustainable marketplace business model.

Both solutions optimize for operational simplicity and incremental evolution over premature optimization, aligning with Aperture's post-MVP stage and team capabilities.
