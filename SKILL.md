---
name: ux-principles
description: Review or design interfaces using proven UX and perception principles, organized by the design problem at hand. Use for UI/UX critique, usability review, layout and grouping, navigation and menus, forms, onboarding, loading and feedback, progress and engagement, and when the user mentions Fitts, Hick, Jakob, Miller, Gestalt, cognitive load, or asks "why is this hard to use".
---

# UX Principles

Diagnose an interface by problem type, then apply the matching principles from [references/principles.md](references/principles.md).

## Workflow

1. Name the problem in one line (e.g. "users miss the main button", "checkout feels long").
2. Open the matching section in the reference file. Take at most 3-5 principles.
3. For each: say whether the design meets, risks, or breaks it, why, and one concrete fix.
4. Skip principles that do not clearly apply. They are heuristics, not rules; note deliberate tradeoffs.
5. If you can, back the fix with a check the user can run (5-second test, click-target measurement, response timing).

## Problem map

| Symptom | Section in reference |
|---------|----------------------|
| Cluttered, hard to scan, unclear grouping | Grouping and hierarchy |
| Users overwhelmed, slow to decide | Choices and decisions |
| Users forget, get lost, drop off mid-task | Memory and attention |
| Missed or hard-to-hit controls, slow feel | Interaction and speed |
| Product feels unfamiliar or confusing | Expectations and learning |
| Low completion, weak motivation | Motivation and progress |
| Too many features, unclear priorities | Simplicity and priorities |

## Output format

```
**<Principle>**: <meets / at risk / breaks>
Why: <one line tied to this design>
Fix: <one concrete change>
```

Order by impact. End with the single change that helps most.
