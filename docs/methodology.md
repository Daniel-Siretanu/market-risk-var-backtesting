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
| [4_parametric](../notebooks/4_parametric.ipynb) | VaR and ES from a formula | 6 |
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

The typical daily move ranges from about $2,000 in calm months to $23,000 in March 2020. Turbulent days come in groups: periods of high volatility last for weeks or months, rising quickly and falling slowly. This is called volatility clustering.

### 3.4 Fat tails

The parametric VaR of Section 6 assumes the daily profit and loss follows a normal distribution. The table counts the days that are more than $k$ standard deviations from the average, and compares them with what a normal distribution predicts.

| Beyond | Actual days | Normal distribution predicts |
|---|---|---|
| 1 std | 999 | 1,349 |
| 2 std | 202 | 193 |
| 3 std | 47 | 11 |
| 4 std | 17 | 0.3 |
| 5 std | 9 | 0.002 |

Near the average, the portfolio has fewer moves than a normal distribution predicts: 999 days beyond one standard deviation, against 1,349. At two standard deviations the two match, 202 against 193. In the tails, the portfolio has far more: 47 days beyond three standard deviations against 11, and 9 beyond five against almost none.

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

The numbers in 5.1 use every day, including days that came after each loss. A risk manager on a given day only knows the past. For this reason, each day $t$, VaR and ES are computed from the losses of the previous $n$ trading days only:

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

Section 6 is done in [4_parametric](../notebooks/4_parametric.ipynb).

Instead of reading VaR off past losses, the parametric method assumes the daily loss follows a known distribution, estimates its parameters, and computes VaR and ES with a formula. Two distributions are used: the normal, and the Student-t, which has fat tails.

### 6.1 The portfolio's volatility

The portfolio's return is a weighted sum of the four assets' returns (Section 3.2). Writing the returns and weights as vectors, $r_t = (r_{1,t}, \dots, r_{4,t})$ and $w = (w_1, \dots, w_4)$,

$$
r_{p,t} = \sum_i w_i \, r_{i,t} = w^\top r_t
$$

The variance of the portfolio's return is the average squared distance from its mean $\bar r_p = w^\top \bar r$:

$$
\mathrm{Var}(r_p) = E \left[ (r_p - \bar r_p)^2 \right] = E \left[ \left( w^\top (r - \bar r) \right)^2 \right]
$$

This gives:

$$
\mathrm{Var}(r_p) = E \left[ w^\top (r - \bar r)(r - \bar r)^\top w \right] = w^\top \, E \left[ (r - \bar r)(r - \bar r)^\top \right] w = w^\top \Sigma \, w
$$

The weights are fixed, so they come out of the average. What is left inside is the covariance matrix of the returns:

$$
\Sigma_{ij} = E \left[ (r_i - \bar r_i)(r_j - \bar r_j) \right]
$$

On the diagonal, $\Sigma_{ii} = \sigma_i^2$ is the variance of asset $i$. Off the diagonal, $\Sigma_{ij}$ is the covariance of assets $i$ and $j$: positive when they tend to move the same way on the same days, negative when they tend to move in opposite directions.

$\Sigma$ is a $4 \times 4$ matrix, one row and one column per asset. It is symmetric, $\Sigma_{ij} = \Sigma_{ji}$, so it holds ten different numbers: four variances and six covariances. Each is estimated once from the daily returns of all $N = 4{,}252$ days, replacing the expected value with an average over the days:

$$
\Sigma_{ij} = \frac{1}{N-1} \sum_{t=1}^{N} \left( r_{i,t} - \bar r_i \right)\left( r_{j,t} - \bar r_j \right)
$$

where $\bar r_i$ is the average daily return of asset $i$. On a day when both assets are above their averages, or both below, the product is positive; when one is above and the other below, it is negative. The sum is divided by $N - 1$ for the same reason as in Section 3.3. Since the returns are daily, $\Sigma$ describes how much the assets move, and move together, over one day.

With two assets, the formula written out is

$$
w^\top \Sigma \, w = w_1^2 \sigma_1^2 + w_2^2 \sigma_2^2 + 2 \, w_1 w_2 \, \Sigma_{12}
$$

