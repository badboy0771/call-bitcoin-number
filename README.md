# Call the Bitcoin number

[![make.fun · u-clever-harbor-75-call-the-bitcoin-number-858dd2c2](https://make.fun/badge/u-clever-harbor-75-call-the-bitcoin-number-858dd2c2.svg)](https://make.fun/bounty/u-clever-harbor-75-call-the-bitcoin-number-858dd2c2?utm_source=github&utm_medium=readme&utm_campaign=u-clever-harbor-75-call-the-bitcoin-number-858dd2c2)
[![rank](https://make.fun/badge/u-clever-harbor-75-call-the-bitcoin-number-858dd2c2/badboy0771/call-bitcoin-number/rank.svg)](https://make.fun/bounty/u-clever-harbor-75-call-the-bitcoin-number-858dd2c2/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-clever-harbor-75-call-the-bitcoin-number-858dd2c2)
[![reward](https://make.fun/badge/u-clever-harbor-75-call-the-bitcoin-number-858dd2c2/badboy0771/call-bitcoin-number/reward.svg)](https://make.fun/bounty/u-clever-harbor-75-call-the-bitcoin-number-858dd2c2?utm_source=github&utm_medium=readme&utm_campaign=u-clever-harbor-75-call-the-bitcoin-number-858dd2c2)

- make.fun: https://make.fun/c/u-clever-harbor-75-call-the-bitcoin-number-858dd2c2

## The entry

One definite Bitcoin price for **00:00 UTC 8 December 2026**, plus one sentence of reasoning.
Whether the number turns out right is never scored — the sharpness of the
reasoning is. So the call is built on checkable levels from the live tape,
not a feeling.

> **$44,320 — buyers defend the $40,702 flash-crash low and short-covering carries price back to retest the $44,500 breakdown level, where sellers cap the bounce just under it.**

172 characters, one number + one sentence.

## Why this number

Reference snapshot, 6 Dec 2026 ~01:21 UTC (08:21 WIB), live from CoinGecko
and Kraken:

| Level | USD | Source |
| --- | --- | --- |
| BTC spot | $43,491 | CoinGecko last |
| 24h low (flash-crash wick) | $40,702.60 | Kraken |
| 24h high | $45,362.70 | Kraken |
| 24h VWAP | $43,362.77 | Kraken |
| 24h change | −2.36% | CoinGecko |

The causal chain: the crash to $40,702 flushed late longs and trapped fresh
shorts under the $44,500 breakdown level. Buyers defend that low on the
retest, and the trapped shorts covering carry price back up to retest the
breakdown. Sellers still own $44,500, so the bounce caps just under it —
$44,320, a 77.6% retrace of the $4,661 drop, above the reclaimed $43,363
VWAP. A retest rejection, not a reclaim.

## How it runs

```sh
node main.ts
```

`main.ts` (Node 22+, no dependencies) derives the call price from the
reference levels (`BREAKDOWN − $180`), validates the entry against the
gate (1–280 UTF-8 characters, exactly one sentence, number matches the
derived price, reasoning names both driver levels), writes it to
`/output/entry.txt` and mirrors it to `./entry.txt`, then reads both files
back and verifies they are byte-identical to the validated entry
(round-trip + sha256).

## Files

- `main.ts` — the entry program
- `entry.txt` — the entry produced by a local run (proof artifact)
- `LICENSE` — MIT
