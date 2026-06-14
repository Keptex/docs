# Keptex, Technical Architecture

> Technical architecture of Keptex. It describes the full target system and marks the build status of each component (built, in progress, or to build).

**Project:** Keptex, a non-custodial, deterministic password and passkey manager. Credentials are derived on demand from a **Stellar wallet signature** plus per-service context.
**Stellar integration model:** the wallet and identity layer. The Stellar wallet is the universal credential anchor for every password and passkey a user owns.
**Wallet and identity integrations:** **Stellar Wallets Kit**, **Freighter Connect (SDF)**, **Privy**, **DFNS (WaaS, MPC/HSM)**, plus an **embeddable Keptex SDK**.
**Licence:** source-available under PolyForm Noncommercial 1.0.0 (auditable; commercial use under separate agreement).
**Public repository:** `github.com/keptex`.
**Owner:** Meven (contact@keptex.com).

---

## 0. Status legend

| State | Meaning |
|---|---|
| ✅ **Built** | Implemented and tested, not yet deployed or published (not live). |
| 🟡 **In progress** | Functional skeleton in place, not yet production-ready. |
| 🔨 **To build** | Planned, not started. |

In summary: the credential engine and the browser-extension anchor are built and tested (not yet published), the marketing site is live, mobile and desktop apps are in progress, and the tiered Stellar integration (four signing roots plus an embeddable SDK) is the planned scope. The current Stellar connection is a single-wallet Freighter integration, extended to the full ecosystem.

---

## 1. Full target architecture

Keptex uses **tiered onboarding**: the user chooses at startup, and that choice selects the **signing root** (which Stellar wallet identity anchors their credentials). Every root plugs into the **same `Signer` interface**, so the credential engine downstream is identical regardless of tier. That single anchor is what makes the plan coherent.

```mermaid
flowchart TB
  subgraph SURF["Client surfaces"]
    EXT["Browser extension<br/>MV3 WebAuthn passkey provider"]
    MOB["Mobile, Expo"]
    DSK["Desktop, Tauri 2"]
    WEB["keptex.com"]
  end

  TIER["Onboarding tier selector<br/>(user chooses, choice selects the root)"]

  subgraph ROOTS["Stellar signing roots, by tier"]
    direction TB
    SWK["Self-custody, Stellar Wallets Kit<br/>Freighter, xBull, Albedo, Rabet, Lobstr"]
    FC["Self-custody, Freighter Connect (SDF)<br/>official SDF wallet"]
    PRIVY["Mainstream, Privy<br/>social login -> embedded Stellar wallet"]
    DFNS["Enterprise, DFNS (MPC / HSM)<br/>protects a Keptex root secret"]
  end

  SIG["Unified Signer interface<br/>ImportedWalletSigner"]

  subgraph ENGINE["Credential engine, shared packages"]
    CORE["@keptex/core, zero-dep Web Crypto"]
    PK["@keptex/passkey, Ed25519 / ES256"]
    VC["@keptex/vault-core, Argon2id + AES-256-GCM"]
  end

  subgraph OUT["Derived outputs"]
    PWD["site passwords"]
    PASS["WebAuthn passkeys, Ed25519 (-8)"]
  end

  SDK["Embeddable Keptex SDK<br/>white-label for any Stellar wallet / protocol"]

  EXT --> TIER
  MOB --> TIER
  DSK --> TIER
  TIER --> SWK
  TIER --> FC
  TIER --> PRIVY
  TIER --> DFNS
  SWK -->|deterministic Ed25519 signature| SIG
  FC -->|deterministic Ed25519 signature| SIG
  PRIVY -->|deterministic Ed25519 signature| SIG
  DFNS -.->|"derives from a protected root secret, MPC non-deterministic"| VC
  SIG --> CORE
  CORE --> PK
  CORE --> VC
  CORE --> PWD
  PK --> PASS
  SDK -.->|"wraps the Signer + engine"| SIG

  classDef done fill:#dcfce7,stroke:#15803d,color:#14532d;
  classDef wip fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a;
  classDef todo fill:#fef3c7,stroke:#b45309,color:#7c2d12,stroke-dasharray: 5 4;

  class EXT,WEB,SIG,CORE,PK,VC,PWD,PASS done;
  class MOB,DSK wip;
  class TIER,SWK,FC,PRIVY,DFNS,SDK todo;
```

**Reading the diagram.** Green is built and tested (browser extension, marketing site, credential engine, derived outputs); blue is in progress (mobile and desktop apps); amber dashed is planned (to build): the tier selector, the four Stellar signing roots (Stellar Wallets Kit, Freighter Connect, Privy, DFNS), and the embeddable SDK. The `Signer` interface is fed today by a single-wallet Freighter integration, extended by the planned work.

---

## 2. The core mechanism

Keptex derives passwords and passkeys on demand from one Stellar wallet signature, and caches nothing beyond the session.

