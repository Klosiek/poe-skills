# Playbook: build upgrade

Goal: a ranked upgrade path with trade searches, prices and craft-vs-buy advice.

1. If the build was not just reviewed, do steps 1 to 11 of [build-review.md](build-review.md) to get a verified baseline. If it was, reuse that baseline and scenario.
2. **Find candidates.** Use PoB rankings where available (supports, anoints, runes, item and passive worth, tree candidates, stat weights), similar poe.ninja builds recomputed in PoB, and hypotheses about uniques and rare mods ([../principles/hypotheses-then-variants.md](../principles/hypotheses-then-variants.md)).
3. **Subtract first.** Look for wasted points, supports, Spirit gems or item mods before adding new ones.
4. **Cover everything.** Upgrades consider life, curse reduction or immunity, poison, bleeding, freeze, stun threshold, resistances, the main defense core, speed, and Spirit efficiency. Item rarity only after the build is well assembled.
5. **Every slot.** Weapons, helmet, body armour, gloves, boots, amulet, rings, belt, flasks and charms, jewels including special jewels, and runes or soul cores in every socket (`runes --slot ... --socket N`). For a small resistance gap, price the cheap fixes (rune or soul core, jewel, catalyst, PoE2 resistance flux) before an expensive item. In PoE2, before rejecting a candidate that uncaps a resistance, try converting a resistance with a flux on that item or on another equipped item ([../references/defense-checklist.md](../references/defense-checklist.md), Resistance fluxes). Put the fix in the socket whose current augment matters least, including unmodeled effects, and respect rune limits.
6. **Run each candidate** in PoB. Record DPS and EHP change, and the blast radius. Check gem attribute requirements after each item change; PoB does not warn about them. Check `SpiritUnreserved` after any Spirit change. Rerun damage changes with `--boss none` and `--boss boss` to see whether they also hold for mapping. Apply weapon set tree swaps in a copy of the XML ([../references/path-of-building.md](../references/path-of-building.md), Weapon sets).
7. **Combine.** Run the chosen changes together as one variant, because single gains do not add up.
8. **Trade searches.** One search per recommended item, with the exact trade text of the mods, sensible min values, and stat groups (And for required mods, Count for alternatives, Weighted Sum for stat weights, Not for unwanted mods). For a PoE2 magic or rare item that needs an elemental resistance, use a Count group with min 1 over Fire, Cold and Lightning resistance instead of one fixed element, and plan the flux that converts it ([../references/trade-search.md](../references/trade-search.md), Resistances with fluxes).
9. **Price estimates.** Range, currency, source and date.
10. **Craft vs buy.** For weapons, armour pieces, rings and amulets, estimate the cost of crafting (base, currency, expected attempts from known odds) against buying. If crafting odds or costs are unknown, say so and compare only what is known.
11. **Budget tiers.** If the budget is unknown, give cheap, medium and expensive options.
12. **Review.** If the builder phase has not run for this upgrade path, run it. Then run the adversarial review once ([adversarial-review.md](adversarial-review.md)).
13. **Answer.** Ordered upgrade list with cost, DPS and EHP effect, trade link, and craft-vs-buy verdict.
