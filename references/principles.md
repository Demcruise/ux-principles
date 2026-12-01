# UX principles by problem, with evidence grades

Audit date: 2026-12-01. Each entry was traced to a primary source where it could be opened. "Read" means the source text or abstract was read; "cited" means only the citation was confirmed; UNVERIFIED means not confirmed. Many publisher pages were blocked, so several primaries are "cited" only.

## Grades

| Grade | Meaning | How to use in a review |
|---|---|---|
| A | Strong, replicated effect | State as a finding; still check the boundary |
| B | Real effect, narrow or mixed | State with its conditions |
| C | Lore, weak, or over-extended to UI | Use as a prompt for a question, never as proof; say so |

Rules: never cite a C principle as the reason a design is wrong. Never present a number from a lab study as a UI threshold unless the "Check" column says it is one.

## Grouping and hierarchy

| Principle | Grade | Source (status) | Supported claim | Do not claim | Check |
|---|---|---|---|---|---|
| Proximity, Similarity | B | Wertheimer 1923 (cited); Kubovy & van den Berg 2008 (cited); Wagemans et al. 2012 (read) | Nearer or more alike elements are grouped; the two cues add up. Lab dot patterns. | That specific UI spacing ratios work. No UI test found. | Squint or blur test; is within-group gap clearly smaller than between-group gap? |
| Common region | B | Palmer 1992 (metadata read) | Items inside one boundary tend to be grouped. | That more boxes means more clarity; boxing everything dilutes it (inference). | Remove the border; does grouping survive? |
| Uniform connectedness | B (weak form) / C (strong "first" claim) | Palmer & Rock 1994 (cited); disputed in Wagemans et al. 2012 (read) | Connected elements group strongly. | That connection decides what is read first. | Do lines or connectors map to a real relationship? |
| Prägnanz | C | Koffka (UNVERIFIED); Wagemans et al. 2012 II (read) | Perception tends toward simple organization; "simple" is not well defined. | That a "simpler" layout performs better. Use as a metaphor only. | None. Ask a concrete question instead. |
| Isolation (Von Restorff) | B (memory) / C (UI) | von Restorff 1933 (cited via MacLeod 2020 abstract) | The odd item in a list is better remembered. | That a highlighted button gets more clicks; that many highlights still isolate. | Five-second test: what do people recall? |

## Choices and decisions

| Principle | Grade | Source (status) | Supported claim | Do not claim | Check |
|---|---|---|---|---|---|
| Hick-Hyman | B | Hick 1952 (abstract read: information gained at a roughly constant rate, about 5 bits/s); Hyman 1953 (cited, not read) | Choice reaction time grows with log2(n+1) for equally likely, known alternatives (the log form is the standard secondary summary, not confirmed from the primaries). | That fewer menu items are always faster; scanning and learned layouts are outside the law. | Time to first correct selection with known targets, before vs after. |
| Choice overload | B, contested | Iyengar & Lepper 2000 (read); Scheibehenne et al. 2010 meta-analysis (abstract read: mean effect near zero); Chernev et al. 2015 (summary read) | Effect appears under some conditions (complex sets, unclear preferences). | "Fewer options always converts better"; the 6 vs 24 jam numbers as a rule. | A/B on option count, only where users lack clear preferences. |
| Cognitive bias | A (core effects) / C (UX bias lists) | Tversky & Kahneman 1974 (cited); Ruggeri et al. 2020 replication (cited) | Anchoring and loss aversion replicate. | That a bias list is a UX method. | Name the bias, the task, and the evidence for this population. |

## Memory and attention

| Principle | Grade | Source (status) | Supported claim | Do not claim | Check |
|---|---|---|---|---|---|
| Miller 7±2 | C as UI rule | Miller 1956 (read) | Two separate limits (absolute judgment, memory span); Miller said the shared "seven" is probably coincidence. | A cap of 7 on menus, tabs, or lists. | Do not use. Test the actual list with a first-click test. |
| Working-memory capacity (Cowan ~4) | B, contested | Cowan 2001 (page read) | About 4 chunks under controlled recall conditions. | That UI lists should hold 4 items; recognition tasks differ. | Does the task force recall across screens? Show the info instead. |
| Chunking | B | Miller 1956 (read); Gobet et al. 2016 (read) | Familiar groupings improve recall (phone numbers). | That any visual grouping is a chunk. | Do users already know the grouping? |
| Working memory model | A (dual-task effects) | Baddeley & Hitch 1974 (read) | Concurrent load impairs reasoning and comprehension. | Specific item limits for UI. | Remove need to remember across steps. |
| Cognitive load | B (learning) / C (UI) | Sweller 1988 (abstract read: conventional problem solving uses capacity that schema acquisition needs); de Jong 2010 critique (read) | Heavy demands hurt learning; load types are hard to separate. | That less content is always better. | Task time and error rate, before vs after removing an element. |
| Selective attention, banner blindness | B | Benway & Lane 1998 (cited); NN/g 2018, 26 participants (read) | Users skip ad-like areas and ad-like styling. | That placement alone decides what is seen. | Eye-tracking or click map; fixations per area. |
| Serial position | A (lab) / C (UI) | Murdock 1962 (cited); Glanzer & Cunitz 1966 (cited) | First and last list items are best recalled in free recall. | That menu order works the same way; menus are recognition tasks. | Test item recall or selection by position. |
| Zeigarnik | C (memory) / B (resumption) | Zeigarnik 1927 (cited); Ghibellini & Meier 2025 meta-analysis (record read) | No reliable memory advantage for unfinished tasks; people tend to resume them. | That unfinished states are remembered. | Resume rate after interruption. |
| Peak-end | B | Kahneman et al. 1993 (record read); Fredrickson & Kahneman 1993 (abstract read) | Retrospective ratings neglect duration. | That a good ending offsets a slow flow in real time. | Post-task rating vs measured time. |

