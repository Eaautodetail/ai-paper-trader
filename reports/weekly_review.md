# Weekly strategy review

* Date: 2026-12-19; history: 40 trading days of real 1-minute data (27 older days used for ranking, 13 recent days for checking)
* Strategy before the review: `{"name": "orb", "params": {"or_minutes": 5, "rvol_min": 2.0, "target_r": 2.5, "stop_atr": 2.0, "last_entry_minute": 90, "market_filter": true}}`
* Decision: **No candidate beat the current strategy clearly enough on both older and recent days; keeping it.**
* Strategy from now on: `{"name": "orb", "params": {"or_minutes": 5, "rvol_min": 2.0, "target_r": 2.5, "stop_atr": 2.0, "last_entry_minute": 90, "market_filter": true}}`

Top candidates (net USD after all costs, starting from 500 SEK each time):

| Strategy | Params | Older days: trades / net | Recent days: trades / net | Move before costs | Costs |
|---|---|---|---|---|---|
| orb | `{"or_minutes": 30, "rvol_min": 2.0, "target_r": 1.5, "stop_atr": 2.0, "last_entry_minute": 90}` | 7 / -0.01 | 1 / +0.20 | +0.48 | 0.29 |
| orb | `{"or_minutes": 30, "rvol_min": 2.0, "target_r": 1.5, "stop_atr": 2.0, "last_entry_minute": 90, "market_filter": true}` | 7 / -0.01 | 1 / +0.20 | +0.48 | 0.29 |
| no_trade | `{}` | 0 / +0.00 | 0 / +0.00 | +0.00 | 0.00 |
| orb | `{"or_minutes": 5, "rvol_min": 2.0, "target_r": 1.5, "stop_atr": 2.0, "last_entry_minute": 90, "market_filter": true}` | 6 / -0.38 | 1 / -0.11 | -0.20 | 0.28 |
| orb | `{"or_minutes": 30, "rvol_min": 1.2, "target_r": 1.5, "stop_atr": 2.0, "last_entry_minute": 90}` | 13 / -0.61 | 2 / +0.04 | +0.01 | 0.57 |
| orb | `{"or_minutes": 30, "rvol_min": 1.2, "target_r": 1.5, "stop_atr": 2.0, "last_entry_minute": 90, "market_filter": true}` | 13 / -0.61 | 2 / +0.04 | +0.01 | 0.57 |
| orb | `{"or_minutes": 5, "rvol_min": 2.0, "target_r": 1.5, "stop_atr": 2.0, "last_entry_minute": 90}` | 8 / -0.40 | 2 / -0.27 | -0.26 | 0.41 |
| orb | `{"or_minutes": 15, "rvol_min": 2.0, "target_r": 1.5, "stop_atr": 2.0, "last_entry_minute": 90}` | 9 / -0.47 | 2 / -0.40 | -0.39 | 0.48 |
| orb | `{"or_minutes": 30, "rvol_min": 2.0, "target_r": 2.5, "stop_atr": 2.0, "last_entry_minute": 90, "market_filter": true}` | 24 / -0.47 | 5 / -0.41 | +0.42 | 1.31 |
| orb | `{"or_minutes": 5, "rvol_min": 2.0, "target_r": 2.5, "stop_atr": 2.0, "last_entry_minute": 90, "market_filter": true}` | 25 / -0.16 | 9 / -0.80 | +0.59 | 1.55 |
| orb | `{"or_minutes": 15, "rvol_min": 2.0, "target_r": 1.5, "stop_atr": 2.0, "last_entry_minute": 90, "market_filter": true}` | 8 / -0.59 | 2 / -0.40 | -0.54 | 0.45 |
| orb | `{"or_minutes": 5, "rvol_min": 1.2, "target_r": 1.5, "stop_atr": 2.0, "last_entry_minute": 90, "market_filter": true}` | 17 / -1.44 | 6 / +0.12 | -0.40 | 0.92 |

_Past results do not guarantee future results. The review can only pick among fixed, tested strategies._
