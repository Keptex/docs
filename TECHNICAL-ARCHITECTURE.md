# Keptex on Stellar: technical architecture

Keptex is a password and passkey manager that stores no secret: every credential is recomputed on demand from a signature of the user's Stellar wallet. With this project, any Stellar wallet becomes its owner's passkey provider for the whole web, and Stellar becomes the sync layer between their devices.

---

## 1. Summary

**Today.** The derivation engine is specified, implemented and published ([github.com/Keptex/engine](https://github.com/Keptex/engine)): an Ed25519 signature over a fixed, human-readable message becomes a session key, from which one password per service and one WebAuthn passkey per site are derived, on the same Ed25519 curve as the Stellar account; an optional second factor (a 256-bit secret key) can be mixed into the session key. The browser extension is built and tested in our private repository as a third-party passkey provider: it intercepts the page's WebAuthn calls and answers with a derived passkey (registration and authentication validated on webauthn.io); it is not released yet. The mobile and desktop surfaces are in progress. The only Stellar root wired today is Varial (formerly Freighter), on the extension only: its signatures are verified under SEP-53 against the connected account and checked for determinism at sign-up. The wallet is reached through a connection tab opened on a script-free page of keptex.com (two requests to the site, the page and its icon, which sees the usual headers of the browser), because the wallet's API does not answer an extension page. Before the vault is created, the user compares the account address shown by Keptex with the one shown by the wallet.

The first building blocks of this project are written, tested and published; only the contract is deployed, on the testnet, and the Stellar Root signer is not used by any application yet:

- **Stellar Root** (`@keptex/stellar-root`, in the engine repository): SEP-53 message signing, strict Ed25519 verification aligned with the Soroban host, signature normalisation, determinism checks within and across sessions; published with the official SEP-53 vectors, a conformance vector set and the Ed25519 edge cases. Its signer is wired into the extension's Varial path (verification, determinism check at sign-up, signer-address check); the other two entry paths are not wired yet.
- **Ledger Identity, signed payloads and sync envelope** (`@keptex/ledger-sync`, in the engine repository), with the vectors shared with the contract.
- **KeptexSyncRegistry** ([github.com/Keptex/sync-registry](https://github.com/Keptex/sync-registry)): the Soroban contract, written, tested and audited internally, **deployed on testnet** on 2026-11-12 at `CAPGBXSCUX2JHGWJ232KS24ROXMDOXDML6DMZINRFN3IKX7JNYEXPCJY` ([explorer](https://stellar.expert/explorer/testnet/contract/CAPGBXSCUX2JHGWJ232KS24ROXMDOXDML6DMZINRFN3IKX7JNYEXPCJY)), not on Mainnet. The two writes made so far are demonstrations signed by a test identity, not users, and prove nothing about usage. The testnet is reset from time to time by the Stellar Development Foundation, which would erase the contract and require a new deployment; the grant metric will be read on Mainnet.

Not built yet: the Sync Relayer, the RPC client of the Sync Client, and the Wallets Kit, Varial and Privy connectors. Nothing touches the Stellar ledger yet, and Keptex has no users yet. [PROGRESS.md](PROGRESS.md) lists what changed since the July 2026 review.

**What we are building.** A single, verifiable Stellar root, on the SEP-53 message-signing standard, behind which three entry paths plug in: the ecosystem's wallets through the Stellar Wallets Kit, Varial (formerly Freighter) through Freighter Connect, and an embedded Stellar wallet created by Privy for users who have no wallet. And an on-chain component, Ledger Sync: the metadata that travels between two devices as an encrypted export file today (services, usernames and counters from the desktop and mobile applications, passkey metadata from the extension) is published, as a dedicated encrypted envelope, in a Soroban contract, under a Stellar identity derived from the session key, with fees paid by Keptex. The ledger never receives a secret or a readable service name. What is written to a blockchain is permanent, including older versions and anything later removed, so the long-term confidentiality of Ledger Sync rests on its key derivation, not on its cipher: it is offered only for vaults created with the second-factor Secret Key, and not for vaults without it or protected by a master password (section 9.1).

## 2. Why Stellar

- **The same curve from the wallet to the passkey.** Stellar accounts are Ed25519 keys and WebAuthn accepts Ed25519 (COSE algorithm -8). A Stellar wallet signature seeds a passkey with no curve change and no second key system: the Stellar account is the root of trust of every credential.
- **A message-signing standard.** SEP-53 fixes the prefix, the hashing and the signature of an off-chain message. A root that follows it byte for byte yields the same identity whichever wallet signs, and refuses whatever departs from it.
- **A ledger to sync without a server.** A persistent entry in a Soroban contract can be read from any device with a single RPC request, costs little to write, with a rent bounded by the entry size, and belongs to no one but the key that signs it.
- **Users with no XLM.** Submission by a relayer that pays the fees, and signature verification inside the contract, let a Privy user who has never owned XLM get their first entry on Stellar.
- **What Stellar gets out of it.** Every Keptex user connects a Stellar wallet for something other than finance, every Privy user receives a Stellar wallet without knowing it, and every added device produces a Soroban transaction.

## 3. Components

The names below are the ones used in the rest of this document and in the milestones.

| Component | Status | Role |
|---|---|---|
| Derivation engine (`@keptex/core`, `@keptex/passkey`) | existing, source published in [Keptex/engine](https://github.com/Keptex/engine) | Signature → `userKey` (64 bytes, RAM) → passwords, and Ed25519 / ES256 passkeys; optional second factor; public specification and test vectors |
| Encrypted export file | existing, private repository | Metadata export encrypted with AES-256-GCM under a key derived from `userKey`: passkey metadata in the extension (`@keptex/vault-core`), services, usernames, counters and passkeys in the desktop and mobile applications; not reused on the ledger |
| Browser extension | built and tested, not released yet | WebAuthn passkey provider (MV3) and password manager; the main surface |
| **Stellar Root** (`@keptex/stellar-root`) | built and tested, source published in [Keptex/engine](https://github.com/Keptex/engine); its signer not yet wired into the extension | The single root adapter: SEP-53 message, signature verified against the address before any derivation (strict rules of the Soroban host), determinism checks, conformance vectors |
| **Wallets Kit Connector** | to build, on Stellar Wallets Kit | Multi-wallet connection (xBull, Varial, Lobstr, Hana, Klever, OneKey, Bitget…, plus the kit's WalletConnect module) and per-module `signMessage` |
| **Varial Connector** | to build, Freighter Connect (now Varial) | Varial through its official SDK (`@stellar/varial-sdk`) on the extension; Varial mobile and the other mobile wallets through WalletConnect v2 |
| **Privy Connector** | to build, on Privy | Social or email login → embedded Stellar wallet → raw signature of the SEP-53 hash; one pinned signer per user |
| **Tier Selector** | to build | Choice screen at sign-up: self-custody or mainstream; the trust model is shown in plain words |
| **Ledger Identity** (`@keptex/ledger-sync`) | built and tested, source published in [Keptex/engine](https://github.com/Keptex/engine) | Ed25519 key pair derived from `userKey` (scope `com.keptex.ledger.v1`), never linked to the user's wallet address; signs the publish and remove payloads |
| **Sync envelope** (`@keptex/ledger-sync`) | built and tested, source published | Dedicated envelope: own key (`com.keptex.sync-envelope.v1`), padded to 1 024-byte blocks, AES-256-GCM bound to the identity and the sequence |
| **KeptexSyncRegistry** | written, tested, audited internally; deployed on testnet (2026-11-12, demonstration writes only), not on Mainnet; [Keptex/sync-registry](https://github.com/Keptex/sync-registry) | One encrypted envelope per identity, writes authorised by an Ed25519 signature verified inside the contract, exact sequence increment, public counters |
| **Sync Relayer** | to build, on OpenZeppelin Relayer | Checks, simulates and submits the signed calls; pays the fees and maintains the entries' time to live, under creation caps |
| **Sync Client** | payloads, envelope and sequence rule built (`@keptex/ledger-sync`); RPC reads, submission and extension integration to build | In the extension first: publish after a change, read on a new device, delete, republish after archival |

Integrations from the official list: **Stellar Wallets Kit, Freighter Connect, Privy.**

The normative contract between the client packages and the Soroban contract is [LEDGER-SYNC.md](https://github.com/Keptex/engine/blob/main/docs/LEDGER-SYNC.md) (v1), published in both repositories; section 12 of the engine's [ALGORITHM.md](https://github.com/Keptex/engine/blob/main/ALGORITHM.md) places it in the derivation pipeline.

## 4. Overview

```mermaid
%%{init: {"flowchart": {"curve": "linear"}}}%%
flowchart TB
    subgraph USR["USER"]
        U["User<br/>Stellar wallet or social login"]
        EXT["Browser extension<br/>WebAuthn passkeys, passwords"]
    end
    subgraph ROOTS["STELLAR ROOTS"]
        SWK["Wallets Kit Connector<br/>Stellar Wallets Kit"]
        VAR["Varial Connector<br/>Freighter Connect"]
        PRV["Privy Connector<br/>embedded Stellar wallet"]
    end
    subgraph ENG["ENGINE (on device)"]
        ROOT["Stellar Root<br/>SEP-53, verification, determinism"]
        CORE["Derivation engine<br/>userKey, Ledger Identity, envelope"]
    end
    subgraph OFF["OFF-CHAIN"]
        REL["Sync Relayer<br/>OpenZeppelin Relayer"]
    end
    subgraph SOR["SOROBAN CONTRACT"]
        REG["KeptexSyncRegistry<br/>one envelope per identity"]
    end
    USR ~~~ ROOTS
    ROOTS ~~~ ENG
    ENG ~~~ OFF
    OFF ~~~ SOR
    U --> EXT
    EXT --> SWK
    EXT --> VAR
    EXT --> PRV
    SWK -->|SEP-53 signature| ROOT
    VAR -->|SEP-53 signature| ROOT
    PRV -->|SEP-53 signature| ROOT
    ROOT -->|userKey| CORE
    CORE -->|signed envelope| REL
    REL -->|publish| REG
    REG -.->|RPC read| CORE
    style USR fill:#64748b14,stroke:#64748b
    style ROOTS fill:#64748b14,stroke:#64748b
    style ENG fill:#64748b14,stroke:#64748b
    style OFF fill:#64748b14,stroke:#64748b
    style SOR fill:#64748b14,stroke:#64748b
    classDef boite fill:#64748b33,stroke:#64748b,stroke-width:1.5px
    class U,EXT,SWK,VAR,PRV,ROOT,CORE,REL,REG boite
```

**Principles.**

- One wallet, one identity: the root is the SEP-53 signature of a fixed message; two different wallets yield two different identities, by design. A root that does not produce a verifiable, stable SEP-53 signature is refused, never silently replaced by another.
- No secret leaves the device: `userKey` lives in memory for the session; the ledger only receives an encrypted envelope whose key derives from it.
- The on-chain identity is not the wallet address: the Ledger Identity is derived, specific to Keptex, and does not tie sync activity to the user's Stellar account.
- Ecosystem building blocks are used as they are: Stellar Wallets Kit for connection, Varial's API, Privy's SDKs, OpenZeppelin Relayer for sponsored submission.

## 5. The root: Stellar Root

The existing engine consumes a `Signer` interface: it receives a signature and derives `userKey` from it. Stellar Root is the single implementation of that interface for every Stellar root (`@keptex/stellar-root`, published; its signer is not yet used by the applications).

**Message.** The signed message is the authentication message fixed by the engine specification. It is human-readable, so the wallet pop-up says what the signature is for (derive passwords and passkeys on this device; it never leaves the device; it cannot move funds), it warns the user to sign it only inside the Keptex extension or app, never on a website, and it ends with an `Account: stellar:G…` line, a `Second factor: enabled` line when that mode is on, and a `Scope: com.keptex.authentication.v1` line: a different account, or a different mode, yields a different signature. It is signed per SEP-53: the `Stellar Signed Message:\n` prefix, the message, SHA-256 hashing, a 64-byte Ed25519 signature over that hash. Wallets that implement SEP-53 apply this encoding themselves (`wallet` mode); for Privy, which signs a raw hash, Stellar Root computes the same SEP-53 hash on the device (`raw-hash` mode). The root never builds its own message: it signs exactly what the engine passes, so the encoding is the same whichever wallet signs.

**Verification before derivation.** The signature is verified against the public key of the connected address (SEP-23 strkey with its CRC16 checksum) before it enters the engine. Verification follows the `verify_strict` rules of ed25519-dalek, the verifier of the Soroban host: cofactorless equation, canonical `S`, `R` equal byte for byte to the recomputed point, small-order keys and `R` rejected, public keys decoded as dalek decodes them; ZIP-215 or cofactored verification would not conform. These rules are pinned by published edge cases ("Taming the many EdDSAs", CCTV, and the 20 non-canonical key encodings that dalek decodes), and an internal comparison with the host's own verification path, not published, agreed on 779 cases out of 779. An invalid signature, a signature over another encoding, or a mismatching address stop the sign-up. Return formats differ between wallets (hexadecimal per SEP-43 and from Privy, base64 from Varial on the extension and on mobile): Stellar Root normalises to 64 raw bytes, accepting only raw bytes, 128 hexadecimal digits (with an optional lowercase `0x`) or canonical padded base64, and rejects anything that does not verify. Errors never carry signature bytes nor the provider's text.

**Determinism check.** Ed25519 is deterministic by construction, but the root does not assume it. At sign-up, the message is signed twice and both signatures must be identical. The client is to store `R`, the first 32 bytes of the signature (public, it reveals nothing about the key), and every later unlock then refuses a signature whose `R` differs (the module's `expectedR` option; no application stores `R` yet): this catches a wallet that randomises its nonce but caches its answer within a session, a key moved to other signing software, or a firmware change. On any difference, the root is refused with a clear message. The checks are the same for the three connectors.

**Conformance matrix.** A public conformance vector set is published with the module: a fixed test key (public, never funded), its address, the authentication message with and without the second-factor line, the SEP-53 hash and the expected signature. A wallet conforms when, after importing the test key, it returns exactly that signature. With the Wallets Kit Connector, every wallet module will be tested against it; a wallet that does not expose `signMessage` (Albedo, Rabet, Ledger and Trezor, in the current version of the kit) or that signs another encoding does not appear in the selector. The per-wallet matrix will be published and replayed in continuous integration on every kit update; no wallet has been run against it yet.

**Existing pipeline, unchanged.** Signature → PBKDF2-SHA-256 (salt = the address identifier, 100,000 iterations) → `userKey` (64 bytes, in RAM, wiped on lock; optionally mixed with a 256-bit secret key by HKDF in the second-factor mode) → one HMAC per scope: `com.keptex.password`, `com.keptex.passkey`, `com.keptex.credentialId`, and now `com.keptex.ledger.v1` for the Ledger Identity and `com.keptex.sync-envelope.v1` for the sync envelope key. The engine's public test vectors cover these derivations; they are complemented by the SEP-53 and conformance vectors of the Stellar root and by the Ledger Sync vectors shared with the contract. The engine's second path, the native wallet derived from a BIP-39 phrase, stays as it is and outside this scope.

## 6. Self-custody: Wallets Kit Connector and Varial Connector

**Wallets Kit Connector.** The Stellar Wallets Kit (version 2, distributed on JSR, static API) opens the ecosystem's wallets at once: xBull, Varial, Lobstr, Hana, Klever, OneKey, Bitget and the other default modules, plus mobile wallets through the kit's WalletConnect module, declared separately with its project id. Keptex calls `getAddress()` then `signMessage(message, { address, networkPassphrase })`; the response goes through Stellar Root. The selector only shows the modules validated by the conformance matrix. The kit is a web library: it serves the extension and the website, and the desktop application (Tauri) embeds it in its web view. The mobile application is native (React Native): Stellar wallets reach it through WalletConnect v2, whose current integration covers EVM and Solana and gains the Stellar namespace in this project.

```ts
import { StellarWalletsKit } from '@creit-tech/stellar-wallets-kit/sdk'
import { defaultModules } from '@creit-tech/stellar-wallets-kit/modules/utils'
import { deriveUserKey } from '@keptex/core'
import { createStellarRootSigner } from '@keptex/stellar-root'

StellarWalletsKit.init({ modules: defaultModules() })
const { address } = await StellarWalletsKit.getAddress()
const root = createStellarRootSigner({
  mode: 'wallet',                                  // the wallet applies SEP-53 itself
  address,
  signMessage: async (message) =>
    (await StellarWalletsKit.signMessage(message, { address, networkPassphrase })).signedMessage,
  checkDeterminism: true,                          // sign-up: two signatures compared
})
const userKey = await deriveUserKey(root)          // verifies SEP-53 strictly, then PBKDF2
const recordedR = root.lastSignatureR()            // stored with the vault, checked on every unlock
```

**Varial Connector.** Varial is the Stellar Development Foundation's wallet, formerly Freighter, and this connector is the Freighter Connect integration of the official list. Its official SDK, `@stellar/varial-sdk` (7.0.0, October 2026), succeeds `@stellar/freighter-api`, which keeps working but receives no new methods. On the extension, Keptex calls its `signMessage` (SEP-53, signature returned as base64) through a connection tab, because the wallet's API reaches a web page's content script and not an extension page; on mobile, the Varial app is reached through WalletConnect v2 (`stellar_signMessage`, SEP-53, base64 signature, on `stellar:pubnet` and `stellar:testnet`), with the same verification. The extension already runs this path with `@stellar/freighter-api` 4.1.0 and the Stellar Root signer; the connector adds the official SDK on the extension and the mobile path through WalletConnect.

**Known limits, taken into account.** Mobile wallets connected through WalletConnect do not all expose message signing, and Varial mobile's message signing is verified on the device at integration time: those that do not offer it are absent from the selector rather than degraded. The conformance matrix documents wallet by wallet what is supported.

## 7. Mainstream: Privy Connector

After a Google, Apple or email login, Privy creates an embedded Stellar wallet (chain type `stellar`, an Ed25519 key protected by secret sharing and an execution enclave). Privy supports Stellar at its Tier 2: wallet creation and export, hash and message signing, transaction signing; no transaction sending, which Keptex does not need for the root.

**Root.** Keptex computes the SEP-53 hash of the fixed message on the device and asks Privy to sign it: `signRawHash({ address, chainType: 'stellar', hash })` on the client, the hash passed as `0x`-prefixed hexadecimal (or `rawSign` on the server). This is the `raw-hash` mode of Stellar Root. The signature comes back as `0x`-prefixed hexadecimal, is normalised to 64 bytes, verified against the embedded wallet's address, then goes through the determinism checks. From there, the path is identical to self-custody. In this mode the user does not see the human-readable message, only Keptex's own screen.

**Canonical signer.** A Privy user has exactly one embedded Stellar wallet recognised by Keptex: the first one created, whose address is pinned in the metadata. Keptex depends on no other Privy key (Ethereum, Solana) and never requests the key export.

**Trust model.** The key is operated by Privy, not by the user: this is no longer self-custody, and the Tier Selector says so in black and white. The user can export their Privy wallet and import it into a self-custodied wallet: the Keptex identity, which depends on the key and not on Privy, follows.

**Upfront validation, with its decision rule.** Ed25519 signatures are deterministic by definition (RFC 8032), but Privy does not document it for its embedded wallets, so Keptex checks it rather than assumes it. The first tranche includes a check on Keptex's Privy application: signing the same hash twice, in two sessions and on two devices, comparing the results, and checking that a recovered user (new device, same login) gets the same address back. The report is published before any development of the mainstream path. If any signature differs, the mainstream tier leaves the scope and the work planned for the Privy Connector is redirected to the mobile self-custody roots; no replacement root is improvised.

## 8. Sign-up by tier

| Tier | Identity root | Who holds the key | What the user sees |
|---|---|---|---|
| Self-custody | Stellar wallet connected through the Stellar Wallets Kit or Varial | The user | "Your credentials depend on this wallet and on nothing else" |
| Mainstream | Embedded Stellar wallet created by Privy | Privy, on the user's behalf | "Your wallet is managed by Privy; you can export it at any time" |

The Tier Selector routes to the chosen connector; the identity is not portable from one tier to the other, because the root differs, and the screen says so before the first click.

## 9. Ledger Sync

Secrets are recomputed; metadata is not: the list of services, the usernames and the rotation counters live on the device, and move from one device to another as an encrypted export file today (services from the desktop and mobile applications, passkeys from the extension). Ledger Sync publishes the same metadata on Stellar, as an option, in a dedicated envelope. The client side is `@keptex/ledger-sync`, the contract is KeptexSyncRegistry; both implement [LEDGER-SYNC.md](https://github.com/Keptex/engine/blob/main/docs/LEDGER-SYNC.md) v1 independently and reproduce the same shared vectors byte for byte.

**Read first: [9.1 Long-term confidentiality of Ledger Sync](#91-long-term-confidentiality-of-ledger-sync).** The history of a blockchain is permanent, so Ledger Sync is offered only to vaults in second-factor mode with a random Secret Key.

**Ledger Identity.** An Ed25519 key pair is derived from `userKey`: `seed = HMAC-SHA-256(userKey, "com.keptex.ledger.v1")`. The scope carries a version so that a future change of derivation is explicit. The identity exists on every device of the user as soon as the root is signed, with no exchange, and it has no computable link with their wallet address. It has no Stellar account: it holds nothing and signs no transaction, only the two payloads below.

**Sync envelope.** The export file is not reused on the ledger: its header exposes counters in clear and its key opens a backup file. The sync envelope has its own key, `HMAC-SHA-256(userKey, "com.keptex.sync-envelope.v1")`, and its own format: the compact JSON metadata, prefixed with its length and zero-padded to a multiple of 1 024 bytes, encrypted with AES-256-GCM. The associated data binds it to the identity and to the sequence it is published under, so an envelope cannot be replayed under another identity nor served as current under a later sequence. Format: `0x01 ‖ nonce (12) ‖ ciphertext`, that is `33 + 1 024 k` bytes, with `1 ≤ k ≤ 15` (at most 15 360 bytes of JSON: about 38 password entries as the extension stores them, 174 reduced to the derivation inputs, or 69 passkeys). No count, date or name is in clear; the size reveals only the number of blocks. The JSON schema is fixed before the first client ships.

**KeptexSyncRegistry.** A Soroban contract, with no administrator, no upgrade entry point and no constructor, with five entry points:

```rust
pub fn publish(env: Env, identity: BytesN<32>, seq: u64, envelope: Bytes, sig: BytesN<64>) -> Result<(), Error>
pub fn remove(env: Env, identity: BytesN<32>, seq: u64, sig: BytesN<64>) -> Result<(), Error>
pub fn get(env: Env, identity: BytesN<32>) -> Option<Record>  // { created_at, envelope, returned, seq, updated_at }
pub fn last_seq(env: Env, identity: BytesN<32>) -> u64        // last sequence ever accepted, publish or remove, 0 if none
pub fn stats(env: Env) -> Stats                               // { total_identities, total_publishes, total_returning }
```

`publish` checks the envelope format (first byte `0x01`, length `33 + 1 024 k`, `1 ≤ k ≤ 15`, within an absolute bound of 16 384 bytes), then requires `seq` to be **exactly** the last sequence accepted for the identity plus one (1 for the first write). It rebuilds the signed payload on-chain, `"keptex.sync.publish.v1" ‖ contract ‖ identity ‖ seq ‖ SHA-256(envelope)`, where `contract` is the 40-byte XDR encoding of its own address, which commits to the network, and verifies `sig` with `env.crypto().ed25519_verify` (the call aborts on an invalid signature). It then writes the `Record` in persistent storage under the identity, extends its time to live, increments `total_publishes` and, on the identity's first write, `total_identities`; the first publish made at least 86 400 seconds after `created_at` sets `returned` and increments `total_returning`. It emits `sync_published` with topics `("sync_published", identity)` and data `{ seq, envelope_len }`.

`remove` applies the same exact-increment rule with its own payload, `"keptex.sync.remove.v1" ‖ contract ‖ identity ‖ seq`, and deletes the envelope but keeps the entry as a tombstone carrying the last sequence, so an older signed publish can never be replayed after a removal; it is refused if there is no published envelope, and emits `sync_removed` with `{ seq }`. `get`, `last_seq` and `stats` are public reads. The exact increment, rather than "strictly greater", means that a signed call with an inflated sequence, obtained from a lying read, is refused instead of freezing the identity, and that a withheld signed call can only land as the very next write; sequences have no gaps.

Refusals are typed and stable: 1 `EnvelopeEmpty`, 2 `EnvelopeTooLarge`, 3 `SequenceZero`, 4 `SequenceMismatch`, 5 `NotFound`, 6 `EnvelopeMalformed`. An invalid signature is not a typed error: the host aborts the invocation (`Error(Crypto, InvalidInput)`). Cheap checks run before the signature. Storage layout, public so that anyone reads an entry with `getLedgerEntries` without going through Keptex: one persistent entry per identity, key `ScVal::Bytes(identity)`, value the `Record` map; an empty envelope is a removal tombstone; the counters are in instance storage under `Symbol("stats")`. The contract knows neither the user, nor their wallet, nor the content of the envelope. It sees an identity, a sequence and an opaque envelope, and it cannot make any of them private or temporary: that the history stays readable is a property of the blockchain, not of this contract, and `remove` only deletes the envelope from the current state (9.1). It is immutable once deployed: a next version would be a new contract that the Sync Client migrates to.

**Time to live and costs.** On Mainnet a new persistent entry starts at the network minimum time to live, 120 days (`min_persistent_ttl`, read on 2026-11-11), so the first publish of an identity prepays 120 days of rent; each write then extends the entry to at least 30 days, at most once a day, within the network maximum (180 days), which only matters once the initial period has run down. The relayer extends active entries beyond that. An entry archived after a long inactivity is restored on the next write, never reset, so the tombstone and the replay protection survive: the relayer's simulation adds it to the transaction's archived entries, which the protocol restores automatically within the same transaction since version 23 (CAP-66). Costs measured on 2026-11-11 with the Mainnet parameters of that day (rent at its floor of 1 000 stroops per KB, entry = envelope + 247 bytes), on the release Wasm (8 764 bytes):

| Envelope | First publish, resource fee (includes 120 days of rent) | Rent for one year |
|---|---:|---:|
| 1 057 bytes (k = 1) | 0.218 XLM | 0.661 XLM |
| 2 081 bytes (k = 2) | 0.389 XLM | 1.180 XLM |
| 4 129 bytes (k = 4) | 0.730 XLM | 2.218 XLM |
| 15 393 bytes (k = 15) | 2.608 XLM | 7.929 XLM |

A replacing publish that does not grow the entry pays no new rent: 5 469 stroops of resource fee for 1 057 bytes, 11 824 for 15 393 bytes; a `remove` costs 2 770. The transaction size and history fees add about 2 232 stroops per KB of transaction (about 35 000 stroops for the largest envelope), and the inclusion fee at least 100 stroops. A publish uses under 0.5 % of the 400 million instructions allowed per transaction. These figures are a snapshot: the rent rate rises if the Soroban state grows past its target.

**Sync Relayer.** Keptex operates a self-hosted OpenZeppelin Relayer instance with its own Stellar account. The Sync Client sends it the `publish` or `remove` call already signed by the Ledger Identity; before paying anything, the relayer verifies the signature off-chain, checks that `seq` equals `last_seq + 1` and that the envelope has the expected shape, applies its creation caps and budgets (section 13), simulates, then submits and returns the transaction hash. The relayer's account is the source and the fee payer of every transaction: the user needs neither XLM nor a Stellar account. The relayer is a convenience, not an authority: anyone may submit a valid signed call. It also periodically extends the time to live of the entries of identities that write again.

**Sync Client.** In the extension first, then in the other surfaces: after a metadata change, read `last_seq(identity)`, seal the envelope for `last_seq + 1`, sign the publish payload with the Ledger Identity, send it to the relayer; if another device won the race on the same sequence, read again, re-seal for the new sequence and retry. On a new device: derivation of the Ledger Identity, read of the entry with `getLedgerEntries` on a Stellar RPC, with the contract's data key (contract id, `ScVal::Bytes(identity)`, persistent durability), with no transaction and no relayer; an empty envelope means "removed"; otherwise the envelope is opened with the sequence of the record read, and the services reappear. The user can delete the entry from the current state at any time (and should read the tombstone back to confirm it), which does not erase the earlier versions kept in the history of the chain (9.1), or keep the export file as before. The payloads, the envelope and the sequence rule are built; the RPC reads, the submission and the integration in the extension are not.

```mermaid
%%{init: {"sequence": {"wrap": true, "width": 130, "messageMargin": 12}}}%%
sequenceDiagram
    participant A as New device
    participant W as Stellar wallet
    participant R as Stellar RPC
    participant S as Sync Relayer
    participant C as KeptexSyncRegistry
    A->>W: sign the SEP-53 message
    W-->>A: signature
    A->>A: userKey, Ledger Identity, envelope key
    A->>R: getLedgerEntries(identity)
    R-->>A: record: seq, encrypted envelope
    A->>A: decrypt under seq, restore the services
    A->>S: publish(identity, seq+1, envelope sealed for seq+1, sig)
    S->>C: transaction paid by the relayer
    C-->>S: sync_published
```

**What is visible on the ledger.** That an identity exists, the size class of its envelope (in 1 024-byte steps), the times and sequences of its writes, and a removal. Neither the wallet, nor the services, nor the usernames. A removal does not erase history: every earlier version of the envelope stays readable, encrypted, in the history of the chain, and that is a property of the blockchain that no contract or client can change. This is why Ledger Sync is an option, and why it is restricted by security mode (9.1): a user who does not want that footprint keeps the export file.

### 9.1 Long-term confidentiality of Ledger Sync

**The property.** What is written to Stellar is permanent. `remove` deletes the envelope from the current state of the contract, but every earlier write stays in the history of the chain with its content, and each new version of the block is a new public copy. The reference attack is therefore "harvest now, decrypt later": an adversary archives every envelope today and opens it when the key becomes available to them. Ledger Sync is meant to hold up against it, and it does so in one mode only.

**The cipher is not the weak point.** The envelope is sealed with AES-256-GCM, considered safe against quantum computers (a quantum adversary gains at best a factor of two on the effective key size). Nothing is claimed here about what future computing will do beyond that.

**The key derivation is.** Without a second factor, the envelope key and the Ledger Identity derive from the wallet signature, that is from the wallet's Ed25519 private key and a fixed message. Ed25519 is vulnerable to Shor's algorithm, and wallet addresses are public. An adversary with a large enough quantum computer could recover the private key from the address, recompute the signature, derive the identity and the key, find every archived block and open all its versions, including the ones that were later removed. Someone who steals the wallet key is in the same position for this question.

**With a random Secret Key (`key-plus-secret`), that attack fails.** The final key mixes in a random 256-bit secret that is neither on the chain nor in the wallet. An adversary who holds the wallet private key can neither derive the identity, so cannot locate the record, nor the envelope key, so cannot open a block. The test [`second-factor.test.ts`](https://github.com/Keptex/engine/blob/main/packages/ledger-sync/tests/second-factor.test.ts) runs this attack with the real signer, identity and envelope code, and includes a `key-only` control where the same attack succeeds.

| Vault mode | Ledger Sync | Why |
|---|---|---|
| `key-plus-secret` | Offered | The wallet key alone, stolen or recovered, opens nothing. |
| `key-only` | Not offered (a client may offer it behind the warning below) | No protection against an adversary able to recover the wallet private key. |
| `key-plus-password` | Refused | The block is public forever, so passwords can be guessed offline with no limit on tries or time. The mode is only as strong as the password, which is weaker than a random Secret Key. |

Clients get this verdict from `syncPolicy(securityMode)` in `@keptex/ledger-sync`, which refuses any unknown mode. The warning shown if a client chooses to offer `key-only` is:

> Ledger Sync keeps an encrypted copy of your service list on the public Stellar blockchain. Everything written there stays public forever, including older versions and anything you later delete. In this vault, the encryption key can be recomputed from your wallet’s private key. Today that key is private. If it were ever stolen or broken, for example by future quantum computers, anyone who saved a copy of the blockchain could read every version ever written. Turn on Ledger Sync only if you accept this. A vault created with a Secret Key does not have this limit.

The message shown for `key-plus-password` is:

> Ledger Sync is not available for vaults protected by a master password. The encrypted copy would stay public forever, so anyone could keep a copy and try passwords against it offline, with no limit on the number of tries and no time limit. A password, however good, is weaker than a random Secret Key. To use Ledger Sync, create a vault with a Secret Key.

**Limits.** The protection depends on the Secret Key staying secret: a vault whose recovery code is kept next to the recovery phrase, or an unlocked device with malware, is outside it. The identity pseudonym, the write times, the sequence and the envelope size in 1 024-byte steps are public in every mode. The mode is fixed at creation, so a vault without a Secret Key cannot be upgraded, only replaced. The specification is [LEDGER-SYNC.md section 9](https://github.com/Keptex/engine/blob/main/docs/LEDGER-SYNC.md).

**Possible next steps.** Synchronise less (only what cannot be recomputed: non-standard usernames, rotation counters, hand-typed entries), or publish only a fingerprint on the ledger and keep the data in a storage the user chooses. Neither is built.

## 10. Business model

The engine is published as source-available code (PolyForm Noncommercial 1.0.0), with its specification and test vectors, so that anyone can verify what a credential contains; the Soroban contract is published separately. The applications are free for personal use. Revenue comes from optional paid features, which never restrict access to credentials or the baseline security, and from commercial licences for wallets and products that embed the engine. No token.

The cost of the Sync Relayer, transaction fees and rent of the active entries, is borne by Keptex and follows from the costs measured in section 9 (2026-11-11 rates):

- **Per active identity and per year:** the rent of its entry, 0.661 XLM for one 1 024-byte block, 2.218 XLM for four, 7.929 XLM at the 15-block maximum, of which the first 120 days are paid with the first publish.
- **Per write:** about 0.0009 XLM for one block and 0.0047 XLM for fifteen (resource fee of a replacing publish, plus size, history and inclusion fees).
- **Example, a calculation and not a forecast:** 1 000 active users with four-block envelopes writing once a week would cost about 2 218 XLM of rent a year, plus about 90 XLM of write fees (52 writes at about 0.0017 XLM each, a fee interpolated between the two measured sizes).
- **Bounded exposure to fake identities:** each new identity costs the relayer at least 0.218 XLM (the resource fee of a first publish, of which 0.217 XLM is prepaid rent), so the relayer caps creations globally and limits the size of a first publish (section 13), and budgets creations and updates separately.

These costs are tracked against the network's fee settings: the rent rate is at its floor today and would rise with the size of the Soroban state.

## 11. Custody

Keptex holds no funds, no user key and no secret: the roots are held by the user or by Privy, the ledger only contains encrypted envelopes, and the only Stellar account operated by Keptex is the relayer's, funded in XLM for fees and rent.

## 12. Scope

**In scope.** Stellar Root, the three connectors (extension and mobile through WalletConnect), the Tier Selector, Ledger Identity, KeptexSyncRegistry, Sync Relayer, Sync Client in the extension, publication of the extension, test network then main network.

**Out of scope, future work.** An integration kit so that other wallets embed Keptex under their own brand; an enterprise tier on a managed key infrastructure; full parity of the mobile and desktop applications; the use of a Keptex passkey as a signer of a Stellar smart account.

## 13. STRIDE threat model

Attacker assumption: they control every argument, the order and timing of transactions, every account except the signing ones, the answers of an RPC or of the relayer when the client reads through them, can deploy contracts mimicking an interface and shape the ledger state. The contract rows describe the code as written; the rows that rely on the relayer, the Sync Client or the counters page are requirements for components that are not built yet (section 1).

| Threat | Vector | Response |
|---|---|---|
| Spoofing | Forged signature on `publish` or `remove` | `ed25519_verify` (strict, in the host) over a payload rebuilt on-chain, bound to the contract address (which commits to the network), the identity and the sequence; distinct tags for `publish` and `remove` |
| Spoofing | Replay of a signed call, or a withheld call submitted later | `seq` must be exactly `last_seq + 1`; the tombstone keeps the sequence after a removal and through archival: an old call is refused, a withheld one can only land as the very next write |
| Spoofing | Phishing of the root: another site connected to the same wallet asks for the Keptex message | Residual risk, see below: the message states its purpose and carries a warning line (sign it only inside Keptex, never on a website), and the wallet shows the requesting origin. The control is the second-factor mode (opt-in): with it the root signature alone derives neither the credentials, nor the Ledger Identity, nor the envelope key |
| Spoofing | Wallet signing a message other than SEP-53, wrong account, non-deterministic wallet | Strict verification against the address before derivation; two signatures compared at sign-up; `R` compared on every unlock; refusal, never a fallback |
| Tampering | Envelope altered in transit or by the relayer | The envelope hash is in the signed payload; authenticated AES-256-GCM |
| Tampering | Lying read path: inflated `last_seq`, or an old envelope served as current | The contract refuses any sequence other than `last_seq + 1`, and a device that knows its last write refuses to sign a jump; the sequence is in the envelope's associated data, so an old envelope does not open as the current record |
| Repudiation | Disputed write | One `sync_published` or `sync_removed` event per accepted write and the `stats` counters in the contract state; transaction hashes kept by the client; SEP-55 verified build linking the code to the contract before the main network |
| Information disclosure | Reading the ledger | Envelope encrypted under a key derived from `userKey` and padded to 1 024-byte blocks; derived identity unlinked to the wallet; no personal data in clear; option can be turned off |
| Information disclosure | Harvest now, decrypt later: an adversary archives every envelope and opens it once the wallet key can be recovered, removed versions included | The history of the chain is permanent, so the defence is the key: Ledger Sync is offered only in `key-plus-secret` mode, where the wallet key alone derives neither the identity nor the envelope key; refused with a master password (offline guessing), not offered in `key-only`; see 9.1 |
| Information disclosure | `userKey`, envelope key or root signature exposed | In RAM only, wiped on lock; never logged; Stellar Root errors never carry signature bytes or provider text; the relayer only sees an encrypted envelope |
| Denial of service | Spam paid by the relayer, fake identities draining its budget | Off-chain checks before paying; global caps on creations; size cap on a first publish; separate budgets with a circuit breaker; a per-identity limit alone is useless against fresh identities |
| Denial of service | Inflation of the public counters | Envelope format enforced on-chain, so a fake identity costs as much as a real one; `total_returning` needs a second publish at least a day later; retention is recomputed from the events |
| Denial of service | Archived entry or unavailable relayer | Automatic restoration on the next write, without reset; RPC read independent of the relayer; anyone may submit a signed call; export file always available |
| Elevation of privilege | Takeover of the contract | No administrator, no upgrade, no constructor, no `require_auth`, no funds held: a next version is a new contract |
| Elevation of privilege | Compromised relayer account | It can only pay for transactions, never write without an identity signature; key in a secrets manager, documented rotation |

**Phishing of the root signature.** The signed message is fixed: it depends on the account and the mode, not on the requesting site. Any site connected to the same wallet can therefore ask the user to sign it, and whoever obtains that signature obtains the root: in the default `key-only` mode, every password and passkey of the vault, and the Ledger Identity. A wallet signature has no origin binding that Keptex could check. The mitigations are partial and stated as such: the message says in plain words what it is for and that it cannot move funds, it carries the line `Only sign this inside the Keptex extension or app, never on a website.` (part of the signed text, so the wallet displays it; a warning, not a control), and the wallet pop-up shows the requesting origin. In the `raw-hash` mode used with Privy the user sees a hash, not the message, hence not the warning. In `key-only` mode, a user who approves the message on a website hands over the root. This limit is written in the specification and in the threat model of the engine; a reminder in the applications' own interface comes with the connectors.

**The control: the second-factor mode.** The warning line is a reminder. The control is a vault mode, chosen once at creation, in which a 256-bit secret key that never goes through the wallet is mixed into the session key: `userKey = HKDF-SHA-256(IKM = PBKDF2(signature), salt = secretKey, info = "com.keptex.secretkey")`. A phished signature then gives neither the passwords, nor the passkeys, nor the Ledger Identity, nor the key of the sync envelope, since all of them derive from the final `userKey`; the message signed in this mode carries one more line, so a signature phished for one mode says nothing about the other. The secret key is shown to the user as a recovery code (Crockford base32 with a CRC-24 checksum, 56 characters) until they confirm it is saved, then never again, and is kept encrypted in the device vault.

- **Status.** Implemented in the published engine, with public test vectors recomputed by a second, independent implementation ([`packages/core`](https://github.com/Keptex/engine/tree/main/packages/core), [`ALGORITHM.md`](https://github.com/Keptex/engine/blob/main/ALGORITHM.md) sections 4 and 11.1). The property above is proved by tests that run the real Stellar Root signer, the `R` check, the Ledger Identity and the envelope against a stolen signature ([`packages/ledger-sync/tests/second-factor.test.ts`](https://github.com/Keptex/engine/blob/main/packages/ledger-sync/tests/second-factor.test.ts)). In the browser extension the mode is complete end to end (creation, confirmation of the recovery code, unlock, recovery on a fresh install from the wallet and the code) and covered by end-to-end tests. Reviewed internally on 2026-11-12; no third-party audit yet.
- **Opt-in, not the default.** The default stays `key-only`, whose recovery needs the wallet alone. The Stellar connectors of this project will offer the choice at sign-up with this risk stated next to it.
- **What it costs.** Without the recovery code the vault cannot be rebuilt on another device, even with the wallet. There is no reset: a reset would be a way around the second factor.
- **What it does not cover.** A compromised device while the vault is unlocked, the wallet and the recovery code in the same hands, and wherever the user saved the code.

**Replay and the exact sequence.** Each identity has one sequence, shared by `publish` and `remove`, that only moves by one. The first version of the contract accepted any greater sequence: a single lie from the read path (`last_seq = 2^64 - 2`) made the owner sign `u64::MAX` and froze the identity forever, since the contract cannot be upgraded. The internal audit of 2026-11-11 found it; the exact increment closes it, and limits what a withheld call can do to landing as the next write if nothing was written in between.

**Inflation of the metric and `total_returning`.** An identity is deliberately unlinked from any wallet, and an Ed25519 key costs nothing: no on-chain rule can prove that an identity is a person. `total_identities` and `total_publishes` can be inflated by anyone willing to pay the rent (at least 0.218 XLM per fake identity since the envelope format is enforced). `total_returning` counts identities that published again at least a day after their creation: inflating it costs two publishes a day apart per fake identity. It is the counter to trust most, and retention recomputed from the events (identities writing again on a later day, cohorts, bursts per ledger, share of transactions paid by the relayer) is the metric to report, not the cumulative count.

**Relayer requirements**, before it pays for anything on the main network:

- a global ceiling on new identities per hour and per day, a separate budget for creations and for updates, and a circuit breaker that stops creations when the budget is spent;
- a size cap on the first publish of an identity (for example two blocks, 2 081 bytes), larger envelopes only once the identity has `returned`;
- optionally an anonymous per-installation token or a small proof of work for creations;
- time-to-live extensions only for identities that write again, and restorations under the creation caps;
- off-chain signature verification, `seq == last_seq + 1` and envelope-shape checks, then simulation, before submitting;
- publication of the relayer's source account and of the script that computes the public counters.

## 14. Monitoring and incidents

The contract's three counters, `total_identities`, `total_publishes` and `total_returning`, and its `sync_published` and `sync_removed` events are to be read by a public counters page, not built yet; from the events, filtered by the contract ID (a look-alike contract can emit the same event names), the page will recompute distinct identities, identities that wrote again on a later day, identities active over 30 days, envelope sizes and the share of transactions paid by the relayer, so that anyone can check them against `stats`. Alerts on the relayer's XLM balance, the rate of creations against the caps, the simulation failure rate, times to live close to expiry and the volume per identity.

Quality, in continuous integration on the contract today: release build with `stellar contract build`, Clippy with warnings denied on the host and `wasm32v1-none` targets, `cargo audit`, and 41 tests (unit tests, negative tests on every refusal, randomised alterations of signed payloads, the shared vectors, archival and restoration, and a cost test on the release Wasm). Scout (CoinFabrik `cargo-scout-audit`) static analysis is planned but does not run yet: its current release cannot build a crate on `soroban-sdk` 29 for the `wasm32v1-none` target. Tests on the test network follow the deployment. Incident procedure: suspend the relayer (reads continue), notify in the application, publish a report.

## 15. Stack and integrations

| Layer | Choice |
|---|---|
| Engine | TypeScript, Web Crypto, `@noble/curves` for Ed25519 and P-256; `@noble/hashes` and `@noble/ciphers` (AES-256-GCM) in the Stellar Root and Ledger Sync packages, pinned to exact versions; public test vectors |
| Extension | Manifest V3, third-party WebAuthn passkey provider; Chrome then Firefox |
| Wallet connection | Stellar Wallets Kit v2 (JSR, static API, Varial module); `@stellar/varial-sdk` 7 for Varial; WalletConnect v2 for mobile |
| Mainstream | Privy React SDK (`useSignRawHash`) and server SDK for wallet creation |
| Contract | Rust 1.93.0 pinned in `rust-toolchain.toml`, `soroban-sdk` 29.0.1 (protocol 29, deployable on the test and main networks as of 2026-11-11), built with `stellar contract build` (stellar CLI 27.0.0), release Wasm of 8 764 bytes; SEP-55 (still a proposal) verified build before the main network |
| Submission | Self-hosted OpenZeppelin Relayer, pinned to a tested release (its Stellar support is still marked partial upstream; Ledger Sync only uses contract invocation with the relayer as source and fee payer); Stellar RPC for reads |
| Quality | Vitest, Playwright, cargo test, Clippy, cargo audit, Scout once it supports the SDK version, public continuous integration with actions pinned by commit |
