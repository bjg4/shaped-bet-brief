# Shaped Bet Brief

**Stop writing specs nobody reads. Start writing bets your agents can execute.**

Most product docs describe what to build (specs) or why to build it (strategy decks). Rarely both. Almost never in a form that AI agents can actually run against. The Shaped Bet Brief is one document that does all three — and then holds you accountable to what you said you'd learn.

```
"Generate an SBB from this transcript: [paste call transcript]"
```

That's it. Paste your messy call notes, stakeholder emails, or half-baked PRD. Out comes a structured bet — complete with a hypothesis, evidence gaps, execution boundaries, and tickets an agent can pick up and run.

## What Makes This Different

An SBB fuses four traditions into a single living document:

| Tradition | What it brings | Without it |
|-----------|---------------|------------|
| **Pitch** (Shape Up) | A shaped solution within an appetite | You scope-creep into oblivion |
| **Bet** (Cutler) | An outcome hypothesis with a kill signal | You ship features and call it progress |
| **Proof** (AI-native) | Tests, evals, telemetry, rollback triggers | You can't tell if it worked |
| **Execution Contract** (Agentic) | Boundaries, tickets, circuit breakers | Your agent rewrites your auth system |

The result: **sharp enough to bet on, bounded enough to build against, structured enough for agents to execute.**

## Six Modes. Full Lifecycle.

You don't write an SBB and forget it. You run it through a gauntlet:

### 1. Generate
> *"Turn this transcript into a shaped bet brief"*

Feed it raw material — call transcripts, tickets, memos, PRDs. It extracts the signal, tags every claim as KNOWN / ASSUMED / UNKNOWN, identifies the riskiest assumption, and produces a complete brief scaled to your bet tier.

### 2. Validate
> *"Check the brief"*

Structural completeness check. Are the required sections present for the declared tier? Did you actually write a pre-mortem or just skip it? Is "who decides" named or conveniently vague?

### 3. Panel Review
> *"Panel review the SBB"*

Five product thinkers interrogate your brief — each with a different lens, each looking for what the others miss:

- **Cagan** — *"What do you know about these users that nobody else knows?"* — catches feature factories disguised as empowered teams
- **Torres** — *"What's the assumption you're most afraid to test?"* — catches discovery theater
- **Perri** — *"If you couldn't build this feature, how else would you achieve this outcome?"* — catches the build trap
- **Cutler** — *"If this bet fails, will you actually kill it?"* — catches dishonest success criteria
- **Dunford** — *"Why should I use this instead of what I use today?"* — catches undifferentiated bets

The real power: **tensions between reviewers get surfaced explicitly.** Cagan says ship fast, Torres says you haven't tested the riskiest assumption. That disagreement *is* the insight.

### 4. Evolve
> *"I have a new call transcript — evolve the SBB"*

New evidence comes in. The brief absorbs it — with a three-tier impact assessment (bet-level / shape-level / evidence-level) so you know exactly what changed and why before anything gets modified.

### 5. Execute
> *"Load the brief and execute ticket A"*

The agent reads the boundary block, respects the no-gos, runs within the circuit breakers, and stops when it should. Every ticket produces proof artifacts. Three failed attempts trigger a halt-and-report, not an infinite retry loop.

### 6. Bet Review
> *"How are we tracking against the bet?"*

Not "do we feel good about this." Instead: here's what the codebase, the tests, the telemetry, and the decision log actually say. Grounded in artifacts. Recommendation: double down, iterate, or kill — using the decision framework *you* wrote when you were thinking clearly.

## Three Tiers, Scaled Depth

| Tier | When | Brief size | Scenarios |
|------|------|-----------|-----------|
| **T1 Strategic** | High stakes, cross-team | ~500 lines | 3-7 |
| **T2 Tactical** | Standard product work | ~250-350 lines | 2-4 |
| **T3 Incremental** | Small, bounded changes | ~80-120 lines | Skip |

Don't write a T1 for a button color change. Don't write a T3 for a platform migration. The tier governs the overhead.

## Install

```bash
# via skills.sh (recommended)
npx skills add bjg4/shaped-bet-brief

# manual
git clone https://github.com/bjg4/shaped-bet-brief.git ~/.claude/skills/shaped-bet-brief
```

## Quick Start

```
"Generate an SBB from this transcript: [paste transcript]"    → creates the brief
"Validate the brief at ./my-bet.sbb.md"                       → checks structure
"Panel review the SBB"                                        → 5-lens product review
"I have a new call transcript — evolve the SBB"               → integrates new evidence
"Load the brief and execute ticket A"                          → bounded agent execution
"How are we tracking against the bet?"                         → grounded bet review
```

## File Structure

```
shaped-bet-brief/
├── SKILL.md                              # Core skill definition (6 modes)
├── README.md
├── LICENSE
└── references/
    ├── sbb-schema.md                     # Full SBB template by tier
    ├── generator-guide.md                # Mode 1: Synthesis protocol
    ├── panel-review-protocol.md          # Mode 3: 5-panelist review framework
    ├── evolve-protocol.md                # Mode 4: Three-tier impact assessment
    ├── execution-protocol.md             # Mode 5: Six-step execution state machine
    └── bet-review-protocol.md            # Mode 6: Grounded assessment protocol
```

## The SBB Structure

| Section | Purpose | Agent reads it to... |
|---------|---------|---------------------|
| **0 — Bet Tier** | Scale and team | Know depth requirements |
| **1 — Context** | Problem, pitch, evidence, experience bar, review protocol | Understand the bet |
| **2 — Scenarios** | Specific people, specific moments, specific jobs | Use as test cases |
| **3 — Milestones & Execution** | Boundary block, tickets, proof plan, measures | Execute against |
| **4 — Open Items** | Decisions, questions, next actions | Check before starting |

## Requirements

None. Pure prompt. No dependencies. No API keys. No build step.

## License

MIT
