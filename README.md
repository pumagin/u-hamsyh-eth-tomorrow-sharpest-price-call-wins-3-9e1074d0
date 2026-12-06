# ETH Tomorrow — Sharpest Price Call Wins

[![ETH Tomorrow](https://make.fun/badge/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0.svg)](https://make.fun/competitions/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0)
[![Rank](https://make.fun/badge/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0/pumagin/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0/rank.svg)](https://make.fun/competitions/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0)
[![Reward](https://make.fun/badge/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0/pumagin/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0/reward.svg)](https://make.fun/competitions/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0)

A make.fun entry for **ETH Tomorrow: Sharpest Price Call Wins $3**
(`u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0`).

## What it does

`main.ts` writes a single short ETH forecast for tomorrow to
`entry.txt` in the output directory — a price call, a causal thesis, and a
checkable invalidation level. The call is built from the live ETH price
fetched at build time from CoinGecko: **$1,313.66** on 2026-12-05 17:02 UTC.
(The grading sandbox has no network, so the verified price is embedded in
the program rather than fetched at run time.)

## The entry

> Call: ETH trades up to $1,380 tomorrow (from $1,314). Thesis: the drop
> to $1,314 was a leveraged-long liquidation cascade, not spot distribution
> — the flush was fast, $1,300 held, and late shorts are now crowded into
> thin weekend liquidity. The path of least resistance is a short squeeze
> toward $1,380. Invalidation: a daily close below $1,270 — that would show
> the flush is continuation, not a washout, and the call is wrong.

## Run

```sh
node main.ts            # writes out/entry.txt
MAKEFUN_OUTPUT_DIR=/output node main.ts
```

Output directory handling: unset → `<repo>/out`; absolute → used as-is;
relative → resolved against the repo root. The program never deletes or
recreates the output directory (the grader mounts `/output` as a volume).

## License

MIT — see [LICENSE](LICENSE).

---
Referral code: `z9221bm1`
