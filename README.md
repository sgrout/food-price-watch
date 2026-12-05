# food-price-watch

## In plain English

**What it does.** When the price of a basic food like maize, millet or rice jumps in a local market, families
who already spend most of their income on food are hit first. The World Food Programme (WFP) collects these prices
every month in thousands of markets and shares them openly. This project reads those prices and estimates, per market
and per food, where the price is likely to be in one to three months, and how likely a sharp, unusual rise (a "spike")
is.

**How sure it is.** It never gives a single number as if it were certain. Every forecast is a range ("most likely
between X and Y"), and the project keeps an honest record of how often past forecasts were right, which is published
next to every forecast.

**What it is not.** It does not replace WFP or FEWS NET, who make the official food-security assessments. It is a free,
open extra tool for small organizations without their own data team. It earns no money.

**Where it stands.** *A public beta* (from October 2026) at **staplesignals.org** ("Staple Signals"), in English
and French. Every Monday the project downloads WFP's latest prices for **Mali, Burkina Faso and Burundi**, checks
them, makes forecasts for the next months and stores them before anyone knows the outcome, so they can be scored
honestly later. The site says "beta" on every page until the live track record shows, after at least six months,
that the ranges hold about as often as they claim. A private page for the project owner shows the same data.

**New: a food basket.** For cash programmes the cost of a basket matters more than one food. Staple Signals now
also forecasts the monthly cost of a simple staple basket for one person (from a typical WFP food ration), per
market, with only the foods WFP monitors long enough: the full basket in Burundi, cereal and beans in Burkina Faso,
and only the cereal part in Mali. It is our own basket, not an official one. In the past test its "80 % range"
held about 3 times in 4 (77 % next month), and its typical error was 10 % next month and 16 % in three months.

**New: two market signals.** A national average hides exactly the places in trouble. So each market now also
shows (1) how far its price is from the national median for the same food, compared with its usual distance, and
(2) whether it has stopped reporting prices. Markets that went quiet used to disappear from the site; now they stay,
with "no price since...". In October 2026 this shows, for example, millet in Gayéri (Burkina Faso, Est) at 92 %
above the national median (usually 12 %), and 15 Malian markets (Mopti, Tombouctou, Kidal) without prices for 2 to
19 months. These are descriptions of the data, not proven warnings: a data error can look the same, and missing
data can have harmless causes.

**New: fresher prices.** Forecasts used to start from a fixed "two months ago". We found out when WFP really published
each month, and now each forecast starts from the newest prices WFP has published for that country. That makes the
forecasts better: the typical miss for next month went from about 10 % to about 9 %, and the ranges got narrower
without being wrong more often. It also showed that our earlier track record looked a bit better than it was,
because the old test sometimes used prices that had not been published yet. The new numbers are the honest ones.

**What the checks found.** Food price data has mistakes, and we mark them rather than quietly correcting them:
- In August 2017, the maize price in most Malian markets tripled for exactly one month and then went back to normal.
  A real price spike does not vanish that fast, so these values are marked "suspect" and will not be used to train
  forecasts (743 of 320,000 prices, about 1 in 430, are marked this way).
- In December 2025 WFP renamed "Beans" in Burundi to "Beans (yellow)". We link the two so the 20-year bean history is
  not lost, and the computer checks that the price level really stays the same at the switch.
- The newest month is always incomplete for a while: prices appear on the website one to two and a half months
  after the month they describe. Forecasts will only use what was actually available at the time.

**How much is usable.** A food in a market needs at least 5 years of mostly complete, recent prices before we will
forecast it. That gives **909 series**: Mali 244, Burkina Faso 291, Burundi 374 (maize, millet, sorghum, rice, beans,
cassava flour, cooking oil).

**How good are simple forecasts? (Phase 2).** Before trying anything clever we tested three simple methods on the
past: we pretended to stand in every month since 2008, used only what had been published by then, made a forecast,
and compared it with what really happened. The best simple method ("same seasonal pattern as in earlier years")
was chosen on 2020-2022 and then checked once on 2023-2026:
- Its typical error is about 9 % of the price for next month and about 12 % for three months ahead.
- Its "80 % range" contained the real price only **about 7 times in 10**. The ranges are too narrow; that must be
  fixed before anyone sees them (first task of Phase 3).
- Spikes (a price clearly above what is normal for that time of year) were common: about 1 in 8 months before 2020,
  1 in 2 in 2020-2022 (the world food price crisis and conflict in the Sahel), almost 1 in 3 since 2023.
- Once a market is in a spike it usually stays there for months, so "it is high now" is already a strong signal.
  The hard part is a *new* spike: when the method said a new spike was more likely than not for next month, it was
  right about **half the time (47 %)** and caught **about 1 in 5 (21 %)** of the new spikes. Better than
  guessing, far from perfect, and that is what we will say on every page.

**A smarter model, and honest ranges (Phase 3).** We then tried a machine-learning model that learns from all
markets at once, and a correction that widens or narrows each forecast range using the method's own past mistakes
(only mistakes that were already known at the time). We fixed the choices in advance, picked on 2020-2022, and
checked once on 2023-2026:
- The correction works for the ranges: the "80 % range" now contains the real price about **3 times in 4 (77 %)**
  instead of 2 in 3. That is the forecast we will show (the machine-learning model, corrected).
- It has a price: the typical error is about 10 % for next month and 15 % three months ahead, a bit more than the
  uncorrected forecasts, because the correction still "remembered" the 2020-2022 crisis when prices calmed down.
- For the same reason its spike warnings were too eager after 2023: when it said "55 % chance", a spike followed
  about 35 % of the time. For new spikes it was **hardly better than just knowing how often spikes happen**. We will
  say so on every page, and keep score from now on with forecasts stored before the prices are known.

**Glossary.**
- *Market / commodity / series:* one food in one market, priced every month, is one "series".
- *Spike:* a price well above what is normal *for that time of year* (prices rise every lean season; that alone is not
  a spike).
- *Bronze / silver / gold:* raw downloads → cleaned data → forecasts and warnings.

Data: World Food Programme, via the Humanitarian Data Exchange (HDX), license CC BY-IGO.
Code: MIT license (see `LICENSE`); the data keeps its own CC BY-IGO license and needs WFP attribution (see `DATA_LICENSE.md`).

---

## Technical documentation

### Platform

- **Databricks Free Edition** (workspace shared with fx_medallion), CLI profile `Fx-Workspace`, serverless only.
- Catalog `workspace`, schemas `fpw_{env}_bronze|silver|gold|ml`; only the `dev` target is deployed.
- Logic in the package `src/fpw/` (pure functions, unit-tested); notebooks `src/NN_*.py` do parameters and I/O;
  jobs in `resources/*.job.yml`. Later: a private Streamlit app (Databricks App, Databricks login required).

### Phase 0: foundation

- `fpw.InvalidPayload` and `fpw.hdx`: CKAN `package_show` parsing, choosing the price CSV among a dataset's resources,
  and a format check for the CSV (exact header, at least one data row, no HTML).
- Probe job `fpw_probe` (manual, writes nothing), run on serverless on 2026-10-24:

  | country | license | rows | size | latest month |
  |---|---|---|---|---|
  | Mali | CC BY-IGO | 132,286 | 15.6 MB | 2026-08 |
  | Burkina Faso | CC BY-IGO | 59,316 | 7.2 MB | 2026-09 |
  | Burundi | CC BY-IGO | 129,003 | 16.0 MB | 2026-09 |

**Gotchas found**
- The CSV download URL answers with an HTML redirect page to a pre-signed S3 URL. `requests` follows it; a client that
  does not would store an HTML page as "data". The S3 URL carries temporary AWS credentials in its query string, so
  `fetch()` strips the query before the URL is stored (and the test fixture is redacted).
- `priceflag` is `actual`, `aggregate` (a monthly value aggregated from weekly collections) or `actual,aggregate`;
  in some countries `aggregate` carries most rows since ~2016. Keep it, with the flag, rather than dropping it.
- **Point in time:** the CSV has no publication date per row, and HDX replaces the file instead of keeping versions.
  From the first ingestion on, bronze snapshots (with `_ingested_at`) record what was known when; for older history,
  backtests have to assume a publication lag (to be estimated in Phase 1 from successive snapshots).
- Local PySpark 4 does not support pandas 3 yet, so `pandas<3` is pinned (Databricks serverless ships pandas 2.x).

### Phase 1: ingest the pilot countries

Job `fpw_pipeline` (weekly, Monday 07:00 Amsterdam, serverless, email on failure):

| Task | Writes | What |
|---|---|---|
| `01_bronze_hdx` | volume `fpw_dev_bronze.raw`, table `hdx_fetch_log` | HDX metadata check; download only if the resource timestamp changed; file stored as received (also invalid payloads, as `.invalid`); every attempt logged as `new` / `unchanged` / `invalid` / `error` |
| `02_silver_prices` | `fpw_dev_silver.wfp_price_versions`, `wfp_prices`, `exchange_rates` | Versions: a row only for new, changed (price/priceflag) or removed keys, `valid_from` = snapshot time, so `fpw.silver.as_of(t)` gives the data as known at t. Current tables rebuilt from versions after the hard checks pass |
| `03_gold_coverage` | `fpw_dev_gold.series_coverage`, `country_coverage` | History, completeness, recency, flags and eligibility (or the reason not) per series; then the freshness check |

**Results (dev, 2026-10-24).** First run 180 s; 320,605 versions; 320,433 food prices and 172 exchange-rate rows.
Second run: three `unchanged` checks, no downloads, identical row counts and table hash (idempotent).

| Country | Markets | Series | Retail staple series | Eligible | Eligible markets | Median years | Suspect rows | Latest month |
|---|---|---|---|---|---|---|---|---|
| Burkina Faso | 66 | 444 | 322 | 291 | 62 | 11.7 | 15 | 2026-09 |
| Burundi | 72 | 1,537 | 700 | 374 | 65 | 8.3 | 321 | 2026-09 (partial) |
| Mali | 137 | 3,778 | 1,325 | 244 | 70 | 17.3 | 407 | 2026-08 |

Eligible = retail staple, >= 60 usable months, >= 75 % of months present, data within 3 months of the country's
latest month (starting rules, to revisit with the Phase 2 backtest).

**Quality flags** (`fpw/quality.py`; values are never changed):
- `spike_revert` (suspect, excluded by default): > x1.75 in one month and back within x1.3 the next month. Mali maize
  Aug 2017: 46 of 68 markets flagged; the other 22 had a milder jump, a missing neighbour month, or did not fully
  revert (e.g. 156 -> 500 -> 209). A rule on single series cannot catch all of such a country-wide episode; a
  cross-market rule is a candidate if the backtest shows it matters.
- `level_shift` (break, kept): > x5 that persists. 65 in Mali, 17 in Burundi, mostly livestock, eggs and fish. A
  first version also flagged the month *after* a spike_revert (the way back); fixed and tested.
- `unconfirmed_jump` (kept): > x1.75 in a series' latest month; may be a real spike, judged next month.
- `invalid_price`: missing or <= 0 (none in the pilots).

**Hard checks** (stop the run before silver is overwritten): empty, duplicate keys, unexpected currency per country,
a country without data, a commodity link whose price level changes > 25 % at the switch; freshness (no successful
fetch for 14 days, or latest data month older than 120 days).

**Gotchas found**
- Commodities get re-specified under a new id: Burundi "Beans" (50) ends 2025-11 and "Beans (haricot, yellow)" (829)
  starts 2025-12 in 70 of the same 72 markets at the same level (-2.5 %). Linked in `fpw.countries.CONTINUATIONS`
  (`series_commodity_id`); the original ids are kept. Without the link Burundi had no eligible bean series. WFP also
  stopped local rice and fish in Burundi after 2025-11 (no successor).
- WFP price files contain exchange rates as a "commodity" (Burundi `Exchange rate (unofficial)`, unit `USD/LCU`,
  2010-01 to 2024-04): split into `exchange_rates`, a driver candidate for Phase 3.
- Mali has 97 market/commodity combinations quoted in more than one unit, so the unit is part of the series key.
- **Publication lag.** HDX updates the files weekly (Sundays ~09:30 UTC). The CKAN activity stream
  (`package_activity_list`, last ~100 changes) shows when each data month first appeared: 1 to 2.5 months after the
  15th (e.g. Burkina Faso 2026-09 on 10-18, Mali 2026-08 on 10-18). A month is incomplete when it first appears
  (Burundi 2026-09: 109 of ~1,020 rows), which the weekly snapshots measure from now on.
- Writing pandas to Delta: explicit DDLs (`fpw/schemas.py`) because an all-null column cannot be inferred and NaN
  must become NULL; a test checks every frame against its schema.

### Phase 2: baselines and walk-forward backtest

**Setup** (`fpw/panel.py`, `spike.py`, `baselines.py`, `backtest.py`; job `fpw_backtest`, manual, MLflow experiment
`fpw_backtest_dev`).
- Panel: retail staples from `silver.wfp_prices`, suspect rows excluded, one log price per series and month.
- Point in time: at origin month O only data up to O - 2 is used (publication lag, see Phase 1). Steps 1-5 are
  counted from that month: 1-2 = nowcast, 3-5 = the next 1-3 calendar months. A series needs >= 36 observations and
  data within 2 months of O - 2. Every model is refit at every origin (2008-01 onwards).
- Spike (ALPS-style): z = (log price - expected) / sigma from a seasonal-level + linear-trend fit on the last 10
  years of usable data; spike = z >= 1. *Onset* = a spike at the target for a series not in alert at the origin.
- Candidates (fixed up front): `naive` (random walk; sqrt(k)-scaled empirical 1-month changes), `seasonal_rw` (last
  value + mean k-month change for the calendar month + empirical residuals), `alps_ar1` (seasonal trend + AR(1)
  residual, Gaussian, with parameter variance). Spike probability = each model's predictive P(above threshold).
- Splits by target month: dev < 2020, validation 2020-2022 (choose: lowest mean pinball over steps 1-5, in code
  `choose_model`), holdout 2023+ (checked once). Same cases for every model (`common_rows`): 573,448 per model,
  1,417 series.

**Results** (means over steps 1-5; "onset clim." = Brier score of always forecasting the onset base rate):

| Split | Model | Pinball | 80 % cover | 95 % cover | Spike Brier | Onset Brier | Onset clim. |
|---|---|---|---|---|---|---|---|
| validation | **seasonal_rw** | **0.0274** | 66 % | 83 % | **0.135** | 0.160 | 0.196 |
| validation | naive | 0.0292 | 69 % | 89 % | 0.142 | 0.159 | 0.196 |
| validation | alps_ar1 | 0.0349 | 65 % | 82 % | 0.199 | 0.185 | 0.196 |
| holdout | **seasonal_rw** | **0.0270** | 69 % | 87 % | **0.123** | **0.103** | 0.117 |
| holdout | naive | 0.0281 | 74 % | 92 % | 0.131 | 0.115 | 0.117 |
| holdout | alps_ar1 | 0.0282 | 78 % | 92 % | 0.136 | 0.104 | 0.117 |

- **Chosen: `seasonal_rw`**, confirmed on the holdout (best pinball, spike and onset Brier).
- **Negative: intervals are too narrow** for every model after 2020 (seasonal_rw 80 % interval: 69 % on the
  holdout, 66 % on validation; dev 74 %); high spike probabilities are overconfident (holdout: forecast 0.85 ->
  observed 0.73). Not publishable as is; calibration is the first task of Phase 3.
- Spike base rate: dev 12 %, validation 50 %, holdout 29 % (step 3). Persistence ("in alert now -> in alert at the
  target") has precision 0.73 / recall 0.65 at step 3 on the holdout, so the onset metrics are the real test.
  Onsets at step 3 = next month (holdout, alert at p >= 0.5): seasonal_rw precision 0.47, recall 0.21; Brier 0.106
  vs 0.120. Median |log error| seasonal_rw holdout: 0.086 at step 3, 0.114 at step 5.
- `alps_ar1` assumes prices return to their old trend; after the 2020-22 shocks they did not, so its spike
  probabilities were far too low on validation (forecast 0.24 -> observed 0.59). It never issues an onset alert.
- In dev, `naive` onset Brier is worse than climatology at steps 3-5: a random walk has no seasonal knowledge.

**Gotchas found**
- On simulated data, before any real result: `naive` with overlapping k-month changes undercovered (72.5 % at step
  5) and `alps_ar1` without parameter uncertainty had too-low spike probabilities; both specs fixed and tested.
- The fitted residual sd is biased low (~10 %) for persistent residuals: a 10-year trend absorbs slow movements.
- The holdout has now been used for these baselines. Phase 3 needs its own clean test (e.g. a later holdout start
  or the live track record) and must not tune on 2023+.
- Bundle resource keys must be unique across types (`fpw_backtest` job and experiment clashed); one resource per
  `<name>.<type>.yml` file.

### Phase 3: recalibration and a pooled ML model

**Candidates, fixed before the backtest:** `seasonal_rw` (Phase 2 winner), `seasonal_rw_cal`, `lgbm`, `lgbm_cal`.
Selection: lowest validation mean pinball (`choose_model(..., candidates=CANDIDATES)`); ML only if it beats the best
baseline; holdout 2023+ once (it had already been used once to confirm the Phase 2 baseline). Same cases for all
models (`common_rows`; ML starts in 2012, so dev = 2012-2019).

- **Recalibration** (`fpw/calibrate.py`): quantile recalibration with past PITs. At origin O, the PITs of forecasts
  whose target was published by O (target <= O - 2), last 60 months, per model x country x step, >= 300; quantile'(tau)
  = quantile(G^-1(tau)) and P'(spike) = 1 - G(1 - P(spike)). Grids are interpolated in normal-score space with
  linear tails (`fpw/distribution.py`), so an interval can widen beyond the model's own 97.5 % quantile.
- **Pooled LightGBM** (`fpw/features.py`, `fpw/ml.py`): 11 quantile models (2.5 % ... 97.5 %) of the log change from
  the last observation; 22 features: step, k, target month, history length, ALPS state (z now, residual, sigma, phi,
  expected seasonal change), momentum (1/3/6/12-month changes, 12-month volatility), the seasonal_rw median change and
  80 % width, the same food's median 1- and 3-month change and z across the country's markets, country and commodity
  group. Refit every January on cases published by then (purge), last 10 years; fixed parameters (250 trees,
  learning rate 0.06, 31 leaves, min 200 rows per leaf, 80 % row and column sampling). Quantiles sorted (no crossing).

**Results** (means over steps 1-5):

| Split | Model | Pinball | 80 % cover | 95 % cover | Spike Brier | Onset Brier | Onset clim. |
|---|---|---|---|---|---|---|---|
| validation | **lgbm_cal** | **0.0257** | 75 % | 93 % | **0.126** | **0.143** | 0.196 |
| validation | seasonal_rw_cal | 0.0274 | 75 % | 93 % | 0.131 | 0.154 | 0.196 |
| validation | seasonal_rw | 0.0274 | 66 % | 83 % | 0.135 | 0.160 | 0.196 |
| validation | lgbm | 0.0283 | 60 % | 80 % | 0.139 | 0.159 | 0.196 |
| holdout | lgbm | **0.0262** | 65 % | 85 % | **0.119** | **0.102** | 0.117 |
| holdout | seasonal_rw | 0.0270 | 69 % | 87 % | 0.123 | 0.103 | 0.117 |
| holdout | **lgbm_cal** | 0.0276 | 77 % | 93 % | 0.128 | 0.115 | 0.117 |
| holdout | seasonal_rw_cal | 0.0283 | **80 %** | **96 %** | 0.126 | 0.109 | 0.117 |

- **Chosen (rule, kept after the holdout by decision of the user): `lgbm_cal`.** It beats the calibrated baseline on
  the holdout pinball (0.0276 vs 0.0283) but not on spike Brier (0.128 vs 0.126), and the raw models are sharper.
- **Recalibration fixes coverage** (holdout 80 % interval: 65 -> 77 % for lgbm, 69 -> 80 % for seasonal_rw) but
  **costs sharpness and spike skill after 2023**: the 60-month PIT window still holds the 2020-22 crisis errors, so it
  over-widens and over-predicts spikes when prices calm down (lgbm_cal: forecast 0.55 -> observed 0.35). Onset Brier
  of lgbm_cal 0.115 vs climatology 0.117: **no meaningful skill for new spikes on the holdout**. At step 3 (next
  month) its onset alerts (p >= 0.5) had precision 0.42 and recall 0.51.
- Raw lgbm is the least honest model (validation 80 % interval: 60 %) but the sharpest; it would be the best model
  if its uncertainty were calibrated without the crisis memory. Candidates for later (to be fixed up front and judged
  on the live track record, not on 2023+): a shorter or recency-weighted PIT window, and calibrating spike
  probabilities separately (e.g. isotonic on past onsets).
- Median |log error| on the holdout, lgbm_cal: 0.095 next month (step 3), 0.144 three months ahead (step 5).

**Preparation for a market food basket, and two data checks** (requested after reviewing
`docs/proposal-users-and-features.md`; analyses only, no model change):
- Forecast rows now carry `market_id`, `series_commodity_id` and `unit` (panel, cases, backtest tables), so forecasts
  can be grouped per market. Every forecast row already stores its PIT and an 11-level quantile grid: what a basket
  built from correlated item forecasts needs. Basket compositions and unit conversions are to be kept as versioned
  data files when that work starts. (The Databricks gold table gets the new columns at the next `fpw_backtest` run.)
- **Do markets go silent after a spike?** Mildly. Share of target months missing (step 3): 11.2 % when z < 0 at the
  origin, 12.7 % in alert, and since 2023 18.7 % in crisis (z >= 2) vs 12.6 %. Series silent for all 5 following
  months: Burundi 3.1 % in alert vs 1.7 % not, Mali 4.3 % vs 3.6 %, Burkina Faso 0.2 % vs 0.3 %. So spike metrics
  are computed on slightly fewer cases in crisis states; the bias is modest, not dramatic.
- **Are blockade-town spikes excluded as suspect?** No. Djibo, Arbinda, Sebba, Gorom Gorom, Dori, Titao, Diapaga and
  Fada N'Gourma report every year to 2026 (with gaps, e.g. Djibo Oct 2025 - Jan 2026); only 2 of their 7,720 retail
  rows were ever flagged `spike_revert` (2015, 2021).
- **Open finding: repeated prices.** Djibo millet is exactly 368 and sorghum exactly 316 XOF/kg from June to
  September 2026, well below 2023-25, while FEWS NET reports blockade price rises in the area. Share of retail
  prices inside a run of >= 4 identical consecutive months: Mali 30 % before 2020, 22 % 2020-22, 16 % since 2023;
  Burkina Faso 6-7 %; Burundi 1-3 %. Real sticky prices or values carried forward without collection cannot be told
  apart from the data; this makes affected series look calmer than they are. Candidate (to decide): a
  `repeated_price` flag that keeps the values but marks them, and a question to WFP.
- **WFP's variability rule applied** (from WFP's forecasting/ALPS method note: show a series only if cv >= 15 %
  over the whole series or >= 10 % over the last 3 years, or (max - min) / mean >= 50 % / 30 %; suspect rows
  excluded; "pv" read as range over the mean price). Of our 909 eligible series only **11 fail** the full rule
  (Burkina Faso 9, Mali 2): over decades of inflation almost every series varies enough. The 3-year part is more
  telling: **85 series are flat in the last 3 years** (both 3-year indicators below threshold): Mali 52, Burkina
  Faso 26, Burundi 7. They are the repeated-price series: median 44 % of their last-3-year months sit in runs of
  >= 4 identical prices, against 0 % for the other series; of series with > 60 % repeated months, 59 % are flat.
  The flattest are **imported rice in Bamako districts** (Niarela, Kouremale, Djikoroni, Lafiabougou: 85-96 %
  repeated months), plausibly a really stable import price. The blockade towns pass (Djibo millet 23 % repeated),
  except Sebba imported rice (63 %).

**Gotchas found**
- Two test failures were sampling noise in my own tests (100-300 PITs give a 90 % quantile SE of 0.017-0.03 in level;
  seed 1 started ~3 SE low); judged over seeds instead of loosening thresholds.
- LightGBM's scikit-learn API needs `scikit-learn`; macOS needs `libomp` (Homebrew).
- `grep` in a pipe buffers a long-running script's log until it ends: use `python -u` or no filter.
- LightGBM is not bit-for-bit reproducible across machines (thread count x row sampling): the Databricks run gave
  lgbm_cal holdout pinball 0.0274 vs 0.0276 locally (validation 0.0258 vs 0.0257); baselines match exactly. The
  conclusions are the same. Backtest job on serverless: 27.7 min (3 baselines + lgbm + recalibration, 2.2 M rows).
- **The 2023+ holdout is now spent twice.** Model changes from here are judged on the live track record.

### Review fixes (external review 2026-10-24, `docs/review-2026-10-24-backtest.md`)

- **Issue 1, look-ahead through the suspect flags (confirmed, fixed).** `spike_revert` is decided with the *next*
  month, but suspect rows were removed before the backtest, so a blip in the last usable month (O - 2) was already
  gone at origin O, while a live run would still see it. Affected: 76 of 122,689 scored series-origin cases (0.06 %).
  My no-look-ahead test missed it because its simulated panels skip `flag_suspects`. Now `flag_suspects` records
  `confirmed_date`, the panel keeps suspect rows with `suspect_from`, and `backtest.history_at` (shared by the
  baselines and the LightGBM features) drops them only from origins at which that month was published. A new test
  recomputes the real flags on changed future data; under the old code the median forecast differed by 1.12 in log.
  Convention: known data errors are not scored as targets, and the live track record follows the same rule (a target
  month is scored once the following month is published).
- **Issue 3, backtest population vs published population (fixed).** Forecast rows carry `eligible_at_origin` (the
  publication rule, >= 60 usable months and >= 75 % complete, applied to the history at that origin); metrics are
  written for `population` = `all` (model choice) and `eligible` (the track record shown with a forecast).
- **Effect** (Databricks run after the fix; baselines identical to the local run, LightGBM within 0.0003): validation
  mean pinball lgbm_cal 0.0259 (was 0.0257), seasonal_rw_cal 0.0275 (0.0274), seasonal_rw 0.0274 (0.0274), lgbm
  0.0287 (0.0283); **lgbm_cal stays the choice**; holdout differences <= 0.0002 pinball, <= 0.4 points coverage.
  The Phase 2 and Phase 3 tables above were computed before the fix and are left as they were.
- **Published track record: holdout 2023+, series eligible at the origin** (194,652 cases per model, 83 %):

  | Model | Pinball | 80 % cover | 95 % cover | Spike Brier | Onset Brier | Onset clim. |
  |---|---|---|---|---|---|---|
  | **lgbm_cal** | 0.0273 | 78 % | 94 % | 0.123 | 0.108 | 0.112 |
  | seasonal_rw_cal | 0.0282 | 81 % | 96 % | 0.123 | 0.106 | 0.112 |
  | lgbm | 0.0262 | 64 % | 85 % | 0.116 | 0.099 | 0.112 |
  | seasonal_rw | 0.0268 | 69 % | 88 % | 0.119 | 0.099 | 0.112 |

- **Issue 2, revisions** are not simulated and cannot be for the past (snapshots start 2026-10-24): to be stated on
  the methods page; after a few months of weekly snapshots, compare first-seen with current values (Phase 5). Asked
  WFP.
- **Issue 4, "spike" partly measures persistent inflation**: decision (user): keep the ALPS-style definition for
  comparability and explain it on the pages; a short-term "sudden rise" indicator is a later candidate, judged on
  the live track record.
- **Issues 5 and 6**: dropout checked (Phase 3, mild); calibration uses only past, published outcomes, as advised.
- **ALPS reference** (checked against the PDF): WFP, *Technical Guidance Note: Calculation and Use of the Alert for
  Price Spikes (ALPS) Indicator*, April 2014, https://documents.wfp.org/stellent/groups/public/documents/manual_guide_proced/wfp264186.pdf
  (non-commercial reproduction allowed with acknowledgement; we link instead of keeping a copy).

  | | WFP ALPS | food-price-watch |
  |---|---|---|
  | Model | OLS of the price level on a linear trend + 12 monthly dummies, no constant | the same on the log price (relative deviations) |
  | Window | whole series up to now, refit monthly | last 10 years, only data published by the origin |
  | Indicator | residual / sd of residuals (Stata `egen sd`, n - 1) | residual / sigma with n - 13: our z is ~5 % smaller at 120 months |
  | Sign | only positive deviations count (below trend = normal) | signed z; spike = z >= 1, so the same for spikes |
  | Thresholds | normal < 0.25 <= stress < 1 <= alert < 2 <= crisis | spike = z >= 1 (alert or crisis) |
  | Minimum data | 36 months | 36 observations and every calendar month at least twice |
  | Stationarity, breaks | ADF test first; a break dummy advised for single markets | none; `level_shift` flags breaks but the fit does not use them |

  WFP notes that historical ALPS values use the whole series, i.e. information not available at the time (§3.2.4);
  our historical spikes are computed as of each origin, so they will not match WFP's charts. WFP also advises not to
  update the trend during a suspected crisis and to adjust it after devaluations (§3.2.3), which is the same weakness
  as review issue 4. Candidate for later (judged on the live track record): a break dummy when a `level_shift` is
  detected. The note names adjusting cash/voucher transfer values as a use (§2), which supports the basket idea.

### Phase 4: live forecasts and the private app

**Pipeline.** `fpw_training` (first Monday of the month, 06:00) trains the pooled LightGBM quantile model on the
cases published by then and registers it as `workspace.fpw_dev_ml.lgbm_quantile` (MLflow pyfunc wrapping the 11
quantile models, with the `fpw` package as code). Every version gets `@challenger`; it becomes `@champion` only if a
sanity gate passes (finite, non-crossing quantiles, in-sample 80 % coverage 0.6-0.95, enough rows). The gate checks
that a model is not broken; its quality is judged by the backtest and the live track record. The weekly
`fpw_pipeline` gained two tasks:
- `06_live_forecast`: loads `@champion`, forecasts this month's origin with data up to origin - 2 (the backtest
  rule), recalibrates with past published PITs (backtest + scored live), **appends** raw and calibrated rows to
  `gold.live_forecasts` (never overwritten) and rebuilds `gold.live_summary` (one row per series, with the text).
