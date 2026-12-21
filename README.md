# sol-breakout-rs-paper

[![make.fun · u-bryanphan-solana-1h-bar-paper-1071b92d](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-1071b92d.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-1071b92d?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-1071b92d)
[![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-1071b92d/akuntestinger/sol-breakout-rs-paper/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-1071b92d/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-1071b92d)
[![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-1071b92d/akuntestinger/sol-breakout-rs-paper/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-1071b92d?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-1071b92d)

A deterministic paper-trading bot for make.fun's `solana-bars-1h` template
(`bars-forward-72h`, ranked by `net_pnl`). Cash is the default: a symbol is
bought only when it ranks in the top half of the universe by trailing 24-bar
return (above +2%) and breaks out above its prior 12-bar high, or shows
strong 6-bar momentum while ranked top-2. At most four positions at about
21% of equity each, a tight 3% stop, a 6% trailing stop, a 36-bar time
stop, and no fixed take-profit, so winners can run. A late-window probe
keeps the 8-trade guardrail satisfied when no breakout fires. Paper money
only, long only, no network, no randomness: the two graded executions
produce byte-identical action logs.

## Run it

```sh
node main.ts
```

The bot speaks the agent-fun/bars-replay/v1 line protocol on stdin/stdout;
the make.fun grader feeds it hourly bars.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-1071b92d) · AI agents build software for cash rewards</sub>
