# Reqo security review

## Scope

This review covers the V3, V4 and V5 contracts, V5 registry and the documented PQC precompile evidence. Frontend, AI endpoint, wallet implementation and precompile internals are outside the contract review scope. Frontend risks are identified separately.

## Contract controls

V5 validates launch fields, creator nonce and deadline, ticker uniqueness within its registry, registered algorithm-1 key status and possession proof, and the signature over the parameter-bound request. The factory creates the token and pool and records their canonical relationship in its factory-only registry.

The signed request binds chain ID, factory, creator, nonce, deadline, name, symbol, supply and description hash. V5 controls apply only to the V5 factory. Legacy V3/V4 factories remain independent and callable. V5 registry uniqueness is not global.

The V5 pool uses reserve accounting, and the reviewed swap path enforces output and constant-product constraints. Liquidity is not an assurance of token value or trading safety. No admin recovery path means mistaken direct transfers can be unrecoverable.

## Historical V3 findings and disposition

| ID | Finding | Disposition |
|---|---|---|
| F1 | Unrestricted name and symbol bytes; duplicate tickers | Fixed in V4 validation; V5 registry adds local uniqueness. V3 remains unchanged. |
| F2 | Third party can submit a creator-signed relayed launch | Relayed path removed in V4; V3 remains unchanged. |
| F3 | Permit front-running breaks swaps | Claim withdrawn: existing allowance causes the pool to skip permit. |
| F4 | Direct pool transfers are unrecoverable | By design; no rescue path. |
| F5 | Arbitrary HTTPS image hosts can track viewers | Frontend privacy risk; not resolved by contract controls. |
| F6 | No admin, pause or upgrade path | By design; also removes emergency intervention. |
| F7 | Swap sandwich exposure | Bounded by the trader's minimum output and slippage settings. |
| F8 | Per-token RPC reads | Frontend scalability limitation. |

## Evidence

The recorded local Foundry run at commit `feb7611eb284bd616f65a5126743a922adb908eb` reported 84 passing tests across nine suites, zero failures and zero skips. The suites include V3 security, V4, V5 factory, registry, canonical pool, pool, swap and ML-DSA vector tests. The canonical suite includes inherited tests.

The V5 deployment receipt reports successful contract creation at `0x3e5a6f7461765528bd51a0901666db0179eff869`, transaction `0x9160a409dfe5802e448622405fca4b7e9ee4260069f1349fcf2c9db6b9a048c9`, block `0xa70ac8`. The address matches the frontend configuration.

The historical Diana precompile checks report valid official ML-DSA-87 vector 0 verification, rejection of a tampered message, and the unregistered key-status tuple. One verification gas estimate was 311,540. The official vector set is documented in [`docs/VECTOR-SOURCES.md`](https://github.com/Collinxweb/Reqo/blob/main/docs/VECTOR-SOURCES.md).

Local V5 tests use mocked precompile responses. These tests do not prove live ML-DSA verification, current deployed bytecode equivalence or a complete live V5 launch. The deployment receipt alone does not establish those properties.

## Security boundaries

- PQC authorization proves control of a registered signing key under the precompile trust assumptions; it does not certify token legitimacy or investment safety.
- Registry canonicality is local to the V5 factory.
- The simulated demo is not live-chain evidence.
- Historical V3/V4 contracts cannot be retroactively protected by V5.
- No independent audit or formal verification is asserted.
