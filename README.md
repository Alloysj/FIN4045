# Comparative Analysis of Investment Performance and Risk

This project compares the historical performance and risk of three exchange-traded funds (ETFs):

| Ticker | Asset represented |
| --- | --- |
| SPY | US large-cap stocks |
| BND | US investment-grade bonds |
| GLD | Gold |

The analysis asks how the three assets compare in return, volatility, and downside risk over the same market period. It also visualizes how a hypothetical **$10,000 investment** in each ETF would have changed in value.

## 1. Data and methodology

Daily adjusted closing prices were retrieved with `yfinance` for **January 1, 2021 through December 31, 2025**. Since January 1 was not a trading day, the common in-range observations run from **January 4, 2021 to December 31, 2025** (1,255 dates, or approximately 4.99 years). Adjusted prices are used so that distributions and splits are reflected. The same observation dates are used for all three ETFs, and no missing prices were imputed.

The reported measures are calculated as follows:

- **Total return:** ending adjusted price divided by starting adjusted price, minus one.
- **CAGR:** the annualized growth rate over the actual elapsed calendar time between the first and last observations.
- **Annualized volatility:** the sample standard deviation of daily returns multiplied by the square root of 252 trading days.
- **Maximum drawdown:** the largest peak-to-trough decline in the cumulative wealth series, including the initial investment value.
- **Sharpe ratio:** annualized average excess daily return divided by annualized volatility. The assumed annual risk-free rate is **0%**, a simplifying assumption rather than a market-observed rate.
- **Ending value:** the hypothetical value of $10,000 invested at the first in-range adjusted close, with no additional contributions or withdrawals.

Calendar-year returns use adjusted closing prices: each year's final price is compared with the prior calendar year's final price. Thus, the 2021 return uses the last available 2020 price as its starting point.

## 2. Results

Table 1 summarizes the calculated performance and risk measures. GLD had the strongest cumulative and annualized return, ending at **$21,735.86** from a hypothetical $10,000 investment. SPY also grew substantially, ending at **$19,808.47**. BND finished below its initial investment at **$9,794.01**.

| ETF | Total return | CAGR | Volatility | Max. drawdown | Sharpe ratio | Ending value |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| SPY | 98.08% | 14.69% | 17.11% | -24.50% | 0.888 | $19,808.47 |
| BND | -2.06% | -0.42% | 6.01% | -18.11% | -0.040 | $9,794.01 |
| GLD | 117.36% | 16.84% | 15.62% | -21.03% | 1.078 | $21,735.86 |

*Table 1. Historical performance and risk metrics for the three ETFs. Ending values represent the hypothetical growth of $10,000 invested in each ETF at the beginning of the analysis window.*

### 2.1 Growth of the initial investment

![Figure 1. Growth of a hypothetical $10,000 investment in SPY, BND, and GLD.](figures/figure-1-investment-growth.png)

*Figure 1. Growth of a hypothetical $10,000 investment in SPY, BND, and GLD.*

SPY generally rose through much of the period, with a pronounced decline during 2022 and another sharp bout of volatility in 2025. GLD followed a more uneven path in the earlier years, then climbed strongly in 2024 and especially 2025. BND's value fluctuated within a narrower range than the other funds, but ended below its initial $10,000 level. The paths show that similar ending returns can conceal very different experiences along the way.

### 2.2 Risk and return comparison

![Figure 2. Annualized historical volatility compared with annualized return (CAGR).](figures/figure-2-risk-return.png)

*Figure 2. Annualized historical volatility compared with annualized return (CAGR).*

GLD combined the highest CAGR (16.84%) with lower annualized volatility than SPY (15.62% versus 17.11%). In this sample, therefore, the highest-return asset did not have the highest measured volatility. BND had substantially lower volatility (6.01%), but also a slightly negative CAGR and the lowest Sharpe ratio. GLD's Sharpe ratio was highest at 1.078, compared with 0.888 for SPY and -0.040 for BND, using the assumed 0% risk-free rate. These historical risk-adjusted results describe this period and should not be read as a forecast.

Volatility alone does not capture all downside risk: for example, BND's maximum drawdown was -18.11% despite its lower overall volatility. Maximum drawdown measures the worst peak-to-trough decline observed in the period, not the likelihood or timing of future losses.

### 2.3 Calendar-year performance

![Figure 3. Calendar-year returns for each ETF, 2021–2025.](figures/figure-3-calendar-returns.png)

*Figure 3. Calendar-year returns for each ETF, 2021–2025.*

| Calendar year | SPY | BND | GLD |
| --- | ---: | ---: | ---: |
| 2021 | 28.73% | -1.86% | -4.15% |
| 2022 | -18.18% | -13.11% | -0.77% |
| 2023 | 26.18% | 5.65% | 12.69% |
| 2024 | 24.89% | 1.38% | 26.66% |
| 2025 | 17.72% | 7.08% | 63.68% |

*Table 2. Calendar-year returns calculated from adjusted closing prices.*

Annual returns varied considerably across both assets and years. SPY returned 28.73% in 2021, declined 18.18% in 2022, and then posted positive returns in each of the next three years. BND was negative in 2021 and 2022 before returning to positive annual performance from 2023 onward. GLD also declined in 2021 and 2022, then gained in 2023 and 2024 and returned a particularly strong 63.68% in 2025. That exceptional final-year gain contributed materially to GLD's full-period result; the five-year outcome should therefore be interpreted in the context of its year-by-year variation.

## 3. Interpretation and limitations

Across this historical window, GLD delivered the highest return and Sharpe ratio, SPY also generated strong growth but with the highest measured volatility and deepest drawdown, and BND had the lowest volatility but a small cumulative loss. The results illustrate trade-offs within this specific sample; they do not establish that one asset will outperform in a different period or under different market conditions.

The comparison is based on historical adjusted prices and does not model taxes, transaction costs, bid-ask spreads, or an investor's individual circumstances. The Sharpe ratios depend on the simplifying 0% risk-free-rate assumption. Past performance and historical risk measures are not guarantees of future results.

## 4. Reproducing the analysis

The analysis notebooks are [`investment_performance.ipynb`](investment_performance.ipynb) and [`SPY_GLD_BND.ipynb`](SPY_GLD_BND.ipynb). They retrieve the daily price data, calculate the measures, and generate the figures shown above. The charts are stored in [`figures/`](figures/).
