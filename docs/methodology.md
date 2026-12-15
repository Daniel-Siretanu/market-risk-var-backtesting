# Methodology

Project: Market risk of a multi-asset portfolio, measured with Value at Risk and Expected Shortfall

Author: Daniel Siretanu

This document explains how the risk measures are built and tested.

---

## 1. What this project does

A company or investor that holds a portfolio of stocks, bonds, gold and currencies needs to know how much it could lose on a bad day. The usual answer is two numbers. Value at Risk (VaR) is a loss that is exceeded on only 1 day in 100. Expected Shortfall (ES) is the average loss on those worst days.

This project estimates both numbers for a multi-asset portfolio in three ways: from history, from a formula, and from simulation. It then tests each estimate on nearly 17 years of real market data, to see how often it was wrong and when. Most failures happen in a crisis, which is exactly when the estimate matters most.

### 1.1 How the work is organised

| Notebook | What it does | Section |
|---|---|---|
| [1_data](../notebooks/1_data.ipynb) | downloads and checks the prices | 2 |
| [2_returns](../notebooks/2_returns.ipynb) | turns prices into daily profit and loss, and checks how risk changes over time and how heavy the tails are | 3 |
| [3_historical](../notebooks/3_historical.ipynb) | VaR and ES from history | 4, 5 |
| [4_parametric](../notebooks/4_parametric.ipynb) | VaR and ES from a formula | 6 |
| [5_monte_carlo](../notebooks/5_monte_carlo.ipynb) | VaR and ES from simulation, and a model where volatility changes | 7 |
| [6_backtest](../notebooks/6_backtest.ipynb) | tests each method on past data | 8 |
| 7_stress | losses in past crises | 9 |
| 8_weights | compares different portfolio mixes | 10 |

---

## 2. The portfolio and the data

Section 2 is done in [1_data](../notebooks/1_data.ipynb).

### 2.1 The portfolio

The investor holds \$1 million, split across four assets. Each covers a different kind of market risk.

| Asset | Ticker | Risk | Share | Amount |
|---|---|---|---|---|
| US stocks | SPY | equity | 40% | \$400,000 |
| US long-term Treasuries | TLT | interest rates | 30% | \$300,000 |
| Gold | GLD | commodity | 20% | \$200,000 |
| Euro | FXE | currency | 10% | \$100,000 |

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
| Average | \$326 |
| Standard deviation | \$5,486 |
| Worst day | −\$45,159 (12 March 2020) |
| Best day | +\$51,023 (9 April 2025) |

Four of the five worst days fall in March 2020. Added up, the daily gains come to about \$1.4 million since 2010. The largest fall was in 2022, when stocks and bonds dropped together.

### 3.3 Risk changes over time

The standard deviation over the last $n = 21$ trading days, about one month, shows how large the daily moves were at each point in time:

$$
\sigma_t = \sqrt{\frac{1}{n-1} \sum_{s=t-n+1}^{t} \left( \mathrm{P\&L}_s - \overline{\mathrm{P\&L}}_t \right)^2}
$$

where $\overline{\mathrm{P\&L}}_t$ is the average over the same days. The sum is divided by $n - 1$ rather than $n$ to correct a small bias: the average comes from the same days, so the differences from it are slightly too small.

The typical daily move ranges from about \$2,000 in calm months to \$23,000 in March 2020. Turbulent days come in groups: periods of high volatility last for weeks or months, rising quickly and falling slowly. This is called volatility clustering.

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
| 99% VaR | \$14,390 |
| 99% ES | \$19,983 |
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
| ES just before March 2020 | about \$13,000 | about \$7,500 |
| ES after March 2020 | about \$33,000 | about \$39,500 |
| How long the jump lasts | two years | one year |

Both versions show the same pattern. The ES was low just before March 2020, after two calm years, and only rose once the crash was in the window. It then stayed high for exactly as long as the window, and dropped suddenly when the crash left it, whatever the market was doing. With 250 days the reaction is stronger and shorter, and the ES falls lower in calm periods, so more losses end up above it.

The 500-day VaR and ES are kept for the backtest in Section 8.

### 5.3 Strengths and weaknesses

Historical simulation is simple, needs no assumption about the distribution, and keeps the real fat tails and the real links between the assets. Its weakness is timing: it only reacts to a crash once the crash is in its window, and it drops the crash again when the window moves past it.

---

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

This is the standard deviation of the profit and loss, computed from its parts. Since each day's profit and loss is built from the returns with the same weights, it must agree exactly with the standard deviation computed directly in Section 3.2. Both give \$5,486.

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
| 99% VaR | \$12,437 | \$14,390 |
| 99% ES | \$14,296 | \$19,983 |
| Days with a loss above the VaR | 78 | 43 |

