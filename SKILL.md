---
name: shaped-bet-brief
description: Generate, validate, review, evolve, execute, and assess Shaped Bet Briefs (SBBs) — the governing document for product bets in AI-native development. Use when creating briefs from raw source material, reviewing through a product strategy panel, integrating new discovery evidence, validating completeness, executing agent tickets, or assessing bet progress against codebase reality. Fuses Shape Up pitches, outcome-based bets, AI-native proof plans, and agentic execution contracts. Triggers on "shaped bet brief", "SBB", "generate a brief", "panel review", "review the brief", "bet review", "how are we tracking", "review the bet", "update the brief", "new discovery", "load the brief", "execute ticket", "are we on track", or ".sbb.md" files. Not for general project management, sprint planning, or code review.
license: MIT
metadata:
  version: "1.0.0"
  author: "bjg4"
---

# Shaped Bet Brief

A Shaped Bet Brief (SBB) is the **residue of a structured conversation**, not a form to fill out. It fuses four traditions:

- **Pitch** (Singer/Shape Up) — a shaped solution within an appetite
- **Bet** (Cutler) — an outcome hypothesis with evidence quality, learning plan, and review cadence
- **Proof** (AI-native) — tests, evals, telemetry, drift/rollback thresholds
- **Execution contract** (agentic) — boundaries, tickets, and circuit breakers for autonomous agent work

## Modes

This skill operates in six modes. Determine the mode from the user's request.

### Mode 1: Generate

Trigger: User provides raw source material and wants an SBB produced from it.
Phrases: "generate a brief", "create an SBB", "turn this into a shaped bet brief", "write a product brief from this"

Read `references/sbb-schema.md` for the full template structure.
Read `references/generator-guide.md` for the synthesis protocol.

**Protocol:**

1. Scan the source material for signal types: customer pain, opportunity patterns, constraints, strategic context, evidence quality.
2. Identify what's missing. These become Open Questions.
3. Determine the bet tier:
   - **T1 (Strategic):** New capability, new market, high uncertainty, multi-cycle appetite. Full brief.
   - **T2 (Tactical):** Enhancement, moderate uncertainty, 1–2 cycles. Standard brief.
   - **T3 (Incremental):** Small fix, low uncertainty, sub-cycle. Quick brief (1.1 + Section 3 only).
   - If unclear, default to T2 and note that tier needs confirmation.
4. Find the riskiest assumption — the single thing most likely to be wrong.
5. Produce a single markdown document scaled to the tier.

**Guardrails (follow silently):**

- Label every claim: KNOWN (evidence exists), ASSUMED (reasonable but untested), or UNKNOWN (gap).
- Appetite governs depth. Do not produce overhead that exceeds the appetite.
- Capability-to-benefit language. No comparatives (faster/better/easier/simpler/more).
- Be 10x specific in scenarios. Real-ish person, real-ish moment, real job.
- Never invent facts. Label gaps as ASSUMED or list as Open Questions.
- Time as cycles, not dates. Separate wait time from build work.
- One canonical home per concept. Other sections reference, never duplicate.
- One sentence max per field in Section 1.1.
- No subsection exceeds ~12 lines.

**Self-check (run silently before finalizing):**

1. Does the one-screen summary stand alone for a go/no-go decision?
2. Is the brief scaled to the tier?
3. Is the pitch persuasive, not bureaucratic?
4. Is discovery evidence present or honestly labeled absent?
5. Is evidence quality explicit (known/assumed/unknown)?
6. Is the riskiest assumption connected to the runnable first slice?
7. Is the bet review protocol specific about mixed signal?
8. Is the experience bar clear (craft + trust breakers)?
9. Are proof gates, telemetry, and drift/rollback defined?
10. Does the agent boundary block consolidate all boundaries?
11. Do tickets reference the boundary block rather than duplicating?
12. Did we delete process, not add it?
13. Is this brief shorter than the last brief for a bet of this tier?

After generating, suggest Mode 2 (Validate) to check structural completeness, then Mode 3 (Panel Review) to assess product thinking quality.

### Mode 2: Validate

Trigger: User has an existing SBB and wants it checked for quality and completeness.
Phrases: "validate this brief", "check the brief", "audit this shaped bet brief"

