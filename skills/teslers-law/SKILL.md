---
name: teslers-law
description: |
  Applies Tesler's Law (Conservation of Complexity) (evidence grade C) in UX review and design decisions.
  Use when a team debates who should handle complexity (user vs system), smart defaults, or how many settings to expose. Gives what the evidence supports, what not to claim, and a testable check.
  For a full multi-principle review, use `ux-principles`.
---

# Tesler's Law (Conservation of Complexity)

**Evidence grade:** C

- Grade C: lore, weak, or over-extended to UI. Use it to raise a question, never as proof that a design is wrong.

## What the evidence supports

An informal rule from practice: complexity can be moved to the user, the application developer, or the platform.

## Do not claim

A measure of irreducible complexity.

## Use it in a review

1. List each step of complexity in the task.
2. Mark who bears each step today: user, application, or platform.
3. Move steps to the system where it is safe: defaults, autofill, inference.

Record the finding as: principle (grade), status (meets / at risk / breaks), why, one concrete fix, and the check below.

## Check

Who bears each step, user or system?

## Sources

Tesler's own account via the archived Saffer interview and his site (read). Formulated 1983-85 at Apple, not at PARC. "Read" means the source text or abstract was read; "cited" means only the citation was confirmed.

## Related

- `occams-razor`
- `cognitive-load`
- `postels-law`
- `ux-principles` for a full review across principles
