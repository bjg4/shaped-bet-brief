# Shaped Bet Brief

Generate, validate, review, evolve, execute, and assess Shaped Bet Briefs (SBBs) — the governing document for product bets in AI-native development.

## Why SBBs?

Most product documents either describe what to build (specs) or why to build it (strategy docs) — rarely both, and almost never in a form that AI agents can execute against. The Shaped Bet Brief fuses four traditions into one living document:

- **Pitch** (Singer/Shape Up) — a shaped solution within an appetite
- **Bet** (Cutler) — an outcome hypothesis with evidence quality and review cadence
- **Proof** (AI-native) — tests, evals, telemetry, drift/rollback thresholds
- **Execution contract** (agentic) — boundaries, tickets, and circuit breakers for autonomous agent work

The result: a single document sharp enough to bet on, bounded enough to build against, and structured enough for agents to execute.

## Features

- **6 operating modes** covering the full bet lifecycle:
  - **Generate** — synthesize an SBB from raw source material (transcripts, tickets, memos, PRDs)
  - **Validate** — check structural completeness against tier requirements
  - **Panel Review** — assess product thinking quality through 5 expert lenses (Cagan, Torres, Perri, Cutler, Dunford)
  - **Evolve** — integrate new discovery evidence with three-tier impact assessment
  - **Execute** — load the brief and work against its tickets with boundary enforcement
  - **Bet Review** — assess reality against the hypothesis using codebase artifacts and telemetry
- **Three bet tiers** (T1 Strategic, T2 Tactical, T3 Incremental) with scaled depth
- **Confidence tagging** (KNOWN / ASSUMED / UNKNOWN) on every claim
- **7 reference files** for progressive disclosure — SKILL.md stays lean, depth lives in references
- **Structured output templates** for every mode

## Installation

### Via skills.sh (recommended)

```bash
npx skills add bjg4/shaped-bet-brief
```

### Manual

```bash
git clone https://github.com/bjg4/shaped-bet-brief.git ~/.claude/skills/shaped-bet-brief
```

## Quick Start

**Generate a brief from source material:**
```
"Generate an SBB from this transcript: [paste transcript]"
```

**Validate an existing brief:**
```
"Validate the brief at ./my-bet.sbb.md"
```

**Run a panel review:**
```
"Panel review the SBB"
```

**Evolve with new evidence:**
```
"I have a new call transcript — evolve the SBB"
```

**Execute against tickets:**
```
"Load the brief and execute ticket A"
```

**Review the bet:**
```
"How are we tracking against the bet?"
```

## File Structure

```
shaped-bet-brief/
├── SKILL.md                              # Main entry point (397 lines)
├── LICENSE
├── README.md
└── references/
    ├── sbb-schema.md                     # Full SBB template with tier requirements
    ├── generator-guide.md                # Synthesis protocol for Mode 1
    ├── panel-review-protocol.md          # 5-panelist review framework for Mode 3
    ├── evolve-protocol.md                # Three-tier impact framework for Mode 4
    ├── execution-protocol.md             # Six-step execution state machine for Mode 5
    └── bet-review-protocol.md            # Grounded assessment protocol for Mode 6
```

## The SBB Structure

An SBB has four sections:

| Section | Purpose | Agent relationship |
|---------|---------|-------------------|
| 0 — Bet Tier | Scale and team | Read first |
| 1 — Context | Problem, pitch, evidence, experience bar, review protocol | Read for understanding |
| 2 — Scenarios | Specific people, specific moments, specific jobs | Use as test cases |
| 3 — Milestones & Execution | Boundary block, tickets, proof plan, measures | Execute against |
| 4 — Open Items | Decisions, questions, next actions | Check before starting |

## Requirements

None. This is a prompt-only skill with no external dependencies.

## License

MIT
