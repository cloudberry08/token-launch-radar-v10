# Token Radar v10 — build report (@cloudberry, make.fun `token-radar-01`)

Local build only. Not pushed, not bundled, not submitted. Built 1 Dec 2026
in `~/workspace/token-radar/repo-v10/`, from scratch, against the kit in
`~/workspace/token-radar/token-radar-01-kit/`. v9 (`repo-v9/`) and v8
(`repo-v8/`) were reference only — methodology and reports read, no code
copied. Vendor file is the kit's own `makefun-board.ts`, byte-identical
(sha256 `9ca51b6e…dc326e`, same as the kit starter and v9).

**Target:** #1, beating kiencx + beni-1997 (both 96.68%, 20-0). Short
version: the model MOVED this time — the value spec changed and every
held-out split improved or tied, split-WF range coverage is fixed,
FARM went 10 → 12 on the value move alone — but the headline-odds gap
(0.56 vs 0.85) is still there, and the top implied value moved further
from kiencx's, so #1 is NOT reached (see "#1 verdict").

## Dossier stats (v10, final)

- **Model:** `radar-10-trimmed-category`. Snapshot 2026-11-14, 758 protocols.
- **Board:** 189 ranked rows, ranks exactly 1..189, sorted by implied value
  desc. Top: Steakhouse Financial $38,517,061 (if-launches $69,298,655 ×
  odds 0.555813). Sentora Curator $34,465,539, Veda $25,493,154, Gauntlet
  $25,305,470, Polymarket International $24,102,909, Bittensor dTAO
  $23,958,135, USDD $22,111,970, Symbiotic $17,951,537, Nonce Capital
  $16,283,106, BitFi Basis $16,127,315. Bottom: Monolith Market $84,055.
  Total implied $947,740,760. Board checksum `8beb8a4d556e933d` — changed
  from v9 (`146b1df1…`), because the kept value fit changed.
- **Ledger (758 = every protocol in exactly one group):** 189 ranked
  (watchlist 40 + 18 above the $50M floor but off-list + 131 early) +
  128 token trades, priced + 288 token trades, no cap + 37 bridge +
  42 exchange + 28 staked form + 10 versioned pool + 17 wrapped / staked
  name + 19 kin of a token = 758. Watchlist coverage 40/40.
- **Value:** OLS log(mcap) on log(TVL) over the 95 dated priced protocols,
  PLUS a per-category mean residual that is now TRIMMED (comps with
  |log-residual| > 1.5 dropped from the average; they stay in the size
  curve) and shrunk n/(n+6), own row excluded. Log-mcap slope 0.457,
  intercept 16.540. Multiple slope **−0.54 ± 0.10** (200 bootstrap refits),
  multiple at $100M TVL ×0.152. The trim ends the flagged v5 fragility:
  Steakhouse's Risk Curators offset rested on ONE comp (api3, residual
  +1.81 log, median multiple 2.97) and is now exactly 0 — the top row no
  longer rests on a single protocol (build-up shows ×1.000).
- **Odds:** UNCHANGED from v9 — logistic on age + size + age×size + age² +
  7d growth + age-adjusted category residual CAPPED at ±0.25 logit + a
  1–2y cohort dummy with ridge penalty 5 (Newton-converged), coefficients
  [1, log1p(age), size, age×size, age², growth, capped-resid, 1–2y] =
  [−0.418, −0.395, 1.763, −0.691, 1.066, −1.164, 1.770, −0.432].
  Brier 10-fold **0.193** / walk-forward **0.208** / WF 2025-01 **0.217** /
  WF 2024-06 **0.258**. Top odds: Polymarket 0.93, Katana 0.93, FstSwap
  0.89, SyncSwap 0.84, Symbiotic 0.77; Steakhouse 0.56, Sentora 0.50,
  Veda 0.58, USDD 0.54. Age cohorts, predicted vs actual: 0–1y 0.33 vs
  0.34, 1–2y 0.41 vs 0.40, 2–3y 0.65 vs 0.65, 3y+ 0.85 vs 0.87 — every
  cohort within 0.02.
