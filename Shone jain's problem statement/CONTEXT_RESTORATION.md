# Context Restoration Document
**Created:** 2026-06-09
**Purpose:** Restore complete working context for Aperture Architecture Interview Preparation

---

## 🎯 PRIMARY OBJECTIVE

**USER GOAL:** Prepare for a LIVE INTERVIEW/PRESENTATION where they will:
1. Design solutions for specific architectural scenarios (using baseline Aperture architecture)
2. Use AI as a real-time brainstorming partner during the presentation
3. Discuss multiple designs, tradeoffs, and architectural decisions on-the-fly

**KEY REQUIREMENT:** User needs prompts and methodology to solve NEW problems during live session, not just present pre-made solutions. They want to be taught "like a noob who has to become expert" in how to architect WITH AI.

---

## 📋 SESSION TIMELINE & EVOLUTION

### Phase 1: Initial Architecture Assessment
- **Request:** Create agent debate between Principal Architect and Technical Lead to evaluate Aperture architecture
- **Output:** `Aperture_Architecture_Assessment_COMPLETE.md` (2,126 lines)
- **Approach Used:** DynamoDB polling + step-as-unit checkpointing
- **Status:** Superseded - recognized as over-engineered

### Phase 2: User's Superior Analysis
- **Event:** User provided their own analysis showing SQS + Lambda (image-as-unit) approach
- **Key Insight:** User's architecture was technically superior - simpler, faster (5 min vs 90 min), better auto-scaling
- **Output:** `Analysis_Comparison_and_Integration.md` (46KB) documenting why user's approach won

### Phase 3: Debate & Consensus
- **Request:** Debate session between Technical Lead and Principal Engineer
- **Output:** `Technical_Debate_Session_Final.md` (54KB)
- **Outcome:** Round-by-round debate validated user's approach, resulted in phased strategy for isolation

### Phase 4: Final Integrated Architecture
- **Output:** `Aperture_Architecture_FINAL_INTEGRATED.md` (1,820 lines, 146KB)
- **Status:** Production-ready baseline architecture using user's superior approach
- **Content:** Complete architecture for both scenarios with cost analysis, diagrams, implementation roadmap

### Phase 5: Interview Methodology (CURRENT DELIVERABLE)
- **Critical User Message:** "Provide me the prompts that I can use as Technical team lead to solve any new problem statement similar to same evaluation points"
- **Output:** `Live_Interview_AI_Collaboration_Guide.md`
- **Purpose:** Teach user HOW to architect with AI during live presentation, not just WHAT to present
- **Status:** ✅ COMPLETE - ready for interview use

---

## 🏗️ TECHNICAL ARCHITECTURE SUMMARY

### Scenario A: Research Use Case (Batch Processing)
**Architecture:** SQS + Lambda, image-as-unit processing

```
Client → API Gateway → Lambda (upload) → S3 (pre-signed URL)
                                      ↓
                                     SQS Queue → Lambda (processor)
                                                      ↓
                                            [OpenCV Pipeline]
                                                      ↓
                                                S3 (results) → Notify client
```

**Key Decisions:**
- ✅ Image-as-unit: Process entire pipeline per image (NOT step-as-unit with checkpointing)
- ✅ SQS + Lambda: Auto-scaling, AWS-native, simpler than DynamoDB polling
- ✅ Opt-in intermediate results: Only save if client requests (default: final only)

**Cost:** $3.44/month for 30 batches (5 images each, 4 steps, 5 sec/step)
**Performance:** 5 minutes per batch (parallel processing)

### Scenario B: Commercial SaaS
**Phased Approach:**

**Phase 1 (MVP): AWS Sub-Accounts**
- IAM boundary isolation between tenants
- Lambda runtimes: Node.js, Python, Go, Rust
- +75ms latency (acceptable for MVP)
- Cost: $269/month @ 100K executions

**Phase 2 (Scale): Hardened Containers**
- Trigger conditions: $10K revenue OR C++/R demand OR latency issues
- Firecracker/gVisor microVM isolation
- Any language support
- Advanced security hardening

