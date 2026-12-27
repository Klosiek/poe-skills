# Trade search links and price estimates

Give a trade search for every item, gem, jewel or tablet you recommend, and a price estimate.

## URL format (verified 27 Dec 2026)

| Game | Search page URL |
|---|---|
| PoE2 | `https://www.pathofexile.com/trade2/search/poe2/<League>/<id>` |
| PoE1 (PC realm) | `https://www.pathofexile.com/trade/search/<League>/<id>` |

- `<id>` is the search id. It is the inner `query` object of the search, serialized as compact JSON, gzip-compressed, then base64url-encoded without padding. The official API returns exactly this id, and a locally gzipped compact query reproduced it byte for byte for both games.
- URL-encode the league name (spaces become `%20`).
- Get current league names from `https://www.pathofexile.com/api/trade2/data/leagues` (PoE2) and `https://www.pathofexile.com/api/trade/data/leagues` (PoE1). On 27 Dec 2026 PoE2 listed `Conquerors of Wraeclast` and PoE1 listed `Covens`.
- The id does not carry `sort`. The page opens with its default sort.
- Console realms add the realm to the path in PoE1. Use PC unless the user says otherwise.

Two reliable ways to produce a link:

1. **Ask the official API.** POST the full body `{"query": {...}, "sort": {"price": "asc"}}` to `https://www.pathofexile.com/api/trade2/search/poe2/<League>` or `https://www.pathofexile.com/api/trade/search/<League>`. The response `id` goes into the page URL. The response also gives `total`, which helps price estimates. Respect rate limits.
2. **Encode locally.** Gzip the compact inner `query` JSON and base64url-encode it.

The PoE2 fork's `python ai/pobai.py trade BUILD --slot "..."` is not one of these two ways: it prints a `?q=` URL with the URL-encoded full JSON, and its Weighted Sum group can fail for anonymous requests. Take its stat weights, then build an And or Count search and produce the link with method 1 or 2.

If neither is possible, or a stat id cannot be confirmed, tell the user how to build the search on the trade site (category, stat texts, group types, min values) instead of giving a guessed link. Never invent stat ids.

## Query shape

```json
{
  "query": {
    "status": { "option": "securable" },
    "type": "Abyss Tablet",
    "stats": [
      { "type": "and", "filters": [
        { "id": "pseudo.pseudo_number_of_uses_remaining", "value": { "min": 10 } },
        { "id": "<stat id>", "value": { "min": 2 } }
      ] },
      { "type": "count", "value": { "min": 1 }, "filters": [
        { "id": "<stat id>" },
        { "id": "<stat id>" }
      ] }
    ],
    "filters": { "type_filters": { "filters": { "category": { "option": "map.tablet" } } } }
  },
  "sort": { "price": "asc" }
}
```

- `status.option`: `securable` (Instant Buyout), `available` (Instant Buyout and In Person), `online`, `any`. Runes and soul cores can return 0 results with `securable`; retry with `available` and say which status the price comes from.
- `type`: exact base type, optional. For a unique item, put the unique name in `name` and its base in `type`.
- Categories: PoE2 tablets `map.tablet`; PoE1 scarabs `map.scarab`; jewels `jewel`.

## Stat groups

The trade site supports these stat group types (GGG forum explanation, and the official API accepted `and`, `count`, `not` and `if` for both games on 27 Dec 2026):

| Group (`type`) | Meaning |
|---|---|
| `and` | Every listed stat must be present within its min/max. Default for required mods. |
| `count` | At least (or at most) N of the listed stats must match. This is how you express OR, for example "at least 1 of these 3 mods". |
| `weight` | Weighted Sum. Each stat has a `weight`; the weighted sum of the stat values must meet the group's min/max. |
| `not` | None of the listed stats may be present (within the range). |
| `if` | The stat may be absent, but if present it must fit the min/max. |

There is no separate `or` group type; Count is the OR-style filter.

Weighted Sum groups have a high complexity cost. Anonymous API requests were rejected with "Query is too complex" for a Weighted Sum group, while logged-in users get a higher limit. If a Weighted Sum link cannot be produced, describe the Weighted Sum setup for the trade site.

## Stat ids

- Look up ids in `https://www.pathofexile.com/api/trade2/data/stats` (PoE2) and `https://www.pathofexile.com/api/trade/data/stats` (PoE1). Match by the visible text.
- The same text can appear more than once in the data (for example "in Area" and "in Map" wording) with the same id. Match the id, not the wording variant.
- PoB2 fork data also stores trade stat ids (`src/Data/TradeSiteStats.lua`), but prefer the live endpoint.
- Describe mods to the user with the trade site text, not internal affix names.
- Keep the attributes the build's gems require. A pseudo total such as `pseudo.pseudo_total_dexterity` (`+# total to Dexterity`) can be a required filter, but a minimum on the new item does not guarantee the character stays above the requirement. Equip each candidate in PoB and check the attribute.

## Resistances with fluxes (PoE2)

In PoE2 a flux converts a Fire, Cold or Lightning resistance modifier into another element ([defense-checklist.md](defense-checklist.md), Resistance fluxes). When a magic or rare item needs an elemental resistance, search for any of the three with a Count group instead of requiring one specific element:

```json
{ "type": "count", "value": { "min": 1 }, "filters": [
  { "id": "explicit.stat_3372524247", "value": { "min": 35 } },
  { "id": "explicit.stat_4220027924", "value": { "min": 35 } },
  { "id": "explicit.stat_1671376347", "value": { "min": 35 } }
] }
```

- The ids are `#% to Fire Resistance`, `#% to Cold Resistance` and `#% to Lightning Resistance` (live PoE2 stat data, 28 Dec 2026). Set the min value to what the build needs.
- Use the explicit stats, not the pseudo totals (`+#% total to ... Resistance`). A pseudo total also counts implicits, runes and "all Elemental Resistances", which a flux does not convert.
- Keep the other required mods in an `and` group next to this one.
- If the item needs two resistance modifiers, set the group's `min` to 2. A flux then converts a random one of them, so check that every possible result works.
- Limit the search to items a flux can modify: `type_filters` `rarity` `rare` (or `magic`), and `misc_filters` `corrupted`, `sanctified` and `mirrored` set to `"false"`.
- Test each candidate in PoB after the conversion, at the low end of the modifier's tier, and add the flux price to the item price.

## Tablets (PoE2)

- Uses remaining: `pseudo.pseudo_number_of_uses_remaining`, text `# uses remaining (Tablets)`. Always set `min: 10` for recommended tablets.
- Tablet types in the PoE2 item data: Abyss, Breach, Delirium, Expedition, Irradiated, Overseer, Ritual, Temple Tablet, plus unique tablets.
- The 10-use rule is PoE2 only. If a unique tablet has a fixed maximum below 10 uses, use that maximum and say why.

## PoE1 equivalents

PoE1 has no PoE2 tablets. Farming setups use scarabs (category `map.scarab`), maps and map modifiers, fragments and atlas passives. Give trade links for the scarabs and other consumables a strategy needs. PoE1 stat data has a `# uses remaining` stat, but it is not the PoE2 tablet uses filter; do not apply the 10-use rule in PoE1.

## Price estimates

- Use current listings from the trade search (lowest realistic prices, ignoring obvious price-fix listings), the Currency Exchange, or poe.ninja economy pages. Name the source and date.
- Give a range, not a single number, and the currency (Divine, Exalted, Chaos).
- If you cannot see prices, say the estimate is missing and give the search link.
- Never buy, sell or trade for the user.