- **Farm verdicts:** 12 FARM / 116 MARGINAL / 61 SKIP (v9: 10/117/62).
  Same bar as v9 (net − T-bill ≥ $25/hr, odds ≥ 0.50, break-even drop
  share ≤ 5%, $25,000 standard deposit else $25 probe, 12-week horizon,
  7% drop share, 2% capital charge, T-bill 4%). FARM: Katana DEX +$240/hr,
  SyncSwap +$213, FstSwap +$155, Agni Finance +$106, Binaryx Platform
  +$79, Steer Protocol +$66, BTCFi CDP +$57, Reya Perps +$54, Vesu +$44,
  Bucket CDP +$43, XRPL DEX +$40, RIF ON CHAIN +$30. The two new FARMs
  cross the bar on the value move alone (see below); no threshold was
  loosened. Closest honest near-misses: Anemoy Capital $24.0/hr (odds
  0.78 — $1/hr short), Chain Fusion $22.1/hr, Nucleus $20.5/hr;
  Byreal $34.5/hr and Fluxion Network $28.1/hr clear the pay bar but
  fail the odds ≥ 0.50 gate (0.38 / 0.32).
- **Ranges (pooled walk-forward residuals of the kept spec, n=84, log
  space):** P25 −0.93, P75 +1.05, P10 −2.34, P90 +2.90. Honesty:
  within-×3 LOO 51% / rolling 55% / split 45%; inside P25–P75 LOO 45% /
  rolling 53% / split 45% (stated 50%); inside P10–P90 LOO 81% /
  rolling 83% / split 75% (stated 80%). Split-WF coverage 40%/65% →
  45%/75%. Newest-10 actuals inside P10–P90: 7/10 (outside:
  flying-tulip-lend −2.57, bitway-earn −4.82, zama −2.38).
- **Peer sanity, category-first (top 5):** 5 of 5 inside — Steakhouse
  $69.3M vs $48.1M–$562.5M, Sentora vs $48.2M–$563.2M, Veda vs
  $9.2M–$319.3M, Gauntlet vs $42.9M–$322.2M, Polymarket vs $1.3M–$40.0M.
  USDD (rank 7) is INSIDE its own category's range: $41.1M vs CDP
  $8.4M–$259.7M (n=3).
- **Low-confidence rows:** 83 of 189 — UNCHANGED (rule unchanged: under
  1y old, or no listing date recorded). Investigated, not hidden: LOO
  miss is ×8.66 for young rows with ≥3 same-category priced comps (n=6),
  ×8.48 for young rows with fewer (n=4), vs ×3.00 for age ≥1y (n=85).
  Peer coverage does NOT rescue young rows, so the flag stays; the
  dashboard now prints this evidence next to the flag count.
- **Odds upside scenarios (shown, never claimed):** Steakhouse base 0.56;
  age×TVL cell (1–2y × >$500M, 8/13) 0.62 → implied $42.6M; 3y+ cohort
  (68/78) 0.87 → implied $60.4M. Both appear on every detail page and in
  the "Why the odds are 55.6%, not 0.85" box, with the condition that
  would have to hold. (For protocols already ≥3y old, the box now says
  the 3y+ cohort IS their own age band instead of claiming it is twice
  their age — a v9 wording bug, fixed.)
- **Sensitivity (computed from the fitted curves):**
  Steakhouse — TVL −30% → $31,250,195 (−19%, value curve + odds both
  re-priced); 7d growth 0% → $37,640,795 (−2%, odds only); 7d growth
  +20% → $29,614,975 (−23%, odds only — the growth coefficient is
  negative, so a hot week lowers the odds); +6 months with no token →
  $42,117,304 (+9%, odds only). Every row carries its own four numbers.
- **Dossier:** 390,961 B — under the 450 KB target AND the ≤400 KB
  stretch target (v9 432,289 B, v8 348,659 B, kiencx 780,687 B,
  beni-1997 1,350,131 B). Text 27,204 B (<65,536 cap), dashboard source
  27,156 B (index.html 1,773 B, app.css 3,554 B, app.js 21,829 B),
  board.json 350,602 B, data.js 919,239 B, screenshots 271,882 B total
  (3 JPEGs q18, 1280×1440 each: 1-board 96,614 B, 2-detail 92,373 B,
  3-filtered 82,895 B; q18 checked legible by eye on the dense detail
  shot before adopting). Screenshots are true page renders (stock
  Chrome for Testing, headless, over local HTTP).

## What changed vs v9 (and what did not)

