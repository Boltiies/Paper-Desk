# Coinbase strategy backtest

Daily candles for 18 coins. Settings picked on data before **2024-07-01**, then judged on **2024-07-01 to 2026-12-05** (887 days), which they never saw. Every buy and sell pays 0.95% (Coinbase US taker fee plus slippage).

Benchmark: an equal-weight basket of all coins returned **-46%** over the test period (worst drop -78%).

## Each strategy, averaged over all coins (test period only)

| Strategy | Avg return | Avg buy-and-hold | Beat holding on | Avg worst drop (vs holding) | Trades per coin |
|---|---|---|---|---|---|
| Moving-average cross | -17% | -49% | 78% of coins | -66% (-83%) | 17 |
| Price above moving average | -44% | -49% | 61% of coins | -76% (-83%) | 64 |
| Breakout (Donchian) | -15% | -49% | 72% of coins | -66% (-83%) | 18 |
| Momentum | -55% | -49% | 44% of coins | -80% (-83%) | 72 |
| RSI dip-buying | +9% | -49% | 89% of coins | -41% (-83%) | 6 |
| Bollinger dip-buying | -25% | -49% | 67% of coins | -50% (-83%) | 13 |

## Every coin and strategy (test period)

| Strategy | Coin | Settings (picked on training data) | Return | Holding | Worst drop | Holding drop | Sharpe | Trades |
|---|---|---|---|---|---|---|---|---|
| Bollinger dip-buying | AAVE | n=50, k=2.5 | +25% | -23% | -40% | -84% | 0.44 | 8 |
| Bollinger dip-buying | ADA | n=50, k=2.5 | +1% | -70% | -63% | -90% | 0.27 | 12 |
| Bollinger dip-buying | ATOM | n=20, k=2.0 | -51% | -86% | -54% | -91% | -0.45 | 27 |
| Bollinger dip-buying | AVAX | n=50, k=2.5 | -25% | -82% | -44% | -90% | -0.09 | 10 |
| Bollinger dip-buying | BCH | n=50, k=2.5 | -54% | -59% | -64% | -76% | -0.55 | 11 |
| Bollinger dip-buying | BTC | n=20, k=2.5 | -38% | -32% | -46% | -66% | -0.65 | 17 |
| Bollinger dip-buying | DOGE | n=50, k=1.5 | -72% | -64% | -80% | -90% | -0.65 | 17 |
| Bollinger dip-buying | DOT | n=50, k=2.5 | -62% | -92% | -64% | -95% | -0.50 | 15 |
| Bollinger dip-buying | ETH | n=20, k=2.0 | -76% | -62% | -76% | -73% | -1.13 | 31 |
| Bollinger dip-buying | LINK | n=50, k=2.5 | -26% | -50% | -52% | -75% | -0.16 | 8 |
| Bollinger dip-buying | LTC | n=50, k=2.5 | +0% | -57% | -28% | -76% | 0.17 | 12 |
| Bollinger dip-buying | NEAR | n=50, k=2.5 | +31% | -47% | -40% | -88% | 0.47 | 8 |
| Bollinger dip-buying | SHIB | n=20, k=2.5 | -9% | -83% | -35% | -91% | 0.00 | 13 |
| Bollinger dip-buying | SOL | n=50, k=2.5 | -30% | -62% | -30% | -78% | -0.41 | 5 |
| Bollinger dip-buying | SUI | n=20, k=2.5 | -47% | -31% | -55% | -89% | -0.58 | 9 |
| Bollinger dip-buying | UNI | n=50, k=2.5 | -12% | -59% | -60% | -87% | 0.20 | 11 |
| Bollinger dip-buying | XLM | n=20, k=2.5 | +13% | +27% | -36% | -81% | 0.33 | 15 |
| Bollinger dip-buying | XRP | n=50, k=2.5 | -13% | +53% | -32% | -79% | -0.02 | 9 |
| Breakout (Donchian) | AAVE | entry=20, exit_=10 | -27% | -23% | -73% | -84% | 0.08 | 28 |
| Breakout (Donchian) | ADA | entry=20, exit_=10 | -68% | -70% | -83% | -90% | -0.71 | 30 |
| Breakout (Donchian) | ATOM | entry=20, exit_=10 | -55% | -86% | -66% | -91% | -0.52 | 20 |
| Breakout (Donchian) | AVAX | entry=55, exit_=10 | -24% | -82% | -63% | -90% | -0.03 | 10 |
| Breakout (Donchian) | BCH | entry=20, exit_=10 | -66% | -59% | -67% | -76% | -0.75 | 24 |
| Breakout (Donchian) | BTC | entry=20, exit_=10 | -9% | -32% | -38% | -66% | -0.01 | 26 |
| Breakout (Donchian) | DOGE | entry=100, exit_=50 | -33% | -64% | -75% | -90% | -0.01 | 6 |
| Breakout (Donchian) | DOT | entry=20, exit_=10 | -46% | -92% | -80% | -95% | -0.31 | 22 |
| Breakout (Donchian) | ETH | entry=100, exit_=50 | -36% | -62% | -51% | -73% | -0.27 | 8 |
| Breakout (Donchian) | LINK | entry=20, exit_=10 | -53% | -50% | -66% | -75% | -0.32 | 30 |
| Breakout (Donchian) | LTC | entry=55, exit_=50 | -57% | -57% | -78% | -76% | -0.37 | 12 |
| Breakout (Donchian) | NEAR | entry=55, exit_=50 | -71% | -47% | -84% | -88% | -0.42 | 12 |
| Breakout (Donchian) | SHIB | entry=20, exit_=10 | -76% | -83% | -81% | -91% | -1.10 | 28 |
| Breakout (Donchian) | SOL | entry=55, exit_=10 | -46% | -62% | -61% | -78% | -0.61 | 18 |
| Breakout (Donchian) | SUI | entry=55, exit_=20 | +15% | -31% | -65% | -89% | 0.37 | 12 |
| Breakout (Donchian) | UNI | entry=20, exit_=10 | +19% | -59% | -64% | -87% | 0.41 | 20 |
| Breakout (Donchian) | XLM | entry=55, exit_=20 | +72% | +27% | -66% | -81% | 0.62 | 10 |
| Breakout (Donchian) | XRP | entry=55, exit_=10 | +286% | +53% | -25% | -79% | 1.38 | 8 |
| Momentum | AAVE | n=14 | -76% | -23% | -84% | -84% | -0.55 | 104 |
| Momentum | ADA | n=30 | -81% | -70% | -92% | -90% | -0.93 | 72 |
| Momentum | ATOM | n=30 | -78% | -86% | -87% | -91% | -1.08 | 64 |
| Momentum | AVAX | n=14 | -74% | -82% | -81% | -90% | -0.66 | 118 |
| Momentum | BCH | n=180 | -74% | -59% | -77% | -76% | -0.79 | 44 |
| Momentum | BTC | n=30 | -54% | -32% | -64% | -66% | -0.92 | 86 |
| Momentum | DOGE | n=30 | -50% | -64% | -82% | -90% | -0.20 | 80 |
| Momentum | DOT | n=90 | -56% | -92% | -81% | -95% | -0.39 | 28 |
| Momentum | ETH | n=180 | -84% | -62% | -84% | -73% | -1.54 | 44 |
| Momentum | LINK | n=30 | -60% | -50% | -80% | -75% | -0.35 | 88 |
| Momentum | LTC | n=90 | +20% | -57% | -45% | -76% | 0.41 | 24 |
| Momentum | NEAR | n=30 | -58% | -47% | -87% | -88% | -0.15 | 68 |
| Momentum | SHIB | n=14 | -82% | -83% | -86% | -91% | -1.04 | 104 |
| Momentum | SOL | n=30 | -50% | -62% | -73% | -78% | -0.35 | 66 |
| Momentum | SUI | n=60 | -39% | -31% | -85% | -89% | 0.03 | 46 |
| Momentum | UNI | n=30 | -11% | -59% | -79% | -87% | 0.28 | 60 |
| Momentum | XLM | n=30 | -55% | +27% | -88% | -81% | -0.09 | 84 |
| Momentum | XRP | n=14 | -33% | +53% | -86% | -79% | 0.01 | 120 |
| Moving-average cross | AAVE | fast=50, slow=200 | -36% | -23% | -76% | -84% | 0.10 | 5 |
| Moving-average cross | ADA | fast=10, slow=50 | -2% | -70% | -65% | -90% | 0.24 | 24 |
| Moving-average cross | ATOM | fast=10, slow=50 | -74% | -86% | -83% | -91% | -0.91 | 32 |
| Moving-average cross | AVAX | fast=10, slow=100 | -20% | -82% | -63% | -90% | 0.13 | 12 |
| Moving-average cross | BCH | fast=20, slow=200 | -55% | -59% | -63% | -76% | -0.52 | 12 |
| Moving-average cross | BTC | fast=10, slow=200 | -33% | -32% | -38% | -66% | -0.37 | 14 |
| Moving-average cross | DOGE | fast=50, slow=200 | -48% | -64% | -78% | -90% | -0.21 | 8 |
| Moving-average cross | DOT | fast=10, slow=50 | -75% | -92% | -83% | -95% | -0.82 | 28 |
| Moving-average cross | ETH | fast=10, slow=200 | -43% | -62% | -50% | -73% | -0.40 | 10 |
| Moving-average cross | LINK | fast=20, slow=100 | +26% | -50% | -54% | -75% | 0.46 | 10 |
| Moving-average cross | LTC | fast=10, slow=200 | -23% | -57% | -57% | -76% | 0.04 | 10 |
| Moving-average cross | NEAR | fast=20, slow=200 | -50% | -47% | -73% | -88% | -0.11 | 11 |
| Moving-average cross | SHIB | fast=20, slow=100 | -51% | -83% | -75% | -91% | -0.46 | 14 |
| Moving-average cross | SOL | fast=10, slow=50 | -15% | -62% | -57% | -78% | 0.10 | 24 |
| Moving-average cross | SUI | fast=10, slow=50 | +12% | -31% | -81% | -89% | 0.40 | 24 |
| Moving-average cross | UNI | fast=10, slow=50 | +128% | -59% | -58% | -87% | 0.83 | 16 |
| Moving-average cross | XLM | fast=10, slow=50 | -18% | +27% | -80% | -81% | 0.22 | 28 |
| Moving-average cross | XRP | fast=20, slow=50 | +64% | +53% | -55% | -79% | 0.63 | 18 |
| Price above moving average | AAVE | n=20 | -88% | -23% | -92% | -84% | -1.00 | 126 |
| Price above moving average | ADA | n=50 | -56% | -70% | -83% | -90% | -0.32 | 66 |
| Price above moving average | ATOM | n=100 | -69% | -86% | -83% | -91% | -0.75 | 44 |
| Price above moving average | AVAX | n=20 | -85% | -82% | -91% | -90% | -1.11 | 116 |
| Price above moving average | BCH | n=200 | -77% | -59% | -81% | -76% | -1.10 | 46 |
| Price above moving average | BTC | n=200 | -20% | -32% | -37% | -66% | -0.14 | 30 |
| Price above moving average | DOGE | n=200 | -37% | -64% | -80% | -90% | -0.08 | 22 |
| Price above moving average | DOT | n=50 | -73% | -92% | -88% | -95% | -0.76 | 56 |
| Price above moving average | ETH | n=200 | -25% | -62% | -46% | -73% | -0.11 | 22 |
| Price above moving average | LINK | n=20 | -73% | -50% | -86% | -75% | -0.57 | 104 |
| Price above moving average | LTC | n=20 | -82% | -57% | -88% | -76% | -1.11 | 116 |
| Price above moving average | NEAR | n=50 | -28% | -47% | -79% | -88% | 0.16 | 46 |
| Price above moving average | SHIB | n=20 | -89% | -83% | -91% | -91% | -1.44 | 120 |
| Price above moving average | SOL | n=50 | -51% | -62% | -69% | -78% | -0.36 | 56 |
| Price above moving average | SUI | n=100 | +13% | -31% | -71% | -89% | 0.40 | 42 |
| Price above moving average | UNI | n=50 | +5% | -59% | -72% | -87% | 0.35 | 48 |
| Price above moving average | XLM | n=50 | -11% | +27% | -79% | -81% | 0.28 | 70 |
| Price above moving average | XRP | n=200 | +60% | +53% | -60% | -79% | 0.61 | 24 |
| RSI dip-buying | AAVE | low=20, high=75 | +93% | -23% | -15% | -84% | 1.13 | 2 |
| RSI dip-buying | ADA | low=25, high=55 | -20% | -70% | -35% | -90% | -0.12 | 7 |
| RSI dip-buying | ATOM | low=20, high=75 | +49% | -86% | -9% | -91% | 1.16 | 2 |
| RSI dip-buying | AVAX | low=30, high=65 | -50% | -82% | -76% | -90% | -0.19 | 13 |
| RSI dip-buying | BCH | low=25, high=65 | -42% | -59% | -50% | -76% | -0.54 | 3 |
| RSI dip-buying | BTC | low=20, high=75 | -24% | -32% | -42% | -66% | -0.36 | 3 |
| RSI dip-buying | DOGE | low=25, high=65 | -20% | -64% | -36% | -90% | -0.19 | 5 |
| RSI dip-buying | DOT | low=20, high=75 | -12% | -92% | -32% | -95% | -0.08 | 3 |
| RSI dip-buying | ETH | low=20, high=65 | +0% | -62% | -28% | -73% | 0.12 | 5 |
| RSI dip-buying | LINK | low=25, high=65 | +61% | -50% | -22% | -75% | 0.77 | 6 |
| RSI dip-buying | LTC | low=30, high=65 | -19% | -57% | -41% | -76% | -0.08 | 9 |
| RSI dip-buying | NEAR | low=35, high=75 | -6% | -47% | -79% | -88% | 0.38 | 9 |
| RSI dip-buying | SHIB | low=20, high=65 | +5% | -83% | -18% | -91% | 0.22 | 2 |
| RSI dip-buying | SOL | low=20, high=75 | -21% | -62% | -36% | -78% | -0.16 | 3 |
| RSI dip-buying | SUI | low=30, high=55 | -42% | -31% | -69% | -89% | -0.15 | 13 |
| RSI dip-buying | UNI | low=25, high=75 | +232% | -59% | -27% | -87% | 1.22 | 6 |
| RSI dip-buying | XLM | low=30, high=65 | +31% | +27% | -52% | -81% | 0.47 | 11 |
| RSI dip-buying | XRP | low=35, high=75 | -46% | +53% | -73% | -79% | -0.15 | 9 |
