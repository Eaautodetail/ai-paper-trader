# Trade lessons

What winning and losing trades had in common at the moment of buying. Analysis only: a pattern becomes a rule only after it is added as a fixed strategy variant and passes the weekly walk-forward test.

## Real paper trades

All simulated trades so far, updated after every session.

* Trades: 39; winners: 12.8%; total net after costs: -2.869 USD
* Average price move before costs: -0.51% per trade; average costs: 0.62% per trade
* How trades ended: stop 28, window_end 9, target 2

**What stands out** (groups of at least 5 trades):

* Minutes after the open: best when **60 to 90** (5 trades, 20% winners, avg -0.065 USD), worst when **30 to 45** (8 trades, 0% winners, avg -0.100 USD)
* Stock's gain since the open, %: best when **3 to 5** (15 trades, 13% winners, avg -0.067 USD), worst when **0 to 1** (9 trades, 11% winners, avg -0.076 USD)
* Volume vs normal (x): best when **1.5 to 2** (9 trades, 22% winners, avg -0.051 USD), worst when **3 to 5** (7 trades, 0% winners, avg -0.105 USD)
* Price above VWAP, in ATRs: best when **3 or more** (19 trades, 16% winners, avg -0.069 USD), worst when **2 to 3** (8 trades, 0% winners, avg -0.092 USD)
* Volatility: 1-min ATR as % of price: best when **0.5 or more** (13 trades, 15% winners, avg -0.068 USD), worst when **0.3 to 0.5** (25 trades, 12% winners, avg -0.075 USD)
* Market (SPY) since the open, %: best when **-0.3 to 0** (5 trades, 20% winners, avg -0.034 USD), worst when **0.3 or more** (22 trades, 9% winners, avg -0.083 USD)
* Costs as % of the trade: best when **0.3 to 0.5** (8 trades, 25% winners, avg -0.061 USD), worst when **0.5 to 0.75** (26 trades, 12% winners, avg -0.071 USD)
* Share price, USD: best when **5 to 8** (11 trades, 18% winners, avg -0.051 USD), worst when **8 to 12** (6 trades, 0% winners, avg -0.120 USD)

<details><summary>Minutes after the open</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0 to 15 | 3 | 33 | -0.0450 | -0.1350 | -0.17 |
| 15 to 30 | 9 | 11 | -0.0759 | -0.6828 | -0.79 |
| 30 to 45 | 8 | 0 | -0.1002 | -0.8017 | -0.67 |
| 45 to 60 | 14 | 14 | -0.0661 | -0.9252 | -0.35 |
| 60 to 90 | 5 | 20 | -0.0649 | -0.3245 | -0.38 |

</details>

<details><summary>Stock's gain since the open, %</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0 to 1 | 9 | 11 | -0.0757 | -0.6812 | -0.41 |
| 1 to 2 | 7 | 14 | -0.0707 | -0.4951 | -0.35 |
| 2 to 3 | 3 | 0 | -0.1114 | -0.3342 | -0.80 |
| 3 to 5 | 15 | 13 | -0.0675 | -1.0120 | -0.38 |
| 5 or more | 5 | 20 | -0.0693 | -0.3467 | -1.13 |

</details>

<details><summary>Volume vs normal (x)</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 1.5 to 2 | 9 | 22 | -0.0507 | -0.4564 | -0.47 |
| 2 to 3 | 19 | 11 | -0.0839 | -1.5937 | -0.62 |
| 3 to 5 | 7 | 0 | -0.1047 | -0.7330 | -0.70 |
| 5 or more | 4 | 25 | -0.0215 | -0.0860 | +0.26 |

</details>

<details><summary>Price above VWAP, in ATRs</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0 to 1 | 4 | 25 | -0.0506 | -0.2023 | -0.18 |
| 1 to 2 | 8 | 12 | -0.0766 | -0.6129 | -0.48 |
| 2 to 3 | 8 | 0 | -0.0922 | -0.7372 | -0.89 |
| 3 or more | 19 | 16 | -0.0693 | -1.3167 | -0.44 |

</details>

<details><summary>Volatility: 1-min ATR as % of price</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0.2 to 0.3 | 1 | 0 | -0.1138 | -0.1138 | -0.81 |
| 0.3 to 0.5 | 25 | 12 | -0.0748 | -1.8698 | -0.43 |
| 0.5 or more | 13 | 15 | -0.0681 | -0.8856 | -0.64 |

</details>

<details><summary>Market (SPY) since the open, %</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| -0.3 to 0 | 5 | 20 | -0.0339 | -0.1696 | +0.07 |
| 0 to 0.3 | 12 | 17 | -0.0731 | -0.8774 | -0.42 |
| 0.3 or more | 22 | 9 | -0.0828 | -1.8222 | -0.69 |

</details>

<details><summary>Costs as % of the trade</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0.3 to 0.5 | 8 | 25 | -0.0614 | -0.4911 | -0.17 |
| 0.5 to 0.75 | 26 | 12 | -0.0709 | -1.8442 | -0.43 |
| 0.75 to 1 | 4 | 0 | -0.1023 | -0.4092 | -0.99 |
| 1 or more | 1 | 0 | -0.1247 | -0.1247 | -3.29 |

</details>

<details><summary>Share price, USD</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0 to 3 | 7 | 29 | -0.0555 | -0.3885 | -0.28 |
| 3 to 5 | 15 | 7 | -0.0798 | -1.1965 | -0.56 |
| 5 to 8 | 11 | 18 | -0.0512 | -0.5632 | -0.37 |
| 8 to 12 | 6 | 0 | -0.1202 | -0.7210 | -0.92 |

