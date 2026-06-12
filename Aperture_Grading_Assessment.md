# Grading Assessment: Aperture Architecture Assignment

**Student Submission:** Aperture_Submission_Revised.md  
**Assessment Date:** June 10, 2026  
**Evaluator:** Technical Architecture Review

---

## Overall Grade: **Star 3 - Platform-boundary Proficiency** ✓ ACHIEVED

This submission demonstrates exceptional platform-level architectural thinking with comprehensive consideration of external-facing boundaries, contracts, versioning strategies, operational concerns, and the dependencies that customers and third-party developers have on platform stability.

---

## Detailed Analysis by Proficiency Level

### **Star 1: Feature-level** — EXCEEDS ✓✓✓

**Criteria:** "Able to reason about bounded feature changes. Identifies obvious constraints and proposes feasible solutions. May struggle with platform-level thinking or provide shallow answers for external boundary decisions."

**Evidence:**
- ✅ Clearly identifies the 4.5MB/30s platform constraints and traces them to root causes (lines 11-13)
- ✅ Proposes multiple feasible alternatives with clear rationale (e.g., presigned URLs vs multipart upload)
- ✅ Recognizes when constraints are platform ceilings vs configuration (line 11)
- ✅ Solves the immediate feature requirements (bulk upload, async processing)

**Assessment:** Far exceeds this level. The submission doesn't just solve the feature—it architects a platform.

---

### **Star 2: Team-pattern** — EXCEEDS ✓✓✓

**Criteria:** "Able to reason about system-internal patterns that others would follow. Shows clear trade-off analysis and awareness of operational concerns. Meaningful attempt at platform thinking with some gaps."

**Evidence:**

**Trade-off Analysis:**
- ✅ Extensive alternatives evaluation for every decision (SQS vs DynamoDB-as-queue, image-as-unit vs step-as-unit, sandbox alternatives)
- ✅ Explicit "Tradeoff accepted" sections explaining what's sacrificed and why
- ✅ Rejection rationales that show understanding (e.g., "Saga patterns rejected because no distributed transaction to coordinate")

**Operational Awareness:**
- ✅ Structured logging with correlation IDs for end-to-end tracing (line 44)
- ✅ CloudWatch alarms on actionable metrics (queue depth, DLQ depth, age-of-oldest-message)
- ✅ DLQ as debugging surface with inspect → fix → replay workflow (line 70)
- ✅ Per-org concurrency limits for noisy-neighbor isolation (line 70)
- ✅ Idempotent workers and duplicate-submission handling (line 44)
- ✅ Graduation triggers explicitly stated (when to move Lambda → Fargate, line 57-58)

**Patterns Others Would Follow:**
- ✅ Declarative JSON pipeline specification
- ✅ Per-image failure isolation model
- ✅ Pure-transform contract for extensibility
- ✅ Trusted-runtime metering pattern

**Assessment:** Strong team-level reasoning, but the submission demonstrates far more sophisticated platform-boundary thinking.

---

### **Star 3: Platform-boundary** — ACHIEVES ✓✓✓✓

**Criteria:** "Able to reason about external-facing decisions where other teams or customers depend on the design. Deep thinking about API contracts, versioning, backward compatibility, security isolation, and developer experience."

This is where the submission truly excels. Below is comprehensive evidence across all platform-boundary dimensions:

#### **1. API Contracts & External-Facing Stability**

**HTTP API Versioning (Decision 6):**
- ✅ URL-path versioning strategy (`/v1/jobs`, `/v2/jobs`) with explicit evolution path
- ✅ Backward-compatible vs breaking change distinction (additive within version, breaking requires new version)
- ✅ **12-month minimum sunset window** for deprecated versions to accommodate enterprise release cycles
- ✅ Version-support lifecycle (Current → Maintenance → Deprecated → Retired) matching filter lifecycle
- ✅ Per-version API Gateway stages enabling independent rollout/rollback
- ✅ Usage metrics guide sunset decisions (retire when <5% traffic)
- ✅ Recognition that presigned-URL flow changes would be v2-breaking

**Customer-Facing Contracts (Platform Boundary Summary):**
- ✅ Explicit enumeration of what customers depend on (status semantics, quota limits, idempotency guarantees)
- ✅ Commitment that terminal job states are final (completed never transitions to failed)
- ✅ Contractual elements of presigned-URL flow (TTL, CORS, key structure)
- ✅ Rate limits never lowered without 90-day notice
- ✅ 24-hour idempotency window

