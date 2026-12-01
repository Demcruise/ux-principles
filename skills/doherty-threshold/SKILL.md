---
name: doherty-threshold
description: |
  Applies Doherty Threshold (evidence grade C for the '400 ms' figure) in UX review and design decisions.
  Use when an interface feels slow, loading states or spinners are discussed, or someone cites '400 ms'. Gives what the evidence supports, what not to claim, and a testable check.
  For a full multi-principle review, use `ux-principles`.
---

# Doherty Threshold

**Evidence grade:** C for the '400 ms' figure

- Grade C: lore, weak, or over-extended to UI. Use it to raise a question, never as proof that a design is wrong.

## What the evidence supports

Faster system response raised productivity in 1980s terminal work (about 180 vs 371 transactions per hour at 3 s vs 0.3 s).

## Do not claim

'400 ms' as a measured threshold. It was not found in the source text.

## Use it in a review

1. Measure real interaction latency (median and p95) for the key actions.
2. Rank slow interactions by how often they happen.
3. For unavoidable waits, test feedback (skeleton, progress) against none on perceived wait.
4. If 400 ms is cited as a standard, explain that the source does not contain it.

Record the finding as: principle (grade), status (meets / at risk / breaks), why, one concrete fix, and the check below.

## Check

Time real interactions; test perceived wait with and without progress feedback.

## Sources

Doherty & Thadhani 1982 (two readings; neither contains 400 ms). Earliest 400 ms attribution found is a secondary site. "Read" means the source text or abstract was read; "cited" means only the citation was confirmed.

## Related

- `peak-end-rule`
- `flow-state`
- `ux-principles` for a full review across principles
