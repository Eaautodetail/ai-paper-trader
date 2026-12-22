# Trade lessons

What winning and losing trades had in common at the moment of buying. Analysis only: a pattern becomes a rule only after it is added as a fixed strategy variant and passes the weekly walk-forward test.

## Real paper trades

All simulated trades so far, updated after every session.

* Trades: 46; winners: 15.2%; total net after costs: -3.424 USD
* Average price move before costs: -0.51% per trade; average costs: 0.63% per trade
* How trades ended: stop 31, window_end 13, target 2

**What stands out** (groups of at least 5 trades):

* Minutes after the open: best when **60 to 90** (8 trades, 38% winners, avg -0.044 USD), worst when **30 to 45** (10 trades, 0% winners, avg -0.101 USD)
* Stock's gain since the open, %: best when **1 to 2** (8 trades, 25% winners, avg -0.056 USD), worst when **0 to 1** (10 trades, 10% winners, avg -0.086 USD)
* Volume vs normal (x): best when **5 or more** (6 trades, 17% winners, avg -0.049 USD), worst when **3 to 5** (10 trades, 10% winners, avg -0.102 USD)
* Price above VWAP, in ATRs: best when **1 to 2** (9 trades, 22% winners, avg -0.063 USD), worst when **2 to 3** (10 trades, 10% winners, avg -0.084 USD)
* Volatility: 1-min ATR as % of price: best when **0.5 or more** (18 trades, 17% winners, avg -0.073 USD), worst when **0.3 to 0.5** (27 trades, 15% winners, avg -0.074 USD)
* Market (SPY) since the open, %: best when **-0.3 to 0** (6 trades, 17% winners, avg -0.059 USD), worst when **0.3 or more** (26 trades, 15% winners, avg -0.077 USD)
* Costs as % of the trade: best when **0.3 to 0.5** (8 trades, 25% winners, avg -0.061 USD), worst when **0.5 to 0.75** (33 trades, 15% winners, avg -0.073 USD)
* Share price, USD: best when **0 to 3** (11 trades, 36% winners, avg -0.060 USD), worst when **8 to 12** (6 trades, 0% winners, avg -0.120 USD)

<details><summary>Minutes after the open</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0 to 15 | 3 | 33 | -0.0450 | -0.1350 | -0.17 |
| 15 to 30 | 9 | 11 | -0.0759 | -0.6828 | -0.79 |
| 30 to 45 | 10 | 0 | -0.1013 | -1.0133 | -0.81 |
| 45 to 60 | 16 | 12 | -0.0775 | -1.2402 | -0.45 |
| 60 to 90 | 8 | 38 | -0.0441 | -0.3530 | -0.05 |

</details>

<details><summary>Stock's gain since the open, %</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0 to 1 | 10 | 10 | -0.0863 | -0.8631 | -0.50 |
| 1 to 2 | 8 | 25 | -0.0561 | -0.4484 | -0.15 |
| 2 to 3 | 4 | 0 | -0.1027 | -0.4107 | -0.71 |
| 3 to 5 | 16 | 12 | -0.0716 | -1.1452 | -0.42 |
| 5 or more | 8 | 25 | -0.0696 | -0.5569 | -0.96 |

</details>

<details><summary>Volume vs normal (x)</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 1.5 to 2 | 9 | 22 | -0.0507 | -0.4564 | -0.47 |
| 2 to 3 | 21 | 14 | -0.0787 | -1.6530 | -0.57 |
| 3 to 5 | 10 | 10 | -0.1019 | -1.0191 | -0.70 |
| 5 or more | 6 | 17 | -0.0493 | -0.2957 | -0.05 |

</details>

<details><summary>Price above VWAP, in ATRs</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0 to 1 | 5 | 20 | -0.0671 | -0.3355 | -0.32 |
| 1 to 2 | 9 | 22 | -0.0629 | -0.5663 | -0.28 |
| 2 to 3 | 10 | 10 | -0.0841 | -0.8415 | -0.77 |
| 3 or more | 22 | 14 | -0.0764 | -1.6811 | -0.52 |

</details>

<details><summary>Volatility: 1-min ATR as % of price</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0.2 to 0.3 | 1 | 0 | -0.1138 | -0.1138 | -0.81 |
| 0.3 to 0.5 | 27 | 15 | -0.0743 | -2.0050 | -0.40 |
| 0.5 or more | 18 | 17 | -0.0725 | -1.3055 | -0.65 |

</details>

<details><summary>Market (SPY) since the open, %</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| -0.3 to 0 | 6 | 17 | -0.0586 | -0.3515 | -0.17 |
| 0 to 0.3 | 14 | 14 | -0.0757 | -1.0596 | -0.49 |
| 0.3 or more | 26 | 15 | -0.0774 | -2.0132 | -0.59 |

</details>

<details><summary>Costs as % of the trade</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0.3 to 0.5 | 8 | 25 | -0.0614 | -0.4911 | -0.17 |
| 0.5 to 0.75 | 33 | 15 | -0.0727 | -2.3993 | -0.45 |
| 0.75 to 1 | 4 | 0 | -0.1023 | -0.4092 | -0.99 |
| 1 or more | 1 | 0 | -0.1247 | -0.1247 | -3.29 |

</details>

<details><summary>Share price, USD</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0 to 3 | 11 | 36 | -0.0596 | -0.6555 | -0.21 |
| 3 to 5 | 16 | 6 | -0.0796 | -1.2731 | -0.55 |
| 5 to 8 | 13 | 15 | -0.0596 | -0.7748 | -0.52 |
| 8 to 12 | 6 | 0 | -0.1202 | -0.7210 | -0.92 |

