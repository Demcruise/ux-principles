---
name: hicks-law
description: |
  Applies Hick's Law (Hick-Hyman) (evidence grade B) in UX review and design decisions.
  Use when menu or navigation length, number of options, or decision time is discussed. Gives what the evidence supports, what not to claim, and a testable check.
  For a full multi-principle review, use `ux-principles`.
---

# Hick's Law (Hick-Hyman)

**Evidence grade:** B

- Grade B: real effect, narrow or mixed. State it with its conditions.

## What the evidence supports

Choice reaction time grows roughly with log2(n+1) for equally likely, known alternatives.

## Do not claim

That fewer menu items are always faster. Visual search and learned layouts fall outside the law.

## Use it in a review

1. Decide whether users know their target (choice) or must look for it (search). Search is an IA and scanning problem: grouping, order, labels.
2. For novices, surface a default or recommended option.
3. For experts, do not hide items they use; keep positions stable so they can learn them.
4. Measure before cutting items.

Record the finding as: principle (grade), status (meets / at risk / breaks), why, one concrete fix, and the check below.

## Check

Time to first correct selection with known targets, before vs after.

## Sources

Hick 1952 (abstract read); Hyman 1953 (cited, not read). "Read" means the source text or abstract was read; "cited" means only the citation was confirmed.

## Related

- `choice-overload`
- `millers-law`
- `serial-position-effect`
- `ux-principles` for a full review across principles