#### **2. Versioning & Backward Compatibility**

**Filter Versioning (Decision 4, enhanced):**
- ✅ Immutable semantic versioning (`blur@1.2.3` never changes)
- ✅ **Separate host-contract versioning** from filter versioning—critical insight that platform and user artifacts evolve independently
- ✅ Lifecycle with grace periods (Active → Maintenance → Deprecated → Archived)
- ✅ **Customer migration flows** with notification ladder (T-90, T-30, T-7, T-0)
- ✅ Emergency kill-switch bypass for security incidents
- ✅ API response header signaling deprecation (`X-Aperture-Filter-Deprecated`)
- ✅ One-click migration tool that validates schema backward-compatibility before auto-migration
- ✅ Deprecated versions remain runnable until sunset (no forced fire-drills)

**Manifest & Build Contract (Platform Boundary Summary):**
- ✅ Manifest schema versioned independently with build-time validation
- ✅ Host-contract v1/v2 overlap period (6 months) before retirement
- ✅ Immutable builds—base image pinned per filter version
- ✅ Build logs retained 90 days with actionable error messages

#### **3. Security Isolation & Trust Boundaries** (Exceptionally Deep)

**Sandbox as Security Boundary (Decision 1):**
- ✅ **Critical distinction:** IAM is authorization boundary, NOT code-execution boundary—"does nothing to stop exfiltration over default egress" (lines 103-105)
- ✅ "The sandbox is the security boundary; code review is only defense-in-depth" (line 112)
- ✅ Network egress blocking at network layer—code physically cannot open sockets
- ✅ Per-invocation ephemeral environments with no persistence
- ✅ Scoped presigned-S3 URLs (short-TTL, single-object GET/PUT, no standing credentials)
- ✅ Defense-in-depth: "even if sandbox is escaped, no-egress + no-credentials + ephemeral host means cannot reach other tenants"
- ✅ Explicit rejection of "trust developer's hosted endpoint" on privacy grounds
- ✅ Supply-chain security via controlled base image (platform builds from hardened base, not arbitrary developer images)

**Narrow Contract (Decision 2):**
- ✅ Pure-transform with no ambient authority (no network, no tenant identity, no AWS SDK access)
- ✅ Runtime (trusted side) handles all S3 I/O; filter sees only bytes
- ✅ Output validated on trusted side before acceptance
- ✅ Withholding tenant identity prevents leaking customer data to developers

**Multi-Tenancy Isolation:**
- ✅ Per-org key prefixes (`org/{orgId}/uploads/{imageId}`)
- ✅ Presigned-URL scope enforcement (exactly one object)
- ✅ No cross-org data access possible by design

#### **4. Developer Experience & Marketplace Contract**

**Third-Party Developer Dependencies (Platform Boundary Summary):**
- ✅ Execution contract versioned independently (host-contract v1, v2)
- ✅ 6-month overlap when introducing new host-contract version
- ✅ Manifest schema with backward-compatible evolution
- ✅ 90-day minimum deprecation notice (except security emergencies)
- ✅ Daily usage reports for developer reconciliation
- ✅ Build logs with actionable errors

**Language Support (Decision 3):**
- ✅ Any language via sandbox (Python, Node, Go, Rust, C/C++)
- ✅ Rationale: developer friction reduction drives marketplace adoption
- ✅ WASM held as future direction when isolation/density outweighs native library maturity

**JSON-Schema for Params (Decision 2):**
- ✅ Validate before invocation (fast rejection of bad input)
- ✅ Auto-render marketplace config UI from schema
- ✅ Enables automated schema compatibility checks during migration

#### **5. Operational Accountability & Auditability**

**Trusted-Runtime Metering (Decision 5):**
- ✅ Core insight: "untrusted code cannot report its own usage"—metering must originate inside trust boundary
- ✅ Append-only store (audit-grade, dispute resolution via immutable log)
- ✅ Asynchronous aggregation (eventual consistency accepted to keep off hot path)
- ✅ Idempotent keying on terminal success—handles at-least-once retries correctly
- ✅ Entitlement-gated invocation (check before running code)
- ✅ Same metering rail for both first-party (Scenario A) and third-party (Scenario B)