```mermaid
flowchart LR
  A["Stellar wallet identity"]
  A -->|"sign one fixed challenge<br/>Ed25519"| B["signature (64 bytes)"]
  B -->|"PBKDF2-SHA256, 100k iter"| C["userKey (64 bytes)<br/>cached in RAM only"]
  C -->|"optional HKDF mix<br/>Secret Key or password"| C
  C -->|"HMAC 'com.keptex.password'"| D["site password"]
  C -->|"HMAC 'com.keptex.passkey'"| E["Ed25519 passkey, alg -8"]
  C -->|"HMAC 'com.keptex.credentialId'"| F["credentialId"]

  classDef done fill:#dcfce7,stroke:#15803d,color:#14532d;
  class A,B,C,D,E,F done;
```

**Why Stellar.** Stellar accounts are Ed25519, and WebAuthn supports Ed25519 natively (COSE `alg: -8`). A Stellar wallet signature seeds a WebAuthn passkey with the same curve from end to end, no transcoding and no second key system. The Stellar wallet becomes the root of trust for every password and every passkey the user owns: a Stellar wallet as a passkey provider for the open web.

Properties already implemented and covered by public test vectors:

- The signature is over a fixed challenge, signed once per session. The `userKey` is cached in RAM and wiped on lock.
- `@keptex/core` is zero-dependency and 100% Web Crypto, auditable. Curve maths (Ed25519) and Argon2id sit in `@keptex/passkey` and `@keptex/vault-core`.
- Three vault security modes exist (`key-only`, `key-plus-password`, `key-plus-secret`).
- Cross-device recovery: reconnect the same Stellar wallet and every credential re-derives. The only thing carried across devices is metadata (service list, usernames, counters), moved as an encrypted export file whose key is derived from `userKey`.
- The passkey provider is validated against webauthn.io (register Ed25519, authenticate, listed under the Keptex AAGUID), guarded by a Playwright E2E suite.

---

## 3. The Stellar integration to build

Four signing roots plus an embeddable SDK. Each is a new adapter that plugs into the already-built `Signer` interface; the interface and the derivation engine are reused as is. Today the `Signer` interface is fed by a single-wallet Freighter integration, extended to the production multi-wallet breadth, the official SDF flow, the Privy and DFNS tiers, and cross-surface parity.

### 3.1 Self-custody, Stellar Wallets Kit 🔨

