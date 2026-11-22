# Daily Trading Workflow

The order of commands for a trading day on NSE (09:15 to 15:30 IST). Each step uses the result of the one before.

**scan → news → entry → exit → time machine → budget → risk → ticket → (you place the order) → alerts → close**

| Step | When (IST) | Command | Result |
| --- | --- | --- | --- |
| 1. Find candidates | After 15:30 the day before, or before 09:15 | `/in-scanner daily --symbols RELIANCE,TCS,INFY` | Charts with a setup |
| 2. Check news | Before the open | `/in-news check RELIANCE TCS` | Flagged headlines |
| 3. Wait for the entry | After 09:30 | `/in-entry check RELIANCE --write` | The candle that confirms a breakout |
| 4. Plan the exit | Before entering | `/in-exit plan --write` | Stop-loss, target, reward:risk |
| 5. Test the plan | Before entering | `/in-timemachine run` | How often target or stop came first in the past |
| 6. Size it | Before entering | `/in-budget cash --write` | Number of shares |
| 7. Check risk | Before entering | `/in-risk` | PASS, WARN or BLOCK |
| 8. Make the ticket | If no BLOCK | `/in-ticket show` | A ticket to copy into Upstox by hand |
| 9. Place the order | You | Upstox app | Buy, then place the stop-loss order at once |
| 10. Set alerts | After buying | `/in-alerts from-plan` then `/in-alerts watch` | Bell at stop or target |
| 11. Record the result | After selling | `/in-ticket close --id 1 --exit 1503.5` | Result after charges |

## Worked example
```
/in-entry check RELIANCE --write
```
Say it reports: *TRIGGER: 5m bar closed above ₹1,478 at 09:40 IST, price ₹1,480.*
```
/in-exit plan --stop price:1465 --target 2R --write
```
Entry 1480, stop 1465, target 1510, reward:risk 2.00.
```
/in-budget cash --write
/in-risk
/in-ticket show
```
If `/in-risk` prints `BLOCK`, do not take the trade. Read the reason first.

You can also describe what you want in plain words ("how many shares of RELIANCE with entry 1480 and stop 1465") and Claude will pick the skill.