The normal VaR is crossed on 78 days, nearly twice the 43 that 1% of the days would give. The ES is about \$5,700 lower than the historical one. The formulas are exact for a normal distribution; the problem is the assumption itself. Section 3.4 showed that the daily losses have fat tails, and a normal distribution does not.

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

Here $s$ is a scale, not the standard deviation. For $\nu > 2$, the variance of $T$ is

$$
\mathrm{Var}(T) = \frac{\nu}{\nu - 2}
$$

so the standard deviation of the loss is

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

For the squared profit and loss, which measures the size of a move whatever its direction, $\rho = 0.17$. The link is weak: today's move explains only about

$$
\rho^2 = 0.17^2 \approx 3\%
$$

of the variation in the size of tomorrow's move. Over 4,252 days, however, it is far beyond chance: a large move today makes a large move tomorrow somewhat more likely. Repeated day after day, this keeps turbulent periods going for weeks, as Section 3.3 showed.

The fitted distribution, by contrast, is the same for every day: it gives one VaR, whether the market is calm or in a crisis. Since the risk on a given day depends on the days just before it, a single fitted distribution misses part of the picture. Section 7 lets the volatility change from day to day.

**VaR.** The argument is the same as for the normal. Since $L = m + s \, T$, a loss above the VaR is the same as $T$ above $(\mathrm{VaR}_\alpha - m)/s$, and this must happen with probability $1 - \alpha$:

$$
P(L > \mathrm{VaR}_\alpha) = P \left( T > \frac{\mathrm{VaR}_\alpha - m}{s} \right) = 1 - \alpha
$$

The number on the right of $T >$ is therefore the point $t_{\nu,\alpha}$ that the standard t exceeds with probability $1 - \alpha$. Writing $F_\nu$ for the cumulative distribution of the standard t, the probability of being below a given value,

$$
P(T > t_{\nu,\alpha}) = 1 - F_\nu(t_{\nu,\alpha}) = 1 - \alpha \quad \Longrightarrow \quad t_{\nu,\alpha} = F_\nu^{-1}(\alpha)
$$

As for the normal, only large losses matter, so all of the $1 - \alpha$ lies in one tail: for $\alpha = 99\%$, the top 1% of the t. Solving for the VaR:

$$
\mathrm{VaR}_\alpha = m + t_{\nu,\alpha} \, s
$$

For the normal this point was 2.33. For the t it depends on $\nu$ and has no simple formula, so it is computed numerically from the t distribution. With few degrees of freedom it is larger than 2.33: the same 1% of probability lies further out, because the tails are fatter.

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

The fitted Student-t has $\nu = 4.0$ degrees of freedom, which means much fatter tails than the normal. Its 99% point is 3.75: for the standard t with 4 degrees of freedom, 1% of the probability lies above 3.75. This is in units of the scale $s$, which for $\nu = 4$ is the standard deviation divided by $\sqrt{2}$. In standard deviations, the t's VaR lies

$$
\frac{3.75}{\sqrt{2}} \approx 2.65
$$

above the centre, against 2.33 for the normal: the fat tails push it further out.

| | Historical (Section 5.1) | Normal | Student-t |
|---|---|---|---|
| 99% VaR | \$14,390 | \$12,437 | \$14,158 |
| 99% ES | \$19,983 | \$14,296 | \$19,909 |
| Days with a loss above the VaR | 43 | 78 | 46 |

The Student-t brings the VaR and ES close to the historical values, and its VaR is crossed on 46 days, close to the 43 that 1% of the days would give. One extra parameter, which sets how fat the tails are, is enough to fix most of what the normal gets wrong.

All three are fitted to the same 4,252 days they are compared on, so this only shows that the t describes the past losses well. Whether it predicts losses it has not seen is tested in Section 8, where each method only uses the days before.

---

## 7. Monte Carlo VaR

Section 7 is done in [5_monte_carlo](../notebooks/5_monte_carlo.ipynb).

Monte Carlo simulation invents many possible next days from a model and reads the VaR and ES off the simulated losses, just as historical simulation does with the real ones. Any model that can be simulated works, even one with no formula for the VaR. We first check the method on the normal model of Section 6, where the answer is known, and then use a model where volatility changes from day to day.

### 7.1 Simulating from the normal model

We draw the daily returns of the four assets together from a multivariate normal distribution, using their average returns $\bar r$ and the covariance matrix $\Sigma$ of Section 6.1. Each simulated day is a possible next day: not a copy of a real day, but a new one with the same variances and covariances as the data.

**How the draws are made.** A computer can easily draw independent standard normal numbers. The task is to turn them into four returns with covariance matrix $\Sigma$. Write the covariance matrix as

$$
\Sigma = A A^\top
$$

