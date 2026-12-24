### AlgoVigil: reliability tools for automated IBKR trading

I run five automated trading strategies unattended on Interactive Brokers. Every tool here exists because one of them failed silently, and each has a free, open-source tier.

| Tool | What it catches |
|---|---|
| [Stop Watchdog](https://github.com/mthameed/stop-watchdog) | A protective stop order that IBKR silently cancelled |
| [Gateway Watchdog](https://github.com/mthameed/gateway-watchdog) | An IB Gateway that's down, or frozen with its port still open |
| [LedgerSync](https://github.com/mthameed/ledgersync) | Commission and P&L data lost after an API disconnect |
| [SlipStress](https://github.com/mthameed/slipstress) | Backtests that assume perfect stop fills |

Pro versions, plus a write-up of every real incident behind them: **[algovigil.com](https://algovigil.com)**
