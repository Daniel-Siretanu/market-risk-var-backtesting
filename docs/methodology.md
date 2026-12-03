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
| [2_returns](../notebooks/2_returns.ipynb) | turns prices into daily profit and loss | 3 |
| 3_historical | VaR and ES from history | 4, 5 |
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

## 5. Historical simulation

## 6. Parametric VaR

## 7. Monte Carlo VaR

## 8. Backtesting

## 9. Stress tests

## 10. Choosing the weights

## 11. Limitations

## 12. References
