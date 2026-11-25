# Settings — the gacha manager

Every setting lives in one GM window, the **gacha manager**. Open it from:
- *Configure Settings → Rutz's Gacha & Loot → **Gacha manager***
- the **Gacha manager** button in the 🎁 window
- the macro `game.rutzGacha.manage()`

Foundry's settings list holds only this button and **Wheel sound volume** (per player, 50% by default). Changes show at once in open game windows. Chances already given use the current price and count too.

## Rewards tab
The tier odds of exploration finds. See [Prizes & item tables](Prizes-and-Item-Tables).

## Prize list tab
What can come out at a level, with excludes and counts. See [Prizes & item tables](Prizes-and-Item-Tables#prize-list).

## Games tab
The treasure wheel's check.

| Setting | Default | |
|---|---|---|
| Checks | Survival · Nature · Perception | switch skills on and off; the player picks one of them. Other systems (not PF2e or D&D 5e): one dice formula |
| No check | Off | on: the card gives the chance without a roll |

## Rules tab

### Chances
| Setting | Default | |
|---|---|---|
| Chance after rest | On | a check card after Rest for the Night |
| Cash cap | 100% | 50–200% · scales the cash cap of [Hand out loot](Hand-out-Loot) (PF2e only) |
| Reward level | The character | Party average |
| DC | Level DC (GM Core table; D&D 5e: 12 + proficiency) | Fixed, 1–60 · other systems always use the fixed DC (15) |

### Re-tries
| Setting | Default | |
|---|---|---|
| Most re-tries | 3 | 0–10 (a failure gets none) |
| Price | Auto | 40% of an average find at that level |

The line below shows the price at the party's level now. Examples: [Treasure wheel](Treasure-Wheel#the-price-of-a-re-spin).

### Screen
| Setting | Default | |
|---|---|---|
| Finds look like | Pictures | Icons: an icon by the item's kind (items added to the inventory always keep their own picture) |
| Play | All at once | One at a time: a queue, everyone watches · needs the GM online (see [Treasure wheel](Treasure-Wheel#playing-together-or-one-at-a-time)) |
| Turn time limit | 90 s | 20–600 s · shown only for One at a time |
| Players always see the button | Off | off: the 🎁 button shows only while they have a chance |

Next: [FAQ](FAQ)
