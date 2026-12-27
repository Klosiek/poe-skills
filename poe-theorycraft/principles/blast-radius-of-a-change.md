# Blast radius of a change

For every change, work out what else it touches, then verify the result with a run.

## What a change can touch

- **Attributes and requirements.** Losing Strength, Dexterity or Intelligence can disable gems or gear.
- **Resistances and caps.** Swapping an item can uncap a resistance. In PoE2, check whether a resistance flux can fix that before rejecting the swap ([../references/defense-checklist.md](../references/defense-checklist.md), Resistance fluxes).
- **Spirit or reservation (PoE1 auras).** A lost source can disable a persistent buff or aura.
- **Passive points.** A jewel or item that grants points or allocates notables changes the tree.
- **Conditions.** Low life, charges, ailments, buffs on you or the enemy, weapon sets.
- **Triggers and cooldowns.** A support or item can change trigger rates, cooldowns or costs.
- **Sustain.** Mana or life cost, leech, regeneration, flask and charm charges.
- **Keystones and uniques** that disable mechanics (for example a keystone that removes a damage type or defense).

## Procedure

1. Write down the change and everything it touches.
2. Find the one fact the change depends on (for example "Spirit stays non-negative").
3. Run it in PoB as one variant with all dependent changes included. Read DPS, EHP, resistances, attributes, Spirit or reservation.
4. Report what changed besides the intended effect, and whether the change is still good.