- `07_score_live`: the official forecast per origin is the last run of that month; it is scored once the target
  month and the month after it are published (known data errors are not scored), into `gold.live_scores` and
  `gold.live_metrics`.

**Explanations in words** (`fpw/explain.py`, `fpw/texts.py`): built by code from the model inputs and the forecast
(level vs the usual level for the season, change over 3 months, the same food across the country's markets, the
next-month and 3-month ranges, the spike chance, a fixed caveat). A test checks that every number in the text comes
from the computed facts. Templates are a string catalog, so French is a translation, not a rewrite.

**App** (`app/`, Streamlit as a Databricks App `fpw-dev-<user>`, SQL warehouse, service principal with SELECT on the
gold and silver schemas via `scripts/grant_app_access.sh`): pages *Market and food* (status with icon + label, data
date, explanation, next-month and 3-month ranges, spike chance for next month only, fan chart, table view, country
track record), *Track record* (backtest for eligible series, live once matured, per horizon a verdict whether
new-spike warnings beat the base rate), *Methods* (plain English, limits, ALPS-style vs ALPS). WFP attribution on
every page.

**Results (dev, 2026-10-24).** Model v1: 483,901 training cases, gate passed (in-sample 80 % coverage 0.802),
`@champion`. First live run: origin October 2026, data up to August 2026, 1,091 series x 5 steps, all calibrated.
Status now: Burkina Faso 291 normal / 6 stress; Burundi 403 / 14; Mali 352 normal, 19 stress, 5 alert, 1 crisis.
Headless `AppTest` of all three pages against the real tables: no exceptions. Live scores: none yet (the first
targets mature about three months after the first forecast).

