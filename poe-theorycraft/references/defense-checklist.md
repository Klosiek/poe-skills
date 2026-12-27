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