**Per-Invocation Structured Records (Decision 1):**
- ✅ Every sandbox invocation emits: filter id+version, org, input key, resource usage, exit status
- ✅ Simultaneously: debugging surface, kill-switch signal, anomaly detection input

**Internal Team Dependencies (Platform Boundary Summary):**
- ✅ Metering events schema versioned with dual-writes during migration
- ✅ Correlation IDs propagated across Lambda/SQS/S3 for incident response
- ✅ CloudWatch metrics stable (6-month overlap for deprecated metrics)
- ✅ Kill-switch API audited to separate log

#### **6. Rate Limiting, Quotas & Platform Protection** (NEW: Decision 7)

- ✅ Tiered per-org quotas (requests/sec, jobs/hour, images/job, storage)
- ✅ Enforced at API Gateway authorizer (before processing, no wasted writes)
- ✅ 429 Too Many Requests with Retry-After header
- ✅ Customer quota dashboard showing usage against limits
- ✅ Burst allowance (2× sustained rate for 60s) for legitimate spikes
- ✅ **Blast-radius containment**: one tenant's spike cannot exhaust platform capacity
- ✅ Quotas are revenue lever (upsell to Pro) AND operational protection
- ✅ Internal tools count against dedicated org with high but finite quotas (no bypass)

**Platform Protection Rationale:**
- ✅ "Quotas are the mechanism that makes multi-tenancy safe"
- ✅ Recognition that even internal use must go through same API to match documented behavior

#### **7. Multi-Region & Disaster Recovery** (NEW: Decision 8)

- ✅ Explicit choice: single-region multi-AZ for v1, with active-passive as graduation target
- ✅ Rationale: over-engineering DR before revenue/SLAs justify it wastes capacity
- ✅ **Graduation trigger:** when contract SLAs (99.95% uptime = 22 min/month downtime) make 4-hour regional outage unacceptable
- ✅ Active-passive design: S3 CRR, DynamoDB global tables, Lambda in secondary region, Route 53 health-check failover
- ✅ Presigned URLs region-scoped—failover explanation for in-flight jobs
- ✅ V1 runbook documented (Route 53 cutover, DDB restore, Lambda redeploy, customer notification)
- ✅ **Customer-visible contract:** API's SLA states regional scope and DR RTO/RPO—setting expectations

**Deep Trade-off Reasoning:**
- ✅ "Cost of downtime vs cost to build" as decision framework
- ✅ Avoiding distributed multi-region writes until necessary (consistency/coordination complexity)
- ✅ Post-mortem-driven graduation (learn from real incident vs hypothetical)

#### **8. Evolution Patterns (Platform Boundary Summary)**

