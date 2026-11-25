# 매크로와 API

월드가 준비되면 `game.rutzGacha`로 쓸 수 있습니다. (`game.modules.get("rutz-pf2e-gacha").api`에는 아무것도 넣지 않습니다.)

| 호출 | |
|---|---|
| `offer(actors)` | 그 캐릭터들에게 **주변을 뒤져 보기** 카드를 올립니다(플레이어 캐릭터만). |
| `open(actor)` | 그 캐릭터의 보물 룰렛 창을 엽니다. |
| `spin(actor)` | 캐릭터에 남은 기회에서 한 번을 쓰고 상품을 뽑습니다(다시 하기면 가격을 냅니다). 남은 횟수가 없거나 차례가 아니면 `null`. |
| `take(actor, index, { cash })` | 그 순서(0이 첫 번째)에 나온 것을 캐릭터에게 줍니다. `cash: true`면 현금으로 줍니다. 그런 것이 없으면 `null`. |
| `ticket(actor)` | 캐릭터에 남은 기회, 없으면 `null`. |
| `party()` | GM 창에 나오는 캐릭터(PF2e 파티, 없으면 플레이어 캐릭터). |
| `manage(tab)` | GM: 가챠 관리를 엽니다. `tab`: `"rewards"`(보상), `"pool"`(보상 목록), `"games"`(게임), `"rules"`(규칙). |
| `history(actorId)` | [가챠 기록](가챠-기록)을 엽니다. 캐릭터 id를 주면 그 캐릭터만 보입니다. |
| `openLoot()` | GM: [전리품 나누기](전리품-나누기)를 엽니다. |
| `drawFromPool({ level, tier, shift })` | 보상 목록에서 탐험 루팅 하나를 뽑습니다(제외·남은 수 반영). `tier`를 비우면 확률대로 등급을 정하고, `shift`: `-1` / `1`이면 확률을 한 등급 옮깁니다. 남은 수는 줄이지 않으니, 주기 전에 `claimStock`을 부르세요. |
| `claimStock(id)` | 접속한 GM을 거쳐 남은 수를 하나 줄입니다. 남아 있었거나, 수 제한이 없거나, GM이 없으면 `true`. |
| `prizeId(prize)` | `claimStock`에 넘길 보상의 id. |
| `poolList("forage", level)` | 나올 수 있는 것을 등급별로: `[{ tier, chance, own, entries }]`. |
| `edition` | 이 모듈에서는 `"lite"`. |

`tables()`와 `odds()`는 예전 매크로를 위해 남아 있고, 가챠 관리의 보상 탭을 엽니다.

예시 — 선택한 토큰에게 기회 주기:
```js
const actors = canvas.tokens.controlled.map(t => t.actor).filter(a => a?.type === "character");
game.rutzGacha.offer(actors);
```

예시 — 다른 모듈에서 보상 하나를 뽑고 남은 수를 줄이기:
```js
const api = game.rutzGacha;
const p = api.drawFromPool({ level: 3 });
if (await api.claimStock(api.prizeId(p))) console.log(p); // { tier, kind, name, qty, … }
```
