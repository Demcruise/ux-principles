---
name: pareto-principle
description: |
  Applies Pareto Principle (80/20) (evidence grade B (statistics) / C (design rule)) in UX review and design decisions.
  Use when someone cites 80/20 to prioritize features, bugs, or content. Gives what the evidence supports, what not to claim, and a testable check.
  For a full multi-principle review, use `ux-principles`.
---

# Pareto Principle (80/20)

**Evidence grade:** B (statistics) / C (design rule)

- Grade B: real effect, narrow or mixed. State it with its conditions.
- Grade C: lore, weak, or over-extended to UI. Use it to raise a question, never as proof that a design is wrong.

## What the evidence supports

Skewed distributions often have a few dominant causes.

## Do not claim

A fixed 80/20 split.

## Use it in a review

1. Get real data: feature usage, error counts, support volume, or cost.
2. Rank by that data and find where the curve actually flattens.
3. Do not assume the split; report the measured one.

Record the finding as: principle (grade), status (meets / at risk / breaks), why, one concrete fix, and the check below.

## Check

Rank features or errors by usage or cost from real data.

## Sources

Juran 1974 (read). "Read" means the source text or abstract was read; "cited" means only the citation was confirmed.

## Related

- `occams-razor`
- `teslers-law`
- `ux-principles` for a full review across principles