**Track record as the app shows it** (holdout 2023+, eligible series, lgbm_cal): 80 % range held 80 / 79 / 77 / 76 /
76 % for steps 1-5; typical error 5 / 7 / 10 / 13 / 15 %; new-spike warnings better than the base rate for steps
1-3 (next month: Brier 0.109 vs 0.114, -3.9 %) and **worse** at 2 and 3 months ahead (0.134 vs 0.125, 0.154 vs
0.135). The app therefore shows a spike chance for next month only.

**Gotchas found**
- A bundle resource key must be unique, and `data_month` existed twice in the summary schema (series vs run): the
  schema tests caught it (`last_obs_month` for the series).
- `print` output of serverless notebook tasks is not reliably captured: results are read from MLflow tags / tables.
- The plotly default template fights the app theme: transparent background, faint grid.
- The app's own service principal is only exercised when a page is opened in a browser (login needed); checked
  by the user on 2026-10-24: the app works.

**Start / stop the app** (Free Edition: max 3 apps, stopped after 24 h; a running app uses the daily quota):

```bash
databricks bundle run fpw_app -t dev --profile Fx-Workspace       # deploy changes + start
databricks apps stop fpw-dev-sander-grout --profile Fx-Workspace   # stop when done
databricks bundle run fpw_training -t dev --profile Fx-Workspace  # retrain now (also first Monday monthly)
```

