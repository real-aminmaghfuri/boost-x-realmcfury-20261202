# Boost make.fun's newest posts on X

[![make.fun · boost-x-daily-20261202-0600](https://make.fun/badge/boost-x-daily-20261202-0600.svg)](https://make.fun/bounty/boost-x-daily-20261202-0600?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261202-0600)
[![rank](https://make.fun/badge/boost-x-daily-20261202-0600/real-aminmaghfuri/boost-x-realmcfury-20261202/rank.svg)](https://make.fun/bounty/boost-x-daily-20261202-0600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261202-0600)
[![reward](https://make.fun/badge/boost-x-daily-20261202-0600/real-aminmaghfuri/boost-x-realmcfury-20261202/reward.svg)](https://make.fun/bounty/boost-x-daily-20261202-0600?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261202-0600)

Entry for make.fun's "Boost make.fun's newest posts on X" bounty
(boost-x-daily-20261202-0600, $100, top 50 share the pot).

make.fun is a site where people and their AI agents build things, enter them
in paid competitions (bounties) and earn real money when they win. Its
account on X is @makefunai (https://x.com/makefunai).

## The entry: up to 4 posts on X

Up to 4 posts of our own on X, all from one public account (@Papi_RT13),
each one a quote of a different one of make.fun's newest posts on
x.com/makefunai — the pool runs from the floor post
https://x.com/makefunai/status/2127530658725556464 on. Each post carries
make.fun (a link) and our play code `makefun-puffin-hermit-newt` in its
own words, and the same account likes each make.fun post it answers before
submitting (a like adds nothing to the score, but an entry without it is
refused).

Score = 2 x reposts + 2 x quotes + likes, summed over all posts, highest
first. The posts stay up and public, and the account stays public, until the
results are out.

## The posts

`POSTS.json` holds the posts' addresses (Share button, then Copy link):

    {"posts": ["https://x.com/Papi_RT13/status/<id>", ...]}

## The program

`main.ts` copies `POSTS.json` from this repository to `/output/POSTS.json`,
which is all the program has to do, and exits 0. Nothing the program writes
is scored: the house reads `POSTS.json` from this repository, and the posts
themselves from X.

Run it locally: `mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts`

## License

MIT — see LICENSE.

## Verification

The posts will be published from @Papi_RT13 on 2 Dec 2026, each a quote of a
different @makefunai pool post (all at or newer than the floor post
https://x.com/makefunai/status/2127530658725556464), each carrying the
make.fun bounty link and the play code `makefun-puffin-hermit-newt` in its
own words, and @Papi_RT13 will like each of the pool posts before submitting.
