# TapeSwarm Economics Simulator

**Does running a TapeSwarm compute unit earn or lose money? A calculator, plus a one-page proposal for how the economics should work.**

> **Try it live:** https://suvom106.github.io/tapeswarm-economics-simulator/
> *(No wallet, no sign-in — open it and calculate. It works offline too, the Dec 5 snapshot is baked in.)*

---

## Why I built this

On Dec 3, Blonskr posted that he doesn't have a clear direction on TapeSwarm's economic rules yet, and asked if anyone has suggestions. I went looking for an answer with numbers — how much does one compute unit actually cost to run, what does it earn back, and what bounty size would make it pay?

There was no calculator anywhere. So I built one.

The numbers come from two places: Blonskr's Nov 30 essay (the 100 BEM worked example, the 50/40/10 split, the 100 BEM stake) and the Dec 3 closed test (500 units, 40,603 claims, 14,275 verified). API prices are the published rate cards for Claude, DeepSeek and Kimi. BEM and OKB prices load live from CoinGecko, and if that fails the page falls back to the Dec 5 snapshot.

## What it tells you

Set the bounty, the swarm size, the trial pace, the API cost, the hours and the days — the verdict updates live:

- **Daily cost** — what the trials cost you in API calls
- **Expected earnings** — your share of the bounty, and the jackpot if your unit makes the breakthrough
- **Daily P&L** — share-only, expected, and jackpot
- **Break-even bounty** — the bounty size at which an average unit stops losing money

At the defaults (1 unit, 100 BEM bounty, 500 competing units, 10 trials an hour, $0.044 a trial, BEM at $6.50), one unit loses about **$10.39 a day**, and the break-even bounty is **6,318 BEM**.

## The proposal

The calculator is only half of it. The other half is a one-page proposal, six rules:

1. **Size bounties from the break-even test** — publish the bounty together with the swarm size it assumes, instead of round numbers.
2. **Pay the share pool by valid contribution** — verified submissions and record improvements, never raw claim counts or uptime.
3. **Publish the bounty before the problem opens** — so everyone can run the numbers before staking 100 BEM.
4. **Keep the bounty locked and the clock open** — the publisher cannot withdraw a posted bounty, and there is no deadline.
5. **Stake stays a key, not an investment** — 100 BEM opens a slot and earns nothing by itself; all yield comes from verified work.
6. **Keep the costs public** — every large test reports units, submissions, verification rate and total spend, so anyone can re-run the math.

The full reasoning is on the page, in section 05.

## Use it

Just open the live link. Everything runs in the browser — no install, no keys, nothing to sign.

If you want to run it yourself, download `index.html` and open it. That is the whole site, one file.

English and Chinese — switch in the header.

## Contributing

This is open for anyone to improve. Found a wrong number? A better default? A missing source? Fork the repo, make the change, and send a pull request. If a figure on the page is wrong, open an issue with the source and I will fix it.

One small rule: every number on the page needs a source and a date. No made-up figures.

## Sources

- Blonskr's TapeSwarm essay (Nov 30, 2026) and draft specification
- Dec 3, 2026 closed-test recap (500 units, 40,603 claims, 14,275 verified)
- Published API price lists for the Claude, DeepSeek and Kimi model families
- BEM / OKB market prices (CoinGecko)

The economics are still draft design — undecided. Nothing here is financial advice.

## License

MIT — do what you want with it, just keep the license file. See [LICENSE](LICENSE).

Built by [@Zexo_hype](https://x.com/Zexo_hype)
