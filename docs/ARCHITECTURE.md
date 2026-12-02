# Reqo V5 Architecture Framework

Reqo is a QoreChain Diana testnet launchpad with a post-quantum-gated V5 launch path. This boundary applies to V5, not independent V3/V4 factories.

## System architecture

```mermaid
flowchart TD
    U[Creator] --> UI[Reqo frontend]
    UI --> Q[QoreX signing]
    Q -->|Signed request| F[MemeFactoryV5]
    F --> K[pqcKeyStatus 0x0A02]
    F --> V[pqcVerify 0x0A01]
    K --> A{Authorization valid?}
    V --> A
    A -->|No| X[Revert]
    A -->|Yes| T[MemeTokenV3]
    A -->|Yes| P[PoolV5]
    F -->|Factory-only registration| R[ReqoV5Registry]
    R -->|Canonical lookup| UI
    L[V3 / V4 legacy factories] -.->|Separate legacy paths| UI
```

## Launch flow

```mermaid
sequenceDiagram
    actor Creator
    participant UI as Reqo frontend
    participant Q as QoreX
    participant F as MemeFactoryV5
    participant K as pqcKeyStatus
    participant V as pqcVerify
    participant R as ReqoV5Registry
    Creator->>UI: Enter launch parameters
    UI->>Q: Request signed launch message
    Q-->>UI: Signature
    UI->>F: createToken(request, signature)
    F->>F: Validate fields, nonce and deadline
    F->>K: Check registered key status
    K-->>F: Key status
    F->>V: Verify parameter-bound signature
    V-->>F: Verification result
    F->>F: Consume nonce and create token/pool
    F->>R: Register canonical token and pool
    R-->>F: Registration result
    F-->>UI: Transaction result
```

## Security boundary

The V5 factory binds the signed request to the chain ID, factory address, creator, nonce, deadline and launch parameters. It checks registered key status and signature verification through QoreChain precompiles. Invalid authorization reverts the V5 launch.

The factory creates the token and pool and records their canonical relationship in its factory-owned registry. Ticker uniqueness is local to V5. Legacy V3/V4 factories remain separate and are not protected by the V5 gate. The current frontend includes legacy factory addresses and is not a canonical-only interface.

## Implementation map

