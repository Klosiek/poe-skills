# Defense checklist

Run this for every build and every change. Record the value and its source (PoB key, character sheet).

## Pool and main defense

- Life, Energy Shield, Mana (if used as a defense).
- EHP (`TotalEHP`) and maximum hit taken per damage type.
- Main defense core: life; armour + armour applies to elemental damage; evasion + deflection (PoE2); energy shield; or a mix such as evasion + deflection + energy shield, or armour + energy shield.
- PoE1: spell suppression instead of deflection; block and spell block; endurance charges; Fortify; guard skills. Verify what exists in the current patch.

## Resistances

- Fire, Cold, Lightning at cap (75% base cap unless modified), and over-cap margin for resistance-reducing map mods or curses.
- Chaos resistance.
- Maximum resistance increases.

## Resistance fluxes (PoE2)

When changing gear in PoE2, treat Fire, Cold and Lightning resistance modifiers on magic and rare items as interchangeable, because a flux can convert one into another. This lets you fix a resistance gap without replacing the item, and lets a new item carry the wrong element.

| Flux | Converts a random modifier of | Into |
|---|---|---|
| Blazing Flux | Cold or Lightning Resistance | Fire Resistance |
| Chilling Flux | Fire or Lightning Resistance | Cold Resistance |
| Crackling Flux | Fire or Cold Resistance | Lightning Resistance |
| Void Flux | Fire, Cold or Lightning Resistance | Chaos Resistance |

Rules (1.0.0 patch notes, poe2db.tw, poe2wiki.net):

- Only magic and rare items. Do not plan a flux on unique, corrupted, sanctified or mirrored items.
- One flux converts one random eligible modifier, and it cannot create a second modifier of the same type. If the item has two eligible modifiers, both outcomes are possible; check that either outcome is acceptable.
- The new modifier keeps an equivalent tier, but its value is rerolled. Test the low end of that tier's range.
- Maximum resistance and hybrid elemental + chaos modifiers are eligible too, so they can be the one converted. "to all Elemental Resistances" is not converted.
- No flux converts Chaos back to an elemental resistance. Void Flux gives a lower number than the elemental modifier; read the equivalent range on poe2db.tw before using it.

How to use them:

1. Before replacing an item over a resistance gap, look for an over-capped resistance on an equipped magic or rare item that a flux can move to the missing element.
2. When a candidate item would uncap a resistance, try a flux on that item or on another equipped item before rejecting the candidate.
3. Run the converted item in PoB with an `items` variant that uses the edited item text, together with the other changes.
4. Search for items with a Count group over the three resistances instead of one fixed element ([trade-search.md](trade-search.md), Resistances with fluxes).
5. Add the flux price to the cost of the change and name the flux and the item it goes on.

PoE1 has no fluxes. Do not apply this section there.

## Ailments, curses, stun

- Curse reduction or curse immunity (PoE2 `CurseEffectOnSelf`, 100 means full effect).
- Poison (avoidance, immunity, flask or charm).
- Bleeding and Corrupted Blood.
- Freeze and chill.
- Ignite, shock, and other damaging or debilitating ailments in that game.
- Stun threshold and stun avoidance (`StunThreshold`, `StunAvoidChance`), ailment threshold (`AilmentThreshold`).
- PoE2 charms and their slots; PoE1 flasks and their ailment removal.

## Recovery

- Life and ES recovery: leech, regeneration, recoup, recharge, on hit, flasks. Check whether the life flask can actually be used and whether another item drains its charges.
- Mana sustain for the main skill: compare `ManaPerSecondCost` with every recovery source, not only `ManaRegenRecovery`. Check mana leech (`ManaLeechGainRate`), mana on hit (`ManaOnHitRate`), mana on kill (`ManaOnKill`), mana flasks (PoB counts flask recovery only for flasks whose effect is not removed) and mana cost efficiency. Do not call sustain a problem from cost versus regeneration alone ([path-of-building.md](path-of-building.md), Mana and resource sustain).

## Block, avoidance and mitigation

- Block, evasion, deflection or suppression, armour and physical damage reduction.
- Damage taken conversion or shifts, if the build uses them.

Flag every gap. A gap in resistances, ailment protection or stun often kills more often than low EHP.
