# Preflight — check the token before you swap

Preflight is a free, single-page web app that gives any Solana token a
plain-language safety report **before** you swap into it — the same idea as a
pilot's pre-flight checks before takeoff. Paste a token mint address and
Preflight runs seven checks and turns them into a 0–100 score with a
simple verdict: **CLEARED FOR TAKEOFF**, **CHECK THE FLAGS**, or **DON'T BOARD**.

Built for the CoinGecko "Long Tail" hackathon (Superteam Earn, Consumer track).
The idea comes from real behaviour: everyday traders on Solana lose money to
tokens with no liquidity, active mint authorities, or three wallets holding the
whole supply. Preflight puts the checks a careful trader would run into one
page anyone can understand.

**Live demo:** https://richat1801.github.io/tokencheck/

## Beyond the score

- **Launch radar** — the home page lists the newest Solana pools
  (GeckoTerminal `new_pools`) with a *quick-look* badge computed from
  liquidity + pool age only. It is deliberately labelled "quick look": it is
  a triage signal, not the full score. A **trap strip** above the list
  counts how many of the newest pools are quick-look risky *and* were
  created within the last hour ("⚠ 6 of the 10 newest tokens look like
  traps"), and every row is tinted by its quick-look light — red-tinted for
  risky, green-tinted for steadier — so the feed reads as a risk radar at a
  glance. Tapping a row runs the full check on that token. If the feed is
  rate-limited it degrades to an "unavailable" note and the checker keeps
  working.
- **Compare mode** — a "Compare with another token" toggle adds a second
  mint box (with its own one-tap examples). Both tokens run through the
  exact same check pipeline and render side by side: score rings, verdicts,
  and the seven checks aligned row by row, with the stronger side of each row
  subtly highlighted ("▲ BETTER"). On phones the two cards stack. If one
  token fails to load, its side shows the error and the other side still
  renders in full.
- **Share card** — every report can be downloaded as a tidy PNG card
  (1200×630, drawn on a `<canvas>` entirely client-side): token name and
  symbol, a score ring in the verdict colour, the verdict word, the top two
  red flags (or "No red flags found"), and the Preflight wordmark and URL —
  ready to drop into a chat or a post.
- **Example reports** — one-tap chips run real checks on real tokens: BONK
  (an established token) and DOGECOIN2, a genuine fresh pump.fun token with
  ~$1.5K of liquidity, as a live high-risk example.
- **Shareable reports** — every report has its own link
  (`?mint=<address>`); opening it re-runs the check automatically. The
  report view offers **Copy report link** and **Copy summary** (a short
  plain-text brief: name, score, verdict, top red flags, link).
- **Preflight summary** — a 2–3 sentence plain-language paragraph at the top
  of each report, generated from that token's actual check results: the
  score and strongest point, the main red flags, and one practical takeaway.
- **Sell-pressure meter** — for the token's main pool, buy vs sell counts
  over the last hour and last 24 hours as a split bar, with a one-line
  reading of the flow.
- **Exit check** — an estimate of what it would cost to get out: the price
  impact of selling $100 and $1,000, computed from total liquidity.

## The seven checks

| Check | What it looks at | Green | Red |
|---|---|---|---|
| **Liquidity** | Total USD reserves across the token's top pools (GeckoTerminal) | ≥ $250K | < $1K |
| **Liquidity spread** | Share of liquidity in the single biggest pool | ≤ 80% in top pool | > 95% of a small total |
| **Pool age** | Age of the oldest pool | ≥ 90 days | < 1 day |
| **Mint authority** | Solana mint account: can the issuer print more tokens? | Revoked (null) | Still active |
| **Freeze authority** | Solana mint account: can the issuer freeze wallets? | None (null) | Still active |
| **Holder concentration** | Share of supply held by the 10 largest accounts | ≤ 20% | > 50% |
| **Market activity** | Trades and volume in the last 24 hours | ≥ 500 trades | < 10 trades |

Each check shows a green / yellow / red light, the measured value, and a short
explanation written for non-technical users.

## Scoring

Each check carries a weight (liquidity 25, mint authority 20, pool age 15,
freeze authority 15, holder concentration 15, liquidity spread 10, market
activity 10). The score
is the weighted percentage of points earned. Two hard caps apply: if the mint
or freeze authority is still active, the score is capped at 74 — a token whose
issuer can print or freeze can never be labelled "relatively safe" — and if
total liquidity is under $1,000, the score is capped at 44, because with that
little liquidity there is effectively no exit.

Verdicts: **75–100 CLEARED FOR TAKEOFF · 45–74 CHECK THE FLAGS · 0–44 DON'T BOARD**.
If a check cannot be loaded (for example the public Solana RPC rate-limits
the holder lookup), it is shown as "unavailable" and excluded from the score
rather than silently treated as safe.

**Sell-pressure rule (the only scoring effect of the flow data):** if sells
make up more than 75% of the main pool's trades in the last 24 hours — with
at least 10 trades, so the signal is real and not two wallets trading — the
score loses **5 points**. The report says so openly when it happens. Below
that threshold the meter is display-only.

## Exit check model

The exit check treats the token's total liquidity `L` as one balanced
constant-product pool whose quote side is worth `L/2`. Selling tokens worth
`S` dollars at spot then moves the price by approximately:

```
impact(S) ≈ S / (L/2 + S)
```

So with $800K of liquidity, a $1,000 sell impacts the price by ~0.2%; with
$1,500 of liquidity, the same sell costs ~57%. This is a deliberately simple
**estimate, not a quote**: real impact depends on which pool you sell into,
how liquidity is split across pools, routing, and pool fees, none of which
the model tries to capture. It exists to answer one question honestly —
"could I actually get out?" — with the right order of magnitude.

## How it works / data sources

Preflight is a fully static site — everything runs in the visitor's browser,
no server, no tracking, nothing is uploaded.

- **CoinGecko (GeckoTerminal API)** — `https://api.geckoterminal.com/api/v2`
  - Token profile, price and FDV: `GET /networks/solana/tokens/{mint}`
  - Pools, liquidity, 24h volume and buy/sell counts:
    `GET /networks/solana/tokens/{mint}/pools`
  - Fresh launches feed: `GET /networks/solana/new_pools?include=base_token`
  - The sell-pressure meter reads the `transactions.h1` / `transactions.h24`
    buy/sell counts of the token's largest pool, already included in the
    pools response — no extra calls.
  - GeckoTerminal is CoinGecko's on-chain data product; it is the market-data
    source for four of the seven checks.
  - The public API is keyless, but its free tier rate-limits per IP
    (HTTP 429, ~30 calls/min — and the quota is shared with everyone
    behind the same carrier/NAT address, while one full check needs
    three calls). The app therefore retries 429s, 5xx and network
    failures with backoff (1.5s → 3s → 6s), caches successful responses
    in memory for 60 seconds, and — when the limit is truly exhausted —
    says so plainly instead of blaming the visitor's connection.
  - Optionally, a user can paste their own free CoinGecko demo API key
    in the app — it is stored only in their browser's localStorage. With
    a key present, calls are routed to the keyed CoinGecko API
    (`https://api.coingecko.com/api/v3/onchain`, `x-cg-demo-api-key`
    header, per-key quota), because the key header is ignored by the
    public GeckoTerminal host.
- **Solana blockchain (public JSON-RPC)** — several free endpoints, rotated
  with fallback (see the holder-data note below).
  - `getAccountInfo` (jsonParsed) on the mint account reads the mint and
    freeze authorities directly from the token's on-chain mint record.
  - `getTokenLargestAccounts` + `getTokenSupply` compute the top-10 holder
    share of total supply. If `getTokenSupply` is refused, the supply is
    read from the mint account itself (its `supply`/`decimals` fields) —
    the same on-chain number, so the math is unchanged.

### Holder data: why it has its own endpoint list

`getTokenLargestAccounts` is a heavy call that most free RPC providers
refuse or throttle hard (verified by direct testing, Dec 2026):

- **PublicNode** blocks it (and `getTokenSupply`) outright: `-32602`,
  "indexed requests require a personal token".
- The **Solana Foundation** endpoints (`api.mainnet-beta.solana.com`,
  `api.mainnet.solana.com`) support the method but currently answer
  browser requests with `403 Access forbidden`, and rate-limit the method
  itself (`429`) for everyone else.
- **OnFinality's** public endpoint accepts the method and is CORS-open,
  but its free quota is per-IP and can be saturated.

So the holder check rotates through its own list (OnFinality first, then
the two Foundation endpoints), retries the whole list once after a short
backoff, and only then degrades to an honest "Unavailable" (excluded from
the score). No API key is required anywhere. This remains the most fragile
of the seven checks: on a network whose IP is rate-limited by every provider
at that moment, the row can still show Unavailable — the app says so
instead of guessing a number.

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
  unavailable; the app rotates providers, retries once, and then degrades
  gracefully (see "Holder data" above).
- **Sell pressure** is measured on the single largest pool only; a token
  traded across many pools can have a different overall flow.
- **Exit check** is a rough constant-product estimate (see the model above),
  not a quote — treat it as an order of magnitude, not a promise.
- Preflight reads *structural* risks only. It cannot detect every scam
  pattern (e.g. sell taxes in some Token-2022 extensions, social engineering,
  or a team about to abandon a project). A green report is **not** investment
  advice and never a guarantee.

## Design

A deep-navy / indigo / cyan brand family with the green / yellow / red risk
colours used as working accents throughout — gradient hero and share card,
a navy footer band, tinted report and radar zones, risk-coloured left
borders on every check row, and tinted feed rows — so the page stays
visually rich all the way to the bottom, especially on mobile.

## Tech

One HTML file with inline CSS and vanilla JavaScript. No frameworks, no build
step, no external assets or fonts — it loads fast on a phone, which is where
most of its users will open it. The single-check and compare flows share one
data pipeline (`fetchData` → `computeReport` → paint), so a fix or a new
check lands in both at once.
