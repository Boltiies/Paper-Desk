# Coinbase strategy backtest

Daily candles for 18 coins. Settings picked on data before **2024-07-01**, then judged on **2024-07-01 to 2026-12-26** (908 days), which they never saw. Every buy and sell pays 0.95% (Coinbase US taker fee plus slippage).

Benchmark: an equal-weight basket of all coins returned **-42%** over the test period (worst drop -78%).

## Each strategy, averaged over all coins (test period only)

| Strategy | Avg return | Avg buy-and-hold | Beat holding on | Avg worst drop (vs holding) | Trades per coin |
|---|---|---|---|---|---|
| Moving-average cross | -17% | -44% | 67% of coins | -66% (-84%) | 17 |
| Price above moving average | -44% | -44% | 56% of coins | -76% (-84%) | 65 |
| Breakout (Donchian) | -15% | -44% | 72% of coins | -66% (-84%) | 18 |
| Momentum | -56% | -44% | 39% of coins | -80% (-84%) | 73 |
| RSI dip-buying | +14% | -44% | 89% of coins | -42% (-84%) | 6 |
| Bollinger dip-buying | -21% | -44% | 67% of coins | -50% (-84%) | 14 |

## Every coin and strategy (test period)

| Strategy | Coin | Settings (picked on training data) | Return | Holding | Worst drop | Holding drop | Sharpe | Trades |
|---|---|---|---|---|---|---|---|---|
| Bollinger dip-buying | AAVE | n=50, k=2.5 | +25% | -4% | -40% | -84% | 0.43 | 8 |
| Bollinger dip-buying | ADA | n=50, k=2.5 | +1% | -69% | -63% | -90% | 0.26 | 12 |
| Bollinger dip-buying | ATOM | n=20, k=2.0 | -54% | -86% | -56% | -91% | -0.48 | 27 |
| Bollinger dip-buying | AVAX | n=50, k=2.5 | -25% | -80% | -44% | -90% | -0.09 | 10 |
| Bollinger dip-buying | BCH | n=50, k=2.5 | -46% | -52% | -64% | -76% | -0.36 | 11 |
| Bollinger dip-buying | BTC | n=20, k=2.5 | -31% | -22% | -46% | -66% | -0.43 | 18 |
| Bollinger dip-buying | DOGE | n=50, k=1.5 | -69% | -61% | -80% | -91% | -0.55 | 17 |
| Bollinger dip-buying | DOT | n=50, k=2.5 | -60% | -92% | -64% | -95% | -0.43 | 15 |
| Bollinger dip-buying | ETH | n=20, k=2.0 | -73% | -55% | -76% | -73% | -0.97 | 32 |
| Bollinger dip-buying | LINK | n=50, k=2.5 | -26% | -46% | -52% | -76% | -0.16 | 8 |
| Bollinger dip-buying | LTC | n=50, k=2.5 | +0% | -44% | -28% | -76% | 0.17 | 12 |
| Bollinger dip-buying | NEAR | n=50, k=2.5 | +31% | -58% | -40% | -88% | 0.47 | 8 |
| Bollinger dip-buying | SHIB | n=20, k=2.5 | -1% | -82% | -35% | -91% | 0.13 | 14 |
| Bollinger dip-buying | SOL | n=50, k=2.5 | -26% | -59% | -33% | -79% | -0.28 | 5 |
| Bollinger dip-buying | SUI | n=20, k=2.5 | -43% | -30% | -57% | -90% | -0.47 | 10 |
| Bollinger dip-buying | UNI | n=50, k=2.5 | +7% | -51% | -60% | -87% | 0.33 | 11 |
| Bollinger dip-buying | XLM | n=20, k=2.5 | +17% | +25% | -36% | -81% | 0.39 | 16 |
| Bollinger dip-buying | XRP | n=50, k=2.5 | -6% | +67% | -32% | -79% | 0.10 | 9 |
| Breakout (Donchian) | AAVE | entry=20, exit_=10 | -27% | -4% | -73% | -84% | 0.08 | 28 |
| Breakout (Donchian) | ADA | entry=20, exit_=10 | -68% | -69% | -83% | -90% | -0.70 | 30 |
| Breakout (Donchian) | ATOM | entry=20, exit_=10 | -55% | -86% | -66% | -91% | -0.51 | 20 |
| Breakout (Donchian) | AVAX | entry=55, exit_=10 | -24% | -80% | -63% | -90% | -0.03 | 10 |
| Breakout (Donchian) | BCH | entry=20, exit_=10 | -66% | -52% | -67% | -76% | -0.74 | 24 |
| Breakout (Donchian) | BTC | entry=20, exit_=10 | -9% | -22% | -38% | -66% | -0.01 | 26 |
| Breakout (Donchian) | DOGE | entry=100, exit_=50 | -33% | -61% | -75% | -91% | -0.01 | 6 |
| Breakout (Donchian) | DOT | entry=20, exit_=10 | -46% | -92% | -80% | -95% | -0.30 | 22 |
| Breakout (Donchian) | ETH | entry=100, exit_=50 | -36% | -55% | -51% | -73% | -0.27 | 8 |
| Breakout (Donchian) | LINK | entry=20, exit_=10 | -53% | -46% | -66% | -76% | -0.32 | 30 |
| Breakout (Donchian) | LTC | entry=55, exit_=50 | -57% | -44% | -78% | -76% | -0.36 | 12 |
| Breakout (Donchian) | NEAR | entry=55, exit_=50 | -71% | -58% | -84% | -88% | -0.42 | 12 |
| Breakout (Donchian) | SHIB | entry=20, exit_=10 | -76% | -82% | -81% | -91% | -1.08 | 28 |
| Breakout (Donchian) | SOL | entry=55, exit_=10 | -46% | -59% | -61% | -79% | -0.60 | 18 |
| Breakout (Donchian) | SUI | entry=55, exit_=20 | +15% | -30% | -65% | -90% | 0.37 | 12 |
| Breakout (Donchian) | UNI | entry=20, exit_=10 | +19% | -51% | -64% | -87% | 0.40 | 20 |
| Breakout (Donchian) | XLM | entry=55, exit_=20 | +72% | +25% | -66% | -81% | 0.61 | 10 |
| Breakout (Donchian) | XRP | entry=55, exit_=10 | +286% | +67% | -25% | -79% | 1.37 | 8 |
| Momentum | AAVE | n=14 | -78% | -4% | -84% | -84% | -0.58 | 107 |
| Momentum | ADA | n=30 | -81% | -69% | -92% | -90% | -0.92 | 72 |
| Momentum | ATOM | n=30 | -78% | -86% | -87% | -91% | -1.07 | 64 |
| Momentum | AVAX | n=14 | -75% | -80% | -81% | -90% | -0.69 | 119 |
| Momentum | BCH | n=180 | -74% | -52% | -77% | -76% | -0.78 | 44 |
| Momentum | BTC | n=30 | -54% | -22% | -64% | -66% | -0.91 | 86 |
| Momentum | DOGE | n=30 | -50% | -61% | -82% | -91% | -0.19 | 80 |
| Momentum | DOT | n=90 | -56% | -92% | -81% | -95% | -0.38 | 28 |
| Momentum | ETH | n=180 | -84% | -55% | -84% | -73% | -1.54 | 45 |
| Momentum | LINK | n=30 | -60% | -46% | -80% | -76% | -0.34 | 88 |
| Momentum | LTC | n=90 | +20% | -44% | -45% | -76% | 0.40 | 24 |
| Momentum | NEAR | n=30 | -58% | -58% | -87% | -88% | -0.15 | 68 |
| Momentum | SHIB | n=14 | -83% | -82% | -86% | -91% | -1.05 | 106 |
| Momentum | SOL | n=30 | -50% | -59% | -73% | -79% | -0.34 | 66 |
| Momentum | SUI | n=60 | -39% | -30% | -85% | -90% | 0.03 | 46 |
| Momentum | UNI | n=30 | -11% | -51% | -79% | -87% | 0.28 | 60 |
| Momentum | XLM | n=30 | -55% | +25% | -88% | -81% | -0.09 | 84 |
| Momentum | XRP | n=14 | -37% | +67% | -86% | -79% | -0.03 | 123 |
| Moving-average cross | AAVE | fast=50, slow=200 | -26% | -4% | -76% | -84% | 0.18 | 6 |
| Moving-average cross | ADA | fast=10, slow=50 | -2% | -69% | -65% | -90% | 0.23 | 24 |
| Moving-average cross | ATOM | fast=10, slow=50 | -74% | -86% | -83% | -91% | -0.90 | 32 |
| Moving-average cross | AVAX | fast=10, slow=100 | -20% | -80% | -63% | -90% | 0.13 | 12 |
| Moving-average cross | BCH | fast=20, slow=200 | -55% | -52% | -63% | -76% | -0.52 | 12 |
| Moving-average cross | BTC | fast=10, slow=200 | -33% | -22% | -38% | -66% | -0.37 | 14 |
| Moving-average cross | DOGE | fast=50, slow=200 | -48% | -61% | -78% | -91% | -0.20 | 8 |
| Moving-average cross | DOT | fast=10, slow=50 | -75% | -92% | -83% | -95% | -0.81 | 28 |
| Moving-average cross | ETH | fast=10, slow=200 | -43% | -55% | -50% | -73% | -0.40 | 10 |
| Moving-average cross | LINK | fast=20, slow=100 | +26% | -46% | -54% | -76% | 0.45 | 10 |
| Moving-average cross | LTC | fast=10, slow=200 | -23% | -44% | -57% | -76% | 0.04 | 10 |
| Moving-average cross | NEAR | fast=20, slow=200 | -59% | -58% | -73% | -88% | -0.23 | 12 |
| Moving-average cross | SHIB | fast=20, slow=100 | -51% | -82% | -75% | -91% | -0.46 | 14 |
| Moving-average cross | SOL | fast=10, slow=50 | -15% | -59% | -57% | -79% | 0.10 | 24 |
| Moving-average cross | SUI | fast=10, slow=50 | +12% | -30% | -81% | -90% | 0.40 | 24 |
| Moving-average cross | UNI | fast=10, slow=50 | +128% | -51% | -58% | -87% | 0.82 | 16 |
| Moving-average cross | XLM | fast=10, slow=50 | -18% | +25% | -80% | -81% | 0.22 | 28 |
| Moving-average cross | XRP | fast=20, slow=50 | +64% | +67% | -55% | -79% | 0.62 | 18 |
| Price above moving average | AAVE | n=20 | -89% | -4% | -92% | -84% | -1.00 | 129 |
| Price above moving average | ADA | n=50 | -56% | -69% | -83% | -90% | -0.32 | 66 |
| Price above moving average | ATOM | n=100 | -69% | -86% | -83% | -91% | -0.75 | 44 |
| Price above moving average | AVAX | n=20 | -86% | -80% | -91% | -90% | -1.15 | 119 |
| Price above moving average | BCH | n=200 | -77% | -52% | -81% | -76% | -1.09 | 46 |
| Price above moving average | BTC | n=200 | -20% | -22% | -37% | -66% | -0.14 | 30 |
| Price above moving average | DOGE | n=200 | -37% | -61% | -80% | -91% | -0.08 | 22 |
| Price above moving average | DOT | n=50 | -73% | -92% | -88% | -95% | -0.75 | 56 |
| Price above moving average | ETH | n=200 | -25% | -55% | -46% | -73% | -0.11 | 22 |
| Price above moving average | LINK | n=20 | -73% | -46% | -86% | -76% | -0.57 | 105 |
| Price above moving average | LTC | n=20 | -81% | -44% | -88% | -76% | -1.05 | 117 |
| Price above moving average | NEAR | n=50 | -28% | -58% | -79% | -88% | 0.15 | 46 |
| Price above moving average | SHIB | n=20 | -90% | -82% | -92% | -91% | -1.48 | 124 |
| Price above moving average | SOL | n=50 | -51% | -59% | -69% | -79% | -0.36 | 56 |
| Price above moving average | SUI | n=100 | +13% | -30% | -71% | -90% | 0.39 | 42 |
| Price above moving average | UNI | n=50 | +5% | -51% | -72% | -87% | 0.35 | 48 |
| Price above moving average | XLM | n=50 | -11% | +25% | -79% | -81% | 0.28 | 70 |
| Price above moving average | XRP | n=200 | +60% | +67% | -60% | -79% | 0.60 | 24 |
| RSI dip-buying | AAVE | low=20, high=75 | +93% | -4% | -15% | -84% | 1.12 | 2 |
| RSI dip-buying | ADA | low=25, high=55 | -17% | -69% | -37% | -90% | -0.05 | 7 |
| RSI dip-buying | ATOM | low=20, high=75 | +49% | -86% | -9% | -91% | 1.15 | 2 |
| RSI dip-buying | AVAX | low=30, high=65 | -47% | -80% | -76% | -90% | -0.13 | 13 |
| RSI dip-buying | BCH | low=25, high=65 | -32% | -52% | -50% | -76% | -0.30 | 3 |
| RSI dip-buying | BTC | low=20, high=75 | -13% | -22% | -42% | -66% | -0.09 | 3 |
| RSI dip-buying | DOGE | low=25, high=65 | -13% | -61% | -37% | -91% | -0.03 | 5 |
| RSI dip-buying | DOT | low=20, high=75 | -7% | -92% | -32% | -95% | 0.03 | 3 |
| RSI dip-buying | ETH | low=20, high=65 | +19% | -55% | -28% | -73% | 0.40 | 5 |
| RSI dip-buying | LINK | low=25, high=65 | +71% | -46% | -22% | -76% | 0.82 | 7 |
| RSI dip-buying | LTC | low=30, high=65 | +5% | -44% | -41% | -76% | 0.24 | 9 |
| RSI dip-buying | NEAR | low=35, high=75 | -25% | -58% | -79% | -88% | 0.27 | 9 |
| RSI dip-buying | SHIB | low=20, high=65 | +5% | -82% | -18% | -91% | 0.22 | 2 |
| RSI dip-buying | SOL | low=20, high=75 | -16% | -59% | -39% | -79% | -0.06 | 3 |
| RSI dip-buying | SUI | low=30, high=55 | -41% | -30% | -71% | -90% | -0.13 | 13 |
| RSI dip-buying | UNI | low=25, high=75 | +232% | -51% | -27% | -87% | 1.21 | 6 |
| RSI dip-buying | XLM | low=30, high=65 | +29% | +25% | -52% | -81% | 0.44 | 11 |
| RSI dip-buying | XRP | low=35, high=75 | -42% | +67% | -73% | -79% | -0.08 | 9 |