**Comprehensive "Evolution Without Breaking" section:**
- ✅ Versioning by resource (API, host-contract, manifest schema evolve independently)
- ✅ Additive-only within version (new optional fields safe, required fields force bump)
- ✅ Dual-write/read during migrations (e.g., `orgId` → `tenantId` transition)
- ✅ Graceful degradation (unknown enum values passed through, not rejected)
- ✅ Explicit sunset timelines (customers plan, don't react)
- ✅ Immutability where correctness demands it (filters, metering, processed images)
- ✅ Recognition: "eliminates 'we changed it and didn't realize who depended on it' incidents"

**Profound Closing Insight:**
> "This platform-boundary thinking is the difference between an internal tool (where you can SSH in and fix state) and a platform (where customers and developers depend on contracts remaining stable across deployments, regions, and years)."

This statement demonstrates understanding that platform-level architecture is fundamentally about **dependency management at scale**—you cannot break things and ask forgiveness because you have no direct access to fix downstream breakage.

---

## Summary of Platform-Boundary Achievements

### What Makes This Star 3

1. **External contract reasoning:** Not just "what the API does" but "what customers/developers depend on" and "how to evolve without breaking them"

2. **Versioning sophistication:** Multiple independent version dimensions (API, host-contract, filters, manifest schema) with explicit compatibility rules and migration paths

3. **Security isolation depth:** Understanding that authorization (IAM) ≠ isolation (sandbox), and that trust boundaries must be enforced at network/container level, not policy level

4. **Operational accountability:** Audit-grade metering, immutable logs, correlation IDs—recognition that platform must be defensible in disputes and debuggable in incidents

5. **Developer experience trade-offs:** Willing to accept client complexity (two-step upload) and reduced filter capabilities (pure-transform) to maintain platform constraints

6. **Multi-tenant safety:** Quotas, noisy-neighbor isolation, blast-radius containment—platform protection is first-class concern

7. **DR and availability contracts:** Explicit customer-facing SLA discussion with cost/benefit trade-offs for when to upgrade

8. **Coherent evolution story:** Patterns that work across API, filters, and internal interfaces—not ad-hoc per component

---

## Comparison to Proficiency Criteria

| Criterion | Expected at Star 3 | Evidence in Submission |
|-----------|-------------------|------------------------|
| **API contracts** | External teams depend on stable APIs | ✅ Versioned HTTP API with 12-month sunset, documented OpenAPI schema, contractual status semantics |
| **Versioning** | Safe evolution without breaking dependents | ✅ Independent versioning dimensions, immutable artifacts, 90-day notification ladder, migration tools |
| **Backward compatibility** | Breaking changes have migration paths | ✅ Additive-only within version, dual-write patterns, schema compatibility validation, one-click migration |
| **Security isolation** | Multi-tenant safety with untrusted code | ✅ Network-isolated sandbox, no-egress enforcement, per-invocation ephemeral env, trust boundary clarity |
| **Developer experience** | Third-party integration concerns | ✅ Multi-language support, JSON-Schema config, actionable build errors, daily usage reports |
| **Operational concerns** | Platform must be auditable/debuggable | ✅ Append-only metering, correlation IDs, structured logs, kill-switch, anomaly detection |

**All criteria met with exceptional depth.**

---

## Previously Identified Gaps — NOW ADDRESSED

### Gap 1: API Versioning Strategy
- **Was:** Limited discussion of HTTP API evolution
- **Now:** Decision 6 covers URL-path versioning, sunset windows, version lifecycle, per-version deployment

### Gap 2: Multi-Region / Disaster Recovery
- **Was:** No discussion of cross-region behavior
- **Now:** Decision 8 covers single-region for v1, active-passive design, graduation triggers, regional scope in SLA

### Gap 3: Rate Limiting & Quotas
- **Was:** Mentioned per-org concurrency but not request-level throttling
- **Now:** Decision 7 covers tiered quotas, authorizer enforcement, burst allowance, blast-radius containment

### Gap 4: Backward Compatibility Migration
- **Was:** Lifecycle included deprecation but limited migration detail
- **Now:** Decision 4 enhanced with T-90/T-30/T-7/T-0 notification ladder, one-click migration tool, emergency kill-switch process

**Result:** All gaps closed with platform-level depth.

---

## Final Assessment

**Grade: Star 3 - Platform-boundary Proficiency**

This submission represents the top tier of architectural thinking for this assessment. The author demonstrates:

- **Strategic thinking:** Not just solving immediate problems but architecting for evolution, multi-tenancy, and external dependencies
- **Deep security reasoning:** Trust boundaries, defense-in-depth, and the limits of policy-based controls
- **Customer empathy:** Migration paths, sunset timelines, setting expectations via contracts
- **Operational maturity:** Auditability, debuggability, incident response, graduated complexity

The submission would serve as a reference architecture document for platform engineering teams building multi-tenant SaaS with third-party extensibility.

**Recommendation:** Strong hire for Technical Team Lead or Platform Architect roles requiring external-facing API design, multi-tenant security, and operational accountability.

---

## Strengths to Highlight in Interview Deep-Dive

1. The IAM vs sandbox distinction (authorization ≠ isolation)—shows security depth
2. Separate versioning of host-contract and filters—shows platform evolution sophistication  
3. Trusted-runtime metering rationale—shows understanding of trust boundaries in audit contexts
4. Graduation triggers throughout—shows pragmatic incrementalism over premature optimization
5. "Evolution Without Breaking" patterns section—shows systematic thinking about dependency management

## Questions for Interview Exploration

1. Walk through how a customer would discover their filter version is deprecated (notification ladder in practice)
2. Describe a scenario where the kill-switch would be triggered and how rollback works
3. How would you handle a DDoS attack that stays just under per-org quotas but overwhelms aggregate capacity?
4. What monitoring would you add to detect a sandbox escape attempt in progress?
5. How would you migrate from host-contract v1 to v2 with zero customer-visible downtime?

**These questions would test depth, not discover gaps—the submission already demonstrates the foundation.**