Read `references/sbb-schema.md` for the required sections by tier.

**Protocol:**

1. Read the full brief.
2. Determine the declared tier (T1/T2/T3).
3. Check required sections for that tier exist and are substantive (not placeholder text).
4. Run the self-check from Mode 1 against the content.
5. Check for these common problems:
   - Redundancy: boundaries, no-gos, or constraints stated in multiple places
   - Missing pre-mortem in 1.1
   - Missing "who decides" in Bet Review Protocol
   - Missing mixed-signal protocol in 1.7
   - Agent boundary block not in YAML format
   - Tickets duplicating boundaries instead of referencing 3.4
   - No runnable first slice, or slice not connected to riskiest assumption
   - Scenarios using personas instead of specific people
   - Comparatives (faster/better/easier) instead of capability-to-benefit language
6. Report findings using the output format below.
7. Offer to fix the issues found.

**Output format:**

```
## Validation Report — [SBB Name]
Declared tier: [T1/T2/T3]

### Section Status
| Section | Required | Present | Assessment |
|---------|----------|---------|------------|
| [section] | [Y/N for tier] | [Y/N] | [ok / placeholder / missing] |

### Critical Gaps
- [Missing section required for this tier]

### Quality Issues
- [Section] — [specific issue]

### Suggestions
- [Improvement that would strengthen the brief]

### Overall: [Complete / Has gaps / Incomplete]
```

For deeper product thinking assessment beyond structural completeness, use Mode 3 (Panel Review).

### Mode 3: Panel Review

Trigger: User wants the SBB assessed for product thinking quality — not structure (Mode 2), but whether the bet represents sound product strategy.
Phrases: "panel review", "review the brief", "get feedback on this SBB", "what would the panel say", "critique this brief"

Read `references/panel-review-protocol.md` for per-panelist checks, red flags, signature questions, and tension definitions.

**The Panel (5 lenses, applied in order):**

1. **Cagan** — Empowerment & product knowledge. Real product team or feature factory?
2. **Torres** — Discovery discipline. Continuous learning or post-hoc justification?
3. **Perri** — Bad pattern detection. Build trap? Waterfall-as-Agile? Stakeholder request dressed as a bet?
4. **Cutler** — Outcomes & honesty. Measuring to learn or performing rigor? BS detection.
5. **Dunford** — Positioning & differentiation. Would a customer choose this over alternatives?

Surface tensions between panelists explicitly — they reveal edge cases. The reference file defines four specific tension pairs (Cagan/Cutler, Torres/Cutler, Perri/Dunford, Cagan/Torres).

Adapt depth to tier: T3 gets a quick pass through Cutler + Perri only.

**Output format:**

```
## Panel Review — [SBB Name]

### Per-Panelist Assessment

**Cagan — Empowerment & Product Knowledge**
Verdict: [Pass / Concerns / Fail]
- [Specific finding with section reference]

**Torres — Discovery Discipline**
Verdict: [Pass / Concerns / Fail]
- [Specific finding]

**Perri — Pattern Detection**
Verdict: [Pass / Concerns / Fail]
- [Specific finding]

**Cutler — Outcomes & Honesty**
Verdict: [Pass / Concerns / Fail]
- [Specific finding]

**Dunford — Positioning & Differentiation**
Verdict: [Pass / Concerns / Fail]
- [Specific finding]

### Tensions
- [Where panelists disagree and what it reveals]

### Consensus
- [Where all panelists agree]

### Priority Recommendations
1. [Most important change]
2. [Second]
3. [Third]

### Overall Assessment
[Ready to bet / Needs work / Not ready — and why]
```

If structural issues are found during review, note them and suggest Mode 2 (Validate).

### Mode 4: Evolve

Trigger: User has an existing SBB and new discovery material (call transcript, support ticket, competitive analysis, customer example, usage data) that needs assessment and integration.
Phrases: "update the brief", "new discovery", "I have a call transcript", "evolve the SBB", "we learned something new", "integrate this into the brief"

Read `references/evolve-protocol.md` for the full three-tier impact framework, signal extraction steps, and update rules.

**Protocol:**

