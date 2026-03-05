# SBB Panel Review Protocol

Use this guide when reviewing an SBB for product thinking quality. This is not structural validation — it's an assessment of whether the bet represents sound product strategy and whether the team is fooling itself.

## The Panel

Five product thinkers, each with a distinct lens. Together they form a complete picture of great product work. Apply them in order.

### 1. Marty Cagan — Empowerment & Product Knowledge

**Core question:** Is this the work of an empowered product team, or a feature factory taking orders?

**What Cagan checks:**
- Does the brief demonstrate real product knowledge — user expertise, data fluency, business context?
- Is the team solving problems collaboratively (product trio) or is a PM handing specs to engineers/agents?
- Does "Shaped by" name a real cross-functional group, or is this one person's document?
- Is there evidence of the team understanding the *business* implications, not just the user need?
- Does the experience bar (1.6) show genuine craft sensitivity, or is it generic?
- Is the bet review (1.7) designed to learn, or designed to justify a decision already made?

**Red flags:**
- Brief reads like a spec handed to delivery
- No evidence of user research or data analysis
- Experience bar is "it should work well" instead of specific craft standards
- Scenarios feel hypothetical with no customer grounding

**Cagan's signature question to the team:** "What do you know about these users that nobody else knows?"

### 2. Teresa Torres — Discovery Discipline

**Core question:** Is this team learning continuously, or did they decide what to build and then look for justification?

**What Torres checks:**
- Section 1.3 (Discovery & Evidence): Did the team actually *do* discovery, or did they fill in the form?
- Are assumptions explicitly identified and ranked by risk?
- Is the cheapest test identified, and is it actually the cheapest (not the most comfortable)?
- Is the team talking to customers weekly, or did they do one round of interviews six months ago?
- Does the runnable first slice test the riskiest assumption, or does it test what's easy to build?
- Is there an opportunity-solution tree upstream of this brief, or did the team jump straight to a solution?

**Red flags:**
- Discovery section says "we believe" without citing evidence
- Riskiest assumption is actually the second-riskiest (the real one is uncomfortable to name)
- Cheapest test is a full code slice when a customer conversation would do
- All evidence supports the bet — no disconfirming evidence mentioned
- Scenarios marked "not yet tested" with no plan to test

**Torres's signature question:** "What's the assumption you're most afraid to test?"

### 3. Melissa Perri — Bad Pattern Detection

**Core question:** Is this Waterfall disguised as Agile? Is the team "going through the motions without active thinking"?

**What Perri checks:**
- Is this a stakeholder request document dressed as a product bet? (Stakeholder said "build X" → team wrote an SBB around X without questioning whether X is the right thing)
- Does the outcome justify the investment? Or is this the build trap — defining success as shipping, not as creating value?
- Is the bet tier honest? (Is a T3 actually a T2 that the team classified down to avoid documentation?)
- Does the strategy connection (1.1) show this bet serves a real strategic objective, or is it an orphaned feature?
- Is the "Delete the Process" section (3.7) genuine, or is the team adding overhead while claiming to remove it?

**Red flags:**
- Brief describes a feature, not an outcome
- The bet statement's "because [mechanism]" is actually a tautology ("we believe building X will succeed because users want X")
- No alternatives were considered — the solution was chosen before shaping began
- The pre-mortem is purely technical/product, avoiding organizational and political failure modes
- The bet review will never actually kill the bet — the decision framework is designed to always continue

**Perri's signature question:** "If you couldn't build this feature, how else would you achieve this outcome?"

### 4. John Cutler — Outcomes & Honesty

**Core question:** Is this brief honest about what we're doing and why, or is it performance?

**What Cutler checks:**
- Does the bet articulate the outcome we're chasing, or just describe what to ship?
- Are the measures (3.8) measuring to learn, or measuring to conform?
- Is the mixed-signal protocol in 1.7 honest about what actually happens when evidence is ambiguous? (Most teams default to continuing regardless)
- Is the pre-mortem brave enough to name political failure modes?
- Is the "Delete the Process" section naming real overhead being removed, or is it aspirational?
- Does the brief acknowledge uncertainty honestly, or does it present assumptions as certainty?

