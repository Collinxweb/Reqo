# Reqo

**Problem:** memecoin launches on public chains can be created by anyone, with no proof that the creator controls the key they claim.

**Solution:** Reqo launches tokens through a factory that only accepts a request signed by the creator's registered post-quantum (ML-DSA-87) key, verified on-chain by QoreChain's native precompile.

> **Testnet only.** Reqo runs on QoreChain testnet "Diana". No real funds are used.

| | |
|---|---|
| Live app | https://reqo-seven.vercel.app |
| Network | QoreChain testnet "qorechain-diana" |
| Chain ID | 9800 (0x2648) |
| RPC | https://evm-testnet.qore.host |

## Scope

PQC authorization applies to launches through MemeFactoryV5. The deployed MemeFactoryV3 and MemeFactoryV4 remain separate legacy factories; V3 does not enforce the V5 authorization check.

Reqo does not claim that the whole launch ecosystem is post-quantum gated. Legacy tokens are labelled in the app.

## Why QoreChain

- **Native PQC precompiles.** The launch gate calls `pqcVerify` (ML-DSA-87) and `pqcKeyStatus` (registered key and possession proof) at QoreChain's built-in addresses.
- **QoreX wallet.** The creator signs the request with the account's ML-DSA-87 key through QoreX. MetaMask cannot produce this signature, so launches are disabled there.
- **V5 authorization flow.** The signed message is built on-chain from the request fields, so the signer approves exactly what is created.

## Recorded Diana results (user-supplied, 26 November 2026, not reproduced by the agent)

- `pqcKeyStatus` for an unregistered account returns `false, 0, 0x, false`.
- `pqcVerify` returns `true` for QoreChain's official ML-DSA-87 vector 0, and `false` for the same message with its last byte changed.
- One `pqcVerify` call estimates at 311,540 gas.

## Live example: first V4 launch

- Token: `0xb23E095B1EA613048B257247D6A6BDf1583CED3D`
- Pool: `0x9cfcC62597078cD284F6adc32D0A221fa74BB86B`
- Approve transaction: `0x91656b25d3243483823980bda59bbaaaec3f47907895d416b12f27303e69042b`
- Create transaction: `0x1b009044057f5ae3359ec2230614a3f03199c93b2b977b2d6d2984bb261ef928`
- Explorer links: UNVERIFIED. Confirm each link opens before publishing.

## User journey

1. Connect QoreX on Diana.
2. Review a launch. Sign and create is enabled only in QoreX. MetaMask cannot sign with the PQC key, so the review explains why.
3. QoreX signs the request. The approve and create transactions are confirmed in the wallet.
4. The token appears on the Dashboard with the PQC launch label. Legacy V3 tokens show "Legacy, no PQC check".
5. Buy or sell through the pool. Balances update after the trade confirms.

Demo video: UNVERIFIED. Add the link once recorded. The simulated walkthrough is not evidence of on-chain behaviour.

## Architecture

The current frontend launches through MemeFactoryV5 using QoreX.
V5 checks the creator's registered, possession-proven ML-DSA-87 key
and verifies the signed request through QoreChain precompiles.

V5 creates a MemeTokenV3 and PoolV5, seeds liquidity, and registers
the ticker in its factory-owned ReqoV5Registry. V5 trading is enabled
in the frontend. V3 and V4 remain separate deployed legacy factories.

Browser → QoreX → signed request → MemeFactoryV5
MemeFactoryV5 → pqcKeyStatus / pqcVerify
MemeFactoryV5 → MemeTokenV3 + PoolV5 + ReqoV5Registry

The V5 authorization gate does not protect V3 or V4 factories.

## Contracts

| Contract | Address | Status |
|---|---|---|
| WQOR | `0xF78c2cC7dc1B9ae52403868dD2097732Abfca665` | Diana; UNVERIFIED |
| MemeFactoryV5 | `0x3e5a6f7461765528bd51a0901666db0179eff869` | Configured frontend address; bytecode UNVERIFIED |
| MemeFactoryV4 | `0xcD9eAC95a40FC237a634BB792bE44e899B9D0F57` | Legacy; UNVERIFIED |
| MemeFactoryV3 | `0x65353cD68F5f0E3e6FD3c578f1215E36dA25Ed8f` | Legacy; UNVERIFIED |

The V5 registry is created by the factory constructor. Its deployed
address and source-to-bytecode equivalence remain UNVERIFIED.

## Security model

- Signed fields: domain tag, chain ID, factory address, creator,
  nonce, deadline, name, symbol, supply and description hash.
- Nonces are scoped to the creator; expired requests revert.
- V5 requires a registered, possession-proven algorithm-1 key
  matching the submitted public key.
- Precompile call failures or malformed results revert.
- V5 enforces unique uppercase alphanumeric tickers in its registry.
- V3 and V4 remain separate legacy authorization surfaces.
- Precompile correctness and deployed bytecode equivalence remain
  trust assumptions, not independently verified.

## Test evidence

| Suite | Count | Source | Commit |
|---|---|---|---|
| ReqoV4Test | 14 of 14 passed | User-supplied terminal output | be508c8 |
| MlDsaVectorsTest | 4 of 4 passed | User-supplied terminal output | 06ddae5 or later |
| Test declarations | 14 and 4 | Static count in the files | main |

The agent did not run these tests. Reproduce with `forge test` (see Local setup).

## Known limitations

- Legacy V3/V4 factories remain callable independently of V5.
- V5 registry uniqueness applies to V5, not legacy factories.
- V5 test files exist, but their passing status is UNVERIFIED.
- The recorded V4 launch is historical evidence, not V5 evidence.
- The QCAI stage 1 document is a source review, not an independent
  completed audit. Stage 2 remains pending.

## Local setup

```bash
git clone https://github.com/Collinxweb/Reqo && cd Reqo
forge install foundry-rs/forge-std OpenZeppelin/openzeppelin-contracts@v5.0.2 --no-commit
forge test
```

Environment variable names only; never commit values: `RPC_URL`, `PRIVATE_KEY` (deployment only).

## Documents

- [QCAI stage 1 audit](docs/QCAI-stage1.md)
- [QCAI stage 2 remediation status](docs/QCAI-stage2.md)
- [Chapter close](docs/CHAPTER-CLOSE.md)
- [Progress log](docs/PROGRESS.md)
