# Exact Prompts to Reproduce Aperture Architecture Assessment

## Overview
These prompts will guide a fresh Claude Code instance to produce a document matching `Aperture_Architecture_Assessment_PRODUCTION.md`. Use these prompts sequentially in a new conversation.

---

## PROMPT 1: Context Loading

```
I need you to help me create a production-ready architecture assessment document. First, read and understand these context files:

1. /Users/skhatry/Desktop/Claude Code Desktop/Shone jain's problem statement/CONTEXT_RESTORATION.md
2. /Users/skhatry/Desktop/Claude Code Desktop/Shone jain's problem statement/Aperture_Architecture_FINAL_INTEGRATED.md
3. /Users/skhatry/Desktop/Claude Code Desktop/Shone jain's problem statement/Real Work Assignment.pdf
4. /Users/skhatry/Desktop/Claude Code Desktop/Shone jain's problem statement/Architecture - V1 - Instructions.pdf

After reading these files, confirm you understand:
- The Aperture baseline architecture (post-MVP, ~1,000 organizations, synchronous processing)
- The two scenarios: Scenario A (Bulk Processing Pipeline) and Scenario B (Third-Party Filter Marketplace)
- The required document format from the PDF files
- The previous architectural decisions and cost analysis already completed
```

**Expected Response**: Claude confirms understanding and summarizes the key points.

---

## PROMPT 2: Document Structure Requirements

```
Now I need you to create a production-ready architecture assessment document following this EXACT format from the submission template:

**Document Structure:**
- Title: "Aperture Architecture Assessment"
- Two main sections: "Scenario A: Bulk Processing Pipeline" and "Scenario B: Third-Party Filter Marketplace"

**Each Scenario Must Have:**

1. **Important Facts** (bullet list)
   - Key constraints, limitations, and technical context
   - Only facts that CHANGE what you decide (not obvious information)
   - Include: current system limitations, scale requirements, cost sensitivities, existing infrastructure

2. **Important Technical Decisions** (5-6 decisions per scenario)
   Each decision must follow this structure:
   - **Decision Title**: Clear, specific (e.g., "Processing Model - Image-as-Unit vs Step-as-Unit")
   - **Problem**: Why is this decision important? What challenge does it address?
   - **Alternatives**: 2-4 options you evaluated (with brief descriptions)
   - **Decision**: What you decided (clear, unambiguous choice)
   - **Rationale**: Why you chose this over alternatives (include quantified tradeoffs)

**Key Requirements:**
- Limit to 5 pages per scenario maximum
- Focus on IMPORTANT decisions only (core to system function, shapes architecture, meaningful tradeoffs)
- Technical considerations (not cost/business alone)
- Show real-world tradeoffs using "I accept X in exchange for Y" pattern
- Include specific numbers (latency, cost, LOC) where relevant
- Consider: Simplicity, Operational reality, Incrementalism (don't rebuild everything)

Confirm you understand these requirements before we proceed to content generation.
```

**Expected Response**: Claude confirms understanding of format requirements.

---

## PROMPT 3: Scenario A - Important Facts

```
Generate the "Important Facts" section for Scenario A: Bulk Processing Pipeline.

Context from assignment:
- Enterprise customer wants multi-step filter pipeline on hundreds of photos
- Current system: processes one image with one filter synchronously, 4.5MB limit, 30-second timeout
- Consider: upload mechanism, long-running processing, pipeline modeling, failure handling

Use the insights from CONTEXT_RESTORATION.md about:
- Low volume: 30 batches/month, ~5 images each
- 4 sequential OpenCV steps taking ~20 seconds total
- AWS Lambda constraints (15-min max, 10GB memory)
- Cost sensitivity at low volumes
- Team's existing AWS serverless expertise

Generate 6-8 facts that are IMPORTANT (knowing them changes decisions).
```

**Expected Response**: Claude generates Important Facts bullet list for Scenario A.

---

## PROMPT 4: Scenario A - Decision 1 (Processing Model)