The first two terms are each asset's own risk. The third is how the two move together. When it is negative, it lowers the portfolio's risk below the sum of the parts. This is the effect of diversification. With four assets the formula has four variance terms and six pairs, and $w^\top \Sigma w$ adds them all up.

The profit and loss is $V r_p$, and multiplying by a constant multiplies the standard deviation by the same constant. The portfolio's daily volatility in dollars is therefore

$$
\sigma_p = V \sqrt{w^\top \Sigma \, w}
$$

This is the standard deviation of the profit and loss, computed from its parts. Since each day's profit and loss is built from the returns with the same weights, it must agree exactly with the standard deviation computed directly in Section 3.2. Both give $5,486.

### 6.2 VaR and ES under a normal distribution

Assume the daily loss is normal with average $\mu$ and standard deviation $\sigma_p$. Any such loss can be written as its average plus a number of standard deviations:

$$
L = \mu + \sigma_p Z
$$

where $Z$ follows the standard normal distribution, with average 0 and standard deviation 1. Its density is $\phi$ and its cumulative distribution is $\Phi$, the probability of being below a given value. Every normal distribution is the standard one shifted by its average and stretched by its standard deviation. A probability worked out once for $Z$ therefore holds for any normal loss, and only $\mu$ and $\sigma_p$ change from one portfolio to another.

**VaR.** The 99% VaR is the loss that is exceeded on only 1% of days. With $\alpha = 99\%$, that is a probability of $1 - \alpha$. Since $L = \mu + \sigma_p Z$, a loss above the VaR is the same as $Z$ above $(\mathrm{VaR}_\alpha - \mu) / \sigma_p$: 

$$
P(L > \mathrm{VaR}_\alpha) = P \left( Z > \frac{\mathrm{VaR}_\alpha - \mu}{\sigma_p} \right) = 1 - \alpha
$$

The number on the right of $Z >$ is therefore the point $z_\alpha$ that the standard normal exceeds with probability $1 - \alpha$, that is $z_\alpha = \Phi^{-1}(\alpha)$. Only large losses matter, so all of the $1 - \alpha$ lies in one tail. For $\alpha = 99\%$, $z_\alpha = 2.33$. Solving for the VaR:

$$
\mathrm{VaR}_\alpha = \mu + z_\alpha \, \sigma_p
$$

The VaR is the average loss plus 2.33 standard deviations.

**ES.** ES is the average loss on the days beyond the VaR. Those are the days with $Z > z_\alpha$, and on them $L = \mu + \sigma_p Z$, so

$$
\mathrm{ES}_\alpha = E \left[ L \mid L > \mathrm{VaR}_\alpha \right] = \mu + \sigma_p \, E \left[ Z \mid Z > z_\alpha \right]
$$

What remains is the average of $Z$ in its top tail. An average over part of a distribution is the integral of $x \phi(x)$ over that part, divided by its probability, here $1 - \alpha$:

$$
E \left[ Z \mid Z > z_\alpha \right] = \frac{1}{1 - \alpha} \int_{z_\alpha}^{\infty} x \, \phi(x) \, dx
$$

The standard normal density is $\phi(x) = e^{-x^2/2} / \sqrt{2\pi}$. Its derivative is $\phi'(x) = -x \, \phi(x)$, which means $x \phi(x)$ is the derivative of $-\phi(x)$. The integral is therefore

$$
\int_{z_\alpha}^{\infty} x \, \phi(x) \, dx = \left[ -\phi(x) \right]_{z_\alpha}^{\infty} = 0 - \left( -\phi(z_\alpha) \right) = \phi(z_\alpha)
$$

since $\phi(x)$ goes to 0 as $x$ grows. Putting the pieces together:

$$
\mathrm{ES}_\alpha = \mu + \frac{\phi(z_\alpha)}{1 - \alpha} \, \sigma_p
$$

For $\alpha = 99\%$, $\phi(2.33) = 0.0267$, and dividing by $1 - \alpha = 0.01$ gives 2.67. The ES is the average loss plus 2.67 standard deviations, a little beyond the VaR at 2.33.

### 6.3 Results with the normal distribution

From Section 3.2, the average daily loss is $\mu = -\$326$ (the portfolio gains on average) and the standard deviation is $\sigma_p = \$5{,}486$.

