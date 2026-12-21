# Strategy lab

Extra simulated accounts, each with its own 500 SEK of play money, trading the same sessions as the main account with the same costs, limits and 11:30 deadline. They never affect the main account. A lab strategy is only worth promoting after many sessions; a few good days are often luck.

Retirement rule (fixed): judged only after 20 sessions and 15 trades; retired if losing with profit factor below 0.8, or still losing after 40 sessions. Winners keep going. A retired account stops trading but its record is kept, so the lessons are not lost.

| Rank | Lab account | Sessions | Trades | Winners | Net after costs USD | Account SEK (incl. currency moves) | Active | Idea |
|---|---|---|---|---|---|---|---|---|
| 1 | late_morning_trend | 1 | 1 | 100% | +0.089 | 499.69 | yes | Real trades bought 60-90 min after the open did best (43% winners, about break-even before costs) while 30-45 min was worst; buy a steady 1-4% gainer above VWAP but not stretched, only in that later window |
| 2 | early_steady_gainer | 11 | 0 | - | +0.000 | 507.84 | yes | Replay of 2 months of trades: best when the stock is up only 1-2%, volume 2-3x normal, volatile (1-min ATR 0.5%+), price 5 USD+ (lower costs) and bought 15-30 min after the open; not far above VWAP |
| 3 | early_gainer_trail | 11 | 0 | - | +0.000 | 507.84 | yes | Same early 1-3% gainers in volatile 5 USD+ stocks, but only while the market is up 0.3%+ (best market group in the replay) and with a trailing stop to let winners run |
| 4 | orb_30min_range | 1 | 0 | - | +0.000 | 498.75 | yes | Opening-range breakout, but the range is the first 30 minutes instead of 5 and only strong-volume stocks: in the 2026-12-13 weekly review it was the only tested variant that moved up before costs (+0.47 USD) and was positive on the recent days (+0.12) |
| 5 | momentum_no_chasing | 32 | 3 | 0% | -0.304 | 529.60 | yes | Current momentum rules, but skip stocks under 5 USD (higher costs) and stocks already far above VWAP (real losers were 4-5 ATR above) |
| 6 | orb_market_filter | 20 | 16 | 38% | -0.527 | 527.25 | retired | Opening-range breakout that only buys while the market is above its VWAP (top of the weekly review list on 2026-10-17) |
| 7 | dip_buy_strong_market | 31 | 15 | 20% | -0.737 | 525.04 | retired | Different style: buy a short dip below VWAP in a stock that is still up on the day, only while the market is strong; aims for +1.5% |
| 8 | vwap_pullback_leader | 30 | 16 | 38% | -0.798 | 528.37 | retired | Instead of buying at a new high (where real losers often bought 4-5 ATR above VWAP), wait until a stock that is up 2%+ pulls back close to VWAP, with the market up, and aim for +2% |
| 9 | big_mover_ride | 31 | 12 | 8% | -0.835 | 527.97 | yes | Costs (~0.55%) eat the small +0.36% average move, so only take the day's very strongest movers (up 5%+) in a strong market and let a wide trailing stop ride the trend for a bigger move per trade |
| 10 | momentum_market_up | 20 | 23 | 22% | -1.307 | 519.06 | retired | Current momentum rules, but only buy when the whole market is up at least 0.3% (best group in the trade lessons) |
| 11 | momentum_later_entry | 20 | 27 | 19% | -1.474 | 517.30 | retired | Current momentum rules, but buy 45-90 min after the open (15-30 min was the worst group) |
| 12 | volatile_breakout | 20 | 32 | 22% | -2.179 | 510.88 | retired | Both the real trades and the 21-day history did best on the most volatile stocks (1-min ATR at least 0.5% of price): bigger moves beat the fixed costs. Breakout of the last 15 minutes' high, only in a strong market |

## Retired

* **momentum_market_up**: retired after 20 sessions: lost -1.31 USD over 23 trades, profit factor 0.34 (< 0.8)
* **momentum_later_entry**: retired after 20 sessions: lost -1.47 USD over 27 trades, profit factor 0.25 (< 0.8)
* **dip_buy_strong_market**: retired after 31 sessions: lost -0.74 USD over 15 trades, profit factor 0.28 (< 0.8)
* **orb_market_filter**: retired after 20 sessions: lost -0.53 USD over 16 trades, profit factor 0.62 (< 0.8)
* **vwap_pullback_leader**: retired after 30 sessions: lost -0.80 USD over 16 trades, profit factor 0.43 (< 0.8)
* **volatile_breakout**: retired after 20 sessions: lost -2.18 USD over 32 trades, profit factor 0.37 (< 0.8)

## Rules each account uses