```
Generate Decision 1 for Scenario A: "Processing Model - Image-as-Unit vs Step-as-Unit"

This is the MOST CRITICAL decision for Scenario A. Use the following guidance:

**Problem**: Whether to process entire image through all pipeline steps in one execution, or checkpoint between steps.

**Alternatives** to evaluate:
1. Image-as-unit: Single Lambda processes all 4 steps, retry entire pipeline on failure
2. Step-as-unit: Each step is separate Lambda invocation, checkpoint intermediate results in S3/DynamoDB
3. Hybrid: Batch multiple steps together (e.g., steps 1-2, then 3-4)

**Decision**: Choose image-as-unit processing

**Rationale**: Use insights from CONTEXT_RESTORATION.md showing:
- Step-as-unit saves only $0.40/year in wasted compute
- But adds DynamoDB checkpointing cost ($16.80/month vs $3.44/month total)
- Introduces 3 additional failure modes
- Adds ~200 lines of orchestration code
- For 4-step pipeline taking 20 seconds, full retry on rare failures is simpler

Use the "I accept X in exchange for Y" pattern to articulate the tradeoff clearly.
```

**Expected Response**: Claude generates complete Decision 1 with all four sections.

---

## PROMPT 5: Scenario A - Decision 2 (Orchestration)

```
Generate Decision 2 for Scenario A: "Orchestration Technology - Queue Selection"

**Problem**: Need to coordinate async batch processing with hundreds of images, retries, DLQ, parallel execution.

**Alternatives** to evaluate:
1. AWS SQS + Lambda (queue-based, event-driven, pay-per-message)
2. DynamoDB polling pattern (store queue in DynamoDB, Lambda polls for work)
3. Apache Kafka on MSK (durable streaming, ordering guarantees)
4. AWS Step Functions (workflow orchestration, visual state machines)

**Decision**: Choose AWS SQS + Lambda

**Rationale**: Include quantified comparison:
- SQS: $0.24/month for 150 messages
- DynamoDB polling: $16.80/month
- Kafka: $360+/month for cluster
- Step Functions: $25/month + YAML complexity

Emphasize: native Lambda integration, built-in reliability, zero ops overhead, team familiarity.
Tradeoff: Accept eventual consistency and lack of ordering (irrelevant for parallel batches) for 5-70x cost reduction.
```

**Expected Response**: Claude generates complete Decision 2.

---

## PROMPT 6: Scenario A - Decision 3 (Upload Mechanism)

```
Generate Decision 3 for Scenario A: "Upload Mechanism - Large File Handling"

**Problem**: Users upload hundreds of large images (>4.5MB), but API Gateway has 10MB limit and timeouts.

**Alternatives**:
1. S3 pre-signed URLs (client gets URLs from API Gateway, uploads directly to S3)
2. Multipart upload via API Gateway (split files into chunks, upload through Gateway)
3. CloudFront signed URLs with S3 origin (CDN for geographically distributed uploads)

**Decision**: Choose S3 pre-signed URLs

**Rationale**:
- Removes API Gateway from data path (eliminates 10MB limit)
- Direct S3 upload at full bandwidth
- Simple 3-step flow: get URLs → upload → trigger processing
- Security: URLs expire after 1 hour, scoped to specific S3 paths
- Cost: Free (no charge for generating pre-signed URLs)

Tradeoff: Accept 2-step upload process for eliminating payload limits and leveraging S3's upload infrastructure.
```

**Expected Response**: Claude generates complete Decision 3.

---

## PROMPT 7: Scenario A - Remaining Decisions

```
Generate the remaining decisions for Scenario A:

**Decision 4: Failure Handling Strategy**
- Problem: Processing can fail at multiple points (upload, queue, Lambda, S3)
- Alternatives: Lambda retry + DLQ, Circuit breaker with backoff, Saga pattern with compensating transactions
- Decision: Lambda retry + DLQ pattern (AWS-native reliability)
- Rationale: 3 automatic retries, DLQ for failed messages, CloudWatch visibility. At 30 batches/month with 99%+ Lambda reliability, expect <1 DLQ message/month. Circuit breakers and sagas are over-engineered.

**Decision 5: Pipeline Definition Model**
- Problem: How users define multi-step pipelines (edge detection → blur → sharpen)
- Alternatives: JSON pipeline spec, DAG-based workflow, Code-as-configuration
- Decision: JSON pipeline specification with linear execution
- Rationale: Simple validation, no new DSL to learn, 20 lines of execution code, clear debuggability. DAG is premature (OpenCV steps are sequential). Code-as-config introduces security risks.

Generate both decisions in full format (Problem, Alternatives, Decision, Rationale).
```

