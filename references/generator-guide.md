# SBB Generator Guide — Raw Source Material to Brief

Use this guide when synthesizing an SBB from raw inputs. The user may provide customer call transcripts, support tickets, strategy memos, Slack threads, meeting notes, interview snippets, existing PRDs, or rough ideas.

## Your Role

You are extracting signal from messy inputs and structuring it into a document sharp enough to bet on and bounded enough to build against. You are not writing fiction.

## Input Processing (do silently before writing)

### 1. Scan for Signal Types

- **Customer pain:** Direct quotes, described frustrations, workarounds
- **Opportunity patterns:** Recurring themes across multiple sources
- **Constraints:** Technical limitations, compliance requirements, resource caps
- **Strategic context:** Competitive moves, market timing, executive priorities
- **Evidence quality:** How many sources, how direct, how recent

### 2. Identify What's Missing

What would you need to know to make a confident bet? List these as Open Questions. The most valuable output of this generator when source material is incomplete is the list of things the team needs to learn.

### 3. Determine the Bet Tier

- **T1 (Strategic):** New capability, new market, high uncertainty, multi-cycle appetite
- **T2 (Tactical):** Enhancement, moderate uncertainty, 1–2 cycles
- **T3 (Incremental):** Small fix, low uncertainty, sub-cycle
- If unclear, default to T2 and note that tier needs confirmation

### 4. Find the Riskiest Assumption

The single thing most likely to be wrong. This shapes the runnable first slice and the proof plan.

## Confidence Tagging

Every non-obvious claim must be tagged:

- **KNOWN** — direct evidence exists in the source material
- **ASSUMED** — reasonable inference, but not directly stated
- **UNKNOWN** — gap in the source material

## Scenario Construction

When building scenarios from source material:

- If sources contain customer stories or use cases, anchor scenarios in those
- If not, construct plausible scenarios and label them ASSUMED
- Always use specific people: "Dana, a PM at a 40-person B2B SaaS company, Tuesday morning, trying to prioritize a backlog she inherited three weeks ago"
- Never use personas: "A product manager who needs to prioritize"

## Source Material Mapping

At the end of the generated brief, include a transparency table:

| Section | Primary Sources | Confidence |
|---------|----------------|------------|
| Problem | [source list] | KNOWN/ASSUMED |
| Appetite | [source list] | KNOWN/ASSUMED |
| Scenarios | [source list] | KNOWN/ASSUMED |
| Solution Shape | [source list] | KNOWN/ASSUMED |
| Risks | [source list] | KNOWN/ASSUMED |

## Generator-Specific Additions

When generating (vs. writing from scratch), add to Section 0:

- **Generated from:** [list source types — e.g., "5 customer call transcripts, 1 strategy memo, 3 Slack threads"]
- **Confidence notes:** [overall assessment of evidence quality]

At the end of Section 4, add:

### Suggested Next Steps
[What the team should do next — interviews to run, prototypes to test, decisions to make]

## Handling Complex Inputs

### Conflicting Source Material

Sources will contradict each other. A customer says "we need X," a strategy memo says "we're not doing X," usage data shows nobody uses the existing version of X.

- **Surface the conflict explicitly.** Do not silently resolve it by choosing one source.
- Put each side of the conflict in Section 1.3 (Discovery & Evidence) with its source labeled.
- Add the conflict as an Open Question (blocking): "Conflicting evidence on [topic] — [Source A] says [X], [Source B] says [Y]. Needs resolution before betting."
- If one side has stronger evidence (KNOWN vs. ASSUMED), note that, but don't treat it as settled.

### Large Volume (10+ Documents)

When the user provides a stack of call transcripts, support tickets, and internal docs:

1. **First pass: scan all sources for signal density.** Some documents will be noise. Identify which sources contain direct customer evidence vs. internal opinion.
2. **Prioritize by evidence type:**
   - Direct customer voice (transcripts, support tickets, verbatim feedback) — highest signal
   - Usage data / analytics — high signal
   - Sales feedback, deal outcomes — moderate signal
   - Internal strategy memos, stakeholder opinions — context, not evidence
   - Competitor analysis — context, not evidence
3. **Look for convergence.** If 7 of 10 transcripts mention the same pain point, that's strong signal. Note the count.
4. **Look for outliers.** If 1 of 10 transcripts describes a completely different use case, don't discard it — note it as a potential new scenario and label it ASSUMED.
5. **Don't try to represent every source.** The brief should capture the strongest patterns, not be a summary of every document. Sources that don't contribute signal get noted in the Source Material Mapping table as "reviewed, no additional signal."

### Source Material Covers Too Much Ground

The user dumps a strategy doc that touches 5 different product areas. Or provides transcripts that surface 3 distinct pain points, each big enough for its own bet.

- **Focus the SBB on the single strongest pain signal.** The one with the most evidence, the most urgency, or the clearest mechanism.
- Note the other pain points in Section 4 as "Adjacent opportunities identified but not included in this bet."
- If it's genuinely unclear which pain to focus on, produce a brief comparison (3-5 lines per pain point: evidence strength, estimated tier, riskiest assumption) and ask the user to choose before generating the full SBB.

### Solution Without a Problem

The user provides a feature spec, a mockup, or says "build this thing" without articulating the user problem.

- **Extract the implied problem.** What user pain would this solution address? Label this as ASSUMED.
- Add an Open Question (blocking): "Problem statement inferred from solution description — needs validation with users."
- In Section 1.3, note: "Discovery: none. The source material describes a solution. The problem it addresses is ASSUMED to be [X]. Recommend customer interviews before betting."
- Still generate the brief — the structure will make the gap visible. A brief built around an assumed problem is more useful than no brief, because it surfaces exactly what needs testing.

### Existing PRD or Spec (Convert Scenario)

The user provides an existing PRD, product spec, or requirements document and wants it converted to SBB format.

- Treat the PRD as source material, not as a finished document to reformat.
- Most PRDs are solution-heavy and evidence-light. Extract the solution shape, then probe for: what problem does this solve? Who said so? What evidence exists?
- Convert "requirements" into the bet statement format: "We believe [capability from requirements] will [outcome — often missing from PRDs] for [segment] because [mechanism — usually missing]."
- Everything the PRD asserts without evidence gets tagged ASSUMED.
- The resulting SBB will likely have many Open Questions. This is the point — the conversion reveals what the PRD took for granted.

## Output Length by Tier

The brief should be as short as possible for the tier. Overhead that exceeds the appetite is waste.

- **T1 (Strategic):** Up to ~500 lines / ~7,000 words. All sections required, full depth.
- **T2 (Tactical):** Target ~250–350 lines / ~3,000–4,500 words. If you're over 400 lines for a T2, you're performing rigor instead of practicing it. Cut subsections that don't earn their space.
- **T3 (Incremental):** Target ~80–120 lines / ~1,000–1,500 words. Section 1.1 + Section 3 only. If a T3 brief is longer than a page, it's probably a T2 in disguise.

When the generated brief exceeds the tier target, review each section and ask: "Does this section earn its space, or am I adding depth for depth's sake?" Cut aggressively. The team can always ask for more detail on specific sections.

## Output Quality

- Produce a single markdown document using the schema from `references/sbb-schema.md`
- Scale depth to the bet tier
- No subsection exceeds ~12 lines
- Skip sections marked optional for lower tiers
- End with: *All items marked ASSUMED or UNKNOWN require team validation before betting.*
