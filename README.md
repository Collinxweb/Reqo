# Reqo

Reqo is a token launchpad and trading interface for QoreChain Diana testnet (chain ID 9800). Its V5 launch path uses registered ML-DSA-87 creator keys and native QoreChain precompiles to authorize token creation.

**App:** https://reqo-seven.vercel.app  
**Simulated demo:** https://reqo-seven.vercel.app/demo/  
**Architecture:** [V5 framework and diagrams](docs/ARCHITECTURE.md)

The demo is a simulation, not evidence of live-chain execution.

## V5 architecture

The V5 factory validates launch parameters, nonce, deadline, registered key status and the signed request. Successful authorization creates a token and pool and registers their canonical relationship in the factory-owned registry.

- [`src/ReqoV5.sol`](https://github.com/Collinxweb/Reqo/blob/main/src/ReqoV5.sol): factory and authorization
- [`src/ReqoV5Registry.sol`](https://github.com/Collinxweb/Reqo/blob/main/src/ReqoV5Registry.sol): factory-only registry
- [`src/PoolV5.sol`](https://github.com/Collinxweb/Reqo/blob/main/src/PoolV5.sol): pool implementation
- [`index.html`](https://github.com/Collinxweb/Reqo/blob/main/index.html): frontend integration

V5 ticker uniqueness is registry-local. Legacy V3 and V4 factories remain separate and callable; they do not inherit V5 authorization guarantees.

## Evidence

At commit `feb7611eb284bd616f65a5126743a922adb908eb`, the local Foundry run reported **84 passing tests across nine suites**, with zero failures or skips. This includes factory, registry, canonical pool, swap, legacy and ML-DSA vector tests. The canonical suite includes inherited tests.

A successful contract-creation receipt reports:

- Factory: `0x3e5a6f7461765528bd51a0901666db0179eff869`
- Transaction: `0x9160a409dfe5802e448622405fca4b7e9ee4260069f1349fcf2c9db6b9a048c9`
- Block: `0xa70ac8`
- Status: `0x1`

The factory address matches the frontend configuration. The receipt is deployment evidence, not proof of current deployed bytecode equivalence or a successful live V5 launch.

## Security scope

The V5 factory binds the signed request to the chain, factory, creator, nonce, deadline and launch parameters. It checks key registration and possession status and verifies the signature through native precompiles.

Local V5 tests use mocked precompile responses. They establish behavior under those responses, not independent live-chain ML-DSA-87 verification. Live bytecode equivalence and a complete live V5 launch remain unverified.

The V5 registry establishes canonical relationships only within its own factory namespace. It does not disable legacy factories or establish global ticker uniqueness.

## Test evidence

The repository contains Foundry suites for V5 factory, registry, canonical pool, pool and swap behavior, ML-DSA vectors, and V3/V4 behavior. The recorded test result is local evidence at the stated commit, not a CI or live-chain attestation.

## Documentation

- [V5 architecture](docs/ARCHITECTURE.md)
- [Security review](docs/SECURITY-REVIEW.md)
- [Vector sources](docs/VECTOR-SOURCES.md)

## V5 testnet transaction proof

See [V5 transaction proof](docs/V5_TRANSACTION_PROOF.md).
