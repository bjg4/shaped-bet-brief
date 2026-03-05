# SBB Evolution Protocol — Integrating New Discovery Into an Existing Brief

Use this guide when an existing SBB needs to absorb new evidence. The SBB is a living document — it evolves as the team learns. But evolution is deliberate, not passive.

## When This Mode Applies

The product exists. An SBB exists. New information has arrived:

- **Customer call transcript** — direct evidence of pain, usage, or reaction
- **Support ticket patterns** — recurring issues that signal unmet needs
- **Usage data / analytics** — quantitative signal about behavior
- **Competitive intelligence** — a competitor moved, a market shifted
- **Customer example or case study** — a specific story that illuminates the bet
- **Technical discovery** — an implementation revealed something about feasibility
- **Sales feedback** — objections, feature requests, deal-breakers from prospects
- **Internal stakeholder input** — exec priorities shifted, strategy changed
- **Shaping team discussion** — the team's own conversation about the SBB surfaced new insights, resolved open questions, or shifted the hypothesis

## The Evolution Mindset

New evidence is not automatically good news or bad news. It's **signal** that needs to be assessed against the bet. The question is always: "What does this mean for the bet we've made?"

Three possible outcomes:
1. **Evidence strengthens the bet** — confirms assumptions, validates the shape, adds customer voice
2. **Evidence challenges the bet** — invalidates assumptions, reveals new risks, undermines the hypothesis
3. **Evidence is orthogonal** — interesting but doesn't affect the current bet. Note it, don't integrate it.

## Impact Assessment Framework

### Tier 1: Bet-Level Impact (high stakes — may change the bet itself)

These findings affect the fundamental hypothesis. If any of these fire, recommend triggering the bet review protocol (Section 1.7).

- **Bet hypothesis challenged:** New evidence suggests the mechanism won't produce the outcome. Example: "We believed users would self-serve, but the call transcript shows they expect white-glove onboarding."
- **Riskiest assumption invalidated:** The thing most likely to be wrong has been shown to be wrong. Example: "We assumed 80% of users have the data format we require. The support tickets show it's closer to 30%."
- **Pre-mortem materializing:** The "most likely reason this fails" is showing signs of happening. Example: "We said the bet would fail if the sales team doesn't adopt it. Three reps told us they won't change their workflow."
- **Audience shift:** The users who actually need this aren't who we thought. Example: "We built for PMs but the call transcript is a VP of Engineering describing the same pain."
- **Tier change signal:** New information reveals more uncertainty than expected (T3→T2) or less (T2→T3).

### Tier 2: Shape-Level Impact (medium stakes — may change the solution)

These findings affect how we build, not whether we should.

- **New rabbit hole identified:** Something we hadn't considered is risky. Add to Section 1.2 with a circuit breaker.
- **Rabbit hole resolved:** Something we were worried about turns out to be fine. Note as resolved.
- **No-go discovered:** Customer evidence reveals something we must not do. Add to Section 1.2 No-Gos.
- **No-go lifted:** A constraint we assumed turns out to not apply. Note in Decisions Made.
- **Appetite recalibration:** The work is larger or smaller than we thought. Update Section 1.2 Appetite.
- **Experience bar update:** Customer quote reveals a new trust breaker or craft expectation. Update Section 1.6.
- **Shaped solution adjustment:** Evidence suggests a different approach within the same bet. Update Section 1.2 Shaped Solution.
- **New constraint or dependency:** External factor we didn't know about. Update Section 1.10.

### Tier 3: Evidence-Level Impact (low stakes — enriches without restructuring)

These findings add depth and confidence without changing structure.

- **Confidence upgrade:** An ASSUMED tag can become KNOWN because we now have direct evidence.
- **Confidence downgrade:** Something we thought was KNOWN is actually more uncertain.
- **New customer voice:** A quote that captures the pain better than what we had. Add to Section 1.3.
- **New scenario grounded:** A projected scenario is now tested with a real customer. Update the Tested-with field.
- **Open question resolved:** Evidence answers a question from Section 4. Move to Decisions Made.
- **New open question surfaced:** Evidence raises something we hadn't thought to ask. Add to Section 4.
- **New scenario identified:** A use case we hadn't considered. Add to Section 2 if warranted.

## Processing New Material

### Step 1: Extract Signal

Read the new material and extract:
- **Direct quotes** — exact words from customers, stakeholders, or data
- **Patterns** — themes that echo or contradict existing evidence
- **Surprises** — things that don't fit the current SBB narrative
- **Gaps filled** — things the SBB listed as ASSUMED or UNKNOWN that now have evidence

**Ground every finding in specific quotes.** When presenting the impact assessment, cite the exact words from the source material that support each finding. "The transcript shows [direct quote]" not "the evidence suggests." If a finding isn't backed by a specific quote or data point, label it as interpretation.

### Step 2: Map to SBB Sections

For each signal, identify which SBB section it affects:
- Does it affect the bet statement (1.1)?
- Does it affect the riskiest assumptions (1.3)?
- Does it affect the experience bar (1.6)?
- Does it affect the scenarios (Section 2)?
- Does it affect the boundary block (3.4)?
- Does it affect specific tickets (3.5)?

### Step 3: Classify Impact

Use the three-tier framework above. Be honest about severity:
- Don't inflate evidence-level findings to bet-level
- Don't minimize bet-level findings as evidence-level

### Step 4: Present Assessment

Use the structured format from the SKILL.md. Always present before modifying.

### Step 5: Update (after approval)

When updating the SBB:
- **Add, don't overwrite history.** When changing a field, note what it was before and why it changed.
- **Update the Decisions Made log.** Every change to the SBB from new evidence gets a dated entry.
- **Re-run the self-check.** After updates, verify the brief still passes the self-check from Mode 1.
- **Flag cascade effects.** If updating the riskiest assumption, check whether the runnable first slice still tests it. If updating the experience bar, check whether existing tickets still meet it.

## Multiple Evidence Sources

When multiple pieces of new evidence arrive together (e.g., three call transcripts and a usage report), process them as a batch:

1. Extract signals from all sources
2. Look for convergence (multiple sources pointing the same direction = strong signal)
3. Look for contradiction (sources disagreeing = unresolved question, not a conclusion)
4. Present the batch assessment, noting which sources support which findings
5. Let the human prioritize which changes to make

## When NOT to Evolve

- **Don't evolve the SBB for every data point.** The brief should change when evidence is meaningful, not when it's merely present. If the new material confirms what the brief already says without adding nuance, note it in the decision log but don't restructure.
- **Don't evolve during active execution.** If an agent is mid-ticket, new evidence should go into the inter-ticket checkpoint, not cause a mid-flight SBB rewrite. Finish the current ticket, then evolve.
- **Don't evolve without the shaping team.** The SBB was shaped by named people (Section 0). Changes to the bet or shape should involve them, not just the person who brought the new evidence.
