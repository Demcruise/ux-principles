---
name: law-of-proximity
description: |
  Applies Law of Proximity (evidence grade B) in UX review and design decisions.
  Use when spacing, whitespace, labels that sit far from their fields, or unclear grouping in a layout or form. Gives what the evidence supports, what not to claim, and a testable check.
  For a full multi-principle review, use `ux-principles`.
---

# Law of Proximity

**Evidence grade:** B

- Grade B: real effect, narrow or mixed. State it with its conditions.

## What the evidence supports

Nearer elements are seen as grouped, and the cue adds up with similarity. Evidence comes from lab dot patterns.

## Do not claim

That specific UI spacing ratios work. No UI test was found.

## Use it in a review

1. Check that each label is closer to its own field than to the neighbor.
2. Make within-group gaps clearly smaller than between-group gaps.
3. Use a small spacing scale so gaps differ by visible steps.

Record the finding as: principle (grade), status (meets / at risk / breaks), why, one concrete fix, and the check below.

## Check

Squint or blur test: is the within-group gap clearly smaller than the between-group gap?

## Sources

Wertheimer 1923 (cited); Kubovy & van den Berg 2008 (cited); Wagemans et al. 2012 (read). "Read" means the source text or abstract was read; "cited" means only the citation was confirmed.

## Related

- `law-of-similarity`
- `law-of-common-region`
- `chunking`
- `ux-principles` for a full review across principles
