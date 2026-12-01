# UX Principles (Claude skill)

A Claude skill for designing and reviewing interfaces with established UX and perception principles. Organized by design problem (grouping, decisions, memory, interaction, motivation), not as a list of names. Each principle carries an evidence grade (A/B/C) and a measurable check.

## Contents

```
ux-principles/
├── SKILL.md                 # skill: workflow, symptom map, evaluation
├── AGENT.md                 # reviewer agent definition
└── references/
    └── principles.md        # principles by problem, grades, checks
```

## Installation

Via [skills.sh](https://www.skills.sh/) (requires Node.js 22.20+):

```powershell
npx skills add Demcruise/ux-principles
```

Or manually:

```powershell
git clone https://github.com/Demcruise/ux-principles.git "$HOME\.claude\skills\ux-principles"
```

Restart your Claude Code session. The skill activates when you ask for a design review or mention principles such as Fitts, Hick, or cognitive load.

## Examples

- "Review this checkout page."
- "This menu is too long. Which principles apply?"
- "Why is this button hard to tap on mobile?"

## Sources

The principles come from the psychology and HCI literature (Fitts, Hick, Miller, Gestalt, Tesler, and others). The writing and structure of this repo are original. A popular collection that inspired the idea: [lawsofux.com](https://lawsofux.com/) by Jon Yablonski, for further reading. Not officially affiliated.