| Component | Source |
|---|---|
| Factory and authorization | [`src/ReqoV5.sol`](https://github.com/Collinxweb/Reqo/blob/main/src/ReqoV5.sol) |
| Registry | [`src/ReqoV5Registry.sol`](https://github.com/Collinxweb/Reqo/blob/main/src/ReqoV5Registry.sol) |
| Pool | [`src/PoolV5.sol`](https://github.com/Collinxweb/Reqo/blob/main/src/PoolV5.sol) |
| Frontend | [`index.html`](https://github.com/Collinxweb/Reqo/blob/main/index.html) |
| Factory tests | [`test/ReqoV5.t.sol`](https://github.com/Collinxweb/Reqo/blob/main/test/ReqoV5.t.sol) |
| Canonical pool tests | [`test/CanonicalV5.t.sol`](https://github.com/Collinxweb/Reqo/blob/main/test/CanonicalV5.t.sol) |
| Registry tests | [`test/ReqoV5Registry.t.sol`](https://github.com/Collinxweb/Reqo/blob/main/test/ReqoV5Registry.t.sol) |
| Pool and swap tests | [`test/PoolV5.t.sol`](https://github.com/Collinxweb/Reqo/blob/main/test/PoolV5.t.sol), [`test/SwapV5.t.sol`](https://github.com/Collinxweb/Reqo/blob/main/test/SwapV5.t.sol) |

## Evidence status

At commit `feb7611eb284bd616f65a5126743a922adb908eb`, the local Foundry run reported 84 passing tests across nine suites, with zero failures or skips.

A successful contract-creation receipt reports V5 factory address `0x3e5a6f7461765528bd51a0901666db0179eff869`, matching the frontend configuration. The receipt reports transaction hash `0x9160a409dfe5802e448622405fca4b7e9ee4260069f1349fcf2c9db6b9a048c9`.

The receipt does not independently establish current deployed bytecode equivalence or a successful live V5 token launch. Local V5 tests use mocked precompile responses; they do not independently prove live-chain ML-DSA-87 verification.

## Verification gates

1. Reproduce the full test suite at a recorded commit.
2. Verify deployed factory and registry bytecode.
3. Verify the live registry address and canonical lookup.
4. Complete a live V5 signed launch and record transaction evidence.
5. Link each security claim to its corresponding test or chain evidence.

## V5 factory validation sequence

Source: `src/ReqoV5.sol`.

The V5 factory enforces the following checks in order:

1. The launch deadline must not have expired.
2. The creator's nonce must not have been used.
3. Name, ticker, supply and description must satisfy the field constraints.
4. The ticker must not already exist in the V5 registry.
5. The creator must have a registered PQC key.
6. The registered algorithm must be ID `1` (ML-DSA-87).
7. The key must have proof of possession.
8. The submitted public key must match the registered key.
9. The PQC signature must verify against the complete launch message.

The message binds the `ReqoV5.createToken` domain tag, chain ID, factory address, creator, nonce, deadline, token name, symbol, supply and description hash.

The factory uses `0x...0A01` for `pqcVerify(bytes,bytes,bytes)` and `0x...0A02` for `pqcKeyStatus(address)`. The expected key-status response is `(bool,uint8,bytes,bool)`.

The nonce is marked used before creation. If a later creation operation reverts, transaction atomicity rolls back the nonce update.

## Token and pool creation

After successful authorization, the factory:

1. Converts the whole-token supply into 18-decimal units.
2. Deploys `MemeTokenV3`.
3. Deploys `PoolV5` for the token and WQOR.
4. Transfers the token supply to the pool.
5. Transfers the creator's initial WQOR seed to the pool.
6. Calls the pool seed function.
7. Registers the ticker, token, pool and creator in `ReqoV5Registry`.
8. Updates factory token and creator/pool mappings.
9. Emits `TokenCreated`.

The configured initial WQOR seed is `10e18` base units.

## Pool inheritance and liquidity

`PoolV5` inherits from `PoolV3`.

The inherited pool provides constant-product swaps, signed swap intents, ECDSA intent verification, nonce replay protection, deadlines, slippage checks, permit-based allowance handling and reserve invariant checks.

The quote calculation applies a `997/1000` input multiplier, corresponding to a 0.3% swap fee retained in the pool.

V5 adds creator-only `topUp`. It requires a seeded pool, positive token and WQOR amounts, and amounts that preserve the existing reserve ratio. It transfers both assets, updates recorded reserves and emits `LiquidityToppedUp`.

The top-up function is protected by `nonReentrant`. It does not introduce a general liquidity-removal function.

## Canonical registry

Source: `src/ReqoV5Registry.sol`.

The registry is deployed by the V5 factory and stores that factory as an immutable address.

Only the factory can register launches. The registry validates tickers as 1–10 uppercase letters or digits, rejects zero addresses, duplicate tickers and previously registered tokens, and records the canonical token, pool and creator associations.

A pool discovered elsewhere should not be considered the canonical V5 pool unless it matches the V5 registry record.

## Frontend token discovery

The frontend factory list includes V3, V4 and V5.

`allFactoryTokens()` reads token counts, token addresses and pool mappings from each factory. `loadTradeTokens()` combines the results, deduplicates token addresses and identifies the factory version associated with each token.

This preserves legacy V3 and V4 token discovery while allowing V5 launches to appear in the trade interface. The creator dashboard has a V5-specific token view.

## V5 test coverage

Static inspection identified these test declarations:

- `test/ReqoV5.t.sol`: 6 declarations
- `test/ReqoV5Registry.t.sol`: 6 declarations
- `test/PoolV5.t.sol`: 8 declarations
- `test/SwapV5.t.sol`: 8 declarations
- `test/CanonicalV5.t.sol`: 4 declarations

**Total: 32 statically identified test declarations.**

Coverage includes launch validation, replay and expiry checks, registry authorization, ticker uniqueness, proportional top-ups, signed swaps, slippage, permit flows and canonical-pool enforcement.

These are static declaration counts, not a claim that exactly 32 tests were executed. `CanonicalV5Test` inherits from `ReqoV5Test`, so the actual Foundry execution count may differ.

### Precompile testing limitation

`ReqoV5Test` mocks the PQC key-status and verification precompiles. These tests validate factory behavior against the configured mock responses; they do not independently establish live precompile correctness.

Previously supplied Diana checks dated 26 November 2026 recorded an unregistered-key response of `false, 0, 0x, false`, successful verification for official vector 0, and failed verification for a tampered message. These remain recorded evidence, not a fresh execution performed during this documentation update.

## Evidence limitations

The previously recorded 84 passing Foundry tests at commit `feb7611eb284bd616f65a5126743a922adb908eb` are historical test evidence.

The recorded factory deployment receipt establishes a successful contract-creation transaction, but does not alone prove current source-to-bytecode equivalence or a successful live V5 token launch.

A live launch claim should be supported by a transaction receipt and corresponding canonical registry records.
