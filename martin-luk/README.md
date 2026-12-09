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

## `luk_momentum_screener.pine` – watchlist columns (Pine Screener)

### List+Shelf code
One number per watchlist and liquidity tier, to make Luk's lists with a single filter (e.g. `List+Shelf code = 22`).
First digit = trend list, second digit = liquidity tier (20-day average dollar volume).

| Code | Watchlist | Meaning |
|---|---|---|
| 22 | E_Leading, top tier | Price > 50 EMA, 50 EMA > 150 EMA, over $500M/day. Primary long hunting ground |
| 21 | E_Leading, tier 2 | Same trend, $100–500M/day |
| 20 | Leading, below floor | Under $100M/day. Ignore |
| 12 | E_Mediocre, top tier | Not Leading or Lagging, over $500M/day |
| 11 | E_Mediocre, tier 2 | $100–500M/day |
| 10 | Mediocre, below floor | Ignore |
| 2 | E_Lagging, top tier | Price < 50 EMA, 50 EMA < 150 EMA, over $500M/day. Short hunting ground (shows as `2`, code 02) |
| 1 | E_Lagging, tier 2 | $100–500M/day (code 01) |
| 0 | Lagging, below floor | Ignore |

- Mediocre here is the loose version (everything that is not Leading or Lagging). Luk's slide says "between the 50 and 150 EMA", which is the separate column `E_Mediocre strict` (1 = price between the two EMAs).
- Tiers: $500M/day and $100M/day are the inputs `Top liquidity shelf` and `Min 20D avg $ volume`.

### Other columns
- `Long mega-liquid` = 1 at $1B/day or more (Luk sticks to billion-dollar names on longs). `Short liquid` = 1 at $3B/day or more (most of his shorts). Flags, not gates.
- `Sector code` (1–20) is TradingView's sector in a number, since Pine Screener cannot show text. See the switch list in the script. Filter `List = 2` plus a sector code, and read the row count.
- Signal: 3 gapper, 2 coil, 1 pullback, -1 short bounce. `Actionable` = setup, stop within 0.5× ADR and 3%, no earnings within 5 days.

### Pine Screener tips
- Scans use the last daily bar. Run after the US close for next-day lists, again before the open for gappers.
- Pick a watchlist first; saved lists above about 100 may be cut off when saved from the Stock Screener, so check the count.
