# Independent check: RSI dip-buying

RSI(14): buy when it drops below 25, sell when it rises above 65. 18 Coinbase coins, daily candles from 2021-07-01, 0.95% per trade. Recomputed with vectorbt (a different engine from cex/backtest.py) as one portfolio: each coin gets an equal slice of the money and sits in cash when not holding.

RSI cross-check against TA-Lib: largest difference 33.9923 points, average 0.05857.

## $1,000 from 2021-07-01 to 2026-12-05

| | Ended with | Total | Per year | Worst drop | Sharpe |
|---|---|---|---|---|---|
| RSI dip-buying | $1,852 | +85% | +12.0% | -34% | 0.56 |
| Buy and hold basket | $444 | -55% | -13.8% | -82% | 0.10 |

Closed trades: 105 · win rate 55% · average trade +14.1% · median +1.8%.

## Year by year

| Year | RSI dip-buying | Buy and hold | Time in the market |
|---|---|---|---|
| 2021 | +64% | +52% | 4% |
| 2022 | +7% | -72% | 31% |
| 2023 | +8% | +84% | 16% |
| 2024 | +18% | +97% | 11% |
| 2025 | +3% | -39% | 6% |
| 2026 | -18% | -51% | 44% |

## Each coin

| Coin | RSI dip-buying | Buy and hold | Trades |
|---|---|---|---|
| AAVE | +32% | -70% | 3 |
| ADA | -64% | -91% | 5 |
| ATOM | -56% | -92% | 6 |
| AVAX | -34% | -92% | 5 |
| BCH | +10% | -68% | 5 |
| BTC | -25% | +28% | 9 |
| DOGE | +166% | -82% | 6 |
| DOT | -31% | -97% | 7 |
| ETH | +91% | -39% | 8 |
| LINK | +245% | -62% | 7 |
| LTC | +2% | -77% | 6 |
| NEAR | -4% | -34% | 5 |
| SHIB | +926% | -71% | 6 |
| SOL | +11% | +60% | 8 |
| SUI | -37% | -53% | 6 |
| UNI | +280% | -81% | 6 |
| XLM | +65% | -64% | 5 |
| XRP | -43% | -18% | 2 |

Full QuantStats report (download and open in a browser): `reports/rsi-vs-hold.html`.
