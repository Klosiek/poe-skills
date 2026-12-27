# Multi-agent review

Every build is analyzed or created by 3 to 5 agents, then taken apart by another 3 to 5 agents who discuss, reject bad options and keep only the best.

## Phase 1: builders (3 to 5 agents)

Give each builder the same grounding: the goal, the build or constraints, game, league, patch, budget, the PoB baseline numbers, and the paths of this skill's references.

Suggested roles:

1. **Defense builder:** main defense core, resistances, ailments, stun, recovery, EHP.
2. **Offense builder:** main skill, supports, scaling, damage uptime.
3. **Gear and economy builder:** every slot, special jewels, trade searches, prices, craft vs buy.
4. **Speed and comfort builder:** movement speed, clear speed, skill speed, Spirit or reservation efficiency.
5. **Meta scout (optional):** similar builds on poe.ninja and current guides, recomputed in PoB.

Each builder returns: its proposal, the PoB runs behind it (scenario and numbers), trade searches, and what it rejected.

## Phase 2: adversaries (3 to 5 agents)

Each adversary gets all builder proposals and tries to break them. See [../playbooks/adversarial-review.md](../playbooks/adversarial-review.md).

Suggested roles:

1. **Defense adversary:** finds deaths: uncapped resistances, ailments, stun, low maximum hit.
2. **Numbers adversary:** reruns the PoB comparisons, checks scenarios, config and warnings.
3. **Mechanics and patch adversary:** checks interactions against current patch notes and game data.
4. **Economy adversary:** checks trade searches, prices, availability, craft vs buy.
5. **Practicality adversary:** Spirit or reservation, sustain, passive points, unlocks, speed and comfort.

This adversary phase is the adversarial review in [../playbooks/adversarial-review.md](../playbooks/adversarial-review.md). Run it once, after the ranked changes exist, not once here and again later.

The adversaries discuss: merge findings with the same root cause, drop findings no run proves, and reject options that fail. Keep only the best surviving option or combination.

## Fallback without subagents

If the host AI cannot spawn subagents, run the same roles yourself one after another: first each builder role, then each adversary role. Say in the answer that the multi-agent review ran sequentially in one agent.

## Coordinator duties

- Keep one baseline and one scenario for all agents.
- Do not average conflicting proposals. Decide with runs.
- Report which options were rejected and why, briefly.
