# Slots, jewels, passive points and unlocks

## Every slot

When creating or upgrading a build, review every slot, not only the weapon:

- Weapons and off-hand (including weapon swap sets). In PoE2, note which weapon set the export has active and which set the main skill uses.
- Helmet, body armour, gloves, boots.
- Amulet, rings, belt.
- Flasks and, in PoE2, charms.
- Jewels in every socket.

For each slot note: current item, what it contributes, the weakest point, and a candidate upgrade with trade search and price.

## Special jewels

Check specific jewels that can change a build. Names verified against PoE2 trade item data and the PoB2 fork data on 27 Dec 2026:

- **Megalomaniac** (PoE1 and PoE2): allocates random notables.
- **Pale Sovereign's Demand** (PoE2). It grants Affinities (Lesser, Moderate, Greater).
- **Heart of the Well** (PoE2).
- **Against the Darkness** (PoE2).
- **Timeless Jewels**: PoE2 has Heroic Tragedy, Undying Hate and others; PoE1 has its own Timeless Jewels (Lethal Pride, Brutal Restraint, Militant Faith, Elegant Hubris, Glorious Vanity). Verify names for the current patch.
- Other PoE2 jewels worth checking: From Nothing, Controlled Metamorphosis, Prism of Belief, Split Personality, Voices, The Adorned, Grand Spectrum, Flesh Crucible.
- PoE1: cluster jewels and Forbidden Flesh / Forbidden Flame, where relevant.

Search the trade site for jewel variants with the notables or mods the build wants, using Count groups for "at least N of these notables".

## Passive points

- Count the points the build actually spends and compare them with the points the character has. If the tree spends more than the character has, fix it before recommending anything else. Adjust the tree to the available points: drop low-value nodes first.
- Do not use the PoB2 fork's `passivePoints` output as the spent points. In `ai/pobai.lua`, `countAllocated()` counts every allocated node that is not a class start and has no ascendancy, so it includes free campaign reward nodes and weapon set nodes.

### Method for PoE2 1.0

1. Decode the XML. Read the allocated ids from `<Spec ... nodes="...">`, and the weapon set nodes from `<WeaponSet1 nodes="...">` and `<WeaponSet2 nodes="...">` (and `WeaponSet3` if present).
2. Load the tree data of the build's `treeVersion` (`src/TreeData/<version>/tree.json` in the PoB2 fork).
3. Classify each allocated node:
   - ascendancy nodes (`ascendancyName`): ascendancy points, counted separately (PoB allows 8);
   - class start (`classesStart`, for example node 44683 "SIX" for Shadow/Monk): not counted;
   - free nodes (`isFreeAllocate`, campaign rewards and boons such as Gembloom Skull or Uhtred's Boon): cost no points;
   - weapon set nodes (listed under `WeaponSet1` / `WeaponSet2`): paid from regular points once, and limited by weapon set points;
   - everything else, including jewel sockets: regular points.
4. PoB's own rule (`Modules/Build.lua`, `EstimatePlayerProgress`): `normalPassives = PointsUsed - (sum of weapon set nodes - largest weapon set)`. `PointsUsed` is `CountAllocNodes()`, which excludes free nodes, class starts and ascendancy nodes. Each weapon set may use at most 24 weapon set points plus conversions.
5. Budget: regular points = level - 1, plus `ExtraPoints` (`--metric ExtraPoints`, from ascendancy notables that grant passive points). Weapon set points = 24 from the campaign (12 rewards of +2, guides updated for 1.0), plus 1 from Olroth's Boon if unlocked, plus conversions such as Master at Arms. Olroth's Boon is not a tree node, so the export does not show whether it was claimed.
6. Compare `normalPassives` with `(level - 1) + ExtraPoints + weapon set points available` (24 if the campaign rewards were collected). Report the numbers. Also check that each weapon set uses no more weapon set points than available.

7. A live character export cannot really spend points the character lacks. If `normalPassives` is one above the budget, the likely cause is Olroth's Boon; report that and ask the user to confirm. Only treat a larger gap, or a gap in a hand-made build, as an overspent tree.

Example: 146 paid nodes, 24 nodes in each weapon set. `normalPassives` = 146 - (48 - 24) = 122.

## Unlockable permanent bonuses

Builds must not assume bonuses the character does not have. Ask which are unlocked when it matters.

PoE2 examples, from guides updated for 1.0 (verify for the current patch):

- Campaign Spirit: +30 (Act 1), +30 (Act 3), +40 (Act 5), 100 in total.
- Campaign resistances: 10% to each element.
- Expedition Remnant Boons, once per character: **Uhtred's Boon +10 maximum Spirit**, Vorana's Boon +5% to all Elemental Resistances, Medved's Boon 5% increased maximum Life and Mana, Olroth's Boon one extra weapon set passive point. Uhtred's, Vorana's and Medved's Boons are free tree nodes; Olroth's Boon is not in the tree. List the boons missing from the export and show what each would add.
- Choice rewards such as stun threshold, ailment threshold, or defensive lessons.

PoE1: check the pantheon, bandit choice and quest rewards that give resistances or points.

Record the assumed bonuses in the build notes.

## Gem attribute requirements

Gear swaps can drop Strength, Dexterity or Intelligence below what a socketed gem needs. PoB does not warn about this. Check the attributes after every gear candidate. In the PoE2 fork, read the highest requirement across gear and gems from `--metric ReqDex`, `--metric ReqStr` and `--metric ReqInt`. The requirement uses the gem's own level, not bonus levels from items or jewels ([path-of-building.md](path-of-building.md), Attribute requirements).