| | Normal | Historical (Section 5.1) |
|---|---|---|
| 99% VaR | $12,437 | $14,390 |
| 99% ES | $14,296 | $19,983 |
| Days with a loss above the VaR | 78 | 43 |

The normal VaR is crossed on 78 days, nearly twice the 43 that 1% of the days would give. The ES is about $5,700 lower than the historical one. The formulas are exact for a normal distribution; the problem is the assumption itself. Section 3.4 showed that the daily losses have fat tails, and a normal distribution does not.

### 6.4 VaR and ES under a Student-t distribution

Section 3.4 showed that the daily losses have fat tails. The Student-t distribution keeps the bell shape of the normal but puts more weight in the tails, which makes it a natural next step.

**The distribution.** A standard t variable with $\nu$ degrees of freedom has density

$$
f_\nu(x) = c_\nu \left( 1 + \frac{x^2}{\nu} \right)^{-\frac{\nu+1}{2}}
$$

where $c_\nu$ is a constant that makes the total probability equal to 1. Far from the centre, the density falls like a power of $x$:

$$
f_\nu(x) \approx c \, |x|^{-(\nu+1)}
$$

The normal density falls like $e^{-x^2/2}$, which is much faster. A power falls slowly, so extreme values stay far more likely. This is what fat tails mean mathematically. The number $\nu$ controls how fat they are: the smaller $\nu$, the slower the fall. As $\nu$ grows, the t becomes the standard normal.

As with the normal, the loss is written as a centre plus a scale times a standard variable:

$$
L = m + s \, T, \qquad T \sim t_\nu
$$

Here $s$ is a scale, not the standard deviation. The variance of $T$ is $\nu / (\nu - 2)$ for $\nu > 2$, so the standard deviation of the loss is

$$
\sigma = s \sqrt{\frac{\nu}{\nu - 2}}
$$

which is larger than $s$. With few degrees of freedom the difference is large.

**Fitting the parameters.** The three parameters $m$, $s$ and $\nu$ are chosen by maximum likelihood: the values that make the observed losses most probable.

The quantity $(L_t - m)/s$ is like a z-score: how far a loss is from the centre, in units of $s$. The density of each loss is

$$
\frac{1}{s} \, f_\nu \left( \frac{L_t - m}{s} \right)
$$

where the $1/s$ keeps the total probability equal to 1. If the days are independent, the density of all $N$ losses together is the product of the densities of each day. A product of thousands of small numbers is awkward to work with, so its logarithm is used instead. The logarithm turns the product into a sum, and it is largest for the same parameters. This sum is the log-likelihood:

$$
\ell(m, s, \nu) = \sum_{t=1}^{N} \ln \left[ \frac{1}{s} \, f_\nu \left( \frac{L_t - m}{s} \right) \right]
$$

The parameters are the values of $m$, $s$ and $\nu$ that make $\ell$ as large as possible. There is no formula for the maximum, so it is found numerically.

**Are the days independent?** Only in part. To check, each day's profit and loss $x_t$ is compared with the day before, over all 4,252 days, using the correlation

$$
\rho = \frac{\sum_{t} \left( x_t - \bar x \right)\left( x_{t-1} - \bar x \right)}{\sqrt{\sum_t \left( x_t - \bar x \right)^2} \; \sqrt{\sum_t \left( x_{t-1} - \bar x \right)^2}}
$$

where $\bar x$ is the average.

For the profit and loss itself, $\rho = -0.02$. A correlation runs from −1 to 1, and a value this close to 0 means there is no link: a gain today says nothing about whether tomorrow brings a gain or a loss.

For the squared profit and loss, which measures the size of a move whatever its direction, $\rho = 0.17$. The link is weak: today's move explains only about 3% ($0.17^2$) of the variation in the size of tomorrow's move. Over 4,252 days, however, it is far beyond chance: a large move today makes a large move tomorrow somewhat more likely. Repeated day after day, this keeps turbulent periods going for weeks, as Section 3.3 showed.

The fitted distribution, by contrast, is the same for every day: it gives one VaR, whether the market is calm or in a crisis. Since the risk on a given day depends on the days just before it, a single fitted distribution misses part of the picture. Section 7 lets the volatility change from day to day.