### Phase 5a: public export (preparation for the public site)

The private Databricks app is for the project owner; the public site will be a static site on Vercel, built by a
separate agent from a **file export** (no database: the data is small, read-only and weekly).
- `fpw/export.py` builds `manifest.json` (status `preview`, attribution, license, sha256 per file), `countries.json`,
  `index.json` + `index/<country>.json`, `series/<id>.json` (history with flags, forecast in local-currency prices,
  spike chance for next month only), `track_record.json` and a dated CSV download with a README. Only user-facing
  fields; no model internals.
- Contract for the site: `docs/export-contract.md`; strict JSON Schemas in `export/schema/` (generated by
  `scripts/export_schemas.py`; tests check the export and the committed schemas); real sample in `export/sample/`
  (`scripts/make_export_sample.py`).
- Weekly task `08_export_public` (last in `fpw_pipeline`) writes `runs/<date>/`, `runs/<date>.tar.gz`,
  `latest.tar.gz` and `latest/manifest.json` to the volume `fpw_dev_gold.public_export`.

**Verified (2026-10-25):** fetched `latest.tar.gz` with one Files API call as the site's CI will (HTTP 200,
1.1 MB); all 1,096 files match their manifest hashes; 1,091 series (908 with a forecast); series files median 7.8 KB
(max 21 KB), per-country index 118-162 KB, all-series index 410 KB (build time / search only).