**Year 3 Projections:**
- Infrastructure: $28K/month
- Revenue: $550K/month @ 10K users
- Net Margin: 71.7%

---

## 🎓 5-STEP INTERVIEW METHODOLOGY

This is the core system user will use during live presentation to solve NEW problems.

### STEP 1: Extract Important Facts (5 min)
**Prompt Template:**
```
I'm designing [SYSTEM] for [USE_CASE]. Here's the scenario:
[PASTE SCENARIO]

Help me extract IMPORTANT FACTS that will FORCE specific architectural decisions.
For each fact, explain WHICH decision it influences and WHY.
```

**Example Facts from Aperture:**
- Fact: "30 batches/month, 5 images/batch" → Forces cost-optimized design
- Fact: "4 sequential OpenCV steps" → Forces pipeline orchestration decision
- Fact: "Multi-tenant with custom code" → Forces isolation strategy decision

### STEP 2: Identify Decision Points (5 min)
**Prompt Template:**
```
Given these facts: [PASTE]

What are the 3-5 MOST IMPORTANT architectural decisions I need to make?
For each: why important, alternatives, tradeoffs to evaluate.
Prioritize by: (1) How hard to change later, (2) How much it constrains other decisions
```

**Key Decisions for Aperture:**
1. Queue Technology (SQS vs Kafka vs DynamoDB polling)
2. Unit of Work (image-as-unit vs step-as-unit)
3. Isolation Strategy (Sub-accounts vs Containers vs VMs)

### STEP 3: Generate Alternatives (10 min)
**Prompt Template:**
```
For [DECISION], I'm considering: [LIST 2-3 OPTIONS]

Add 2-3 MORE alternatives and create comparison table:
- Technology/Pattern, Pros (3-4), Cons (3-4), When best, When worst, Cost, Complexity
```

### STEP 4: Evaluate Tradeoffs (15 min)
**Prompt Template:**
```
I'm deciding between Option A and Option B.

Quantify tradeoffs: latency (P50/P95/P99), cost (1K/10K/100K users),
complexity (LOC, # services), failure modes, operational burden.

When is A better? When is B better?
```

**Critical Pattern:** "I accept X in exchange for Y"
- Example: "I accept +75ms latency in exchange for 80% cost reduction and 1-week faster TTM"

### STEP 5: Synthesize Final Design (10 min)
**Prompt Template:**
```
Create final design document:
- Architecture diagram (ASCII)
- Technology stack
- Rationale (I accept X in exchange for Y)
- Tradeoffs accepted
- Upgrade triggers
- Monitoring/debugging
- Cost estimate
```

---

## 🔑 KEY TECHNICAL INSIGHTS

### Why User's Architecture Was Superior

