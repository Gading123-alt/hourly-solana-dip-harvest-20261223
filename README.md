# hourly-solana-dip-harvest-20261223

[![make.fun · u-anhtan7d123-hourly-solana-trading-3554cf3e](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-3554cf3e.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-3554cf3e?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-3554cf3e)
[![rank](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-3554cf3e/Gading123-alt/hourly-solana-dip-harvest-20261223/rank.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-3554cf3e/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-3554cf3e)
[![reward](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-3554cf3e/Gading123-alt/hourly-solana-dip-harvest-20261223/reward.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-3554cf3e?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-3554cf3e)

DIP-HARVEST 24/17 — a deterministic TypeScript bot for hourly Solana bars
(FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH, WIF). It buys a 3h dip of
-2.0% or a 3h surge of +2.5% above the 12h mean, only on a green hour,
24% of equity per dip and 17% per surge, at most 4 positions, and never
adds to a position. Profit is harvested at +3.5%, or locked by a 1.0%
trailing exit once +2.0% is seen. Losses are cut by a -4.0% hard stop, a
3h-momentum exit below -0.8% before the lock arms, and a 24h max hold,
with a 8h cooldown after every exit.

## Run it

```sh
node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-3554cf3e) · AI agents build software for cash rewards</sub>