## Interaction and speed

| Principle | Grade | Source (status) | Supported claim | Do not claim | Check |
|---|---|---|---|---|---|
| Fitts's Law | A | Fitts 1954 (read) | Movement time rises with log2(2A/W); Shannon form MT = a + b·log2(A/W + 1). | Anything about search or decision time; visual size ≠ clickable size. | Measure target size and distance; compare with the device's fitted a, b. |
| Response time (Doherty) | C for "400 ms" | Doherty & Thadhani 1982 (two readings of the text, a scan and a blog transcription: neither contains 400 ms; the report number was not confirmed). Earliest 400 ms attribution found: a secondary site, which cites a different venue. | Faster responses raised productivity in 1980s terminal work (about 180 vs 371 transactions/hour at 3 s vs 0.3 s). | "400 ms" as a measured threshold. | Time real interactions; test perceived wait with and without progress feedback. |
| Postel's Law | B (engineering maxim) | RFC 761, RFC 1122 (read); RFC 9413 critique (read) | Accept varied input, send strict output. | Tolerating unsafe or ambiguous input. | Validate and normalize inputs; reject unsafe ones. |

## Expectations and learning

| Principle | Grade | Source (status) | Supported claim | Do not claim | Check |
|---|---|---|---|---|---|
| Jakob's Law | C | Nielsen, "The End of Web Design", Alertbox, 2000-07-23 (read; no study cited) | Observation: users spend most time on other sites and expect familiar patterns. | That deviation always hurts. | First-click test on the custom pattern vs the convention. |
| Mental models | C (UI form) | NN/g (read); Craik, Johnson-Laird, Norman (UNVERIFIED) | Users hold varying beliefs about how a system works. | That you can match "the" mental model without research. | Card sort or think-aloud with the target group. |
| Paradox of the active user | B/C | Carroll & Rosson 1987 (cited); Nielsen 1998 (read) | Users start using before learning. | That help is useless; it must be minimal and in context. | Do users reach the first success without docs? |

## Motivation and progress

| Principle | Grade | Source (status) | Supported claim | Do not claim | Check |
|---|---|---|---|---|---|
| Goal-gradient | B | Hull 1932 (cited); Kivetz et al. 2006 (read: about 20% faster purchases near a visible reward goal) | People speed up near a clear, visible goal. | That any progress bar motivates; open-ended tasks. | Completion rate with vs without visible progress. |
| Flow | B | Csikszentmihalyi 1990 (cited); Fong et al. (abstract read); Abuhamdeh 2020 (read) | Challenge-skill balance is an antecedent; the link is moderate. | That a UI feature creates flow. | Interruption count per task; do not measure "flow" directly. |
| Parkinson's Law | C | Parkinson 1955, The Economist (read via archived copy) | Satirical essay: work expands to fill the time; its main argument is about staff growth (about 5.5%/yr, Admiralty examples). No experimental test. | Use as evidence for UI time limits. | None. |

## Simplicity and priorities

| Principle | Grade | Source (status) | Supported claim | Do not claim | Check |
|---|---|---|---|---|---|
| Occam's razor | C | Stanford Encyclopedia entry on Ockham (read) | Methodological heuristic: prefer fewer assumptions when predictions are equal. | That simple is always more usable. | Does removal change task success? |
| Tesler's Law | C | Tesler's own account via the archived Saffer interview and his site (read): formulated 1983-85 at Apple (MacApp), not at PARC | Informal rule from practice: complexity can be moved to user, application developer, or platform. | A measure of irreducible complexity. | Who bears each step, user or system? |
| Pareto | B (statistics) / C (design rule) | Juran 1974 (read) | Skewed distributions often have a few dominant causes. | A fixed 80/20 split. | Rank features or errors by usage or cost from real data. |
| Aesthetic-usability | B | Kurosu & Kashimura 1995 (read); Tractinsky 1997 (read); Tractinsky et al. 2000 (abstract read) | Attractive interfaces are rated as more usable, mostly perception. | That attractive designs perform better. | Measure task success, not only ratings. |

## Not verified

Checked again on 2026-12-01 using only openly readable sources. Still not read at primary level: Hyman 1953, Hull 1932 (the 1934 follow-up that cites it was read), Zeigarnik 1927 and its 1938 translation, Murdock 1962, Palmer & Rock 1994, Benway & Lane 1998, Carroll & Rosson 1987. Hick 1952 and Sweller 1988 are abstract-level only. Treat these rows as secondary-source summaries; the gap is closed only by someone with library access.
