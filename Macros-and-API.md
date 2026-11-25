# Macros & API

Once the world is ready, use `game.rutzGacha`. (The module sets nothing on `game.modules.get("rutz-pf2e-gacha").api`.)

| Call | |
|---|---|
| `offer(actors)` | Posts a **Search the campsite** card for those characters (player characters only). |
| `open(actor)` | Opens that character's treasure wheel. |
| `spin(actor)` | Spends one try on the character's waiting chance and draws its prize (a re-try costs the price). `null` when there is no try left or it is not their turn. |
| `take(actor, index, { cash })` | Gives the character the pull at that position (0 = the first); with `cash: true` the coins instead. `null` when there is no such pull. |
| `ticket(actor)` | The character's waiting chance, or `null`. |
| `party()` | The characters the GM window lists (the PF2e party, else the player characters). |
| `manage(tab)` | GM: opens the gacha manager. `tab`: `"rewards"`, `"pool"` (prize list), `"games"` or `"rules"`. |
| `history(actorId)` | Opens the [gacha log](Gacha-Log). With a character id it shows only that character. |
| `openLoot()` | GM: opens [Hand out loot](Hand-out-Loot). |
| `drawFromPool({ level, tier, shift })` | One exploration find from the prize list, honouring excludes and counts. `tier` is drawn by the odds when left out; `shift`: `-1` / `1` moves the odds a tier. It does not count down: call `claimStock` before handing it out. |
| `claimStock(id)` | Counts one down through the active GM. Resolves `true` when there was one left, it has no count, or no GM is online. |
| `prizeId(prize)` | The id of a find for `claimStock`. |
| `poolList("forage", level)` | What can come out, by tier: `[{ tier, chance, own, entries }]`. |
| `edition` | `"lite"` in this module. |

`tables()` and `odds()` remain for old macros; they open the gacha manager's Rewards tab.

Example — a chance for the selected tokens:
```js
const actors = canvas.tokens.controlled.map(t => t.actor).filter(a => a?.type === "character");
game.rutzGacha.offer(actors);
```

Example — another module gives a find and counts it:
```js
const api = game.rutzGacha;
const p = api.drawFromPool({ level: 3 });
if (await api.claimStock(api.prizeId(p))) console.log(p); // { tier, kind, name, qty, … }
```
