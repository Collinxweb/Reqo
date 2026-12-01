# QCAI stage 2: remediation status

Date: 26 November 2026
Repository: [Reqo GitHub repository](https://github.com/Collinxweb/Reqo)

## Remediation table

| ID | Severity | Fix or mitigation | Evidence | Status |
|---|---|---|---|---|
| F-01 | High | Tokens from MemeFactoryV3 are labelled "Legacy, no PQC check" in the Dashboard, Trade picker and Wallet. | App source [`index.html`](https://github.com/Collinxweb/Reqo/blob/main/index.html), release v4.16.0 onward. Source is the live file; the commit that added it is not recorded here. | Mitigated in the app. Open on-chain: MemeFactoryV3 at 0x65353cD68F5f0E3e6FD3c578f1215E36dA25Ed8f still allows launches without the check. |
| F-02 | Low | Duplicate tickers are allowed. The Reqo AI check warns about existing tickers and names. | App source, Reqo AI check, release v4.14.0 onward. | Open by design. No uniqueness guarantee. |
| F-03 | Informational | Donations to a pool do not change prices. Documented as a known behaviour. | Pool source, [`src/ReqoV3.sol`](https://github.com/Collinxweb/Reqo/blob/main/src/ReqoV3.sol). | Documented. No code change planned. |

## Historical scope at the original V4 review

At the time of this review, PQC authorization applied to launches through MemeFactoryV4 only. The deployed MemeFactoryV3 remained capable of creating tokens without that authorization check. This is the historical V4 finding scope; see the V5 scope update below for the current launch path.

## Open items

1. F-01 remains open on-chain for V3. V5 adds a new PQC-gated launch path but does not retire or disable the separately deployed V3 factory. Full on-chain remediation still requires retiring or disabling the unprotected V3 launch path.
2. Confirm that the deployed bytecode of MemeFactoryV4 matches [`src/ReqoV4.sol`](https://github.com/Collinxweb/Reqo/blob/main/src/ReqoV4.sol). Not verified.
3. Precompile behaviour beyond the recorded checks is an assumption.
4. Stage 2 review by QCAI is pending.

## Original V4 verdict (26 November 2026)

No finding allows funds to be taken from the factory or the pools. The launch gate described in this original review applied to MemeFactoryV4 only. This verdict records the historical V4 review scope; the V5 scope update below describes the current launch path.

## V5 scope update (1 December 2026)

Reqo V5 is the current PQC-gated launch path on Diana testnet (chain ID 9800).

- Factory: `0x3e5a6f7461765528bd51a0901666db0179eff869`.
- The V5 factory checks the caller's registered ML-DSA-87 key (algorithm ID 1), proof-of-possession, exact request signature, deadline and creator nonce using the Diana native precompiles.
- V5 creates `PoolV5` pools and registers tokens in its own `ReqoV5Registry`.
- The V5 gate does not disable the separately deployed V3 or V4 factories. V3 remains callable without the V5 PQC check; do not describe authorization as global.
- Global ticker uniqueness across factory versions is not established.
- The V5 transaction hashes in `docs/V5_TRANSACTION_PROOF.md` are developer-supplied evidence. Receipts and deployed-bytecode equivalence have not been independently verified in this update.
- QCAI stage 2 external review remains pending; no audit approval is claimed.
