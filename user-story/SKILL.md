---
name: user-story
description: |
  Use this skill to write, review, critique, split, or extract user stories.
  Trigger when the user says "write a user story", "create a story for X", "write acceptance criteria", "given when then", "review this story", "is this story too big", "split this epic", "help me break down this feature", "extract stories from this doc", or pastes a PRD / narrative / meeting notes and asks what stories to pull from it.
  Also trigger when the user mentions INVEST, story sizing, story points, epic decomposition, or asks how to structure a backlog item.
---

## Dependencies
- None required — this skill uses only Claude's built-in tools

---

## Story Format

**As a** [specific role or persona]
**I want** [to do something / achieve an outcome]
**So that** [I get a concrete benefit or business value]

**Rules:**
- *Who* — name a real role, not a generic "user": "logged-in customer", "on-call engineer", "warehouse picker"
- *Want* — describe the need or outcome, not the implementation: "reset my password" not "call POST /auth/reset"
- *So that* — if you can't articulate value here, the story may not be worth building; push the author to clarify

**Anti-patterns to flag immediately:**
- "As the system, I want to..." → systems have no goals; reframe around the human who benefits
- "As a user, I want a button that..." → implementation leak; rewrite around the need
- Missing *so that* → treat as a blocker; do not write AC until value is established

---

## Acceptance Criteria

Choose style based on the nature of the behavior:

### Given/When/Then — use when behavior depends on preconditions, state, or branching

```
Given [starting context or precondition]
When  [the user or system takes an action]
Then  [the observable, verifiable outcome]
```

Write one scenario for the happy path, then one per significant error or edge case. Multiple scenarios per story are fine and expected.

### Bullet checklist — use for simpler, non-conditional requirements or content/UI specs

```
- [ ] User receives a confirmation email within 30 seconds of signup
- [ ] Email subject line is "Welcome to [Product]"
- [ ] The confirmation link expires after 24 hours
```

**Quality bar for any AC:**
- Testable: a QA engineer can write an automated or manual test against it without asking for clarification
- Binary: each criterion is pass or fail, not a spectrum
- No weasel words: replace "should" and "may" with "must" or just state the fact directly

---

## INVEST Self-Check

Run this before finalising any story. Flag any letter that fails and suggest a concrete fix — don't just report the problem.

| | Principle | Diagnostic question |
|---|---|---|
| **I** | Independent | Can this be built and shipped without another unfinished story? |
| **N** | Negotiable | Is the *how* left open, or is implementation over-specified? |
| **V** | Valuable | Would a stakeholder fund this? Does the *so that* hold up to scrutiny? |
| **E** | Estimable | Does the team have enough information to size it? |
| **S** | Small | Can it realistically be completed within one sprint? |
| **T** | Testable | Are the AC concrete enough to verify without ambiguity? |

---

## Story Sizing

Sizing is a team judgment call, but use these signals to identify stories that need splitting:

**Split signals — any one is enough:**
- The *I want* clause contains "and" listing multiple actions
- AC has more than 5–7 scenarios
- More than one user role acts in sequence within the same story
- You can identify a "thin slice" that delivers value independently
- Implementation spans multiple layers or teams

**Rough T-shirt guidance:**

| Size | Characteristics |
|---|---|
| XS / 1pt | Trivial change, one layer, no branching |
| S / 2pt | Single flow, clear AC, less than a day of dev |
| M / 3–5pt | A few scenarios, some unknowns, 1–3 days |
| L / 8pt | Multiple flows or unknowns — flag for splitting |
| XL / 13pt+ | Almost always an epic; must be split before sprint planning |

---

## Splitting Epics

An epic is a story too large to complete in one sprint. Apply these strategies in order of preference:

1. **By workflow step** — map the sequence of actions; make each step its own story: *submit → validate → confirm → notify*
2. **By user role** — if multiple personas interact with the feature, one story per persona
3. **By happy path first** — ship the core scenario as story 1; error handling and edge cases as story 2+
4. **By data variation** — if logic differs significantly by input type (CSV vs. PDF, domestic vs. international), split
5. **By read vs. write** — viewing/searching data is often independently shippable from creating/editing it
6. **By platform** — web, mobile, and API can deliver value independently if each is self-contained

**Never split by technical layer** ("frontend story" / "backend story") — these have no independent value and fail the **V** in INVEST.

---

## Extracting Stories from Narrative Documents

When given a PRD, requirements doc, meeting notes, or any narrative, scan for these signals:

**Pain point signals → "Relief" stories**
Phrases: *currently*, *right now*, *manually*, *takes too long*, *error-prone*, *we have to...*
→ Each pain point is a candidate story about removing that friction

**Manual step signals → "Automation" stories**
Phrases: *we copy-paste*, *someone emails*, *we download and re-upload*, *the team checks every morning*
→ These are automation or integration candidates

**Handoff signals → "Workflow" stories**
Phrases: *then [person/team] takes over*, *after approval*, *once [role] signs off*
→ Each handoff is a potential story boundary — the handoff itself, or the notification that triggers it

**Decision signals → "Visibility" stories**
Phrases: *we don't know until*, *hard to tell*, *we check the spreadsheet*, *no way to see*
→ These map to dashboards, status pages, audit logs, or notifications

**Constraint signals → Non-functional stories or AC**
Phrases: *must be secure*, *can't go down*, *needs to handle X volume*, *regulated*, *compliance*
→ Decide whether each constraint becomes a standalone non-functional story or AC on an existing story

**Extraction workflow:**
1. Read the full document once for context and scope
2. Mark every signal phrase (pain, manual, handoff, decision, constraint)
3. Group related signals — one group = one candidate story or epic
4. Draft stories; flag any that size as epics and apply the splitting strategies above
5. List any signals that are vague or contradictory; ask the author to clarify before writing AC
