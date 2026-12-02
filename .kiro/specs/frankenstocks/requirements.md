# FrankenStocks — Requirements

## Introduction

FrankenStocks is a teletext terminal from 1994 that runs a 2026 AI research agent.
The user interacts through typed commands and numbered teletext pages. Live market
data and on-chain attestations are rendered as teletext blocks. The system is a
static web app with no build step and no server of its own.

## Glossary

- **Terminal**: the single-page web app presenting the teletext screen and command line.
- **Page**: a numbered teletext screen (P100 index, P2xx quote, P300 attestations).
- **Feed**: an external data source (Coinbase Exchange public API, Base Sepolia RPC).
- **Edition**: one rendered state of a page; a cached edition is marked LAST EDITION.

## Requirements

### Requirement 1: Teletext presentation
**User story:** As a visitor, I want the app to look and behave like a 1990s teletext
service, so the Frankenstein stitch is visible at first glance.

Acceptance criteria:
1. The Terminal shall render pages in a monospace text grid using the classic
   teletext palette (black background; white, yellow, cyan, green, red, magenta, blue).
2. The Terminal shall show a header with the current page number, service name,
   date and a ticking clock.
3. The Terminal shall accept typed commands on a command line styled as a decoder prompt.

### Requirement 2: Index page
**User story:** As a visitor, I want an index page listing what the service offers.

Acceptance criteria:
1. On load, the Terminal shall display P100 with a market snapshot for BTC, ETH and SOL.
2. P100 shall list the available commands and page numbers.
3. When a feed fails, P100 shall render the cached snapshot and mark it LAST EDITION.

### Requirement 3: Quote pages
**User story:** As a visitor, I want a quote page per symbol with live prices.

Acceptance criteria:
1. When the user enters QUOTE <SYM> for a supported symbol, the Terminal shall
   display its page (P201 BTC, P202 ETH, P203 SOL) with last price, 24h open,
   high, low, volume and percent change.
2. Percent change shall be computed as (last − open) / open × 100 from feed values.
3. When the feed fails, the quote page shall render cached values marked LAST EDITION.

### Requirement 4: ASK the agent
**User story:** As a visitor, I want to ask the resident agent about a symbol and
get a short research note in teletext style.

Acceptance criteria:
1. When the user enters ASK <text mentioning a supported symbol>, the Terminal
   shall answer with a note composed from that symbol's live stats: direction,
   percent change, and position within the 24h range.
2. The answer shall be rendered in teletext blocks of at most 40 columns per line.
3. The composer shall sit behind a single function interface so an LLM-backed
   implementation can replace it without changing the Terminal.

### Requirement 5: On-chain attestations page
**User story:** As a visitor, I want proof the agent's work is anchored on-chain.

Acceptance criteria:
1. When the user enters ATTEST, the Terminal shall display P300.
2. P300 shall read attestationCount() live from the DecisionAttestor contract on
   Base Sepolia via a public RPC eth_call and display the count and contract address.
3. When the RPC fails, P300 shall display the last verified count (4, 2026-11-29)
   marked LAST EDITION.

### Requirement 6: No dead screens
**User story:** As a judge, I want the demo to never show an error page.

Acceptance criteria:
1. Every feed read shall have a cached fallback.
2. Unknown commands shall render a teletext-style "PAGE NOT FOUND" response with
   a hint to type HELP, never an exception.
