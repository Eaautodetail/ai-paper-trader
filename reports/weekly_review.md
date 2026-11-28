# Weekly strategy review

* Date: 2026-11-28; history: 29 trading days of real 1-minute data (19 older days used for ranking, 10 recent days for checking)
* Strategy before the review: `{"name": "orb", "params": {"or_minutes": 5, "rvol_min": 1.2, "target_r": 1.5, "stop_atr": 2.0, "last_entry_minute": 90}}`
* Decision: **Switching: orb beat the current strategy by +1.02 USD over all tested days and also on the most recent days.**
* Strategy from now on: `{"name": "orb", "params": {"or_minutes": 5, "rvol_min": 2.0, "target_r": 2.5, "stop_atr": 2.0, "last_entry_minute": 90, "market_filter": true}}`

Top candidates (net USD after all costs, starting from 500 SEK each time):

| Strategy | Params | Older days: trades / net | Recent days: trades / net | Move before costs | Costs |
|---|---|---|---|---|---|
| orb | `{"or_minutes": 5, "rvol_min": 2.0, "target_r": 2.5, "stop_atr": 2.0, "last_entry_minute": 90, "market_filter": true}` | 20 / +0.25 | 7 / -0.23 | +1.17 | 1.15 |
| no_trade | `{}` | 0 / +0.00 | 0 / +0.00 | +0.00 | 0.00 |
| orb | `{"or_minutes": 5, "rvol_min": 2.0, "target_r": 1.5, "stop_atr": 2.0, "last_entry_minute": 90}` | 9 / -0.19 | 4 / -0.10 | +0.23 | 0.52 |
| orb | `{"or_minutes": 15, "rvol_min": 2.0, "target_r": 1.5, "stop_atr": 2.0, "last_entry_minute": 90}` | 7 / -0.07 | 5 / -0.24 | +0.17 | 0.48 |
| orb | `{"or_minutes": 5, "rvol_min": 2.0, "target_r": 1.5, "stop_atr": 2.0, "last_entry_minute": 90, "market_filter": true}` | 6 / -0.11 | 3 / -0.22 | +0.03 | 0.36 |
| orb | `{"or_minutes": 30, "rvol_min": 2.0, "target_r": 1.5, "stop_atr": 2.0, "last_entry_minute": 90}` | 7 / -0.04 | 4 / -0.34 | +0.05 | 0.43 |
| orb | `{"or_minutes": 30, "rvol_min": 2.0, "target_r": 1.5, "stop_atr": 2.0, "last_entry_minute": 90, "market_filter": true}` | 7 / -0.04 | 4 / -0.34 | +0.05 | 0.43 |
| orb | `{"or_minutes": 30, "rvol_min": 2.0, "target_r": 2.5, "stop_atr": 2.0, "last_entry_minute": 90, "market_filter": true}` | 20 / -0.03 | 8 / -0.60 | +0.57 | 1.20 |
| orb | `{"or_minutes": 15, "rvol_min": 2.0, "target_r": 1.5, "stop_atr": 2.0, "last_entry_minute": 90, "market_filter": true}` | 6 / -0.32 | 4 / -0.36 | -0.27 | 0.41 |
| orb | `{"or_minutes": 15, "rvol_min": 2.0, "target_r": 2.5, "stop_atr": 2.0, "last_entry_minute": 90, "market_filter": true}` | 21 / -0.60 | 7 / -0.25 | +0.32 | 1.17 |
| orb | `{"or_minutes": 15, "rvol_min": 1.2, "target_r": 1.5, "stop_atr": 2.0, "last_entry_minute": 90}` | 13 / +0.23 | 10 / -1.12 | +0.02 | 0.91 |
| orb | `{"or_minutes": 30, "rvol_min": 1.2, "target_r": 1.5, "stop_atr": 2.0, "last_entry_minute": 90}` | 10 / -0.42 | 7 / -0.50 | -0.28 | 0.64 |

_Past results do not guarantee future results. The review can only pick among fixed, tested strategies._
