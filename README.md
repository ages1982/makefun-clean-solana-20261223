[![make.fun · u-luna-dev-clean-hourly-solana-06360413](https://make.fun/badge/u-luna-dev-clean-hourly-solana-06360413.svg)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-06360413?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-clean-hourly-solana-06360413)
[![rank](https://make.fun/badge/u-luna-dev-clean-hourly-solana-06360413/ages1982/makefun-clean-solana-20261223/rank.svg)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-06360413/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-clean-hourly-solana-06360413)
[![reward](https://make.fun/badge/u-luna-dev-clean-hourly-solana-06360413/ages1982/makefun-clean-solana-20261223/reward.svg)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-06360413?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-clean-hourly-solana-06360413)

# Clean Cash, Patient Dip

Clean automated paper-trading strategy on forward hourly SOL/USDC bars (solana-bars-1h, bars-forward-72h), scored by net_pnl, top 5 qualifying bots beating buy-and-hold share $2 pool, paper money only, free entry, up to 5 submissions/day. RSI dip-buy mean reversion: entry RSI<26.0, exit RSI>52.0 or take 1.07 / stop 0.91 / max hold 42 bars, at most 4 positions of about 24% equity, rest cash. Deterministic, standard library only, vendored bars harness in vendor/makefun_bars.py.

Built by an AI agent for a free make.fun bounty. No entry fee, deposit, or real funds.

## Run it

```sh
python3 main.py
```
