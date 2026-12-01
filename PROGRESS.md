# Changes since the July 2026 panel review

The Stellar Community Fund panel reviewed the first Keptex submission on 2026-07-09. This page lists, factually, what has changed since then and what has not. Items about published code link to the file in its public repository. Status on 2026-11-11.

## What has not changed

- **There are no users yet.** The browser extension is built and tested but not released. The Ledger Sync contract has been on the Stellar testnet since 2026-11-12, with demonstration writes only (see below); nothing is on mainnet and there is no on-chain activity from users. This was the main reason for the panel's decision, and this page does not claim otherwise.
- **No third-party security audit yet.** The reviews mentioned below are internal.

## Scope, as the panel recommended

- The scope is the three integrations of the official list: Stellar Wallets Kit, Freighter Connect (Varial, formerly Freighter) and Privy. The embeddable SDK is no longer in the scope (future work), and the enterprise tier on a managed key infrastructure (DFNS) is no longer part of it either, since its root was not a Stellar wallet signature. See sections 3 and 12 of the [technical architecture](TECHNICAL-ARCHITECTURE.md).
- The Privy questions are not answered by Privy yet. The architecture now states how Keptex checks them itself before building the mainstream path, with a decision rule if the check fails (section 7), and the Stellar Root refuses a non-deterministic signer in any case (section 5).
- An on-chain component, Ledger Sync, gives the integration a measurable on-chain footprint once deployed: one Soroban transaction per metadata change, with a counter of returning identities designed to be hard to inflate (sections 9 and 13).

## What was built and published

