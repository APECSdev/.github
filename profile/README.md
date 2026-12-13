<!-- profile/README.md — the APΞCS (APECSdev) organization profile · https://github.com/APECSdev -->

<p align="center">
  <img src="banner.png" alt="APΞCS — The Ascent" />
</p>

<h1 align="center">APΞCS</h1>

<p align="center"><strong>A Peer-to-Peer Electronic Cash System</strong></p>

<p align="center">
  Built in the open, deployed on public networks.
</p>

<p align="center">
  Wallets, zero-knowledge privacy rails, and drivechain infrastructure for UTXO-based
  electronic cash.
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

### 💸 Nito.cash

**[nito.cash](https://nito.cash)** · [repo](https://github.com/APECSdev/nito.cash) — the
most user-friendly privacy wallet for crypto newcomers. Shielded stablecoin payments, made
simple: the first shielded pool for ParyonUSD (PUSD) on BCH — sender, receiver, and amount
all masked behind a Groth16 proof welded to an on-chain covenant — with the full lifecycle
(deploy, shield, transfer, unshield) live and confirmed on chipnet. The second rail: the
first private stablecoin on Aleo — USDCx, issued by Circle via xReserve, backed 1:1 by
USDC — proven entirely in-browser via SnarkVM.

### 🤫 Hush Your Money

**[hushyourmoney.com](https://hushyourmoney.com)** · [repo](https://github.com/APECSdev/hushyourmoney) —
Spend Privately. Fearlessly! The UTXO privacy research program: every claim carries its
source, every measured quantity is marked, anything unmeasured is marked UNMEASURED. Two
complementary pools by design — the multi-asset shielded pool live on Bitcoin Cash mainnet
(BLS12-381, complete five-class action matrix run with real PUSD), and the post-quantum
PQAI STARK pool on chipnet: no trusted setup, no ceremony. Around them, the CoinJoin
lineage, the big privacy-money comparison table, and a live playground.

### ⛓️ Sidecoin

**[sidecoin.app](https://sidecoin.app)** · [repo](https://github.com/APECSdev/sidecoin) —
web, mobile, and desktop wallets for eCash and its community of drivechains: trustless
sidechains secured by Bitcoin's full SHA-256d hashrate via BIP-300 Hashrate Escrows and
BIP-301 Blind Merged Mining. Desktop brings full node connectivity and hardware wallet
support; mobile adds QR scanning, biometric auth, and lightweight SPV mode. The sidechain
lineup spans BitNames, BitAssets, Thunder Network, Truthcoin, zSide, Photon, and
CoinShift — with RISCy proposed at slot 3.

## 🎮 Sidechain Arena

**[sidechain.fun](https://sidechain.fun)** — provably fair on-chain gaming showcasing the
drivechain ecosystem. Every round is verifiable on-chain, with randomness derived from
block hashes and platform seeds. The first game, **Chain Runner**, challenges you to
survive 10 consecutive lane obstacles, with your reward multiplier doubling each step you
stay alive. More coming: a remix system that will let creators fork and theme existing games.

## 🧪 Research

### 🤫 Hush Your Money

**[hushyourmoney.com/research](https://hushyourmoney.com/research)** — the research hub:
the shielded-pool and PQAI STARK records, the CashFusion and CoinJoin surveys, the big
privacy-money comparison, and the live playground.

### 🔗 eCash Connect

**[ecash-connect](https://github.com/APECSdev/ecash-connect)** — the canonical full
specification. Scan a QR code, connect your wallet to any eCash platform: one Nostr
identity, derived from your wallet's own seed, signed once per platform. No passwords, no
API keys to paste.

### 🔀 eCash Fusion

**[ecash-fusion](https://github.com/APECSdev/ecash-fusion)** — the canonical protocol
home. Arbitrary amounts in, arbitrary amounts out: the variable-amount CoinJoin, privacy
from combinatorics instead of fixed denominations. It dissolves the leftover change that
equal-amount shuffling cannot absorb, coordinated by a fully-decentralized, permissionless
Rust daemon anyone can run over public Nostr relays.

### ♻️ eCash Shuffle

**[ecash-shuffle](https://github.com/APECSdev/ecash-shuffle)** — the canonical full
specification. Mix ECX with strangers on a transparent chain: fixed-denomination
CoinShuffle rounds over Nostr relays, with no coordinator to trust and no custodian to rob
you. Players keep custody of their keys the whole time — nothing is signed until every
player has independently verified the assembled transaction.

## 🚀 What's Next?

### 🖥️ RISCy

**[riscy.network](https://riscy.network)** · [binaries](https://github.com/APECSdev/riscy-releases) —
a Turing-complete RISC-V sidechain on eCash: write real programs, not just scripts. Built
on a fork of Nexa with an additional RISC-V virtual machine for general-purpose smart
contract execution, secured by Bitcoin miners via Drivechain (BIP-300/301). Whitepaper,
developer docs, and block explorer at riscy.network, docs.riscy.network, and
explorer.riscy.network. Proposed at BIP-300 slot 3 — not yet activated.

## 🏆 Origins

Hush Your Money took **1st place at BCHDevCon3** (September 2020) — the original
[repository](https://github.com/BCHDEVCON3/hush-your-money) is preserved.

## 📄 License

Most flagship repos are MIT-licensed.

## 📬 Reach us

[hello@apecs.dev](mailto:hello@apecs.dev) · [apecs.dev](https://apecs.dev)

**NO custodians. NO permission. NO bullshit.**
