# What the market prices for the Fed: from reading the yield curve to a structured product

**How many Fed rate cuts (or hikes) does the market expect, was it right, and how can a different view be turned into a product for a client?**

The project follows the path of an idea on a rates desk, in a single notebook:

| Step | What we do | Desk angle |
|---|---|---|
| **Read** the market | US yield curve smoothed with Nelson-Siegel → forwards → Fed path implied by the market | Sales |
| **Test** the market | Expected vs realised: 2020-2026 in detail, then 1994-2026 cycle by cycle, against a naive forecast | Trading |
| **Turn** a view into a product | Rate options pricer (Bachelier) built on the same curve → capital-protected note | Structuring |
| **React** to the news | Surprise of each of the 40 Fed meetings (2022-2026) and impact on the value of the note | All three |

This is the logic of Bloomberg's **WIRP** function (*World Interest Rate Probability*), which rates desks check every morning. WIRP relies on Fed Funds futures and OIS swaps. Here, the exercise is rebuilt by hand from the Treasury curve, to understand what lies behind the number, and then extended with what WIRP does not show: the comparison with actual decisions and the translation into a product.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/slamamohammed/fed-market-pricing/blob/main/fed_market_pricing.ipynb)

## 1. Reading and testing the market

![Hairy chart](figures/3_hairy_chart.png)

### Key results

| Date | Context | Fed Funds | 25 bp moves priced over 12 months | Expected at +12 months | Realised at +12 months |
|---|---|---|---|---|---|
| 01/2022 | Just before the hikes | 0.08% | **+4 hikes** | 1.11% | **4.33%** |
| 06/2022 | In the middle of the hiking cycle | 1.20% | +10.5 hikes | 3.83% | 5.08% |
| 07/2023 | Last hike, inverted curve | 5.12% | −2 cuts | 4.59% | 5.33% |
| 01/2024 | The market bets on 6 cuts | 5.33% | **−6 cuts** | 3.82% | 4.33% |
| 09/2024 | First cut (−50 bp) | 5.13% | −7.5 cuts | 3.25% | 4.22% |

- **2022:** the market heavily underestimated the hiking cycle. It priced about 4 hikes; the Fed delivered the equivalent of 17.
- **2023-2024:** it expected cuts too early and too many of them.
- **Over 2020-2026:** the mean absolute error at 12 months is **0.80 percentage point**, against **1.22 points** for a naive forecast ("the Fed does not move"). The market therefore adds information, but it is most wrong at turning points, exactly when clients most need a view.

![Expected vs realised](figures/4_expected_vs_realised.png)

### Over the long run: 1994-2026, cycle by cycle

The 2020-2026 backtest is dominated by a single episode (2022). Same test over 1994-2026, with each month classified according to what the Fed did over the next 12 months:

| Regime | Months | Market error | Naive error | Market bias |
|---|---|---|---|---|
| Hiking | 107 | 0.81 pp | 1.55 pp | −0.65 pp |
| Cutting | 108 | 1.66 pp | 1.62 pp | +1.57 pp |
| Stable | 82 | 0.76 pp | 0.26 pp | +0.58 pp |
| Zero rates | 85 | 0.31 pp | 0.05 pp | +0.31 pp |
| **All, excluding zero rates** | 297 | **1.10 pp** | **1.22 pp** | +0.50 pp |

- **The market underestimates the size of cycles, in both directions**: negative bias in hiking cycles, strongly positive in cutting cycles. The 2020-2026 bias was not a rule.
- **It anticipates hikes well, cuts poorly**: twice as good as the naive forecast when the Fed hikes, no better when it cuts. The big cuts (2001, 2008, 2020) were responses to shocks nobody was pricing.
- **In stable periods, it prices hikes that never come**: the footprint of the term premium.

![Long run](figures/8_long_run.png)

### Method

