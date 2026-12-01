---
name: law-of-similarity
description: |
  Applies Law of Similarity (evidence grade B) in UX review and design decisions.
  Use when links look like plain text, buttons are styled inconsistently, or one color means different things. Gives what the evidence supports, what not to claim, and a testable check.
  For a full multi-principle review, use `ux-principles`.
---

# Law of Similarity

**Evidence grade:** B

- Grade B: real effect, narrow or mixed. State it with its conditions.

## What the evidence supports

Elements that look alike are seen as grouped, and the cue adds up with proximity. Evidence comes from lab patterns.

## Do not claim

That specific style rules are proven by the law.

## Use it in a review

1. Same function, same appearance: list each interactive role and its style.
2. Different function, different appearance: find look-alikes that behave differently.
3. Find decoration that looks interactive but is not.

Record the finding as: principle (grade), status (meets / at risk / breaks), why, one concrete fix, and the check below.

## Check

Squint test, then click test: do elements that look alike behave alike?

## Sources

Wertheimer 1923 (cited); Kubovy & van den Berg 2008 (cited); Wagemans et al. 2012 (read). "Read" means the source text or abstract was read; "cited" means only the citation was confirmed.

## Related

- `law-of-proximity`
- `von-restorff-effect`
- `ux-principles` for a full review across principles