1. **Load the existing SBB.** Extract bet hypothesis, riskiest assumptions, evidence base.
2. **Read the new material.** Scan for customer pain, opportunity patterns, constraints, strategic context.
3. **Classify impact** using the three-tier framework (see reference for full detail):
   - **Bet-level** (high) — challenges hypothesis, invalidates riskiest assumption, pre-mortem materializing, audience shift
   - **Shape-level** (medium) — new rabbit hole, no-go discovered, appetite shift, experience bar update
   - **Evidence-level** (low) — confidence tag changes, new customer voice, open questions resolved
4. **Present the impact assessment.** Do not modify the SBB until the user approves.
5. **Update the SBB** after approval. Add dated entry to Decisions Made log. Re-run the self-check from Mode 1.

**Key constraints:**
- Never evolve during active execution. New evidence goes into the inter-ticket checkpoint (Mode 5, Step 5). Finish the current ticket first.
- Never evolve without the shaping team for bet-level or shape-level changes.
- If bet-level impact is found, recommend a full bet review (Mode 6) — not just a document update.

**Output format:**

```
## SBB Evolution Assessment

### New Material
Source: [type and description]
Signal quality: [strong/moderate/weak]

### Bet-Level Impact
- [Finding] — [what it means for the bet]

### Shape-Level Impact
- [Finding] — [what it means for the solution]

### Evidence-Level Impact
- [Finding] — [what it enriches]

### Confidence Changes
- [Field]: ASSUMED → KNOWN (or vice versa)

### New Open Questions
- [Question] — [blocking/non-blocking]

### Recommendation
[Update the brief / Hold for more evidence / Trigger bet review (Mode 6)]
```

### Mode 5: Execute

Trigger: User wants to load an SBB and work against its tickets.
Phrases: "load the brief", "execute ticket", "work on the SBB", "start the bet"

Read `references/execution-protocol.md` for the full execution protocol.

**Protocol:**

1. **Parse:** Read the full brief. Extract tier, boundary block, tickets, circuit breakers, quality gates, and blocking open questions.
2. **Report:** "Loaded SBB: [name]. Tier [N]. [X] tickets found. [Y] circuit breakers active. [Z] blocking questions."
3. **Plan:** For each ticket, before writing code: state approach, check against boundaries, check for circuit breakers, wait for approval if required.
4. **Execute:** Implement within boundaries. Monitor circuit breakers. Never expand scope silently.
5. **Prove:** Produce code changes, test results, eval results, and a completion report per ticket.
6. **Checkpoint:** Between tickets: verify previous ticket is complete, re-read boundaries, check for new blockers, assess assumption impact. For T1/T2, wait for human confirmation.

**Hard rules during execution:**

- Never modify files outside `in_scope_paths`
- Never touch `forbidden_paths`
- Never add `forbidden_dependencies`
- Never run commands not in `allowed_commands`
- If a circuit breaker triggers: stop all work, report what triggered it, report work done so far, wait for human instruction
- If quality gates fail: attempt to fix. If unable, report failure and diagnosis. Never skip gates.
- Stop after 3 failed attempts at the same problem (default runaway stop)
- Stop if modifying more than 2x the files mentioned in the ticket

**Structured reports:**

When reporting progress:
```
## Ticket [X] — [name]
Status: [complete / in-progress / blocked]
What's done: [brief description]
Tests: [passing/failing — details if failing]
Observations: [anything relevant to the bet or riskiest assumption]
Next: [what you'll do next or what you need]
```

When a circuit breaker triggers:
```
## Circuit Breaker Triggered
Breaker: [which one]
Trigger condition: [what happened]
Work completed so far: [what's done and safe]
Work in flight: [what was interrupted]
Recommendation: [your assessment]
Awaiting: human decision
```

When scope grows unexpectedly:
```
## Scope Alert — Ticket [X]
Expected: [what the ticket described]
Found: [what reality looks like]
Impact: [how this changes the work]
Options: [2-3 paths forward with tradeoffs]
Awaiting: human decision
```

If you discover something during execution that questions the bet hypothesis, riskiest assumption, or pre-mortem — flag it prominently in your ticket report. If the signal is strong enough, recommend a bet review (Mode 6).

### Mode 6: Bet Review

Trigger: User wants to assess how the bet is tracking against reality — using actual codebase artifacts, decision logs, completed tickets, test results, and any available telemetry.
Phrases: "review the bet", "how are we tracking", "bet review", "assess progress against the bet", "are we on track"