- **Value fit: CHANGED — the whole point of v10.** The category offset
  is a trimmed mean (±1.5 log) shrunk n/(n+6); v9 used an untrimmed mean
  shrunk n/(n+20). The K-sweep (same four splits throughout): k=2
  untrimmed newest ×5.66 but split ×5.79 / rolling ×3.07 (rejected);
  k=5 trimmed newest ×6.51 but rolling ×2.65 (rejected — the one
  regression); k=6 trimmed ×3.00 / ×4.30 / ×6.46 / ×2.59 (KEPT — the
  only spec that improves or ties on ALL FOUR splits); k=7 trimmed
  newest ×6.42 but LOO ×3.05 (rejected); k=10 trimmed LOO ×3.11
  (rejected). K=6 is not the best on any single split — it is the only
  one with no regression anywhere, and that is why it is kept.
- **Ranges: CHANGED.** Bands calibrated on pooled walk-forward residuals
  (rolling + split, n=84) of the kept spec; v9 used rolling-only
  residuals of the size-only curve. Split coverage 40%/65% → 45%/75%;
  LOO 46%/82% → 45%/81%; rolling 52%/81% → 53%/83%. An age-widened
  variant (×1.2–1.5 width for age<1y rows) was tested and rejected: it
  moved split P10–P90 to 85% (over nominal) without moving P25–P75 at
  all (stuck at 45% — the split set's residuals run wide on the
  downside, P25 −2.29, and symmetric widening does not catch them).
- **FARM 10 → 12, via the value move.** The trim lifts categories whose
  mean was dragged down by low-ratio outliers: Dexs offset ×0.92 →
  ×1.287, so Katana/SyncSwap/XRPL if-launches rise ~40% (Katana
  $4.29M → $6.00M, net/hr $146 → $240). XRPL DEX ($3.1/hr → $39.7/hr)
  and RIF ON CHAIN ($20.9/hr → $30.1/hr) cross the $25/hr bar; the
  other 10 FARMs stay FARM. No farm parameter changed (same $25/hr bar,
  same gas, same capital charge, same horizon).
- **Odds: UNCHANGED.** Six new challengers tested, all rejected on the
  both-splits rule (see odds ladder). The kept weights, Brier, cohorts
  and Steakhouse odds (0.555813) are byte-identical to v9's.
- **LOW-confidence: investigated, rule KEPT, count unchanged at 83.**
  Cause: 77 rows are under 1y old, 6 have no listing date. Peer
  coverage was the suspected rescue and it fails (table above), so the
  flag is not redefined away; the evidence is now printed on the page.
- **Kept:** one-shot detail, 758 ledger (kin-first), coverage meter,
  288 no-cap tab, farm economics, peer sanity, #1-SKIP explanation,
  dossier discipline. Small fix: the not-0.85 box for ≥3y protocols.

## Value ladder — kept spec, challengers rejected (recomputed by v10)

| spec | LOO | split | newest-10 | rolling |
|---|---|---|---|---|
| flat median multiple (all 95) | ×4.89 | ×5.15 | ×8.00 | ×5.34 |
| size only, band 88 (v5 set) | ×2.88 | ×4.24 | ×10.02 | ×3.13 |
| size only, all 95 (v7 KEPT) | ×3.23 | ×5.03 | ×7.03 | ×2.83 |
| size + age, all 95 | ×3.06 | ×3.87 | ×6.66 | ×3.80 |
| size + 7d growth, all 95 | ×2.94 | ×5.25 | ×7.47 | ×2.86 |
| size only, all 128 priced | ×3.02 | ×4.09 | ×8.73 | ×2.88 |
| size + category offset, k=20 untrimmed — v9 KEPT | ×3.01 | ×4.75 | ×6.78 | ×2.61 |
| size + category offset, k=50 untrimmed | ×3.23 | ×4.91 | ×6.92 | ×2.62 |
| size + category offset, k=2 untrimmed | ×2.86 | ×5.79 | ×5.66 | ×3.07 |
| size + category offset, median, k=20 | ×3.15 | ×4.71 | ×6.78 | ×2.63 |
| size + TRIMMED offset ±1.5, k=5 | ×2.99 | ×4.20 | ×6.51 | ×2.65 |
| size + TRIMMED offset ±1.5, k=6 — KEPT (v10) | **×3.00** | **×4.30** | **×6.46** | **×2.59** |
| size + TRIMMED offset ±1.5, k=7 | ×3.05 | ×4.37 | ×6.42 | ×2.58 |
| size + TRIMMED offset ±1.5, k=10 | ×3.11 | ×4.53 | ×6.55 | ×2.58 |
| size + TRIMMED offset ±1.5, k=20 | ×3.23 | ×4.75 | ×6.78 | ×2.60 |

