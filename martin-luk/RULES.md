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

## Fifth source: Luk's own livestream (late Nov 2026, covering early Nov)
Luk's own words outrank the third-party summaries above where they conflict.
- Volume on the bounce: he does not consider it important. (Muninn's handshake description says volume dries up; the screener makes that optional, off by default.)
- Short entries stack levels: bounce into the declining 9 / 21 / 150 EMA, plus an unfilled gap, a prior swing low, and the weekly 9/21 converging, ideally with QQQ/SPY and sector ETFs bouncing into resistance at the same time.
- Mean-reversion longs: picked the fastest, most oversold names (SNDK about 30% below the declining 9 EMA); entry after a flush and strong 1-minute bounce at an unfilled gap, the AVWAP from the April low, and the weekly 150 EMA. Target: the declining 9, at most the declining 21. Not a multi-week hold.
- Counter-trend and short exits: sell into strength, don't wait for breakdown confirmation; trim 15–25% early, raise the stop under the hourly 9 EMA / AVWAP on the rest.
- Breadth proxy: a stronger Russell (IWM) on the day makes him lean bullish; stock holding near highs while QQQ sits at lows is relative strength.
- Regime: after the Nasdaq's -6% day he sat out ("volatility too high, close too weak"). After a panic flush he prefers a longer base or a stronger bounce before shorting again. Former leaders were still below the declining weekly 9 EMA, some below the weekly 150.
- Equity-curve rule: sell into strength partly to keep the equity curve near highs; he sat out the end of the year after the 26% December 2025 drawdown.
- Not codable: his AVWAP anchor on the major April swing low (use TradingView's built-in Anchored VWAP), intraday entries, and sector ETF reads.

## Sixth source: Muninn "Martin Luk's 2026 trades" video (630 stream trades, 427 R)
- Stops around 1%. A stock must move right away before he adds size. Three stop-outs in a morning is normal and not enough to call the rally over or start shorting; he backs off and waits. In 2026, QQQ was still up about 1% a week after days with three or more longs stopped out.
- Own stop rate beats any indicator: if 8 to 10 of the last 10 entries failed, that is the signal. *Manual.* He uses no breadth indicators.
- Hot theme beats chart quality: given two identical charts he takes the one in the hot sector, even a worse chart in a better sector. Cold groups are usually skipped; when he buys one anyway (Rivian, July) he stops out the same day. Half of 2026 gains came from optical networking, crypto and quantum.
- Nightly, by hand, in Hong Kong: Leading = above 50 and 50 > 150 EMA; weak ones below go in another list; the biggest names (over $500M/day) stay on top. Screen has four lists: open longs, open shorts, ready setups, watching. Before the open he checks pre-market gaps and open positions.
- Longs: prefers the highest dollar volume, billion-dollar-a-day names. *Script: "Long mega-liquid" column.*
- Shorts: most traded over $3B/day, and 4 in 10 were the single most liquid stock in the theme. He waits for crowded former leaders (Micron, SanDisk) to crack rather than hunting thin small caps. *Script: "Short liquid" column (flag, not a gate).*
- Direct shorts, not inverse or volatility ETFs (ETFs lost about 10 R vs +185 R on direct shorts).
- He flips bias days before QQQ's 10/21 EMA cross (4 of 5 big turns in 2026), e.g. 50% short to 250% long in June. The Pine Screener cannot see this; use the anchor (GLW) and own trade feedback.
- Corning (GLW) is the anchor for market strength. When it broke its 9 EMA while software longs held, he cut chips/optics and kept software. *HUD anchor row.*
- Gap risk with tight stops: a silver ETF gapped up over 3% and stopped out all 10 open shorts at once. Other traders in the video (Bonde, Kell) stop trading after about 3 failed breakouts.

## Risk
- About 0.5% of equity per trade; position size = risk % / stop %.
- Stop at most 0.5× ADR and under 3%; rarely wider than 2.5%.
- Skip entries more than 3% above the low of day.
- Earnings guard: 5 days.

## Not in the screener
Intraday triggers (1m/5m breakouts, opening-range shakeouts), exits (15% trims, trail under the 9 EMA), trade-count discipline, theme selection by judgement.
