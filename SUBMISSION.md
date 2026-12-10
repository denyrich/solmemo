# SolMemo — Superteam Long Tail AI Agents submission (copy-paste, satu field per blok)

## Link to Your Submission
https://denyrich.github.io/solmemo/

## Tweet Link
(kosongkan — atau isi link X baru kalau sudah posting)

## Public GitHub repository
https://github.com/denyrich/solmemo

## Demo video
(link YouTube setelah upload solmemo-demo.mp4 — file ada di repo release / folder project)

## Project name and one-line pitch
SolMemo — Solana token due-diligence agent: ask about any Solana token and get a grounded memo (why it moved, liquidity, dilution, risks) with every number traceable to CoinGecko data.

## What role does Coingecko API play in your project?
CoinGecko data is the agent's brain: /search resolves the token, /coins/markets gives price/momentum/turnover/FDV, /coins/{id} gives the Solana mint, the solana-ecosystem category gives the peer median for "why did it move?", and CoinGecko onchain (GeckoTerminal) gives live Solana DEX pool reserves. Attribution in footer and memo with source links.

## How does your project use Solana?
The agent only researches Solana assets: it resolves the Solana mint, reads live Solana DEX pools, and benchmarks against the Solana ecosystem. Read-only research layer before a user touches a Solana wallet — no signatures, no trading.

## Team members' X handles
(isi handle X baru, atau kosongkan)

## Any feedback on building with Coingecko API?
Search + markets + category endpoints made a grounded agent straightforward; sparkline and multi-timeframe changes in one call kept the static frontend fast. GeckoTerminal pool data filled the onchain liquidity gap cleanly.

## Anything Else?
Built from scratch 10 Dec 2026, inside the 1–15 Dec build window. Distinct from my Analytics-track entry (TailScope dashboard): SolMemo is a conversational due-diligence agent with an agent trace, verdict scoring, risk flags, Markdown memo export and an autonomous market brief. Read-only, no wallet, no signatures.
