# Product story: casino revenue forecasting, Version 1

**One page:** what the product is for, who uses it, what it changed, and what it's worth. Figures are from the 43-month backtest (March 2023 to September 2026) and the last 12 of those months (October 2025 to September 2026), two months ahead, as the product runs. Source: `data/model/model_comparison.csv`. Decision numbers refer to `docs/week4-decision-log.md`.

---

## 1. The problem

Every month, a casino group's **finance and planning team** sets its revenue plan: what to budget, how much cash to expect, and how to staff and market the floor. Gaming win, the money casinos keep from gambling, is the biggest part of that plan, and it moves with the seasons, the economy and luck at the tables.

The official figures arrive late: the Nevada Gaming Control Board publishes each month about four weeks after it ends. So the plan for any month has to be set **two months ahead**, from figures that are already out of date.

## 2. The product

A monthly forecast of gaming win, two months ahead, for **the Las Vegas Strip and Reno**, from the Board's own reports. Each forecast comes with:

- **an 80% range**, so planners know how wrong it might be (D53);
- **a health status** (Healthy, Investigate, Data issue), so nobody plans on a forecast that has started to go wrong (D37, D38);
- **a Champion and Challenger check**, so a better model replaces the current one only with evidence and the Product Owner's approval (D32, D34).

**The user:** the finance and planning lead, who reads the forecast and the range each month. **The decision it supports:** how much gaming revenue to plan for each market.

## 3. What it's worth

**Against having no model** (simply using the last published month, which is what a team without forecasting would do):

| | Average miss per month, no model | Average miss per month, the product | Smaller miss |
|---|---|---|---|
| **LV Strip** | $76.7m | $43.6m | **$33m a month (43%)** |
| **Reno** | $7.2m | $4.7m | **$2.5m a month (35%)** |

The Strip's win is about $8.8 billion a year. A plan that's $33 million closer each month means fewer surprises in the budget, cash planning and staffing.

**The 80% range** turns a single number into a planning buffer. For November 2026 the Strip forecast is $784m, with 8 months in 10 landing between $724m and $893m. Planners can set a base case and a cautious case from one forecast. On the test, the range held 86% (Strip) and 87% (Reno) of the time.

## 4. The Reno decision: why Reno moved to V2

**What was going wrong.** Reno's win rose through 2026. From April to August it ran at $70m to $82m a month, well above 2025. The Version 1 model, "same month last year", assumes each month will look like last year, so it kept **under-forecasting Reno**:

| Last 12 months (Oct 2025 to Sep 2026) | V1: same month last year | V2: Seasonal ARIMA + game mix |
|---|---|---|
| Months forecast too low | 10 of 12 | 9 of 12 |
| Average miss | $4.9m (6.8%) | **$4.0m (5.6%)** |
| Average lean too low | $4.2m a month | **$2.4m a month** |
| Total under-forecast over the year | $54.5m | **$38.7m** |
| Months missed by more than $7m | 4 | **2** |

**The business decision it supported.** If finance had kept planning Reno on V1, its plan would have been about **$16m a year too low**, compared with V2: fewer staff and less marketing budgeted for a market that was growing. V2 learns the market's current level from recent months, as well as the seasons, so it follows the growth.

**How it was decided.** The switch went through the agreed rule (D32): V2 had to beat V1 on the last 12 months, not be worse over the whole test, and not make big misses or the lean worse, at 3 monthly checks in a row. It passed from June to September 2026. The Product Owner approved it after an evidence pack, with Finance consulted (D34 to D36). **Reno V2 is in production from the November 2026 forecast ($64.4m, range $58m to $73m).**

**Honest limits.** Over the whole 43 months, V1 and V2 are tied (7.2% each); V2 wins only on recent months, because Reno changed. V2 still leans a little low. If V1 becomes better again, the same rule switches back (D33).

**Why the Strip didn't switch.** Its Challengers are close on recent months but worse over the whole test, so the rule keeps "same month last year", the simplest model, in production (D41, D51).

## 5. Scope

| Version | Markets | Status |
|---|---|---|
| **V1 (this project)** | **LV Strip and Reno** | Built, tested over 43 months, monitored monthly |
| Future work | Downtown Las Vegas and Laughlin | Data collected and analysed; no models yet. They swing 16–18% a month against about 6% for the Strip, so they need wider ranges and a separate test (D55) |

## 6. Proving it on new data

Everything above is a backtest: the past replayed as if the product had been running. **The first real test is the October 2026 release**, due by 30 November 2026: the full monthly routine runs on figures no model or decision has seen, and every model's October forecast is scored against them. The result is published, good or bad (D56).
