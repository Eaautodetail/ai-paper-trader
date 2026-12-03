# Strategy lab

Extra simulated accounts, each with its own 500 SEK of play money, trading the same sessions as the main account with the same costs, limits and 11:30 deadline. They never affect the main account. A lab strategy is only worth promoting after many sessions; a few good days are often luck.

Retirement rule (fixed): judged only after 20 sessions and 15 trades; retired if losing with profit factor below 0.8, or still losing after 40 sessions. Winners keep going. A retired account stops trading but its record is kept, so the lessons are not lost.

| Rank | Lab account | Sessions | Trades | Winners | Net after costs USD | Account SEK (incl. currency moves) | Active | Idea |
|---|---|---|---|---|---|---|---|---|
| 1 | vwap_pullback_leader | 19 | 7 | 43% | -0.070 | 529.51 | yes | Instead of buying at a new high (where real losers often bought 4-5 ATR above VWAP), wait until a stock that is up 2%+ pulls back close to VWAP, with the market up, and aim for +2% |
| 2 | momentum_no_chasing | 20 | 2 | 0% | -0.197 | 524.28 | yes | Current momentum rules, but skip stocks under 5 USD (higher costs) and stocks already far above VWAP (real losers were 4-5 ATR above) |
| 3 | orb_market_filter | 20 | 16 | 38% | -0.527 | 520.85 | retired | Opening-range breakout that only buys while the market is above its VWAP (top of the weekly review list on 2026-10-17) |
| 4 | big_mover_ride | 19 | 6 | 0% | -0.528 | 524.76 | yes | Costs (~0.55%) eat the small +0.36% average move, so only take the day's very strongest movers (up 5%+) in a strong market and let a wide trailing stop ride the trend for a bigger move per trade |
| 5 | dip_buy_strong_market | 20 | 11 | 0% | -1.004 | 515.90 | yes | Different style: buy a short dip below VWAP in a stock that is still up on the day, only while the market is strong; aims for +1.5% |
| 6 | volatile_breakout | 14 | 23 | 26% | -1.275 | 514.06 | yes | Both the real trades and the 21-day history did best on the most volatile stocks (1-min ATR at least 0.5% of price): bigger moves beat the fixed costs. Breakout of the last 15 minutes' high, only in a strong market |
| 7 | momentum_market_up | 20 | 23 | 22% | -1.307 | 512.76 | retired | Current momentum rules, but only buy when the whole market is up at least 0.3% (best group in the trade lessons) |
| 8 | momentum_later_entry | 20 | 27 | 19% | -1.474 | 511.03 | retired | Current momentum rules, but buy 45-90 min after the open (15-30 min was the worst group) |

## Retired

* **momentum_market_up**: retired after 20 sessions: lost -1.31 USD over 23 trades, profit factor 0.34 (< 0.8)
* **momentum_later_entry**: retired after 20 sessions: lost -1.47 USD over 27 trades, profit factor 0.25 (< 0.8)
* **orb_market_filter**: retired after 20 sessions: lost -0.53 USD over 16 trades, profit factor 0.62 (< 0.8)

## Rules each account uses

* **vwap_pullback_leader** (added 2026-10-31): `{"name": "rules", "params": {"min_gain": 0.02, "above_vwap": true, "max_vwap_atr": 0.5, "uptrend": true, "spy_min_gain": 0.0, "stop_atr": 3.0, "trail": false, "target_r": null, "take_profit": 0.02, "first_minute": 30, "last_entry_minute": 100, "score": "gain"}}`
* **momentum_no_chasing** (added 2026-10-29): `{"name": "rules", "params": {"min_gain": 0.03, "rvol_min": 1.5, "new_high_minutes": 10, "above_vwap": true, "uptrend": true, "stop_atr": 4.0, "trail": true, "target_r": null, "take_profit": 0.03, "first_minute": 15, "last_entry_minute": 75, "score": "gain", "min_price": 5.0, "max_vwap_atr": 3.0}}`
* **orb_market_filter** (added 2026-10-29): `{"name": "orb", "params": {"or_minutes": 5, "rvol_min": 1.2, "target_r": 1.5, "stop_atr": 2.0, "last_entry_minute": 90, "market_filter": true}}`
* **big_mover_ride** (added 2026-10-31): `{"name": "rules", "params": {"min_gain": 0.05, "rvol_min": 2.0, "new_high_minutes": 15, "above_vwap": true, "uptrend": true, "spy_above_vwap": true, "stop_atr": 6.0, "trail": true, "target_r": null, "take_profit": null, "first_minute": 30, "last_entry_minute": 90, "score": "gain"}}`
* **dip_buy_strong_market** (added 2026-10-29): `{"name": "rules", "params": {"min_gain": 0.0, "below_vwap_atr": 1.0, "rsi_max": 35, "spy_above_vwap": true, "stop_atr": 4.0, "trail": false, "target_r": null, "first_minute": 20, "last_entry_minute": 100, "score": "dip", "take_profit": 0.015}}`
* **volatile_breakout** (added 2026-11-07): `{"name": "rules", "params": {"min_gain": 0.01, "rvol_min": 1.5, "new_high_minutes": 15, "above_vwap": true, "uptrend": true, "min_atr_pct": 0.5, "spy_above_vwap": true, "stop_atr": 2.0, "trail": false, "target_r": 2.5, "take_profit": null, "first_minute": 15, "last_entry_minute": 90, "score": "gain"}}`
* **momentum_market_up** (added 2026-10-29): `{"name": "rules", "params": {"min_gain": 0.03, "rvol_min": 1.5, "new_high_minutes": 10, "above_vwap": true, "uptrend": true, "stop_atr": 4.0, "trail": true, "target_r": null, "take_profit": 0.03, "first_minute": 15, "last_entry_minute": 75, "score": "gain", "spy_min_gain": 0.003}}`
* **momentum_later_entry** (added 2026-10-29): `{"name": "rules", "params": {"min_gain": 0.03, "rvol_min": 1.5, "new_high_minutes": 10, "above_vwap": true, "uptrend": true, "stop_atr": 4.0, "trail": true, "target_r": null, "take_profit": 0.03, "first_minute": 45, "last_entry_minute": 90, "score": "gain"}}`
