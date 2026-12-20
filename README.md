# Multichain Wallet Checker

One EVM address, 16 chains. Paste an address and see its real native balance and outgoing
transaction count on each chain, read live from public JSON-RPC endpoints in your browser.

**Live:** https://habib54y.github.io/multichain-wallet-checker/

No login, no wallet connect, nothing to sign, no backend, no API key, no tracking.
A single self-contained `index.html` — open it from disk and it still works.

## Features

- 16 EVM chains checked in parallel: Ethereum, Base, Ink, Arbitrum One, Optimism, Polygon,
  BNB Chain, Avalanche C-Chain, Linea, Scroll, zkSync Era, Unichain, Mantle, Zora, Celo, Gnosis
- Per chain: native balance (exact value on hover and in the export), outgoing transaction
  count (the account nonce), the block the reading was taken at, and a block-explorer link
- Summary: active chains, chains holding the native coin, total outgoing transactions,
  and how many RPCs actually answered
- Filter by all / active / funded, sort by activity, name, or default order
- `?address=0x…` deep links, copyable text summary, native share sheet, CSV export
- Per-chain retry when a public RPC times out or rate-limits
- Recent addresses kept in your own browser's local storage only, with a one-tap forget
- Demo button using `vitalik.eth`, a well-known public address, labelled as a demo
- Phone-first layout, no music, no external fonts or images

A chain counts as **active** when the native balance or the nonce is above zero.

## How it works

For each chain the page sends one batched JSON-RPC request with three calls —
`eth_getBalance`, `eth_getTransactionCount` and `eth_blockNumber` — with a 18-second timeout.
Balances are handled as `BigInt` wei end to end, so nothing is lost to floating point;
the card rounds for reading, the exact amount is in the tooltip, the copied summary and the CSV.

The nonce is the number of transactions **sent from** an address. Incoming transfers do not
raise it, so a funded wallet can correctly show 0 outgoing transactions. It is not a total
transaction count, and this tool does not claim it is.

## Data sources

Every endpoint was tested live before being listed — balance, nonce, block number, batch
requests, and browser CORS including the `OPTIONS` preflight. Chains that failed were dropped
instead of shown broken: Polygon's commonly quoted `polygon-rpc.com` now answers
`401 Unauthorized`, so Polygon is read from PublicNode instead, and Blast did not answer at all.

| Chain | ID | Coin | Public RPC |
|---|---|---|---|
| Ethereum | 1 | ETH | https://ethereum-rpc.publicnode.com |
| Base | 8453 | ETH | https://mainnet.base.org |
| Ink | 57073 | ETH | https://rpc-gel.inkonchain.com |
| Arbitrum One | 42161 | ETH | https://arb1.arbitrum.io/rpc |
| Optimism | 10 | ETH | https://mainnet.optimism.io |
| Polygon | 137 | POL | https://polygon-bor-rpc.publicnode.com |
| BNB Chain | 56 | BNB | https://bsc-dataseed.bnbchain.org |
| Avalanche C-Chain | 43114 | AVAX | https://api.avax.network/ext/bc/C/rpc |
| Linea | 59144 | ETH | https://rpc.linea.build |
| Scroll | 534352 | ETH | https://rpc.scroll.io |
| zkSync Era | 324 | ETH | https://mainnet.era.zksync.io |
| Unichain | 130 | ETH | https://mainnet.unichain.org |
| Mantle | 5000 | MNT | https://rpc.mantle.xyz |
| Zora | 7777777 | ETH | https://rpc.zora.energy |
| Celo | 42220 | CELO | https://forno.celo.org |
| Gnosis | 100 | xDAI | https://rpc.gnosischain.com |

## Limits

- **Native coins only.** No ERC-20 tokens, NFTs, staking, lending or other DeFi positions.
  A wallet rich in stablecoins can look empty here.
- **No dollar values, on purpose.** This page has no price feed it can verify, and an
  unverified price would be a made-up number. Balances are shown in the coin itself.
- Addresses only — ENS names are not resolved. EVM chains only; Bitcoin and Solana use
  different address formats.
- Public RPCs are free shared infrastructure: they can rate-limit, lag a block, or go down.
  A chain that does not answer is shown as failed with a retry button, never as zero.
- Readings are a snapshot at the block shown on each card, not a live stream.
- The address you check is sent to the 16 RPC operators above, because that is how the data
  is read. Nothing else leaves your browser.

## Builder

Built by [@Novelp99](https://x.com/Novelp99) (Novel Promi).

## Disclaimer

Free, read-only, unofficial, and not affiliated with any chain, RPC operator or explorer listed.
Data comes from third-party public endpoints and may be delayed or wrong — verify anything that
matters on a block explorer before acting on it. Not financial advice. This tool will never ask
for a seed phrase or private key; never enter one anywhere that does.

## License

MIT — see [LICENSE](LICENSE). Covers this project's code and documentation only; chain names
belong to their respective owners.
