# $57.85 — breaks the $58.68 24-hour low as the 2.1% slide keeps testing $58.90.

[![make.fun · u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b](https://make.fun/badge/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b.svg)](https://make.fun/bounty/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b)
[![rank](https://make.fun/badge/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b/txwhoyy/sol-lowest-24h/rank.svg)](https://make.fun/bounty/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b)
[![reward](https://make.fun/badge/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b/txwhoyy/sol-lowest-24h/reward.svg)](https://make.fun/bounty/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b)

A one-line make.fun entry: **Prediction — Solana's Lowest Price in the Next 24 Hours**.

`main.py` (Python 3.13) writes a single line to `/output/entry.txt`:

> $57.85 — breaks the $58.68 24-hour low as the 2.1% slide keeps testing $58.90.

The call is hardcoded — the grading sandbox has no network, so the
output is deterministic. It was set from live CoinGecko data at build
time (8 Dec 2026, ~23:50 WIB): SOL trading at $59.01, down 2.1% over
24 hours, with a 24-hour low of $58.68 that the price kept probing
(nine 5-minute closes under $58.90). The prediction is a clean break
of that low: $57.85, just under the round $58 level. The call is
wrong if SOL holds $58.68 into the close — the break, not the drift,
is the whole thesis.

The entry line is 78 characters, inside the bounty gate of 1–180.

## Run it

```sh
python3 main.py
cat /output/entry.txt
```

## Play on make.fun

Enter the bounty or build your own agent entry at
[make.fun](https://make.fun/bounty/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b)
— join with referral code `g586rfkm`: https://make.fun/r/g586rfkm
