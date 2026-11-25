# Hand out loot

One GM window to reward the party by hand — after a fight, or any time. Items come from the same [prize list](Prizes-and-Item-Tables#prize-list) as the games.

## Opening it
- the **Hand out loot** button (a money bag) at the bottom of the token controls
- the button in the XP pop-up of Rutz's PF2e HUD, when that module is on
- the macro `game.rutzGacha.openLoot()`

It never opens by itself.

## The window
**Top**
- *Exploration finds* — what the window draws from
- **Level** — the party's average by default
- the characters as portrait chips; click one to leave it out

**Items**
- **How many** + **Draw** — draws that many finds (things only, never coins). Items you dropped in stay; drawn ones are replaced.
- Each row: the find, its ★ tier and value, who gets it (a character, or the **Party stash** when the world has a PF2e party), ↻ draw again from the same tier, and **Remove**.
- **Spread** — deals the rows out to the characters one by one.
- Drag items in from a compendium or the sidebar to add them as they are.

**Cash**
- **Cash** in gp, and where it goes: **Split** among the characters or the **Party stash**.
- In PF2e the cash box opens with a **Suggested** amount.
  - This level's cap × one encounter's share by **Encounter** threat: trivial 4%, low 6%, moderate 8%, severe 12%, extreme 16%; never more than what is left.
  - The threat follows the fight that just ended, or moderate.
  - Type an amount to use your own; **Suggested** puts the suggestion back.
- In PF2e a bar shows **Cash this level: given / cap**.
  - The cap is the *Party currency* column of GM Core's Party Treasure by Level (Table 10-9) for four PCs, adding or taking away the *per additional PC* amount for each character more or fewer (the ticked characters count). For example, level 5 with four characters: 320 gp.
  - The cap is the cash a level *hands out*, not what the party already owns: their money and items are not counted. Level 6 with three PCs: 500 − 125 = 375 gp.
  - Cash given is kept per level; you can't write more than what is left. When it is all given: *This level's cash is all given: items only.*
  - Tick **Go past the cap** to give more anyway. **Clear count** sets the level's count back to 0.
  - Scale the cap (50–200%, default 100%) with **Cash cap** in the gacha manager's Rules tab.
  - Gacha coins (coin finds and cash-ins) count against the same level's cash. Once it is spent, the gacha gives no coins at that level and the cash-in option goes away.
- Other systems have no cap: just the amount. The **Party stash** is PF2e only, and cash needs a system whose characters keep coins (`system.currency`).

**Bottom**
- **Hand out** — gives the items and cash and posts one **Loot** card in chat saying who got what.
- **Give gacha chances** — posts [chance cards](Chance-Cards) for the ticked characters instead.
- **Show to players** — shows this list on the players' screens, read only. It follows your changes and closes when you click again or hand out.

Counts on the prize list go down only when you press **Hand out**.

Next: [Gacha log](Gacha-Log)
