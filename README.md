# UX Principles (Claude skills)

Claude skills for designing and reviewing interfaces with established UX and perception principles. The umbrella skill `ux-principles` is organized by design problem (grouping, decisions, memory, interaction, motivation). There is also one skill per law, 30 in all, covering the same set as [lawsofux.com](https://lawsofux.com/). Each principle carries an evidence grade (A/B/C) and a measurable check.

## Contents

```
ux-principles/
├── AGENT.md                          # reviewer agent definition
└── skills/
    ├── ux-principles/                # umbrella: workflow, symptom map, evaluation
    │   ├── SKILL.md
    │   └── references/principles.md  # source of truth: grades, sources, checks
    ├── fitts-law/SKILL.md            # one skill per law
    ├── hicks-law/SKILL.md
    └── ...                           # 30 single-law skills
```

`skills/ux-principles/references/principles.md` is the source of truth. If a grade or source changes there, update the matching single-law skill too.

Single-law skills: aesthetic-usability-effect, choice-overload, chunking, cognitive-bias, cognitive-load, doherty-threshold, fitts-law, flow-state, goal-gradient-effect, hicks-law, jakobs-law, law-of-common-region, law-of-proximity, law-of-pragnanz, law-of-similarity, law-of-uniform-connectedness, mental-model, millers-law, occams-razor, paradox-of-the-active-user, pareto-principle, parkinsons-law, peak-end-rule, postels-law, selective-attention, serial-position-effect, teslers-law, von-restorff-effect, working-memory, zeigarnik-effect.

## Installation

Via [skills.sh](https://www.skills.sh/) (requires Node.js 22.20+). The CLI finds every skill under `skills/`:

```powershell
npx skills add Demcruise/ux-principles
```

Or manually, copying each skill folder into your skills directory:

```powershell
git clone https://github.com/Demcruise/ux-principles.git "$env:TEMP\ux-principles"
Copy-Item -Recurse "$env:TEMP\ux-principles\skills\*" "$HOME\.claude\skills\"
```

Restart your Claude Code session. The umbrella skill activates when you ask for a design review. A single-law skill activates when you name a law or describe its symptom, for example "these tap targets are too small".

## Examples

- "Review this checkout page." → `ux-principles`
- "This menu is too long. Which principles apply?" → `ux-principles`, `hicks-law`
- "Why is this button hard to tap on mobile?" → `fitts-law`
- "Is 7±2 a real limit for nav items?" → `millers-law`

## Sources

The principles come from the psychology and HCI literature (Fitts, Hick, Miller, Gestalt, Tesler, and others). The writing and structure of this repo are original. A popular collection that inspired the idea: [lawsofux.com](https://lawsofux.com/) by Jon Yablonski, for further reading. Not officially affiliated.