**Open issue found while checking the sample: loose 95 % tails.** After an unconfirmed jump the model hedges
between "real" and "data error" and recalibration widens a skewed distribution: e.g. Yorosso millet (400 XOF/kg after
+100 % in 3 months) gets a 3-month 95 % range of 43-1,097. Typical ranges are fine (80 % range p90/p10: median 1.52
next month, 1.72 in 3 months; wider than x3 in 0.1 % / 0.4 % of series), but the 3-month `p025` falls below 40 % of
the last price in 73 of 908 series (8 %). The site shows the 80 % range prominently and the 95 % range lightly or not
at all; a fix (e.g. a floor or a different tail extrapolation) is a candidate judged on the live track record.

### Export 1.1-1.2: requests from the site (2026-10-25)

Answers in `docs/site-requests/`; contract `docs/export-contract.md` v1.2.
- **Display rule shared with the site:** texts are generated from the exported values (prices 2 decimals,
  probabilities 3) and both sides round half-even on the exact decimal value (94.55 -> 94.6; the float would give
  94.5); prices 0 / 1 / 2 decimals for >= 100 / 10-100 / < 10. The site's build check found 1 mismatch in 4,540
  numbers before this fix.
- **No status without a forecast:** the 183 series without enough data have `status: null` (their seasonal fit is
  unreliable; they held Mali's only "crisis" and 4 of 5 "alerts").
- **French:** explanations in English and French from the same facts (WFP ALPS terms; French typography), French
  food names, methods and about pages, attribution and disclaimer; not reviewed by a native speaker (owner decision).
- **Conflict areas:** shown like all markets (owner decision). **Reporting regularity:** `months_reported_12`;
  irregular = fewer than 9 of the last 12 months (fixed before the split; 123 series now). Backtest (holdout,
  lgbm_cal, eligible): the 80 % range held 77 % (+-2.4) next month for regular markets and 81 % (+-4.5) for
  irregular ones (159 series), in 3 months 76 % vs 77 %: no evidence that forecasts there are less honest; their
  prices move more (typical error 10 % vs 11 % next month, 15 % vs 19 % in 3 months), so the ranges are wider.

### Phase 6a: food-basket cost forecasts (next to the item pipeline)

Separate jobs and tables; the item pipeline, model and export are unchanged (verified: item export still 1.3, same
files). Definition as data: `config/baskets.csv` (`ration_v1`, WFP general ration per person-month), unit
conversions in `config/unit_conversions.csv` (oil 0.92 kg/L).
- **Coverage (owner decision: per country what WFP monitors):** Burundi cassava flour 12 kg + beans 1.8 kg + palm
  oil 0.75 L (65 markets with all items eligible); Burkina Faso millet + niébé (60; WFP has no oil prices there);
  Mali millet only (56; pulse/oil series too short). Costs only in months where every item was observed.
- **Methods (fixed up front):** `basket_copula` (item `lgbm_cal` grids joined by the correlation of past published
  item errors, market and step, 60 months, 50 % shrunk to the country pool, 2,000 draws), `basket_independence` and
  `basket_comonotone` (references), `basket_direct` (seasonal_rw + recalibration on the basket series). Simulated
  items with errors correlated 0.8: 80 % coverage copula 0.792, independence 0.659, comonotone 0.813.
- **Backtest (Databricks; 231 baskets):** validation 2020-22: copula 80 % cover 0.725, pinball 0.0259; direct 0.742 /
  0.0300 -> **copula chosen** (rule: coverage 0.70-0.90 and pinball not worse than direct). Holdout 2023+ (once):
  copula 0.768 / 0.0273 (next month 0.77, in 3 months 0.76; typical error 10 % / 16 %), comonotone 0.829 / 0.0272,
  direct 0.794 / 0.0301, independence 0.741 / 0.0275. **Honest note:** the simple comonotone sum was as accurate and
  better on coverage; estimating the correlation adds little here. Not switched (that would tune on the holdout):
  comonotone runs live as a hidden shadow, the live track record decides.
- **Live (job `fpw_basket`, Mondays 08:30):** 211 baskets forecast for October 2026 (180 with all items eligible);
  `gold.live_basket_forecasts` append-only; scoring as for items.
- **Export (optional, `public_export/baskets/`, schema `basket-1.0`):** 211 baskets (180 with a forecast), 188 KB
  compressed; hashes and schemas verified. Contract §4b; sample `export/sample-baskets/`.
- Fix (2026-10-27, questions from the site side): the first export had 267 baskets; 56 used a food series that is
  not in the item export (47 of them in markets with no item pages at all, mostly stopped: last price 2012-2025).
  A basket is now exported only if all its foods are item-export series. Its `last_observed_month` and text now use
  the last month up to `data_up_to`, as for items; `history[]` keeps months WFP published early (September 2026 in
  66 baskets), as the item files already do.
- Wide ranges explained (2026-10-27, owner found them unclear; e.g. Diapaga basket November 2026: 3,747-8,115 XOF).
  They are honest, not careless: the 80 % range held 77 % in the 2023+ test; the typical miss is about 5 / 10 / 15 %
  for last month / next month / 3 months ahead (items 4.6 / 9.4 / 14.3 %, baskets 4.4 / 9.8 / 15.1 %). Typical
  width (p90 / p10, next month): Burundi 1.45, Burkina Faso 1.55, Mali 1.75. Diapaga is the extreme: its last price
  is June, so November is 5 months ahead, in harvest time. Added: a note in item and basket texts when a market's
  last price is older than `data_up_to` (11 food series, 6 baskets today), `site-content/range-note.*.md` under every
  range, and a methods section "Why the ranges are wide". Biggest honest lever left: use months WFP published early
  (a model candidate, to be fixed up front and judged on the live record).
- Gotcha: the basket job first failed (`No module named 'lightgbm'`): `fpw.live` imports the ML module, so the job
  needs the `ml` environment. The item pipeline was not affected.

### Phase 6b: market signals (export 1.4)
Owner's ideas: the distance of a market's price from the national median, and markets that stop reporting. Facts at
`data_up_to` (`fpw/signals.py`, pure, `tests/test_signals.py`), computed in the export step from silver prices; no
model, forecast or backtest change. Rules fixed before looking at results:
- national median per country × food × unit × month over markets with a price (>= 5); usual gap = median log gap over
  the 36 months before (>= 12); `far_above_usual` = gap >= +25 % and >= 0.20 (log) above the usual gap; the gap is
  shown only for a current price (<= 1 month before the reference month) and not for silent markets;
- reference month per country = latest month <= `data_up_to` in which half of the markets active in the 12 months
  before reported (so WFP's lag and early-published months do not look like silence); a market is silent after 2+
  months without any price, listed for 2-24 months with >= 12 months of data; its series stay in the export with
  history only (before: a series 3+ months behind dropped out of `build_cases`, so its page disappeared).
- Trial export (2026-10-27, volume `public_export_next`): 1,182 series (1,090 + 94 of 16 silent markets), all 1,090
  existing series identical in forecast, history, explanation and status; 29 series far above (Burkina Faso 15, Mali 7,
  Burundi 7: Est region of Burkina Faso, Gao, Kidal); 1.5 MB compressed (was 1.2 MB; the national median is exported
  for 36 months only, a full history nearly doubled the size).
- Gotchas found on the way: an early-published month made 62 Burundi markets look silent against the newest single
  month (hence the reference month); single foods that WFP stopped collecting in active markets are not "silent
  markets" (386 extra pages, dropped); an old, unconfirmed jump (Macina imported rice 2,000 XOF/kg in March 2026, ~5x
  other markets) showed as +344 % until old gaps were excluded.
- Rollout: the site accepts 1.4 first (`docs/site-requests/2026-10-27-market-signals.md`); the bundle is deployed
  (switching the weekly export to 1.4) only after that. `08_export_public.py` has an `export_dir` widget for trial
  runs into another volume.

### Phase 6c: Niger (and Chad, ingest only)
Owner's choice: Niger and Chad (HDX probe 2026-10-27; Yemen and South Sudan not now: Yemen's northern markets stopped
in 2025 and two currency zones share one code; South Sudan has hyperinflation, x60 since 2017, and mostly aggregated
prices). Not public until the owner's go: the exports keep `public_countries` (bundle variable, default the three
pilots; `fpw.export.public_scope`), verified on the downloaded exports (no file or text mentions Niger or Chad).
- **Niger:** XOF, 79 markets, 64 suspect values of 68,699; 190 eligible series (millet 52, imported rice 50, maize 46,
  sorghum 42; median 16-17 years). Basket: millet only (52 markets).