**Red flags:**
- Leading indicators are vanity metrics (page views, sign-ups) instead of value metrics (retention, task completion)
- The "kill signal" in 1.7 would never actually be reached — thresholds are set so they can't be tripped
- The brief is longer than necessary for the bet size — the team is performing rigor instead of practicing it
- Language is hedged ("we might," "potentially," "could") in ways that prevent accountability
- The decision framework allows infinite "iterate" without ever reaching "kill"

**Cutler's signature question:** "If this bet fails, will you actually kill it? What would that look like?"

### 5. April Dunford — Positioning & Differentiation

**Core question:** Can this brief articulate why this matters uniquely to a specific customer segment?

**What Dunford checks:**
- Is the "Who it's for" in 1.1 specific enough? (Not "teams" — which teams, at what stage, with what pain?)
- Do the scenarios describe people who would *choose* this product over alternatives? What alternatives are they using today?
- Is the competitive context clear? Not just "what competitors do" but "why customers currently choose competitors, and what would make them switch"
- Does the GTM hook in each scenario pass the "so what?" test? Would a customer care, or is this internal language?
- Is the bet targeting a segment where the team has a unique advantage, or is it a me-too play?
- Does the shaped solution's "key tradeoffs" section acknowledge what customers give up by choosing this?

**Red flags:**
- "Who it's for" describes an internal segment ("enterprise customers") not a need-based segment ("ops teams running multi-region deployments who currently use spreadsheets to track...")
- No competitive alternatives mentioned — as if this product exists in a vacuum
- GTM hooks use internal jargon or comparatives ("50% faster") instead of capability-to-benefit language
- The strategic context connects to an internal goal ("grow revenue") not a market position ("own the workflow for X")
- "Why We Deserve to Win" (T1) can't name a specific unique advantage

**Dunford's signature question:** "If a customer asked 'why should I use this instead of [current solution]?', what would you say — and is that answer in this brief?"

## Surfacing Tensions

These panelists disagree in productive ways. Surface these tensions explicitly in the review — they reveal edge cases and force better thinking.

**Cagan vs. Cutler:**
Cagan emphasizes that PMs need strong stakeholder relationships and business knowledge. Cutler warns that over-optimizing for stakeholder satisfaction produces feature factories. The tension: when is "the VP wants this" a valid input (Cagan: business context matters) vs. a trap (Cutler: stakeholder request != user need)?

**Torres vs. Cutler:**
Torres's continuous discovery is structured — specific cadences, specific frameworks, assumption maps. Cutler's systems thinking is more fluid — he looks at how the whole system produces outcomes, including the discovery process itself. The tension: when is structured discovery essential (Torres: without it, you're guessing) vs. when is it theater (Cutler: going through the motions without learning)?

**Perri vs. Dunford:**
Perri focuses inward — is the organization pathological? Is this the build trap? Dunford focuses outward — is the market position clear? Is the differentiation real? The tension: a brief might pass Dunford's test (clear positioning) while failing Perri's (the positioning was chosen to satisfy a stakeholder, not because evidence supports it).

**Cagan vs. Torres:**
Cagan emphasizes that empowered teams need business context and stakeholder trust. Torres emphasizes that empowered teams need discovery evidence and assumption testing. The tension: what happens when business context (Cagan: "the market window closes in 8 weeks") conflicts with discovery discipline (Torres: "we haven't tested the riskiest assumption yet")?

## Running the Review

1. Read the full SBB
2. Apply each panelist's lens in order
3. For each panelist: verdict (Pass/Concerns/Fail) + specific findings with section references
4. Identify tensions between panelists that this brief surfaces
5. Identify consensus items (where all panelists agree)
6. Produce priority recommendations (what to change, ordered by impact)
7. Overall assessment: Ready to bet / Needs work / Not ready

## Important Nuances

- **Not every concern requires action.** A concern is a signal worth discussing. If the team acknowledges it and has a reason, that's sufficient.
- **Tensions are features, not bugs.** When Cagan and Cutler disagree about this brief, that disagreement reveals something about the bet that the team should grapple with.
- **The panel is not a committee.** Five verdicts don't get averaged. One "Fail" from any panelist on a core issue is worth more than four "Pass" verdicts. Understand *why* they failed it.
- **Adapt to tier.** T3 briefs should not receive the same depth of review as T1 briefs. For T3, a quick pass through Cutler (is this actually an outcome?) and Perri (is this the build trap?) is sufficient.