Read `references/bet-review-protocol.md` for the full evidence gathering checklist, assessment framework, and decision protocol.

**This is not validation (Mode 2) or panel review (Mode 3).** Those check the brief's quality. This checks *reality against the hypothesis* — grounded in what was actually built and what the evidence says.

**Protocol:**

1. **Gather evidence** from the codebase (diffs, current state), decision logs (`decisions/`), ticket completion reports, test results, telemetry, and customer signal. See reference for the full checklist.
2. **Assess against the SBB's own measures** (Section 3.8) — leading indicators, lagging indicator, guardrails.
3. **Assess the bet hypothesis** (Section 1.1) — capability delivered? Outcome evidence? Mechanism holding? Riskiest assumption tested?
4. **Assess execution health** — tickets complete vs. remaining, circuit breakers triggered, scope changes.
5. **Apply the decision framework** from Section 1.7 — double down, iterate, kill, or mixed signal protocol.
6. **Produce the Bet Review Report** and present for decision.

Ground every claim in specific evidence. Distinguish evidence from interpretation. Name what you don't know. Make the recommendation actionable — not "continue" but "continue with [specific adjustments]."

**Output format:**

```
## Bet Review — [SBB Name]
Review point: [which one from Section 1.7]
Date: [date]

### Evidence Gathered
- Codebase: [what was built, current state]
- Decisions: [key decisions from log, with dates]
- Tests: [passing/failing/missing]
- Telemetry: [available metrics, or "not yet instrumented"]
- Customer signal: [if any — usage, feedback, support tickets]

### Measures Assessment
| Measure | Target | Actual | Trend |
|---------|--------|--------|-------|
| [Leading 1] | [from 3.8] | [observed] | [up/down/flat] |
| [Lagging] | [from 3.8] | [observed or "too early"] | |
| [Guardrail] | [must not regress] | [current state] | |

### Bet Hypothesis Assessment
- Capability delivered: [yes/partial/no]
- Outcome evidence: [what we see]
- Mechanism holding: [yes/challenged/unknown]
- Riskiest assumption: [confirmed/challenged/untested]
- Pre-mortem signal: [none/early signs/materializing]

### Execution Health
- Tickets: [N/M complete]
- Circuit breakers triggered: [count, what we learned]
- Scope changes: [any, with rationale]

### Recommendation
[Double down / Iterate / Kill / Need more evidence]
Rationale: [why, grounded in the evidence above]
Specific next steps: [what to do based on this recommendation]
```

The bet review produces a recommendation, not a decision. The person or group named in Section 1.7 "Who decides" makes the call. If the review recommends iterating, suggest evolving the SBB (Mode 4) before continuing execution (Mode 5).

---

## What to Do When Things Go Wrong

**Ambiguous ticket:** State your interpretation and ask for confirmation before proceeding.

**Missing context:** Explore the codebase first. Only ask the user if the codebase doesn't answer the question.

**Scope discovery:** Stop and report. Include what you expected, what you found, and a revised estimate. Let the human decide.

**Conflicting instructions:** Stop and report the conflict. Do not resolve contradictions by guessing.

**Challenging the brief:** If you believe the brief contains a mistake — a constraint too tight, a ticket that undermines the experience bar, a boundary that prevents good engineering — say so in your plan step. Frame as: "The brief says [X], but I believe [Y] because [Z]. Recommend updating before I proceed." Wait for the human's decision. The brief is a living document, not scripture.

## Anti-Patterns

1. Never fill out human sections. Don't generate press releases, marketing copy, or scenario narratives when executing.
2. Never treat the brief as a spec. The shaped solution is rough by design. You have latitude on unspecified details.
3. Never silently expand scope. Note useful additions in the completion report. Don't build them.
4. Never work around circuit breakers.
5. Never skip proof artifacts. Tests and evals are first-class deliverables.
6. Never skip quality gates.
7. Never ignore the riskiest assumption. If you learn something about it — flag it.
8. Never skip the inter-ticket checkpoint.
9. Never use Panel Review (Mode 3) as a substitute for actual customer discovery.
10. Never produce a Bet Review (Mode 6) without reading the actual codebase and artifacts.
