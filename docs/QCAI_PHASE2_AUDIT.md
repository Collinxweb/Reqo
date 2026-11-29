# QCAI Phase 2 Security Audit

## Scope

- Branch: v5-build
- Reviewed commit: c3e20e5a332a98eb538ecce62180af372d75020b
- Scope: V5 factory, registry, pool, signed swaps, and legacy contract boundaries.
- This is a local source and test review, not an independent audit.

## Build and test evidence

- Local build: exit 0.
- Local tests: 84 passed, 0 failed, 0 skipped across 9 suites.
- Termux compiler: Solidity 0.8.35; repository configuration: 0.8.24.
- Optimizer: 200 runs; via-IR enabled.
- V5 factory runtime: 18,567 bytes; EIP-170 margin: 6,009 bytes.
- PoolV5 runtime: 5,799 bytes; margin: 18,777 bytes.

The compiler mismatch means exact 0.8.24 reproducibility remains unverified.

## Reviewed controls

- V5 launch authorization binds chain, factory, creator, nonce, deadline and launch parameters.
- PQC key status and signature verification gate launches.
- Creator-scoped nonces prevent replay; failed transactions revert nonce changes.
- Registry restricts registration to its factory and enforces ticker uniqueness.
- PoolV5 seeds fixed liquidity and restricts liquidity top-ups to the creator.
- Signed swaps bind intent fields, use nonces and deadlines, enforce slippage and liquidity checks, and support permit-based input.
- Reviewed external-call paths use reentrancy protection and safe token transfers.

## Test evidence and limitations

The suite covers canonical registration, duplicate tickers, replay, expiry, invalid ticker, unproven keys, liquidity rollback, donation isolation, signed buy/sell, slippage, tampered amounts and permit flows.

PQC precompiles are mocked in V5 tests. These tests do not prove live-chain signature verification or complete live launch behavior.

Unverified areas include malformed PQC responses, wrong algorithms or keys, altered authorization payloads, cross-chain and cross-factory replay, foreign-factory registration against the original registry, zero pool/creator registration, failed permit paths, cross-pool replay and arbitrary swap sequences.

## Findings and residual risks

- No new exploitable vulnerability was demonstrated in the reviewed V5 paths.
- Legacy V3/V4 contracts remain independently callable. V5 registry controls do not establish global ticker uniqueness across legacy deployments.
- Historical Diana precompile checks are not equivalent to a verified live V5 launch.
- Live bytecode equivalence, exact compiler reproducibility and independent audit status remain unverified.

## Phase 2 conclusion

Local build and tests passed for the reviewed commit under the Termux toolchain. Phase 2 does not establish complete security or production readiness. Remaining gaps require targeted verification before stronger claims can be made.