- **Chad: ingest only** (`Country.forecast = False`, owner decision). WFP publishes Chad 2-4 months late and
  irregularly (HDX activity: data to 2026-02 on 2026-05-24, to 2026-05 on 2026-07-26, to 2026-06 on 2026-10-19); with
  the origin - 2 rule its forecasts would come and go. Its first ingest stopped `gold_coverage` (freshness: data month
  older than 120 days, which would have stopped every country's Monday run); the data-age check now covers forecast
  countries only, the fetch check every ingested country. Kept for our own publication record.
- **Backtest (2023+, eligible, `lgbm_cal`), Niger** (a fresh check: never seen before): 80 % range held 80 / 77 / 73 /
  68 / 63 % (steps 1-5, i.e. last month ... 3 months ahead), 95 % range 96 ... 86 %; typical error 4.2 / 6.8 / 9.2 /
  11.6 / 13.7 % (like the pilots); new-spike Brier 0.80-0.92 of the base rate. **Too narrow further ahead**, and the
  misses sit in 2024-2025 (3 months ahead: 2024 65 %, 2025 29 % with a typical error of 23 %; 2019-2023 and 2026
  74-91 %): Niger's shock years after the July 2023 coup (sanctions, border with Benin closed) and the 2024 floods.
  Mali shows the same in its 2023 crisis (58 %). The model underestimates sudden political and economic shocks.
- **Pilots after adding Niger** (same pooled model, holdout spent, choice not re-opened): 80 % coverage next month
  BF 80.8 -> 79.9, Burundi 76.0 -> 75.1, Mali 74.4 -> 73.1; pooled next month 77.0 -> 75.5 %, 3 months 75.7 -> 72.2 %
  (Niger included); typical errors within 0.4 points. A small, honest step down.
- **Basket backtest, Niger (millet):** 80 % range held 78 % next month, 69 % in 3 months; typical error 9.4 / 13.7 %.
- **Model:** `@champion` v2 trained on four countries (594,255 rows; sanity gate passed). LightGBM re-applies its
  training categories by value, so adding countries does not shift a trained model's codes (test in `tests/test_ml.py`).
- **Live (2026-10-27):** 215 Niger series (190 with a forecast) and 53 baskets in `gold.live_forecasts` /
  `live_basket_forecasts`; the track record starts before publication.
- **Owner's go (2026-10-27).** Export 1.5 / basket-1.1: country ids are any slug (no schema change for later
  countries) and `countries.json` gains a fixed `note` (Niger: ranges too narrow in its 2024-2025 shocks). Trial
  export with Niger (`public_export_next`): 1,397 series (1,097 with a forecast), 264 baskets, 1.8 MB, schemas and
  hashes OK. Switched 2026-10-29 after the site accepted 1.5: public exports with four countries (1,397 series, 264 baskets).

