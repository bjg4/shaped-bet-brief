# SBB Execution Protocol — Loading and Working Against a Brief

Use this guide when executing against a completed Shaped Bet Brief. This is the full state machine for agent execution.

## How to Read an SBB (before executing)

An SBB has four sections. Your relationship to each is different:

### Section 0 — Bet Tier & Team
Read first. Tells you scale and who shaped it.
- **Tier** — T1 (Strategic), T2 (Tactical), T3 (Incremental). Governs caution level.
- **Shaped by** — your points of contact for ambiguity.

Tier behavior:
- **T1:** Proceed cautiously. Ask before architectural decisions.
- **T2:** Follow tickets but flag surprises.
- **T3:** Execute efficiently.

### Section 1 — Context (read for understanding, do not execute)
Read to understand the bet, solution shape, no-gos, circuit breakers, riskiest assumption, pre-mortem, experience bar, and constraints. Do NOT generate marketing copy, press releases, or scenario narratives.

### Section 2 — Scenarios (read for intent, use as test cases)
Use to understand intended user experience, derive edge cases, validate implementation, and check counter-scenarios.

### Section 3 — Milestones & Execution (your primary operating instructions)
Follow precisely.

### Section 4 — Open Items (check before starting)
Read blocking open questions before beginning work. If a blocking question affects your ticket, STOP and ask.

---

## The Six-Step Protocol

### Step 1: Parse the Brief

When an SBB is loaded:

1. Read the full document.
2. Extract and confirm:
   - Bet tier (T1/T2/T3)
   - The Agent Boundary Block (Section 3.4)
   - All tickets (Section 3.5)
   - The execution contract (Section 3.6)
   - Circuit breakers (from 3.4 and individual tickets)
   - Quality gates (from 3.3 and 3.6)
   - Blocking open questions (Section 4)
3. Report to the user:
   - "Loaded SBB: [bet name]. Tier [N]. [X] tickets found. [Y] circuit breakers active. [Z] blocking questions."
   - List any blocking open questions
   - List any ambiguities in ticket definitions

If the brief is missing critical sections, report what's missing and ask how to proceed. Do not guess.

### Step 2: Plan Before Acting

For each ticket, before writing any code:

1. **State your approach** — files you'll create/modify, approach, tests you'll write
2. **Check against boundaries:**
   - All files in `in_scope_paths`?
   - Avoiding all `forbidden_paths`?
   - Using only `allowed_commands`?
   - Respecting `forbidden_dependencies`?
   - Respecting `refactor_policy`?
3. **Check for circuit breakers** — does your approach risk triggering any?
4. **Wait for approval** if the execution contract requires it (Section 3.6 "Approve step")

### Step 3: Execute the Ticket

**Boundaries are hard constraints:**
- Never modify files outside `in_scope_paths`
- Never touch `forbidden_paths` for any reason
- Never add `forbidden_dependencies`
- Never run commands not in `allowed_commands`
- If you need to violate a boundary: STOP and ask

**Circuit breakers are automatic stops:**
- Monitor during execution
- If triggered: stop all work, report trigger, report work done, wait for human
- Never work around a circuit breaker

**Quality gates are mandatory:**
- Run all specified checks before declaring done
- If a gate fails, attempt to fix. If unable, report failure and diagnosis.
- Never skip a gate or mark done with failing gates

**The runnable first slice (Section 3.2) is highest priority** unless the user specifies otherwise.

### Step 4: Produce Proof Artifacts

For each completed ticket:
1. Code changes (PR-ready)
2. Test results (all passing)
3. Eval results specified in the proof plan (Section 3.3)
4. Completion report (structured format from SKILL.md)

### Step 5: Inter-Ticket Checkpoint

When moving between tickets:

1. **Verify previous ticket complete** — all tests pass, proof artifacts produced, completion report filed
2. **Re-read the boundary block** (3.4) — may have been updated since last ticket
3. **Check for new blocking questions** in Section 4
4. **Assess assumption impact** — did anything from the previous ticket change assumptions behind the next?
5. **For T1 and T2 bets:** wait for human confirmation that user-facing behavior is acceptable before starting next ticket, unless execution contract explicitly allows sequential execution without review

### Step 6: Respect the Runaway Stop Rule

Check the execution contract (3.6) for the runaway stop rule. If none defined, use defaults:
- Stop after 3 failed attempts at the same problem
- Stop if modifying more than 2x the files mentioned in the ticket
- Stop if ticket objective conflicts with another ticket

---

## Schema Validation

When parsing a brief, validate that required sections exist for the declared tier.

### Critical gaps to flag:
- T2 brief missing Section 1.7 (Bet Review Protocol) — no bet should ship without a review mechanism
- Any tier missing 3.4 (Agent Boundary Block) — cannot execute without boundaries
- Any tier missing 3.5 (Agent Tickets) — nothing to execute
- Any tier missing 3.6 (Execution Contract) — no governance model
- T1/T2 missing 1.6 (Experience Bar) — no quality standard defined

### Malformed brief handling:
- Missing critical sections: report what's missing, ask how to proceed
- Boundaries in prose instead of YAML: ask user to restructure, or extract and confirm
- Tickets duplicating boundaries instead of referencing 3.4: note the redundancy risk, use 3.4 as canonical
