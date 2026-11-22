# Nifty Options Lots and Stop-Loss

How `/in-budget` sizes option buying in whole lots, and why a small account often gets **0 lots**.

You can only buy whole lots (for example 65 units of Nifty). Cost of one lot = premium × lot size.

```
/in-budget option --underlying NIFTY --premium 100 --stop-premium 70 --target-premium 160 \
   --contract "NIFTY 25900 CE" --expiry 2026-12-02 --write
```

## The rule
Lots = the smaller of:
- max loss ÷ loss per lot, and
- cash after the buffer ÷ cost per lot

## Worked example
Premium ₹100, stop at ₹70, lot size 65:
- One lot costs ₹6,500.
- If the stop fills, one lot loses ₹30 × 65 = ₹1,950.
- With a ₹500 loss limit, that is **0 lots**. With a ₹2,000 limit and enough cash, it is 1 lot.

If one lot already breaks a limit, do not raise the limit to make it fit. Use a cash-segment ETF, or paper trade.

## No stop premium yet?
Give a rough estimate: `--delta 0.5 --underlying-stop-pts 60`. Delta changes as the price moves, so this is only a guess.

## Things to remember
- An option can lose its whole premium.
- Time decay costs you every day you hold.
- A stop-loss can fill at a worse price if the market gaps.
- `/in-risk` warns when expiry is close (default: under 2 days) and blocks quantities that are not whole lots.
- Lot sizes in the config (Nifty 65, Bank Nifty 30, Sensex 20 as of November 2026) change. Check your broker app.
