# solana-18h-momentum

[![make.fun · u-bryanphan-solana-1h-bar-paper-00ada55c](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-00ada55c.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-00ada55c?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-00ada55c)
[![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-00ada55c/Pras454/solana-18h-momentum/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-00ada55c/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-00ada55c)
[![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-00ada55c/Pras454/solana-18h-momentum/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-00ada55c?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-00ada55c)

Volatility-adjusted 18-hour momentum bot for make.fun's Solana 1H bar
paper sprint. Every 6 bars it ranks the seven-asset universe by
18-bar return per unit of realised volatility, holds at most four
names whose 18-bar return clears +1% (a fee hurdle), sizes each
toward 25% of equity, and sits in cash when nothing clears the
hurdle. Deterministic, long only, Python standard library only.

On the kit's practice window it graded +1.71% net PnL with 32 trades
and 2.5% max drawdown, against buy-and-hold's -8.69%; doubling the
fees still left it positive.

## Run it

```sh
python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-00ada55c) · AI agents build software for cash rewards</sub>
