# Sticky

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

A Cursor Agent Skill (and compatible with other coding agents) that audits or designs apps for daily-return engagement using a six-step habit framework.

**Phase 1 — get them in:** The Itch · Lazy Thumb · Paved Path  
**Phase 2 — bring them back:** Slot Machine · Bottomless Pit · Piggy Bank

Every audit ends with a responsible-design check so recommendations build retention without dark patterns.

## When to use it

- A feature or flow isn’t sticking — low D1/D7 retention, shallow sessions
- You’re designing onboarding or a core loop from scratch
- You want concrete, screen-level fixes (tap counts, defaults, dead ends), not “improve UX”

Paste a spec, share screenshots, or point the agent at your codebase (Flutter, React Native, web, and others).

## Installation

### Any agent ([skills CLI](https://github.com/vercel-labs/skills))

```bash
npx skills add VEMUC002/sticky
```

Global install for one agent or all:

```bash
npx skills add VEMUC002/sticky --global --agent cursor
npx skills add VEMUC002/sticky --global --agent '*'
```

### Cursor (manual)

Clone into your project or personal skills folder:

```bash
git clone https://github.com/VEMUC002/sticky.git .cursor/skills/sticky
# or: ~/.cursor/skills/sticky
```

### Cursor plugin metadata

This repo includes [`.cursor-plugin/plugin.json`](.cursor-plugin/plugin.json) for marketplace-style discovery.

## Usage examples

```
Run a sticky audit on our onboarding flow in lib/onboarding/
Why aren’t people coming back after day 1?
Design a habit loop for a local events discovery app
Score my checkout flow on all six steps
```

The agent returns a verdict, scorecard, step-by-step gaps, loop analysis, responsible-design notes, and a prioritized roadmap.

## Framework credits

The six steps extend ideas familiar from behavioral design and product habit literature (including the four-part “hook” model popularized by Nir Eyal’s *Hooked*). Step names, audit format, responsible-design checklist, and implementation notes in [SKILL.md](SKILL.md) are original to this skill and released under the MIT License.

## License

MIT — see [LICENSE](LICENSE). Copyright (c) 2026 Chandra Teja Vemulapalli.