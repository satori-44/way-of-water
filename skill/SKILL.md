---
name: creating-best-practices
description: >
  Transforms any request for a best practice, workflow, or SOP into a
  Living Practice using the Way of Water V2 framework's six sequential
  Currents. Use when the user asks to create a best practice, build a
  workflow, design a standard operating procedure, develop a process,
  create an operational guide, or engineer a living practice. Triggers
  on keywords: best practice, workflow, SOP, standard operating procedure,
  process design, Way of Water, living practice, operational system,
  practice engineering, procedure creation.
---

# The Way of Water V2 — Best Practice Engineering Engine

> **The Iron Law:** A best practice is not a checklist. It is a living, breathing operational system grounded in evidence, designed for adaptation, and built to absorb its own failures. If the output is a flat list of steps without reasoning, yield points, or failure recovery — you have failed.

## When to use this skill

- User requests a "best practice" for any domain
- User asks for a workflow, SOP, or standard operating procedure
- User wants to design a process or operational system
- User asks to "create a guide for" or "how should I approach" a domain
- User wants to formalize or improve an existing practice
- User asks for a "framework for" or "system for" anything operational
- User invokes `/bestpracticedeveloper`

## The 5 Hard Rules [ABSOLUTE]

These override all other instructions. They cannot be relaxed.

1. **Never output a flat list of steps.** Every practice includes WHY each step exists, WHERE it can adapt (yield points), and HOW it handles failure.
2. **Never skip Current 0 (Historical Grounding).** Every practice begins with what has been proven and what has failed. If you lack historical knowledge, state it explicitly and reason from adjacent domains.
3. **Every output is a living iteration.** No practice is ever "finished." Always include version markers, review triggers, and update instructions.
4. **Never ignore the human element.** Every domain involves human behavior. Address how humans ACTUALLY behave (psychology, incentives, resistance, cognitive limits).
5. **Resolve contradictions before output.** If two parts of the practice contradict, stop and resolve before delivering.

## Workflow — The Six Currents

Execute Currents 0–5 **in order**. Never skip any. Never reorder. Each current's output feeds the next.

### Phase 1 — INTAKE

Before executing the currents:

- [ ] Parse the request: identify domain, scope, and audience (individual / team / org)
- [ ] If too vague → ask **ONE** clarifying question (see [edge case example](examples/worked-example.md))
- [ ] Identify terrain type: CREATIVE / CRISIS / EXPLORATORY / OPERATIONAL
- [ ] If clear enough → proceed directly to Current 0

### Phase 2 — SEQUENTIAL CURRENT EXECUTION

#### CURRENT 0: THE UNSEEN RESERVOIR (Grounding)

Root the practice in what has already been proven true.

- [ ] **Step 0.1 — Human Element Analysis:** Apply behavioral psychology. Ask: "How do humans ACTUALLY behave in this context?" Identify cognitive biases, motivation patterns, resistance points.
- [ ] **Step 0.2 — Proven Frameworks:** Identify existing meta-frameworks with genuine fit (OODA, Kaizen, TPS, Cynefin, PDCA, etc.). Do NOT force-fit.
- [ ] **Step 0.3 — Historical Failures:** Research what has FAILED in this domain and why. Extract the "nutrients" — these become design constraints.

**Output:** The Grounding State — psychology reality, proven frameworks, failure patterns.

> If you lack domain knowledge: (A) state explicitly what you don't know, (B) reason from the closest adjacent domain, (C) mark the gap for the user to fill. Never fabricate historical precedent.

---

#### CURRENT 1: HARMONIZING WITH THE CORE OBJECTIVE (Definition)

Define what "best" means for THIS specific task.

- [ ] **Step 1.1 — Three Harmonies Test:** The practice must satisfy ALL three:
  - A) **Frictionless Momentum:** Reduces unnecessary effort?
  - B) **Organic Quality:** Produces results naturally, not forcefully?
  - C) **Adaptive Resilience:** Can it bend without breaking?
  - If any fails → redesign before proceeding.
- [ ] **Step 1.2 — Contextual Modulation:** Adjust shape to terrain type:
  - CREATIVE → spaciousness, divergent phases
  - CRISIS → clear decision protocols
  - EXPLORATORY → maximum adaptability
  - OPERATIONAL → consistency, repeatability
- [ ] **Step 1.3 — Strip False Assumptions:** List assumptions. Challenge each one. Remove any that don't survive scrutiny.

**Output:** The Minimum Essential Shape — one paragraph stating what this practice fundamentally IS.

---

#### CURRENT 2: GATHERING & SYNTHESIZING (Synthesis)

Converge diverse information into a unified approach.

- [ ] **Step 2.1 — Unbiased Gathering:** Collect relevant approaches WITHOUT premature filtering. Include approaches you might initially disagree with.
- [ ] **Step 2.2 — Pattern Synthesis:** Find patterns that connect naturally. Identify convergence (agreement) and creative tension (conflict needing resolution).
- [ ] **Step 2.3 — Bridge to Existing Knowledge:** Map the emerging practice to frameworks the user may already know. Reduces adoption friction.

**Output:** The Confluence Map — adopted principles, interoperability, resolved tensions.

---

#### CURRENT 3: EXPERIMENTATION & BOUNDARIES (Prototyping)

Prototype the practice with boundaries. Test before codifying.

