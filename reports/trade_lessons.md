# Trade lessons

What winning and losing trades had in common at the moment of buying. Analysis only: a pattern becomes a rule only after it is added as a fixed strategy variant and passes the weekly walk-forward test.

## Real paper trades

All simulated trades so far, updated after every session.

* Trades: 35; winners: 14.3%; total net after costs: -2.407 USD
* Average price move before costs: -0.48% per trade; average costs: 0.61% per trade
* How trades ended: stop 25, window_end 8, target 2

**What stands out** (groups of at least 5 trades):

* Minutes after the open: best when **45 to 60** (12 trades, 17% winners, avg -0.061 USD), worst when **30 to 45** (6 trades, 0% winners, avg -0.088 USD)
* Stock's gain since the open, %: best when **1 to 2** (6 trades, 17% winners, avg -0.051 USD), worst when **0 to 1** (8 trades, 12% winners, avg -0.076 USD)
* Volume vs normal (x): best when **1.5 to 2** (9 trades, 22% winners, avg -0.051 USD), worst when **3 to 5** (6 trades, 0% winners, avg -0.108 USD)
* Price above VWAP, in ATRs: best when **1 to 2** (7 trades, 14% winners, avg -0.061 USD), worst when **2 to 3** (5 trades, 0% winners, avg -0.092 USD)
* Volatility: 1-min ATR as % of price: best when **0.5 or more** (10 trades, 20% winners, avg -0.050 USD), worst when **0.3 to 0.5** (24 trades, 12% winners, avg -0.075 USD)
* Market (SPY) since the open, %: best when **-0.3 to 0** (5 trades, 20% winners, avg -0.034 USD), worst when **0.3 or more** (18 trades, 11% winners, avg -0.076 USD)
* Costs as % of the trade: best when **0.3 to 0.5** (8 trades, 25% winners, avg -0.061 USD), worst when **0.5 to 0.75** (23 trades, 13% winners, avg -0.065 USD)
* Share price, USD: best when **0 to 3** (5 trades, 40% winners, avg -0.018 USD), worst when **8 to 12** (6 trades, 0% winners, avg -0.120 USD)

<details><summary>Minutes after the open</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0 to 15 | 3 | 33 | -0.0450 | -0.1350 | -0.17 |
| 15 to 30 | 9 | 11 | -0.0759 | -0.6828 | -0.79 |
| 30 to 45 | 6 | 0 | -0.0883 | -0.5298 | -0.59 |
| 45 to 60 | 12 | 17 | -0.0613 | -0.7352 | -0.32 |
| 60 to 90 | 5 | 20 | -0.0649 | -0.3245 | -0.38 |

</details>

<details><summary>Stock's gain since the open, %</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0 to 1 | 8 | 12 | -0.0755 | -0.6041 | -0.40 |
| 1 to 2 | 6 | 17 | -0.0514 | -0.3083 | -0.20 |
| 2 to 3 | 1 | 0 | -0.1361 | -0.1361 | -1.07 |
| 3 to 5 | 15 | 13 | -0.0675 | -1.0120 | -0.38 |
| 5 or more | 5 | 20 | -0.0693 | -0.3467 | -1.13 |

</details>

<details><summary>Volume vs normal (x)</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 1.5 to 2 | 9 | 22 | -0.0507 | -0.4564 | -0.47 |
| 2 to 3 | 16 | 12 | -0.0761 | -1.2170 | -0.59 |
| 3 to 5 | 6 | 0 | -0.1080 | -0.6479 | -0.72 |
| 5 or more | 4 | 25 | -0.0215 | -0.0860 | +0.26 |

</details>

<details><summary>Price above VWAP, in ATRs</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0 to 1 | 4 | 25 | -0.0506 | -0.2023 | -0.18 |
| 1 to 2 | 7 | 14 | -0.0609 | -0.4262 | -0.37 |
| 2 to 3 | 5 | 0 | -0.0924 | -0.4621 | -1.07 |
| 3 or more | 19 | 16 | -0.0693 | -1.3167 | -0.44 |

</details>

<details><summary>Volatility: 1-min ATR as % of price</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0.2 to 0.3 | 1 | 0 | -0.1138 | -0.1138 | -0.81 |
| 0.3 to 0.5 | 24 | 12 | -0.0747 | -1.7926 | -0.43 |
| 0.5 or more | 10 | 20 | -0.0501 | -0.5008 | -0.58 |

</details>

<details><summary>Market (SPY) since the open, %</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| -0.3 to 0 | 5 | 20 | -0.0339 | -0.1696 | +0.07 |
| 0 to 0.3 | 12 | 17 | -0.0731 | -0.8774 | -0.42 |
| 0.3 or more | 18 | 11 | -0.0756 | -1.3603 | -0.68 |

</details>

<details><summary>Costs as % of the trade</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0.3 to 0.5 | 8 | 25 | -0.0614 | -0.4911 | -0.17 |
| 0.5 to 0.75 | 23 | 13 | -0.0650 | -1.4952 | -0.39 |
| 0.75 to 1 | 3 | 0 | -0.0988 | -0.2963 | -1.07 |
| 1 or more | 1 | 0 | -0.1247 | -0.1247 | -3.29 |

</details>

<details><summary>Share price, USD</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0 to 3 | 5 | 40 | -0.0178 | -0.0889 | +0.00 |
| 3 to 5 | 13 | 8 | -0.0796 | -1.0342 | -0.56 |
| 5 to 8 | 11 | 18 | -0.0512 | -0.5632 | -0.37 |
| 8 to 12 | 6 | 0 | -0.1202 | -0.7210 | -0.92 |