for a $4 \times 4$ matrix $A$. This is always possible because the covariance matrix is positive semi-definite. Draw a vector $z$ of four independent standard normal numbers, and set

$$
r = \bar r + A z
$$

The entries of $z$ are independent with variance 1, so their covariance matrix is the identity $I$, and

$$
\mathrm{Cov}(r) = A \, \mathrm{Cov}(z) \, A^\top = A \, I \, A^\top = \Sigma
$$

The simulated returns therefore have exactly the covariance matrix of the data.

**From returns to VaR.** Each simulated day $k$ gives a loss

$$
L^{(k)} = -V \, w^\top r^{(k)}
$$

With $K$ simulated days, the VaR is the 99% quantile of the simulated losses, and the ES is the average of those above it, as in Section 5.1. With $K = 100{,}000$ draws:

| | Monte Carlo | Exact normal (Section 6.3) |
|---|---|---|
| 99% VaR | \$12,537 | \$12,437 |
| 99% ES | \$14,393 | \$14,296 |

The simulation reproduces the exact values to within about \$100, which is the size of error expected from 100,000 draws (Section 7.2). This checks that the method works.

### 7.2 Simulation error

A simulation is an estimate: another set of random draws gives a slightly different VaR. To see how much, the simulation is repeated 20 times for each number of draws $K$, and the spread of the 20 VaRs is measured.

| Draws $K$ | Average VaR | Spread over 20 runs |
|---|---|---|
| 1,000 | \$12,522 | \$679 |
| 10,000 | \$12,387 | \$174 |
| 100,000 | \$12,432 | \$79 |

The average stays close to the formula's \$12,437 for every $K$, while the spread shrinks as $K$ grows: ten times more draws make it about three times smaller, since the error falls like $1/\sqrt{K}$. With 100,000 draws the simulation error is small next to the differences between the methods, which are thousands of dollars.

### 7.3 A model where volatility changes: GARCH

Section 3.3 showed that large moves come in groups. The models so far give every day the same volatility. A GARCH(1,1) model with Student-t shocks (Engle, 1982; Bollerslev, 1986 and 1987) lets the volatility change from day to day, depending on what happened recently.

**The model.** The portfolio's daily return, in percent, is its average plus a shock $\varepsilon_t$:

$$
r_t = \mu + \varepsilon_t, \qquad \varepsilon_t = \sigma_t \, \eta_t
$$

$\mu$ is one number, the same for every day. The shock $\varepsilon_t$ is the day's volatility $\sigma_t$ times a standardised shock $\eta_t$, drawn independently each day from a Student-t with $\nu$ degrees of freedom, scaled to have variance 1:

$$
\eta_t = \sqrt{\frac{\nu - 2}{\nu}} \; T_t, \qquad T_t \sim t_\nu
$$

The volatility is updated each day from the day before:

$$
\sigma_t^2 = \omega + a \, \varepsilon_{t-1}^2 + b \, \sigma_{t-1}^2
$$

A large shock yesterday raises today's volatility through $a$, and $b$ carries it forward, which makes it fade slowly. At the end of each day, the update already gives the next day's volatility.

**What the model implies.** In calm times the variance returns to a long-run level

$$
\bar\sigma^2 = \frac{\omega}{1 - a - b}
$$

which requires $a + b < 1$. After a shock, the expected variance moves back towards this level, with the gap shrinking by the factor $a + b$ each day:

$$
E_t[\sigma_{t+h}^2] - \bar\sigma^2 = (a + b)^{h-1} \left( \sigma_{t+1}^2 - \bar\sigma^2 \right)
$$

where $E_t$ is the average given everything known at the end of day $t$. The gap halves after

$$
h_{1/2} = \frac{\ln 0.5}{\ln (a + b)}
$$

days. The closer $a + b$ is to 1, the longer a burst of volatility lasts.

**Fitting by maximum likelihood.** The parameters $\mu$, $\omega$, $a$, $b$ and $\nu$ are chosen to make the observed returns as probable as possible, as in Section 6.4. The difference is that each day now has its own volatility.

*Step 1: the volatilities.* For a given set of parameters, the volatility of every day is computed from the returns, one day at a time:

$$
\sigma_t^2 = \omega + a \, (r_{t-1} - \mu)^2 + b \, \sigma_{t-1}^2
$$

The first day, $t = 1$, needs the shock and variance of the day before the data starts, $\varepsilon_0^2$ and $\sigma_0^2$. Both are set to a starting variance $s^2$: a weighted average of the squared shocks of the first 75 days, with weights falling by a factor 0.94 a day so that the earliest days count most,

$$
s^2 = \frac{\sum_{j=1}^{75} 0.94^{\,j-1} \, (r_j - \mu)^2}{\sum_{j=1}^{75} 0.94^{\,j-1}}
$$