Adopt the [Stellar Wallets Kit](https://stellarwalletskit.dev) unified interface so a single integration opens many Stellar wallets (Freighter and xBull as the focus; Albedo, Rabet, Lobstr extend reach). On the Keptex side it is a `Signer`: the user connects, signs one deterministic challenge, and every credential derives from that Ed25519 signature. The self-custody key stays with the user (no cloud).

```ts
import {
  StellarWalletsKit, WalletNetwork, allowAllModules,
  FREIGHTER_ID, XBULL_ID,
} from '@creit.tech/stellar-wallets-kit'

const kit = new StellarWalletsKit({
  network: WalletNetwork.PUBLIC,        // testnet first, then mainnet
  selectedWalletId: XBULL_ID,           // or FREIGHTER_ID, user choice
  modules: allowAllModules(),
})
const { address } = await kit.getAddress()
const { signedMessage } = await kit.signMessage(SCOPE_MESSAGE, { address })
// signedMessage feeds the same PBKDF2 -> userKey pipeline already in place
```

Today's `@keptex/chain-stellar` connects Freighter only, through the direct `@stellar/freighter-api`. This deliverable replaces it with the unified kit across all surfaces.

### 3.2 Self-custody, Freighter Connect (SDF) 🔨

The official Stellar Development Foundation connection flow, wired as a first-class self-custody path alongside the Wallets Kit. Same root model as 3.1 (signature of a self-held wallet), using the official SDF product rather than the direct `freighter-api`.

### 3.3 Mainstream, Privy 🔨

Integrate [Privy](https://privy.io) so a user with no crypto wallet onboards via social login (Google or email). Privy provisions an embedded Stellar wallet; Keptex pins one canonical Ed25519 signer and derives credentials from its signature, like the self-custody path. Work: a Privy `Signer` adapter, canonical-signer pinning, a social-login tier UX, and a determinism check (HD wallets, Ed25519 deterministic, secp256k1 via RFC-6979). The signing key is managed by Privy, surfaced in the UI.

### 3.4 Enterprise, DFNS (WaaS, MPC/HSM) 🔨

Integrate [DFNS](https://dfns.co) for organisations that need MPC/HSM-secured keys with a policy engine and compliance. MPC threshold signatures are non-deterministic, so derivation does not use a DFNS signature directly: DFNS protects a Keptex root secret (generated once, kept in MPC/HSM), and derivation runs from that stored secret. The credential outputs (passwords, passkeys) are the same as the other tiers. Work: the protected-secret rooting, an enterprise-tier UX and DFNS onboarding, and an upfront determinism check with DFNS. The key is managed, enterprise grade.

### 3.5 Embeddable Keptex SDK 🔨

Package the `Signer` boundary, the derivation engine, and per-platform passkey-provider adapters as an embeddable, white-label SDK (libraries + adapters + integration docs), so any Stellar wallet, protocol or infrastructure can offer a native Keptex password and passkey manager under its own brand. The four integrations above demonstrate the engine running on any root, which is what the SDK generalises. This makes Keptex identity infrastructure for the ecosystem, not only its own apps.

---

## 4. Trust model per tier

Identity is not portable across tiers: the root differs, so the derived credentials differ. The tier choice is therefore per identity, and is surfaced to the user.

| Tier | Identity root | No cloud end to end? |
|---|---|---|
| Individual, sovereign | Self-held or generated wallet (Stellar Wallets Kit / Freighter / BIP-39) | Yes |
| Individual, simple | Wallet managed by Privy (social login) | Managed by Privy |
| Enterprise | Root secret protected by DFNS (MPC/HSM) | Managed (MPC/HSM) |

---

## 5. Build status, component map

| Component | What it does | State |
|---|---|---|
| `@keptex/core` | Derivation engine, zero-dep Web Crypto, public test vectors | ✅ Built |
| `@keptex/passkey` | Ed25519 / ES256 passkey derivation, COSE / SPKI encoding | ✅ Built |
| `@keptex/vault-core` | Argon2id + AES-256-GCM vault, encrypted metadata backup envelope | ✅ Built |
| `@keptex/wallet-native` | BIP-39 wallet, SLIP-0010 Stellar `m/44'/148'` (+ EVM, Solana) | ✅ Built |
| `@keptex/chain-stellar` | Stellar signature adapter, single-wallet Freighter (direct `@stellar/freighter-api`, extension only) | ✅ Built |
| `ImportedWalletSigner` | Unified signer boundary every tier plugs into (the new adapters plug onto it) | ✅ Built |
| Browser extension | MV3 WebAuthn passkey provider, validated against webauthn.io, E2E green | ✅ Built |
| Mobile app | Expo surface, native vault, biometric unlock | 🟡 In progress |
| Desktop app | Tauri 2 surface, Rust vault, auto-update infrastructure | 🟡 In progress |
| Cross-device recovery | Reconnect wallet (keys re-derive) + encrypted metadata export | ✅ Built |
| Marketing site | keptex.com, live | ✅ Built |
| Tiered onboarding selector | Choice screen + routing + trust-model labelling | 🔨 To build |
| Stellar Wallets Kit | Self-custody, production multi-wallet picker (xBull, Albedo, Rabet, Lobstr + Freighter), all surfaces | 🔨 To build |
| Freighter Connect (SDF) | Self-custody, official SDF connection flow | 🔨 To build |
| Privy integration | Mainstream, social login to embedded Stellar wallet | 🔨 To build |
| DFNS integration | Enterprise, MPC/HSM vault protecting a root secret | 🔨 To build |
| Embeddable Keptex SDK | White-label engine + passkey adapters for third parties | 🔨 To build |
| Mainnet launch | Store release, real Stellar mainnet wallets, FIDO MDS / AAGUID | 🔨 To build |

**Test coverage:** ~609 vitest unit tests + 76 Rust (cargo) tests green across the monorepo, plus Playwright E2E suites; the passkey provider is validated against webauthn.io.

---

## 6. Delivery roadmap

```mermaid
flowchart LR
  subgraph T1["Phase 1, MVP"]
    A["Self-custody roots:<br/>Stellar Wallets Kit + Freighter Connect (testnet)"]
    B["Tiered onboarding selector<br/>+ trust-model labelling"]
  end
  subgraph T2["Phase 2, Testnet"]
    C["Mainstream tier: Privy<br/>social login -> embedded Stellar wallet"]
    D["Enterprise tier: DFNS<br/>protected root secret in MPC/HSM"]
  end
  subgraph T3["Phase 3, Mainnet"]
    E["Embeddable Keptex SDK<br/>+ per-platform passkey adapters"]
    F["Mainnet launch<br/>store release + FIDO MDS / AAGUID"]
  end
  T1 --> T2 --> T3

  classDef todo fill:#fef3c7,stroke:#b45309,color:#7c2d12;
  class A,B,C,D,E,F todo;
```

Detailed deliverables, completion criteria and dates for each phase are tracked separately.

---

## 7. Buildability

- The credential engine and the browser-extension anchor are built and tested (~609 + 76 automated tests, passkey provider validated against webauthn.io; the marketing site is live; mobile and desktop in progress). The remaining work is integration against the stable `Signer` interface.
- Each tier plugs into that boundary: Stellar Wallets Kit, Freighter Connect and Privy feed a deterministic Ed25519 signature into the existing pipeline; DFNS derives from a protected root secret because MPC signatures are non-deterministic.
- Every integration is an established Stellar ecosystem provider with a documented SDK.
- Third-party dependency costs are modest (Stellar Wallets Kit and Freighter Connect free; Privy free up to 499 monthly active users; DFNS Starter around $50/mo), with no per-transaction fees.

### Supplier checks done upfront

| Question | Status | Impact |
|---|---|---|
| Privy signature deterministic? | Near-confirmed (Ed25519 + RFC-6979) | Standard signature-based rooting. |
| DFNS signature deterministic? | To confirm with DFNS (MPC) | Rooting from a protected secret, already planned. |
| Privy: one seed covering Ed25519 and secp256k1? | To confirm | Keptex pins a single canonical signer regardless. |
