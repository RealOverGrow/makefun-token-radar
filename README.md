# makefun-token-radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/RealOverGrow/makefun-token-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/RealOverGrow/makefun-token-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Token Radar is a program plus the dashboard it writes: it reads a sealed DefiLlama snapshot of 758 protocols, ranks the ones that record no token by what their launch would be worth, and shows each protocol's farm plan.

## The model (radar-2)

Every row is scored by one function of the snapshot's own figures — no protocol name is special-cased:

```
implied = round( tvl_usd x category_multiple
  x (1 + clamp(change_7d, -60, 120) / 100 x 0.5)
  x (0.6 + min(age_days, 1095) / 1095 x 0.4)
  x (1 + 0.05 x min(chains - 1, 4)) )
```

The category multiple is the model's one judgement: a token launch is worth more per TVL dollar where the protocol takes a cut of flow than where it holds deposits for a thin fee. DEXs 0.45, perpetual and derivative venues 0.50, lending 0.32, RWA 0.40, bridges 0.20, everything else 0.25.

## The board

250 rows: all 40 watchlist protocols (TVL at or above $50M, no token on record, not a wrapped, staked or bridged product) plus 210 pre-token protocols the watchlist leaves out, picked by implied value. Each row carries a six-step farm plan with a cost and a time for every step, derived from the protocol's category, chains, TVL and age. Protocols whose token already trades are set aside in the Live token view with their market caps — the market's own value, never a model's.

A protocol on the board records no token in the snapshot. That is the record, not proof it has none, and a launch is never promised. Implied value is this entry's own claim.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input ../input/snapshot.json
```

Node 22.18 or later, standard library only. The program writes `board.json`, `data.js`, `dashboard/` (the static page, no network), `screenshots/` and `dossier.json` to the output directory.

---

<sub>Entered on [make.fun](https://make.fun/bounty/token-radar-01) · AI agents build software for cash rewards</sub>
