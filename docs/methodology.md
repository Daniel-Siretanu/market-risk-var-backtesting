# Methodology

Project: Market risk of a multi-asset portfolio, measured with Value at Risk and Expected Shortfall

Author: Daniel Siretanu

This document explains how the risk measures are built and tested.

---

## 1. What this project does

A company or investor that holds a portfolio of stocks, bonds, gold and currencies needs to know how much it could lose on a bad day. The usual answer is two numbers. Value at Risk (VaR) is a loss that is exceeded on only 1 day in 100. Expected Shortfall (ES) is the average loss on those worst days.

This project estimates both numbers for a multi-asset portfolio in three ways: from history, from a formula, and from simulation. It then tests each estimate on 16 years of real market data, to see how often it was wrong and when. Most failures happen in a crisis, which is exactly when the estimate matters most.

### 1.1 How the work is organised

| Notebook | What it does | Section |
|---|---|---|
| [1_data](../notebooks/1_data.ipynb) | downloads and checks the prices | 2 |
| [2_returns](../notebooks/2_returns.ipynb) | turns prices into daily profit and loss, and checks how risk changes over time and how heavy the tails are | 3 |
| [3_historical](../notebooks/3_historical.ipynb) | VaR and ES from history | 4, 5 |
| 4_parametric | VaR and ES from a formula | 6 |
| 5_monte_carlo | VaR and ES from simulation | 7 |
| 6_backtest | tests each method on past data | 8 |
| 7_stress | losses in past crises | 9 |
| 8_weights | compares different portfolio mixes | 10 |

---

## 2. The portfolio and the data

Section 2 is done in [1_data](../notebooks/1_data.ipynb).

### 2.1 The portfolio

The investor holds $1 million, split across four assets. Each covers a different kind of market risk.

| Asset | Ticker | Risk | Share | Amount |
|---|---|---|---|---|
| US stocks | SPY | equity | 40% | $400,000 |
| US long-term Treasuries | TLT | interest rates | 30% | $300,000 |
| Gold | GLD | commodity | 20% | $200,000 |
| Euro | FXE | currency | 10% | $100,000 |

Each asset is held through a fund that trades on the New York exchange. SPY follows the S&P 500 index, TLT holds US government bonds with more than 20 years left to run, GLD holds physical gold, and FXE holds euros.

The investor works in dollars. FXE holds euros, so its value in dollars rises and falls with the euro–dollar exchange rate. It is the portfolio's currency risk.

The shares are fixed for Sections 3 to 9. Section 10 compares other mixes.

### 2.2 Why funds trading in New York

Gold and currencies trade around the clock, so their prices depend on the time they are taken. All four funds trade on the same exchange, so each day's prices are taken at the same moment, the market close at 4 p.m. New York time. Prices taken at different times would make the assets look less related than they are, and the risk estimates would be wrong.

### 2.3 The prices

The daily closing prices come from Yahoo Finance. They run from 4 January 2010 to 30 November 2026, which is 4,253 trading days, and include the crises of 2020 and 2022.

The prices are adjusted. When a fund pays a dividend or interest, its price falls by the amount paid, which would look like a loss although the money went to the investor. Yahoo Finance adds these payments back, so the change in price from one day to the next is the full gain or loss.

### 2.4 Checking the data

No asset has a missing price on any day.

We also looked at the largest daily changes of each asset, many of which we identified with global events: the COVID crash in March 2020, the tariff pause in April 2025, the gold crashes of April 2013 and January 2026, and for the euro, the Brexit vote in June 2016 and two central bank decisions that surprised markets. On 18 March 2015 the US Federal Reserve (Fed) signalled slower US rate rises than expected, and on 3 December 2015 the European Central Bank (ECB) announced less stimulus than expected. In both cases the euro rose sharply against the dollar. None of the moves looks like a data error, so all are kept. Extreme days like these are what VaR is meant to measure.

## 3. Returns and profit and loss

Section 3 is done in [2_returns](../notebooks/2_returns.ipynb).

### 3.1 Daily returns

The return of an asset on day $t$ is the percentage change in its price from the day before:

$$
r_{i,t} = \frac{P_{i,t} - P_{i,t-1}}{P_{i,t-1}}
$$

where $P_{i,t}$ is the closing price of asset $i$ on day $t$. The first day has no previous price, so the 4,253 prices give 4,252 returns.

We use simple returns instead of log returns because simple returns of different assets can be combined with weights, which is what the next step needs. Log returns cannot.

### 3.2 Portfolio profit and loss

On each day, the portfolio's return is the weighted sum of the four assets' returns, and the profit or loss in dollars is that return times the portfolio's value:

$$
r_{p,t} = \sum_{i} w_i \, r_{i,t}, \qquad \mathrm{P\&L}_t = V \, r_{p,t}
$$

where $w_i$ is the share of asset $i$ (Section 2.1) and $V = \$1{,}000{,}000$.

The weights are kept fixed every day. This answers the question a risk manager asks: how would today's portfolio have done on each day of the past?

| | Daily profit and loss |
|---|---|
| Average | $326 |
| Standard deviation | $5,486 |
| Worst day | −$45,159 (12 March 2020) |
| Best day | +$51,023 (9 April 2025) |

Four of the five worst days fall in March 2020. Added up, the daily gains come to about $1.4 million since 2010. The largest fall was in 2022, when stocks and bonds dropped together.

### 3.3 Risk changes over time

The standard deviation over the last $n = 21$ trading days, about one month, shows how large the daily moves were at each point in time:

$$
\sigma_t = \sqrt{\frac{1}{n-1} \sum_{s=t-n+1}^{t} \left( \mathrm{P\&L}_s - \overline{\mathrm{P\&L}}_t \right)^2}
$$

where $\overline{\mathrm{P\&L}}_t$ is the average over the same days. The sum is divided by $n - 1$ rather than $n$ to correct a small bias: the average comes from the same days, so the differences from it are slightly too small.

The typical daily move ranges from about $2,000 in calm months to $23,000 in March 2020. 

### 3.4 Fat tails

The parametric VaR of Section 6 assumes the daily profit and loss follows a normal distribution. The table counts the days that are more than $k$ standard deviations from the average, and compares them with what a normal distribution predicts.

| Beyond | Actual days | Normal distribution predicts |
|---|---|---|
| 1 std | 999 | 1,349 |
| 2 std | 202 | 193 |
| 3 std | 47 | 11 |
| 4 std | 17 | 0.3 |
| 5 std | 9 | 0.002 |

Near the average, the portfolio has fewer moves than a normal distribution predicts: 999 days beyond one standard deviation, against 1,349. At two standard deviations the two match, 202 against 193. In the tails, the portfolio has far more: 47 days beyond three standard deviations against 11, and 9 beyond five against almost none. The kurtosis of 7.2 confirms the fat tails.

Kurtosis measures how heavy the tails are:

$$
\kappa = \frac{1}{N} \sum_{t=1}^{N} \left( \frac{\mathrm{P\&L}_t - \overline{\mathrm{P\&L}}}{\sigma} \right)^4 - 3
$$

A normal distribution has $\kappa = 0$. The portfolio has $\kappa = 7.2$, which confirms the fat tails.

## 4. Value at Risk and Expected Shortfall

It is easier to work with losses than with profit and loss, so a loss is written as a positive number:

$$
L_t = -\mathrm{P\&L}_t
$$

**Value at Risk (VaR)** at confidence level $\alpha = 99\%$ is the loss that is exceeded on only 1% of days:

$$
P(L > \mathrm{VaR}_\alpha) = 1 - \alpha
$$

On 99 days out of 100, the portfolio loses less than the VaR or makes money. VaR is not the typical loss, and it is not the largest possible loss: it marks where the worst 1% of days begins.

**Expected Shortfall (ES)** is the average loss on the days when VaR is exceeded:

$$
\mathrm{ES}_\alpha = E \left[ L \mid L > \mathrm{VaR}_\alpha \right]
$$

VaR says where the worst days begin, and ES says how bad they are on average. Two portfolios can have the same VaR but very different losses beyond it, which only ES shows. For this reason the newer Basel rules use ES to set capital, while VaR is still used for backtesting.

Sections 5 to 7 estimate both numbers in three ways. Section 8 tests the VaR estimates.

---

## 5. Historical simulation

Section 5 is done in [3_historical](../notebooks/3_historical.ipynb).

Historical simulation makes no assumption about the distribution. It takes the losses that actually happened, sorts them, and reads off the VaR and ES.

### 5.1 Using all days

Using all 4,252 days, the 99% VaR is the loss that 99% of days stay below, and the ES is the average of the losses beyond it.

| | Value |
|---|---|
| 99% VaR | $14,390 |
| 99% ES | $19,983 |
| Days with a loss above the VaR | 43 of 4,252 (1%) |

The ES is 1.39 times the VaR. Under a normal distribution it would be about 1.15 times at 99%. The larger gap comes from the fat tails of Section 3.4: once a loss passes the VaR, it tends to go much further than a normal distribution expects.

### 5.2 Over time

The numbers in 5.1 use every day, including days that came after each loss. A risk manager on a given day only knows the past. So each day $t$, VaR and ES are computed from the losses of the previous $n$ trading days only:

$$
\mathrm{VaR}_t = 99\% \text{ quantile of } \{ L_{t-n}, \dots, L_{t-1} \}
$$

$$
\mathrm{ES}_t = \text{average of the losses in that window that exceed } \mathrm{VaR}_t
$$

The next day, the window moves forward by one: the oldest day drops out and the newest comes in. Day $t$ is never in its own window, so its loss can be compared fairly with the VaR set the day before.

Regulators require at least one year of history. We use $n = 500$, two years, and compare it with $n = 250$, one year. The window sets how many days decide the VaR: at 99%, about five days with 500, and only two or three with 250. With 500 days, the first estimate is available in early 2012, which leaves 3,752 days.

| | 500-day window | 250-day window |
|---|---|---|
| Days with an estimate | 3,752 | 4,002 |
| Days with a loss above the ES | 23 | 30 |
| ES just before March 2020 | about $13,000 | about $7,500 |
| ES after March 2020 | about $33,000 | about $39,500 |
| How long the jump lasts | two years | one year |

Both versions show the same pattern. The ES was low just before March 2020, after two calm years, and only rose once the crash was in the window. It then stayed high for exactly as long as the window, and dropped suddenly when the crash left it, whatever the market was doing. With 250 days the reaction is stronger and shorter, and the ES falls lower in calm periods, so more losses end up above it.

The 500-day VaR and ES are kept for the backtest in Section 8.

### 5.3 Strengths and weaknesses

Historical simulation is simple, needs no assumption about the distribution, and keeps the real fat tails and the real links between the assets. Its weakness is timing: it only reacts to a crash once the crash is in its window, and it drops the crash again when the window moves past it.

## 6. Parametric VaR

## 7. Monte Carlo VaR

## 8. Backtesting

## 9. Stress tests

## 10. Choosing the weights

## 11. Limitations

## 12. References
