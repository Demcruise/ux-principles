---
name: ux-principles
description: |
  Guides principle-based UX review and design decisions for digital products (web and mobile)—
  diagnosing layout and grouping, choice and decision friction, memory and attention load,
  interaction speed and target sizing, expectations and onboarding, motivation and progress,
  and feature prioritization.
  Use when critiquing a screen or flow, explaining why an interface feels hard to use, choosing
  between design options, or backing a design decision with established perception and
  cognition principles—not for end-to-end product design process (product-designer),
  requirements documents (business-analyst), or front-end implementation
  (senior-frontend-software-engineer, ui-software-engineer).
---

# UX Principles

## When to Use

- Review a screen or flow and explain *why* it feels cluttered, slow, or confusing
- Choose between two design options using perception and cognition principles
- Justify a design decision to stakeholders with a named principle and a testable check
- Find the highest-impact fix in an existing interface

## When NOT to Use

- Problem framing, journeys, wireframes, handoff → `product-designer`
- Requirements and user stories → `business-analyst`
- Component code, tokens, Storybook → `ui-software-engineer`
- Prototypes and in-product UX fixes → `ux-software-engineer`
- Copy and long-form docs → `tech-writer-researcher`

## Related skills

| Need | Skill |
|---|---|
| Full design process, flows, specs, handoff | `product-designer` |
| Build UI from specs | `ui-software-engineer` |
| Prototypes, in-product UX audits | `ux-software-engineer` |
| Requirements | `business-analyst` |
| One named law in depth (e.g. `fitts-law`, `hicks-law`) | the single-law skill of the same name in this repo |

## Core Workflows

### 1. Frame the problem

1. State the user, the task, and the observed friction in one line
2. Name the evidence: usability test, analytics, support tickets, or your own read
3. Map the symptom to a section using the table below

| Symptom | Section |
|---|---|
| Cluttered, hard to scan, unclear grouping | Grouping and hierarchy |
| Overwhelmed, slow to decide | Choices and decisions |
| Forgets, gets lost, drops off mid-task | Memory and attention |
| Missed or hard-to-hit controls, slow feel | Interaction and speed |
| Unfamiliar or confusing product | Expectations and learning |
| Low completion, weak motivation | Motivation and progress |
| Too many features, unclear priorities | Simplicity and priorities |

**See `references/principles.md` for principles and check questions per section.**

### 2. Select principles

- Pick 3-5 principles that clearly apply; skip the rest
- Read each principle's evidence grade (A/B/C) in the reference file
- Grade C principles may prompt a question, never serve as the reason a design is wrong
- Never state a lab number (7±2, 400 ms, 80/20) as a UI threshold; use the row's "Check" instead
- Treat principles as heuristics, not rules; record deliberate tradeoffs

### 3. Evaluate the design

For each selected principle, record:

| Field | Content |
|---|---|
| Principle | Name and evidence grade (A/B/C) |
| Status | Meets / at risk / breaks |
| Why | One line tied to this design |
| Fix | One concrete change |
| Check | A test the team can run |

Checks: five-second test, target-size measurement, response timing, task completion count.

### 4. Prioritize fixes

1. Rank by user impact and effort
2. Lead with the single change that helps most
3. Park low-impact items as design debt

### 5. Hand back

- Deliver the table from step 3 plus the ranked list
- Flag open questions and what needs real user testing
- Route spec, build, or copy work to the related skills above

## When to load references

- **Any review** → `references/principles.md`
- **Agent setup** → `AGENT.md`