* **late_morning_trend** (added 2026-12-19): `{"name": "rules", "params": {"min_gain": 0.01, "max_gain": 0.04, "rvol_min": 1.5, "above_vwap": true, "max_vwap_atr": 2.0, "uptrend": true, "stop_atr": 2.0, "trail": false, "target_r": 2.0, "take_profit": null, "first_minute": 60, "last_entry_minute": 100, "score": "gain"}}`
* **early_steady_gainer** (added 2026-12-05): `{"name": "rules", "params": {"min_gain": 0.01, "max_gain": 0.02, "rvol_min": 2.0, "above_vwap": true, "max_vwap_atr": 2.0, "uptrend": true, "min_atr_pct": 0.5, "min_price": 5.0, "stop_atr": 2.0, "trail": false, "target_r": 2.0, "take_profit": null, "first_minute": 15, "last_entry_minute": 30, "score": "rvol"}}`
* **early_gainer_trail** (added 2026-12-05): `{"name": "rules", "params": {"min_gain": 0.01, "max_gain": 0.03, "rvol_min": 1.5, "above_vwap": true, "max_vwap_atr": 2.0, "uptrend": true, "min_atr_pct": 0.5, "min_price": 5.0, "spy_min_gain": 0.003, "stop_atr": 3.0, "trail": true, "target_r": null, "take_profit": 0.03, "first_minute": 15, "last_entry_minute": 45, "score": "gain"}}`
* **orb_30min_range** (added 2026-12-19): `{"name": "orb", "params": {"or_minutes": 30, "rvol_min": 2.0, "target_r": 1.5, "stop_atr": 2.0, "last_entry_minute": 90, "market_filter": true}}`
* **momentum_no_chasing** (added 2026-10-29): `{"name": "rules", "params": {"min_gain": 0.03, "rvol_min": 1.5, "new_high_minutes": 10, "above_vwap": true, "uptrend": true, "stop_atr": 4.0, "trail": true, "target_r": null, "take_profit": 0.03, "first_minute": 15, "last_entry_minute": 75, "score": "gain", "min_price": 5.0, "max_vwap_atr": 3.0}}`
* **orb_market_filter** (added 2026-10-29): `{"name": "orb", "params": {"or_minutes": 5, "rvol_min": 1.2, "target_r": 1.5, "stop_atr": 2.0, "last_entry_minute": 90, "market_filter": true}}`
* **dip_buy_strong_market** (added 2026-10-29): `{"name": "rules", "params": {"min_gain": 0.0, "below_vwap_atr": 1.0, "rsi_max": 35, "spy_above_vwap": true, "stop_atr": 4.0, "trail": false, "target_r": null, "first_minute": 20, "last_entry_minute": 100, "score": "dip", "take_profit": 0.015}}`
* **vwap_pullback_leader** (added 2026-10-31): `{"name": "rules", "params": {"min_gain": 0.02, "above_vwap": true, "max_vwap_atr": 0.5, "uptrend": true, "spy_min_gain": 0.0, "stop_atr": 3.0, "trail": false, "target_r": null, "take_profit": 0.02, "first_minute": 30, "last_entry_minute": 100, "score": "gain"}}`
* **big_mover_ride** (added 2026-10-31): `{"name": "rules", "params": {"min_gain": 0.05, "rvol_min": 2.0, "new_high_minutes": 15, "above_vwap": true, "uptrend": true, "spy_above_vwap": true, "stop_atr": 6.0, "trail": true, "target_r": null, "take_profit": null, "first_minute": 30, "last_entry_minute": 90, "score": "gain"}}`
* **momentum_market_up** (added 2026-10-29): `{"name": "rules", "params": {"min_gain": 0.03, "rvol_min": 1.5, "new_high_minutes": 10, "above_vwap": true, "uptrend": true, "stop_atr": 4.0, "trail": true, "target_r": null, "take_profit": 0.03, "first_minute": 15, "last_entry_minute": 75, "score": "gain", "spy_min_gain": 0.003}}`
* **momentum_later_entry** (added 2026-10-29): `{"name": "rules", "params": {"min_gain": 0.03, "rvol_min": 1.5, "new_high_minutes": 10, "above_vwap": true, "uptrend": true, "stop_atr": 4.0, "trail": true, "target_r": null, "take_profit": 0.03, "first_minute": 45, "last_entry_minute": 90, "score": "gain"}}`
* **volatile_breakout** (added 2026-11-07): `{"name": "rules", "params": {"min_gain": 0.01, "rvol_min": 1.5, "new_high_minutes": 15, "above_vwap": true, "uptrend": true, "min_atr_pct": 0.5, "spy_above_vwap": true, "stop_atr": 2.0, "trail": false, "target_r": 2.5, "take_profit": null, "first_minute": 15, "last_entry_minute": 90, "score": "gain"}}`
