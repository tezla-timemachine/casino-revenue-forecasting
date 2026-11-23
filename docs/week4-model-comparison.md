# Model comparison: monthly casino win forecasts for the LV Strip and Reno

Two months ahead, tested on March 2023 to September 2026 (43 months). Source tables: `data/model/model_comparison.md` (statistical models) and `data/model/tree_models_backtest.csv` (tree models).

**Final decision (as of 23 November 2026):**

| Market | In production | Challengers | Decided in |
|---|---|---|---|
| **LV Strip** | Same month last year (V1) | Seasonal ARIMA + calendar + game mix; bottom-up, baccarat luck out | D28, D41, D51 |
| **Reno** | **Seasonal ARIMA + game mix (V2), from the November 2026 forecast** | Same month last year (the old V1) | D32 to D36 |

Sections 3 and 4 are the first comparison, on which both markets started on "same month last year" (D28). Section 5 explains why Reno later moved to V2. The business story is in `docs/week4-product-story.md`.

## 1. The question

The business wants to know what revenue to expect next month, and whether a forecasting model is worth using over a simple rule. The Board publishes each month's figures about four weeks after the month ends, so each forecast uses only figures available two months before the month it predicts.

## 2. How the test was run

- **Data:** the Board's monthly revenue release (ARR) for each market, January 2015 to September 2026, using first-published figures for inputs and the newest figure for the result (decision D9).
- **2020 and 2021 are left out of training.** Casinos were closed for much of 2020, and the months that followed do not behave like normal trading (decision D23).
- **No peeking:** every model is trained on, and every input is taken from, months published before the month being forecast.
- **Same test for every model:** 43 months, one forecast per month, scored against the newest figure.

## 3. Results

Average error (MAPE) and average miss in $ millions (MAE). Lower is better.

| Model | LV Strip MAPE | LV Strip MAE | Reno MAPE | Reno MAE |
|---|---|---|---|---|
| **Same month last year (baseline)** | **5.8%** | **43.6** | **7.2%** | 4.8 |
| Seasonal ARIMA + calendar + game mix | 6.1% | 45.7 | 7.8% | 5.0 |
| Seasonal ARIMA + calendar | 6.3% | 46.5 | 8.1% | 5.2 |
| Random Forest | 6.7% | 50.0 | 7.5% | 4.9 |
| XGBoost | 7.1% | 52.3 | 7.9% | 5.2 |
| Seasonal ARIMA | 6.6% | 49.0 | 9.5% | 6.0 |
| Seasonal ARIMA + game mix | 6.7% | 49.9 | **7.2%** | **4.7** |
| ARIMA (no seasonal term) | 7.8% | 58.1 | 10.9% | 7.0 |
| Last published figure (no model) | 10.4% | 76.7 | 11.5% | 7.2 |

## 4. What the results mean

1. **The simple baseline is the strongest model for the LV Strip on average error.** No model beats it on MAPE or MAE, and the closest is 0.3 points behind. On RMSE, which weighs big misses more, Seasonal ARIMA + calendar ($58.2m) and + both ($58.4m) are slightly better than the baseline ($58.8m).
2. **Reno is a tie.** Seasonal ARIMA with game mix matches the baseline's 7.2% average error and has a slightly smaller typical miss (4.7 against 4.8). Over 43 months, that difference is within normal variation, so it is not a clear win.
3. **Seasonality is the main signal.** Simply repeating last year's month captures most of it. The "last published figure" method, which ignores seasonality, is the worst.
4. **Extra inputs help only a little.** Calendar and game-mix inputs narrowed the gap but did not overtake the baseline.
5. **Tree models do not beat the baseline.** After correcting their training so it grows each month (46 to 87 months), Random Forest and XGBoost are still behind on MAPE for both markets. Random Forest is slightly better on Reno RMSE only.

## 4b. Later test: bottom-up, taking baccarat luck out (D50)

Forecast slots, baccarat and other tables separately. For baccarat, use last year's amount bet times a normal hold (the 24-month average), instead of last year's luck.

| LV Strip | MAPE | MAE ($m) | RMSE ($m) | Bias ($m) | MAPE, last 12 months |
|---|---|---|---|---|---|
| Production (same month last year) | 5.75% | 43.5 | 58.8 | +10.3 | 5.39% |
| **Bottom-up, baccarat luck out** | **5.28%** | **40.2** | **54.6** | +14.5 | **4.26%** |

- **It's the first method to beat the Strip production model on all three measures.**
- **It leans further too low,** so the promotion rule's bias guard blocks it now (July to September 2026). It would have triggered in April 2025 and June 2026.
- **Reno: no gain.** Tables are only a fifth of Reno's win.
- **Now the Strip's second Challenger (D51),** alongside Seasonal ARIMA + both. Recorded in MLflow.

## 4c. Business factors, not just accuracy

| Factor | Same month last year | Seasonal ARIMA + inputs | Random Forest / XGBoost |
|---|---|---|---|
| Complexity | None: one lookup | Statistical model, retrained each month | Hundreds of trees, 12 inputs |
| Maintenance | None | Monthly retrain, plus calendar and game-mix data from the 48-page report | Monthly retrain, plus 12 inputs from both reports |
| Prediction speed | Instant | Under 1 second | Under 0.2 seconds |
| Explaining it | "Same as this month last year" | Needs statistics to explain | Hard to explain why it gave a number |
| Business usefulness | Accurate, and easy to trust and check | Follows a market that is changing (Reno 2026) | No better than the baseline |

The simplest model wins unless a more complex one earns its place on the promotion rule. That is why the Strip stays on "same month last year" and Reno, which changed, moved to Seasonal ARIMA + game mix.

## 5. Recommendation, and what happened next

**First recommendation (D28, 12 Nov 2026):** start both markets on "same month last year". It was the most accurate overall, the simplest to explain and the cheapest to run. A Challenger replaces it only under an agreed rule (D32): at 3 monthly checks in a row, at least 0.5 points better on the last 12 months, no more than 0.25 points worse on the whole test, and no worse on big misses (RMSE) or lean (bias).

**Reno moved to V2.** Reno's win rose through 2026, and "same month last year" kept forecasting too low. Over the last 12 months (October 2025 to September 2026):

| Reno | Same month last year (V1) | Seasonal ARIMA + game mix (V2) |
|---|---|---|
| MAPE, last 12 months | 6.76% | **5.59%** |
| MAPE, whole test | 7.24% | 7.21% |
| Average lean too low | $4.2m a month | **$2.4m a month** |
| Total under-forecast in the year | $54.5m | **$38.7m** |

V2 passed the rule at every check from June to September 2026. The Product Owner approved the switch (D36), effective from the November 2026 forecast. Evidence: `docs/week4-reno-switch-evidence-pack.md`.

**The Strip stays on V1.** Its Challengers are close on recent months (Seasonal ARIMA + both: 4.74% against 5.39%) but worse over the whole test (6.14% against 5.75%), so the rule doesn't recommend a switch. The bottom-up Challenger leans too low (section 4b).

## 6. Limits

- The test covers 43 months, and the differences between models are small. Reno's switch rests on the recent 12 months, because the market changed; over the whole test V1 and V2 are tied.
- The last 12 months of figures are the Board's latest and can still be revised, so recent results may move slightly.
- **Everything here is a backtest.** The first live test on unseen data is the October 2026 release (D56).
- **Scope:** Version 1 forecasts the LV Strip and Reno only. Downtown Las Vegas and Laughlin are future work (D55).
