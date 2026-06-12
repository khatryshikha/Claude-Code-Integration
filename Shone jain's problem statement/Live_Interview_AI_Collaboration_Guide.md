# Live Interview AI Collaboration Guide
## How to Use AI as Your Technical Lead Partner During Architecture Presentations

**Target Audience**: You (preparing for live Aperture assessment)
**Goal**: Learn to architect solutions WITH AI in real-time, demonstrating expert-level thinking
**Duration**: 60-minute live session where you solve NEW scenarios with AI as brainstorming partner

---

## 🎯 The Methodology: 5-Step Architecture Framework

When presented with ANY new problem, follow this exact sequence:

```
STEP 1: EXTRACT IMPORTANT FACTS (5 minutes)
        ↓
STEP 2: IDENTIFY DECISION POINTS (5 minutes)
        ↓
STEP 3: GENERATE ALTERNATIVES (10 minutes)
        ↓
STEP 4: EVALUATE TRADEOFFS (15 minutes)
        ↓
STEP 5: SYNTHESIZE FINAL DESIGN (10 minutes)
```

Each step has **specific prompts** you'll use with AI. Let's break down each one.

---

## STEP 1: EXTRACT IMPORTANT FACTS (5 minutes)

### **What Are "Important Facts"?**

A fact is important if **knowing it changes what you decide**.

**Not important**: "The system handles images" (obvious)
**Important**: "4.5MB payload limit cannot be configured" (forces architectural decision)

### **Prompt Template 1: Fact Extraction**

```
I'm designing [SYSTEM_NAME] for [USE_CASE]. Here's the scenario:

[PASTE SCENARIO DESCRIPTION]

Help me extract the IMPORTANT FACTS - constraints, limitations, and technical context that will FORCE specific architectural decisions. For each fact, explain WHICH decision it influences and WHY.

Format:
- Fact: [description]
  → Influences: [decision name]
  → Why: [explanation]
```

### **Example Usage**

**Scenario Given**: "Aperture needs to support real-time collaborative image editing. Multiple users should be able to edit the same image simultaneously, seeing each other's changes live."

**Your Prompt**:
```
I'm designing real-time collaborative image editing for Aperture. Here's the scenario:

"Multiple users should be able to edit the same image simultaneously, seeing each other's changes live."

Help me extract the IMPORTANT FACTS - constraints, limitations, and technical context that will FORCE specific architectural decisions. For each fact, explain WHICH decision it influences and WHY.
```

**AI Response** (example):
```
Fact 1: "Simultaneously" + "live" = sub-second latency requirement
  → Influences: Communication protocol decision
  → Why: HTTP request/response (seconds) too slow. Need WebSocket/SSE.

Fact 2: "Multiple users" + "same image" = conflict resolution needed
  → Influences: CRDT vs Operational Transform vs Last-Write-Wins
  → Why: User A draws circle, User B draws square at same time. Who wins?

Fact 3: "Image editing" = large binary data (MBs), not small text
  → Influences: Cannot send full image on every change
  → Why: 5MB image × 10 edits/sec = 50MB/sec per user. Unscalable.
```

### **Follow-Up Prompt: Validate Facts**

After AI gives you facts, validate with:

```
Which of these facts are ASSUMPTIONS vs HARD CONSTRAINTS?

For each fact, tell me:
1. Can this be changed? (e.g., can we relax latency to 5 seconds?)
2. What's the cost of NOT addressing this? (e.g., what if we ignore conflicts?)
3. Is there a simpler problem we can solve first? (e.g., async editing before real-time?)
```

**Why This Matters**: Interviewers LOVE when you question assumptions. Shows you don't take requirements as gospel.

---

## STEP 2: IDENTIFY DECISION POINTS (5 minutes)

### **What Makes a Decision "Important"?**

A decision is important if it:
- ✅ **Shapes the architecture** (not just implementation detail)
- ✅ **Involves meaningful tradeoffs** (not obvious choice)
- ✅ **Is hard to change later** (architectural vs tactical)

**Not important**: "Should we use PostgreSQL or MySQL?" (similar databases)
**Important**: "Should we use SQL or NoSQL?" (fundamentally different models)

### **Prompt Template 2: Decision Identification**