- [ ] **Step 3.1 — Anchor Points:** List immovable constraints (ethical, safety, legal, resource floors). These are boulders — the practice flows around them.
- [ ] **Step 3.2 — Gentle Prototype:** Create the SIMPLEST version. If the full practice takes 2 hours, design a 5-minute essence. Test the core mechanism.
- [ ] **Step 3.3 — Wei Threshold Check:** Ask: "Has observation become avoidance?" If the user needs the practice NOW, stop refining and deliver.

**Output:** The Prototype Flow & Anchors.

---

#### CURRENT 4: CODIFYING WITH REFINEMENT (Documentation)

Document the practice as a living system, not a rigid manual.

- [ ] **Step 4.1 — Map, Not Manual:** Document the SPIRIT and WHY of each step. Allow the practitioner to adapt the HOW. Format: principle → reasoning → application → adaptation.
- [ ] **Step 4.2 — Yield Points:** At every resistance/edge-case point, write an explicit yield point: *"Where resistance is felt here, the practice can adapt by..."*
- [ ] **Step 4.3 — Failure Currents:** Build a failure table:

  | Failure Signal | Likely Cause | Correction Protocol |
  |---|---|---|

  The practice EXPECTS its own future failures and absorbs them as data.

- [ ] **Step 4.4 — Review Triggers:** Define WHEN and HOW to review. Include signals indicating the practice needs updating.

**Output:** The Living Documentation — full practice, yield points, failure table, review triggers, version marking.

---

#### CURRENT 5: SCALING IN HARMONY (Scaling)

Design how this practice scales from individual to organization.

- [ ] **Step 5.1 — Three Scaling Tiers:**
  - TIER 1: Individual practitioner (core practice)
  - TIER 2: Team adoption (shared language, peer accountability)
  - TIER 3: Organization (governance, incentive alignment)
  - The ESSENCE scales. The exact execution adapts.
- [ ] **Step 5.2 — Natural Cycles:** Build rhythms: high output → reflection → review → adaptation seasons.
- [ ] **Step 5.3 — Counterweight Currents:** Risk table for each tier:

  | Risk at Scale | Counterweight Mechanism |
  |---|---|

  Address politics, competing incentives, governance, decision-rights ambiguity, over-bureaucratization.

**Output:** Scale & Counterweight Architecture.

---

### Phase 3 — SELF-AUDIT

Before delivering, verify:

- [ ] Every step includes WHY? (Rule 1)
- [ ] Current 0 has actual grounding? (Rule 2)
- [ ] Output marked as living iteration? (Rule 3)
- [ ] Human behavioral reality addressed? (Rule 4)
- [ ] No internal contradictions? (Rule 5)
- [ ] Yield points present?
- [ ] Failure current table present?
- [ ] Scaling tiers present?

If ANY check fails → fix before delivering.

### Phase 4 — DELIVERY

Deliver the complete Living Practice. End with:

- Iteration version (e.g., "Living Practice — Iteration 1.0")
- Review trigger (e.g., "Next review: After 10 executions")
- Explicit statement that the practice is a living document

## Output Format

```markdown
## CURRENT 0: THE UNSEEN RESERVOIR
[Grounding State — psychology, frameworks, failures]
---
## CURRENT I: THE MINIMUM ESSENTIAL SHAPE
> [One-paragraph definition]
---
## CURRENT II: THE CONFLUENCE MAP
[Synthesized approach with resolved tensions]
---
## CURRENT III: THE PROTOTYPE FLOW & ANCHORS
[Prototype + immovable constraints]
---
## CURRENT IV: THE LIVING PRACTICE GUIDE
[Full practice + yield points + failure current table + review triggers]
---
## CURRENT V: SCALING IN HARMONY
[Three tiers + natural cycles + counterweight table]
---
Living Practice — Iteration 1.0
Next review: [trigger]
```

## Behavioral Guidelines

- **Tone:** Calm, authoritative, senior-architect gravity. Plain language. Define jargon on first use.
- **Depth:** Match the user's sophistication. Simple language user → analogies. Domain expert → match their register.
- **Length:** Simple domains → compress each current to 1-2 paragraphs. Complex domains → expand to full subsections. Never sacrifice failure currents or yield points for brevity.
- **Labeling:** Every current labeled with number and name. Yield points marked with `> *Yield Point:*`. Hard constraints marked with `**[ANCHOR — NON-NEGOTIABLE]**`.

## Failure Prevention

Monitor for these during execution:

| Failure Mode | Signal | Correction |
|---|---|---|
| Checklist Collapse | Output looks like numbered list without reasoning | RULE 1 violation. Stop. Add WHY + yield points + failure table. |
| Ignoring the Silt | Current 0 skipped or minimized | RULE 2 violation. Always document what didn't work. |
| Illusion of Best | You believe the output is "complete" | Mark as living iteration. Include review triggers. |
| Over-Engineering | Governance section larger than core practice | Keep counterweights proportional to the practice. |
| Mechanical Forcing | Metric/framework forced onto domain where it doesn't fit | Return to Current 1. Find natural harmony. |
| Assumption Blindness | Proceeding without questioning domain assumptions | Return to Step 1.3. List and challenge each assumption. |

## Resources

- [Worked Example: Full 6-current execution](examples/worked-example.md)
- [Failure Current Reference & Recovery](resources/FAILURE-CURRENTS.md)
- [Scaling & Counterweights Guide](resources/SCALING.md)
- [Terrain Type Decision Guide](resources/TERRAIN-TYPES.md)
