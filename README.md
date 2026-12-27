# PoE theorycrafting and farming skills

A set of AI skill files for Path of Exile 1 and Path of Exile 2 build theorycrafting and currency farming strategies. The structure follows poteto-mode (a root router, playbooks, principles, adversarial review), rewritten for PoE.

## Layout

```
poe-skills/
  README.md
  poe-theorycraft/
    SKILL.md                          router: picks the playbook, lists non-negotiables
    playbooks/
      build-review.md                 analyze a pasted build, what to change first
      build-upgrade.md                ranked upgrade path with trade links, prices, craft vs buy
      build-creation.md               new builds and league starters
      build-comparison.md             compare builds on equal terms
      adversarial-review.md           adversaries try to break the result; only proven findings survive
      design-a-playbook.md            when no playbook fits
    principles/
      real-numbers-only.md
      prove-it-with-a-run.md
      explain-the-number.md
      defense-first-ehp-always.md
      blast-radius-of-a-change.md
      smallest-change-first.md
      subtract-before-you-add.md
      enjoyment-and-speed.md
      hypotheses-then-variants.md
      attack-the-premise.md
      exhaust-the-design-space.md
      fresh-sources-and-patch-check.md
      label-uncertainty.md
    references/
      path-of-building.md             PoE2 fork CLI (ai/pobai.py), PoE1 PoB, limits
      trade-search.md                 URL format, stat groups, tablet uses, prices
      defense-checklist.md
      slots-jewels-and-unlocks.md
      sources.md
      multi-agent-review.md           3-5 builders, 3-5 adversaries, sequential fallback
  poe-farming/
    SKILL.md                          find, verify, improve or invent farming strategies
```

There are two skills: `poe-theorycraft` for builds and `poe-farming` for currency farming strategies. `poe-farming` reuses the principles and references in `poe-theorycraft`, so install both side by side.

## Install

Copy both the `poe-theorycraft` and `poe-farming` folders into the skills directory your agent reads, keeping the subfolders:

- Claude Code: `~/.claude/skills/` (personal) or `.claude/skills/` (project).
- Agents that read `~/.agents/skills`: put both folders there.
- Other hosts: add both folders wherever the host loads `SKILL.md` files, or paste `SKILL.md` into the project instructions and keep the other files next to it so the agent can open them.

Check the host's documentation for the exact location.

## Use

- Paste a build (PoB code, pobb.in, pastebin or poe.ninja link) and ask what to change.
- Ask for an upgrade path, a new build, a league starter, or a comparison.
- Ask for a farming strategy for PoE1 or PoE2.

For PoE2 numbers, install the Path of Building PoE2 fork <https://github.com/Klosiek/PathOfBuilding-PoE2> and run `python ai/pobai.py setup` (Python 3.8+ and LuaJIT 2.1). For PoE1, use Path of Building Community; its numbers come from the desktop app or from a driver on top of its `HeadlessWrapper.lua`.

## Notes

- Trade stat ids are looked up live from the official trade data endpoints. The files do not hardcode mod ids, except the PoE2 tablet uses filter, which was verified on 27 Dec 2026.
- League names change. The agent reads the current leagues from the trade data endpoints.
