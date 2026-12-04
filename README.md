# btc-ledger-01-entry

[![make.fun · u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![rank](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/bangfadli121-arch/btc-ledger-01-entry/rank.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![reward](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/bangfadli121-arch/btc-ledger-01-entry/reward.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)

BTC Ledger bot — slow Donchian breakout entry + SMA regime exit. Trades ETH, SOL and RAY against BTC on 15-minute candles, starting from 1.0 BTC. See STRATEGY.md.

- **Entry:** buy 20% of holdings when an asset's close is a new 24-hour high (highest of the last 96 fifteen-minute closes).
- **Exit:** sell 100% when the close falls below its 12-hour average (mean of the last 48 closes).
- **Otherwise hold.** One chunk per asset, max 60% invested.

Backtest on the practice window (exact replay, official `grade-local`): final 1.028 BTC, score 1.013, worst drawdown 1.5%, 13 trades, 0 of 864 decisions rejected. On the sign-flipped mirror window: score 0.985, drawdown 0.8%.

## Run it

```sh
python3 -P -s main.py
```

Reads JSON candle lines on stdin, writes one decision per line on stdout. Stdlib only, deterministic.