which gives

$$
\sigma_1^2 = \omega + a \, s^2 + b \, s^2 = \omega + (a + b) \, s^2
$$

From the second day on, the update uses only the data. The effect of the starting value fades like any shock, by the factor $a + b$ each day, and has disappeared long before the end of the data.

*Step 2: the density of each day.* Given the past, the z-score $(r_t - \mu)/\sigma_t$ is a draw of the standardised shock $\eta_t$. The scaled t distribution has density

$$
g_\nu(x) = \sqrt{\frac{\nu}{\nu - 2}} \; f_\nu \left( x \sqrt{\frac{\nu}{\nu - 2}} \right)
$$

where $f_\nu$ is the standard t density of Section 6.4. As there, the density of the return is the density of its z-score divided by the scale:

$$
\frac{1}{\sigma_t} \, g_\nu \left( \frac{r_t - \mu}{\sigma_t} \right)
$$

*Step 3: the log-likelihood.* The returns are not independent, since each volatility depends on the days before, but the standardised shocks $\eta_t$ are. The density of all $N$ returns is therefore the product of the daily densities, each taken given the days before it. Taking the logarithm:

$$
\ell(\mu, \omega, a, b, \nu) = \sum_{t=1}^{N} \left[ \ln g_\nu \left( \frac{r_t - \mu}{\sigma_t} \right) - \ln \sigma_t \right]
$$

The two terms pull in opposite directions. The first rewards volatilities large enough for each day's move to look ordinary; the second penalises volatilities larger than needed. The best parameters balance the two: high volatility on turbulent days, low on calm ones.

*Step 4: the maximum.* There is no formula for the maximum, so it is found numerically. Starting from a first guess, the parameters are changed step by step in the direction that raises $\ell$, with all the volatilities recomputed each time, until no change improves it. The search keeps $\omega > 0$, $a \ge 0$, $b \ge 0$ and $a + b < 1$. The `arch` library does this in one call.

**Results.**

| Parameter | Value |
|---|---|
| $\mu$ | 0.048% |
| $\omega$ | 0.004 |
| $a$ | 0.070 |
| $b$ | 0.918 |
| $a + b$ | 0.988 |
| $\nu$ | 6.6 |

*How long a shock lasts.* With $a + b = 0.988$, the gap to the long-run level shrinks by 1.2% a day and halves after

$$
h_{1/2} = \frac{\ln 0.5}{\ln 0.988} \approx 57
$$

trading days, roughly three months. This matches the turbulent periods of Section 3.3, which last for weeks or months. For the VaR, it means that after a crash the risk estimate comes down gradually, instead of all at once as in historical simulation.

*The normal level.* The long-run volatility is

$$
\bar\sigma = \sqrt{\frac{0.004}{0.012}} \approx 0.58\% \text{ a day}
$$

about \$5,800, close to the standard deviation of \$5,486 in Section 3.2: the model's average level of risk agrees with the data. On a day at this volatility, the return is

$$
r = \mu + \bar\sigma \, \eta
$$

a Student-t with $\nu$ degrees of freedom, centred at $\mu$ with standard deviation $\bar\sigma$. This is where the risk settles when markets are quiet; Section 7.4 gives its VaR. It describes a single day at that volatility, not all days pooled together, which mix calm and turbulent periods and have fatter tails.

*The tails.* The degrees of freedom rise from 4.0 in Section 6 to 6.6. A larger $\nu$ means thinner tails, closer to the normal. Once volatility is allowed to change, the standardised shocks are less extreme, because part of the fat tails came from mixing calm and turbulent days.

*Over time.* The daily volatility $\sigma_t$ follows the rolling 21-day standard deviation of Section 3.3 closely. It stays slightly higher in calm periods, peaks at about \$20,000 in March 2020, and at the end of the data is rising sharply, to about \$11,000, nearly twice its long-run level $\bar\sigma$.

The parameters are fitted on all days, so the volatility series above describes the past rather than testing prediction. The fair test is in Section 8, where the model is refitted each day using only the days before.

### 7.4 VaR and ES for the next day

Let $T$ be the last day in the data, 30 November 2026. The update gives the volatility of the next trading day from that day's shock and volatility:

$$
\sigma_{T+1}^2 = \omega + a \, \varepsilon_T^2 + b \, \sigma_T^2
$$

The volatility $\sigma_{T+1}$ is known from the data up to day $T$; only the standardised shock is random. The next day's return is simulated $K = 100{,}000$ times, each draw using the same $\sigma_{T+1}$ and a new standardised shock $\eta_{T+1}$ from the fitted Student-t:

$$
r_{T+1} = \mu + \sigma_{T+1} \, \eta_{T+1}
$$

