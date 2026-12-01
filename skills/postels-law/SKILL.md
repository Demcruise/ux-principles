---
name: postels-law
description: |
  Applies Postel's Law (Robustness Principle) (evidence grade B (engineering maxim)) in UX review and design decisions.
  Use when form input formats (phone, date, card, postcode), validation rules, or format error messages are designed or reviewed. Gives what the evidence supports, what not to claim, and a testable check.
  For a full multi-principle review, use `ux-principles`.
---

# Postel's Law (Robustness Principle)

**Evidence grade:** B (engineering maxim)

- Grade B: real effect, narrow or mixed. State it with its conditions.

## What the evidence supports

Accept varied input and send strict output.

## Do not claim

Tolerating unsafe or ambiguous input. RFC 9413 warns that liberal acceptance can entrench bad input.

## Use it in a review

1. Accept harmless format variation: spaces, dashes, case, leading and trailing whitespace.
2. Normalize to one canonical form before storing or displaying.
3. Reject unsafe or ambiguous input (for example 03/04 as a date) with a message that names the expected format.
4. Be liberal in format and strict in meaning.

Record the finding as: principle (grade), status (meets / at risk / breaks), why, one concrete fix, and the check below.

## Check

Validate and normalize inputs; reject unsafe ones.

## Sources

RFC 761, RFC 1122 (read); RFC 9413 critique (read). "Read" means the source text or abstract was read; "cited" means only the citation was confirmed.

## Related

- `chunking`
- `teslers-law`
- `ux-principles` for a full review across principles
