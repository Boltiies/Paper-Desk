# Independent check: RSI dip-buying

RSI(14): buy when it drops below 25, sell when it rises above 65. 18 Coinbase coins, daily candles from 2021-07-01, 0.95% per trade. Recomputed with vectorbt (a different engine from cex/backtest.py) as one portfolio: each coin gets an equal slice of the money and sits in cash when not holding.

RSI cross-check against TA-Lib: largest difference 33.9923 points, average 0.05792.

## $1,000 from 2021-07-01 to 2026-12-26

| | Ended with | Total | Per year | Worst drop | Sharpe |
|---|---|---|---|---|---|
| RSI dip-buying | $2,015 | +101% | +13.6% | -34% | 0.60 |
| Buy and hold basket | $478 | -52% | -12.5% | -82% | 0.12 |

Closed trades: 106 · win rate 61% · average trade +15.3% · median +4.7%.

## Year by year

| Year | RSI dip-buying | Buy and hold | Time in the market |
|---|---|---|---|
| 2021 | +64% | +52% | 4% |
| 2022 | +7% | -72% | 31% |
| 2023 | +8% | +84% | 16% |
| 2024 | +18% | +97% | 11% |
| 2025 | +3% | -39% | 6% |
| 2026 | -11% | -48% | 47% |

## Each coin

| Coin | RSI dip-buying | Buy and hold | Trades |
|---|---|---|---|
| AAVE | +63% | -62% | 3 |
| ADA | -61% | -91% | 5 |
| ATOM | -55% | -92% | 6 |
| AVAX | -28% | -91% | 5 |
| BCH | +19% | -65% | 5 |
| BTC | -18% | +41% | 9 |
| DOGE | +184% | -80% | 6 |
| DOT | -24% | -97% | 7 |
| ETH | +115% | -31% | 8 |
| LINK | +274% | -60% | 8 |
| LTC | +28% | -71% | 6 |
| NEAR | -4% | -49% | 5 |
| SHIB | +1016% | -68% | 6 |
| SOL | +18% | +71% | 8 |
| SUI | -33% | -50% | 6 |
| UNI | +280% | -77% | 6 |
| XLM | +89% | -59% | 5 |
| XRP | -37% | -9% | 2 |

Full QuantStats report (download and open in a browser): `reports/rsi-vs-hold.html`.
