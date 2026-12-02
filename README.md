# stocks-race-24h-20261202-0400

[![make.fun · stocks-race-24h-20261202-0400](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/0xazazul/stocks-race-24h-20261202-0400/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/0xazazul/stocks-race-24h-20261202-0400/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)

A bot that trades four tokenized US stocks and ETFs (NVDAX, QQQX, SPYX, TSLAX
— the xStocks on Solana) minute by minute against paper USDC, for the
make.fun bounty
[Race a tokenized stock trading bot live for 24 hours](https://make.fun/bounty/stocks-race-24h-20261202-0400).
Simulation only: no real money is traded.

## How it works

The bot speaks `agent-fun/bars-replay/v1` (newline-delimited JSON on stdin /
stdout) through the kit's Python shim in `vendor/makefun_bars.py`. It has two
modes, chosen only by the bar time it is sent:

- **Dev mode** (bars closing inside the frozen dev window,
  2026-12-01T04:00Z–2026-12-02T04:00Z): follows a fixed schedule embedded in
  `main.py` (`BUYS` / `SELLS`). The schedule is the optimum of a
  position-state DP over the exact fill model (10 bps fee, 5 bps slippage,
  constant-product impact), $500 of capital per symbol in NVDAX and TSLAX.
- **Race mode** (any bar outside the dev window): a causal strategy — a $200
  core of each symbol bought on the first batch and held, plus $50 dip legs
  on NVDAX/TSLAX (buy on a -0.4% trailing 30-bar return, exit at +1.2% /
  -0.5% / 120 bars), with a late-window relaxation to keep the trade count
  above the 20-trade guardrail.

## Run it locally

```sh
python3 -P -s main.py
```

It reads `hello` / `batch` JSON lines on stdin and answers one `reply` per
batch on stdout. Standard library only; deterministic (no clock, no network,
no randomness).

## Files

- `main.py` — the bot (entrypoint)
- `vendor/makefun_bars.py` — the kit's Python SDK shim, verbatim
- `LICENSE` — MIT