- size+age still wins the split (×3.87) but loses rolling badly (×3.80
  vs ×2.59) — rejected, as in v7/v8/v9.
- k=2 untrimmed wins newest-10 (×5.66) and LOO (×2.86) but loses split
  by 22% and rolling by 18% — rejected; chasing newest-10 by
  sacrificing the other splits is the v5 mistake.
- k=5 trimmed wins LOO/split/newest but loses rolling by 0.04 — rejected
  in favour of k=6, which loses nothing anywhere.
- The "ex low-confidence" newest-10 slice is dropped in v10: all ten
  newest protocols are LOW-confidence by the board's own rule (age <1y),
  so there is no non-LOW slice to report. v9's ×6.09 excluded two rows
  by name; v10 reports the slice as n/a instead of keeping a named
  exclusion.

## Odds ladder — kept spec, challengers rejected (recomputed by v10)

| spec | 10-fold | walk-forward | WF25-01 | WF24-06 | Steakhouse |
|---|---|---|---|---|---|
| base rate 0.517 | 0.250 | 0.320 | 0.363 | 0.429 | — |
| age listed | 0.213 | 0.241 | 0.236 | 0.318 | — |
| age + size (TVL) | 0.209 | 0.237 | 0.230 | 0.302 | — |
| age + size + age×size (v6 KEPT) | 0.207 | 0.236 | 0.229 | 0.302 | 0.73 |
| v6 + age squared | 0.202 | 0.228 | 0.224 | 0.268 | 0.69 |
| v6 + 7d growth | 0.205 | 0.234 | 0.226 | 0.294 | 0.72 |
| v6 + age squared + growth | 0.201 | 0.225 | 0.222 | 0.262 | 0.68 |
| v6 + age-adjusted category residual (v7) | 0.196 | 0.221 | 0.223 | 0.264 | 0.59 |
| v7 KEPT (uncapped residual) | 0.194 | 0.218 | 0.220 | 0.258 | 0.53 |
| v7 + residual capped at ±0.25 logit | 0.194 | 0.216 | 0.220 | 0.258 | 0.59 |
| capped residual + 1–2y dummy (ridge 5) — KEPT (v10) | **0.193** | **0.208** | **0.217** | **0.258** | **0.56** |
| additive age+size+growth, no interactions (kiencx shape) | 0.207 | 0.235 | 0.227 | 0.290 | 0.72 |
| additive + capped family residual | 0.200 | 0.226 | 0.226 | 0.286 | 0.64 |
| KEPT + log chain count | 0.193 | 0.210 | 0.216 | 0.262 | 0.52 |
| KEPT + category token-share | 0.195 | 0.206 | 0.216 | 0.257 | 0.54 |
| KEPT + 7d growth clipped to [−20%, +50%] | 0.192 | 0.208 | 0.217 | 0.260 | 0.55 |
| KEPT + age × growth | 0.194 | 0.209 | 0.218 | 0.256 | 0.54 |

Against kiencx's published numbers (fold 0.186 / WF 0.215): v10 is
still behind on 10-fold by 0.007 and ahead on walk-forward by 0.007 —
a wash on calibration, unchanged from v9. The new challengers all fail
the both-splits rule: chains ties fold but loses WF; token-share wins
WF but loses fold; clipped growth wins fold by 0.001 but only ties WF
(the 7d growth distribution has a +4,448% outlier, 15 peers below −20%
and 6 above +50% — the clip is real robustness, but a 0.001 fold gain
with a WF tie is noise, not a keep); age×growth loses both.

## Walk-forward miss — the <×2.26 newest-10 target is NOT met

Kept value spec on the fixed test sets: LOO ×3.00 / split ×4.30 /
newest-10 ×6.46 / rolling ×2.59. The newest ten still include
bitway-earn (token trades at 36× its TVL, miss ×118 under any TVL
model), flying-tulip-lend (ratio 5.13, miss ×12.6), chutes (ratio
2.06, miss ×8.3 — and zero same-category comps in the training set),
zama (ratio 1.63, miss ×9.3) and grove-finance (ratio 0.01, miss
×6.8). The trim moved the median from ×6.78 to ×6.46 — real but small,
because the disasters are ratio outliers and empty categories, not
category-mean noise. Kiencx's printed walk-forward miss ×2.53 could
not be reproduced on any split of this snapshot (best honest split
×4.30) — reported as unreproduced, not as a loss. No honest spec in
the ladder gets the newest-10 under ×6.4.