The VaR and ES are read off the simulated losses, as in Section 7.1.

| | 99% VaR | 99% ES |
|---|---|---|
| Historical (all days) | \$14,390 | \$19,983 |
| Normal | \$12,437 | \$14,296 |
| Student-t | \$14,158 | \$19,909 |
| GARCH (next day) | \$23,851 | \$30,469 |

The volatility for the next day is 0.97%, or \$9,657, against \$5,486 for an average day over the whole history. The GARCH VaR is therefore \$23,851, about two-thirds higher than the historical \$14,390, and the ES is \$30,469. The difference does not come from a different shape of the tails, but from the current level of risk: markets have been turbulent in the weeks before the end of the data, and GARCH carries this into the next day.

**A calm day for comparison.** For one day ahead the VaR also has a formula. The loss is

$$
L = -V r = V \left( -\mu - \sigma \eta \right)
$$

It exceeds a level $x$ with probability

$$
P(L > x) = P \left( -\eta > \frac{x/V + \mu}{\sigma} \right) = 1 - \alpha
$$

Since the scaled t is symmetric, $-\eta$ has the same distribution as $\eta$, and $(x/V + \mu)/\sigma$ is the point $q$ that $\eta$ exceeds with probability $1 - \alpha$. Since $\eta = \sqrt{(\nu-2)/\nu} \; T$,

$$
P(\eta > q) = P \left( T > q \sqrt{\frac{\nu}{\nu - 2}} \right) = 1 - \alpha \quad \Longrightarrow \quad q = \sqrt{\frac{\nu - 2}{\nu}} \; t_{\nu,\alpha}
$$

Solving for $x$ gives:

$$
\mathrm{VaR} = V \left( -\mu + \sigma \, q \right), \qquad q = \sqrt{\frac{\nu - 2}{\nu}} \; t_{\nu,\alpha}
$$

where $q$ is the 99% point of the scaled t. With $\sigma = \sigma_{T+1} = 0.97\%$, the GARCH volatility for the next day, the formula gives

$$
\mathrm{VaR} = V \left( -\mu + \sigma_{T+1} \, q \right) \approx \$24{,}109
$$

the same as the simulation's \$23,851 up to simulation error. With the long-run volatility $\sigma = \bar\sigma$ of Section 7.3, it gives the VaR of a calm day:

$$
\mathrm{VaR}_{\text{calm}} = V \left( -\mu + \bar\sigma \, q \right) = \$14{,}180
$$

close to the historical \$14,390 and the Student-t \$14,158. The extra \$9,700 in the next-day VaR therefore comes entirely from the turbulence at the end of the data.

The other methods give the VaR of an average day over the whole history. GARCH gives it for the next day, given how turbulent the market is at the end of the data. Section 8 tests how each method does day by day.

---

## 8. Backtesting

Section 8 is done in [6_backtest](../notebooks/6_backtest.ipynb).

Sections 5 to 7 give VaR estimates, but they do not say whether the estimates are right. Backtesting checks this on past data: each day, the VaR is computed from the days before only, and then compared with the loss that followed.

### 8.1 Breaches

On each day $t$, the VaR forecast $\mathrm{VaR}_t$ uses only the losses up to day $t-1$. A breach occurs when the loss of day $t$ exceeds it:

$$
I_t = \begin{cases} 1 & \text{if } L_t > \mathrm{VaR}_t \\ 0 & \text{otherwise} \end{cases}
$$

If the VaR is correct, then by the definition in Section 4, on every day

$$
P(I_t = 1) = 1 - \alpha = 1\%
$$

whatever happened before. A good VaR therefore has two properties: breaches happen on about 1% of days, and they are spread out in time rather than grouped together. A VaR that is breached too often understates the risk. A VaR whose breaches come in groups reacts too slowly when the market becomes turbulent.

### 8.2 The four forecasts

Each method is run in the same way, with a window of $n = 500$ days, as in Section 5.2. The first forecast is on 28 December 2011, which leaves $N = 3{,}752$ days, up to 30 November 2026.

**Historical.** The rolling 99% quantile of the previous 500 losses, from Section 5.2 and [3_historical](../notebooks/3_historical.ipynb).

**Normal.** The formula of Section 6.2, with the mean and standard deviation of the previous 500 losses:

$$
\mathrm{VaR}_t = \hat\mu_t + z_\alpha \, \hat\sigma_t
$$

**Student-t.** Each day, the t of Section 6.4 is fitted by maximum likelihood to the previous 500 losses, which gives new $m_t$, $s_t$ and $\nu_t$:

$$
\mathrm{VaR}_t = m_t + s_t \, t_{\nu_t, \alpha}
$$

The fitted $\nu_t$ changes over time, with a median of 5.7 and a range from 2.5 to 19.0.

