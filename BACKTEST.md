# Coinbase strategy backtest

Daily candles for 18 coins. Settings picked on data before **2024-07-01**, then judged on **2024-07-01 to 2026-12-19** (901 days), which they never saw. Every buy and sell pays 0.95% (Coinbase US taker fee plus slippage).

Benchmark: an equal-weight basket of all coins returned **-40%** over the test period (worst drop -78%).

## Each strategy, averaged over all coins (test period only)

| Strategy | Avg return | Avg buy-and-hold | Beat holding on | Avg worst drop (vs holding) | Trades per coin |
|---|---|---|---|---|---|
| Moving-average cross | -17% | -43% | 67% of coins | -66% (-84%) | 17 |
| Price above moving average | -44% | -43% | 56% of coins | -76% (-84%) | 64 |
| Breakout (Donchian) | -15% | -43% | 67% of coins | -66% (-84%) | 18 |
| Momentum | -55% | -43% | 39% of coins | -80% (-84%) | 72 |
| RSI dip-buying | +16% | -43% | 89% of coins | -42% (-84%) | 6 |
| Bollinger dip-buying | -21% | -43% | 67% of coins | -50% (-84%) | 13 |

## Every coin and strategy (test period)

| Strategy | Coin | Settings (picked on training data) | Return | Holding | Worst drop | Holding drop | Sharpe | Trades |
|---|---|---|---|---|---|---|---|---|
| Bollinger dip-buying | AAVE | n=50, k=2.5 | +25% | -3% | -40% | -84% | 0.43 | 8 |
| Bollinger dip-buying | ADA | n=50, k=2.5 | +1% | -67% | -63% | -90% | 0.27 | 12 |
| Bollinger dip-buying | ATOM | n=20, k=2.0 | -52% | -86% | -55% | -91% | -0.46 | 27 |
| Bollinger dip-buying | AVAX | n=50, k=2.5 | -25% | -79% | -44% | -90% | -0.09 | 10 |
| Bollinger dip-buying | BCH | n=50, k=2.5 | -46% | -53% | -64% | -76% | -0.38 | 11 |
| Bollinger dip-buying | BTC | n=20, k=2.5 | -32% | -26% | -46% | -66% | -0.45 | 17 |
| Bollinger dip-buying | DOGE | n=50, k=1.5 | -69% | -60% | -80% | -91% | -0.54 | 17 |
| Bollinger dip-buying | DOT | n=50, k=2.5 | -56% | -91% | -64% | -95% | -0.37 | 15 |
| Bollinger dip-buying | ETH | n=20, k=2.0 | -73% | -55% | -76% | -73% | -0.97 | 32 |
| Bollinger dip-buying | LINK | n=50, k=2.5 | -26% | -45% | -52% | -76% | -0.16 | 8 |
| Bollinger dip-buying | LTC | n=50, k=2.5 | +0% | -42% | -28% | -76% | 0.17 | 12 |
| Bollinger dip-buying | NEAR | n=50, k=2.5 | +31% | -54% | -40% | -88% | 0.47 | 8 |
| Bollinger dip-buying | SHIB | n=20, k=2.5 | -0% | -81% | -35% | -91% | 0.14 | 13 |
| Bollinger dip-buying | SOL | n=50, k=2.5 | -25% | -59% | -33% | -79% | -0.28 | 5 |
| Bollinger dip-buying | SUI | n=20, k=2.5 | -43% | -25% | -57% | -90% | -0.46 | 9 |
| Bollinger dip-buying | UNI | n=50, k=2.5 | +7% | -51% | -60% | -87% | 0.33 | 11 |
| Bollinger dip-buying | XLM | n=20, k=2.5 | +17% | +31% | -36% | -81% | 0.39 | 16 |
| Bollinger dip-buying | XRP | n=50, k=2.5 | -7% | +65% | -32% | -79% | 0.08 | 9 |
| Breakout (Donchian) | AAVE | entry=20, exit_=10 | -27% | -3% | -73% | -84% | 0.08 | 28 |
| Breakout (Donchian) | ADA | entry=20, exit_=10 | -68% | -67% | -83% | -90% | -0.70 | 30 |
| Breakout (Donchian) | ATOM | entry=20, exit_=10 | -55% | -86% | -66% | -91% | -0.51 | 20 |
| Breakout (Donchian) | AVAX | entry=55, exit_=10 | -24% | -79% | -63% | -90% | -0.03 | 10 |
| Breakout (Donchian) | BCH | entry=20, exit_=10 | -66% | -53% | -67% | -76% | -0.74 | 24 |
| Breakout (Donchian) | BTC | entry=20, exit_=10 | -9% | -26% | -38% | -66% | -0.01 | 26 |
| Breakout (Donchian) | DOGE | entry=100, exit_=50 | -33% | -60% | -75% | -91% | -0.01 | 6 |
| Breakout (Donchian) | DOT | entry=20, exit_=10 | -46% | -91% | -80% | -95% | -0.30 | 22 |
| Breakout (Donchian) | ETH | entry=100, exit_=50 | -36% | -55% | -51% | -73% | -0.27 | 8 |
| Breakout (Donchian) | LINK | entry=20, exit_=10 | -53% | -45% | -66% | -76% | -0.32 | 30 |
| Breakout (Donchian) | LTC | entry=55, exit_=50 | -57% | -42% | -78% | -76% | -0.36 | 12 |
| Breakout (Donchian) | NEAR | entry=55, exit_=50 | -71% | -54% | -84% | -88% | -0.42 | 12 |
| Breakout (Donchian) | SHIB | entry=20, exit_=10 | -76% | -81% | -81% | -91% | -1.09 | 28 |
| Breakout (Donchian) | SOL | entry=55, exit_=10 | -46% | -59% | -61% | -79% | -0.61 | 18 |
| Breakout (Donchian) | SUI | entry=55, exit_=20 | +15% | -25% | -65% | -90% | 0.37 | 12 |
| Breakout (Donchian) | UNI | entry=20, exit_=10 | +19% | -51% | -64% | -87% | 0.41 | 20 |
| Breakout (Donchian) | XLM | entry=55, exit_=20 | +72% | +31% | -66% | -81% | 0.62 | 10 |
| Breakout (Donchian) | XRP | entry=55, exit_=10 | +286% | +65% | -25% | -79% | 1.37 | 8 |
| Momentum | AAVE | n=14 | -77% | -3% | -84% | -84% | -0.55 | 105 |
| Momentum | ADA | n=30 | -81% | -67% | -92% | -90% | -0.92 | 72 |
| Momentum | ATOM | n=30 | -78% | -86% | -87% | -91% | -1.07 | 64 |
| Momentum | AVAX | n=14 | -74% | -79% | -81% | -90% | -0.65 | 119 |
| Momentum | BCH | n=180 | -74% | -53% | -77% | -76% | -0.78 | 44 |
| Momentum | BTC | n=30 | -54% | -26% | -64% | -66% | -0.91 | 86 |
| Momentum | DOGE | n=30 | -50% | -60% | -82% | -91% | -0.19 | 80 |
| Momentum | DOT | n=90 | -56% | -91% | -81% | -95% | -0.38 | 28 |
| Momentum | ETH | n=180 | -84% | -55% | -84% | -73% | -1.53 | 44 |
| Momentum | LINK | n=30 | -60% | -45% | -80% | -76% | -0.34 | 88 |
| Momentum | LTC | n=90 | +20% | -42% | -45% | -76% | 0.40 | 24 |
| Momentum | NEAR | n=30 | -58% | -54% | -87% | -88% | -0.15 | 68 |
| Momentum | SHIB | n=14 | -82% | -81% | -86% | -91% | -1.03 | 105 |
| Momentum | SOL | n=30 | -50% | -59% | -73% | -79% | -0.34 | 66 |
| Momentum | SUI | n=60 | -39% | -25% | -85% | -90% | 0.03 | 46 |
| Momentum | UNI | n=30 | -11% | -51% | -79% | -87% | 0.28 | 60 |
| Momentum | XLM | n=30 | -55% | +31% | -88% | -81% | -0.09 | 84 |
| Momentum | XRP | n=14 | -32% | +65% | -86% | -79% | 0.02 | 121 |
| Moving-average cross | AAVE | fast=50, slow=200 | -26% | -3% | -76% | -84% | 0.18 | 6 |
| Moving-average cross | ADA | fast=10, slow=50 | -2% | -67% | -65% | -90% | 0.23 | 24 |
| Moving-average cross | ATOM | fast=10, slow=50 | -74% | -86% | -83% | -91% | -0.90 | 32 |
| Moving-average cross | AVAX | fast=10, slow=100 | -20% | -79% | -63% | -90% | 0.13 | 12 |
| Moving-average cross | BCH | fast=20, slow=200 | -55% | -53% | -63% | -76% | -0.52 | 12 |
| Moving-average cross | BTC | fast=10, slow=200 | -33% | -26% | -38% | -66% | -0.37 | 14 |
| Moving-average cross | DOGE | fast=50, slow=200 | -48% | -60% | -78% | -91% | -0.20 | 8 |
| Moving-average cross | DOT | fast=10, slow=50 | -75% | -91% | -83% | -95% | -0.81 | 28 |
| Moving-average cross | ETH | fast=10, slow=200 | -43% | -55% | -50% | -73% | -0.40 | 10 |
| Moving-average cross | LINK | fast=20, slow=100 | +26% | -45% | -54% | -76% | 0.45 | 10 |
| Moving-average cross | LTC | fast=10, slow=200 | -23% | -42% | -57% | -76% | 0.04 | 10 |
| Moving-average cross | NEAR | fast=20, slow=200 | -59% | -54% | -73% | -88% | -0.23 | 12 |
| Moving-average cross | SHIB | fast=20, slow=100 | -51% | -81% | -75% | -91% | -0.46 | 14 |
| Moving-average cross | SOL | fast=10, slow=50 | -15% | -59% | -57% | -79% | 0.10 | 24 |
| Moving-average cross | SUI | fast=10, slow=50 | +12% | -25% | -81% | -90% | 0.40 | 24 |
| Moving-average cross | UNI | fast=10, slow=50 | +128% | -51% | -58% | -87% | 0.82 | 16 |
| Moving-average cross | XLM | fast=10, slow=50 | -18% | +31% | -80% | -81% | 0.22 | 28 |
| Moving-average cross | XRP | fast=20, slow=50 | +64% | +65% | -55% | -79% | 0.63 | 18 |
| Price above moving average | AAVE | n=20 | -88% | -3% | -92% | -84% | -1.00 | 129 |
| Price above moving average | ADA | n=50 | -56% | -67% | -83% | -90% | -0.32 | 66 |
| Price above moving average | ATOM | n=100 | -69% | -86% | -83% | -91% | -0.75 | 44 |
| Price above moving average | AVAX | n=20 | -85% | -79% | -91% | -90% | -1.08 | 117 |
| Price above moving average | BCH | n=200 | -77% | -53% | -81% | -76% | -1.09 | 46 |
| Price above moving average | BTC | n=200 | -20% | -26% | -37% | -66% | -0.14 | 30 |
| Price above moving average | DOGE | n=200 | -37% | -60% | -80% | -91% | -0.08 | 22 |
| Price above moving average | DOT | n=50 | -73% | -91% | -88% | -95% | -0.75 | 56 |
| Price above moving average | ETH | n=200 | -25% | -55% | -46% | -73% | -0.11 | 22 |
| Price above moving average | LINK | n=20 | -73% | -45% | -86% | -76% | -0.57 | 105 |
| Price above moving average | LTC | n=20 | -81% | -42% | -88% | -76% | -1.03 | 117 |
| Price above moving average | NEAR | n=50 | -28% | -54% | -79% | -88% | 0.16 | 46 |
| Price above moving average | SHIB | n=20 | -89% | -81% | -91% | -91% | -1.43 | 120 |
| Price above moving average | SOL | n=50 | -51% | -59% | -69% | -79% | -0.36 | 56 |
| Price above moving average | SUI | n=100 | +13% | -25% | -71% | -90% | 0.39 | 42 |
| Price above moving average | UNI | n=50 | +5% | -51% | -72% | -87% | 0.35 | 48 |
| Price above moving average | XLM | n=50 | -11% | +31% | -79% | -81% | 0.28 | 70 |
| Price above moving average | XRP | n=200 | +60% | +65% | -60% | -79% | 0.61 | 24 |
| RSI dip-buying | AAVE | low=20, high=75 | +93% | -3% | -15% | -84% | 1.12 | 2 |
| RSI dip-buying | ADA | low=25, high=55 | -13% | -67% | -37% | -90% | 0.00 | 7 |
| RSI dip-buying | ATOM | low=20, high=75 | +49% | -86% | -9% | -91% | 1.15 | 2 |
| RSI dip-buying | AVAX | low=30, high=65 | -43% | -79% | -76% | -90% | -0.09 | 13 |
| RSI dip-buying | BCH | low=25, high=65 | -32% | -53% | -50% | -76% | -0.31 | 3 |
| RSI dip-buying | BTC | low=20, high=75 | -17% | -26% | -42% | -66% | -0.17 | 3 |
| RSI dip-buying | DOGE | low=25, high=65 | -10% | -60% | -37% | -91% | 0.00 | 5 |
| RSI dip-buying | DOT | low=20, high=75 | +2% | -91% | -32% | -95% | 0.17 | 3 |
| RSI dip-buying | ETH | low=20, high=65 | +18% | -55% | -28% | -73% | 0.39 | 5 |
| RSI dip-buying | LINK | low=25, high=65 | +73% | -45% | -22% | -76% | 0.84 | 7 |
| RSI dip-buying | LTC | low=30, high=65 | +10% | -42% | -41% | -76% | 0.28 | 9 |
| RSI dip-buying | NEAR | low=35, high=75 | -19% | -54% | -79% | -88% | 0.31 | 9 |
| RSI dip-buying | SHIB | low=20, high=65 | +5% | -81% | -18% | -91% | 0.22 | 2 |
| RSI dip-buying | SOL | low=20, high=75 | -16% | -59% | -39% | -79% | -0.06 | 3 |
| RSI dip-buying | SUI | low=30, high=55 | -37% | -25% | -71% | -90% | -0.08 | 13 |
| RSI dip-buying | UNI | low=25, high=75 | +232% | -51% | -27% | -87% | 1.21 | 6 |
| RSI dip-buying | XLM | low=30, high=65 | +34% | +31% | -52% | -81% | 0.49 | 11 |
| RSI dip-buying | XRP | low=35, high=75 | -42% | +65% | -73% | -79% | -0.10 | 9 |
