# Independent check: RSI dip-buying

RSI(14): buy when it drops below 25, sell when it rises above 65. 18 Coinbase coins, daily candles from 2021-07-01, 0.95% per trade. Recomputed with vectorbt (a different engine from cex/backtest.py) as one portfolio: each coin gets an equal slice of the money and sits in cash when not holding.

RSI cross-check against TA-Lib: largest difference 33.9923 points, average 0.05835.

## $1,000 from 2021-07-01 to 2026-12-12

| | Ended with | Total | Per year | Worst drop | Sharpe |
|---|---|---|---|---|---|
| RSI dip-buying | $1,965 | +97% | +13.2% | -34% | 0.59 |
| Buy and hold basket | $457 | -54% | -13.3% | -82% | 0.11 |

Closed trades: 106 · win rate 59% · average trade +14.8% · median +3.4%.

## Year by year

| Year | RSI dip-buying | Buy and hold | Time in the market |
|---|---|---|---|
| 2021 | +64% | +52% | 4% |
| 2022 | +7% | -72% | 31% |
| 2023 | +8% | +84% | 16% |
| 2024 | +18% | +97% | 11% |
| 2025 | +3% | -39% | 6% |
| 2026 | -13% | -50% | 45% |

## Each coin

| Coin | RSI dip-buying | Buy and hold | Trades |
|---|---|---|---|
| AAVE | +51% | -65% | 3 |
| ADA | -62% | -91% | 5 |
| ATOM | -53% | -92% | 6 |
| AVAX | -31% | -92% | 5 |
| BCH | +20% | -65% | 5 |
| BTC | -23% | +33% | 9 |
| DOGE | +167% | -82% | 6 |
| DOT | -26% | -97% | 7 |
| ETH | +96% | -37% | 8 |
| LINK | +240% | -63% | 8 |
| LTC | +17% | -73% | 6 |
| NEAR | -4% | -42% | 5 |
| SHIB | +1034% | -68% | 6 |
| SOL | +10% | +60% | 8 |
| SUI | -34% | -51% | 6 |
| UNI | +280% | -81% | 6 |
| XLM | +96% | -57% | 5 |
| XRP | -40% | -14% | 2 |

Full QuantStats report (download and open in a browser): `reports/rsi-vs-hold.html`.
