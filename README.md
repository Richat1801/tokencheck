# Preflight — check the token before you swap

Preflight is a free, single-page web app that gives any Solana token a
plain-language safety report **before** you swap into it — the same idea as a
pilot's pre-flight checks before takeoff. Paste a token mint address and
Preflight runs six checks and turns them into a 0–100 score with a
simple verdict: **RELATIVELY SAFE**, **CAUTION**, or **HIGH RISK**.

Built for the CoinGecko "Long Tail" hackathon (Superteam Earn, Consumer track).
The idea comes from real behaviour: everyday traders on Solana lose money to
tokens with no liquidity, active mint authorities, or three wallets holding the
whole supply. Preflight puts the checks a careful trader would run into one
page anyone can understand.

**Live demo:** https://richat1801.github.io/tokencheck/

## The six checks

| Check | What it looks at | Green | Red |
|---|---|---|---|
| **Liquidity** | Total USD reserves across the token's top pools (GeckoTerminal) | ≥ $250K | < $1K |
| **Pool age** | Age of the oldest pool | ≥ 90 days | < 1 day |
| **Mint authority** | Solana mint account: can the issuer print more tokens? | Revoked (null) | Still active |
| **Freeze authority** | Solana mint account: can the issuer freeze wallets? | None (null) | Still active |
| **Holder concentration** | Share of supply held by the 10 largest accounts | ≤ 20% | > 50% |
| **Market activity** | Trades and volume in the last 24 hours | ≥ 500 trades | < 10 trades |

Each check shows a green / yellow / red light, the measured value, and a short
explanation written for non-technical users.

## Scoring

Each check carries a weight (liquidity 25, mint authority 20, pool age 15,
freeze authority 15, holder concentration 15, market activity 10). The score
is the weighted percentage of points earned. Two hard caps apply: if the mint
or freeze authority is still active, the score is capped at 74 — a token whose
issuer can print or freeze can never be labelled "relatively safe" — and if
total liquidity is under $1,000, the score is capped at 44, because with that
little liquidity there is effectively no exit.

Verdicts: **75–100 RELATIVELY SAFE · 45–74 CAUTION · 0–44 HIGH RISK**.
If a check cannot be loaded (for example the public Solana RPC rate-limits
the holder lookup), it is shown as "unavailable" and excluded from the score
rather than silently treated as safe.

## How it works / data sources

Preflight is a fully static site — everything runs in the visitor's browser,
no server, no tracking, nothing is uploaded.

- **CoinGecko (GeckoTerminal API)** — `https://api.geckoterminal.com/api/v2`
  - Token profile, price and FDV: `GET /networks/solana/tokens/{mint}`
  - Pools, liquidity, 24h volume and buy/sell counts:
    `GET /networks/solana/tokens/{mint}/pools`
  - GeckoTerminal is CoinGecko's on-chain data product; it is the market-data
    source for four of the six checks.
  - The public API is keyless. Optionally, a user can paste their own free
    CoinGecko demo API key in the app — it is stored only in their browser's
    localStorage and sent as the `x-cg-demo-api-key` header.
- **Solana blockchain (public JSON-RPC)** — `https://api.mainnet-beta.solana.com`
  - `getAccountInfo` (jsonParsed) on the mint account reads the mint and
    freeze authorities directly from the token's on-chain mint record.
  - `getTokenLargestAccounts` + `getTokenSupply` compute the top-10 holder
    share of total supply.

## Run it locally

No build step and no dependencies. Any static server works:

```bash
cd tokencheck
python3 -m http.server 8000
# open http://localhost:8000
```

Or just open `index.html` in a browser.

## Honest limitations

- **Liquidity totals** are summed over the top 40 pools returned by the API,
  not every pool in existence.
- **Holder concentration** counts the largest token *accounts*. Exchange
  wallets and liquidity-pool vaults appear in that list, so an established
  token can look more concentrated than its real user base is. The app says
  this next to the result.
- **Pool age** is the age of the oldest pool CoinGecko indexes. A token that
  migrated to a new DEX can look younger than it is.
- **Public RPC rate limits** can occasionally make the holder check
  unavailable; the app retries and then degrades gracefully.
- Preflight reads *structural* risks only. It cannot detect every scam
  pattern (e.g. sell taxes in some Token-2022 extensions, social engineering,
  or a team about to abandon a project). A green report is **not** investment
  advice and never a guarantee.

## Tech

One HTML file with inline CSS and vanilla JavaScript. No frameworks, no build
step, no external assets or fonts — it loads fast on a phone, which is where
most of its users will open it.
