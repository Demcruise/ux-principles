---
name: fitts-law
description: |
  Applies Fitts's Law (evidence grade A) in UX review and design decisions.
  Use when buttons or tap targets are small or hard to hit, controls sit far from where the pointer or thumb is, or target size and placement are debated. Gives what the evidence supports, what not to claim, and a testable check.
  For a full multi-principle review, use `ux-principles`.
---

# Fitts's Law

**Evidence grade:** A

- Grade A: strong, replicated effect. State as a finding; still check the boundary.

## What the evidence supports

Movement time rises with log2(2A/W), where A is distance and W is target width. Shannon form: MT = a + b·log2(A/W + 1).

## Do not claim

Anything about search or decision time. Visual size is not clickable size.

## Use it in a review

1. Measure the hit area (not the visible shape) and the distance from where the pointer or thumb usually starts.
2. Enlarge hit areas with padding before enlarging visuals.
3. Place frequent targets near the starting point; on desktop, screen edges and corners make targets effectively larger.
4. Keep destructive targets away from frequent ones, with spacing between adjacent targets.
5. Compare against platform minimums as a separate check (WCAG 2.2 target size, Apple HIG, Material). Those come from guidelines, not from Fitts.

Record the finding as: principle (grade), status (meets / at risk / breaks), why, one concrete fix, and the check below.

## Check

Measure target size and distance; compare with the device's fitted a and b.

## Sources

Fitts 1954 (read). "Read" means the source text or abstract was read; "cited" means only the citation was confirmed.

## Related

- `hicks-law`
- `doherty-threshold`
- `ux-principles` for a full review across principles