```
Given these facts:

[PASTE FACTS FROM STEP 1]

What are the 3-5 MOST IMPORTANT architectural decisions I need to make?

For each decision, explain:
1. Why is this decision important? (What does it fundamentally change?)
2. What are the 3-4 alternatives I should consider?
3. What tradeoffs will I need to evaluate?

Prioritize decisions by: (1) How hard to change later, (2) How much it constrains other decisions
```

### **Example Usage**

**Your Prompt**:
```
Given these facts:
- Sub-second latency required (WebSocket needed)
- Conflict resolution needed (multiple editors)
- Large binary data (cannot send full image every change)

What are the 3-5 MOST IMPORTANT architectural decisions I need to make?
```

**AI Response** (example):
```
Decision 1: Communication Protocol (CRITICAL - hardest to change)
  Alternatives:
  - WebSocket (bidirectional, persistent connection)
  - Server-Sent Events (unidirectional, simpler)
  - HTTP/2 Server Push (newer, less browser support)
  Tradeoffs: Latency vs Complexity vs Browser Support

Decision 2: Conflict Resolution Strategy (CRITICAL - shapes data model)
  Alternatives:
  - Operational Transform (Google Docs approach)
  - CRDT (Figma approach)
  - Last-Write-Wins (simplest, loses data)
  - Locking (prevents conflicts, poor UX)
  Tradeoffs: Correctness vs Complexity vs UX

Decision 3: Change Propagation Model (IMPORTANT - affects bandwidth)
  Alternatives:
  - Send deltas (only changed pixels)
  - Send operations (draw commands, not pixels)
  - Hybrid (operations + periodic full sync)
  Tradeoffs: Bandwidth vs Implementation Complexity vs Sync Reliability

Decision 4: Server-Side vs Client-Side Merge (IMPORTANT - affects scalability)
  Alternatives:
  - Server merges all changes (authoritative)
  - Clients merge independently (peer-to-peer)
  - Hybrid (server coordinates, clients apply)
  Tradeoffs: Scalability vs Consistency vs Latency
```

### **Follow-Up Prompt: Dependency Analysis**

```
Which of these decisions DEPEND on each other?

For example:
- If I choose X for Decision 1, does that force me to choose Y for Decision 2?
- What's the optimal ORDER to make these decisions?

Show me a decision tree if there are dependencies.
```

**Why This Matters**: Shows you think about architectural coupling. Impresses staff+ engineers.

---

## STEP 3: GENERATE ALTERNATIVES (10 minutes)

### **What Makes a Good Alternative?**

Alternatives should be:
- ✅ **Actually different** (not just "use AWS vs GCP")
- ✅ **Feasible** (not theoretical impossibilities)
- ✅ **Representative** (cover the spectrum of tradeoffs)

**Bad alternatives**: "Use Redis vs Memcached" (too similar)
**Good alternatives**: "In-memory cache vs Database-backed vs CDN" (fundamentally different)

### **Prompt Template 3: Alternative Generation**

```
For [DECISION_NAME], I'm considering these alternatives:

[LIST 2-3 OBVIOUS ALTERNATIVES]

Help me:
1. Add 2-3 MORE alternatives I might not have thought of (including unconventional approaches)
2. For EACH alternative, create a comparison table with:
   - Technology/Pattern used
   - Pros (3-4 points)
   - Cons (3-4 points)
   - When it's best (specific scenario)
   - When it's worst (specific anti-pattern)
   - Estimated cost at scale (if applicable)
   - Implementation complexity (Low/Med/High)

Focus on TECHNICAL tradeoffs, not business considerations.
```

### **Example Usage**

**Your Prompt**:
```
For "Conflict Resolution Strategy", I'm considering:
- Operational Transform (OT)
- CRDT
- Last-Write-Wins

Help me:
1. Add 2-3 MORE alternatives
2. Create comparison table with pros/cons/when-best/when-worst/cost/complexity
```

