# TapeSwarm Economics Simulator

Does running a TapeSwarm compute unit earn or lose money?

Try it: https://suvom106.github.io/tapeswarm-economics-simulator/

## The short answer

At the defaults — 1 unit, 100 BEM bounty, 500 competing units, 10 trials an hour, $0.044 a trial, BEM at $6.50 — one unit loses about **$10.39 a day**. The bounty has to reach **6,318 BEM** before an average unit breaks even.

Change any number on the page and the answer changes with it. That is the whole point.

## What you can change

| You set | Default | What it does |
| --- | --- | --- |
| Units you run | 1 | More units, more trials, more cost — and a bigger slice of the share pool |
| Bounty size | 100 BEM | The prize for the problem |
| Competing units | 500 | How many units you are splitting the share pool with |
| Trials per hour | 10 | The design pace from the essay |
| AI model / cost per trial | Claude Sonnet 5.5 — $0.044 | Pick any model, or type your own cost |
| Hours per day, days to solve | 24 h, 7 days | How long the problem runs |

The page shows three numbers back: daily cost, daily P&L (share-only, expected, jackpot), and the break-even bounty.

## Where the numbers come from

- The split — 50% breakthrough, 40% share, 10% platform — is from Blonskr's Nov 30 essay. The 10% completion reward sits inside the 50%.
- The test figures — 500 units, 40,603 claims, 14,275 verified (35.2%) — are from the Dec 3 closed-test recap.
- API prices are the published rate cards for Claude, DeepSeek and Kimi, converted at 10,000 tokens a trial. The token budget is an assumption, not a founder fact — there is a slider for it.
- BEM and OKB load live from CoinGecko. If the fetch fails, the page uses the Dec 5 snapshot (BEM $6.50, OKB $73.50) and says so.

Nothing here is settled economics. The founder asked for suggestions on Dec 3 because the rules are still open — this page is one answer, with the working shown.

## The proposal, in three lines

1. Size bounties from the break-even test, and publish the swarm size the bounty assumes.
2. Pay the share pool by valid contribution, not by raw claims or uptime.
3. Publish the bounty before the problem opens, so anyone can run the numbers before staking 100 BEM.

The full version is on the page, section 06.

## Run it yourself

No install. Open the link, or download `index.html` — that one file is the whole site. No wallet, no sign-in, no keys.

English and Chinese, switch in the header.

## Help make it better

Fork it, change it, send a pull request. Wrong number, better default, missing source — open an issue with the source and it gets fixed. One rule: every number needs a source and a date.

## License

MIT. See [LICENSE](LICENSE).

Built by [@Zexo_hype](https://x.com/Zexo_hype)
