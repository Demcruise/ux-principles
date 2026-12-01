---
name: lawofux
description: Apply the Laws of UX (https://lawsofux.com/) when designing, reviewing, or critiquing interfaces. Use for UI/UX design decisions, design reviews, usability feedback, layout and navigation choices, forms, onboarding, and when the user mentions Fitts's Law, Hick's Law, Jakob's Law, Miller's Law, Gestalt grouping, cognitive load, or "laws of UX".
---

# Law of UX

Use the 30 laws in [references/laws.md](references/laws.md) to ground UI decisions in established psychology and design principles.

## Workflow

1. Identify what is being designed or reviewed (screen, flow, component, copy).
2. Pick the 3-5 most relevant laws. Do not list all 30.
   - Layout, grouping, visual hierarchy: Proximity, Similarity, Common Region, Uniform Connectedness, Prägnanz, Von Restorff.
   - Menus, forms, long lists: Hick's Law, Choice Overload, Miller's Law, Chunking, Serial Position.
   - Click/tap targets: Fitts's Law.
   - Speed and feedback: Doherty Threshold.
   - Onboarding and conventions: Jakob's Law, Mental Model, Paradox of the Active User.
   - Engagement and progress: Goal-Gradient, Zeigarnik, Peak-End, Flow.
   - Complexity tradeoffs: Tesler's Law, Occam's Razor, Cognitive Load.
   - Prioritization: Pareto Principle.
3. For each chosen law: state the law, say how the design meets or breaks it, and give one concrete fix.
4. Stay honest: if a law doesn't clearly apply, skip it. Laws are heuristics, not rules; note when a tradeoff is deliberate.
5. For the original write-up of a law, point to `https://lawsofux.com/<slug>/` (slugs in the reference file). Do not copy site text; summarize in your own words.

## Output format

```
**<Law name>**: <met / broken / at risk>
Why: <one line tied to the design>
Fix: <one concrete change>
```

Order findings by impact. End with the single change that would help most.
