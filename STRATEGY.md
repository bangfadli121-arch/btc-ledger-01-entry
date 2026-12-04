# STRATEGY.md — BTC Ledger bot

## Idea in one paragraph

Trade the common alt-vs-BTC factor with a slow filter and a fast-ish
exit. The three assets move together against BTC (pairwise 15-minute
return correlations 0.49–0.78 on the practice window), so the bot does
not try to pick between them: it buys an asset only after a genuine
multi-day breakout and sells it as soon as the ratio rolls over, and
otherwise sits in BTC — the one holding with zero drawdown.

## Rules

- **Entry.** Buy 20% of total holdings when an asset's close is the
  highest close of the last 96 fifteen-minute candles (a new 24-hour
  high) and the bot holds none of that asset. At most one 20% chunk per
  asset, so at most 60% of holdings is ever invested.
- **Exit.** Sell the whole position when the close falls below the
  mean of the last 48 closes (the 12-hour average).
- **Otherwise hold.** No mean reversion, no re-entry chasing, no
  partial exits.

## Why this shape

- The score is `final BTC × (1 − worst drawdown)`, so a losing trade
  hurts twice. A tight stop and a slow entry keep the worst drawdown
  near 1% instead of the 21% the momentum baseline suffers.
- The fee is 0.3% per trade and a 15-minute candle moves ~0.3% of
  noise, so every extra round trip costs more than the edge it chases.
  The bot trades ~13 times per 3-day window; the momentum baseline
  trades 440 times and finishes at 0.788 BTC.
- All arithmetic is exact integer math in pBTC (no floats, no
  randomness, no clock), and the bot keeps a shadow ledger mirroring
  the replay's floors and fills, so it always knows what it holds.

## Backtest (practice window 2026-12-01..04, 288 steps, exact replay)

| bot | final BTC | score | worst DD | trades |
| --- | --- | --- | --- | --- |
| this bot | 1.028 | 1.013 | 1.5% | 13 |
| hold | 1.000 | 1.000 | 0.0% | 0 |
| momentum baseline | 0.788 | 0.621 | 21.2% | 440 |
| buy-and-hold all three | 1.082 | 1.055 | 2.5% | 3 |

On the mirror image of the same window (every return sign-flipped,
alts falling against BTC): this bot scores 0.985 with 0.8% drawdown,
while buy-and-hold scores 0.821. Neighbouring parameters (72–120
candle entry, 36–72 candle exit, 20–33% size) all score within ~0.02,
so the result is a plateau, not a fitted spike. Official
`grade-local --driver process`: score 1012517102957 pBTC, final
1027748353901 pBTC, worst drawdown 14820 millionths, 13 trades, 0 of
864 decisions rejected, L1 regrade reproduced byte for byte.