**VaR.** The argument is the same as for the normal. A loss above the VaR is the same as $T$ above $(\mathrm{VaR}_\alpha - m)/s$, which must happen with probability $1 - \alpha$. Writing $t_{\nu,\alpha}$ for the point that $T$ exceeds with probability $1 - \alpha$,

$$
\mathrm{VaR}_\alpha = m + t_{\nu,\alpha} \, s
$$

For the normal this point was 2.33. For the t it depends on $\nu$ and has no simple formula, so it is computed numerically from the t distribution. With few degrees of freedom it is larger than 2.33, because more of the probability lies far out.

**ES.** As for the normal, the ES is the centre plus the scale times the average of $T$ in its top tail:

$$
\mathrm{ES}_\alpha = m + s \, E \left[ T \mid T > t_{\nu,\alpha} \right] = m + \frac{s}{1 - \alpha} \int_{t_{\nu,\alpha}}^{\infty} x \, f_\nu(x) \, dx
$$

For the normal, the integral was easy because $x \phi(x)$ is the derivative of $-\phi(x)$. The t distribution needs a function whose derivative is $-x f_\nu(x)$. Take

$$
g(x) = (\nu + x^2) \, f_\nu(x)
$$

and differentiate it with the product rule:

$$
g'(x) = 2x \, f_\nu(x) + (\nu + x^2) \, f_\nu'(x)
$$

Differentiating the density gives

$$
f_\nu'(x) = -\frac{(\nu + 1) \, x}{\nu + x^2} \, f_\nu(x)
$$

which makes the second term $-(\nu+1) \, x \, f_\nu(x)$, and

$$
g'(x) = 2x \, f_\nu(x) - (\nu + 1) \, x \, f_\nu(x) = -(\nu - 1) \, x \, f_\nu(x)
$$

Dividing by $\nu - 1$, the function $\frac{\nu + x^2}{\nu - 1} f_\nu(x)$ has derivative $-x f_\nu(x)$. The integral is therefore

$$
\int_{t_{\nu,\alpha}}^{\infty} x \, f_\nu(x) \, dx = \left[ -\frac{\nu + x^2}{\nu - 1} f_\nu(x) \right]_{t_{\nu,\alpha}}^{\infty} = \frac{\nu + t_{\nu,\alpha}^2}{\nu - 1} \, f_\nu(t_{\nu,\alpha})
$$

since $(\nu + x^2) f_\nu(x)$ goes to 0 as $x$ grows when $\nu > 1$. Putting the pieces together:

$$
\mathrm{ES}_\alpha = m + s \, \frac{f_\nu(t_{\nu,\alpha})}{1 - \alpha} \cdot \frac{\nu + t_{\nu,\alpha}^2}{\nu - 1}
$$

This is the normal ES with one extra factor, $(\nu + t_{\nu,\alpha}^2)/(\nu - 1)$. It is always larger than 1, which makes the ES larger. As $\nu$ grows, the factor goes to 1, $f_\nu$ becomes $\phi$ and $t_{\nu,\alpha}$ becomes $z_\alpha$, which gives back the normal formula of Section 6.2. The ES only exists for $\nu > 1$: with fewer degrees of freedom the tails are so fat that the average loss beyond the VaR is infinite.

### 6.5 Results

The fitted Student-t has $\nu = 4.0$ degrees of freedom, which means much fatter tails than the normal. 

| | Historical (Section 5.1) | Normal | Student-t |
|---|---|---|---|
| 99% VaR | $14,390 | $12,437 | $14,158 |
| 99% ES | $19,983 | $14,296 | $19,909 |
| Days with a loss above the VaR | 43 | 78 | 46 |

The Student-t brings the VaR and ES close to the historical values, and its VaR is crossed on 46 days, close to the 43 that 1% of the days would give. One extra parameter, which sets how fat the tails are, is enough to fix most of what the normal gets wrong.

All three are fitted to the same 4,252 days they are compared on, so this only shows that the t describes the past losses well. Whether it predicts losses it has not seen is tested in Section 8, where each method only uses the days before.


## 7. Monte Carlo VaR

## 8. Backtesting

## 9. Stress tests

## 10. Choosing the weights

## 11. Limitations

## 12. References