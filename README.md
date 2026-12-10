# SolMemo — Solana Token Due-Diligence Agent

**Live app:** https://denyrich.github.io/solmemo/
**Hackathon:** Superteam × CoinGecko “Long Tail” (1–15 Dec 2026) · Track: **AI Agents**
**Built from scratch during the hackathon window (10 Dec 2026).**

Ask about any Solana token — ticker, name, or mint address. SolMemo is a research
agent: it resolves the token, gathers live market + onchain pool data, benchmarks
it against the Solana ecosystem, and writes a due-diligence memo where every
number is traceable to its source. It also runs an autonomous market brief
(biggest ecosystem movers + trending Solana pools) with one click.

![SolMemo memo](docs/screenshot-memo.png)
![SolMemo brief](docs/screenshot-brief.png)

## How CoinGecko API is used (core of the product)

- `GET /api/v3/search?query=` — resolve a ticker/name to a CoinGecko coin id.
- `GET /api/v3/coins/markets?ids=&sparkline=true&price_change_percentage=1h,24h,7d`
  — price, market cap, FDV, 24h volume, momentum chain, ATH drawdown.
- `GET /api/v3/coins/{id}` — Solana mint address from `platforms.solana`.
- `GET /api/v3/coins/markets?category=solana-ecosystem` — ecosystem median 24h
  move and biggest movers, so “why did it move?” is answered relative to peers.
- CoinGecko onchain (GeckoTerminal)
  `GET /api/v2/networks/solana/tokens/{mint}/pools` and
  `GET /api/v2/networks/solana/trending_pools` — DEX pool reserves, volume, links.
- Attribution: “Data provided by CoinGecko” in the footer and memo, with
  per-token CoinGecko / GeckoTerminal source links.

The public API works keyless for the demo. A free CoinGecko Demo key (or the
hackathon Analyst plan) raises rate limits — see `.env.example`. No keys committed.

## How Solana is used

The agent only researches Solana assets: it resolves the Solana mint, reads live
Solana DEX pools (reserves, volume, pool age links), and benchmarks against the
Solana-ecosystem category. It is deliberately read-only — no wallet connection,
no signatures, no trading — it is the research layer before a user touches a
Solana wallet.

## The memo (grounded, no invented numbers)

Verdict score 0–100 from mechanical inputs only: 7d momentum, turnover
(volume ÷ market cap), FDV/market-cap dilution, ATH drawdown and DEX reserve
depth. Risk flags call out thin turnover, extreme turnover (possible wash
trading), heavy dilution, −90% ATH drawdown and shallow pools. The agent trace
panel shows each data-gathering step, and the memo exports as Markdown.

## Run locally

```bash
git clone https://github.com/denyrich/solmemo.git
cd solmemo
python3 -m http.server 8000   # or just open index.html
```

Zero dependencies, one static file, deployable anywhere (GitHub Pages in production).

## Disclaimer

Research tooling, not financial advice. Long-tail tokens are illiquid and risky;
always verify mint addresses and liquidity before any transaction.
