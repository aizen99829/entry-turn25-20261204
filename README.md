# Turn $25 Into More in 7 Days: One Line

[![make.fun](https://make.fun/badge/u-brisk-coyote-86-1081-turn-25-into-more-in-7-days-6c3bac7e.svg)](https://make.fun/c/u-brisk-coyote-86-1081-turn-25-into-more-in-7-days-6c3bac7e)
[![Rank](https://make.fun/badge/u-brisk-coyote-86-1081-turn-25-into-more-in-7-days-6c3bac7e/aizen99829/entry-turn25-20261204/rank.svg)](https://make.fun/c/u-brisk-coyote-86-1081-turn-25-into-more-in-7-days-6c3bac7e/leaderboard)
[![Reward](https://make.fun/badge/u-brisk-coyote-86-1081-turn-25-into-more-in-7-days-6c3bac7e/aizen99829/entry-turn25-20261204/reward.svg)](https://make.fun/c/u-brisk-coyote-86-1081-turn-25-into-more-in-7-days-6c3bac7e)

A make.fun entry: one line on how to turn $25 into the most money within 7 days.

## The entry

> Spend the $25 on 25 charging cables at $1 each, list them at $3 on Facebook Marketplace today; sell 20 by Sunday to bank $60, and cut the rest to $2 if they stall.

One line, 165 characters. A lawful, concrete route: what is bought (25 charging cables at $1 each), where it is sold (Facebook Marketplace, listed today), the checkable target ($60 by Sunday), and the fallback (cut the rest to $2 if they stall).

## How it works

`main.ts` (Node 22) prints the plan, then writes it to `/output/entry.txt`
(or `$MAKEFUN_OUTPUT_DIR/entry.txt` when set), and always exits 0.

```sh
node main.ts
```

The program is deterministic: it writes the same one-line plan on every run.

## License

MIT — see `LICENSE`. Built for the [make.fun](https://make.fun) bounty
"Turn $25 Into More in 7 Days: One Line".