**AI Response** (example):
```
Additional alternatives:
- Pessimistic Locking (lock before edit)
- Optimistic Locking with Retry (edit, detect conflict, retry)
- Time-Travel (branch timelines, user resolves)

Comparison Table:

| Alternative | Pros | Cons | Best When | Worst When | Complexity |
|-------------|------|------|-----------|------------|------------|
| **Operational Transform** | - Used by Google Docs (proven)<br>- Convergence guaranteed<br>- Works with any data type | - Complex to implement correctly<br>- Hard to debug<br>- Requires server to sequence ops | Text editing (sequential operations) | Image editing (non-linear, large binary) | Very High |
| **CRDT** | - No central server needed<br>- Mathematically proven convergence<br>- Naturally peer-to-peer | - Limited data structure support<br>- Large memory overhead<br>- Tricky to apply to images | Distributed systems (offline-first) | When low memory critical | High |
| **Last-Write-Wins** | - Trivial to implement<br>- No conflict logic<br>- Low latency | - Data loss (overwrite)<br>- Poor UX (work vanishes)<br>- Unpredictable results | Low-stakes data (analytics clicks) | Collaborative editing (users expect merges) | Very Low |
| **Pessimistic Locking** | - No conflicts possible<br>- Simple reasoning<br>- Predictable | - Terrible UX (locked out)<br>- Deadlock risk<br>- Doesn't scale (lock contention) | Single-user workflows (checkout) | Real-time collaboration (defeats purpose) | Low |
| **Optimistic Locking** | - Good UX (no blocking)<br>- Simple to implement<br>- Works for rare conflicts | - User sees error on conflict<br>- Manual retry needed<br>- Can still lose work | Low-conflict scenarios (settings) | High-conflict (multiple editors) | Medium |
| **Time-Travel Branching** | - No data loss<br>- User in control<br>- Interesting UX | - Overwhelming UI<br>- Requires sophisticated merge UI<br>- Hard to explain | Git-like workflows (power users) | Casual users (too complex) | Very High |
```

### **Follow-Up Prompt: Edge Cases**

```
For each alternative, what are the FAILURE MODES?

- What happens when the system fails mid-operation?
- What happens under high load (1,000 concurrent users)?
- What happens when network partitions occur?
- What happens when a malicious user tries to break it?

Show me specific scenarios where each alternative breaks down.
```

**Why This Matters**: Interviewers WILL ask "What happens when X fails?" Prepare edge cases upfront.

---

## STEP 4: EVALUATE TRADEOFFS (15 minutes)

### **What Makes a Tradeoff Analysis Strong?**