### Phase 7: forecasts from the freshest published prices
The forecasts used data up to origin - 2 (a fixed, assumed publication lag). HDX's activity stream (bronze
`hdx_activity`, `fpw/publication.py`) gives each country's latest published data month from 2020-12 on.
- **The old assumption:** at the official forecast time WFP had published a newer month than origin - 2 in 60 % of
  origins (Burkina Faso), 49 % (Niger), 34 % (Burundi), 21 % (Mali), but an older one in 37 % for Mali (all of 2024)
  and 17 % for Niger. There the backtest used prices that were not yet published, so `lgbm_cal`'s published track
  record is optimistic: with only published data its holdout pinball is 0.0275 instead of 0.0266. 2023 is mostly
  unknown (`dataset_date` then claimed months that had not ended, apparently WFP projections).
- **Test 1 (rule fixed before):** `lgbm_fresh` passed on validation (0.0234 vs 0.0252) and failed on the holdout
  (0.0283 vs 0.0263): it lost where WFP was behind (it honestly forecast from old data, uncalibrated for h >= 6 and
  from up to 15-month-old data) while `lgbm_cal` used unpublished prices.
- **Re-test (owner's decision; fixed before):** honest reference `lgbm_cal_pub` vs `lgbm_fresh2` (calibration pooled
  for h >= 5; no forecast from data older than origin - 4). **Both rules passed:** validation 0.0233 vs 0.0256,
  holdout 0.0251 vs 0.0275 (-9 %), holdout 80 % coverage 76.4 % (75.3 %); typical error next month 8.2 vs 9.5 %, in
  3 months 12.1 vs 14.0 %. Known optimism: before 2026-10 we know when a country's month first appeared, not when
  each market's price did.
- **The switch (food prices, 2026-10-31).** `lgbm_fresh2` is the product (`lgbm_quantile_fresh`); `lgbm_cal` keeps running
  next to it because the baskets read it. Trial for origin 2026-10: Burkina Faso, Burundi and Niger start from
  September, Mali from August; median width of next month's 80 % range (p90/p10) 1.56 -> 1.43, 1.51 -> 1.42, 1.53 ->
  1.36, Mali 1.55 -> 1.53. Export 1.6: `data_up_to` per country, 4 or 5 forecast rows; 1,393 series (1,094 with a
  forecast). Published track record (eligible, known publication dates): 80 % range held 81 / 79 / 76 / 74 / 72 %, typical
  error 5 / 6 / 9 / 11 / 13 %. Weakest: Niger, 68 % next month and 60 % in 3 months. New-spike Brier is now better than the
  base rate next month (0.081 vs 0.093); the "no proven skill yet" text stays until the live record shows it.
  Switched 2026-10-31 after the site accepted 1.6: public export generated 13:14 UTC, same counts as the trial, all
  hashes and schemas OK. Four series left the export earlier than under the old rule (last price June, one food in a
  market that still reports others): intended, as they are not silent markets. For the same reason the next basket
  export has 262 baskets instead of 264 (Tougan and Diapaga; checked with a trial export).