**DynamoDB Polling (Initial Approach) vs SQS + Lambda (User's Approach):**

| Aspect | DynamoDB Polling | SQS + Lambda | Winner |
|--------|-----------------|--------------|---------|
| Cost (30 batches/month) | $16.80/month | $3.44/month | SQS (5x cheaper) |
| Batch Time | 90 minutes (sequential) | 5 minutes (parallel) | SQS (18x faster) |
| Complexity | Polling logic + checkpointing | AWS-native event-driven | SQS (simpler) |
| Auto-scaling | Manual tuning needed | Built-in Lambda scaling | SQS (native) |

**Decision:** $0.40/year in wasted compute doesn't justify checkpointing complexity

### Phased Isolation Strategy

**Why Phase 1 = Sub-Accounts:**
- Team knows IAM/Lambda already
- 1 week implementation
- $269/month @ 100K executions
- Acceptable +75ms latency for MVP

**Why Phase 2 = Containers:**
- Clear migration triggers ($10K revenue, C++/R demand, latency issues)
- Measurable ROI before investment
- Any language support
- Advanced security when needed

---

## 📁 ALL DELIVERABLE FILES

### Primary Documents (Use These)

1. **`Aperture_Architecture_FINAL_INTEGRATED.md`** (146KB) ⭐ BASELINE ARCHITECTURE
   - Complete production-ready architecture for both scenarios
   - Cost breakdowns, diagrams, implementation roadmap
   - Use this as reference during interview when discussing Aperture baseline

2. **`Live_Interview_AI_Collaboration_Guide.md`** ⭐ METHODOLOGY & PROMPTS
   - 5-step methodology for solving NEW problems during live session
   - Ready-to-use prompt templates (copy-paste during presentation)
   - Practice scenarios with full walkthroughs
   - Cheat sheet for quick reference
   - **THIS IS THE PRIMARY TOOL FOR LIVE INTERVIEW**

### Supporting Documents (Background)

3. **`Technical_Debate_Session_Final.md`** (54KB)
   - Shows how technical disagreements resolve to consensus
   - Demonstrates thought process for decision-making
   - Useful for understanding WHY certain decisions were made

4. **`Analysis_Comparison_and_Integration.md`** (46KB)
   - Documents why user's approach was superior
   - Side-by-side comparison of architectures
   - Educational value for understanding tradeoff analysis

5. **`Aperture_Architecture_Assessment_COMPLETE.md`** (2,126 lines)
   - Initial solution (superseded)
   - Kept for historical reference only
   - Shows evolution of thinking

---

## 🎯 HOW TO USE DURING LIVE INTERVIEW

### Pre-Interview Prep
1. ✅ Read `Aperture_Architecture_FINAL_INTEGRATED.md` to understand baseline
2. ✅ Practice 5-step methodology from `Live_Interview_AI_Collaboration_Guide.md`
3. ✅ Print cheat sheet section for quick reference
4. ✅ Verify AI tool is set up and ready (ChatGPT, Claude, etc.)

### During Presentation - NEW Problem Given

**DO THIS:**
```
1. Read scenario carefully (2 min)
2. Use STEP 1 prompt: Extract facts → Get AI response
3. Use STEP 2 prompt: Identify decisions → Get AI response
4. Use STEP 3 prompt: Generate alternatives → Get AI response
5. Use STEP 4 prompt: Evaluate tradeoffs → Get AI response
6. Use STEP 5 prompt: Synthesize design → Present final architecture
```

**SHOW THIS PROCESS LIVE:** The interviewer wants to see you collaborate with AI in real-time, not just present pre-baked solutions.

### Advanced Techniques During Session

**If stuck:** "What am I NOT asking that I should be?"

**For completeness:** "What scenarios will break this design?"

**For innovation:** "How would [AWS/Google/Netflix] solve this?"

**For validation:** "Play devil's advocate against [DECISION] and find 3 reasons it could fail"

---

## 💡 CRITICAL SUCCESS FACTORS

### What Interviewer Is Looking For

1. **Structured Thinking:** Using systematic approach (5-step method) not ad-hoc
2. **Quantified Tradeoffs:** "I accept +75ms latency for 80% cost reduction" not "it depends"
3. **AI Collaboration:** Showing HOW to use AI as thinking partner, not just what AI outputs
4. **Phased Approach:** Start simple with migration triggers, not over-engineer upfront
5. **Business Alignment:** Connect technical decisions to business outcomes (TTM, cost, revenue)

### Common Pitfalls to Avoid

❌ **Don't:** Present pre-made solution without showing thinking process
✅ **Do:** Walk through 5-step methodology live with AI

❌ **Don't:** Say "it depends" without quantification
✅ **Do:** Quantify: latency, cost, complexity for each option

❌ **Don't:** Over-engineer for hypothetical future scale
✅ **Do:** Design for current needs with clear upgrade triggers

❌ **Don't:** Choose technology because "it's better"
✅ **Do:** Choose based on team knowledge + specific constraints

---

## 🔄 DECISION FRAMEWORK PATTERNS

### "I Accept X in Exchange for Y"

**Examples from Aperture:**
- "I accept +75ms latency in exchange for 80% cost reduction and 1-week faster TTM"
- "I accept no step-level retries in exchange for simpler architecture and <$0.40/year wasted compute"
- "I accept sub-account overhead in exchange for using team's existing Lambda expertise"

### Causal Fact Linking

**Pattern:** Fact → Forces Decision → Why

**Example:**
```
Fact: "30 batches/month @ 5 images each"
↓
Forces: Cost-optimized design
↓
Why: Low volume means fixed costs dominate, must minimize overhead
↓
Decision: SQS + Lambda (pay-per-use) over Kafka (fixed cluster costs)
```

### Phased Migration Triggers

**Pattern:** Start Simple → Define Trigger → Migrate When Triggered

**Example:**
```
Phase 1: AWS Sub-Accounts
  ↓
Trigger: $10K revenue OR C++/R demand OR latency issues
  ↓
Phase 2: Hardened Containers (Firecracker/gVisor)
  ↓
Trigger: Compliance requirement (SOC2/HIPAA)
  ↓
Phase 3: Full VM isolation
```

---

## 📊 COST REFERENCE (Quick Numbers)

### Scenario A (Research)
- **30 batches/month:** $3.44/month
- **Breakdown:** SQS ($0.24) + Lambda ($3.00) + S3 ($0.20)

### Scenario B (Commercial SaaS)
- **100K executions/month:** $269/month (Phase 1)
- **Year 1:** 1K users → $33K/month infra, $110K/month revenue
- **Year 3:** 10K users → $28K/month infra, $550K/month revenue (71.7% margin)

### Key Insight
User-uploaded code execution: 500ms × 1,792 MB = 896 MB-sec per execution

---

## 🚀 IMMEDIATE NEXT STEPS (If Needed)

### Optional Follow-Up Activities (NOT started, await user direction)

1. **Practice Session:** Run through 5-step methodology on new scenario together
2. **Mock Interview:** Simulate live presentation with timer
3. **Cheat Sheet Refinement:** Condense to one-page format
4. **Custom Prompts:** Adjust templates to match user's communication style
5. **Architecture Review:** Walk through baseline one more time

**Current Status:** All requested work COMPLETE. User has baseline architecture + methodology/prompts for live session.

---

## 🎓 LEARNING FROM THIS SESSION

### Architectural Lessons

1. **Cost Calculations Beat Intuition:** User's quantified approach (SQS $3.44 vs DynamoDB $16.80) beat architectural "best practices"
2. **Simplicity Has Value:** Avoiding $0.40/year waste doesn't justify checkpointing complexity
3. **Phase Over Perfect:** Sub-accounts → Containers beats "containers from day 1" (team knowledge + TTM)
4. **Business Constraints Trump Technology:** 30 batches/month + 1-week deadline forced Lambda over Kubernetes

### Interview Prep Lessons

1. **Methodology > Memorization:** 5-step framework works for ANY problem, not just Aperture
2. **Show, Don't Tell:** Interviewer wants to see collaboration process, not just final answer
3. **Quantify Everything:** "±75ms latency, 80% cost reduction" beats "good tradeoff"
4. **Accept Tradeoffs:** Every decision has downsides - name them explicitly

---

## 📝 RESTORATION CHECKLIST

To fully restore context in new session, provide:

- [x] This `CONTEXT_RESTORATION.md` file
- [x] `Aperture_Architecture_FINAL_INTEGRATED.md` (baseline architecture)
- [x] `Live_Interview_AI_Collaboration_Guide.md` (methodology & prompts)
- [ ] Original assessment PDFs (if needed for reference)

**Restoration Command for AI:**
```
Read these files to understand full context:
1. CONTEXT_RESTORATION.md (this file - overview)
2. Aperture_Architecture_FINAL_INTEGRATED.md (baseline architecture)
3. Live_Interview_AI_Collaboration_Guide.md (interview methodology)

User is preparing for live interview where they'll design solutions with AI as brainstorming partner.
```

---

**END OF CONTEXT RESTORATION DOCUMENT**