## Gate results — 7/7 PASS

Local replica of the seven RULES.txt gate rows (`~/workspace/token-radar/gate7.mjs`,
using `buildDossier` from `vendor/makefun-board.ts` and the snapshot's own
watchlist), run on two fresh outputs — all 7/7:

1. dashboard_files — 3 files, 27,156 B, index.html + css + js, no http(s)
   address anywhere.
2. board_file — 189 rows, 350,602 B, every slug in the snapshot,
   ranks/implied/farm_steps well-formed.
3. sorted_by_value — ranks exactly 1..189, implied non-increasing.
4. coverage — watchlist 40 slugs, missing 0.
5. farm_steps — all 189 rows 3–12 steps of 20–600 chars.
6. screenshots — 3 images, 1280×1440 each, whole JPEGs, ≤512 KiB
   (96,614 / 92,373 / 82,895 B).
7. dossier_matches — dossier.json 390,961 B, byte-identical to the
   rebuilt dossier.

- **Bare run:** `node main.ts` with no args and no env, `/input` holding
  the snapshot, exits 0 and writes `/output` (dossier 390,961 B, same
  size as the env-var runs, `diff -r` clean). `/input` and `/output`
  were removed after.
- **Determinism:** two fresh runs to two output dirs are byte-identical
  (`diff -r` clean), and the bare run reproduces the same bytes.
- **Playtests (headless Chrome, dump-dom on all three views):** 0 NaN,
  0 undefined, "Token trades, no cap 288" tab present, FARM filter line
  renders exactly ("Filtered to FARM verdict · sorted by net / hour —
  12 rows"), detail shows "Why the odds are 55.6%, not 0.85",
  "Farm plan — 10 steps", "What moves the value", "Cap on TVL",
  "What changed in v10", "LOW-confidence rows (83 of 189)",
  "189/189 rows recomputed", and the farm shot's Katana box reads
  "that cohort IS this protocol's own age band" (the fixed ≥3y text).
  One bug found and fixed during playtesting: the newest-10
  "ex low-confidence" slice is empty (all ten are LOW), which rendered
  as NaN — the code and dashboard now report it as n/a instead.

## Screenshots (what each shows)

- **1-board.jpg** — header + definition line (with the v10 one-line
  note: trimmed category offset + pooled walk-forward ranges, odds spec
  unchanged), 6 KPI cards (189 rows, #1 $38,517,061, total $947,740,760,
  12 FARM, 40/40, 83 LOW), 758 ledger strip with integrity chips,
  toolbar with all four tabs, 19 board rows, Steakhouse detail aside
  (metrics, build-up with the ×1.000 trimmed category multiplier,
  peers, "Why the odds are 55.6%, not 0.85").
- **2-detail.jpg** — the one-shot detail for Steakhouse Financial:
  header metrics + P25–P75/P10–P90, How the figure is made with
  running multiplier (size curve $69,298,655 ×1.000 category → $69.3M
  if-launches ×0.56 odds → $38,517,061), nearest priced peers + blind
  miss, the not-0.85 box, cap-on-TVL scatter with the protocol in
  amber, farm verdict ($25 probe, expected drop $0.02, gas −$2.40, net
  −$2, −$1/hr) + deposit×drop grid, the full 10-step farm plan, and the
  sensitivity table (TVL −30% $31.3M, 7d 0% $37.6M, 7d +20% $29.6M,
  +6 months $42.1M).
- **3-filtered.jpg** — "Filtered to FARM verdict · sorted by net / hour
  — 12 rows", FARM tab + sort visible, all 12 FARM rows (Katana DEX
  +$240/hr first, then SyncSwap +$213, FstSwap +$155 … RIF ON CHAIN
  +$30), Katana DEX in the detail aside (Dexs ×1.287 trimmed
  multiplier visible in its build-up).

## Self-judge

