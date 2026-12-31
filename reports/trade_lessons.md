# Trade lessons

What winning and losing trades had in common at the moment of buying. Analysis only: a pattern becomes a rule only after it is added as a fixed strategy variant and passes the weekly walk-forward test.

## Real paper trades

All simulated trades so far, updated after every session.

* Trades: 49; winners: 14.3%; total net after costs: -3.762 USD
* Average price move before costs: -0.55% per trade; average costs: 0.64% per trade
* How trades ended: stop 34, window_end 13, target 2

**What stands out** (groups of at least 5 trades):

* Minutes after the open: best when **60 to 90** (8 trades, 38% winners, avg -0.044 USD), worst when **30 to 45** (13 trades, 0% winners, avg -0.104 USD)
* Stock's gain since the open, %: best when **1 to 2** (9 trades, 22% winners, avg -0.067 USD), worst when **0 to 1** (10 trades, 10% winners, avg -0.086 USD)
* Volume vs normal (x): best when **1.5 to 2** (9 trades, 22% winners, avg -0.051 USD), worst when **3 to 5** (10 trades, 10% winners, avg -0.102 USD)
* Price above VWAP, in ATRs: best when **0 to 1** (5 trades, 20% winners, avg -0.067 USD), worst when **2 to 3** (11 trades, 9% winners, avg -0.085 USD)
* Volatility: 1-min ATR as % of price: best when **0.5 or more** (20 trades, 15% winners, avg -0.074 USD), worst when **0.3 to 0.5** (28 trades, 14% winners, avg -0.077 USD)
* Market (SPY) since the open, %: best when **-0.3 to 0** (7 trades, 14% winners, avg -0.073 USD), worst when **0.3 or more** (26 trades, 15% winners, avg -0.077 USD)
* Costs as % of the trade: best when **0.3 to 0.5** (8 trades, 25% winners, avg -0.061 USD), worst when **0.5 to 0.75** (36 trades, 14% winners, avg -0.076 USD)
* Share price, USD: best when **5 to 8** (14 trades, 14% winners, avg -0.062 USD), worst when **8 to 12** (6 trades, 0% winners, avg -0.120 USD)

<details><summary>Minutes after the open</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0 to 15 | 3 | 33 | -0.0450 | -0.1350 | -0.17 |
| 15 to 30 | 9 | 11 | -0.0759 | -0.6828 | -0.79 |
| 30 to 45 | 13 | 0 | -0.1039 | -1.3507 | -0.88 |
| 45 to 60 | 16 | 12 | -0.0775 | -1.2402 | -0.45 |
| 60 to 90 | 8 | 38 | -0.0441 | -0.3530 | -0.05 |

</details>

<details><summary>Stock's gain since the open, %</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0 to 1 | 10 | 10 | -0.0863 | -0.8631 | -0.50 |
| 1 to 2 | 9 | 22 | -0.0674 | -0.6067 | -0.27 |
| 2 to 3 | 4 | 0 | -0.1027 | -0.4107 | -0.71 |
| 3 to 5 | 17 | 12 | -0.0725 | -1.2333 | -0.45 |
| 5 or more | 9 | 22 | -0.0720 | -0.6480 | -0.97 |

</details>

<details><summary>Volume vs normal (x)</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 1.5 to 2 | 9 | 22 | -0.0507 | -0.4564 | -0.47 |
| 2 to 3 | 22 | 14 | -0.0791 | -1.7411 | -0.59 |
| 3 to 5 | 10 | 10 | -0.1019 | -1.0191 | -0.70 |
| 5 or more | 8 | 12 | -0.0681 | -0.5451 | -0.32 |

</details>

<details><summary>Price above VWAP, in ATRs</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0 to 1 | 5 | 20 | -0.0671 | -0.3355 | -0.32 |
| 1 to 2 | 10 | 20 | -0.0725 | -0.7246 | -0.38 |
| 2 to 3 | 11 | 9 | -0.0845 | -0.9295 | -0.80 |
| 3 or more | 23 | 13 | -0.0771 | -1.7722 | -0.54 |

</details>

<details><summary>Volatility: 1-min ATR as % of price</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0.2 to 0.3 | 1 | 0 | -0.1138 | -0.1138 | -0.81 |
| 0.3 to 0.5 | 28 | 14 | -0.0773 | -2.1633 | -0.43 |
| 0.5 or more | 20 | 15 | -0.0742 | -1.4846 | -0.69 |

</details>

<details><summary>Market (SPY) since the open, %</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| -0.3 to 0 | 7 | 14 | -0.0728 | -0.5097 | -0.32 |
| 0 to 0.3 | 16 | 12 | -0.0774 | -1.2388 | -0.56 |
| 0.3 or more | 26 | 15 | -0.0774 | -2.0132 | -0.59 |

</details>

<details><summary>Costs as % of the trade</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0.3 to 0.5 | 8 | 25 | -0.0614 | -0.4911 | -0.17 |
| 0.5 to 0.75 | 36 | 14 | -0.0760 | -2.7367 | -0.50 |
| 0.75 to 1 | 4 | 0 | -0.1023 | -0.4092 | -0.99 |
| 1 or more | 1 | 0 | -0.1247 | -0.1247 | -3.29 |

</details>

<details><summary>Share price, USD</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0 to 3 | 12 | 33 | -0.0678 | -0.8138 | -0.29 |
| 3 to 5 | 17 | 6 | -0.0801 | -1.3611 | -0.58 |
| 5 to 8 | 14 | 14 | -0.0618 | -0.8658 | -0.56 |
| 8 to 12 | 6 | 0 | -0.1202 | -0.7210 | -0.92 |

