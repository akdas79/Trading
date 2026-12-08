# Martin Luk – TradingView scripts

Pine Script v6 approximations of Martin Luk's publicly described setups. Not official and not affiliated with him.

| File | What it does |
|---|---|
| `luk_setups_screener.pine` | Pine Screener (daily): Weak Bounce Short, Parabolic Short, Breakout, Pullback, Gap EP |
| `luk_levels_triggers.pine` | Chart overlay: daily EMAs, breakdown AVWAP, VWAP/HOD-AVWAP, 1h & 5m short triggers |
| `luk_chart_template.pine` | Chart layout: 9/21/50 EMAs, VWAP, auto AVWAPs, stats table, 0.5%-risk position sizing |
| `luk_momentum_screener.pine` | Pine Screener (daily, `LukMomo`): 2026 Leading/Mediocre/Lagging lists (50/150 EMA), liquidity shelves, potent/gapper flags, pullback/coil/short signals, AVWAP confluence, weekly checks, risk HUD |
| `RULES.md` | The Luk rules behind the momentum screener, and which numbers are my own defaults |

## Use
1. Paste each file into the TradingView Pine Editor, save, add to Favourites.
2. Screener: Products → Screeners → Pine → choose LukScan, timeframe 1D (Premium plan or higher).
3. Template: add LukChart + built-in Volume → Indicator templates → Save as "Martin Luk".
