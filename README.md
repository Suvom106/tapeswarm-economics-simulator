# TapeSwarm Economics Simulator

Does running a TapeSwarm compute unit earn or lose money? This page answers the founder's open question with numbers — a calculator plus a one-page economics proposal.

**Live demo:** https://suvom106.github.io/tapeswarm-economics-simulator/

## What it does

- **Calculator** — set the bounty, swarm size, trial pace, API cost, hours and days; the verdict updates live: daily cost, expected earnings, daily P&L and the break-even bounty.
- **The split** — 50% breakthrough / 40% share / 10% platform, checked against Blonskr's Nov 30 essay.
- **The test evidence** — the Dec 3 closed test: 500 units, 40,603 claims, 14,275 verified (35.2%).
- **The proposal** — three rules to make bounties pay: size them from the break-even test, pay the share pool by valid contribution, publish the bounty with the swarm size it assumes.
- **Live prices** — BEM and OKB fetched from CoinGecko on load, with a Dec 5, 2026 snapshot fallback.

## Defaults

1 unit · 100 BEM bounty · 500 competing units · 10 trials/hour · $0.044/trial (Claude Sonnet 5.5 @ 10,000 tokens) · 24 h/day · 7 days · BEM $6.50

→ daily cost $10.56 · P&L −$10.49 share-only / −$10.39 expected / +$35.94 jackpot · break-even 6,318 BEM expected ($41,067) / 14,215 BEM share-only ($92,400).

## No wallet, no sign-in

Pure frontend. Open `index.html` or the live link and calculate. No chain interaction, no keys, nothing to install.

## Sources

- Blonskr's TapeSwarm essay (Nov 30, 2026) and draft specification
- Dec 3, 2026 closed-test recap (500 units, 40,603 claims, 14,275 verified)
- Published API price lists for the Claude, DeepSeek and Kimi model families
- BEM / OKB market prices (CoinGecko)

## Language

English / 中文 — toggle in the header.

Built by [@Zexo_hype](https://x.com/Zexo_hype)
