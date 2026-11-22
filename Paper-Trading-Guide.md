# Paper Trading Guide

Paper trading means practising with pretend money. Do it for several weeks before you use real money.

```
/in-ticket log                          # record the planned trade as a paper trade
/in-ticket close --id 1 --exit 1503.5   # close it at a price (result after charges)
/in-ticket summary                      # wins, losses, total
```

The journal is saved in `trader/journal.json`. `/in-risk` reads it to enforce your daily loss limit and trades-per-day limit.

## How to judge your results
- Look at many trades, not a few good days.
- Check that average wins are bigger than average losses, after charges.
- Note whether you followed your stop-loss every time.
- Keep `"paper": true` in your config until the results hold up.

## Why paper first
Most individual F&O traders lose money. Paper trading shows you how your plan behaves, including how much charges eat into small trades, before it costs you anything.
