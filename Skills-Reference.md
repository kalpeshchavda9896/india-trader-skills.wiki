# Skills Reference

All 11 skills, what each does, and example commands.

| Skill | What it does | Example |
| --- | --- | --- |
| `/in-scanner` | Finds charts with setups (daily breakouts, bull flags, oversold bounces, opening-range breakouts) | `/in-scanner daily --symbols TCS,INFY` |
| `/in-news` | Recent headlines flagged by what moves a price (results, SEBI, orders, rating changes, dividends) | `/in-news check RELIANCE --hours 24` |
| `/in-entry` | Finds the one *closed* candle that confirms a breakout. Never buys | `/in-entry check SBIN --write` |
| `/in-exit` | Sets the stop-loss and target before you enter | `/in-exit plan --stop or-low --target 2R --write` |
| `/in-budget` | Exact shares or option lots from your max loss, plus a charges estimate | `/in-budget cash --write` |
| `/in-risk` | Checks the trade against your limits: PASS, WARN or BLOCK | `/in-risk` |
| `/in-ticket` | A plain ticket for you to place by hand, and a paper journal | `/in-ticket show` |
| `/in-timemachine` | 10,000 simulated sessions and past breakout days for your plan | `/in-timemachine run` |
| `/in-alerts` | Price, stop and target alerts; NSE market clock | `/in-alerts clock` |
| `/in-analyst` | Quarterly results you paste in: what changed | see below |
| `/in-deals` | NSE bulk and block deals: who is buying or selling | `/in-deals summary --file trader/bulk.csv` |

## Stops and targets for /in-exit
- Stops: `or-mid` (opening-range midpoint), `or-low` (opening-range low), `price:1465`, `pct:1` (1% below entry), `atr:1.5` (1.5 times the average daily-range measure)
- Targets: `2R` (twice your risk), `1.5R`, or `price:1510`

## /in-analyst
It does not fetch results. Take the numbers from the company's results filing on NSE or BSE, or from your broker app.
```bash
python3 ~/.claude/skills/in-analyst/facts.py template > results.json
```
Fill in at least 5 quarters (oldest first), then ask Claude to run `/in-analyst` on `results.json`. It shows growth, margins and what changed.

## /in-deals
Run `fetch` to download today's bulk and block deal files. If NSE blocks it, save the CSV from the NSE website (Market Data, Large Deals) and use `--file`.

## Running a tool without Claude
Each skill is a Python script and also works on its own, for example `python3 ~/.claude/skills/in-budget/size.py cash --symbol RELIANCE --entry 1480 --stop 1465`.