</details>

## Current strategy replayed on all stored history

Strategy `{"name": "orb", "params": {"or_minutes": 5, "rvol_min": 2.0, "target_r": 2.5, "stop_atr": 2.0, "last_entry_minute": 90, "market_filter": true}}` over 29 trading days, updated by the weekly review. Larger sample, so patterns here are more reliable than in the real trades.

* Trades: 27; winners: 40.7%; total net after costs: +0.019 USD
* Average price move before costs: +0.54% per trade; average costs: 0.56% per trade
* How trades ended: stop 13, target 7, window_end 7

**What stands out** (groups of at least 5 trades):

* Minutes after the open: best when **15 to 30** (9 trades, 56% winners, avg +0.039 USD), worst when **30 to 45** (7 trades, 29% winners, avg -0.065 USD)
* Stock's gain since the open, %: best when **1 to 2** (11 trades, 55% winners, avg +0.045 USD), worst when **0 to 1** (11 trades, 27% winners, avg -0.041 USD)
* Volume vs normal (x): best when **2 to 3** (15 trades, 53% winners, avg +0.043 USD), worst when **3 to 5** (7 trades, 14% winners, avg -0.089 USD)
* Price above VWAP, in ATRs: best when **1 to 2** (9 trades, 33% winners, avg +0.009 USD), worst when **3 or more** (10 trades, 40% winners, avg -0.021 USD)
* Volatility: 1-min ATR as % of price: best when **0.5 or more** (10 trades, 50% winners, avg +0.047 USD), worst when **0.3 to 0.5** (17 trades, 35% winners, avg -0.027 USD)
* Market (SPY) since the open, %: best when **0.3 or more** (13 trades, 46% winners, avg +0.013 USD), worst when **0 to 0.3** (11 trades, 36% winners, avg +0.005 USD)
* Costs as % of the trade: best when **0.3 to 0.5** (8 trades, 88% winners, avg +0.136 USD), worst when **0.5 to 0.75** (18 trades, 22% winners, avg -0.052 USD)
* Share price, USD: best when **5 to 8** (9 trades, 44% winners, avg +0.040 USD), worst when **3 to 5** (8 trades, 25% winners, avg -0.053 USD)

<details><summary>Minutes after the open</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0 to 15 | 3 | 33 | +0.0834 | +0.2501 | +1.75 |
| 15 to 30 | 9 | 56 | +0.0392 | +0.3525 | +1.06 |
| 30 to 45 | 7 | 29 | -0.0655 | -0.4582 | -0.34 |
| 45 to 60 | 4 | 50 | +0.0098 | +0.0393 | +0.71 |
| 60 to 90 | 4 | 25 | -0.0412 | -0.1647 | -0.15 |

</details>

<details><summary>Stock's gain since the open, %</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0 to 1 | 11 | 27 | -0.0409 | -0.4494 | -0.00 |
| 1 to 2 | 11 | 55 | +0.0445 | +0.4898 | +1.10 |
| 2 to 3 | 3 | 33 | -0.0456 | -0.1367 | -0.01 |
| 3 to 5 | 2 | 50 | +0.0576 | +0.1153 | +1.35 |

</details>

<details><summary>Volume vs normal (x)</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 2 to 3 | 15 | 53 | +0.0433 | +0.6494 | +1.10 |
| 3 to 5 | 7 | 14 | -0.0885 | -0.6197 | -0.62 |
| 5 or more | 5 | 40 | -0.0021 | -0.0106 | +0.52 |

</details>

<details><summary>Price above VWAP, in ATRs</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0 to 1 | 2 | 50 | +0.0684 | +0.1368 | +1.85 |
| 1 to 2 | 9 | 33 | +0.0087 | +0.0779 | +0.69 |
| 2 to 3 | 6 | 50 | +0.0017 | +0.0101 | +0.53 |
| 3 or more | 10 | 40 | -0.0206 | -0.2058 | +0.16 |

</details>

<details><summary>Volatility: 1-min ATR as % of price</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0.3 to 0.5 | 17 | 35 | -0.0265 | -0.4513 | +0.20 |
| 0.5 or more | 10 | 50 | +0.0470 | +0.4704 | +1.13 |

</details>

<details><summary>Market (SPY) since the open, %</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| below -0.3 | 1 | 100 | +0.0463 | +0.0463 | +0.98 |
| -0.3 to 0 | 2 | 0 | -0.1259 | -0.2518 | -1.13 |
| 0 to 0.3 | 11 | 36 | +0.0052 | +0.0569 | +0.57 |
| 0.3 or more | 13 | 46 | +0.0129 | +0.1677 | +0.75 |

</details>

<details><summary>Costs as % of the trade</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0.3 to 0.5 | 8 | 88 | +0.1356 | +1.0844 | +2.18 |
| 0.5 to 0.75 | 18 | 22 | -0.0521 | -0.9378 | -0.12 |
| 0.75 to 1 | 1 | 0 | -0.1276 | -0.1276 | -0.64 |

</details>

<details><summary>Share price, USD</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0 to 3 | 6 | 33 | -0.0161 | -0.0965 | +0.52 |
| 3 to 5 | 8 | 25 | -0.0533 | -0.4264 | -0.18 |
| 5 to 8 | 9 | 44 | +0.0400 | +0.3602 | +1.03 |
| 8 to 12 | 4 | 75 | +0.0454 | +0.1817 | +0.92 |

</details>