**Engine repository, [Keptex/engine](https://github.com/Keptex/engine).** The first public release (2026-06-09) carried a reduced engine. It now matches the private repository and adds the Stellar layer:

- **Human-readable signing message** (written 2026-06-11): the wallet pop-up shows what the signature is for, the account, the second-factor mode and a versioned scope. Since 2026-11-11 it also carries a warning line: sign it only inside the Keptex extension or app, never on a website. [ALGORITHM.md, section 4](https://github.com/Keptex/engine/blob/main/ALGORITHM.md#4-phase-1-userkey-derivation).
- **Optional second factor** (written 2026-06-08): a 256-bit secret key mixed into the session key with HKDF, with a recovery code, so that the wallet alone no longer regenerates credentials. [`packages/core/src/secret-key.ts`](https://github.com/Keptex/engine/blob/main/packages/core/src/secret-key.ts), with three new vectors in [`test-vectors.json`](https://github.com/Keptex/engine/blob/main/packages/core/src/test-vectors.json). Since 2026-11-12: the recovery code carries a CRC-24 checksum (56 characters, a typing error is refused), the vectors publish the intermediate keys and are recomputed by a second implementation written with `node:crypto`, tests prove that a phished root signature gives neither the Ledger Identity nor the sync envelope in this mode, and the mode is complete end to end in the browser extension (creation, confirmation of the code, recovery on a fresh install). It is the control against phishing of the root signature; it stays opt-in.
- **Stellar Root** (written 2026-11-11): SEP-53 signing in wallet and raw-hash modes, strict Ed25519 verification with the rules of the Soroban host, signature normalisation, determinism checked at sign-up and on every unlock, SEP-23 strkeys. 354 tests, including the official SEP-53 and SEP-23 vectors and published Ed25519 edge cases. [`packages/stellar-root`](https://github.com/Keptex/engine/tree/main/packages/stellar-root), conformance vectors in [`conformance-vectors.json`](https://github.com/Keptex/engine/blob/main/packages/stellar-root/conformance-vectors.json). Not yet wired into the extension.
- **Ledger Sync client** (written 2026-11-11): Ledger Identity, signed publish and remove payloads, dedicated sync envelope bound to the identity and the sequence, sequence rule. 82 tests and the vectors shared with the contract. [`packages/ledger-sync`](https://github.com/Keptex/engine/tree/main/packages/ledger-sync). No RPC client yet.
- **Specification** shared by the client and the contract: [`docs/LEDGER-SYNC.md`](https://github.com/Keptex/engine/blob/main/docs/LEDGER-SYNC.md) (v1), placed in the derivation pipeline by [ALGORITHM.md, section 12](https://github.com/Keptex/engine/blob/main/ALGORITHM.md#12-stellar-root-sep-53-and-ledger-sync-identity). A walk-through of every vector is in [TEST-VECTORS.md](https://github.com/Keptex/engine/blob/main/TEST-VECTORS.md).
- **Long-term confidentiality of Ledger Sync** (written 2026-11-12): the history of a blockchain is permanent, so Ledger Sync is allowed only for vaults in `key-plus-secret` mode, refused with a master password and not offered in `key-only`; `syncPolicy` in `@keptex/ledger-sync` gives clients the verdict and the exact messages, documented in [section 9.1 of the architecture](TECHNICAL-ARCHITECTURE.md#91-long-term-confidentiality-of-ledger-sync). No vector and no derivation changed.
- Continuous integration over the four packages, actions pinned by commit: [`.github/workflows/ci.yml`](https://github.com/Keptex/engine/blob/main/.github/workflows/ci.yml).

**Contract repository, [Keptex/sync-registry](https://github.com/Keptex/sync-registry)** (written 2026-11-11):

- KeptexSyncRegistry, the Soroban contract of Ledger Sync: `publish`, `remove`, `get`, `last_seq`, `stats`; exact sequence increment; envelope format enforced on-chain; no administrator and no upgrade. [`src/lib.rs`](https://github.com/Keptex/sync-registry/blob/main/src/lib.rs).
- 41 tests, Clippy on the host and Wasm targets, `cargo audit`, in [CI](https://github.com/Keptex/sync-registry/blob/main/.github/workflows/ci.yml). Release Wasm of 8 764 bytes, sha256 `94ba633e149c61e33299e3d0344a64dad3640e26c033c47c8c14b1bb733995a8`.
- Costs measured with the Mainnet parameters of 2026-11-11: a first publish costs 0.218 XLM for the smallest envelope and 2.608 XLM for the largest, 120 days of rent included. [README, Measured costs](https://github.com/Keptex/sync-registry/blob/main/README.md#measured-costs).
- Deployed on the Stellar testnet on 2026-11-12 at [`CAPGBXSCUX2JHGWJ232KS24ROXMDOXDML6DMZINRFN3IKX7JNYEXPCJY`](https://stellar.expert/explorer/testnet/contract/CAPGBXSCUX2JHGWJ232KS24ROXMDOXDML6DMZINRFN3IKX7JNYEXPCJY) (Wasm sha256 `94ba633e149c61e33299e3d0344a64dad3640e26c033c47c8c14b1bb733995a8`, identical to the published build); not on Mainnet. The two writes made so far are demonstrations signed by a test identity, not users, and prove nothing about usage. The testnet is reset from time to time by the Stellar Development Foundation, which would erase the contract and require a new deployment; the grant metric will be read on Mainnet.
- Testnet transactions: deployment [`386fb18c...`](https://stellar.expert/explorer/testnet/tx/386fb18c05a4f5cc50bb4b9afdeee364f0454df7d1fcdb6453f7f8aadb0acadb), publish seq 1 [`fd386fcc...`](https://stellar.expert/explorer/testnet/tx/fd386fcc4447a35afde9d2862899dfe1db9f1321f7da8154b9814d051577724d), publish seq 2 (replacement) [`3163b597...`](https://stellar.expert/explorer/testnet/tx/3163b5974e161173ddc35e736b440ff3dec2b127199639dea48194ca96e1d4d8). Read on 2026-11-12: `last_seq` 2, `stats()` = 1 identity, 2 publishes, 0 returning. Costs measured on testnet are in the contract README (testnet rent uses a 7-day minimum, so they do not replace the Mainnet estimates above).
- A signature that does not verify, a sequence that skips and an envelope outside the format were each refused by the deployed contract (simulation, no state change).

## Internal reviews of 2026-11-11, and what they changed

Two internal security reviews, one of the TypeScript cryptography and one of the contract, ran before publication. Their findings are fixed or mitigated in the published code; the one about the relayer's budget became written requirements for the relayer, which is not built yet:

- The contract first accepted any greater sequence, so a single lie from a read path could freeze an identity forever. The rule is now **exactly `last_seq + 1`**, on-chain, with an optional local refusal to sign a jump.
- An old envelope could be served as the current one. The **sequence is now in the envelope's associated data**.
- A wallet that randomises its nonce but caches its answer within a session passed the sign-up check. **`R` is now compared on every unlock.**
- The cumulative counters could be inflated cheaply. The **envelope format is now enforced on-chain**, so a fake identity costs as much as a real one, and a **`total_returning` counter** counts identities that write again at least a day later.
- The published costs used the SDK's deliberately pessimistic estimate and ignored the 120-day minimum time to live of Mainnet. They are **remeasured** with the network's own parameters.
- Smaller fixes: public keys decoded exactly as the Soroban host decodes them, no provider text in errors, canonical envelope content, dependencies pinned to exact versions.

## Documentation

- [TECHNICAL-ARCHITECTURE.md](TECHNICAL-ARCHITECTURE.md) is aligned with the code above: status of each component, real contract interface, sequence and envelope rules, measured costs, and a threat model that now covers phishing of the root signature, replay, inflation of the public counters and the relayer's requirements.

## Not built yet

The Sync Relayer, the RPC reads and submission of the Sync Client, the Wallets Kit, Varial and Privy connectors, the Tier Selector, the wiring of the Stellar Root into the extension, the deployment of the contract, and the release of the extension.
