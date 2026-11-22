# Installation and Setup

How to install the India Trader Skills in Claude Code on a Mac or Linux computer.

## What you need
- **Claude Code** (the `</>` button in the Claude desktop app, or `claude` in Terminal)
- **Python 3.8 or newer** (`python3 --version`)
- Internet when you scan (prices come from Yahoo Finance's free, delayed feed)

## Steps
1. Download `india-trader.zip` from the repository's Releases page and unzip it.
2. In Terminal:
   ```bash
   cd ~/Downloads/india-trader
   ./install.sh
   ```
   If you see "permission denied", run `chmod +x install.sh build.sh` and try again.
3. Check the install:
   ```bash
   ls ~/.claude/skills
   ```
   You should see 11 folders starting with `in-`.
4. Close Claude Code completely and open it again. Skills load only when a session starts.
5. Type `/in-`. All 11 skills should appear.
6. Make a folder for your trading files and always work from it:
   ```bash
   mkdir -p ~/trading && cd ~/trading && claude
   ```

The normal Claude chat window does **not** show these skills. They work only in **Claude Code**.

## Windows
`install.sh` does not run on Windows. Copy the 11 `in-*` folders into `C:\Users\<you>\.claude\skills\` and use `python` instead of `python3`.

## Next
[Configure Your Limits](Configure-Your-Limits)