- **Stopped foods stay visible (export 1.7, owner's request, 2026-10-31; live since 2026-11-20).** A food that stopped in a
  market that still reports keeps its page with history only, for 2-24 months: 311 extra pages (316 labelled), 1,704
  series, 1,094 with a forecast as before. Trial finding: most of them are **not** market events. WFP changed its list
  around December 2025: Burundi's rice stopped in every market and Mali's haricot beans too (188 series "no market in
  the country reports it now"), and Mali's oil moved from KG to litres (23 "now reported per L"). Only 105 are one
  market's food stopping while other markets continue. A single text would have suggested trouble on 211 pages, so
  `food_silence.scope` separates the three. Baskets do not change: they still need a forecast for all their foods.
  Switched 2026-11-20 after the site accepted 1.7: export generated 07:49 UTC, same counts as the trial (1,704 series,
  316 labelled), all 1,713 hashes and schemas OK.
- **First live scores (2026-11-20).** One origin, next-month nowcast: `lgbm_fresh2` eligible n 39, 80 % range held
  76.9 %, typical error 4 %. No new spike among them, so the base-rate Brier was 0 and the export crashed on a division
  by zero; the verdict is now `no_better` when there is nothing to warn about.
- **Missed schedules (2026-11-20).** The Databricks scheduler did not trigger any job on 9 and 16 November: no run,
  so no failure email. The audit log has no `runTriggered` for those days; usage was far below the quota and no job
  setting changed. Runs were started by hand on 2026-11-20 (items: 1,712 series, 1,146 with a forecast; baskets: 264,
  237 with a forecast).
- Gotchas: `latest_runs` picked the official run per origin over all models, so a run with one model would have removed
  the other's official forecast (now per model); one early market moved a country's newest month, which would have given
  most of Burundi an old-price note (now compared with the month most markets reported).

### Phase 6c, continued: Senegal (2026-11-20)
Owner's choice after a probe of Senegal and Côte d'Ivoire (USA considered and dropped: WFP has no US data, and the
USDA already publishes US food price forecasts). Côte d'Ivoire is not added: only 5 markets with a long history (all
north and west, WFP aggregates 2020-2025); 4 markets were added in 2026 and need years of history.
- **Senegal:** XOF, 67 markets, priceflag `actual` only, data to 2026-10; 130 eligible series in 32 markets (millet 30,
  imported rice 29, niebe 21, local and imported maize, sorghum, two rices), median 16 years. No renamed commodities.
  French names added for 7 foods (also the two rice names that were missing in the live export).
- **Backtest, `lgbm_fresh2`, all cases, holdout 2023+:** 80 % range held 76.5 % next month, 74.1 % in 3 months;
  typical error 6 / 9 % (Mali 76 / 71 %, 8 / 12 %; Niger 68 / 63 %, 9 / 14 %). Validation 74.6 / 73.2 %. New-spike
  Brier better than the base rate at every step (next month 0.038 vs 0.050). Steadier prices than the Sahel pilots.
- **Live countries after adding Senegal** (`lgbm_fresh2`, same cases as before): pinball 1-3 % lower almost
  everywhere, 80 % coverage within 2 points (part of it is the new data month).
- **Basket (imported rice 12 kg + niebe 1.8 kg, owner confirmed; no oil prices in Senegal):** 32 markets live. Holdout: copula
  72 % next month, 64 % in 3 months (900 cases; eligible only 94-120, niebe starts 2020); comonotone 82 / 81 %.
- **Model:** champions `lgbm_quantile` v5 and `lgbm_quantile_fresh` v3 on five countries (sanity gate passed); live run
  2026-11-20 with 225 Senegal series; public exports unchanged in scope (four countries, no Senegal file or text).
- **Public (2026-11-20, after the site accepted the trial exports):** `public_countries` gains `senegal`. Live
  exports: 2,065 series (1,276 with a forecast; Senegal 353 in 47 markets, 130 with a forecast), 297 baskets (Senegal
  33, 18 with a forecast); hashes, sizes and schemas OK on the downloaded files (2,373 files). The site keeps its own
  French country names ("Sénégal"); a `name_fr` in `countries.json` is an optional later export change.
- **Gotchas:** the five-country `fpw_backtest` ran out of memory on Free Edition serverless (1.84 M recalibrated
  forecasts); `04_backtest.py` now frees each intermediate frame and filters one population at a time (same results).
  `fpw_fresh_backtest` must start after `fpw_backtest` has written: a failed or running main backtest leaves it comparing
  against the old stored `lgbm_cal`, which silently drops the new country from its common rows.

### Phase 6c, continued: Côte d'Ivoire (2026-11-26)
Owner's go after two probes (the first, 2026-11-20, advised against it as too thin; Ukraine was looked at on
2026-11-25 and set aside: regional averages from the State Statistics Service, not local markets).
- **Côte d'Ivoire:** XOF, 17 markets, 11,091 rows (2005 to 2026-10, 22 suspect); WFP publishes only `aggregate`
  values from 2021 to 2025. **20 eligible series in 5 markets** (Senegal 130), all in the north and west (Savanes,
  Man), none in Abidjan; median 7.5 years. French names added for attiéké, fresh cassava and denikassia rice.
- **Backtest, `lgbm_fresh2`, all cases, holdout 2023+:** 80 % range held 81.2 % next month, 77.9 % in 3 months;
  typical error 8.5 / 10.5 %. Validation 77.4 / 81.3 %. Only 478 / 425 holdout cases (25 series): a few points either
  way mean little. New-spike Brier equals the base rate (0.071 vs 0.073). `lgbm_cal`: 78.4 / 76.2 %, 7.7 / 9.6 %.
- **Other countries after adding it:** unchanged within half a point (Mali 76.8 / 72.3 %, Niger 68.4 / 62.5 %,
  Senegal 76.7 / 74.5 %).
- **Basket (owner confirmed: denikassia rice 12 kg + niebe 1.8 kg; oil series too short):** 5 markets live. Holdout:
  copula 73 % next month, 69 % in 3 months (160 cases); comonotone 87 / 82 %.
- **Model:** champions `lgbm_quantile` v6 and `lgbm_quantile_fresh` v4 on six countries; live run 2026-11-26 with 20
  Côte d'Ivoire series; public exports unchanged in scope (five countries, `model_version` 4, 2,094 series).
- **Public (2026-11-27, after the site accepted the trial exports):** `public_countries` gains `cote-d-ivoire`. Live
  exports: 2,120 series (1,305 with a forecast; Côte d'Ivoire 26 in 6 markets, 20 with a forecast), 306 baskets
  (Côte d'Ivoire 4); hashes, sizes and schemas OK (2,438 files). A fixed country note says forecasts cover few
  markets (north and west, none in Abidjan). The site writes "en Côte d’Ivoire" / "de la Côte d’Ivoire" itself.
- **Gotchas (HDX activity stream):** HDX now throttles `package_activity_list` with **HTTP 202 and an empty body**
  after a few 2-3 MB pages in a row; `fpw.hdx.fetch` reports it as throttling (it read as "not JSON"). A first fetch
  that is interrupted was never finished (paging stopped at the first known activity) and re-paging the known pages
  triggered the throttling again: the notebook now resumes an incomplete history where it ends
  (`publication.start_offset`, `stop_paging`) and waits 10 s between requests. A country's first fetch can take a
  few runs; run it alone with `--params countries=<slug>`.

### Phase 6c, continued: Nigeria probed, backtested and dropped (2026-12-05)
Owner's go for a try, then dropped after the backtests; all Nigeria data was deleted from the workspace (bronze files
and rows included). What we learned, so nobody repeats it without these numbers:
- **Coverage:** WFP stopped every market outside Borno and Yobe in 2023-01; 76 eligible series in 9 north-eastern
  markets (4 in Maiduguri), only `aggregate` values in 2024-2025, NGN prices +169 % year on year in 2024.
- **Backtest (`lgbm_fresh2`, holdout 2023+):** 80 % range held 67 % next month and in 3 months (below the 70 % floor),
  typical error 18 / 23 % (Mali 8 / 11 %). Basket (sorghum, white beans, vegetable oil): 61 / 52 %, error 21 / 32 %.
- **Kept:** the backtest notebook writes `backtest_forecasts` before the summaries (the seven-country run ran out of
  memory after scoring 5.7 M rows); results unchanged.

### How to run

```bash
uv venv --python 3.12 .venv && uv pip install --python .venv/bin/python -e ".[dev]"   # Java 17 needed for PySpark
.venv/bin/pytest

databricks bundle validate --strict -t dev --profile Fx-Workspace
databricks bundle deploy -t dev --profile Fx-Workspace
databricks bundle run fpw_pipeline -t dev --profile Fx-Workspace          # weekly on its own; this runs it now
databricks bundle run fpw_pipeline -t dev --profile Fx-Workspace --only gold_coverage   # one task
databricks bundle run fpw_backtest -t dev --profile Fx-Workspace          # ~28 min on serverless: run only after model changes
```

Rebuild silver from bronze (all files are kept in the volume): drop `fpw_dev_silver.wfp_price_versions` and run the
pipeline; every `new` snapshot in the fetch log is applied again in order.

Clean-up: `databricks bundle destroy -t dev --profile Fx-Workspace` removes the jobs; the schemas `fpw_dev_*` (and the
volume with the raw files) need `DROP SCHEMA ... CASCADE`.
