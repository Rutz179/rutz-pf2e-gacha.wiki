# High & Low

> A **Plus edition** feature.

Bet on the next card of a real 52-card deck to make the pot grow.

## A hand
1. **Draw a card** — the first card turns over and the **pot** (one find) appears. A J, Q or K first starts the pot at uncommon.
2. Bet on the next card; each button shows its odds.

   | Bet | If right |
   |---|---|
   | Higher / Lower | +1 rung |
   | Red / Black | +2 rungs |
   | Suit ♠ ♥ ♦ ♣ | +3 rungs |

3. When the rungs of a tier are full, the pot becomes a find of the next tier. A rung within a tier swaps it for another find of that tier.
4. **Swap** (once) — put the face-up card away and turn the next one over, without spending a bet. The answer to a 7 in the middle.
5. The hand ends on one of these:
   - **a wrong bet** — the pot is lost and only a **consolation** (a bite of food) is left
   - the cards run out
   - the pot reaches legendary
   - **Stop**

Default rules:
- 5 cards = the first card + 4 bets
- ace low
- the same rank counts as wrong

**Rungs per tier** — right bets in a row to go up a tier:

| | → Uncommon | → Rare | → Epic | → Legendary |
|---|---|---|---|---|
| Exploration finds | 3 | 3 | 4 | 4 |
| Battle loot | 3 | 3 | 3 | 3 |

## A new hand
- When a hand ends, its pot stands as a result. Take it, or deal a **New hand · cost (n left)**.
- New hands cost and count like the other games' re-tries.
- With *last result only* (the default), a new hand throws the result before it away.

## The check
- **Critical success** — when a hand ends with the pot still in it (stopped, out of cards, or taken), the pot goes up a tier.
- **Failure** — one hand only, no new hands, and the pot drops a tier when the hand ends.
- A lost pot stays a consolation either way.

## The deck and card counting
- The grid under the pot (4 suits × 13) lights the cards seen from this deck; the face-up card is gold.
- By default the deck **carries on**: new hands keep drawing from the same deck, so counting pays. When fewer cards are left than a hand needs, a new deck is opened (and announced).
- A new deck puts **3 random cards away**.
  - **Hidden** by default: nobody knows them, and the odds on the buttons count them as unseen. The odds stay honest, but counting can never be certain.
  - **Shown**: they appear striped in the grid (hover for the list) and are left out of the odds.

## By the numbers
A careful player with the default settings, over one chance after a success (the free hand + 3 new hands):

| Going for | Exploration finds | Battle loot |
|---|---|---|
| Uncommon, then stop | 97% | 97% |
| Rare only | 70% | 70% |
| Epic only | 16% | 26% |

- A single hand reaches uncommon a little over half the time, so bad days come in streaks.
- The play worth the most is the gamble "epic or nothing", and its average worth is close to the treasure wheel's.
- The comparison table in the gacha manager's Games tab works this out for your settings.

## Settings (gacha manager → Games → High & Low)
| Setting | Default | |
|---|---|---|
| Checks | Perception · Deception · Society | the player picks one; or *No check* |
| Starting pot | J·Q·K: one tier up | K only · always common · by the odds |
| Same number | Counts as wrong | Push |
| Cards | 5 | 2–20, or ∞ no limit (until the deck runs out) |
| Swaps | 1 | 0–5 |
| Deck | Carry on | New each hand |
| Burned cards | 3 · hidden | 0–10 · shown |
| Rungs per tier | the table above | 1–9 for each set and tier |
| Each bet | free | a % of the Rules tab's price |

If bets cost coins and the character is short, the bottom line says "Not enough coins — 5 sp".

Next: [Kuji](Kuji)
