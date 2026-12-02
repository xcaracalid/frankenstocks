# FrankenStocks

**A 1990s teletext terminal that secretly runs a modern AI research agent.**

Built for [Kiroween 2026](https://kiroween.devpost.com) — category: **Frankenstein**.

- **Live terminal:** https://xcaracalid.github.io/frankenstocks/
- **Demo video:** https://youtu.be/QPzZgfImek0

FrankenStocks stitches together three eras of technology that were never meant
to meet:

| Era | Part | What it does |
|---|---|---|
| 1994 | Teletext interface | Numbered pages (P100, P201…), 8-colour mosaic palette, typed commands |
| 2026 | AI research agent | Answers `ASK` commands with research notes built from live market data |
| On-chain | Blockchain receipts | Reads the agent's attestation count live from a contract on Base Sepolia |

## Try it

Open the live terminal and type:

- `HELP` — all commands
- `QUOTE BTC` — live quote page (also `ETH`, `SOL`)
- `ASK BTC` — ask the resident agent about a symbol
- `ATTEST` — on-chain attestations page (P300)
- `INDEX` — back to P100

Every feed has a cached fallback: if a data source is unreachable, the terminal
shows the **LAST EDITION** instead of a dead screen — just like real teletext.

## Data sources

- Market data: Coinbase Exchange public API (`/products/{pair}/stats`)
- Attestations: `DecisionAttestor` on Base Sepolia
  (`0x7ec77baa144eb36554d50d425a57330cbf38b687`), read via public RPC `eth_call`

## Built with Kiro

This project was built spec-first with Kiro: see `.kiro/specs/frankenstocks/`
for the requirements, design and task list that drove the implementation.

## License

MIT — see [LICENSE](LICENSE).