</details>

## Current strategy replayed on all stored history

Strategy `{"name": "orb", "params": {"or_minutes": 5, "rvol_min": 2.0, "target_r": 2.5, "stop_atr": 2.0, "last_entry_minute": 90, "market_filter": true}}` over 34 trading days, updated by the weekly review. Larger sample, so patterns here are more reliable than in the real trades.

* Trades: 30; winners: 36.7%; total net after costs: -0.265 USD
* Average price move before costs: +0.44% per trade; average costs: 0.58% per trade
* How trades ended: stop 14, window_end 9, target 7

**What stands out** (groups of at least 5 trades):

* Minutes after the open: best when **15 to 30** (9 trades, 56% winners, avg +0.042 USD), worst when **30 to 45** (7 trades, 29% winners, avg -0.065 USD)
* Stock's gain since the open, %: best when **1 to 2** (10 trades, 60% winners, avg +0.057 USD), worst when **0 to 1** (14 trades, 21% winners, avg -0.050 USD)
* Volume vs normal (x): best when **2 to 3** (18 trades, 44% winners, avg +0.020 USD), worst when **3 to 5** (7 trades, 14% winners, avg -0.089 USD)
* Price above VWAP, in ATRs: best when **1 to 2** (9 trades, 33% winners, avg +0.012 USD), worst when **2 to 3** (9 trades, 33% winners, avg -0.033 USD)
* Volatility: 1-min ATR as % of price: best when **0.5 or more** (12 trades, 42% winners, avg +0.022 USD), worst when **0.3 to 0.5** (18 trades, 33% winners, avg -0.029 USD)
* Market (SPY) since the open, %: best when **0.3 or more** (15 trades, 40% winners, avg -0.002 USD), worst when **0 to 0.3** (11 trades, 27% winners, avg -0.006 USD)
* Costs as % of the trade: best when **0.3 to 0.5** (8 trades, 88% winners, avg +0.134 USD), worst when **0.5 to 0.75** (20 trades, 20% winners, avg -0.055 USD)
* Share price, USD: best when **5 to 8** (9 trades, 44% winners, avg +0.043 USD), worst when **3 to 5** (9 trades, 22% winners, avg -0.059 USD)

<details><summary>Minutes after the open</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0 to 15 | 4 | 25 | +0.0406 | +0.1623 | +1.22 |
| 15 to 30 | 9 | 56 | +0.0423 | +0.3803 | +1.12 |
| 30 to 45 | 7 | 29 | -0.0655 | -0.4582 | -0.34 |
| 45 to 60 | 6 | 33 | -0.0307 | -0.1843 | +0.21 |
| 60 to 90 | 4 | 25 | -0.0412 | -0.1647 | -0.15 |

</details>

<details><summary>Stock's gain since the open, %</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0 to 1 | 14 | 21 | -0.0498 | -0.6965 | -0.11 |
| 1 to 2 | 10 | 60 | +0.0573 | +0.5728 | +1.30 |
| 2 to 3 | 4 | 25 | -0.0628 | -0.2512 | -0.19 |
| 3 to 5 | 2 | 50 | +0.0551 | +0.1103 | +1.31 |

</details>

<details><summary>Volume vs normal (x)</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 2 to 3 | 18 | 44 | +0.0203 | +0.3657 | +0.83 |
| 3 to 5 | 7 | 14 | -0.0885 | -0.6197 | -0.62 |
| 5 or more | 5 | 40 | -0.0021 | -0.0106 | +0.52 |

</details>

<details><summary>Price above VWAP, in ATRs</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0 to 1 | 2 | 50 | +0.0659 | +0.1318 | +1.81 |
| 1 to 2 | 9 | 33 | +0.0123 | +0.1107 | +0.76 |
| 2 to 3 | 9 | 33 | -0.0329 | -0.2964 | +0.14 |
| 3 or more | 10 | 40 | -0.0211 | -0.2108 | +0.16 |

</details>

<details><summary>Volatility: 1-min ATR as % of price</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0.3 to 0.5 | 18 | 33 | -0.0293 | -0.5276 | +0.17 |
| 0.5 or more | 12 | 42 | +0.0219 | +0.2630 | +0.84 |

</details>

<details><summary>Market (SPY) since the open, %</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| below -0.3 | 1 | 100 | +0.0413 | +0.0413 | +0.92 |
| -0.3 to 0 | 3 | 33 | -0.0718 | -0.2153 | -0.45 |
| 0 to 0.3 | 11 | 27 | -0.0061 | -0.0675 | +0.45 |
| 0.3 or more | 15 | 40 | -0.0015 | -0.0232 | +0.58 |

</details>

<details><summary>Costs as % of the trade</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0.3 to 0.5 | 8 | 88 | +0.1343 | +1.0744 | +2.16 |
| 0.5 to 0.75 | 20 | 20 | -0.0548 | -1.0969 | -0.13 |
| 0.75 to 1 | 2 | 0 | -0.1211 | -0.2422 | -0.69 |

</details>

<details><summary>Share price, USD</summary>

| Group | Trades | Winners % | Avg net USD | Total net USD | Avg move before costs % |
|---|---|---|---|---|---|
| 0 to 3 | 8 | 25 | -0.0374 | -0.2989 | +0.25 |
| 3 to 5 | 9 | 22 | -0.0589 | -0.5305 | -0.25 |
| 5 to 8 | 9 | 44 | +0.0431 | +0.3879 | +1.09 |
| 8 to 12 | 4 | 75 | +0.0442 | +0.1767 | +0.91 |

</details>
