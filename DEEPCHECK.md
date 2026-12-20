# Independent check: RSI dip-buying

RSI(14): buy when it drops below 25, sell when it rises above 65. 18 Coinbase coins, daily candles from 2021-07-01, 0.95% per trade. Recomputed with vectorbt (a different engine from cex/backtest.py) as one portfolio: each coin gets an equal slice of the money and sits in cash when not holding.

RSI cross-check against TA-Lib: largest difference 33.9923 points, average 0.05813.

## $1,000 from 2021-07-01 to 2026-12-19

| | Ended with | Total | Per year | Worst drop | Sharpe |
|---|---|---|---|---|---|
| RSI dip-buying | $1,996 | +100% | +13.5% | -34% | 0.60 |
| Buy and hold basket | $460 | -54% | -13.1% | -82% | 0.11 |

Closed trades: 106 · win rate 61% · average trade +15.1% · median +4.9%.

## Year by year

| Year | RSI dip-buying | Buy and hold | Time in the market |
|---|---|---|---|
| 2021 | +64% | +52% | 4% |
| 2022 | +7% | -72% | 31% |
| 2023 | +8% | +84% | 16% |
| 2024 | +18% | +97% | 11% |
| 2025 | +3% | -39% | 6% |
| 2026 | -12% | -50% | 46% |

## Each coin

| Coin | RSI dip-buying | Buy and hold | Trades |
|---|---|---|---|
| AAVE | +64% | -62% | 3 |
| ADA | -61% | -91% | 5 |
| ATOM | -55% | -92% | 6 |
| AVAX | -26% | -91% | 5 |
| BCH | +13% | -66% | 5 |
| BTC | -25% | +29% | 9 |
| DOGE | +171% | -81% | 6 |
| DOT | -21% | -96% | 7 |
| ETH | +105% | -34% | 8 |
| LINK | +269% | -60% | 8 |
| LTC | +27% | -71% | 6 |
| NEAR | -4% | -47% | 5 |
| SHIB | +1030% | -68% | 6 |
| SOL | +11% | +61% | 8 |
| SUI | -33% | -50% | 6 |
| UNI | +280% | -78% | 6 |
| XLM | +88% | -59% | 5 |
| XRP | -40% | -14% | 2 |

Full QuantStats report (download and open in a browser): `reports/rsi-vs-hold.html`.