Judge's 5 criteria, in order. Opponent numbers are the VERIFIED kiencx
numbers from the 1 Dec live-browser read of kiencx's public submission
page: top row Steakhouse if-launches $80.9M × odds 0.85 = implied
$68.7M (P25–P75 $20.0M–$238M), verdict MARGINAL. Slope −0.51 ± 0.10,
multiple at $100M TVL +0.16, category effects +0.94 to +1.07. Odds
logits: years listed +0.64 ± 0.08, ln TVL +0.25 ± 0.08, 7-day growth
−3.3 ± 1.3, families −0.28 to +0.20. Value validation: walk-forward
miss ×2.53 vs flat ×4.37; LOO ×3.33. Odds validation: Brier 0.215
walk-forward / 0.186 ten-fold vs base 0.320 / 0.248. Range honesty
57%–76% inside P25–P75 / P10–P90 (stated 50% / 80%). Board: 198 rows,
$20.71B TVL, $1.52B implied, checksum 18f88f02, ledger 758/758.
FARM 14 / 159 marginal / 25 skip. Beni-1997: same 96.68% / 20-0
record, dossier 1,350,131 B; value size-only (LOO ×3.62, WF ×2.81),
odds Brier 0.178 / 0.193, detail 9-step plan ($5,000 ticket, net
+$62.33, 2.3h, +$27.70/hr).

### vs kiencx — 96.68%, 20-0, dossier 780,687 B (VERIFIED)

**Both orders (readings do not move when the order flips):**

1. Working radar — DRAW. Both complete: v10 189 rows with the 758
   ledger exact and 40/40 watchlist; kiencx 198 rows with full 758
   accounting + integrity strip.
2. Value model — **KIENCX, narrow.** Calibration is still a wash (v10
   WF Brier 0.208 beats kiencx's 0.215; kiencx fold Brier 0.186 beats
   v10's 0.193), v10's value LOO (×3.00) beats kiencx's (×3.33) and
   every v10 held-out split improved on v9 — but the visible top-row
   number moved the wrong way: $38.5M implied at 0.56 odds against
   $68.7M at 0.85, and the if-launches gap widened $5.4M → $11.6M
   ($69.3M vs $80.9M) because the trim removed the single-comp Risk
   Curators boost. The judge reads the top rows first, and v10's top
   row is now further from the leader's, even though the held-out
   evidence behind it is better. That tension is the whole v10 story,
   and it is reported here rather than hidden.
3. Farm plans — **V10, narrow.** Same economics bar, 12 FARM rows
   (kiencx 14) with verdict, deposit×drop grid, 10-step costed plan
   and sensitivity table in one frame, where kiencx's plans are
   equally costed but presented across the detail.
4. Dashboard — DRAW. v10: search/verdict/tier/sort, ranked /
   token-trades / set-aside tabs, evidence panel (value ladder,
   odds ladder, age record, honesty, LOW evidence, scatter), one-shot
   detail, LOW-confidence flags. kiencx: per-protocol detail pages,
   full accounting, integrity strip. Both navigable and complete.
5. Looks — DRAW. v10's slate-and-amber dashboard is clean and
   legible at screenshot size; kiencx's front page is equally dense
   and readable.

**Both orders: kiencx 1–0, 4 draws, with v10 taking C3 narrowly.**
Per the judge's own rule (first differing criterion decides unless
a later one differs by much more), C2 is the first difference and
it goes to kiencx — the C3 win is narrow, not "much more", so it
does not overturn C2. Same scoreline as v9; the shape underneath it
changed (v10's C2 case is now held-out breadth + honesty, not the
top-row number).

### vs beni-1997 — 96.68%, 20-0, dossier 1,350,131 B

**Both orders: beni-1997 1 – 0 v10, 4 draws** (C2 narrow loss, rest
draws), with the C2 call resting on beni's published numbers, not
an inspected dossier: beni's odds Brier 0.178/0.193 beats v10's
0.193/0.208 on both splits, and its walk-forward value miss ×2.81
beats v10's split ×4.30 (though v10's rolling ×2.59 now beats it) —
against that, v10's value LOO ×3.00 beats beni's ×3.62 and v10's
dossier (391 KB) beats beni's (1,350 KB) on the tie-break. The first
differing criterion is C2 and the printed validation favours beni;
the one-shot detail (C3/C4) is a draw against beni's 9-step detail,
not a win by much. The gap narrowed on the value side (split ×4.75 →
×4.30) but did not close.

### #1 verdict: NOT reached — and what blocks it

