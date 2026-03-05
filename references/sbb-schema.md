# Shaped Bet Brief — Full Schema

This is the complete template structure for an SBB. Scale to the bet tier.

## Required Sections by Tier

### T3 (Incremental) — Quick Brief
```
Required:
- 0 Bet Tier, Shaped by, Tier confirmed by
- 1.1 One-Screen Summary (all fields including strategic context, pre-mortem)
- 3.4 Agent Boundary Block
- 3.5 Agent Tickets (1-4)
- 3.6 Execution Contract

Optional (include if present):
- 3.2 Runnable First Slice
- 3.3 Proof Plan
- 4 Open Items
```

### T2 (Tactical) — Standard Brief
```
Required:
- 0 Bet Tier, Shaped by, Tier confirmed by
- 1.1 One-Screen Summary (including strategic context, pre-mortem)
- 1.2 The Pitch (Problem, Appetite, Shaped Solution, Rabbit Holes, No-Gos)
- 1.3 Discovery & Evidence
- 1.6 Experience Bar
- 1.7 Bet Review Protocol
- 1.10 Constraints & Dependencies
- 2 Usage Scenarios (2-4)
- 3.1 Milestone Slices
- 3.2 Runnable First Slice
- 3.3 Proof Plan
- 3.4 Agent Boundary Block
- 3.5 Agent Tickets
- 3.6 Execution Contract
- 3.8 Measures
- 4 Open Items

Optional:
- 1.4 PR/FAQ
- 1.5 Why We Deserve to Win
- 1.8 Second-Order Effects & Anti-Gaming
- 1.9 Packaged Practice
- 3.7 Delete the Process
```

### T1 (Strategic) — Full Brief
```
All sections required, including:
- 0 Bet Tier, Shaped by, Tier confirmed by
- 1.1 One-Screen Summary (including strategic context, pre-mortem)
- All sections 1.2 through 1.10
- 2 Usage Scenarios (3-7, with Tested-with field)
- All sections 3.1 through 3.8
- 4 Open Items
```

---

## The Template

# [Bet Name] — Shaped Bet Brief

## 0 — Bet Tier

| Tier | Description | What to produce |
|------|-------------|-----------------|
| **T1 — Strategic** | New capability, new market, high uncertainty, multi-cycle appetite | Full brief (all sections) |
| **T2 — Tactical** | Enhancement to existing capability, moderate uncertainty, 1–2 cycle appetite | Standard brief |
| **T3 — Incremental** | Small improvement, low uncertainty, sub-cycle appetite | Quick brief (1.1 + Section 3) |

State the tier and one sentence explaining why.

**Shaped by:** [names — PM, design lead, tech lead]
**Tier confirmed by:** [name outside the immediate team]

---

## 1 — Context

### 1.1 One-Screen Summary

Each field: one sentence max. This section must stand alone.

- **What we're building:**
- **Who it's for:**
- **Strategic context** (which strategy objective this bet serves):
- **The bet:** We believe [capability] will [outcome] for [segment] because [mechanism].
- **Appetite** (cap, not a schedule — governs every decision below):
- **Bet review point** (when we inspect evidence and decide: continue / iterate / kill):
- **Riskiest assumption** (the single thing most likely to invalidate the bet):
- **If this bet fails, the most likely reason is** (pre-mortem — political, organizational, market, not just technical):
- **Discovery evidence** (what we did to learn — interviews, prototypes, data, or "none yet"):
- **Runnable first slice** (smallest thing we can ship to start learning):
- **What we refuse to do** (explicit exclusions):

### 1.2 The Pitch (center of gravity)

Write as a short narrative that makes the case. The pitch should persuade, not just inform.

**Problem**
- The user's problem (specific, observable, not an internal goal):
- Why it matters now (what changed — market, technology, customer pain, strategic window):

**Appetite**
- Non-negotiable cap (time, investment, complexity ceiling):
- What "done enough" means within this cap:
- What we'd cut first if we hit the cap:

**Shaped Solution**
- Fat-marker sketch (key surfaces, flow, interactions — rough, not a spec):
- Alternatives we considered and why we chose this shape:
- Key tradeoffs we're accepting:

**Rabbit Holes + Circuit Breakers** (canonical home)
- For each rabbit hole:
  - What it is:
  - Why it's risky:
  - Circuit breaker (specific condition that triggers stop-and-ask):

**No-Gos** (canonical home)
- Explicit exclusions (features, refactors, dependency upgrades, scope expansions we will not do):

### 1.3 Discovery & Evidence

- **What we did** (customer interviews, prototype tests, data analysis, competitive research, or "nothing yet — this is the gap"):
- **What we found** (patterns, quotes, data points — cite specifics):
- **Other opportunities considered** (what else we could address, one-line reason we chose this one):
- **Riskiest assumptions** (ranked):
  1. Assumption — evidence for / evidence against — how we'd test it
  2. ...
- **Cheapest test of the riskiest assumption** (may not be a product slice — could be a customer conversation, Wizard-of-Oz, concierge test, or data analysis):
- **Opportunity considered** (the user need/pain this addresses — not just the solution):
- **Discovery artifact** (optional — link to Miro, FigJam, Notion if team maintains one):

### 1.4 PR/FAQ (optional for T2, skip for T3)

**Press Release (future tense, max 8 sentences)**
Customer + moment → new capability → benefit → why it matters.

**FAQs (max 8, only hard questions)**
If a FAQ has an obvious answer, cut it.

### 1.5 Why We Deserve to Win (T1 only)

- Unique advantage (distribution, workflow position, data, taste, speed, primitives):
- What competitors would struggle to replicate:
- The wedge we can own:

