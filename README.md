# Keptex, documentation

Global documentation for Keptex, a password and passkey manager that stores no secret: every credential is recomputed on demand from a signature of the user's Stellar wallet. Only encrypted metadata can travel between devices, as an export file or, as an option, through a Soroban contract.

## Contents

- [Technical Architecture](TECHNICAL-ARCHITECTURE.md): what exists today, the Stellar integration being built (Stellar Root, wallet connectors, Ledger Sync), the threat model, the measured costs and the stack.
- [Progress](PROGRESS.md): what changed since the Stellar Community Fund panel review of July 2026, with links to the code, and what is not built yet.

## Code

- [Keptex/engine](https://github.com/Keptex/engine): the derivation engine (`@keptex/core`, `@keptex/passkey`) and the Stellar layer (`@keptex/stellar-root`, `@keptex/ledger-sync`), with the specifications ([ALGORITHM.md](https://github.com/Keptex/engine/blob/main/ALGORITHM.md), [LEDGER-SYNC.md](https://github.com/Keptex/engine/blob/main/docs/LEDGER-SYNC.md)) and the public test vectors. Source-available, PolyForm Noncommercial 1.0.0.
- [Keptex/sync-registry](https://github.com/Keptex/sync-registry): KeptexSyncRegistry, the Soroban contract of Ledger Sync. Deployed on testnet (2026-11-12), not on Mainnet.

Status on 2026-11-12: the Ledger Sync contract is on the Stellar testnet only, with demonstration writes; nothing is on mainnet and Keptex has no users yet.
