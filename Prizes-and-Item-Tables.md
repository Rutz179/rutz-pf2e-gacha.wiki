# Prizes & item tables

Each pull first decides a tier (common, uncommon, rare, epic, legendary), then gives a find of that tier that fits the character's level. A higher tier is always worth more than a lower one: at every level the tiers' value ranges don't overlap.

## Exploration finds
The treasure wheel and [Hand out loot](Hand-out-Loot) draw from this set.

| Tier | Mostly |
|---|---|
| Common | food (some cheap, a few drinks), camp gear (rations, torches …), a few coins |
| Uncommon | fine food, or a low healing potion |
| Rare | a healing potion up to the character's level, or a feast / fine drink |
| Epic | two of the best healing potions, or a potion / talisman |
| Legendary | a permanent magic item, or a purse of gold |

The table is for PF2e; D&D 5e draws the same kinds of finds from the SRD. In other systems each tier gives the world items set to that tier (see [Getting started](Getting-Started#install)).

Default odds: 78 / 15 / 5.5 / 1.3 / 0.2 %. The gacha manager's **Rewards** tab shows them; a critical success or a failure shifts them a tier (see [Chance cards](Chance-Cards)).

Food comes from the Rutz food catalog — the same items Rutz's PF2e Days eats and Rutz's PF2e Shop sells. With **Rutz's Camp Cooking** on, food finds are its ingredients from the party's region instead (no harvested parts; drinks stay as they are), so they can go into the pot.

## Reward level
The level of the character who rolled, by default. Rules tab → *Reward level* → the party's average.

## Prize list
Gacha manager → **Prize list** tab: everything that can come out at a level, the built-in finds included, with each one's chance. Excludes and counts set here apply to the treasure wheel and [Hand out loot](Hand-out-Loot).

- At the top: the **Level** (**Party** follows the party's level), a search box, **Include all** and **Reset all counts**.
- A heading row names the columns (**Name**, **Lv**, **Price**, **Chance**, **Exclude**, **Left**) and stays at the top while the list scrolls.
- Each tier folds open and shows its chance and how many finds it has.
- For each find:
  - **Exclude** — it never comes out.
  - the count box — how many are left. At 0 it comes out no more until refilled (↺ refills it to the first number).
    - Starting counts: permanent things (gear, rare runes …) 1; consumables, coins, food and fundamental runes (potency, striking …) no limit. Empty means no limit.
    - Things already handed out are struck through and marked *given*.
- A tier with nothing left gives from the tier below (*Nothing here — a lower tier gives instead.*).
- Excluding **Coins** or giving it a count covers every coin find.
- Coin finds are worth less than the things of their tier (about three quarters). In PF2e, once a level's cash is spent no coins come out (see [Hand out loot](Hand-out-Loot)).
- A count goes down when a find is taken (not when it is drawn), and the GM's screen keeps it: with no GM online the counts are not checked.

Next: [Settings (gacha manager)](Settings)