</details>

## Current strategy replayed on all stored history

Strategy `{"name": "orb", "params": {"or_minutes": 5, "rvol_min": 2.0, "target_r": 2.5, "stop_atr": 2.0, "last_entry_minute": 90, "market_filter": true}}` over 44 trading days, updated by the weekly review. Larger sample, so patterns here are more reliable than in the real trades.

* Trades: 40; winners: 32.5%; total net after costs: -1.282 USD
* Average price move before costs: +0.14% per trade; average costs: 0.61% per trade
* How trades ended: stop 19, window_end 15, target 6

**What stands out** (groups of at least 5 trades):

* Minutes after the open: best when **0 to 15** (5 trades, 40% winners, avg +0.033 USD), worst when **30 to 45** (10 trades, 20% winners, avg -0.082 USD)
* Stock's gain since the open, %: best when **1 to 2** (14 trades, 57% winners, avg +0.030 USD), worst when **2 to 3** (6 trades, 17% winners, avg -0.077 USD)
* Volume vs normal (x): best when **2 to 3** (20 trades, 40% winners, avg -0.008 USD), worst when **3 to 5** (10 trades, 10% winners, avg -0.088 USD)
* Price above VWAP, in ATRs: best when **1 to 2** (13 trades, 38% winners, avg -0.005 USD), worst when **2 to 3** (13 trades, 31% winners, avg -0.040 USD)
* Volatility: 1-min ATR as % of price: best when **0.3 to 0.5** (22 trades, 36% winners, avg -0.031 USD), worst when **0.5 or more** (17 trades, 24% winners, avg -0.035 USD)
* Market (SPY) since the open, %: best when **0 to 0.3** (15 trades, 27% winners, avg -0.020 USD), worst when **0.3 or more** (21 trades, 33% winners, avg -0.036 USD)
* Costs as % of the trade: best when **0.3 to 0.5** (8 trades, 88% winners, avg +0.102 USD), worst when **0.5 to 0.75** (29 trades, 21% winners, avg -0.059 USD)
* Share price, USD: best when **8 to 12** (5 trades, 80% winners, avg +0.036 USD), worst when **3 to 5** (13 trades, 23% winners, avg -0.059 USD)

<details><summary>Minutes after the open</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0 to 15 | 5 | 40 | +0.0328 | +0.1640 | +1.07 |
| 15 to 30 | 9 | 44 | +0.0045 | +0.0405 | +0.58 |
| 30 to 45 | 10 | 20 | -0.0815 | -0.8154 | -0.57 |
| 45 to 60 | 9 | 33 | -0.0497 | -0.4472 | +0.03 |
| 60 to 90 | 7 | 29 | -0.0319 | -0.2233 | +0.08 |

</details>

<details><summary>Stock's gain since the open, %</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0 to 1 | 15 | 27 | -0.0473 | -0.7097 | -0.02 |
| 1 to 2 | 14 | 57 | +0.0295 | +0.4135 | +0.93 |
| 2 to 3 | 6 | 17 | -0.0771 | -0.4628 | -0.36 |
| 3 to 5 | 2 | 0 | -0.1412 | -0.2823 | -1.26 |
| 5 or more | 3 | 0 | -0.0801 | -0.2402 | -0.79 |

</details>

<details><summary>Volume vs normal (x)</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 2 to 3 | 20 | 40 | -0.0080 | -0.1591 | +0.44 |
| 3 to 5 | 10 | 10 | -0.0878 | -0.8783 | -0.58 |
| 5 or more | 10 | 40 | -0.0244 | -0.2441 | +0.27 |

</details>

<details><summary>Price above VWAP, in ATRs</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0 to 1 | 2 | 0 | -0.1304 | -0.2608 | -0.76 |
| 1 to 2 | 13 | 38 | -0.0051 | -0.0664 | +0.52 |
| 2 to 3 | 13 | 31 | -0.0396 | -0.5152 | +0.02 |
| 3 or more | 12 | 33 | -0.0366 | -0.4390 | +0.02 |

</details>

<details><summary>Volatility: 1-min ATR as % of price</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0.2 to 0.3 | 1 | 100 | +0.0017 | +0.0017 | +0.49 |
| 0.3 to 0.5 | 22 | 36 | -0.0314 | -0.6911 | +0.17 |
| 0.5 or more | 17 | 24 | -0.0348 | -0.5920 | +0.09 |

</details>

<details><summary>Market (SPY) since the open, %</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| below -0.3 | 1 | 100 | +0.0413 | +0.0413 | +0.92 |
| -0.3 to 0 | 3 | 33 | -0.0870 | -0.2610 | -0.28 |
| 0 to 0.3 | 15 | 27 | -0.0197 | -0.2956 | +0.24 |
| 0.3 or more | 21 | 33 | -0.0365 | -0.7661 | +0.09 |

</details>

<details><summary>Costs as % of the trade</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0.3 to 0.5 | 8 | 88 | +0.1021 | +0.8167 | +1.69 |
| 0.5 to 0.75 | 29 | 21 | -0.0590 | -1.7110 | -0.18 |
| 0.75 to 1 | 3 | 0 | -0.1291 | -0.3872 | -0.88 |

</details>

<details><summary>Share price, USD</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0 to 3 | 13 | 23 | -0.0547 | -0.7110 | +0.03 |
| 3 to 5 | 13 | 23 | -0.0590 | -0.7674 | -0.21 |
| 5 to 8 | 9 | 33 | +0.0021 | +0.0186 | +0.42 |
| 8 to 12 | 5 | 80 | +0.0357 | +0.1784 | +0.82 |

</details>
