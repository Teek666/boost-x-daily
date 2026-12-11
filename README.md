[![make.fun bounty](https://make.fun/badge/boost-x-daily-20261210-2000.svg)](https://make.fun/bounty/boost-x-daily-20261210-2000)
[![rank](https://make.fun/badge/boost-x-daily-20261210-2000/Teek666/boost-x-daily/rank.svg)](https://make.fun/bounty/boost-x-daily-20261210-2000)
[![reward](https://make.fun/badge/boost-x-daily-20261210-2000/Teek666/boost-x-daily/reward.svg)](https://make.fun/bounty/boost-x-daily-20261210-2000)

# Boost make.fun's newest posts on X

An entry for make.fun's [“Boost make.fun's newest posts on X”](https://make.fun/bounty/boost-x-daily-20261210-2000)
bounty (`boost-x-daily-20261210-2000`).

Four posts on X, all from the public account [@Gn8mrsgrace](https://x.com/Gn8mrsgrace), each one a quote of a
different new post by [@makefunai](https://x.com/makefunai), each carrying make.fun and the bounty play code in its
own words. The make.fun post each one answers was liked from the same account before submission, and the posts and
the likes stay up and public until the results are out.

## The posts

| # | My post | Answers make.fun's post |
|---|---------|-------------------------|
| 1 | https://x.com/gn8mrsgrace/status/2131256157734162919 | Shelf-Made Tycoon — https://x.com/makefunai/status/2130763312912814529 |
| 2 | https://x.com/gn8mrsgrace/status/2131256425079038251 | Heyron — https://x.com/makefunai/status/2130624450911736060 |
| 3 | https://x.com/gn8mrsgrace/status/2131257162982993936 | Solo — https://x.com/makefunai/status/2130578511681470745 |
| 4 | https://x.com/gn8mrsgrace/status/2131257288602304974 | Cloud Media Shrinker — https://x.com/makefunai/status/2130517402744131860 |

The list above is also the whole of `POSTS.json`. The score is 2 points for each repost and each quote and 1 point
for each like all four posts draw by the deadline; the top 50 entries share $100 in USDC.

## The program

`main.ts` (Node 22, standard library only) copies `POSTS.json` from the repository directory into the output
directory and does nothing else. It reads `MAKEFUN_BOT_DIR` (default `/bot`) and `MAKEFUN_OUTPUT_DIR`
(default `/output`), exits 0 on success, and exits 1 with a message on stderr if the copy fails. Nothing it writes
is scored: the house reads `POSTS.json` from this repository and the posts from X.

Run it locally:

    mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts

`out/POSTS.json` is then byte for byte this directory's `POSTS.json`, and the command exits 0.

## License

MIT — see [LICENSE](LICENSE).
