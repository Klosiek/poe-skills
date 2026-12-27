---
name: poe-farming
description: Finds, verifies, improves and invents currency farming strategies for Path of Exile 1 and Path of Exile 2, with tablet or scarab trade links and profit per hour. Use when the user asks for a farming strategy, how to farm a currency or item, or an atlas, tablet or scarab setup.
---

# PoE farming strategies

This skill shares principles and references with the sibling `poe-theorycraft` skill. Keep both folders in the same skills directory.

Before starting, read [../poe-theorycraft/SKILL.md](../poe-theorycraft/SKILL.md) sections 2 to 5 for the shared rules, principles and review process. Use [../poe-theorycraft/references/sources.md](../poe-theorycraft/references/sources.md) for sources and [../poe-theorycraft/references/multi-agent-review.md](../poe-theorycraft/references/multi-agent-review.md) for multi-agent review.

Goal: recommend, improve or invent a currency farming strategy for PoE1 or PoE2, verified step by step, with trade links and profit per hour.

1. **Frame.** Game, league, patch, the user's goal (which currency or item, time per session), budget, and the build's strength and speed.
2. **Search current strategies.** Find what players farm now for this game and league: recent videos, streams, Reddit, Maxroll, guides. Date each source.
3. **Verify step by step.** For each candidate strategy, check every step against game data and patch notes: how the mechanic spawns, what it drops, area level requirements, which atlas or passive tree nodes affect it, which Atlas Master or equivalent options apply.
4. **Gather the details.**
   - PoE2: tablet types and their modifiers (exact trade text and ranges), unique tablets, tablet uses, waystone mods, biomes, Atlas tree and mechanic trees, Atlas Master options.
   - PoE1: scarabs and their effects, map modifiers, fragments, Atlas passive tree and league trees, any current equivalent.
   - Mechanics such as Delirium, Abyss, Breach, Ritual, Expedition: current rules from patch notes and data.
   - User reports about bugs, caps, stacking limits and drop behavior.
5. **Improve or invent.** Fix wrong steps, combine mechanics, or design a new strategy. Hypotheses are allowed, but mark each as an unconfirmed hypothesis that may prove true after in-game verification, and give a simple in-game test for it.
6. **Trade links.** Always give trade links for the tablets (PoE2) or scarabs and consumables (PoE1). PoE2 tablets must have 10 uses remaining (`pseudo.pseudo_number_of_uses_remaining` min 10) and the recommended mods. The only exception is a unique tablet whose fixed maximum is below 10; use that maximum and say so. Use And for required mods, Count for "at least N of these", Weighted Sum for scored combinations, Not to exclude bad mods. Name mods with the trade site text. See [../poe-theorycraft/references/trade-search.md](../poe-theorycraft/references/trade-search.md).
7. **Setup cost.** Price the tablets or scarabs, waystones or maps, and other inputs per run.
8. **Profit per hour.** Estimate from maps or runs per hour, cost per run, expected drops and current prices. Show the inputs. If any input is a guess, mark the profit per hour as a hypothesis.
9. **Build fit.** Say what the strategy demands from the build (speed, survivability against the mechanic).
10. **Review.** For large strategy tasks use the multi-agent review; always run [adversarial-review.md](../poe-theorycraft/playbooks/adversarial-review.md) on the final strategy.
11. **Answer.** The strategy step by step (setup, tree, master, tablets or scarabs with trade links, map loop), profit per hour with its label, hypotheses and how to test them, and sources.