**GARCH.** The model of Section 7.3 is fitted to the previous 500 returns. Fitting it every day is slow, so the parameters are refitted every 20 trading days, about once a month. Between refits the parameters are held fixed, but the volatility is still updated every day with the latest shock:

$$
\sigma_t^2 = \omega + a \, \varepsilon_{t-1}^2 + b \, \sigma_{t-1}^2
$$

The VaR is the formula of Section 7.4 with this volatility:

$$
\mathrm{VaR}_t = \frac{V}{100} \left( -\mu + \sigma_t \, q \right), \qquad q = \sqrt{\frac{\nu - 2}{\nu}} \; t_{\nu,\alpha}
$$

where the division by 100 is needed because the returns are in percent. The monthly refit is an approximation. The parameters change little within a month, while the volatility, which drives the VaR, is still updated daily.

### 8.3 How many breaches to expect

If the VaR is correct and the breaches are independent, each $I_t$ is a Bernoulli variable with $p = 1 - \alpha$:

$$
E[I_t] = p, \qquad \mathrm{Var}(I_t) = E[I_t^2] - E[I_t]^2 = p - p^2 = p(1 - p)
$$

since $I_t^2 = I_t$. The number of breaches $X = \sum_t I_t$ is a sum of $N$ independent Bernoulli variables, so it follows a binomial distribution, with

$$
E[X] = N p, \qquad \mathrm{Var}(X) = N p (1 - p)
$$

With $N = 3{,}752$ and $p = 1\%$:

$$
E[X] = 37.5, \qquad \sqrt{\mathrm{Var}(X)} = \sqrt{3{,}752 \times 0.01 \times 0.99} \approx 6.1
$$

A correct VaR is breached about 37.5 times, or about 2.5 times a year, and counts within roughly 6 of this are normal. Section 8.5 turns this into a formal test.

### 8.4 Results

| | Historical | Normal | Student-t | GARCH |
|---|---|---|---|---|
| Breaches (expected 37.5) | 39 | 65 | 48 | 64 |
| Breach rate | 1.04% | 1.73% | 1.28% | 1.71% |
| Distance from 37.5, in standard deviations | 0.2 | 4.5 | 1.7 | 4.3 |
| Average 99% VaR | \$13,506 | \$11,937 | \$13,202 | \$12,332 |

The historical VaR is breached almost exactly as often as it should be. The Student-t is close, with about ten breaches too many. The normal is breached 65 times, more than four standard deviations above 37.5: its thin tails give a VaR that is too low, as in Section 6.3.

All four methods have too many breaches in 2020. The losses of March 2020 came after two calm years, so every forecast was low when the crash began.

The GARCH VaR is breached 64 times, as often as the normal. This is unexpected, since GARCH was built to react to turbulence. The breaches per year show the reason: GARCH also has breaches in calm years such as 2014, 2021 and 2024. As Section 7.3 showed, its volatility returns to the long-run level with a half-life of about two months. After a turbulent period the GARCH VaR falls quickly, and a sudden loss in a calm period then exceeds it. Its average VaR, \$12,332, is lower than the historical \$13,506. A symmetric t for the standardised shock may also put too little weight in the far tail at 99%; this is discussed in Section 11.

### 8.5 Kupiec test

Section 8.3 showed that even a correct VaR is not breached exactly 37.5 times. The Kupiec proportion-of-failures test (Kupiec, 1995) decides whether the observed number of breaches is too far from 37.5 to be explained by chance.

**The likelihood.** If the breaches are independent with probability $p$, the probability of a given sequence $I_1, \dots, I_N$ with $x$ breaches is

$$
\mathcal{L}(p) = p^{x} (1 - p)^{N - x}
$$

and its logarithm is

$$
\ln \mathcal{L}(p) = x \ln p + (N - x) \ln (1 - p)
$$

**The best-fitting rate.** Setting the derivative to zero,

$$
\frac{d \ln \mathcal{L}}{dp} = \frac{x}{p} - \frac{N - x}{1 - p} = 0
$$

gives the maximum likelihood estimate

$$
\hat p = \frac{x}{N}
$$

the observed breach rate.

**The test.** The null hypothesis is that the VaR is correct, $p = 1 - \alpha = 1\%$. The test compares the likelihood under this rate with the largest likelihood possible, at $\hat p$:

$$
\mathrm{LR}_{\text{POF}} = -2 \ln \frac{\mathcal{L}(p)}{\mathcal{L}(\hat p)} = 2 \left[ x \ln \frac{\hat p}{p} + (N - x) \ln \frac{1 - \hat p}{1 - p} \right]
$$

