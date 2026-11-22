# Configure Your Limits

Set your capital and loss limits once. Every skill reads them from `trader/config.json` inside your trading folder. Copy `in-budget/config.example.json` to `trader/config.json` and edit it, or run `/in-budget config` and let Claude walk you through it.

| Setting | Meaning | Default |
| --- | --- | --- |
| `capital_inr` | Money you trade with | 10000 |
| `cash_buffer_pct` | Share of capital always kept in cash | 10 |
| `max_loss_per_trade_inr` | Most one trade may lose if its stop-loss fills | 500 |
| `max_daily_loss_inr` | Stop trading for the day after this loss | 1000 |
| `max_trades_per_day` | Trades allowed per day | 2 |
| `min_reward_risk` | Smallest acceptable reward divided by risk | 1.5 |
| `no_entries_before` / `no_entries_after` | Entry window (IST) | 09:30 / 14:45 |
| `flat_by` | Close intraday trades by this time (IST) | 15:15 |
| `brokerage_per_order_inr` | Flat brokerage per order (for the charges estimate) | 20 |
| `other_charges_pct` | Taxes and fees as a percent of turnover (rough) | 0.05 |
| `allow_options` | Allow option sizing | true |
| `blocked` | Stocks you never want to trade | [] |
| `lot_sizes` | Lot size per index. NSE changes these: check your broker app | Nifty 65, Bank Nifty 30, Sensex 20 |

## Tips
- A per-trade loss limit of 1% to 5% of capital is common. A very high limit means a few losing trades can wipe out the account.
- With a small account, one lot of a Nifty option can risk more than your whole loss limit. The tool then says **0 lots** instead of letting the trade through. See [Nifty Options Lots and Stop-Loss](Nifty-Options-Lots-and-Stop-Loss).
- Brokerage and taxes change. Update the two charges settings to match your broker.
