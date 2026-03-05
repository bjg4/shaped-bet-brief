# SBB Bet Review Protocol — Grounded Assessment Against Reality

Use this guide when conducting a bet review. Unlike panel review (which assesses the quality of thinking before execution), bet review assesses the **quality of the bet against what actually happened** — grounded in the codebase, decision logs, test results, and all artifacts produced during execution.

## What Makes This Different

A status update: "We shipped 4 of 7 tickets."
A bet review: "We shipped 4 of 7 tickets. Here's what the evidence tells us about whether the bet is working, and whether we should continue, iterate, or stop."

The bet review is the moment described in Section 1.7. Cutler says the value of a bet isn't in making it — it's in reviewing it honestly.

## Evidence Gathering

Before the review, gather everything available. The agent has unique access to the full context of work done.

### From the Codebase
- What was actually built? (Diff against the starting point)
- Does the current state match the shaped solution from 1.2?
- Were there deviations? Where and why?
- What's the code quality? (Tests passing, lint clean, no shortcuts taken)

### From Decision Logs
- Read `decisions/` directory if it exists
- What decisions were made during execution?
- Were any decisions forced by surprises (scope discovery, constraint discovery)?
- Do the decisions trace a coherent narrative, or are there pivots that weren't captured?

### From Ticket Completion Reports
- What observations were noted about the riskiest assumption?
- Were any circuit breakers triggered? What was learned?
- Was scope expanded? Where and why?
- What did the runnable first slice teach us?

### From Tests and Quality Gates
- What passes? What fails? What's missing?
- Do the golden tasks from 3.3 produce expected outputs?
- Are the proof artifacts (eval reports, demos, dashboards) produced and passing?

### From Telemetry (if instrumented)
- Are the events/metrics from 3.3 being emitted?
- What do leading indicators show?
- Is there any drift signal?

### From User/Customer Signal (if available)
- Usage data, support tickets, feedback
- Customer conversations since the bet started
- Sales feedback, deal outcomes

## Assessment Framework

### 1. Measures Assessment (Section 3.8)

For each measure defined in the SBB:

**Leading indicators:**
- What's the current value?
- What was the expected trend?
- Is reality matching expectation?

**Lagging indicator:**
- Is there any early signal on the real outcome?
- If too early to tell, when will we have signal?

**Guardrails:**
- Has anything regressed? (Trust, quality, cost, latency, support load)
- Were any guardrails not instrumented? (That's a finding in itself)

### 2. Bet Hypothesis Assessment (Section 1.1)

The bet statement: "We believe [capability] will [outcome] for [segment] because [mechanism]."

Assess each element:
- **Capability:** Was it delivered? Fully or partially?
- **Outcome:** Any evidence of the outcome occurring? (Even weak signal counts)
- **Segment:** Are the right users engaging? Or different users?
- **Mechanism:** Is the causal link holding? Or is the outcome happening for different reasons? Or not happening despite the capability being present?

### 3. Riskiest Assumption Assessment

- Was it tested? (If not, why not?)
- What did we learn?
- Is it confirmed, challenged, or still unknown?
- Has a new riskiest assumption emerged?

### 4. Pre-Mortem Check

- The brief said "if this bet fails, the most likely reason is [X]"
- Is X showing signs of materializing?
- Has a new failure mode emerged that wasn't in the pre-mortem?

### 5. Execution Health

- Tickets completed vs. remaining
- Circuit breakers triggered (count and nature)
- Scope changes (count, direction — growth or cuts)
- Quality gate status
- Decision log coherence — does the trail make sense?

## Applying the Decision Framework (Section 1.7)

The SBB defines signals for each decision:

### Double Down
- What does "double down" signal look like in 1.7?
- Is the evidence matching? Be specific about which evidence.

### Iterate
- What does "iterate" signal look like?
- If iterating, what specifically would change? (Not "try harder" — what would be different about the approach?)

### Kill
- What does "kill" signal look like?
- Is the evidence there? Be honest.
- What would be preserved or salvaged?

### Mixed Signal (most common)
- The SBB should define what to do with mixed signal (1.7)
- Apply that protocol specifically
- If the mixed-signal protocol is vague, flag this as a finding — the team needs a clearer decision framework

## The Review Report

Use the structured format from the SKILL.md. Key principles:

- **Ground every claim in specific evidence.** "Ticket 3 revealed that the API integration takes 4x longer than estimated" not "the work is taking longer than expected."
- **Distinguish between evidence and interpretation.** "Usage is at 12 daily active users (evidence). This is below the 50 DAU target at this point in the bet (context). This could indicate low demand or poor discoverability (interpretations)."
- **Name what you don't know.** Missing telemetry, untested assumptions, and absent customer signal are findings, not gaps to skip over.
- **Make the recommendation actionable.** "Continue" is not a recommendation. "Continue with adjusted scope: cut tickets 6-7, add instrumentation for [metric], schedule customer interviews before Milestone 3" is a recommendation.

## When to Run a Bet Review

- At the review points defined in Section 1.7
- When a circuit breaker triggers that raises bet-level questions
- When Mode 4 (Evolve) produces a bet-level impact assessment
- When the user asks "how are we tracking?"
- Between milestones, as a checkpoint
- When the pre-mortem scenario shows signs of materializing

## What Happens After

The bet review produces a recommendation. The decision authority named in Section 1.7 "Who decides" makes the call. Possible outcomes:

1. **Continue** — the bet is tracking. Keep executing tickets. (Note: even "continue" should come with specific observations and any adjustments.)
2. **Iterate** — the bet hypothesis is still viable but the approach needs to change. This may require updating the SBB (Mode 4: Evolve) and possibly reshaping tickets.
3. **Kill** — the evidence says this bet won't produce the outcome. Document what was learned. Salvage what's valuable. Free up the appetite for a different bet.
4. **Extend** — the bet needs more time/evidence before a decision can be made. This is valid but dangerous — specify what evidence will arrive and by when, or it becomes indefinite deferral.

Every outcome should be logged in the Decisions Made section of the SBB (Section 4).
