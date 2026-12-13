<!-- profile/README.md — the APΞCS (APECSdev) organization profile · https://github.com/APECSdev -->

<p align="center">
  <img src="banner.png" alt="APΞCS — The Ascent" />
</p>

<h1 align="center">APΞCS</h1>

<p align="center"><strong>A Peer-to-Peer Electronic Cash System</strong></p>

<p align="center">
  Wallets, zero-knowledge privacy rails, and drivechain infrastructure for UTXO-based
  electronic cash — built in the open, deployed on public networks.
</p>

<p align="center">
  <a href="https://hushyourmoney.com/research/shielded-pool"><img src="https://img.shields.io/badge/shielded_pool-BCH_mainnet_live-0AC18E?style=flat-square" alt="Shielded pool — live on BCH mainnet" /></a>
  <a href="https://hushyourmoney.com/research/pqai"><img src="https://img.shields.io/badge/post--quantum-STARK_pool-6366F1?style=flat-square" alt="Post-quantum STARK pool — no trusted setup" /></a>
  <a href="https://github.com/APECSdev/sidecoin"><img src="https://img.shields.io/badge/drivechains-BIP--300%2F301-F7931A?style=flat-square" alt="Drivechains — BIP-300/301" /></a>
  <a href="https://github.com/APECSdev/nito.cash/blob/master/LICENSE"><img src="https://img.shields.io/badge/license-MIT-black?style=flat-square" alt="MIT license" /></a>
</p>

## 🧭 What we build

**[apecs.dev](https://apecs.dev)** is the platform — a permissionless, multi-chain home for
P2P electronic-cash builders on UTXO networks: 10 chain Workspaces (Akash, Avalanche,
Bitcoin, Bitcoin Cash, Dash, eCash, Flux, Monero, Nexa, RISCy), sandbox experiments, a
wallet-connect hub, an MCP server, an ads auction, and a crypto-only sponsor program.

## ✨ Featured projects

| Project | What it is |
| --- | --- |
| 💸 **[Nito.cash](https://nito.cash)** · [repo](https://github.com/APECSdev/nito.cash) | The most user-friendly privacy wallet for crypto newcomers — shielded stablecoin payments on Bitcoin Cash, plus the first private stablecoin on Aleo (USDCx) |
| 🤫 **[Hush Your Money](https://hushyourmoney.com)** · [repo](https://github.com/APECSdev/hushyourmoney) | The UTXO privacy research program — ZK pools, the CoinJoin lineage, and the big privacy-money comparison table. Every claim carries its source |
| ⛓️ **[Sidecoin](https://sidecoin.app)** · [repo](https://github.com/APECSdev/sidecoin) | Web, mobile & desktop wallets for the eCash hard fork and its Bitcoin-secured sidechains — BIP-300 Hashrate Escrows, BIP-301 Blind Merged Mining |

## 🎮 Sidechain Arena

**[sidechain.fun](https://sidechain.fun)** — provably fair on-chain gaming showcasing the
drivechain ecosystem. Every round is verifiable on-chain, with randomness derived from
block hashes and platform seeds. The first game, **Chain Runner**, challenges you to
survive 10 consecutive lane obstacles, with your reward multiplier doubling each step you
stay alive. More coming: a remix system that will let creators fork and theme existing games.

## 🧪 Research

Formal protocol specifications, published as eCash Improvement Proposals:

| Protocol | What it is |
| --- | --- |
| 📐 **[eCash Shuffle](https://github.com/APECSdev/ecash-shuffle) · [Fusion](https://github.com/APECSdev/ecash-fusion) · [Connect](https://github.com/APECSdev/ecash-connect)** | The EIP trio over Nostr: CoinShuffle rounds, variable-amount CoinJoin, and scan-to-connect wallet identity |

## 🔬 Proven on public networks

- **The multi-asset shielded pool is live on Bitcoin Cash mainnet** — the complete
  five-class action matrix (deposit-spawn → transfer → miner fee carved inside the proof →
  public unshield → deposit-existing) has run with real PUSD, conservation exact on every
  action — [the research record](https://hushyourmoney.com/research/shielded-pool).
- **First private stablecoin on Aleo** — USDCx, issued by Circle via xReserve and backed
  1:1 by USDC. A masked cross-account transfer (sender, receiver, and amount all hidden)
  passed a funded end-to-end acceptance on-chain; all proving happens in-browser via
  SnarkVM — [nito.cash](https://nito.cash).
- **First shielded pool for ParyonUSD (PUSD) on BCH chipnet** — deploy, shield, private
  transfer, and unshield all confirmed on-chain, and three chained shielded transfers
  settled in a single block —
  [the on-chain build record](https://github.com/APECSdev/nito.cash#nito-cash--private-payments-flagship-feature).
- **Post-quantum privacy without a trusted setup** — the PQAI STARK pool: hash-only
  assumptions, no ceremony, full lifecycle confirmed on public chipnet —
  [the research record](https://hushyourmoney.com/research/pqai).
- **When BN254 fell, we moved in a week** — after the 2026-12-06 security warning
  declared BN254 insecure, every deployed pool was superseded and fully migrated to
  BLS12-381 within one week, with our own powers-of-tau and all entropies destroyed.

Every claim above links to its primary record — chain explorers, on-chain build records,
or the research pages.

## 🚀 What's Next?

Proposed at BIP-300 slot 3 — not yet activated:

| Project | What it is |
| --- | --- |
| 🖥️ **[RISCy](https://riscy.network)** · [binaries](https://github.com/APECSdev/riscy-releases) | A Turing-complete RISC-V sidechain on eCash — write real programs, not just scripts |

## 🏆 Origins

Hush Your Money took **1st place at BCHDevCon3** (September 2020) — the original
[repository](https://github.com/BCHDEVCON3/hush-your-money) is preserved.

## 📄 License

Most flagship repos are MIT-licensed.

## 📬 Reach us

[hello@apecs.dev](mailto:hello@apecs.dev) · [apecs.dev](https://apecs.dev)

**No accounts. No custodians. No permission.**
