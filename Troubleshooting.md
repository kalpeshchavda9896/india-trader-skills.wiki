# Troubleshooting

| Problem | What to do |
| --- | --- |
| `/in-` shows nothing | Use **Claude Code**, not the normal chat. Close and reopen it. Check `ls ~/.claude/skills`. |
| "could not fetch ... HTTP 403/404" | NSE or Yahoo blocked or changed the link. Save the file from the website and use `--file` or `--offline`. |
| "no data" or "market closed" | NSE is open Monday to Friday, 09:15 to 15:30 IST, except holidays (not checked by these tools). |
| Prices look old | Yahoo's free data is delayed. Check your broker app. |
| `/in-risk` says `stale` | The order is from another day. Run `/in-budget ... --write` again today. |
| `0 shares` or `0 lots` | One unit already breaks a limit. Look at `trader/config.json`. |
| An index symbol is not found | Use `NIFTY`, `BANKNIFTY` or `SENSEX`. FINNIFTY and MIDCPNIFTY are best effort. |
| Python not found | Install Python 3 and use `python3` (Windows: `python`). |
| Files not where you expect | The tools write to a `trader/` folder in the folder you opened. Open the same folder each time. |

Still stuck? Open an issue on the repository with the exact error message and the command you ran.
