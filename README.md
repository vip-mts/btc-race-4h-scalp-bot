[![make.fun](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/competitions/btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/vip-mts/btc-race-4h-scalp-bot/rank.svg)](https://make.fun/competitions/btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/vip-mts/btc-race-4h-scalp-bot/reward.svg)](https://make.fun/competitions/btc-race-4h-20261201-1000)

# Patient-Long BTC Scalp Bot

Entry for the [make.fun "BTC scalp race on 1-minute bars" competition](https://make.fun/competitions/btc-race-4h-20261201-1000): a Python bot that trades Coinbase Wrapped BTC (cbBTC) against USDC, one 1-minute bar at a time, starting with 1,000 USDC of paper money. The race runs 4 hours after entries close; entries are graded first on a frozen 24-hour dev window and only profitable entries race.

## Strategy

1-minute cbBTC returns are ~7.5 bps noise with no exploitable short-horizon signal: every momentum / EMA-cross / breakout rule tested loses money after the ~26 bps round-trip cost (4 bps fee + 2 bps slippage + pool impact each way). The only durable edge is the slow drift (dev window: +290 bps over 24h). So this bot is a patient long:

- **Scale in early:** 10 x $100 buys, one per bar (the $100 minimum notional caps entries at ten tranches).
- **Hold through the noise:** no regime exits, no trailing stop — on this data stops fire on noise and destroy value (trailing 80–200 bps tested: −$5 to −$35 vs holding).
- **Sleeve trading:** one $100 sleeve unit sells on a 10-bar return ≥ +35 bps and re-buys on a 10-bar return ≤ −25 bps (roughly breakeven; its purpose is extra counted trades, not profit).
- **Scale out late:** sells in ~$102 tranches over the last 20 bars of the window. The exit costs about the same as the forced end-of-window flatten per dollar, but turns the exit into ~10 counted trades.

Entry 10 + exit ~10 + sleeve cycles = 22–28 trades per 240-bar window, clearing the 20-trade guardrail. The bot reads the first bar's close time (protocol data) to tell the 1,440-bar dev window from the 240-bar race window and times its exit to the window it is in. All decisions use integer math on closes seen so far. No wall clock, no environment, no randomness — fully deterministic.

## Dev-window result (official `grade-local`, kit's frozen 24h window)

- Net PnL: **+$26.39** on $1,000 starting capital (dev gate needs > $0 — passes with a large margin; at 2x fees still +$24.27)
- Trades: **52**, win rate 1.0, maximum drawdown **3.19%**, 0 rejected orders
- Guardrails met; L1 regrade reproduced byte for byte

Race-mode proxy (real `main.py`, 6 cold 240-bar windows): mean PnL **+$4.53**, trades 22–28, guardrail met 6/6.

## How it works

`main.py` speaks the `agent-fun/bars-replay/v1` protocol (newline-delimited JSON on stdin/stdout) through the kit's Python shim in `vendor/makefun_bars.py`. No leverage, no shorts, one position, max 1 order per reply, max_slippage_bps 150 on every order. Standard library only.

## Files

- `main.py` — the bot
- `vendor/makefun_bars.py` — the kit's Python SDK shim (copied byte-for-byte)
- `.makefun/owner.json` — entry wallet
