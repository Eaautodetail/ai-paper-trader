# Trade lessons

What winning and losing trades had in common at the moment of buying. Analysis only: a pattern becomes a rule only after it is added as a fixed strategy variant and passes the weekly walk-forward test.

## Real paper trades

All simulated trades so far, updated after every session.

* Trades: 44; winners: 15.9%; total net after costs: -3.166 USD
* Average price move before costs: -0.49% per trade; average costs: 0.63% per trade
* How trades ended: stop 30, window_end 12, target 2

**What stands out** (groups of at least 5 trades):

* Minutes after the open: best when **60 to 90** (7 trades, 43% winners, avg -0.039 USD), worst when **30 to 45** (10 trades, 0% winners, avg -0.101 USD)
* Stock's gain since the open, %: best when **1 to 2** (8 trades, 25% winners, avg -0.056 USD), worst when **0 to 1** (9 trades, 11% winners, avg -0.076 USD)
* Volume vs normal (x): best when **5 or more** (5 trades, 20% winners, avg -0.044 USD), worst when **3 to 5** (9 trades, 11% winners, avg -0.093 USD)
* Price above VWAP, in ATRs: best when **1 to 2** (9 trades, 22% winners, avg -0.063 USD), worst when **2 to 3** (10 trades, 10% winners, avg -0.084 USD)
* Volatility: 1-min ATR as % of price: best when **0.3 to 0.5** (26 trades, 15% winners, avg -0.070 USD), worst when **0.5 or more** (17 trades, 18% winners, avg -0.072 USD)
* Market (SPY) since the open, %: best when **-0.3 to 0** (5 trades, 20% winners, avg -0.034 USD), worst when **0.3 or more** (26 trades, 15% winners, avg -0.077 USD)
* Costs as % of the trade: best when **0.3 to 0.5** (8 trades, 25% winners, avg -0.061 USD), worst when **0.5 to 0.75** (31 trades, 16% winners, avg -0.069 USD)
* Share price, USD: best when **0 to 3** (10 trades, 40% winners, avg -0.047 USD), worst when **8 to 12** (6 trades, 0% winners, avg -0.120 USD)

<details><summary>Minutes after the open</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0 to 15 | 3 | 33 | -0.0450 | -0.1350 | -0.17 |
| 15 to 30 | 9 | 11 | -0.0759 | -0.6828 | -0.79 |
| 30 to 45 | 10 | 0 | -0.1013 | -1.0133 | -0.81 |
| 45 to 60 | 15 | 13 | -0.0706 | -1.0583 | -0.39 |
| 60 to 90 | 7 | 43 | -0.0395 | -0.2765 | +0.01 |

</details>

<details><summary>Stock's gain since the open, %</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0 to 1 | 9 | 11 | -0.0757 | -0.6812 | -0.41 |
| 1 to 2 | 8 | 25 | -0.0561 | -0.4484 | -0.15 |
| 2 to 3 | 3 | 0 | -0.1114 | -0.3342 | -0.80 |
| 3 to 5 | 16 | 12 | -0.0716 | -1.1452 | -0.42 |
| 5 or more | 8 | 25 | -0.0696 | -0.5569 | -0.96 |

</details>

<details><summary>Volume vs normal (x)</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 1.5 to 2 | 9 | 22 | -0.0507 | -0.4564 | -0.47 |
| 2 to 3 | 21 | 14 | -0.0787 | -1.6530 | -0.57 |
| 3 to 5 | 9 | 11 | -0.0930 | -0.8372 | -0.62 |
| 5 or more | 5 | 20 | -0.0438 | -0.2192 | +0.03 |

</details>

<details><summary>Price above VWAP, in ATRs</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0 to 1 | 5 | 20 | -0.0671 | -0.3355 | -0.32 |
| 1 to 2 | 9 | 22 | -0.0629 | -0.5663 | -0.28 |
| 2 to 3 | 10 | 10 | -0.0841 | -0.8415 | -0.77 |
| 3 or more | 20 | 15 | -0.0711 | -1.4226 | -0.48 |

</details>

<details><summary>Volatility: 1-min ATR as % of price</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0.2 to 0.3 | 1 | 0 | -0.1138 | -0.1138 | -0.81 |
| 0.3 to 0.5 | 26 | 15 | -0.0701 | -1.8231 | -0.36 |
| 0.5 or more | 17 | 18 | -0.0723 | -1.2290 | -0.66 |

</details>

<details><summary>Market (SPY) since the open, %</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| -0.3 to 0 | 5 | 20 | -0.0339 | -0.1696 | +0.07 |
| 0 to 0.3 | 13 | 15 | -0.0756 | -0.9831 | -0.49 |
| 0.3 or more | 26 | 15 | -0.0774 | -2.0132 | -0.59 |

</details>

<details><summary>Costs as % of the trade</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0.3 to 0.5 | 8 | 25 | -0.0614 | -0.4911 | -0.17 |
| 0.5 to 0.75 | 31 | 16 | -0.0691 | -2.1409 | -0.42 |
| 0.75 to 1 | 4 | 0 | -0.1023 | -0.4092 | -0.99 |
| 1 or more | 1 | 0 | -0.1247 | -0.1247 | -3.29 |

</details>

<details><summary>Share price, USD</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0 to 3 | 10 | 40 | -0.0474 | -0.4736 | -0.09 |
| 3 to 5 | 15 | 7 | -0.0798 | -1.1965 | -0.56 |
| 5 to 8 | 13 | 15 | -0.0596 | -0.7748 | -0.52 |
| 8 to 12 | 6 | 0 | -0.1202 | -0.7210 | -0.92 |

