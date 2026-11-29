# Coinbase strategy backtest

Daily candles for 18 coins. Settings picked on data before **2024-07-01**, then judged on **2024-07-01 to 2026-11-28** (880 days), which they never saw. Every buy and sell pays 0.95% (Coinbase US taker fee plus slippage).

Benchmark: an equal-weight basket of all coins returned **-34%** over the test period (worst drop -74%).

## Each strategy, averaged over all coins (test period only)

| Strategy | Avg return | Avg buy-and-hold | Beat holding on | Avg worst drop (vs holding) | Trades per coin |
|---|---|---|---|---|---|
| Moving-average cross | -17% | -38% | 67% of coins | -66% (-81%) | 17 |
| Price above moving average | -44% | -38% | 50% of coins | -76% (-81%) | 64 |
| Breakout (Donchian) | -15% | -38% | 61% of coins | -66% (-81%) | 18 |
| Momentum | -55% | -38% | 39% of coins | -80% (-81%) | 72 |
| RSI dip-buying | +22% | -38% | 89% of coins | -37% (-81%) | 6 |
| Bollinger dip-buying | -17% | -38% | 67% of coins | -46% (-81%) | 13 |

## Every coin and strategy (test period)

| Strategy | Coin | Settings (picked on training data) | Return | Holding | Worst drop | Holding drop | Sharpe | Trades |
|---|---|---|---|---|---|---|---|---|
| Bollinger dip-buying | AAVE | n=50, k=2.5 | +25% | -7% | -40% | -84% | 0.44 | 8 |
| Bollinger dip-buying | ADA | n=50, k=2.5 | +1% | -64% | -63% | -88% | 0.27 | 12 |
| Bollinger dip-buying | ATOM | n=20, k=2.0 | -43% | -83% | -43% | -89% | -0.32 | 27 |
| Bollinger dip-buying | AVAX | n=50, k=2.5 | -25% | -78% | -44% | -89% | -0.09 | 10 |
| Bollinger dip-buying | BCH | n=50, k=2.5 | -38% | -45% | -64% | -71% | -0.30 | 11 |
| Bollinger dip-buying | BTC | n=20, k=2.5 | -14% | -7% | -26% | -53% | -0.17 | 17 |
| Bollinger dip-buying | DOGE | n=50, k=1.5 | -65% | -54% | -76% | -88% | -0.50 | 17 |
| Bollinger dip-buying | DOT | n=50, k=2.5 | -52% | -90% | -54% | -94% | -0.35 | 15 |
| Bollinger dip-buying | ETH | n=20, k=2.0 | -71% | -53% | -71% | -68% | -0.96 | 31 |
| Bollinger dip-buying | LINK | n=50, k=2.5 | -26% | -38% | -52% | -75% | -0.16 | 8 |
| Bollinger dip-buying | LTC | n=50, k=2.5 | +0% | -42% | -28% | -71% | 0.17 | 12 |
| Bollinger dip-buying | NEAR | n=50, k=2.5 | +31% | -44% | -40% | -88% | 0.47 | 8 |
| Bollinger dip-buying | SHIB | n=20, k=2.5 | +8% | -79% | -24% | -89% | 0.25 | 13 |
| Bollinger dip-buying | SOL | n=50, k=2.5 | -13% | -52% | -29% | -76% | -0.10 | 5 |
| Bollinger dip-buying | SUI | n=20, k=2.5 | -38% | -20% | -55% | -88% | -0.43 | 9 |
| Bollinger dip-buying | UNI | n=50, k=2.5 | +10% | -49% | -60% | -87% | 0.35 | 11 |
| Bollinger dip-buying | XLM | n=20, k=2.5 | +1% | +34% | -36% | -78% | 0.12 | 14 |
| Bollinger dip-buying | XRP | n=50, k=2.5 | +10% | +95% | -32% | -74% | 0.28 | 9 |
| Breakout (Donchian) | AAVE | entry=20, exit_=10 | -27% | -7% | -73% | -84% | 0.08 | 28 |
| Breakout (Donchian) | ADA | entry=20, exit_=10 | -68% | -64% | -83% | -88% | -0.71 | 30 |
| Breakout (Donchian) | ATOM | entry=20, exit_=10 | -55% | -83% | -66% | -89% | -0.52 | 20 |
| Breakout (Donchian) | AVAX | entry=55, exit_=10 | -24% | -78% | -63% | -89% | -0.03 | 10 |
| Breakout (Donchian) | BCH | entry=20, exit_=10 | -66% | -45% | -67% | -71% | -0.75 | 24 |
| Breakout (Donchian) | BTC | entry=20, exit_=10 | -9% | -7% | -38% | -53% | -0.01 | 26 |
| Breakout (Donchian) | DOGE | entry=100, exit_=50 | -33% | -54% | -75% | -88% | -0.01 | 6 |
| Breakout (Donchian) | DOT | entry=20, exit_=10 | -46% | -90% | -80% | -94% | -0.31 | 22 |
| Breakout (Donchian) | ETH | entry=100, exit_=50 | -36% | -53% | -51% | -68% | -0.27 | 8 |
| Breakout (Donchian) | LINK | entry=20, exit_=10 | -53% | -38% | -66% | -75% | -0.32 | 30 |
| Breakout (Donchian) | LTC | entry=55, exit_=50 | -57% | -42% | -78% | -71% | -0.37 | 12 |
| Breakout (Donchian) | NEAR | entry=55, exit_=50 | -71% | -44% | -84% | -88% | -0.42 | 12 |
| Breakout (Donchian) | SHIB | entry=20, exit_=10 | -76% | -79% | -81% | -89% | -1.10 | 28 |
| Breakout (Donchian) | SOL | entry=55, exit_=10 | -46% | -52% | -61% | -76% | -0.61 | 18 |
| Breakout (Donchian) | SUI | entry=55, exit_=20 | +15% | -20% | -65% | -88% | 0.38 | 12 |
| Breakout (Donchian) | UNI | entry=20, exit_=10 | +19% | -49% | -64% | -87% | 0.41 | 20 |
| Breakout (Donchian) | XLM | entry=55, exit_=20 | +72% | +34% | -66% | -78% | 0.62 | 10 |
| Breakout (Donchian) | XRP | entry=55, exit_=10 | +286% | +95% | -25% | -74% | 1.39 | 8 |
| Momentum | AAVE | n=14 | -76% | -7% | -84% | -84% | -0.55 | 104 |
| Momentum | ADA | n=30 | -81% | -64% | -92% | -88% | -0.93 | 72 |
| Momentum | ATOM | n=30 | -78% | -83% | -87% | -89% | -1.09 | 64 |
| Momentum | AVAX | n=14 | -74% | -78% | -81% | -89% | -0.66 | 118 |
| Momentum | BCH | n=180 | -72% | -45% | -76% | -71% | -0.76 | 42 |
| Momentum | BTC | n=30 | -54% | -7% | -64% | -53% | -0.92 | 86 |
| Momentum | DOGE | n=30 | -50% | -54% | -82% | -88% | -0.20 | 80 |
| Momentum | DOT | n=90 | -56% | -90% | -81% | -94% | -0.39 | 28 |
| Momentum | ETH | n=180 | -81% | -53% | -81% | -68% | -1.42 | 42 |
| Momentum | LINK | n=30 | -60% | -38% | -80% | -75% | -0.35 | 88 |
| Momentum | LTC | n=90 | +20% | -42% | -45% | -71% | 0.41 | 24 |
| Momentum | NEAR | n=30 | -58% | -44% | -87% | -88% | -0.15 | 68 |
| Momentum | SHIB | n=14 | -82% | -79% | -86% | -89% | -1.05 | 104 |
| Momentum | SOL | n=30 | -50% | -52% | -73% | -76% | -0.35 | 66 |
| Momentum | SUI | n=60 | -39% | -20% | -85% | -88% | 0.03 | 46 |
| Momentum | UNI | n=30 | -11% | -49% | -79% | -87% | 0.28 | 60 |
| Momentum | XLM | n=30 | -55% | +34% | -88% | -78% | -0.09 | 84 |
| Momentum | XRP | n=14 | -32% | +95% | -86% | -74% | 0.02 | 118 |
| Moving-average cross | AAVE | fast=50, slow=200 | -23% | -7% | -71% | -84% | 0.20 | 5 |
| Moving-average cross | ADA | fast=10, slow=50 | -2% | -64% | -65% | -88% | 0.24 | 24 |
| Moving-average cross | ATOM | fast=10, slow=50 | -74% | -83% | -83% | -89% | -0.92 | 32 |
| Moving-average cross | AVAX | fast=10, slow=100 | -20% | -78% | -63% | -89% | 0.13 | 12 |
| Moving-average cross | BCH | fast=20, slow=200 | -55% | -45% | -63% | -71% | -0.53 | 12 |
| Moving-average cross | BTC | fast=10, slow=200 | -33% | -7% | -38% | -53% | -0.37 | 14 |
| Moving-average cross | DOGE | fast=50, slow=200 | -48% | -54% | -78% | -88% | -0.21 | 8 |
| Moving-average cross | DOT | fast=10, slow=50 | -75% | -90% | -83% | -94% | -0.82 | 28 |
| Moving-average cross | ETH | fast=10, slow=200 | -43% | -53% | -50% | -68% | -0.40 | 10 |
| Moving-average cross | LINK | fast=20, slow=100 | +26% | -38% | -54% | -75% | 0.46 | 10 |
| Moving-average cross | LTC | fast=10, slow=200 | -23% | -42% | -57% | -71% | 0.04 | 10 |
| Moving-average cross | NEAR | fast=20, slow=200 | -48% | -44% | -73% | -88% | -0.09 | 11 |
| Moving-average cross | SHIB | fast=20, slow=100 | -51% | -79% | -75% | -89% | -0.46 | 14 |
| Moving-average cross | SOL | fast=10, slow=50 | -15% | -52% | -57% | -76% | 0.10 | 24 |
| Moving-average cross | SUI | fast=10, slow=50 | +12% | -20% | -81% | -88% | 0.40 | 24 |
| Moving-average cross | UNI | fast=10, slow=50 | +128% | -49% | -58% | -87% | 0.83 | 16 |
| Moving-average cross | XLM | fast=10, slow=50 | -18% | +34% | -80% | -78% | 0.22 | 28 |
| Moving-average cross | XRP | fast=20, slow=50 | +64% | +95% | -55% | -74% | 0.63 | 18 |
| Price above moving average | AAVE | n=20 | -88% | -7% | -92% | -84% | -1.01 | 126 |
| Price above moving average | ADA | n=50 | -56% | -64% | -83% | -88% | -0.33 | 66 |
| Price above moving average | ATOM | n=100 | -69% | -83% | -83% | -89% | -0.76 | 44 |
| Price above moving average | AVAX | n=20 | -85% | -78% | -91% | -89% | -1.12 | 116 |
| Price above moving average | BCH | n=200 | -77% | -45% | -81% | -71% | -1.10 | 46 |
| Price above moving average | BTC | n=200 | -20% | -7% | -37% | -53% | -0.14 | 30 |
| Price above moving average | DOGE | n=200 | -37% | -54% | -80% | -88% | -0.08 | 22 |
| Price above moving average | DOT | n=50 | -73% | -90% | -88% | -94% | -0.76 | 56 |
| Price above moving average | ETH | n=200 | -25% | -53% | -46% | -68% | -0.11 | 22 |
| Price above moving average | LINK | n=20 | -71% | -38% | -86% | -75% | -0.54 | 102 |
| Price above moving average | LTC | n=20 | -82% | -42% | -88% | -71% | -1.10 | 115 |
| Price above moving average | NEAR | n=50 | -28% | -44% | -79% | -88% | 0.16 | 46 |
| Price above moving average | SHIB | n=20 | -89% | -79% | -91% | -89% | -1.45 | 120 |
| Price above moving average | SOL | n=50 | -51% | -52% | -69% | -76% | -0.36 | 56 |
| Price above moving average | SUI | n=100 | +13% | -20% | -71% | -88% | 0.40 | 42 |
| Price above moving average | UNI | n=50 | +5% | -49% | -72% | -87% | 0.35 | 48 |
| Price above moving average | XLM | n=50 | -11% | +34% | -79% | -78% | 0.28 | 70 |
| Price above moving average | XRP | n=200 | +60% | +95% | -60% | -74% | 0.61 | 24 |
| RSI dip-buying | AAVE | low=20, high=75 | +93% | -7% | -15% | -84% | 1.14 | 2 |
| RSI dip-buying | ADA | low=25, high=55 | -5% | -64% | -35% | -88% | 0.09 | 7 |
| RSI dip-buying | ATOM | low=20, high=75 | +49% | -83% | -9% | -89% | 1.16 | 2 |
| RSI dip-buying | AVAX | low=30, high=65 | -40% | -78% | -70% | -89% | -0.07 | 13 |
| RSI dip-buying | BCH | low=25, high=65 | -22% | -45% | -50% | -71% | -0.21 | 3 |
| RSI dip-buying | BTC | low=20, high=75 | +5% | -7% | -29% | -53% | 0.19 | 3 |
| RSI dip-buying | DOGE | low=25, high=65 | +1% | -54% | -28% | -88% | 0.15 | 5 |
| RSI dip-buying | DOT | low=20, high=75 | +10% | -90% | -25% | -94% | 0.29 | 3 |
| RSI dip-buying | ETH | low=20, high=65 | +24% | -53% | -13% | -68% | 0.52 | 5 |
| RSI dip-buying | LINK | low=25, high=65 | +61% | -38% | -22% | -75% | 0.77 | 6 |
| RSI dip-buying | LTC | low=30, high=65 | +9% | -42% | -29% | -71% | 0.28 | 9 |
| RSI dip-buying | NEAR | low=35, high=75 | -1% | -44% | -79% | -88% | 0.40 | 9 |
| RSI dip-buying | SHIB | low=20, high=65 | +5% | -79% | -18% | -89% | 0.22 | 2 |
| RSI dip-buying | SOL | low=20, high=75 | -2% | -52% | -36% | -76% | 0.12 | 3 |
| RSI dip-buying | SUI | low=30, high=55 | -32% | -20% | -65% | -88% | -0.04 | 13 |
| RSI dip-buying | UNI | low=25, high=75 | +232% | -49% | -27% | -87% | 1.23 | 6 |
| RSI dip-buying | XLM | low=30, high=65 | +37% | +34% | -52% | -78% | 0.52 | 11 |
| RSI dip-buying | XRP | low=35, high=75 | -32% | +95% | -67% | -74% | 0.01 | 9 |
