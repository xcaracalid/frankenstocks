# FrankenStocks — Design

## Architecture

Static single-page app (`index.html`, no build step), deployed to GitHub Pages.
Three layers, mirroring the three stitched eras:

1. **Presentation (1994)** — a text-grid renderer: pages are arrays of line
   segments `{text, colour}` drawn into a `<pre>` at 40 columns, teletext palette
   via CSS classes. A header shows page number + clock; a footer shows the prompt.
2. **Agent (2026)** — `composeAnswer(symbol, stats)` produces the ASK note from
   structured stats. v0 implementation is deterministic; the interface allows an
   LLM-backed implementation (API call) without touching the Terminal.
3. **Feeds (live data + chain)** —
   - Market: `GET https://api.exchange.coinbase.com/products/{PAIR}/stats`
     (public, CORS-enabled) → `{open, high, low, last, volume}`.
   - Chain: JSON-RPC `eth_call` to `https://sepolia.base.org`,
     `attestationCount()` selector `0xa15b9321`, contract
     `0x7ec77baa144eb36554d50d425a57330cbf38b687` (DecisionAttestor, Base Sepolia).

## Components

- `render(lines)` — paints a page (array of segment lines) into the screen.
- `go(pageId)` — router: P100 index, P201/P202/P203 quotes, P300 attest.
- `fetchStats(symbol)` — feed read with cache: returns `{data, stale}`.
- `fetchAttestations()` — eth_call with cache: returns `{count, stale}`.
- `runCommand(raw)` — parser: HELP, INDEX/P100, QUOTE, ASK, ATTEST, TIME;
  unknown → PAGE NOT FOUND page.
- Cache: in-memory constants captured 2026-11-29 (attestations) and first-load
  snapshots (prices); any successful fetch replaces the cache for the session.

## Error handling

Every feed call is wrapped; failures resolve to the cached edition with
`stale: true`, and the renderer adds a yellow LAST EDITION tag. The command
parser never throws.

## Testing

Manual verification matrix: each command online and with network blocked
(offline = LAST EDITION path), unknown command, ASK with and without a symbol.
Visual check: screenshot of P100 and P201 against the teletext palette.

## Task 10 pass notes (2026-12-01)

Surgical refinement of the parser and data layer; no changes to `composeAnswer`,
the presentation layer, page text, or endpoints.

**Parser (`runCommand`, `pageAsk`, `pageNotFound`)**
- `runCommand` now null-guards input (`raw == null`), collapses internal
  whitespace (`\s+` → single space), and normalizes case once at entry.
- QUOTE parsing consolidated into one regex `^(?:QUOTE\s+)?([A-Z]{2,5})$`
  handling both `QUOTE BTC` and bare `BTC` (including lowercase and padded
  variants); tickers longer than 5 chars route to PAGE NOT FOUND.
- Added page-number aliases `P199` and `TIME` (both pre-existing behaviors in
  the spec command set, now explicit in the route table).
- `pageNotFound` no longer throws on null/undefined input; shows `(empty input)`
  as the echoed command.
- `pageAsk` symbol extraction defensive: `text` is trimmed and uppercased before
  the ticker/alias match (`\bBTC\b`, `\bBITCOIN\b`, etc.), so `ask  Bitcoin `
  and `ASK   SOLANA` both resolve.

**Data layer (`fetchStats`, `fetchAttestations`, caches)**
- All fetches go through `fetchWithTimeout` (AbortController, 7 s timeout,
  timer cleared in `finally`); a hung feed now falls back instead of blocking.
- `fetchStats` validates every numeric field (`open/high/low/last/volume` all
  finite, `last > 0`) before accepting a payload; partial or malformed
  Coinbase responses are treated as a failure and fall back.
- `fetchAttestations` additionally checks `r.ok` and JSON-RPC `error`, and
  validates the decoded count is a non-negative integer.
- Cache constants split into immutable `LAST_EDITION_STATS` /
  `LAST_EDITION_ATTESTATIONS` (2026-11-29 newsroom copy, attest count 4) and
  session caches seeded from them; the original constants are never mutated,
  so any failure always lands on the LAST EDITION snapshot.
- Failures still resolve (never reject) with `stale: true`.

**Verification** — `node --check` clean; headless smoke test with stubbed DOM
and rejecting fetch: 23/23 routing cases passed (empty, padded, lowercase,
page numbers, quote/ask/attest, unknown symbols, null input).