Since $\hat p$ maximises the likelihood, $\mathcal{L}(\hat p) \geq \mathcal{L}(p)$ and $\mathrm{LR}_{\text{POF}} \geq 0$. It is zero when $x = Np$ exactly, and grows as $x$ moves away from $Np$ in either direction. A VaR is therefore rejected for too many breaches, and also for too few, which would mean it overstates the risk.

By Wilks' theorem, if the null hypothesis holds and $N$ is large, $\mathrm{LR}_{\text{POF}}$ follows approximately a $\chi^2$ distribution with 1 degree of freedom, one for the single restriction $p = 1\%$. The p-value is

$$
\text{p-value} = P \left( \chi^2_1 > \mathrm{LR}_{\text{POF}} \right)
$$

and the VaR fails at the 5% level when it is below 0.05, which is the same as

$$
\mathrm{LR}_{\text{POF}} > 3.84 = 1.96^2
$$

**Results.** With $N = 3{,}752$:

| | Breaches | Rate | $\mathrm{LR}_{\text{POF}}$ | p-value | Result |
|---|---|---|---|---|---|
| Historical | 39 | 1.04% | 0.06 | 0.81 | pass |
| Normal | 65 | 1.73% | 16.68 | below 0.001 | fail |
| Student-t | 48 | 1.28% | 2.72 | 0.10 | pass |
| GARCH | 64 | 1.71% | 15.58 | below 0.001 | fail |

The historical VaR passes easily. The Student-t passes, but only just. The normal and GARCH VaR fail: 65 and 64 breaches are too many to be explained by chance, so both understate the risk.

The Kupiec test only counts breaches. It does not look at when they happen, so a VaR with the right number of breaches, all in one crisis, would still pass. Section 8.6 tests this.

### 8.6 Christoffersen test

The Kupiec test only counts breaches. A VaR that reacts too slowly to turbulence can have the right number of breaches overall, but bunch them together in a crisis. The Christoffersen test (Christoffersen, 1998) checks whether breaches are independent: if the VaR is correct, a breach today should be no more likely after a breach yesterday than after a normal day.

**Counting transitions.** Each pair of consecutive days is classified by what happened on them. Let $n_{ij}$ be the number of days in state $j$ that followed a day in state $i$, where 1 is a breach and 0 is not:

| | Next day: no breach | Next day: breach |
|---|---|---|
| **Today: no breach** | $n_{00}$ | $n_{01}$ |
| **Today: breach** | $n_{10}$ | $n_{11}$ |

**The likelihood.** Allow the breach probability to depend on the day before: $p_{01}$ after a normal day and $p_{11}$ after a breach. Each day contributes one factor, its probability given the day before, and the likelihood of the whole sequence is

$$
\mathcal{L}(p_{01}, p_{11}) = (1 - p_{01})^{n_{00}} \, p_{01}^{n_{01}} \, (1 - p_{11})^{n_{10}} \, p_{11}^{n_{11}}
$$

The logarithm splits into two parts, one for the days after a normal day and one for the days after a breach:

$$
\ln \mathcal{L} = \left[ n_{00} \ln (1 - p_{01}) + n_{01} \ln p_{01} \right] + \left[ n_{10} \ln (1 - p_{11}) + n_{11} \ln p_{11} \right]
$$

Each part has the same form as the Kupiec log-likelihood of Section 8.5, so each is maximised in the same way:

$$
\hat p_{01} = \frac{n_{01}}{n_{00} + n_{01}}, \qquad \hat p_{11} = \frac{n_{11}}{n_{10} + n_{11}}
$$

the observed breach rates after a normal day and after a breach. Christoffersen (1998) writes these as $\pi_{01}$ and $\pi_{11}$; here $p$ is kept, as in Section 8.5.

**The test.** The null hypothesis is that the breaches are independent, $p_{01} = p_{11} = p$. The likelihood then becomes that of Section 8.5, maximised at the overall breach rate:

$$
\mathcal{L}(p) = (1 - p)^{n_{00} + n_{10}} \, p^{n_{01} + n_{11}}, \qquad \hat p = \frac{n_{01} + n_{11}}{n_{00} + n_{01} + n_{10} + n_{11}}
$$

The test compares the two:

$$
\mathrm{LR}_{\text{ind}} = -2 \ln \frac{\mathcal{L}(\hat p)}{\mathcal{L}(\hat p_{01}, \hat p_{11})}
$$

The general model has two parameters and the null hypothesis fixes one restriction, $p_{01} = p_{11}$, so by Wilks' theorem $\mathrm{LR}_{\text{ind}}$ follows approximately a $\chi^2$ distribution with 1 degree of freedom. As in Section 8.5, the VaR fails at the 5% level when $\mathrm{LR}_{\text{ind}} > 3.84$.

