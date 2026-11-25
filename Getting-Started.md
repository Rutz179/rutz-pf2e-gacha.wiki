# Getting started

## Install
1. Foundry → **Add-on Modules** → **Install Module**.
2. Paste the manifest URL and install:
   ```
   https://github.com/Rutz179/rutz-pf2e-gacha/releases/latest/download/module.json
   ```
3. In your world → **Manage Modules** → enable **Rutz's Gacha & Loot**.

Requirements: Foundry VTT v13–v14. Made for Pathfinder 2e; D&D 5e and other systems work too.
- The interface follows Foundry's language (English or Korean).
- Where items come from:
  - PF2e: its equipment compendium — the Korean copy when a PF2e Korean translation module provides one.
  - D&D 5e: the SRD equipment of the world's rules (2024 or 2014).
  - Other systems: the items in the world's **Items** sidebar. Put them in folders named *Common*, *Uncommon*, *Rare*, *Epic* and *Legendary* to set their tier (an item's own rarity field works too); items without a tier can come out at any tier.

### In other systems
- D&D 5e: the card comes after a **long rest**; checks are 5e skills, the level DC is 12 + the proficiency bonus, and a natural 20 or beating the DC by 10 counts as a critical success.
- Other systems: no rest hook, so the GM gives chances with the 🎁 button. The check is a dice formula (1d20 by default) against a fixed DC (15 by default, Rules tab). Coins work only when characters keep coins in the usual place (`system.currency`); without them there are no paid re-spins and no cash.

## How a chance arrives
- **After Rest for the Night** — one **Search the campsite** card in chat for everyone who rested (Rules tab: *Chance after rest*).
- **From the GM** — the 🎁 **Treasure wheel (gacha)** button in the Rutz toolkit group. See [Chance cards](Chance-Cards#giving-a-chance).
- **From the loot window** — **Give gacha chances** in [Hand out loot](Hand-out-Loot) posts the card instead of handing out items.

- The 🎁 button sits in the Rutz toolkit group on the left.
- Players see it only while their character has a chance. To show it always, turn on *Players always see the button* in the Rules tab.
- For a player it opens their own waiting chance.
- The GM also has a **Hand out loot** button (a money bag) of its own at the bottom of the token controls, in reach right after a fight.
- A chance stays on the character until it's used: closing a window or logging out loses nothing, and the player is reminded on login.

## First setup
The GM sets everything in the **gacha manager**. Open it from either place:
- *Configure Settings → Rutz's Gacha & Loot → Gacha manager*
- the **Gacha manager** button in the 🎁 window

The defaults work as they are. See [Settings (gacha manager)](Settings).

Next: [Chance cards](Chance-Cards)
