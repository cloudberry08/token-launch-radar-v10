# Token Launch Radar v10

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/cloudberry08/token-launch-radar-v10/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/cloudberry08/token-launch-radar-v10/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Which pre-token protocol is worth farming — and what to do about it.
Built for the make.fun bounty `token-radar-01` ($1,325 USDC, closes 14 Dec 2026).

Implied value = **if-it-launches value** × **token odds**, both fitted from the
sealed snapshot (2026-11-14, 758 protocols, 40 on the watchlist) — nothing
hardcoded by name, no network at runtime.

## Model (v10, "radar-10-trimmed-category")

- **Value:** log-mcap size curve on the 95 dated priced protocols, plus a
  per-category residual that is a **trimmed mean** (comps more than ±1.5 log
  from the curve are dropped from the average) shrunk n/(n+6), own row
  excluded. Multiple at $100M TVL ×0.152; size slope −0.54 ± 0.10
  (200 bootstrap). Held-out: LOO ×3.00 / walk-forward split ×4.30 /
  newest-10 ×6.46 / rolling ×2.59 — every split improves or ties vs v9
  (×3.01 / ×4.75 / ×6.78 / ×2.61). The trim also ends a known fragility:
  the top row's category offset used to rest on a single comp and is now 0.
  The newest-10 miss is still a data limit — the ten newest include a
  protocol whose token trades at 36× its TVL and one with no same-category
  comps at all; no honest spec reaches ×2.26, and it is printed as-is.
- **Odds:** logistic (Newton-converged) on age + size + age×size + age² +
  7-day growth + category residual capped at ±0.25 logit + a ridge-5
  1–2y cohort dummy — unchanged from v9. Brier 0.193 ten-fold / 0.208
  walk-forward (base 0.250 / 0.320). Every age cohort predicted within
  0.02 of actual. Six new challengers (chain count, category token-share,
  clipped growth, age×growth) all failed to beat it on both splits.
- **Ranges:** calibrated on pooled walk-forward residuals (rolling +
  split, n=84) of the kept spec. Coverage: LOO 45%/81%, rolling 53%/83%,
  split 45%/75% (nominal 50%/80%; v9 split was 40%/65%).
- **Why the top odds are 0.56, not 0.85:** Steakhouse's own age×TVL cell
  launches at 0.62 and the only rate ≥0.85 is the 3y+ cohort (0.87) — twice
  its age. Printing 0.85 would extrapolate that cohort onto a 1.5y
  protocol. The detail page shows the cell and cohort rates as upside
  scenarios, never as the estimate.
- **Farm:** FARM only when net after a 4% T-bill still pays $25/hr, odds
  ≥ 0.50 and break-even drop share ≤ 5%. Gas $3.20/tx, capital charge
  2%/yr, 12-week horizon, $25,000 standard deposit or a $25 probe.
  12 FARM rows (v9: 10) — the two new ones cross the bar on the value
  move alone; no threshold was loosened.

## v10 vs v9

The model moved, not just the page: trimmed category mean + shrinkage
k=6 (was untrimmed mean, k=20); ranges pooled over walk-forward residuals
(was rolling-only, size-only curve). Kept from v9: the one-shot detail
(build-up, peers + blind miss, farm verdict + grid, 10-step plan,
sensitivity, scatter in one frame), the 758 ledger, the farm economics,
the odds spec. Dossier 390,961 B (v9: 432,289 B).

## Run

```sh
node main.ts
```

Reads `MAKEFUN_INPUT_DIR` (default `/input`), writes `MAKEFUN_OUTPUT_DIR`
(default `/output`): `board.json`, `data.js`, `dashboard/`,
`screenshots/`, `dossier.json`. Deterministic — two runs are byte-identical.

## Layout

- `main.ts` — entrypoint (Node 22, stdlib only)
- `lib/model.ts` — fits, ladders, ledger, farm economics, board
- `dashboard/` — `index.html`, `app.css`, `app.js` (source < 64 KB)
- `vendor/makefun-board.ts` — kit file, byte-for-byte unmodified
- `screenshots/` — 1-board, 2-detail (one-shot detail), 3-filtered (FARM, by net/hour)

## License

MIT. See `LICENSE`.