**Expected count.** A pair of consecutive days counts towards $n_{11}$ only if both are breaches, so

$$
n_{11} = \sum_{t=2}^{N} I_{t-1} \, I_t
$$

If the breaches are independent, the expected value of each product is the product of the expected values, $p^2$, and

$$
E[n_{11}] = (N - 1) \, p^2 \approx N \left( \frac{x}{N} \right)^2 = \frac{x^2}{N}
$$

using the observed rate $\hat p = x/N$. Equivalently, each of the $x$ days after a breach is itself a breach with probability $x/N$.

**Conditional coverage.** A correct VaR must have both the right number of breaches and independent breaches. Adding the two statistics tests both at once:

$$
\mathrm{LR}_{\text{cc}} = \mathrm{LR}_{\text{POF}} + \mathrm{LR}_{\text{ind}}
$$

which follows approximately a $\chi^2$ distribution with 2 degrees of freedom, one for each restriction. The VaR fails at the 5% level when $\mathrm{LR}_{\text{cc}} > 5.99$.

**Results.**

| | Breach after breach $n_{11}$ | Expected $x^2/N$ | $\hat p_{01}$ | $\hat p_{11}$ | $\mathrm{LR}_{\text{ind}}$ | $\mathrm{LR}_{\text{cc}}$ |
|---|---|---|---|---|---|---|
| Historical | 5 | 0.4 | 0.92% | 12.8% | 17.08 | 17.14 |
| Normal | 6 | 1.1 | 1.60% | 9.2% | 11.10 | 27.78 |
| Student-t | 5 | 0.6 | 1.16% | 10.4% | 13.04 | 15.76 |
| GARCH | 7 | 1.1 | 1.55% | 10.9% | 15.35 | 30.93 |

All four methods fail both tests, with p-values at or below 0.001. After a normal day, the chance of a breach is close to the 1% it should be. After a breach it rises to between 9% and 13%, about ten times higher. Each method has between 5 and 7 breaches following a breach, where independence would give about one or fewer.

The historical VaR, which passed the Kupiec test, shows the strongest clustering: the right number of breaches, at the wrong times. GARCH clusters less: a breach is about 7 times more likely after a breach than after a normal day ($\hat p_{11} / \hat p_{01} = 10.9\% / 1.55\%$), against 14 times for historical ($12.8\% / 0.92\%$), but it still fails.

**Why they fail.** Section 3.3 showed that volatility clusters: turbulent days come in groups. A breach usually means volatility has just risen, and it is likely to stay high the next day. A correct VaR would rise with it quick enough.

| | Number of breaches (Kupiec) | Timing of breaches (Christoffersen) |
|---|---|---|
| Historical | pass | fail |
| Normal | fail | fail |
| Student-t | pass | fail |
| GARCH | fail | fail |

The counts of breaches after a breach are small, between 5 and 7, so the $\chi^2$ approximation is rough. The gap from the expected count is large enough that the conclusion holds.

## 9. Stress tests

## 10. Choosing the weights

## 11. Limitations

## 12. References

- Basel Committee on Banking Supervision (1996). *Supervisory framework for the use of "backtesting" in conjunction with the internal models approach to market risk capital requirements*. Bank for International Settlements. https://www.bis.org/publ/bcbs22.htm
- Basel Committee on Banking Supervision (2019). *Minimum capital requirements for market risk*. Bank for International Settlements. https://www.bis.org/bcbs/publ/d457.htm
- Bollerslev, T. (1986). Generalized autoregressive conditional heteroskedasticity. *Journal of Econometrics*, 31(3), 307–327. https://doi.org/10.1016/0304-4076(86)90063-1
- Bollerslev, T. (1987). A conditionally heteroskedastic time series model for speculative prices and rates of return. *Review of Economics and Statistics*, 69(3), 542–547. https://doi.org/10.2307/1925546
- Christoffersen, P. F. (1998). Evaluating interval forecasts. *International Economic Review*, 39(4), 841–862. https://doi.org/10.2307/2527341
- Engle, R. F. (1982). Autoregressive conditional heteroscedasticity with estimates of the variance of United Kingdom inflation. *Econometrica*, 50(4), 987–1007. https://doi.org/10.2307/1912773
- J.P. Morgan/Reuters (1996). *RiskMetrics — Technical Document*, 4th edition. New York: Morgan Guaranty Trust Company.
- Kupiec, P. H. (1995). Techniques for verifying the accuracy of risk measurement models. *Journal of Derivatives*, 3(2), 73–84. https://doi.org/10.3905/jod.1995.407942
- Wilks, S. S. (1938). The large-sample distribution of the likelihood ratio for testing composite hypotheses. *Annals of Mathematical Statistics*, 9(1), 60–62. https://doi.org/10.1214/aoms/1177732360