Strong tradeoffs:
- ✅ **Quantified** (latency, cost, complexity in numbers)
- ✅ **Specific** ("slow" → "5 seconds vs 50ms")
- ✅ **Honest** (acknowledge what you're sacrificing)

**Weak**: "X is better than Y"
**Strong**: "I accept 200ms extra latency (10% overhead) in exchange for zero data loss"

### **Prompt Template 4: Tradeoff Quantification**

```
I'm deciding between:
- Option A: [DESCRIPTION]
- Option B: [DESCRIPTION]

Help me quantify the tradeoffs. For each option, calculate:

1. **Latency**: P50, P95, P99 (estimate based on technology)
2. **Cost**: At 1K users, 10K users, 100K users (monthly AWS cost)
3. **Complexity**: Lines of code, # of services, learning curve (Low/Med/High)
4. **Failure modes**: MTBF, MTTR, blast radius (what breaks, how often, how to fix)
5. **Operational burden**: Oncall alerts/month, debugging difficulty, monitoring setup

Present as comparison table. Then tell me: WHEN is Option A better? WHEN is Option B better?
```

### **Example Usage**

**Your Prompt**:
```
I'm deciding between:
- Option A: WebSocket with server-side merge (centralized)
- Option B: WebRTC with client-side merge (peer-to-peer)

Help me quantify the tradeoffs. Calculate latency, cost, complexity, failure modes, operational burden.
```

**AI Response** (example):
```
Quantified Tradeoffs:

| Dimension | WebSocket + Server Merge | WebRTC + Client Merge |
|-----------|-------------------------|----------------------|
| **Latency P95** | 150ms (client → server → client) | 50ms (client → client direct) |
| **Cost (10K users)** | $500/mo (WebSocket servers + compute) | $50/mo (STUN/TURN servers only) |
| **Complexity** | Medium (server state management) | Very High (NAT traversal, fallback) |
| **Single point of failure** | ✅ Yes (server) | ❌ No (fully distributed) |
| **Failure: Server down** | All users disconnected | Only signaling affected, editing continues |
| **Failure: Network partition** | Isolated users can't edit | Clients continue editing, sync when reconnected |
| **Oncall alerts/month** | ~5 (server overload, WebSocket drops) | ~20 (NAT failures, peer connection drops) |
| **Debugging difficulty** | Low (centralized logs) | Very High (distributed, no central view) |
| **Max concurrent users** | 10K per server (vertically scales) | Unlimited (peer-to-peer) |

Decision Framework:

CHOOSE WebSocket + Server IF:
- You need authoritative state (server is source of truth)
- You have <10K concurrent users
- You need simple debugging (centralized logs)
- You're OK with server as single point of failure

CHOOSE WebRTC + Client IF:
- You need <50ms latency (real-time gaming, drawing)
- You have >100K concurrent users (cost matters)
- You can tolerate complex debugging
- You need offline editing (client-side state)

For Aperture (image editing, B2B SaaS, 1K orgs):
RECOMMEND: WebSocket + Server
  - Simpler debugging (critical for small team)
  - Authoritative state (compliance, audit)
  - Cost acceptable at current scale
  - Can switch to WebRTC later if latency becomes issue
```

### **Follow-Up Prompt: "Prove Me Wrong"**

```
I'm leaning toward [OPTION X].

Play devil's advocate: Give me the STRONGEST argument for why I'm WRONG. What am I missing? What will bite me in production?

Then, give me the counter-argument. Help me stress-test my thinking.
```

**Why This Matters**: Interviewers want to see you challenge your own assumptions. This shows intellectual honesty.

---

## STEP 5: SYNTHESIZE FINAL DESIGN (10 minutes)

### **What Makes a Final Design Strong?**

A strong final design:
- ✅ **Has clear rationale** (why this, not that)
- ✅ **Acknowledges tradeoffs** (what you're sacrificing)
- ✅ **Includes upgrade path** (when to migrate)
- ✅ **Shows operational thinking** (monitoring, debugging, failure recovery)

### **Prompt Template 5: Final Synthesis**

```
Based on our discussion, help me synthesize the final design.

Facts:
[PASTE KEY FACTS]

Decisions Made:
- Decision 1: [CHOICE] (rationale: [WHY])
- Decision 2: [CHOICE] (rationale: [WHY])
- ...

Create a final design document with:

1. **Architecture Diagram** (ASCII art, show data flow)
2. **Technology Stack** (specific technologies chosen)
3. **Rationale** (why this design, using "I accept X in exchange for Y" pattern)
4. **Tradeoffs Accepted** (what I'm sacrificing and why it's OK)
5. **Upgrade Triggers** (when to migrate to different approach)
6. **Monitoring & Debugging** (CloudWatch metrics, alarms, how to debug production issues)
7. **Cost Estimate** (monthly cost at 1K, 10K, 100K users)

Format for interview presentation (clear, concise, professional).
```

### **Example Usage**

**Your Prompt**:
```
Based on our discussion of real-time collaborative image editing:

Facts:
- Sub-second latency required
- Conflict resolution needed
- 1K organizations (current scale)

Decisions Made:
- Communication: WebSocket (not WebRTC)
- Conflict Resolution: Last-Write-Wins with Undo (not OT/CRDT)
- Change Propagation: Operations (draw commands, not pixels)
- Server-Side Merge: Yes (authoritative state)

Create final design document with architecture diagram, stack, rationale, tradeoffs, upgrade triggers, monitoring, cost.
```

**AI Response** (example):
```
[AI would provide complete architecture document similar to what we created for Aperture]
```

### **Follow-Up Prompt: Presentation Script**

```
I need to PRESENT this design in 5 minutes. Give me:

1. **Opening Hook** (1 sentence: core problem solved)
2. **Key Decisions** (3 bullet points: most important choices)
3. **Tradeoffs** (2 sentences: what I accept and why)
4. **Demo Flow** (if building prototype, what to show)
5. **Anticipated Questions** (5 questions interviewer will likely ask + my answers)

Keep it concise. I'll be sharing screen and talking through design.
```

**Why This Matters**: Interviewers evaluate communication skills as much as technical skills. Practice your "pitch."

---

## 🎯 PRACTICE SCENARIOS

Let's practice the 5-step methodology on realistic scenarios you might encounter.

### **Practice Scenario 1: Rate Limiting**

**Scenario**: "Aperture is getting abused by a customer who's processing 1 million images/day, causing resource exhaustion. Add rate limiting to prevent abuse while not affecting legitimate users."

**Your Turn**: Go through Steps 1-5 using the prompts above. Time yourself (35 minutes total).

<details>
<summary>🔍 Click to see example walkthrough</summary>

**STEP 1: Extract Facts**
```
I'm designing rate limiting for Aperture. Scenario: "Prevent abuse (1M images/day) without affecting legitimate users."

Help me extract IMPORTANT FACTS that will force architectural decisions.
```

AI Response:
- Fact: "1M images/day" = 11.6 images/sec average (one customer). → Influences: Per-org vs per-user rate limit
- Fact: "Legitimate users" exist → Cannot use single global rate limit. → Influences: Need tiered limits
- Fact: Current system has no rate limiting → Must add WITHOUT breaking existing API. → Influences: Backward compatibility

**STEP 2: Identify Decisions**
```
Given facts above, what are 3-5 most important decisions for rate limiting?
```

AI Response:
- Decision 1: Where to enforce rate limit? (API Gateway, Lambda, DynamoDB)
- Decision 2: What to limit? (Requests/sec, images/day, compute hours)
- Decision 3: How to store rate limit state? (Redis, DynamoDB, in-memory)
- Decision 4: What to do when exceeded? (Reject, queue, throttle)
- Decision 5: How to set limits per customer? (Manual config, usage-based tiers, ML-predicted)

**STEP 3: Generate Alternatives** (for Decision 1: Where to enforce)
```
For "Where to enforce rate limit", I'm considering:
- API Gateway (AWS native)
- Lambda (application layer)

Add 2-3 more alternatives and create comparison table.
```

AI Response:
- CloudFront (CDN layer)
- DynamoDB (data layer, using conditional writes)
- Kong/Nginx (dedicated rate limit proxy)

[Comparison table with pros/cons/complexity/cost...]

**STEP 4: Evaluate Tradeoffs**
```
I'm deciding between API Gateway (native) vs Redis + Lambda (custom).

Quantify: latency, cost, complexity, failure modes, operational burden.
```

AI Response:
[Detailed comparison showing API Gateway is simpler but less flexible]

**STEP 5: Synthesize**
```
Final design for rate limiting:
- Enforcement: API Gateway (simple, managed)
- Metric: Requests per org per hour (business-aligned)
- Storage: DynamoDB (existing table, add rate limit counter)
- Exceeded: 429 response + Retry-After header
- Tiers: Starter (1K/hour), Pro (10K/hour), Enterprise (100K/hour)

Create final design with architecture, rationale, tradeoffs, monitoring.
```

AI Response:
[Complete design document]

</details>

---

### **Practice Scenario 2: Disaster Recovery**

**Scenario**: "Aperture's S3 bucket was accidentally deleted by an engineer. Design a disaster recovery system to prevent data loss."

**Your Turn**: Apply the 5-step methodology. Focus on:
- Facts: RTO, RPO, what can be deleted, compliance requirements
- Decisions: Backup strategy, versioning, cross-region replication, access control
- Alternatives: S3 versioning vs daily snapshots vs WORM storage vs multi-region
- Tradeoffs: Cost of storage vs recovery time vs complexity

---

### **Practice Scenario 3: Search Feature**

**Scenario**: "Customers want to search processed images by metadata (date, filter used, file name). Add search to Aperture."

**Your Turn**: Apply the 5-step methodology. Focus on:
- Facts: Query patterns (exact match vs fuzzy), scale (millions of images), latency requirement
- Decisions: ElasticSearch vs DynamoDB GSI vs PostgreSQL full-text vs Algolia
- Alternatives: Server-side search vs client-side filtering vs hybrid
- Tradeoffs: Query flexibility vs cost vs operational burden

---

## 🎓 ADVANCED TECHNIQUES

### **Technique 1: "Constraint Removal"**

When stuck, try:
```
What if I could remove ONE constraint? Which constraint, if removed, would make this problem trivial?

For that constraint:
1. Why does it exist? (business rule, technical limitation, legacy)
2. Can we challenge it? (is it really immutable?)
3. What's the cost of relaxing it? (e.g., 5-second latency instead of 1-second)

If we CAN'T remove it, what's the CHEAPEST way to satisfy it?
```

**Example**: "Real-time" collaboration is hard. What if we accepted "near real-time" (5-second sync)? Suddenly, problem becomes much simpler (polling, no WebSocket).

---

### **Technique 2: "Steal from Giants"**

When evaluating alternatives:
```
How do industry leaders solve this problem?

For [PROBLEM]:
- How does Google solve it? (Google Docs, Google Photos)
- How does AWS solve it? (S3, DynamoDB)
- How does Figma solve it? (real-time design)
- How does Dropbox solve it? (file sync)

What patterns can I steal? What did they learn the hard way that I can avoid?
```

**Why This Works**: You're not reinventing the wheel. Stand on giants' shoulders.

---

### **Technique 3: "Start at the Seams"**

When designing distributed systems:
```
Identify all the SEAMS in the system (places where components interact):
- Client ↔ API Gateway
- API Gateway ↔ Lambda
- Lambda ↔ DynamoDB
- Lambda ↔ S3

For each seam, ask:
1. What's the contract? (API, protocol, data format)
2. What happens when this seam breaks? (network partition, service down)
3. How do we detect breakage? (health checks, metrics)
4. How do we recover? (retry, fallback, circuit breaker)

The seams are where bugs hide. Design them carefully.
```

---

### **Technique 4: "Inversion Questions"**

When presenting design:
```
Anticipate interviewer questions by inverting your decisions:

For each decision I made, ask:
- "Why NOT [alternative]?" (e.g., "Why not use Step Functions?")
- "What breaks at 100× scale?" (e.g., "What happens at 1M images/sec?")
- "What's the dumbest possible solution?" (e.g., "Why not just use a cron job?")

Prepare answers to these BEFORE the interviewer asks.
```

**Example Prep**:
- **Q**: "Why not use Step Functions for pipeline orchestration?"
- **A**: "Step Functions costs $25 per million state transitions. At 900 transitions per batch × 1,000 batches/month = $22.50, which is 10× more expensive than SQS ($0.024/month). We'd spend that cost on features, not orchestration."

---

## 🎬 LIVE SESSION SIMULATION

Let's simulate a REAL interview session. I'll play the interviewer, you practice the prompts.

### **Scenario Given by Interviewer**:

> "Great work on the bulk processing pipeline. Now, a new requirement: **customers want to process VIDEOS**, not just images. Videos can be 1-10 minutes long, 100MB-1GB in size. They want to apply filters to video (e.g., color grading). How would you evolve the architecture?"

### **Your Response (using prompts)**:

**🎤 Your Turn**: Write out exactly what you'd say and what prompts you'd use with AI. I'll respond as the interviewer.

<details>
<summary>🔍 Click to see example response</summary>

**YOU SAY (out loud)**:
"Great question. Let me break this down systematically. I'll use AI to help me think through this step-by-step."

**YOU TYPE (in AI)**:
```
I'm evolving Aperture's architecture to support VIDEO processing (not just images).

New requirements:
- Videos: 1-10 minutes long
- File size: 100MB - 1GB
- Apply filters to video (color grading, effects)

Current architecture:
- SQS + Lambda, image-as-unit
- Lambda: 15-minute timeout, 10GB memory max
- Process one image (~5MB) in ~5 seconds

Help me extract IMPORTANT FACTS that will FORCE architectural changes.

For each fact, tell me:
- What constraint does this break in current architecture?
- What decision does this force me to make?
```

**AI RESPONDS**:
```
Fact 1: Video = 100-1000× larger than image (100MB-1GB vs 5MB)
  → Breaks: Lambda 6MB synchronous payload limit (can't send video in API call)
  → Breaks: S3 pre-signed URL upload works, but...
  → Forces: Same upload strategy (pre-signed URLs), but validation changes

Fact 2: Video processing takes MUCH longer (10-minute video = 10-60 minutes processing)
  → Breaks: Lambda 15-minute timeout (can't process in one invocation)
  → Forces: MUST use step-as-unit OR external processor (FFmpeg on EC2/Fargate)

Fact 3: Video = sequence of frames (1 min = 1,800 frames at 30fps)
  → Breaks: Cannot treat as single unit (too large for memory)
  → Forces: Streaming processing OR frame-by-frame OR chunking

Fact 4: Video formats are complex (H.264, H.265, VP9, AV1, etc.)
  → Breaks: Sharp.js (image library) doesn't handle video
  → Forces: Use FFmpeg (industry standard, complex to operate)
```

**YOU SAY (out loud, presenting to interviewer)**:
"OK, so the AI helped me identify the key facts. The biggest constraint is that video processing exceeds Lambda's 15-minute timeout. This FORCES me to make a decision about the processing model. Let me explore alternatives..."

**YOU TYPE (in AI)**:
```
Given that Lambda's 15-minute timeout is too short for video (10-60 min processing), what are my alternatives for the processing model?

Generate 4-5 alternatives with:
- Technology/pattern used
- Pros/cons
- Cost at scale
- When it's best

Include both "obvious" and "unconventional" approaches.
```

**AI RESPONDS**:
[Alternatives: Keep Lambda (chunk video), ECS Fargate (long-running containers), AWS MediaConvert (managed service), Spot Instances (cheap but interruptible), etc.]

**YOU SAY (out loud)**:
"I see several alternatives. Let me evaluate the tradeoffs between keeping Lambda (with chunking) versus moving to ECS Fargate..."

[Continue through STEP 4 and STEP 5...]

</details>

---

## 📋 CHEAT SHEET: Print This for Live Session

### **Quick Reference Card**

```
┌─────────────────────────────────────────────────────────────────┐
│  STEP 1: FACTS (5 min)                                          │
│  Prompt: "Extract important facts. For each, explain WHICH     │
│           decision it influences and WHY."                      │
│  Output: Bulleted list linking facts → decisions               │
└─────────────────────────────────────────────────────────────────┘
┌─────────────────────────────────────────────────────────────────┐
│  STEP 2: DECISIONS (5 min)                                      │
│  Prompt: "What are 3-5 most important decisions? For each,     │
│           list alternatives and tradeoffs to evaluate."         │
│  Output: Decision names + alternatives                          │
└─────────────────────────────────────────────────────────────────┘
┌─────────────────────────────────────────────────────────────────┐
│  STEP 3: ALTERNATIVES (10 min)                                  │
│  Prompt: "For [DECISION], add 2-3 more alternatives. Create    │
│           table: pros/cons/when-best/complexity/cost."          │
│  Output: Comparison table (5-7 alternatives)                    │
└─────────────────────────────────────────────────────────────────┘
┌─────────────────────────────────────────────────────────────────┐
│  STEP 4: TRADEOFFS (15 min)                                     │
│  Prompt: "Quantify tradeoffs: latency, cost, complexity,       │
│           failure modes. When is A better? When is B better?"   │
│  Output: Quantified comparison + decision framework             │
│  Follow-up: "Play devil's advocate. Why am I wrong?"            │
└─────────────────────────────────────────────────────────────────┘
┌─────────────────────────────────────────────────────────────────┐
│  STEP 5: SYNTHESIS (10 min)                                     │
│  Prompt: "Create final design: architecture diagram, stack,    │
│           rationale (I accept X for Y), tradeoffs, upgrade      │
│           path, monitoring, cost."                              │
│  Output: Production-ready design document                       │
└─────────────────────────────────────────────────────────────────┘

ADVANCED TECHNIQUES:
☑ Constraint Removal: "What if I remove ONE constraint?"
☑ Steal from Giants: "How does Google/AWS/Figma solve this?"
☑ Start at Seams: "What happens when each interface breaks?"
☑ Inversion: "Why NOT [alternative]? What breaks at 100× scale?"

TIME BOXING:
00:00-05:00 → Facts
05:00-10:00 → Decisions
10:00-20:00 → Alternatives
20:00-35:00 → Tradeoffs
35:00-45:00 → Synthesis
45:00-60:00 → Q&A / Iteration
```

---

## 🚨 COMMON PITFALLS (Avoid These!)

### **Pitfall 1: Jumping to Solutions**

❌ **Bad**: "I'll use Kubernetes for scalability."
✅ **Good**: "Let me first understand: what's the scale requirement? 10 requests/sec or 10,000? This will determine if I need Kubernetes or if Lambda suffices."

**Fix**: Always do STEP 1 (Facts) before proposing solutions.

---

### **Pitfall 2: Vague Tradeoffs**

❌ **Bad**: "X is slower but simpler."
✅ **Good**: "X adds 200ms latency (10% overhead) but reduces operational complexity from 5 services to 2, cutting debugging time by 50%."

**Fix**: Quantify everything. Use STEP 4 prompts.

---

### **Pitfall 3: Ignoring Operational Reality**

❌ **Bad**: "We'll use microservices for modularity."
✅ **Good**: "We'll use microservices, but this means: 5× more CloudWatch dashboards, distributed tracing overhead, and network latency between services. For a 5-person team, this is expensive. Let's start with a monolith and split when we have 10+ engineers."

**Fix**: Always ask "What's the operational burden?" in STEP 4.

---

### **Pitfall 4: No Upgrade Path**

❌ **Bad**: "We'll use Redis for caching."
✅ **Good**: "We'll use Redis for caching. If cache hit rate drops below 80% or cache size exceeds 10GB, we'll migrate to DynamoDB DAX (higher capacity, lower maintenance)."

**Fix**: Always include "Upgrade Triggers" in STEP 5.

---

### **Pitfall 5: Defending Your Design Too Hard**

❌ **Bad**: (When challenged) "No, my design is correct."
✅ **Good**: (When challenged) "That's a good point. Let me reconsider... Actually, you're right—at 100× scale, this would break because [reason]. I'd need to switch to [alternative]."

**Fix**: Use "Prove Me Wrong" prompt in STEP 4. Show intellectual humility.

---

## 🎯 FINAL EXAM: Can You Do This?

I'll give you a brand new scenario. You have 45 minutes. Use the 5-step methodology and prompts. Ready?

### **SCENARIO**:

> "Aperture customers want to share processed images publicly (like Imgur or Imgflip). Users should be able to:
> 1. Upload image → process with filters → get a public URL
> 2. Public URL should be:
>    - Fast to load (CDN-backed)
>    - Embeddable in social media (Open Graph tags)
>    - Optionally password-protected
>    - Trackable (view count, referrers)
>
> Design the architecture for public image sharing."

### **Your Task**:

1. Apply STEP 1-5 methodology
2. Use the exact prompts from this guide
3. Arrive at a final design with:
   - Architecture diagram
   - Technology choices
   - Rationale (I accept X for Y)
   - Cost estimate
   - Monitoring strategy

**Deliverable**: Document your prompts and AI responses. Show your thinking process.

---

## 📚 ADDITIONAL RESOURCES

### **Pre-Session Warm-Up**

30 minutes before interview:
1. ☑ Review this guide (10 min)
2. ☑ Practice one prompt from each step (10 min)
3. ☑ Read your Aperture submission (reminder of evaluation criteria) (10 min)

### **During Session**

- ☑ Keep this guide open in another tab (reference prompts)
- ☑ Use AI in another window (type prompts, share responses with interviewer)
- ☑ Think out loud (don't go silent while AI generates response)
- ☑ Time-box each step (don't spend 30 min on facts)

### **Post-Session Debrief**

- ☑ What questions surprised you?
- ☑ Which prompts worked well?
- ☑ Where did you get stuck?
- ☑ What would you do differently?

---

## 🏆 SUCCESS CRITERIA

You're ready for the live session when you can:

✅ Extract 5-7 important facts in 5 minutes
✅ Identify 3-5 key decisions with alternatives
✅ Generate 5-7 alternatives per decision (including unconventional)
✅ Quantify tradeoffs (latency, cost, complexity)
✅ Synthesize final design with rationale in 10 minutes
✅ Answer "Why not [alternative]?" with cost/complexity numbers
✅ Show upgrade path ("When X happens, migrate to Y")

**You've got this!** 🚀

---

*Guide prepared for: Live Aperture Architecture Assessment*
*Created: 2026-06-09*
*Practice recommended: 3-5 scenarios before live session*
