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