**Expected Response**: Claude generates Decisions 4 and 5.

---

## PROMPT 8: Scenario B - Important Facts

```
Generate the "Important Facts" section for Scenario B: Third-Party Filter Marketplace.

Context from assignment:
- Third-party developers create custom filters, publish to marketplace
- Aperture customers purchase and use these filters
- Consider: filter submission/deployment, isolation, API contract, versioning, billing/revenue share

Important facts should cover:
- Current state (post-MVP, 1,000 orgs, single AWS account)
- Untrusted code execution security concerns
- Multi-tenancy requirements
- Language runtime flexibility (beyond Python)
- Versioning complexity (concurrent versions, deprecation)
- Billing integration (revenue share tracking)
- Latency budget (~200ms P50 current, <300ms target)
- Developer experience expectations (<1 day onboarding)

Generate 7-9 facts.
```

**Expected Response**: Claude generates Important Facts for Scenario B.

---

## PROMPT 9: Scenario B - Decision 1 (Isolation Strategy)

```
Generate Decision 1 for Scenario B: "Isolation Strategy - Security Boundary Selection"

This is THE MOST CRITICAL decision for Scenario B. It's a PHASED APPROACH.

**Problem**: Untrusted third-party code (potentially malicious or buggy) must be isolated from core system and other tenants without excessive latency/cost.

**Alternatives**:
1. AWS Sub-Accounts with IAM Boundaries (each filter in separate sub-account, scoped IAM roles)
2. Containerized Sandboxes (gVisor/Firecracker with syscall filtering, ECS/EKS)
3. VM-based Isolation (Nitro Enclaves with cryptographic attestation)
4. Language-level Sandboxing (V8 isolates, WebAssembly)

**Decision**: PHASED APPROACH
- Phase 1 (MVP): AWS Sub-Accounts
- Phase 2: Containerized Sandboxes (when triggered)

**Rationale for Phase 1**:
- Known technology (team has IAM expertise)
- Fast time-to-market (1 week vs 4-6 weeks for containers)
- Native Lambda support (Node.js, Python, Go, Rust)
- Cost: $269/month @ 100K executions
- Acceptable latency: +75ms overhead

**Limitations accepted**:
- No C++/compiled binary support
- Higher latency than in-account
- 10GB Lambda memory limit

**Phase 2 Migration Triggers** (transition when ANY fires):
1. $10K/month marketplace revenue
2. 3+ developers request C++/exotic language support
3. P95 latency >500ms causing churn
4. SOC2/HIPAA compliance requirement

**Phase 2 Benefits**:
- Any language support (Docker images)
- Lower latency (+20ms vs +75ms)
- Stronger kernel-level isolation
- CPU/memory quotas at kernel level

Include why NOT full VM isolation (cost $50-100/month per enclave, only justified for PII/HIPAA).
Include why NOT WASM (limited native library access, immature tooling, not suitable for image processing).

Use "I accept X in exchange for Y" pattern for tradeoffs.
```

**Expected Response**: Claude generates complete Decision 1 with phased approach.

---

## PROMPT 10: Scenario B - Decision 2 (Language Runtimes)

