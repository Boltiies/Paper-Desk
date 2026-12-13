# Coinbase strategy backtest

Daily candles for 18 coins. Settings picked on data before **2024-07-01**, then judged on **2024-07-01 to 2026-12-12** (894 days), which they never saw. Every buy and sell pays 0.95% (Coinbase US taker fee plus slippage).

Benchmark: an equal-weight basket of all coins returned **-43%** over the test period (worst drop -78%).

## Each strategy, averaged over all coins (test period only)

| Strategy | Avg return | Avg buy-and-hold | Beat holding on | Avg worst drop (vs holding) | Trades per coin |
|---|---|---|---|---|---|
| Moving-average cross | -17% | -46% | 72% of coins | -66% (-83%) | 17 |
| Price above moving average | -44% | -46% | 56% of coins | -76% (-83%) | 64 |
| Breakout (Donchian) | -15% | -46% | 72% of coins | -66% (-83%) | 18 |
| Momentum | -55% | -46% | 39% of coins | -80% (-83%) | 72 |
| RSI dip-buying | +12% | -46% | 89% of coins | -41% (-83%) | 6 |
| Bollinger dip-buying | -23% | -46% | 67% of coins | -50% (-83%) | 13 |

## Every coin and strategy (test period)

| Strategy | Coin | Settings (picked on training data) | Return | Holding | Worst drop | Holding drop | Sharpe | Trades |
|---|---|---|---|---|---|---|---|---|
| Bollinger dip-buying | AAVE | n=50, k=2.5 | +25% | -10% | -40% | -84% | 0.43 | 8 |
| Bollinger dip-buying | ADA | n=50, k=2.5 | +1% | -70% | -63% | -90% | 0.27 | 12 |
| Bollinger dip-buying | ATOM | n=20, k=2.0 | -51% | -85% | -54% | -91% | -0.45 | 27 |
| Bollinger dip-buying | AVAX | n=50, k=2.5 | -25% | -80% | -44% | -90% | -0.09 | 10 |
| Bollinger dip-buying | BCH | n=50, k=2.5 | -46% | -52% | -64% | -76% | -0.37 | 11 |
| Bollinger dip-buying | BTC | n=20, k=2.5 | -31% | -25% | -46% | -66% | -0.45 | 17 |
| Bollinger dip-buying | DOGE | n=50, k=1.5 | -70% | -62% | -80% | -90% | -0.59 | 17 |
| Bollinger dip-buying | DOT | n=50, k=2.5 | -60% | -92% | -64% | -95% | -0.45 | 15 |
| Bollinger dip-buying | ETH | n=20, k=2.0 | -74% | -58% | -76% | -73% | -1.02 | 31 |
| Bollinger dip-buying | LINK | n=50, k=2.5 | -26% | -51% | -52% | -76% | -0.16 | 8 |
| Bollinger dip-buying | LTC | n=50, k=2.5 | +0% | -47% | -28% | -76% | 0.17 | 12 |
| Bollinger dip-buying | NEAR | n=50, k=2.5 | +31% | -53% | -40% | -88% | 0.47 | 8 |
| Bollinger dip-buying | SHIB | n=20, k=2.5 | -3% | -81% | -35% | -91% | 0.10 | 13 |
| Bollinger dip-buying | SOL | n=50, k=2.5 | -29% | -61% | -30% | -78% | -0.37 | 5 |
| Bollinger dip-buying | SUI | n=20, k=2.5 | -46% | -29% | -55% | -89% | -0.54 | 9 |
| Bollinger dip-buying | UNI | n=50, k=2.5 | -11% | -59% | -60% | -87% | 0.21 | 11 |
| Bollinger dip-buying | XLM | n=20, k=2.5 | +17% | +33% | -36% | -81% | 0.39 | 16 |
| Bollinger dip-buying | XRP | n=50, k=2.5 | -9% | +61% | -32% | -79% | 0.05 | 9 |
| Breakout (Donchian) | AAVE | entry=20, exit_=10 | -27% | -10% | -73% | -84% | 0.08 | 28 |
| Breakout (Donchian) | ADA | entry=20, exit_=10 | -68% | -70% | -83% | -90% | -0.70 | 30 |
| Breakout (Donchian) | ATOM | entry=20, exit_=10 | -55% | -85% | -66% | -91% | -0.52 | 20 |
| Breakout (Donchian) | AVAX | entry=55, exit_=10 | -24% | -80% | -63% | -90% | -0.03 | 10 |
| Breakout (Donchian) | BCH | entry=20, exit_=10 | -66% | -52% | -67% | -76% | -0.74 | 24 |
| Breakout (Donchian) | BTC | entry=20, exit_=10 | -9% | -25% | -38% | -66% | -0.01 | 26 |
| Breakout (Donchian) | DOGE | entry=100, exit_=50 | -33% | -62% | -75% | -90% | -0.01 | 6 |
| Breakout (Donchian) | DOT | entry=20, exit_=10 | -46% | -92% | -80% | -95% | -0.30 | 22 |
| Breakout (Donchian) | ETH | entry=100, exit_=50 | -36% | -58% | -51% | -73% | -0.27 | 8 |
| Breakout (Donchian) | LINK | entry=20, exit_=10 | -53% | -51% | -66% | -76% | -0.32 | 30 |
| Breakout (Donchian) | LTC | entry=55, exit_=50 | -57% | -47% | -78% | -76% | -0.36 | 12 |
| Breakout (Donchian) | NEAR | entry=55, exit_=50 | -71% | -53% | -84% | -88% | -0.42 | 12 |
| Breakout (Donchian) | SHIB | entry=20, exit_=10 | -76% | -81% | -81% | -91% | -1.09 | 28 |
| Breakout (Donchian) | SOL | entry=55, exit_=10 | -46% | -61% | -61% | -78% | -0.61 | 18 |
| Breakout (Donchian) | SUI | entry=55, exit_=20 | +15% | -29% | -65% | -89% | 0.37 | 12 |
| Breakout (Donchian) | UNI | entry=20, exit_=10 | +19% | -59% | -64% | -87% | 0.41 | 20 |
| Breakout (Donchian) | XLM | entry=55, exit_=20 | +72% | +33% | -66% | -81% | 0.62 | 10 |
| Breakout (Donchian) | XRP | entry=55, exit_=10 | +286% | +61% | -25% | -79% | 1.38 | 8 |
| Momentum | AAVE | n=14 | -76% | -10% | -84% | -84% | -0.54 | 104 |
| Momentum | ADA | n=30 | -81% | -70% | -92% | -90% | -0.92 | 72 |
| Momentum | ATOM | n=30 | -78% | -85% | -87% | -91% | -1.08 | 64 |
| Momentum | AVAX | n=14 | -74% | -80% | -81% | -90% | -0.66 | 118 |
| Momentum | BCH | n=180 | -74% | -52% | -77% | -76% | -0.79 | 44 |
| Momentum | BTC | n=30 | -54% | -25% | -64% | -66% | -0.91 | 86 |
| Momentum | DOGE | n=30 | -50% | -62% | -82% | -90% | -0.19 | 80 |
| Momentum | DOT | n=90 | -56% | -92% | -81% | -95% | -0.38 | 28 |
| Momentum | ETH | n=180 | -84% | -58% | -84% | -73% | -1.54 | 44 |
| Momentum | LINK | n=30 | -60% | -51% | -80% | -76% | -0.35 | 88 |
| Momentum | LTC | n=90 | +20% | -47% | -45% | -76% | 0.40 | 24 |
| Momentum | NEAR | n=30 | -58% | -53% | -87% | -88% | -0.15 | 68 |
| Momentum | SHIB | n=14 | -82% | -81% | -86% | -91% | -1.04 | 104 |
| Momentum | SOL | n=30 | -50% | -61% | -73% | -78% | -0.35 | 66 |
| Momentum | SUI | n=60 | -39% | -29% | -85% | -89% | 0.03 | 46 |
| Momentum | UNI | n=30 | -11% | -59% | -79% | -87% | 0.28 | 60 |
| Momentum | XLM | n=30 | -55% | +33% | -88% | -81% | -0.09 | 84 |
| Momentum | XRP | n=14 | -33% | +61% | -86% | -79% | 0.01 | 120 |
| Moving-average cross | AAVE | fast=50, slow=200 | -26% | -10% | -76% | -84% | 0.18 | 6 |
| Moving-average cross | ADA | fast=10, slow=50 | -2% | -70% | -65% | -90% | 0.23 | 24 |
| Moving-average cross | ATOM | fast=10, slow=50 | -74% | -85% | -83% | -91% | -0.91 | 32 |
| Moving-average cross | AVAX | fast=10, slow=100 | -20% | -80% | -63% | -90% | 0.13 | 12 |
| Moving-average cross | BCH | fast=20, slow=200 | -55% | -52% | -63% | -76% | -0.52 | 12 |
| Moving-average cross | BTC | fast=10, slow=200 | -33% | -25% | -38% | -66% | -0.37 | 14 |
| Moving-average cross | DOGE | fast=50, slow=200 | -48% | -62% | -78% | -90% | -0.20 | 8 |
| Moving-average cross | DOT | fast=10, slow=50 | -75% | -92% | -83% | -95% | -0.81 | 28 |
| Moving-average cross | ETH | fast=10, slow=200 | -43% | -58% | -50% | -73% | -0.40 | 10 |
| Moving-average cross | LINK | fast=20, slow=100 | +26% | -51% | -54% | -76% | 0.45 | 10 |
| Moving-average cross | LTC | fast=10, slow=200 | -23% | -47% | -57% | -76% | 0.04 | 10 |
| Moving-average cross | NEAR | fast=20, slow=200 | -56% | -53% | -73% | -88% | -0.19 | 11 |
| Moving-average cross | SHIB | fast=20, slow=100 | -51% | -81% | -75% | -91% | -0.46 | 14 |
| Moving-average cross | SOL | fast=10, slow=50 | -15% | -61% | -57% | -78% | 0.10 | 24 |
| Moving-average cross | SUI | fast=10, slow=50 | +12% | -29% | -81% | -89% | 0.40 | 24 |
| Moving-average cross | UNI | fast=10, slow=50 | +128% | -59% | -58% | -87% | 0.83 | 16 |
| Moving-average cross | XLM | fast=10, slow=50 | -18% | +33% | -80% | -81% | 0.22 | 28 |
| Moving-average cross | XRP | fast=20, slow=50 | +64% | +61% | -55% | -79% | 0.63 | 18 |
| Price above moving average | AAVE | n=20 | -89% | -10% | -92% | -84% | -1.03 | 128 |
| Price above moving average | ADA | n=50 | -56% | -70% | -83% | -90% | -0.32 | 66 |
| Price above moving average | ATOM | n=100 | -69% | -85% | -83% | -91% | -0.75 | 44 |
| Price above moving average | AVAX | n=20 | -85% | -80% | -91% | -90% | -1.11 | 116 |
| Price above moving average | BCH | n=200 | -77% | -52% | -81% | -76% | -1.10 | 46 |
| Price above moving average | BTC | n=200 | -20% | -25% | -37% | -66% | -0.14 | 30 |
| Price above moving average | DOGE | n=200 | -37% | -62% | -80% | -90% | -0.08 | 22 |
| Price above moving average | DOT | n=50 | -73% | -92% | -88% | -95% | -0.76 | 56 |
| Price above moving average | ETH | n=200 | -25% | -58% | -46% | -73% | -0.11 | 22 |
| Price above moving average | LINK | n=20 | -73% | -51% | -86% | -76% | -0.57 | 104 |
| Price above moving average | LTC | n=20 | -82% | -47% | -88% | -76% | -1.10 | 116 |
| Price above moving average | NEAR | n=50 | -28% | -53% | -79% | -88% | 0.16 | 46 |
| Price above moving average | SHIB | n=20 | -89% | -81% | -91% | -91% | -1.43 | 120 |
| Price above moving average | SOL | n=50 | -51% | -61% | -69% | -78% | -0.36 | 56 |
| Price above moving average | SUI | n=100 | +13% | -29% | -71% | -89% | 0.40 | 42 |
| Price above moving average | UNI | n=50 | +5% | -59% | -72% | -87% | 0.35 | 48 |
| Price above moving average | XLM | n=50 | -11% | +33% | -79% | -81% | 0.28 | 70 |
| Price above moving average | XRP | n=200 | +60% | +61% | -60% | -79% | 0.61 | 24 |
| RSI dip-buying | AAVE | low=20, high=75 | +93% | -10% | -15% | -84% | 1.13 | 2 |
| RSI dip-buying | ADA | low=25, high=55 | -19% | -70% | -35% | -90% | -0.10 | 7 |
| RSI dip-buying | ATOM | low=20, high=75 | +49% | -85% | -9% | -91% | 1.15 | 2 |
| RSI dip-buying | AVAX | low=30, high=65 | -47% | -80% | -76% | -90% | -0.14 | 13 |
| RSI dip-buying | BCH | low=25, high=65 | -32% | -52% | -50% | -76% | -0.30 | 3 |
| RSI dip-buying | BTC | low=20, high=75 | -16% | -25% | -42% | -66% | -0.16 | 3 |
| RSI dip-buying | DOGE | low=25, high=65 | -15% | -62% | -36% | -90% | -0.08 | 5 |
| RSI dip-buying | DOT | low=20, high=75 | -7% | -92% | -32% | -95% | 0.01 | 3 |
| RSI dip-buying | ETH | low=20, high=65 | +10% | -58% | -28% | -73% | 0.28 | 5 |
| RSI dip-buying | LINK | low=25, high=65 | +56% | -51% | -22% | -76% | 0.72 | 7 |
| RSI dip-buying | LTC | low=30, high=65 | -0% | -47% | -41% | -76% | 0.17 | 9 |
| RSI dip-buying | NEAR | low=35, high=75 | -18% | -53% | -79% | -88% | 0.32 | 9 |
| RSI dip-buying | SHIB | low=20, high=65 | +5% | -81% | -18% | -91% | 0.22 | 2 |
| RSI dip-buying | SOL | low=20, high=75 | -20% | -61% | -36% | -78% | -0.13 | 3 |
| RSI dip-buying | SUI | low=30, high=55 | -40% | -29% | -69% | -89% | -0.12 | 13 |
| RSI dip-buying | UNI | low=25, high=75 | +232% | -59% | -27% | -87% | 1.22 | 6 |
| RSI dip-buying | XLM | low=30, high=65 | +37% | +33% | -52% | -81% | 0.51 | 11 |
| RSI dip-buying | XRP | low=35, high=75 | -44% | +61% | -73% | -79% | -0.11 | 9 |
