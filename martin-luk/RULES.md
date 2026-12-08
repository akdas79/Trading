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

## Third source: Muninn overview video (461 trades from 112 streams)
- Win rate about 20%; average winner roughly 10% against a 1% loss. Two-thirds of trades end as full 1R stops; nearly half stop out on day one.
- Mix: two-thirds of longs are pullbacks, about 10% episodic pivots, 2% base breakouts; just over half of net R came from shorts.
- Handshake pullback: leading stock makes a leg up on heavy volume, pulls back 3–5 days into the rising 9 or 21 EMA and AVWAP on drying volume, then undercuts the prior low and reclaims the EMA.
- AVWAP anchors: catalyst/gap day, recent swing high, pullback pivot low.
- EP: gap out of the upper half of a constructive base; wait 15–30 min for the opening shakeout, then buy the AVWAP reclaim.
- Shorts flip the pullback model for Weinstein stage 4 downtrends.
- Risk 0.3–0.5% per trade; A-grade setup about 25% of the account; 4–8 leading stocks; total open risk under 2.5%.
- Exits: trim 10–15% at 3–5R and move the stop to breakeven; trail the core on daily closes under the 9/21 EMA; exit 100% into a volume blow-off (volume doubles or triples); cover shorts in 2–3 days.
- Portfolio margin 200–350% gross is account-level and not in the screener.

## Fourth source: Muninn theme study (624 Luk stream trades, 2026)
- Over 550R came from 10 hot themes; trades outside them lost 51R. He prefers a messier chart in a hot sector over a clean chart in a cold one.
- Fast theme detector: 3 liquid names in one group each jumping 4% above their 21 EMA over 3 days. It beat "3 names on the Leading list" (+170R vs -13R of his longs). 7 in 10 clusters still failed, so the first try is a cheap probe.
- Don't short leaders early: 12 of 15 early memory shorts stopped out. Short fading themes (e.g. after the anchor leader breaks its 9 EMA), not leaders.
- Wild, high-ADR, low-cap names: smaller size, wider stop.
- Tiebreaks within a theme: highest 60-day relative strength and biggest ADR (he picked AAOI over the neater charts), then highest dollar volume. A mechanical checklist did not beat "pick the highest dollar volume".
- Below roughly $500M/day he sees slippage and wider spreads; a small account can trade $50–100M/day names as an edge.
- The cluster flag is one stock at a time. Counting 3+ per sector is a manual step.

## Risk
- About 0.5% of equity per trade; position size = risk % / stop %.
- Stop at most 0.5× ADR and under 3%; rarely wider than 2.5%.
- Skip entries more than 3% above the low of day.
- Earnings guard: 5 days.

## Not in the screener
Intraday triggers (1m/5m breakouts, opening-range shakeouts), exits (15% trims, trail under the 9 EMA), trade-count discipline, theme selection by judgement.