```
Generate Decision 2 for Scenario B: "Language Runtime Support Strategy"

**Problem**: Developers have diverse language preferences; too few limits adoption, too many increases maintenance burden.

**Alternatives**:
1. Python-only (force all filters to use Python like first-party)
2. Multi-runtime Lambda (Node.js, Python, Go, Rust via native runtimes)
3. Docker-based (developers provide Docker images, any language)
4. WebAssembly compilation target (all filters compile to WASM)

**Decision**: Phase 1 = Multi-runtime Lambda; Phase 2 = Docker-based

**Rationale for Phase 1**:
- Lambda runtimes cover 85%+ of developers
- Python: image processing standard (OpenCV, Pillow)
- Node.js: web developers prefer JS/TypeScript
- Go/Rust: performance-focused developers
- Accept: excluding C++ developers initially for faster MVP

**Rationale for Phase 2**:
- Docker removes all language restrictions
- Developers provide Dockerfile, Aperture builds/caches
- ECS Fargate execution with resource limits (2 vCPU, 4GB RAM)
- Enables GPU-accelerated libraries if needed

Why rejected: Python-only fragments community; WASM has immature image processing library support.
```

**Expected Response**: Claude generates complete Decision 2.

---

## PROMPT 11: Scenario B - Decision 3 (API Contract)

```
Generate Decision 3 for Scenario B: "API Contract Design - Filter Interface Specification"

**Problem**: Need standard interface between Aperture orchestration and third-party filters that's simple to implement, supports diverse patterns, enables extensibility.

**Alternatives**:
1. Function-as-a-Service contract: `process(inputImageUrl, params) → outputImageUrl`
2. HTTP API contract: filters expose endpoint, Aperture POSTs image data
3. Event-driven contract: filters subscribe to SNS topics
4. gRPC contract: protocol buffer interface with streaming

**Decision**: Function-as-a-Service contract

**Rationale**:
Include Python code example:
```python
def process(input_image_url: str, parameters: dict) -> str:
    """Download from S3, apply filter, upload result"""
    image = download_from_s3(input_image_url)
    processed = apply_filter(image, parameters)
    return upload_to_s3(processed)
```

Advantages:
- Minimal boilerplate (no HTTP server, no event parsing)
- Language-agnostic (works in Python, Node.js, Go, Rust)
- S3 integration avoids 6MB Lambda payload limit
- Pre-signed URLs for time-limited access
- Easy local testing

Why rejected:
- HTTP API: requires server management, 6MB Gateway limit, extra network hop
- Event-driven: SNS complexity, async debugging difficulty
- gRPC: protobuf versioning overhead, limited Lambda support

Tradeoff: Accept S3 dependency (must use AWS SDK) for eliminating payload limits and simple developer experience.
```

**Expected Response**: Claude generates complete Decision 3 with code example.

---

## PROMPT 12: Scenario B - Remaining Decisions

```
Generate the final two decisions for Scenario B:

**Decision 4: Versioning and Deployment Model**
- Problem: Filters evolve (bug fixes, features), but customers depend on specific versions in production workflows
- Alternatives: Semantic versioning with immutable deployments, Git branch-based versioning, Automatic updates with rollback, Customer-controlled updates
- Decision: Semantic versioning with immutable deployments + deprecation timeline
- Rationale: 
  * Each major.minor.patch = separate Lambda (e.g., `filter-blur-v1-2-3`)
  * Customers pin versions: `{"filter": "blur@^1.2.0"}`
  * Version lifecycle: Active → Maintenance (6mo) → Deprecated (6mo) → Archived
  * Major version bumps require customer opt-in
  * Migration support: `/filters/{id}/test-upgrade` endpoint for testing
  * Rejected: "latest" too unpredictable, automatic updates break reproducibility
  * Tradeoff: Accept maintenance of 2-3 concurrent versions for stable, reproducible pipelines

**Decision 5: Billing Integration and Metering Architecture**
- Problem: Revenue share requires tracking every filter execution for developer payouts and customer charges (audit-grade accuracy)
- Alternatives: CloudWatch Logs + Lambda insights, DynamoDB metering table, AWS Cost and Usage Reports, Third-party metering service (Stripe/Chargebee)
- Decision: DynamoDB metering table + AWS CUR for reconciliation
- Rationale:
  * Primary: Lambda writes execution record to DynamoDB on completion
  * Include JSON example of metering record (execution_id, filter_id, developer_id, customer_id, timestamp, duration_ms, memory_mb, status, input_size_bytes, output_size_bytes)
  * Daily batch job aggregates usage
  * Audit trail with DynamoDB streams to S3 Glacier
  * Real-time developer dashboards (query DynamoDB GSI)
  * Flexible pricing models (per-execution, per-minute, tiered)
  * Low latency: <10ms DynamoDB write overhead
  * Secondary: AWS CUR for reconciliation (compare DynamoDB vs actual AWS costs, alert if >5% variance)
  * Fraud prevention: DynamoDB write in Lambda transaction, IAM restrictions, anomaly detection
  * Rejected: CloudWatch unreliable (logs can be disabled), CUR alone too slow (24-48hr delay), third-party adds dependency/cost
  * Tradeoff: Accept 10ms latency overhead for audit-grade accuracy and real-time visibility

Generate both decisions in full format.
```

