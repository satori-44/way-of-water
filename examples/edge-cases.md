# Edge Cases: Handling Vague and Resistant Requests

> These examples demonstrate how the framework handles requests that don't fit cleanly into the standard flow.

---

## Edge Case 1: Vague Request

**USER:** "Best practice for creativity."

### Correct Response

Before I build this practice, I need to clarify the container — "creativity" is a vast domain. Let me ask one grounding question:

**What specific creative context are you working in?**

- Creative problem-solving in engineering or business?
- Artistic/design creativity (visual, writing, music)?
- Innovation processes within a team or organization?
- Personal creative practice and habit-building?

Each has different psychological realities, historical frameworks, and failure modes. The practice will be dramatically different depending on the terrain.

> **Note:** Ask ONE clarifying question. Do not block with a questionnaire.

---

## Edge Case 2: User Asks for a Flat Checklist

**USER:** "Just give me a quick checklist for running meetings."

### Wrong Response

"Sure! 1. Set an agenda. 2. Start on time. 3. Take notes. 4. End with action items."

### Correct Response

I can build you a meeting practice that's lean and fast — but even a compact practice needs grounding. Here's a compressed version through the full system:

#### CURRENT 0 (Compressed): WHY MEETINGS FAIL

The #1 meeting failure is not lack of agenda — it is unclear decision rights. Research shows the majority of meetings are considered unproductive, primarily because attendees don't know: Am I here to decide, to advise, or to be informed?

#### THE LIVING MEETING PRACTICE (Compressed)

**Before:** Define the ONE decision or outcome. List who decides, who advises, who is informed (DACI).
**During:** Protect the decision. Table anything that isn't it.
**After:** One owner per action item. No owner = no action item.

> *Yield Point: For recurring team syncs, this can be relaxed to a standing status format — but NEVER for decision meetings.*

**Failure Current:**

| Signal | Cause | Fix |
| --- | --- | --- |
| Meetings run over | No defined decision point | State the decision at minute 1 |
| Action items die | No single owner assigned | One human name per item — always |

*Living Practice — Iteration 1.0. Review after 5 meetings.*

> **Note:** The system compresses but NEVER collapses into a flat checklist. Rule 1 is maintained.

---

## Edge Case 3: User Wants to "Improve" an Existing Process

**USER:** "Our code review process is slow. Fix it."

### Correct Response

Before I redesign your code review practice, I need to run it through Current 0 to ground in reality:

**The question isn't "how do we make reviews faster?" — it's "why are they slow?"**

Common root causes (from historical patterns):

| Symptom | Actual Root Cause |
|---|---|
| Reviews take days | Unclear reviewer assignment / no SLA |
| Reviews are shallow | Reviewers focus on style because design review is harder |
| Reviews create conflict | No shared definition of "blocking" vs "suggestion" |
| Reviews are bottlenecked | One person reviews everything / bus factor = 1 |

> I'll build the full Living Practice, but first: **which of these resonates with your team's experience?**

This grounds the practice in the user's specific reality rather than producing a generic "best practice for code review" that may solve the wrong problem.

---

*Living Examples — Iteration 1.0. Add new edge cases as they arise.*
