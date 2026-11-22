# FAQ

## Does it place orders for me?
No. It has no broker connection and asks for no passwords or keys. `/in-ticket` writes a ticket and you place the order yourself in Upstox or any other broker.

## Does it give stock tips or tell me what to buy?
No. The scanner lists charts that match a rule. That is not a recommendation.

## Is it free?
Yes. It is open source under the MIT license and uses free, delayed Yahoo Finance data.

## Does it work with Upstox?
It produces a ticket you can follow in the Upstox app (or any broker app). There is no Upstox API connection.

## Which markets does it cover?
NSE stocks, the Nifty 50, Bank Nifty and Sensex indices, and Nifty, Bank Nifty and Sensex option lots.

## Is the price data live?
No. It is delayed and can have gaps. Check the live price in your broker app before you act.

## Can I use it with ₹10,000?
Yes for shares and ETFs. For options, one lot often risks more than a small account's loss limit, so the tool may say 0 lots.

## Does it work on Windows?
`install.sh` does not run on Windows. Copy the `in-*` folders to your `.claude\skills` folder by hand. See [Installation and Setup](Installation-and-Setup).

## Do I need Claude Code?
The skills are made for Claude Code. Each Python script also runs by itself in Terminal.

## Has it been tested?
43 automated tests pass on made-up data. It has not been tested on live market data, and the NSE download links may need the `--file` fallback.

## What does the stop-loss number mean?
It is where your idea has failed. A stop is a plan, not a guarantee: a gap can fill past it.
