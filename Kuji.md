# Kuji

> A **Plus edition** feature.

A board of numbered tickets the GM makes ahead of time. Each prize is set when the board is made; every pull takes a ticket off for good, and everyone can see what is left.

## Drawing
1. Pick **Kuji** on the chance card and roll. The board opens with the tickets still on it and a line like "Left: Epic 1 · Rare 2 · Uncommon 3 · Common 14".
2. Click tickets to pick them, then press **Draw**. The check decides how many:

   | Result | |
   |---|---|
   | Critical success | pick two, keep the better |
   | Success | pick one |
   | Failure | pick two, get the worse |
   | Critical failure | no chance |

   With one ticket left, it is yours whatever the result. The ticket you don't get goes back unseen.
3. The prize shows as in the other games: **Take** it, or take its value in **Coins**.

- One pull per chance: no re-tries.
- Taken tickets show their prize on the board (hover: what it was and who took it).
- The GM's screen decides the pulls one after another. If two players pick the same ticket at once, one gets it and the other is told *Someone just took it: pick again.*
- No GM online, or an empty board: Kuji drops out of the game list on new cards. A player already holding a Kuji chance gets **Use the wheel** instead.

## Making a board (gacha manager → Games → Kuji)
| Setting | Default | |
|---|---|---|
| Checks | Perception · Society · Thievery | the player picks one; or *No check* |
| Tickets | 20 | 10 · 20 · 30 |
| Scene · level | Battle loot · the party's level | Exploration finds |
| Tickets per tier | from the scene's odds | −/+ for each tier |

Then **Make a new board**. Making a new one while tickets are left asks first; **Clear board** empties it.

Tickets per tier from the default odds:

| Tickets | Exploration finds (common / uncommon / rare / epic / legendary) | Battle loot |
|---|---|---|
| 10 | 8 / 1 / 1 / 0 / 0 | 7 / 2 / 1 / 0 / 0 |
| 20 | 16 / 3 / 1 / 0 / 0 | 14 / 3 / 2 / 1 / 0 |
| 30 | 23 / 5 / 2 / 0 / 0 | 21 / 5 / 3 / 1 / 0 |

- The prizes come from the [prize list](Prizes-and-Item-Tables#prize-list) at the board's level (bans and counts apply).
- Above the form the GM sees the board as it stands: every ticket with its prize, and how many are left.
- In the games comparison table, Kuji shows what is left on its board instead of odds.

Next: [Hand out loot](Hand-out-Loot)