</details>

## Current strategy replayed on all stored history

Strategy `{"name": "orb", "params": {"or_minutes": 5, "rvol_min": 2.0, "target_r": 2.5, "stop_atr": 2.0, "last_entry_minute": 90, "market_filter": true}}` over 38 trading days, updated by the weekly review. Larger sample, so patterns here are more reliable than in the real trades.

* Trades: 32; winners: 34.4%; total net after costs: -0.804 USD
* Average price move before costs: +0.23% per trade; average costs: 0.60% per trade
* How trades ended: stop 17, window_end 9, target 6

**What stands out** (groups of at least 5 trades):

* Minutes after the open: best when **15 to 30** (8 trades, 50% winners, avg +0.011 USD), worst when **30 to 45** (9 trades, 22% winners, avg -0.084 USD)
* Stock's gain since the open, %: best when **1 to 2** (13 trades, 54% winners, avg +0.027 USD), worst when **2 to 3** (5 trades, 20% winners, avg -0.072 USD)
* Volume vs normal (x): best when **5 or more** (5 trades, 40% winners, avg -0.002 USD), worst when **3 to 5** (8 trades, 12% winners, avg -0.091 USD)
* Price above VWAP, in ATRs: best when **1 to 2** (11 trades, 36% winners, avg -0.006 USD), worst when **2 to 3** (10 trades, 30% winners, avg -0.040 USD)
* Volatility: 1-min ATR as % of price: best when **0.5 or more** (13 trades, 31% winners, avg -0.022 USD), worst when **0.3 to 0.5** (19 trades, 37% winners, avg -0.027 USD)
* Market (SPY) since the open, %: best when **0 to 0.3** (11 trades, 27% winners, avg -0.006 USD), worst when **0.3 or more** (17 trades, 35% winners, avg -0.033 USD)
* Costs as % of the trade: best when **0.3 to 0.5** (7 trades, 86% winners, avg +0.116 USD), worst when **0.5 to 0.75** (23 trades, 22% winners, avg -0.060 USD)
* Share price, USD: best when **5 to 8** (8 trades, 38% winners, avg +0.012 USD), worst when **3 to 5** (10 trades, 20% winners, avg -0.064 USD)

<details><summary>Minutes after the open</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0 to 15 | 4 | 25 | +0.0406 | +0.1623 | +1.22 |
| 15 to 30 | 8 | 50 | +0.0110 | +0.0881 | +0.66 |
| 30 to 45 | 9 | 22 | -0.0835 | -0.7517 | -0.50 |
| 45 to 60 | 6 | 33 | -0.0307 | -0.1843 | +0.21 |
| 60 to 90 | 5 | 40 | -0.0236 | -0.1181 | +0.13 |

</details>

<details><summary>Stock's gain since the open, %</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0 to 1 | 13 | 23 | -0.0497 | -0.6463 | -0.10 |
| 1 to 2 | 13 | 54 | +0.0269 | +0.3496 | +0.93 |
| 2 to 3 | 5 | 20 | -0.0716 | -0.3580 | -0.34 |
| 3 to 5 | 1 | 0 | -0.1492 | -0.1492 | -1.64 |

</details>

<details><summary>Volume vs normal (x)</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 2 to 3 | 19 | 42 | -0.0035 | -0.0666 | +0.53 |
| 3 to 5 | 8 | 12 | -0.0908 | -0.7265 | -0.66 |
| 5 or more | 5 | 40 | -0.0021 | -0.0106 | +0.52 |

</details>

<details><summary>Price above VWAP, in ATRs</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0 to 1 | 1 | 0 | -0.1276 | -0.1276 | -0.64 |
| 1 to 2 | 11 | 36 | -0.0057 | -0.0622 | +0.56 |
| 2 to 3 | 10 | 30 | -0.0403 | -0.4031 | +0.03 |
| 3 or more | 10 | 40 | -0.0211 | -0.2108 | +0.16 |

</details>

<details><summary>Volatility: 1-min ATR as % of price</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0.3 to 0.5 | 19 | 37 | -0.0270 | -0.5138 | +0.20 |
| 0.5 or more | 13 | 31 | -0.0223 | -0.2900 | +0.28 |

</details>

<details><summary>Market (SPY) since the open, %</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| below -0.3 | 1 | 100 | +0.0413 | +0.0413 | +0.92 |
| -0.3 to 0 | 3 | 33 | -0.0718 | -0.2153 | -0.45 |
| 0 to 0.3 | 11 | 27 | -0.0061 | -0.0675 | +0.45 |
| 0.3 or more | 17 | 35 | -0.0331 | -0.5623 | +0.17 |

</details>

<details><summary>Costs as % of the trade</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0.3 to 0.5 | 7 | 86 | +0.1164 | +0.8150 | +1.86 |
| 0.5 to 0.75 | 23 | 22 | -0.0599 | -1.3766 | -0.18 |
| 0.75 to 1 | 2 | 0 | -0.1211 | -0.2422 | -0.69 |

</details>

<details><summary>Share price, USD</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0 to 3 | 10 | 30 | -0.0439 | -0.4390 | +0.20 |
| 3 to 5 | 10 | 20 | -0.0637 | -0.6372 | -0.31 |
| 5 to 8 | 8 | 38 | +0.0120 | +0.0957 | +0.62 |
| 8 to 12 | 4 | 75 | +0.0442 | +0.1767 | +0.91 |

</details>
