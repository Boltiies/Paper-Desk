# Independent check: RSI dip-buying

RSI(14): buy when it drops below 25, sell when it rises above 65. 18 Coinbase coins, daily candles from 2021-07-01, 0.95% per trade. Recomputed with vectorbt (a different engine from cex/backtest.py) as one portfolio: each coin gets an equal slice of the money and sits in cash when not holding.

RSI cross-check against TA-Lib: largest difference 33.9923 points, average 0.05879.

## $1,000 from 2021-07-01 to 2026-11-28

| | Ended with | Total | Per year | Worst drop | Sharpe |
|---|---|---|---|---|---|
| RSI dip-buying | $2,137 | +114% | +15.1% | -34% | 0.66 |
| Buy and hold basket | $549 | -45% | -10.4% | -82% | 0.16 |

Closed trades: 100 · win rate 60% · average trade +16.8% · median +3.9%.

## Year by year

| Year | RSI dip-buying | Buy and hold | Time in the market |
|---|---|---|---|
| 2021 | +64% | +52% | 4% |
| 2022 | +7% | -72% | 31% |
| 2023 | +8% | +84% | 16% |
| 2024 | +18% | +97% | 11% |
| 2025 | +3% | -39% | 6% |
| 2026 | -6% | -40% | 44% |

## Each coin

| Coin | RSI dip-buying | Buy and hold | Trades |
|---|---|---|---|
| AAVE | +33% | -62% | 2 |
| ADA | -55% | -89% | 5 |
| ATOM | -55% | -90% | 5 |
| AVAX | -33% | -90% | 4 |
| BCH | +31% | -61% | 5 |
| BTC | -1% | +69% | 9 |
| DOGE | +226% | -77% | 6 |
| DOT | -9% | -96% | 7 |
| ETH | +125% | -28% | 8 |
| LINK | +245% | -52% | 7 |
| LTC | +37% | -69% | 6 |
| NEAR | -4% | -32% | 5 |
| SHIB | +1187% | -63% | 6 |
| SOL | +38% | +100% | 8 |
| SUI | -36% | -43% | 5 |
| UNI | +280% | -75% | 6 |
| XLM | +66% | -56% | 4 |
| XRP | -27% | +6% | 2 |

Full QuantStats report (download and open in a browser): `reports/rsi-vs-hold.html`.