**Expected Response**: Claude generates Decisions 4 and 5.

---

## PROMPT 13: Final Assembly and Summary

```
Now assemble the complete document with this structure:

1. Title: "# Aperture Architecture Assessment"

2. ## Scenario A: Bulk Processing Pipeline
   - ### Important Facts (list of 6-8 facts)
   - ### Important Technical Decisions
     - #### Decision 1: Processing Model - Image-as-Unit vs Step-as-Unit
     - #### Decision 2: Orchestration Technology - Queue Selection
     - #### Decision 3: Upload Mechanism - Large File Handling
     - #### Decision 4: Failure Handling Strategy
     - #### Decision 5: Pipeline Definition Model

3. Horizontal rule: ---

4. ## Scenario B: Third-Party Filter Marketplace
   - ### Important Facts (list of 7-9 facts)
   - ### Important Technical Decisions
     - #### Decision 1: Isolation Strategy - Security Boundary Selection
     - #### Decision 2: Language Runtime Support Strategy
     - #### Decision 3: API Contract Design - Filter Interface Specification
     - #### Decision 4: Versioning and Deployment Model
     - #### Decision 5: Billing Integration and Metering Architecture

5. ## Summary
   Write 2-3 paragraphs summarizing:
   - Scenario A: prioritizes simplicity and cost-effectiveness for low-volume batch processing
   - Scenario B: phased approach to marketplace isolation with clear migration triggers
   - Both solutions optimize for operational simplicity and incremental evolution over premature optimization

Save this to: /Users/skhatry/Desktop/Claude Code Desktop/Shone jain's problem statement/Aperture_Architecture_Assessment_REPRODUCED.md

Confirm when complete.
```

**Expected Response**: Claude assembles and saves the complete document.

---

## Verification Prompt (Optional)

```
Compare the generated document with the reference document at:
/Users/skhatry/Desktop/Claude Code Desktop/Shone jain's problem statement/Aperture_Architecture_Assessment_PRODUCTION.md

Check for:
1. Structural match (same sections, same decision titles)
2. Content quality (quantified tradeoffs, "I accept X for Y" pattern)
3. Format compliance (Problem/Alternatives/Decision/Rationale structure)
4. Length (approximately 5 pages per scenario)

Report any significant differences.
```

---

## Notes for Successful Reproduction

1. **Use prompts sequentially**: Each prompt builds on previous responses
2. **Context is critical**: Prompt 1 loads all necessary background
3. **Guidance matters**: Prompts 4-12 provide specific alternatives and decisions to guide Claude
4. **Quantification**: Prompts emphasize numbers (cost, latency, LOC) for credibility
5. **Phased approach**: Scenario B's Decision 1 is explicitly phased with clear triggers
6. **Tradeoff pattern**: "I accept X in exchange for Y" is repeatedly emphasized

## Expected Outcome

A document that:
- Matches the structure and format of the submission template exactly
- Contains 5 important decisions per scenario with full Problem/Alternatives/Decision/Rationale structure
- Includes quantified tradeoffs with specific numbers
- Shows phased approach thinking (especially Scenario B isolation strategy)
- Demonstrates operational simplicity and incrementalism philosophy
- Is production-ready for submission