</details>

## Current strategy replayed on all stored history

Strategy `{"name": "orb", "params": {"or_minutes": 5, "rvol_min": 2.0, "target_r": 2.5, "stop_atr": 2.0, "last_entry_minute": 90, "market_filter": true}}` over 40 trading days, updated by the weekly review. Larger sample, so patterns here are more reliable than in the real trades.

* Trades: 34; winners: 32.4%; total net after costs: -0.959 USD
* Average price move before costs: +0.19% per trade; average costs: 0.61% per trade
* How trades ended: stop 17, window_end 11, target 6

**What stands out** (groups of at least 5 trades):

* Minutes after the open: best when **15 to 30** (8 trades, 50% winners, avg +0.011 USD), worst when **30 to 45** (10 trades, 20% winners, avg -0.082 USD)
* Stock's gain since the open, %: best when **1 to 2** (13 trades, 54% winners, avg +0.030 USD), worst when **2 to 3** (5 trades, 20% winners, avg -0.077 USD)
* Volume vs normal (x): best when **2 to 3** (19 trades, 42% winners, avg -0.005 USD), worst when **3 to 5** (9 trades, 11% winners, avg -0.081 USD)
* Price above VWAP, in ATRs: best when **1 to 2** (11 trades, 36% winners, avg -0.002 USD), worst when **2 to 3** (12 trades, 25% winners, avg -0.045 USD)
* Volatility: 1-min ATR as % of price: best when **0.3 to 0.5** (18 trades, 39% winners, avg -0.025 USD), worst when **0.5 or more** (16 trades, 25% winners, avg -0.032 USD)
* Market (SPY) since the open, %: best when **0 to 0.3** (12 trades, 25% winners, avg -0.014 USD), worst when **0.3 or more** (19 trades, 32% winners, avg -0.038 USD)
* Costs as % of the trade: best when **0.3 to 0.5** (7 trades, 86% winners, avg +0.116 USD), worst when **0.5 to 0.75** (24 trades, 21% winners, avg -0.058 USD)
* Share price, USD: best when **5 to 8** (9 trades, 33% winners, avg +0.002 USD), worst when **3 to 5** (9 trades, 22% winners, avg -0.066 USD)

<details><summary>Minutes after the open</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0 to 15 | 4 | 25 | +0.0406 | +0.1623 | +1.22 |
| 15 to 30 | 8 | 50 | +0.0110 | +0.0881 | +0.66 |
| 30 to 45 | 10 | 20 | -0.0815 | -0.8154 | -0.57 |
| 45 to 60 | 7 | 29 | -0.0454 | -0.3175 | +0.05 |
| 60 to 90 | 5 | 40 | -0.0153 | -0.0763 | +0.34 |

</details>

<details><summary>Stock's gain since the open, %</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0 to 1 | 11 | 27 | -0.0401 | -0.4414 | +0.09 |
| 1 to 2 | 13 | 54 | +0.0301 | +0.3913 | +0.93 |
| 2 to 3 | 5 | 20 | -0.0772 | -0.3862 | -0.34 |
| 3 to 5 | 2 | 0 | -0.1412 | -0.2823 | -1.26 |
| 5 or more | 3 | 0 | -0.0801 | -0.2402 | -0.79 |

</details>

<details><summary>Volume vs normal (x)</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 2 to 3 | 19 | 42 | -0.0047 | -0.0887 | +0.50 |
| 3 to 5 | 9 | 11 | -0.0807 | -0.7264 | -0.52 |
| 5 or more | 6 | 33 | -0.0240 | -0.1438 | +0.29 |

</details>

<details><summary>Price above VWAP, in ATRs</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0 to 1 | 2 | 0 | -0.1304 | -0.2608 | -0.76 |
| 1 to 2 | 11 | 36 | -0.0019 | -0.0205 | +0.56 |
| 2 to 3 | 12 | 25 | -0.0448 | -0.5374 | -0.06 |
| 3 or more | 9 | 44 | -0.0156 | -0.1401 | +0.28 |

</details>

<details><summary>Volatility: 1-min ATR as % of price</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0.3 to 0.5 | 18 | 39 | -0.0246 | -0.4434 | +0.25 |
| 0.5 or more | 16 | 25 | -0.0322 | -0.5155 | +0.12 |

</details>

<details><summary>Market (SPY) since the open, %</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| below -0.3 | 1 | 100 | +0.0413 | +0.0413 | +0.92 |
| -0.3 to 0 | 2 | 50 | -0.0545 | -0.1091 | +0.10 |
| 0 to 0.3 | 12 | 25 | -0.0144 | -0.1731 | +0.30 |
| 0.3 or more | 19 | 32 | -0.0378 | -0.7179 | +0.09 |

</details>

<details><summary>Costs as % of the trade</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0.3 to 0.5 | 7 | 86 | +0.1164 | +0.8150 | +1.86 |
| 0.5 to 0.75 | 24 | 21 | -0.0578 | -1.3866 | -0.16 |
| 0.75 to 1 | 3 | 0 | -0.1291 | -0.3872 | -0.88 |

</details>

<details><summary>Share price, USD</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0 to 3 | 12 | 25 | -0.0466 | -0.5591 | +0.12 |
| 3 to 5 | 9 | 22 | -0.0661 | -0.5950 | -0.27 |
| 5 to 8 | 9 | 33 | +0.0021 | +0.0186 | +0.42 |
| 8 to 12 | 4 | 75 | +0.0442 | +0.1767 | +0.91 |

</details>
