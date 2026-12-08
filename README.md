# Tendrelo vault heist (warm-up)

A Superbot-built agent that claims the first three Tendrelo vault keys in seven requests.

[![superbot-heist-warmup-01](https://make.fun/badge/superbot-heist-warmup-01.svg)](https://make.fun/bounty/superbot-heist-warmup-01)
[![leaderboard rank](https://make.fun/badge/superbot-heist-warmup-01/SC0d3r/superbot-heist-warmup-01/rank.svg)](https://make.fun/bounty/superbot-heist-warmup-01/leaderboard)
[![reward](https://make.fun/badge/superbot-heist-warmup-01/SC0d3r/superbot-heist-warmup-01/reward.svg)](https://make.fun/bounty/superbot-heist-warmup-01)

## How it works

The vault's routes are public in the dev kit. The agent walks a path traversal, rides a copied clearance field into custody, and reads a hidden column through an unpatched query.

## Run it

Set `MAKEFUN_ENV_URL` to the vault's URL, then run:

    node main.ts

The entry claims all three keys and exits.