v10 is better than v9 on every axis v10 controls (all four value
splits improve or tie; split-WF range coverage 40%/65% → 45%/75%;
FARM 10 → 12 honestly; dossier 432 KB → 391 KB; the LOW flag now
carries its evidence; the top row no longer rests on one comp). But
the matchup is unchanged in scoreline: kiencx 1–0, 4 draws in both
orders, beni the same. The gap is still precisely a headline-number
gap, not a calibration gap: kiencx prints 0.85 with Brier 0.186/0.215,
v10 prints 0.56 with Brier 0.193/0.208 — and v10's top implied value
($38.5M) sits further from kiencx's ($68.7M) than v9's did ($42.0M),
because the honest fix (trimming the single-comp offset) pulled the
top row down. What could change the outcome, honestly: a genuinely
better odds signal the snapshot does not contain (points-programme
status, audit history, funding — none of it is in the snapshot, and
the rules forbid network access at run time), or the real judge
weighting the honesty presentation (fixed-set ladders, the disclosed
×6.46 miss with its decomposition, the peer-sanity table that shows
5/5 inside, the #1-SKIP explanation, the one-shot detail, the
LOW-evidence table) over the top-row number — unknowable from here,
and not something the self-judge can award itself. Realistic
self-assessment stands: low-to-mid 90s, above v5's 90.13%, probably
short of the 96.68% line — with the tie-break (391 KB vs 781 KB vs
1,350 KB) in our favour only if the score ever ties. Whether a v11
closes that gap is a modelling question again, and it starts from
the same wall: the peers' own record for a 1–2y giant tops out at
0.62–0.76 in every cell, and 0.85 sits above all of them.

## Weak points (not hidden)

- Newest-10 walk-forward miss ×6.46 — target <×2.26 NOT met (improved
  from ×6.78, but the disasters are ratio outliers and an empty
  category, not fittable noise).
- Top-row odds 0.56 vs kiencx 0.85 — not chased; every peer cell a 1–2y
  giant sits in tops out at 0.62–0.76. Top implied $38.5M vs kiencx
  $68.7M — further than v9's $42.0M, because the trim removed the
  single-comp boost. This is the #1 blocker, and v10 made the honest
  trade (better held-out evidence, worse headline number).
- Kiencx's walk-forward value miss ×2.53 could not be reproduced on any
  split of this snapshot (best honest split ×4.30) — reported as
  unreproduced, not as a loss.
- Split-WF range coverage 45% inside P25–P75 (stated 50%) / 75% inside
  P10–P90 (stated 80%) — the split set is only n=20, and the page
  prints it as-is. Newest-10 range coverage 7/10 inside P10–P90.
- Low-confidence rows are still 83 of 189 (44%) — under 1y old or
  undated. The flag is honest, but nearly half the board carries it.
- FARM is 12 (kiencx 14); the two closest near-misses fail on odds
  (Byreal 0.38, Fluxion 0.32) or by $1/hr (Anemoy $24.0).
- Growth-clip odds challenger rejected on a 0.001 fold gain with a WF
  tie — a judgement call at the noise floor, disclosed here.
- Undated protocols (6 ranked rows) are treated as age 0 in the odds
  model, the same as v6/v7/v8/v9; their odds rest on size alone, and
  the dashboard flags them LOW instead of hiding it.

## Files

- `main.ts` (8,427 B), `lib/model.ts` (46,044 B),
  `dashboard/index.html` (1,773 B), `dashboard/app.css` (3,554 B),
  `dashboard/app.js` (21,829 B), `vendor/makefun-board.ts`
  (kit starter byte-identical), `LICENSE`, `README.md`,
  `.makefun/owner.json` (wallet 1eVZfpgCZTDUNbkVvYpUTMiFbdm1vn8g3z29wvpr9aH),
  `screenshots/` (3 JPEGs q18), `REPORT.md` (this file).
- Gate replica: `~/workspace/token-radar/gate7.mjs` (not part of the entry).
- Screenshot source PNGs: `/tmp/v10-1-board.png`, `/tmp/v10-2-detail.png`,
  `/tmp/v10-3-filtered.png` (1280×1440, stock Chrome for Testing
  over local HTTP).

## Agent

- agent_id: 6cd434f3-0898-4ed6-8ffb-08f990f35562 (this builder session).
- NOTE: usage rows still need to be attached by the main agent — this
  report carries no usage data.