1. **Data:** US Treasury yields from 1 month to 30 years and the effective Fed Funds rate, as monthly averages since February 1994, when the Fed started announcing its decisions (detailed analysis since 2020), plus daily data since 2021 for the announcements (source: [FRED](https://fred.stlouisfed.org/), St. Louis Fed).
2. **Smoothed curve:** **Nelson-Siegel** model (level, slope, curvature) estimated every month. The β are obtained by OLS for each λ on a grid, and the λ that minimises the error is kept. The average fitting error is about 6 bp.
3. **Forwards:** the instantaneous forward curve gives the expected short-rate path.
4. **Re-anchoring:** the starting point of the path is re-anchored on Fed Funds to neutralise the gap between T-bills and Fed Funds.
5. **Moves priced:** (implied rate at the horizon − Fed Funds) / 25 bp.

![Nelson-Siegel](figures/2_nelson_siegel.png)

## 2. From insight to product: the pricer

The market is mostly wrong at turning points: a client with a different view wants to express it. Section 8 of the notebook uses the curve and forwards from part 1 as **pricing inputs**: caps, floors and digitals on the short rate, with the **Bachelier** model (the standard on rates desks).

- **Validation:** cap − floor parity = swap (gap at machine precision), Monte Carlo (1.4032% vs 1.4013%), digital equal to minus the derivative of the cap with respect to the strike.
- **Sensitivities (November 2026, 3 years, $10M):** at-the-money cap and floor (4.28%) ≈ $101,000; DV01 +$1,240 / −$1,590 per bp; vega $1,160 per bp of vol.
- **Case study, January 2024:** the market prices ≈ 6 cuts; a client thinks there will be fewer. We structure a **2-year capital-protected note with a digital coupon** (Treasury zero-coupon + option budget of 7.31% after a 1% margin), priced only with the data available at the time.

| Strike | Promised coupon | Quarters expected by the market | Quarters paid | Realised yield |
|---|---|---|---|---|
| 4.00% | 6.93%/yr | 4.4 / 8 | 8 / 8 | 6.93%/yr |
| 4.25% | 8.24%/yr | 3.7 / 8 | 7 / 8 | 7.21%/yr |
| 4.50% | 10.19%/yr | 3.0 / 8 | 4 / 8 | 5.10%/yr |

2-year risk-free investment at the same date: ≈ 4.34%/yr. The case is chosen after the fact: it illustrates the mechanics, it does not prove the strategy is profitable.

![Digital note](figures/7_digital_note.png)

## 3. Reacting to the news: Fed announcements (2022-2026)

For each of the 40 Fed meetings from 2022 to 2026, we measure the change in rates between the day before and the day of the announcement, on daily data and with no model: the 3-month yield (surprise on the decision) and the "1-year in 1-year" forward (surprise on the message), following Kuttner (2001) and Gürkaynak, Sack and Swanson (2005).

| Meeting | Decision | Δ 1y1y forward | What happened |
|---|---|---|---|
| 13/12/2023 | Hold | −34 bp | The "pivot": projections with three cuts in 2024 |
| 22/03/2023 | +25 bp | −30 bp | One week after SVB: a hike, but the end of "ongoing" increases |
| 15/06/2022 | +75 bp | −28 bp | Hike already reported by the press; Powell: this pace will not be the norm |
| 01/02/2023 | +25 bp | −22 bp | Powell: "disinflation" has started |
| 26/01/2022 | Hold | +17 bp | First hike signalled for March |

- **Three of the four largest drops in the priced path happened on a hike day**: the decision is anticipated, it is the message about what comes next that surprises.
- On meeting days, the 2-year yield moves by 7.9 bp on average, against 4.7 bp on other days.
- **Impact on the January 2024 note:** at each announcement, the zero-coupon and the digital coupons often move in opposite directions. On 18/12/2024 (25 bp cut, but a more hawkish message), the zero-coupon loses $4,000 and the coupons gain $44,000: the note is partly hedged against a rise in rates, which fits the client's view.

![FOMC surprises](figures/9_fomc_surprises.png)

## 4. Critical review: what a desk would criticise in this project

1. **The wrong instrument.** Treasuries reflect the Fed only indirectly. Their yield also depends on T-bill supply, the debt ceiling (April 2023: the worst fit in the project, ~25 bp error) and QE/QT. A desk would use SOFR / Fed Funds futures and OIS swaps, like WIRP.
2. **The term premium is not removed.** Forwards mix expectations and risk compensation. The "hikes priced" at the latest point (about +1 over 12 months) may therefore be nothing but term premium: **this "today" reading is not reliable** without a correction (ACM or Kim-Wright model).
3. **No meeting-by-meeting granularity.** WIRP gives a probability for each FOMC meeting. This project reasons by fixed horizon, on monthly averages.
4. **A basic curve model.** Nelson-Siegel fits the inverted, "humped" curves of 2023 poorly, and λ hits the bounds of its grid in 18 months out of 83. Par yields are treated as zero-coupon rates, with no bootstrapping. *Nuance:* the 12-month path has a 0.98 correlation with a simple model-free 1y1y forward, so the conclusions do not depend on this choice.
5. **An arbitrary re-anchoring.** The path is shifted as a block to start from Fed Funds, which assumes a constant Treasury / Fed Funds gap at all horizons.
6. **A statistically fragile backtest.** Over 2020-2026, the 12-month windows overlap: about 5 independent observations, dominated by 2022. The 1994-2026 test covers several cycles, but without a formal statistical test, and for a single central bank.
7. **Historical, not implied, volatility (pricer).** Implied volatilities for caps and swaptions are paid data. Computed on monthly averages, the volatility is also underestimated: out-of-the-money digitals are too cheap and the promised coupon too generous. Prices are illustrative.
8. **No smile, simplified fixing, no issuer risk.** A single volatility for all strikes; "term" rate fixed at the start of the period instead of compounded SOFR; the capital protection depends on the issuing bank; arbitrary 1% margin.
9. **Case study chosen after the fact.** January 2024 illustrates the mechanics of the note, not its profitability.
10. **Announcements measured over one day.** Academic studies use 30 minutes around the announcement, with paid intraday data: over a full day, other news mixes with the effect of the Fed.

**Possible improvements:** rebuild the path meeting by meeting from SOFR futures / OIS (the real WIRP logic); use implied volatilities and a smile for the pricer; correct for the term premium with the New York Fed's ACM estimates; move to daily data; apply the method to the ECB (€STR); add a statistical test.

## Structure

```
fed_market_pricing.ipynb   the full project: curve, forwards, backtest, long run, pricer, note, Fed announcements
methodology_note.pdf       13-page note: method, results, long run, WIRP, pricer, announcements, critical review
data/monthly_rates.csv     copy of the monthly data 1994-2026 (used if FRED does not respond)
data/daily_rates.csv       copy of the daily data 2021-2026 (Fed announcements)
figures/                   charts
```

The notebook downloads up-to-date data from FRED at each run (otherwise it uses the copy in the repo). It runs in Google Colab with no installation.

---

**Mohammed SLAMA**, emlyon business school (Programme Grande École), M1 Financial Engineering (Université Paris Nanterre)
