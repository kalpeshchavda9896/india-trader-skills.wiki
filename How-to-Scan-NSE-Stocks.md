# How to Scan NSE Stocks

`/in-scanner` reads free Yahoo charts for NSE stocks and lists the charts that match a rule. **A match is not a recommendation to buy.**

## 1. Build your stock list
```
/in-scanner nifty50        # the Nifty 50 stocks
/in-scanner universe       # every NSE stock in the EQ series (2,000+)
```
Both save `trader/universe.txt`. If NSE blocks the download, save the CSV from the NSE website in your browser and run `/in-scanner universe --file path/to/EQUITY_L.csv`.

## 2. Scan daily charts (end of day or before the open)
```
/in-scanner daily --symbols RELIANCE,TCS,INFY,HDFCBANK
/in-scanner daily --universe --limit 100
/in-scanner daily --universe --min-price 100 --min-volume 500000
```

| Setup | Meaning |
| --- | --- |
| 20-day high breakout | Today's close is above the highest high of the last 20 days |
| Reclaimed the 20-day average | Price moved back above its 20-day average |
| Oversold (RSI under 30) / oversold bounce | Fell hard, and today closed up |
| Bull flag | A rise of 10% or more, then a tight pause above the 20-day average |

## 3. Scan the opening range (after 09:30 IST)
```
/in-scanner orb --symbols RELIANCE,TCS,SBIN
```
The opening range is the high and low of the first 15 minutes (09:15 to 09:30). A stock shows up when a finished 5-minute candle **closes above** that high.

## Options
| Option | Meaning |
| --- | --- |
| `--symbols A,B,C` | Scan only these NSE symbols |
| `--universe` and `--limit N` | Scan the first N stocks in `trader/universe.txt` |
| `--watchlist watchlist.json` | Scan the hits from an earlier scan |
| `--min-price 50` | Skip stocks below this price (default 50) |
| `--min-volume 200000` | Skip thinly traded stocks (default 200,000 shares a day) |
| `--or-minutes 15` | Length of the opening range |
| `--now "2026-11-23 10:15"` | Pretend it is this time (IST) |
| `--offline FILE_OR_FOLDER` | Use saved Yahoo files instead of the internet |

## What to do with the results
1. The scan saves `trader/watchlist.json`.
2. Run `/in-news --watchlist watchlist.json` and read flagged headlines.
3. Run `/in-entry check SYMBOL` on the ones you like.
4. Continue with exit, time machine, budget and risk: see [Daily Trading Workflow](Daily-Trading-Workflow).

A scan of about 100 stocks takes a couple of minutes. The whole market takes 15 minutes or more because the scanner pauses between requests. Start with the Nifty 50. Only stocks in NSE's F&O list have options, and the scanner does not check this.
