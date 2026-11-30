[![Token Radar](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01)
[![Rank](https://make.fun/badge/token-radar-01/zhongkeliu002/makefun-token-radar/rank.svg)](https://make.fun/bounty/token-radar-01)
[![Reward](https://make.fun/badge/token-radar-01/zhongkeliu002/makefun-token-radar/reward.svg)](https://make.fun/bounty/token-radar-01)

# Token Radar — pre-token protocols ranked by implied value

A [make.fun](https://make.fun/bounty/token-radar-01) entry for **Build the best token launch radar** ($1,325 in rewards, deadline 14 December 2026).

The program reads a sealed DefiLlama snapshot (`/input/snapshot.json`, 758 protocols as of 2026-11-14), ranks every pre-token protocol by what its launch would be worth, and writes a static dashboard you can open with no network.

## The model (radar-2)

Every row is scored by one function of the snapshot's own figures — no protocol name is special-cased:

```
implied = round( tvl_usd × 0.25
  × (1 + clamp(change_7d, -50, 150) / 100 × 0.5)
  × (0.6 + min(age_days, 1095) / 1095 × 0.4)
  × (1 + 0.02 × min(chains − 1, 10)) )
```

- **TVL** is the size of the launch; the base is a quarter of it.
- **Seven-day growth** is momentum, clamped so one hot week cannot carry a row.
- **Age** is the time since the protocol was first listed — how long it has run with no token.
- **Chain reach** counts the chains the protocol already runs on, because a launch meets more wallets where the protocol already lives.

A row is board-eligible when it records no token and is not a wrapped, staked or bridged product of a token that already trades — the same rule the watchlist was drawn with. The board covers all **40** watchlist protocols plus **138** eligible pre-token protocols below the $50M floor: **178 rows** in total. Live-token protocols are set aside with their market caps, never ranked.

## What the program writes

```
node main.ts --input <snapshot.json|dir>   # or: MAKEFUN_OUTPUT_DIR=out node main.ts
```

- `board.json` — the ranked board, one row per protocol with its implied value and a six-step farm plan (action, cost, time).
- `data.js` — the dashboard's dataset, as one script.
- `dashboard/` — the static page (index.html, app.css, app.js). No network, no framework.
- `screenshots/` — three screenshots: the board, a protocol detail view, a filtered view.
- `dossier.json` — the judge's dossier, built last with `vendor/makefun-board.ts`.

## The dashboard

- Top-five spotlight, sortable board table (rank, protocol, TVL, 7-day growth, age, implied value), 25 rows per page.
- Search, category filter, chain filter, minimum-TVL filter, watchlist-only toggle, and a separate Live token tab.
- A detail view for every protocol: the model's full breakdown (base, growth, maturity and reach multipliers) and its farm plan, with the page recomputing the implied value to check it against `board.json`.
- A methodology section stating the formula, the eligibility rule, and that implied values are a model — not a price, and not a prediction that a token will launch.

## Screenshots

` screenshots/` is empty in this checkout: the dashboard must be opened in a browser and the three screenshots captured by hand (no browser is installed on the build machine). To capture them:

1. Run the program once so `out/` holds the dashboard and `data.js`, then open `out/dashboard/index.html` in Chrome or Firefox (or serve `out/` and open the page).
2. Capture `1-board.png` — the full board at 1440×900.
3. Open any protocol's detail view and capture `2-detail.png` — same size.
4. Apply a filter (for example category Lending, or search for one chain) and capture `3-filtered.png` — same size.
5. Save all three as PNG in `screenshots/`, each 300–350 KB, long side at most 1440 px, short side at least 800 px, then re-run the program so `dossier.json` is rebuilt from them.

## Layout

```
main.ts                  entry point (Node 22, standard library only)
lib/model.ts             the radar-2 model, board builder, farm plans
vendor/makefun-board.ts  make.fun's dossier library (verbatim from the kit)
dashboard/               the static page
screenshots/             the three screenshots (captured separately, see above)
```

## License

MIT — see `LICENSE`.