### 1.6 Experience Bar

- What "great" feels like (1–3 crisp statements):
- Trust breakers (things that must not happen):
- Craft bar (what "polished" means for this specific bet):
- Service readiness (what CX/support needs to help users):

### 1.7 Bet Review Protocol

- **Review point(s):** When we look at evidence:
- **Evidence we'll inspect:** Leading/lagging indicators plus qualitative signal:
- **Decision framework:**
  - Signal that says "double down":
  - Signal that says "iterate the approach":
  - Signal that says "kill the bet":
  - What we do when signal is mixed (most common case — be specific):
- **Who decides:** Name the person or group:

### 1.8 Second-Order Effects & Anti-Gaming (T1 only)

- Local wins that could cause global harm:
- Metrics vulnerable to gaming or misread:
- Cross-team outcomes that must not regress:
- When trust overrides metric gains:

### 1.9 Packaged Practice (T1 only)

- What habit does this create for users?
- What habit does this break?
- Connection to bet mechanism (how this habit drives the outcome in the bet statement):
- Where it clashes with current workflows:

### 1.10 Constraints & Dependencies (canonical home)

- **Constraints** (privacy, compliance, platform, technical, timeline if real):
- **Assumptions** (labeled, referenced from 1.3):
- **Dependencies** (teams, services, vendors):
- **Wait time** (reviews, approvals, external blockers — separate from build work):

---

## 2 — Usage Scenarios

3–7 for T1, 2–4 for T2. Skip for T3. Each: specific person, specific moment, specific job. Capability → benefit language.

### Scenario Template

**Scenario # — [moment-based title]**
- **Person:** Name, role, company archetype
- **Trigger:** What just happened that creates the need
- **Job:** What they're trying to accomplish
- **Current pain:** How they do it today and why it hurts
- **New capability:** Binary — "can now [do X]"
- **Benefit:** What they stop doing, stop worrying about, or start feeling
- **Observable success:** How you'd know it worked watching over their shoulder
- **Failure modes:** What would feel broken, untrustworthy, or "off"
- **Tested with:** [customer name/segment, or "not yet — projected (test before Milestone 2)"]
- **Go-to-market hook** (1–2 sentences, capability → benefit)

### Counter-Scenarios (required if risk is non-trivial)

- Where this should NOT be used:
- What the product should do instead (refuse, warn, route elsewhere):

---

## 3 — Milestones & Execution

**Note on audience:** The boundary block (3.4) and ticket structure (3.5) are designed for AI agent execution. Human engineers should use these as context for review and collaboration, not as constraints on their own judgment.

### 3.1 Milestone Slices (2–6, de-risk first)

**Milestone # — [name]**
- **Name:**
- **What we prove:**
- **Scope** (in / out):
- **Risk removed:**
- **Hill position:** uphill / top / downhill
- **Ship criteria:**
- **Proof artifact:**
- **Effort** (optional): ~N cycles or ~X–Y hours
- **Wait time** (only if real):

### 3.2 Runnable First Slice

- Smallest end-to-end slice that teaches us something:
- What we stub, fake, or hardcode:
- One command or one action to run it:
- What it teaches us (connected to riskiest assumption from 1.3):
- Artifact that proves it worked:
- Single blocker if not runnable today:

### 3.3 Proof Plan

**Pre-ship gates**
- Golden tasks:
- Automated tests:
- Rubric checks (if subjective):
- Ship thresholds:

**Telemetry**
- Events/metrics emitted:
- KPIs derived:
- Review loop:

**Drift + Rollback**
- Drift signals:
- Response playbook:
- Rollback triggers + procedure:

### 3.4 Agent Boundary Block

```yaml
boundaries:
  in_scope_paths: []
  forbidden_paths: []
  allowed_commands: []
  forbidden_commands: []
  allowed_dependencies: []
  forbidden_dependencies: []
  refactor_policy: ""

circuit_breakers:
  - trigger: ""
    action: "stop and ask"

no_gos:
  - ""

constraints:
  - ""
```

### 3.5 Agent Tickets (3–12)

**Ticket [A] — [name]**
- **Objective:**
- **Done when** (tests, evals, observable output):
- **Boundary references:** (points to 3.4)
- **Review focus** (what humans must scrutinize):
- **Circuit breaker** (when the agent must stop and ask):

### 3.6 Execution Contract

- **Execution mode:** worktree / cloud sandbox / hybrid
- **Plan step:** agent proposes file changes + approach before acting
- **Approve step:** who approves boundaries, diffs, ship decisions
- **Act step:** implement tickets, run gates, produce PRs
- **Quality gates:** lint, tests, evals must pass before merge
- **Security policy:** no secrets in logs, scoped credentials, network rules
- **Runaway stop rule:** max attempts before halt-and-report

### 3.7 Delete the Process (required)

- Steps/handoffs removed:
- New minimal loop:
- What tooling replaces:
- Meetings that become optional or disappear:

### 3.8 Measures

- **Leading indicators** (1–3, observable within days/weeks):
- **Lagging indicator** (1, the real outcome):
- **Guardrails** (trust, quality, cost, latency, support load — things that must not regress):

---

## 4 — Open Items (always present)

### Decisions Made
- Decision — rationale — date — who decided

### Open Questions (Blocking)
- Question — owner — needed by when

### Open Questions (Non-Blocking)
- Question — owner

### Next Actions
- Action — owner — date if known

---

## Optional Appendices

- **A) Journey Map** — only if scenarios cross support, policy, trust/safety boundaries
- **B) UX States & Edge Cases** — only for complex UI
- **C) API / Data Contracts** — only for high integration risk
- **D) Eval Bundle** — only for large AI surfaces
