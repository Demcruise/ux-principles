---
name: chunking
description: |
  Applies Chunking (evidence grade B) in UX review and design decisions.
  Use when users read, copy, or type long codes, card numbers, phone numbers, or IBANs, or content is split into groups to help recall. Gives what the evidence supports, what not to claim, and a testable check.
  For a full multi-principle review, use `ux-principles`.
---

# Chunking

**Evidence grade:** B

- Grade B: real effect, narrow or mixed. State it with its conditions.

## What the evidence supports

Familiar groupings improve recall (phone-number formats are the classic case).

## Do not claim

That any visual grouping is a chunk. A group helps only if users already know it.

## Use it in a review

1. Find strings users must read, transcribe, or remember.
2. Display them in groupings users already know (local phone format, 4-4-4-4 card blocks).
3. Accept input with or without separators, then normalize (see `postels-law`).
4. For content grouping, confirm users recognize the groups; otherwise this is a layout question (`law-of-proximity`).

Record the finding as: principle (grade), status (meets / at risk / breaks), why, one concrete fix, and the check below.

## Check

Do users already know the grouping? Compare transcription error rate before vs after.

## Sources

Miller 1956 (read); Gobet et al. 2016 (read). "Read" means the source text or abstract was read; "cited" means only the citation was confirmed.

## Related

- `working-memory`
- `millers-law`
- `postels-law`
- `law-of-proximity`
- `ux-principles` for a full review across principles
