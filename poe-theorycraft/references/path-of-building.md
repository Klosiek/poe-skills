# Path of Building for agents

Use the right planner for the game:

- **PoE2:** Path of Building PoE2. When available, use the extended fork <https://github.com/Klosiek/PathOfBuilding-PoE2>, which adds a command line driver for agents.
- **PoE1:** Path of Building Community for PoE1, <https://github.com/PathOfBuildingCommunity/PathOfBuilding>.

## Loading a build

A build arrives as a PoB code, a pobb.in link, a pastebin link, a poe.ninja PoB link, an XML file, or a plain description.

- PoB code: base64url decode, zlib inflate, read the XML. Read class, ascendancy, level, tree and tree version, skills and supports, items, config, and the saved stats if present.
- pobb.in and pastebin: fetch the raw code.
- poe.ninja PoB links (`poe.ninja/poe1/pob/<id>`, `poe.ninja/poe2/pob/<id>`): `pobai.py import` accepts the PoE2 ones. Build guide videos often put such a link in the YouTube description, and guide indexes such as poebuilds.cc list "poe.ninja" / "pobb.in" links on their build cards (checked 27 Dec 2026).
- poe.ninja profile character pages (`poe.ninja/poe1/profile/.../character/<name>`, `poe.ninja/poe2/profile/<account>/<league>/character/<name>`): the page itself does not contain the PoB code, and the fork's `import` refuses these URLs ("no public raw endpoint"). Get the build from the page's own Path of Building export through a normal browser: open the character page, use its Path of Building button and copy the code (the fork's `AI_GUIDE.md` describes the same route). If you have no browser, ask the user for the PoB code. Do not call poe.ninja's internal `/api/...` endpoints, and do not switch fetch clients or otherwise work around a 403 or a Cloudflare challenge. Do not log into a PoE or poe.ninja account.
- Plain description: build it in PoB yourself only if you can, otherwise ask for a PoB code.

## PoE2 fork CLI (`ai/pobai.py`)

Facts below come from the fork's `README.md` and `AI_GUIDE.md` (fork version 0.27.0, game version 1.0, checked 27 Dec 2026). Re-read `AI_GUIDE.md` in the installed copy, because commands can change.

Setup: Python 3.8+ and LuaJIT 2.1, then `python ai/pobai.py setup` in the repository or unpacked release folder. Every command prints JSON; `--table` prints a short summary.

`BUILD` can be an XML file, a file with a PoB code, the code itself, or a pobb.in, poe.ninja PoB or pastebin URL.

| Goal | Command |
|---|---|
| Start here: numbers, skills, warnings, mod lines PoB ignores | `python ai/pobai.py audit BUILD` |
| All main numbers | `python ai/pobai.py stats BUILD --skill "..." --boss pinnacle` |
| What is in the build | `python ai/pobai.py list skills BUILD`, `list items BUILD [--raw]` |
| Config option names | `python ai/pobai.py list config BUILD [filter]` |
| Find a passive | `python ai/pobai.py list node BUILD "text" [--search-stats]` |
| Best support gem | `python ai/pobai.py supports BUILD [--group NAME] [--replace GEM]` |
| Best amulet anoint | `python ai/pobai.py anoints BUILD` |
| Best rune for a socket | `python ai/pobai.py runes BUILD --slot "Body Armour" [--socket N]` |
| Worth of each item, passive or gem | `python ai/pobai.py worth BUILD --kind items\|passives\|gems [--least]` |
| Best passives per point | `python ai/pobai.py tree BUILD [--max-points 6] [--smalls]` |
| Stat weights | `python ai/pobai.py weights BUILD [--preset offence,defence] [--sort-by TotalEHP]` |
| Weighted trade link for a slot | `python ai/pobai.py trade BUILD --slot "Ring 2" [--max-price 5 --currency divine]` |
| Any what-if | `python ai/pobai.py compare BUILD --variants variants.json` |
| Decode to XML | `python ai/pobai.py import BUILD -o build.xml` |

Shared options: `--skill NAME`, `--part N`, `--boss none|boss|pinnacle|uber`, `-c KEY=VALUE` (repeatable; `--config` is the long form), `--full-dps "A,B"`, `-m "MOD TEXT"` (custom modifier lines), `--metric KEY` (repeatable, adds a PoB output key that the default output leaves out, for example `SpiritReserved`, `SpiritUnreserved`, `ManaRegenRecovery`, `Dex`). `--full-breakdown` lists every Full DPS skill. `--full` is ambiguous and fails; do not pass `--full-breakdown` to `compare`. `supports`, `anoints`, `runes` and `worth` take `--by dps|fulldps|ehp`.

Variants for `compare` are JSON objects that can set `skill`, `boss`, `config`, `fullDPS`, `mods`, `items` (item text, API JSON, or remove), `treeAdd`, `treeRemove` and `gems` (`{"group": ..., "replace": ..., "with": ...}`, `{"group": ..., "add": ...}`, `{"group": ..., "remove": ...}`). An item can be copied from another build with `--item "Ring 1=pob:<BUILD>#Ring 2"`.

Output keys: `CombinedDPS` (main skill hit + ailments + Impale), `FullDPS`, `TotalEHP`, `SecondMinimalMaximumHitTaken`, `<Type>MaximumHitTaken`, `Life`, `EnergyShield`, `Spirit`, `Armour`, `Evasion`, resistances. `variants[].delta` shows before and after. Always read `warnings`.

Deltas are relative to the baseline of that same `compare` call. Pass the chosen scenario (`--boss`, `-c ...`) to every `compare` call, so all deltas share one baseline. If a call used another baseline, recompute the percentage from the absolute values.

## Weapon sets (PoE2)

The export stores the active weapon set in `<Items ... weaponSet="N">` and `<ItemSet ... weaponSet="N">`. Skill groups carry `set1` / `set2`. `pobai.py` has no weapon-set option. If the saved set is not the set the main skill is enabled on, gems and passives of the other set are inactive. Spirit can read 0 reserved on the wrong set even when CombinedDPS looks the same. Before the baseline, check which set the main skill uses, and if needed switch both `weaponSet` attributes in a copy of the XML. Report Spirit on that set.

`tree` and `treeAdd` allocate nodes in the shared (non weapon set) mode. Two consequences:

- A candidate whose path starts at a node of the other weapon set is not reachable from the main skill's set. Adding it promotes that other set's branch to shared nodes, so its gain is not real. Check the path root of every tree candidate in the tree data and drop those rooted in the inactive weapon set.
- A shared node costs a point on both weapon sets. To swap weapon set nodes for other nodes on the same set, edit a copy of the XML: change both `<Spec nodes>` and the matching `<WeaponSetN nodes>`, then compute that copy.

## Attribute requirements

PoB does not put unmet gem attribute requirements into `warnings`. After an item, jewel or passive change, compare Strength, Dexterity and Intelligence (`--metric Dex` and so on) with the requirement of each socketed gem. The PoE2 fork exposes the highest requirement across items, skill gems and support gems as `--metric ReqDex`, `--metric ReqStr`, `--metric ReqInt` (`Modules/CalcPerform.lua`). Prefer these keys over computing the requirement by hand. Check all three attributes.

The requirement follows the gem's own level, not bonus levels. PoB computes it from `gemInstance.level` (`reqLevel = grantedEffect.levels[gemInstance.level].levelRequirement`, then `calcLib.getGemStatRequirement`: `round((5 + (levelRequirement - 3) * 1.7) * (multi / 100) ^ 0.9) + 4`). A +levels item or jewel does not raise it; lowering the gem's own level does. A candidate that drops an attribute below the requirement is not an upgrade, even if DPS and EHP rise.

Fork rules worth keeping:

- Start with `audit`. Tell the user which "not in the numbers" lines touch the question.
- 0% does not mean useless. Utility, duration, weapon set passives and unmodeled mechanics can show 0%.
- Rankings assume the build's config. Read a top result's text and check its condition.
- `supports` picks the support to replace, and a conditional support whose condition is off in the saved config shows 0% and becomes that target. Before replacing it, look for the condition in the build itself: another skill, weapon set, item or passive that reliably creates it. For example, a support that needs a Melee Hit Recently can be fed by a melee skill on the other weapon set. When the build itself supplies the condition, turn it on in the baseline (`-c <condition>=true`, names from `list config`), say why, and rerun `supports`. Do not recommend replacing that support as the top change. Then check every other socket: rerun `supports --replace "<gem>"` for each current support, because the default run only replaces one gem. If the build has no reliable source of the condition, keep the saved config and ask the user whether the condition is up when that changes the advice.
- Check the other config assumptions the same way. A condition can be implied by the build: in PoE2, life reservation can put the character on Low Life automatically (PoB: Low Life when unreserved Life is at or below `LowLifePercentage`, 35% by default). Removing a reservation support can switch Low Life off and cost the damage of every Low Life bonus. Check `LifeReserved`, `LifeUnreserved` and `LowLifePercentage` before calling such a support wasted or removing it.
- `trade` returns a `?q=` URL with the URL-encoded full JSON, not the gzip path id in [trade-search.md](trade-search.md), and its Weighted Sum query can be rejected for anonymous requests ("Query is too complex"). Use it for stat weights, and build the delivered link as an And/Count search with the method in trade-search.md.
- Never present a change as an upgrade without a `compare` result for it, with all changes together.
- `trade` links are Instant Buyout only.
- `supports` does not check the Spirit budget and can suggest a second gem of a family already used in another group. Rerun every candidate on a Spirit gem with `--metric SpiritUnreserved` and reject any that goes below 0.
- `runes` ranks every augment that fits the slot. Check limits (`limit`, `limitId` in `src/Data/ModRunes.lua`) against augments already socketed elsewhere, and check `canSocketInCorruptedSanctified` for corrupted items. Read the text of the augment being replaced: unmodeled effects (charge generation, rarity) show no loss. Run `runes` for every socket of every item, body armour included.
- Rankings use one boss preset. Rerun each recommended damage change with `--boss none` (no enemy resistances) and `--boss boss` (30% enemy elemental resistances) as well as `pinnacle`. Penetration and "against Rare or Unique Enemies" bonuses can turn negative against normal enemies.
- Check hidden config defaults behind a candidate: `enemyDistance` defaults to 20 (2 m), and flasks marked active in the export count as always used.
- Knight builds: the Squire's gear is missing from poe.ninja PoB codes. See `AI_GUIDE.md` section 2.

If the fork is not installed, use the PoE2 PoB desktop app or any headless setup you have, and say which one produced the numbers.

## Mana and resource sustain

Do not call mana sustain a problem from cost versus regeneration alone. Before judging it, read every recovery source PoB reports and every source it does not:

- `--metric ManaPerSecondCost --metric ManaCost --metric ManaRegenRecovery --metric ManaLeechGainRate --metric ManaOnHitRate --metric ManaOnKill`.
- Mana flasks: PoB adds flask recovery to regeneration only for flasks whose effect is not removed, so a normal mana flask does not show in `ManaRegenRecovery`. Check the flask slot and its mods.
- Mana on kill, mana leech, mana gained on hit, and mana cost efficiency from the tree, jewels and gear.
- Supports that change cost (Cost Multiplier) or regeneration (for example Clarity).

Supports and items that spend a resource per use (Rage, charges, flask charges) need the same check. PoB often only tests that the resource is present. Compute spend per second (amount × chance to spend × uses per second) and compare it with generation (`RageRegen`, charge sources). If generation cannot cover continuous use, say so and show the result at a realistic resource level.

Report the gap as numbers, and say which recovery sources exist. Call sustain a problem only if the sources together cannot cover the cost, or the user reports running out of mana.

## Similar builds

Similar builds must be imported into PoB and recomputed. Ways that worked on 27 Dec 2026 without logging in:

1. Search the web for the main skill plus ascendancy plus "pob" or "poe.ninja/poe2/pob". Guide videos often link `https://poe.ninja/poe2/pob/<id>` in the description.
2. Open a guide index such as `https://www.poebuilds.cc/poe2?skill=<Skill>` and follow the "poe.ninja" or "pobb.in" link on a build card.
3. Import with `python ai/pobai.py import <link> -o similar.xml`, then check class, ascendancy, level, skills, weapon sets and config before comparing.

The poe.ninja builds list (`poe.ninja/poe2/builds/<league>?skills=<Skill>`) shows character names but no account names or links in a plain fetch, and direct requests can get a Cloudflare challenge. Do not use internal endpoints or work around the challenge. If no importable similar build turns up, say what was tried, and ask the user for poe.ninja, pobb.in or PoB links, or for someone with a browser to copy the Path of Building export from the character page.

## PoE1 Path of Building

The PoE1 community PoB ships `src/HeadlessWrapper.lua`, a developer wrapper that runs PoB without its GUI under LuaJIT. It has no documented analysis CLI like `pobai.py`. Options:

1. Ask the user to open the build in PoB and send the Calcs tab numbers, or run the comparisons in the app.
2. If you can run LuaJIT, load the build through `HeadlessWrapper.lua` with your own driver script and read `build.calcsTab.mainOutput`. Say that the numbers came from that driver.
3. Decode the XML yourself for class, tree, skills and items, but do not compute DPS or EHP by hand and present it as PoB output.

Do not invent PoE1 CLI commands.

## What PoB does not model

- Mechanics newer than the installed PoB data.
- Some conditional, triggered or utility effects.
- Quest rewards and permanent bonuses missing from an import.
- Real combat behavior: positioning, uptime of buffs the config does not set.

When a needed fact is not modeled, ask the user to supply it (tooltip, character sheet, test) and continue.
