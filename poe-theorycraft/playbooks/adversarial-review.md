# Playbook: adversarial review

Adversaries try to break a change or a design. A finding survives only when a run proves it. Report the findings. Do not silently apply fixes; propose them.

## Frame

State the intent: what the build, upgrade or strategy is supposed to achieve for the user.

## Attack

Use 3 to 5 adversaries (or the sequential fallback). Each tries to break the design from its angle:

- **Defenses:** uncapped resistance, missing ailment or curse protection, low stun threshold, low maximum hit, recovery gaps. For a planned flux: the item can be modified, the target resistance is not already on it, every random outcome works, and the cap holds at the low end of the rerolled value.
- **Numbers:** wrong scenario, config that assumes buffs that are not up, a conditional support called wasted although the build itself supplies its condition, ignored mod lines, poe.ninja DPS copied instead of recomputed, single gains added together, deltas taken from different baselines, gains that exist only against one boss preset or at the default 2 m distance.
- **Mechanics and patch:** interactions changed or removed in the current patch, support gems that do not work with the skill, keystones or uniques that disable part of the build, rune or jewel limits exceeded, tree candidates reachable only from the other weapon set. Search the latest patch notes for every ascendancy notable, unique and skill in the build.
- **Resources:** Spirit or reservation overflow, mana sustain judged against every recovery source, supports that spend Rage, charges or flask charges faster than they are generated, passive points over budget (computed with the method in [../references/slots-jewels-and-unlocks.md](../references/slots-jewels-and-unlocks.md), not from `passivePoints` alone), assumed unlocks the character may not have, and bonuses such as Olroth's Boon that the export does not record.
- **Economy:** trade search with wrong mods or missing 10 uses on tablets, unrealistic prices, craft vs buy mistakes.
- **Strategies:** steps that depend on unverified spawn or drop rules, double-counted bonuses, capped modifiers, setup cost ignored.

## Prove

A run in PoE is a PoB recalculation, verified game data, a patch note, a trade check, or an in-game test ([../principles/prove-it-with-a-run.md](../principles/prove-it-with-a-run.md)).

- Keep a finding only if a run shows the problem and the problem breaks the intent.
- Drop findings that no run proves. Count them and say why.
- Merge findings with the same root cause.
- "No verified findings" is a valid result.

## Report

- **Intent.**
- **Findings:** for each verified finding, the run and its output, how it breaks the intent, and the proposed fix.
- **Dropped:** count and reason.
- **Open hypotheses:** what needs an in-game test.
