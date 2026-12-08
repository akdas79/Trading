# Martin Luk – rules behind `luk_momentum_screener.pine`

Sources: two transcripts pasted in chat (James Muninn's "How Martin Luk Scans For Stocks", and Luk's January 2026 TraderLion interview), plus public write-ups. Not official. Anything marked **(mine)** is my own default, not a number Luk gave.

## Five layers (Muninn video)
1. Market regime
2. Leading theme
3. Liquid watchlist buckets
4. Daily pullback structure
5. Intraday trigger (not covered by the Pine Screener)

## Regime signals
- Own trade feedback: 8 of the last 10 stopped out means scale back or flip bias. *Manual.*
- Watchlist headcount: share of names in Lagging (about 50% in late 2026). *Pine Screener: count List = 0 vs total.*
- Anchor leader (e.g. GLW in June 2026) closing below its 9 EMA. *HUD row.*
- QQQ vs IWM: small caps cracking first has preceded 15%+ Nasdaq corrections. *HUD row.*

## Watchlist buckets (2026)
- Leading: price > 50 EMA and 50 EMA > 150 EMA. Lagging: the inverse. Mediocre: anything else.
- Liquidity shelves: over $500M/day, and $100–500M/day.
- Names are demoted step by step (Leading → Mediocre → Lagging), not deleted.

## Scans
- Potent (daily): liquid, above 50 EMA, big daily gain; excludes clinical-stage biotech and merger buyouts; $100M/day floor.
- Pre-market gappers: 4%+ gap, liquid. Extended gappers go on tracking; wait for the 9 EMA to catch up.
- Leader (weekends, ~10 min): ranked by 1-month performance.

## Setups
- About two-thirds of longs are pullbacks into rising 9/21 EMA or anchored VWAP; range breakouts under 1 in 10 (Muninn's 2026 sample).
- Best pullbacks stack levels: AVWAP + EMA + prior high/gap. The 9 EMA has the lowest win rate; slower EMAs do better.
- Shorts: fade weak bounces into declining 9/21/50 EMA; ideal is the first pullback after the first 50 EMA breakdown. Check the weekly is below its 9 EMA first.
- AVWAP anchored on swing highs/lows of the base, nudged 1–3 days to where price reacted most.

## Risk
- About 0.5% of equity per trade; position size = risk % / stop %.
- Stop at most 0.5× ADR and under 3%; rarely wider than 2.5%.
- Skip entries more than 3% above the low of day.
- Earnings guard: 5 days.

## Not in the screener
Intraday triggers (1m/5m breakouts, opening-range shakeouts), exits (15% trims, trail under the 9 EMA), trade-count discipline, theme selection by judgement.
