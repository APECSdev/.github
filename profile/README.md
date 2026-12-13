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

### 💸 Nito.cash

**[nito.cash](https://nito.cash)** · [repo](https://github.com/APECSdev/nito.cash) — the
most user-friendly privacy wallet for crypto newcomers: shielded stablecoin payments,
made simple. The headline build is the first shielded pool for ParyonUSD (PUSD) on BCH —
sender, receiver, and amount all masked behind a Groth16 zero-knowledge proof split across
five transaction inputs, with a CashToken-aware covenant independently enforcing the exact
same transition on-chain. The full pool lifecycle — deploy, shield, private transfer,
unshield — is live and confirmed on chipnet, and three chained shielded transfers settled
in a single block.

The second privacy rail: the first private stablecoin on Aleo — USDCx, issued by Circle
via xReserve and backed 1:1 by USDC. The wallet derives an Aleo account locally from your
own seed, shields the public bridge balance into the private rail in one button, and
proves everything in-browser via SnarkVM — the full lifecycle passed a funded end-to-end
acceptance on-chain.

### 🤫 Hush Your Money

**[hushyourmoney.com](https://hushyourmoney.com)** · [repo](https://github.com/APECSdev/hushyourmoney) —
Spend Privately. Fearlessly! A free, open-source UTXO privacy research program and the
technical reference for private payments on UTXO-based blockchains, built in the open and
documented for third-party reviewers: every claim carries its source, every measured
quantity is marked, and anything unmeasured is marked UNMEASURED.

Two complementary pools by design. The shielded pool — a zero-knowledge pool for
UTXO-based tokens, current generation BLS12-381 — is live on Bitcoin Cash mainnet, having
run its complete five-class action matrix with real PUSD, conservation exact on every
action. The PQAI STARK pool — the post-quantum one — rests on hash-only assumptions, with
no trusted setup and no ceremony, and its full lifecycle is confirmed on public chipnet.

Around them: the CoinJoin lineage (CashFusion and CoinJoin surveys, P2P fusion over
Nostr, pool-native round daemons), the big privacy-money comparison table — Bitcoin Cash,
Zcash, Monero and the rest, measured and cited side by side — and a live playground of
experiments.

### ⛓️ Sidecoin

**[sidecoin.app](https://sidecoin.app)** · [repo](https://github.com/APECSdev/sidecoin) —
web, mobile, and desktop wallets supporting eCash and its community of drivechains:
trustless sidechains secured by Bitcoin's full SHA-256d hashrate through BIP-300 Hashrate
Escrows and BIP-301 Blind Merged Mining.

Desktop (Tauri + Rust) brings full node connectivity, hardware wallet support, and
BIP-300 deposit/withdrawal management. Mobile (React Native — Android via F-Droid, iOS)
adds QR scanning, biometric auth, and lightweight SPV mode. The web wallet (Astro + Vue,
coming soon) needs no install.

The sidechain lineup: BitNames (decentralized naming), BitAssets (ERC-20-style tokens,
NFTs, ICOs), Thunder Network (high-throughput scaling with fraud proofs), Truthcoin
(Paul Sztorc's prediction markets), zSide (Zcash-style zero-knowledge proofs), Photon
(post-quantum signatures), and CoinShift (cross-chain atomic swaps).

## 🎮 Sidechain Arena

**[sidechain.fun](https://sidechain.fun)** — provably fair on-chain gaming showcasing the
drivechain ecosystem. Every round is verifiable on-chain, with randomness derived from
block hashes and platform seeds. The first game, **Chain Runner**, challenges you to
survive 10 consecutive lane obstacles, with your reward multiplier doubling each step you
stay alive. More coming: a remix system that will let creators fork and theme existing games.

## 🧪 Research

Formal protocol specifications, published as eCash Improvement Proposals:

### ♻️ eCash Shuffle

**[ecash-shuffle](https://github.com/APECSdev/ecash-shuffle)** — the canonical full
specification. Mix ECX with strangers on a transparent chain: fixed-denomination
CoinShuffle rounds over Nostr relays, with no coordinator to trust and no custodian to rob
you. Players keep custody of their keys the whole time — nothing is signed until every
player has independently verified the assembled transaction.

### 🔀 eCash Fusion

**[ecash-fusion](https://github.com/APECSdev/ecash-fusion)** — the canonical protocol
home. Arbitrary amounts in, arbitrary amounts out: the variable-amount CoinJoin, privacy
from combinatorics instead of fixed denominations. It dissolves the leftover change that
equal-amount shuffling cannot absorb, coordinated by a fully-decentralized, permissionless
Rust daemon anyone can run over public Nostr relays.

### 🔗 eCash Connect

**[ecash-connect](https://github.com/APECSdev/ecash-connect)** — the canonical full
specification. Scan a QR code, connect your wallet to any eCash platform: one Nostr
identity, derived from your wallet's own seed, signed once per platform. No passwords, no
API keys to paste.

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

### 🖥️ RISCy

**[riscy.network](https://riscy.network)** · [binaries](https://github.com/APECSdev/riscy-releases) —
a Turing-complete RISC-V sidechain on eCash: write real programs, not just scripts. Built
on a fork of Nexa with an additional RISC-V virtual machine for general-purpose smart
contract execution, secured by Bitcoin miners via Drivechain (BIP-300/301). Whitepaper,
developer docs, and block explorer at riscy.network, docs.riscy.network, and
explorer.riscy.network.

## 🏆 Origins

Hush Your Money took **1st place at BCHDevCon3** (September 2020) — the original
[repository](https://github.com/BCHDEVCON3/hush-your-money) is preserved.

## 📄 License

Most flagship repos are MIT-licensed.

## 📬 Reach us

[hello@apecs.dev](mailto:hello@apecs.dev) · [apecs.dev](https://apecs.dev)

**No accounts. No custodians. No permission.**
