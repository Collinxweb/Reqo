# Reqo: Project Progress Log

Living document. Each release, decision, and verified fact is recorded here. Newest entries go at the top of the Changelog.

Status key: **[verified]** confirmed on chain or by a passing test. **[unverified]** assumed or read from docs, not tested. **[open]** unresolved.

---

## Current release status — Reqo V5 (1 December 2026)

Reqo V5 is the current PQC-gated launch path on QoreChain Diana testnet (EVM chain ID 9800).

- V5 factory: `0x3e5a6f7461765528bd51a0901666db0179eff869`.
- V5 factory creates its own `ReqoV5Registry` and deploys `PoolV5` pools.
- Launch authorization checks the caller's registered ML-DSA-87 key, possession proof, algorithm ID 1, request deadline, creator nonce, and signature over the exact request using Diana's native PQC precompiles.
- V5 contract sources declare `TokenCreated` on the factory, `LiquidityToppedUp` on `PoolV5`, and `Swapped` on the inherited `PoolV3` implementation. These declarations establish the available event sources, not successful live-feed indexing or decoding. V3 and V4 activity is outside the V5 activity scope.
- Legacy V3 and V4 deployments remain callable. V5 authorization is not a global chain-wide launch restriction.
- User-supplied test/deployment evidence is documented separately; transaction receipts and deployed-bytecode equivalence are not independently attested by this update.
- The sample walkthrough is simulated and does not submit transactions.

## 1. Summary

Reqo is a memecoin launchpad on QoreChain testnet (Diana). Users create tokens from a web page, and the factory records each token and its creator.

- **v1** (Solidity, deployed): only the account holding an open EVM window can create tokens.
- **v2** (Solidity, deployed and tested): users sign a creation request off chain, and a relayer submits it. The signer is recorded as creator, so users need no window. Supply uses 18 decimals.
- **v2.1.0** (frontend and API): when the relayer window is closed, signed requests are queued and submitted automatically once it opens. The page shows the planned opening time and displays tickers with a `$` prefix.
- **v2.2.0** (API and frontend): token images. The image is uploaded to Vercel Blob, and its link is stored inside the on-chain description as `img:<url>`.
- **v2.3.1** (frontend fix): the image is read as soon as it is chosen and cached, so a file the browser has released no longer fails the launch. The exact browser read error is shown on the page.
- **v3 swap path** (contracts, verified on Diana): a trader signs a permit and a swap intent off chain, the owner relayer submits `swap`, and the trader receives tokens at or above the signed minimum. Replay, expired intents, and intents signed by another key are rejected.
- **v3 launch path** (contracts, live on Diana): WQOR, MemeTokenV3, PoolV3 and MemeFactoryV3 are deployed. A launch creates a token whose full supply and a 10 WQOR seed sit in a constant-product pool. Quote math and seeding are verified on chain.
- **v2.3.0** (frontend): Nearly-style mobile layout with Board, Launch, and More tabs, the Reqo logo, and coming-soon placeholders for features not yet built.

A real wallet with no window of its own has created a token through the v2 relayer (see section 5). Queued submission is built but not yet tested.

## 2. Links and Endpoints

| Item | Value |
|---|---|
| Live page | https://reqo-seven.vercel.app |
| GitHub repo | [Reqo GitHub repository](https://github.com/Collinxweb/Reqo) |
| Vercel project | https://vercel.com/collinxweb1/reqo |
| Local repo | ~/Reqo |
| Local deploy folder | ~/deploy (ABI, bytecode, deploy and test scripts) |
| Relayer submit | POST /api/relay |
| Image upload | POST /api/upload (PNG, JPEG, WebP, up to 1 MB, 10 per hour per IP) |
| Status | GET /api/status, GET /api/status?id=... |
| Scheduler | GET /api/process (requires x-cron-secret header) |
| Queue storage | Upstash Redis, database `reqo-queue`, Free plan, connected to reqo |

## 3. Network (QoreChain Diana testnet)

| Item | Value | Status |
|---|---|---|
| Cosmos chain ID | qorechain-diana | [verified] from node_info |
| EVM chain ID | 9800 (0x2648) | [verified] from eth_chainId |
| Native token | QOR (base denom uqor, 6 decimals) | [verified] balances in uqor |
| EVM RPC | https://evm-testnet.qore.host | [verified] |
| REST API | https://api-testnet.qore.host | [verified] |
| CosmWasm | Live, codes deployed, all with instantiate permission "Nobody" | [verified] |
| Faucet | Accepts qor1... addresses only | [verified] |

The SDK defaults point to localhost. The public URLs above are the ones used.

## 4. Accounts (public addresses only)

| Role | EVM address | Native address | Notes |
|---|---|---|---|
| Owner / relayer / deployer | 0xC37C97Fd878DF9Ce4C5a6a2dA9D33C8Ed6700a1B | qor1cd7f0lv83huuunz6dgk6n5eu3mt8qzsmm35g8j | Same account, verified by matching balances. Pays gas for deploys and relayed creation. Holds about 188.8 QOR and test fETH, fUSD, fBTC. Hard-coded as the relayer in lib/common.js. |
| Test user (signer) | 0xcd6B3150cc915b612f8aDe5bb7C23C59FA4F786b | not applicable | Throwaway wallet generated by test-v2.js. Never funded. |
| Wallet signer (real) | 0xE11C28f65177481A7CFE165E214c32482B10191D | qor1uywz3aj3wayp5l87ze0zznpjfq43qxgam8ysyt | Real wallet with no window. Created Coweb (CWB) through the relayer. |
| Test attacker (signer) | Generated per run | not applicable | Throwaway wallet for the wrong-signer test. |

**Open:** Whether the relayer moves to a dedicated testnet account, separate from the owner account. See D11 and Q9.

**Secrets policy:** Private keys, seed phrases, and API tokens are never stored in chat, the repo, or any file. Keys are entered at a hidden prompt on the local device and cleared from the shell after each run. Environment secrets (OWNER_PK, CRON_SECRET, KV tokens) live only in Vercel environment variables.

## 5. Contracts

### v2 MemeFactoryV2 (Solidity, EVM)

| Item | Value | Status |
|---|---|---|
| Factory address | 0xbEe5D528b86fDe7bd68a1330B4A76E838390d356 | [verified] deployed to diana |
| Deploy tx | 0x5e21607702eade727bfc5867a3cf1ac248068716d97987c0f1ce7c835e857c41 | [verified] |
| Compiler and libraries | Remix 0.8.34, OpenZeppelin v5 (ERC20, EIP712, ECDSA) | [verified] compiled in Remix |
| Test token (owner relayed) | 0x07198cf8129d58d7D73eF9336dA3AA288C6fF959 | [verified] "Relay Cat" RCAT, creator = test user |
| Test token create tx | 0xab17a0dd041a7508ac81a96f76652a295cc0e1b13cc3e02ad117abb2fe1e5a29 | [verified] |
| Test token (real wallet) | 0x93EeE4b5e6D7115e3F86761Faf748ACE552ece76 | [verified] "Coweb" CWB, 1000000 whole tokens, creator = wallet signer |
| Decimals | 18 | [verified] |

**Functions:**
- `createToken(name, symbol, supply, description)`: direct path. Sender is creator and needs the sender's own window.
- `createTokenFor(CreateRequest r, bytes signature)`: relayed path. The signer must equal `r.creator`.
- `digest(CreateRequest r)`: returns the EIP-712 digest.
- `tokenCount()`, `tokens(i)`, `creatorOf(token)`, `nonceUsed(creator, nonce)`.
- Constants: `DECIMALS` 1e18, `MAX_WHOLE_SUPPLY` 1e12, `MAX_DESCRIPTION` 280, `CREATE_TYPEHASH`.
- EIP-712 domain: name "Reqo MemeFactory", version "2", chainId 9800, verifyingContract = factory address.

**Checks in code:** name 1 to 32 bytes, symbol 1 to 10 bytes, supply greater than 0 and at most 1e12 whole tokens, description at most 280 bytes, deadline not passed, nonce not used, signer equals creator.

### v3 (Diana, live)

| Item | Value | Status |
|---|---|---|
| WQOR (wrapped QOR) | 0xF78c2cC7dc1B9ae52403868dD2097732Abfca665 | [verified] deployed; deposit and balanceOf confirmed in a Remix run before the chain deploy |
| WQOR deploy tx | 0x1b1634c055c8f52e6722ee002b0c5d42a6f06148e7e99eaf5289a43fa287c06b | [verified] |
| MemeFactoryV3 | 0x65353cD68F5f0E3e6FD3c578f1215E36dA25Ed8f | [verified] deployed with the WQOR address above |
| MemeFactoryV3 deploy tx | 0x82400ae4089f2c467c43de9a35b23fef88f466bb948b7d99ab8305d6814b133f | [verified] |
| Launch test token (v3) | 0xa2FAD0D37996529f758fEc6fe295c5e961d6fD00 | [verified] 1000 tokens, created by the owner account |
| Launch pool (v3) | 0x97247263A1Ed75005d2a927DfC5e7002266c80E7 | [verified] seeded = true, tokenReserve = 1000, wqorReserve = 10 |
| Signed swap test | 8 of 8 checks passed (see section 5, swap test) | [verified] trader holds 1 WQOR, receives 90.661089388 tokens, pool reserve drops by the same amount, replay, expired and wrong-signer intents rejected |
| Quote check | buy 1 WQOR returns 90.661089388 tokens | [verified] matches the independent constant-product calculation with the 0.3% fee |

**Known limits (v3):**
- The 0.3% swap fee stays in the pool. Nobody can withdraw liquidity.
- The 10 WQOR seed is paid by the sender of each launch. For relayed launches, that is the relayer.
- Trade needs WQOR in the trader's wallet. The test funds the throwaway trader from the owner account. Public traders have no WQOR source yet (see Q11).
- Not audited.

**Known limits (v2):**
- Anyone with gas can submit a valid signed request. The relayer pays gas and the signer owns the token.
- No creator fee, launch parameters, trading, or liquidity.
- Not audited.

### v1 MemeFactory (Solidity, EVM)

| Item | Value | Status |
|---|---|---|
| Factory address | 0x6944168F50aCCBB602c519a0f85B17610E06594b | [verified] has code |
| Deploy tx | 0x276e020837f449e0036110fbed515602b422da48fb81195a6671fa1bc2fc5323 | [verified] |
| Test token (v1) | 0x4a27Dc2dBCdBb0Ec44a472403b46F9558290d9c1 | [verified] "Test Cat" TCAT, 1000 raw |

**Known limits (v1, superseded):** trusts `msg.sender` as creator, supply has no decimals, cannot be used for relayed creation. Kept as a record. The frontend no longer uses it.

## 6. Relayer Architecture (v2.1.0)

| File | Role |
|---|---|
| lib/common.js | Shared config, EIP-712 domain and types, request validation, window check, queue storage helpers |
| api/relay.js | Accepts signed requests. Verifies signature, deadline, nonce. Submits now if the window is live; otherwise queues (202). Rate limit 5 per hour per address (in memory). |
| api/status.js | Window state, planned opening time, queue size. With `?id=`, the status of one request. |
| api/process.js | Scheduler. Requires `x-cron-secret`. Submits up to 5 queued requests per run, only while the window is live. Optional `?opensAt=` stores the planned opening time in KV. |
| index.html | Frontend. Signs requests, shows window banner, polls queued requests every 30 seconds, displays `$TICKER`. |

**Queue storage keys (Upstash):**
- `req:<id>`: JSON record with status (queued, submitted, expired, error), request, signature, txHash, error, deadline. Expires one day after the request deadline.
- `queue`: set of queued request IDs. The ID is the keccak hash of the signature.
- `config:opensAt`: planned opening time in ISO format, set through `/api/process?opensAt=`.

**Environment variables (Vercel, Production):**

| Name | Source | Status |
|---|---|---|
| KV_REST_API_URL | Added automatically by Upstash connection | [verified] database connected to reqo |
| KV_REST_API_TOKEN | Added automatically by Upstash connection | [unverified] confirm presence |
| OWNER_PK | Relayer private key | [verified] set earlier |
| CRON_SECRET | Generated locally, 32 random bytes | [open] to be added |
| WINDOW_OPENS_AT | Optional fallback | Not used when config:opensAt is set |
| BLOB_READ_WRITE_TOKEN | Added when a Vercel Blob store is connected to reqo | [open] store creation and redeploy pending |

**Status and build checks:** all four server files and the page script pass syntax checks. Live behaviour is not yet tested.

## 7. EVM Authorization Window (verified behaviour)

- A window is per account. It only permits transactions from that account.
- Opened from the Dashboard or QoreX, on an Ethereum (coin type 60) account. A standard qor1 (coin type 118) account cannot sign for its EVM address.
- Requires a registered ML-DSA-87 key. Registration and open/close use the PQ key. Transactions inside the window are signed by the normal EVM key.
- Query: `GET https://api-testnet.qore.host/qorechain/pqc/v1/evm_window/<qor1 address>`. Fields checked: `live`, `remaining_blocks`, `remaining_txs`.
- Limits observed: `blocks` up to 17,280 (about 6 hours on testnet), `max_txs` up to 1,000, `max_value` in uqor (counts value plus max fee). `native_only` false allows contract creation.
- Windows used for contract creation must not set `allowed-targets`.
- Windows expire on their own. There is no permanent window.
- **Verified:** a relayed `createTokenFor` succeeded using the owner's window, with a signer that has no window and no funds.
- **Verified:** a real wallet with no window created a token through the relayer while the owner window was live.

**Operating model (decided, D10):** the window is opened manually in QoreX at the planned time. The ML-DSA-87 key is never stored on Vercel.

## 8. Decisions

| # | Decision | Reason | Status |
|---|---|---|---|
| D1 | Use the Solidity/EVM route | Tested on Remix VM and deployed on diana. | Accepted |
| D2 | Relayer with EIP-712 signed creation (v2) | Lets any EVM wallet create tokens without its own window. | **Implemented and tested** (v2.0.0) |
| D3 | Keep native CosmWasm as research only | Needs a Rust rewrite, and native signing is unverified. | Research |
| D4 | No always-open window | Windows are time-limited by design. | Accepted |
| D5 | Each release is one file with a unique name, plus a version on the page | Avoids collisions like the Epoch index.html incident. | Accepted |
| D6 | Decimals scaling in the factory (v2) | Wallets show correct balances. | **Implemented and tested** (v2.0.0) |
| D7 | Tests use throwaway unfunded signers; only the owner sends transactions | Shows a signer needs no gas or window, without risking funds. | Accepted |
| D8 | Queue signed requests while the window is closed; submit when it opens | Users are not asked to sign again, and judges see pending status instead of errors. | **Implemented** (v2.1.0), not yet tested live |
| D9 | External cron service calls `/api/process` every minute, protected by `CRON_SECRET` | Vercel's free cron runs once a day. | Accepted, setup pending |
| D10 | The window is opened manually in QoreX at the planned time; the ML-DSA-87 key is never stored on Vercel | Keeps the most sensitive key off a hosted service. Manual opening takes minutes, which suits scheduled sessions. | Accepted |
| D11 | Use a dedicated testnet relayer account, separate from the owner account | Limits exposure of the main account if the Vercel environment is compromised. | **Open**, awaiting decision |
| D12 | Show tickers as `$SYMBOL` in the page; store the plain symbol on chain | No contract change needed. Existing tokens are unaffected. | **Implemented** (v2.1.0) |
| D13 | Store the planned opening time in KV, set through `/api/process?opensAt=` | Changing the schedule needs no redeploy. | **Implemented** (v2.1.0) |
| D14 | Token images stored in Vercel Blob, with the link inside the on-chain description as `img:<url>` | No contract change or redeploy. The link is verifiable on chain. Costs description bytes (280 total). | **Implemented** (v2.2.0), not yet tested live |
| D16 | Relayer windows are scheduled for 01:00 and 13:00 UTC, five hours each | Gives testers and judges predictable test slots in both UTC halves of the day. | **Implemented** (v2.4.0) |
| D17 | Window opening stays manual in QoreX until a server-side signing route is verified | The ML-DSA-87 key is not stored on Vercel (D10). Opening is a signed on-chain action that has not been verified from a server. | Accepted for judging sessions |
| D18 | Launch seeds the pool with the full token supply and a fixed 10 WQOR, with no creator allocation and no liquidity withdrawal | Removes the rug path: the creator cannot take tokens or liquidity. | **Implemented and verified** (v3 launch on Diana) |
| D27 | Transaction hashes are shown as links; no manual verify step | Users should not copy hashes. | **Implemented** (v2.11.0) |
| D29 | Swaps are blocked client-side when the amount exceeds the balance, and the message names the token and balance | The pool reverts with an unreadable custom error otherwise. | **Implemented** (v2.12.0), pending live test |
| D41 | Activity records what Reqo itself did, stored per wallet on the device; chain-wide history is a later step | Fastest reliable record; chain reads need the event scan and a cache. | **Decided** (v4.10.0) |
| D40 | Reqo connects through a wallet the user picks (EIP-6963), not whichever wallet injects first | QoreX provides an EIP-1193 provider; picking it makes the connected account the QoreX account. | **Decided** (v4.9.0) |
| D39 | Users trade in QOR; the page wraps and unwraps WQOR around the swap | Keeps the tested pool contracts unchanged. A single-transaction QOR router is a new contract, which would need its own tests and audit before submission. | **Decided** (v4.8.0); router deferred |
| D38 | `PoolV3.swap` accepts any caller, so the trader submits their own signed swap. Evidence: in the 8/8 Diana test the owner account submitted a swap signed by a different trader. | No relayer needed for trading. | **Verified by test** |
| D37 | Relayer removed. Every launch, trade, and send is signed and submitted by the user. | Relayer widened the risk and did not fit the Post-Quantum dApp requirements. | **Decided** (v4.5.0) |
| D36 | Account linking is address-based: the wallet's 0x address maps to its qor1 account and reads registration and window status. Direct sends are gated on an open window. | Team decision, option 1. QoreChain: a window cannot be opened by a website. | **Decided** (v2.17.0); condition below unconfirmed |
| D35 | Onboarding leads with QoreX registration, then the relayer path below it | Team decision: registration is the priority, the relayer is the fallback. | **Decided** (v2.16.0) |
| D33 | Two registration paths: QoreX for QoreX-derived accounts, native CLI/SDK for developers | QoreChain: QoreX registers only QoreX-derived accounts, so MetaMask-only accounts need the native path. | **Decided** (v2.15.5) |
| D34 | Direct sends from MetaMask are shown as requiring a registered key and an open window | QoreChain: the EVM lane rejects unregistered keys. | **Decided**, enforced by the chain |
| D32 | Registration of ML-DSA-87 keys on chain goes through QoreX, which signs the registration with the account key | Chosen by the team. Not built yet; waiting on QoreChain's confirmation of the path. | **Decided**, Phase 2 pending |
| D31 | Wallet history reads token Transfer events and launch events from the chain; native QOR is not in history until its transfer source is confirmed | Native QOR moves without event logs. | **Implemented** (v2.14.0), native history open |
| D30 | Explorer links use the EVM hash directly: `https://dashboard.qorechain.io/explorer/tx/<0x hash>`, with the explorer set to Testnet | Confirmed by QoreChain. Removes the Cosmos lookup. | **Implemented** (v2.13.0) |
| D28 | The explorer keys transactions by the Cosmos hash, so EVM hashes are mapped to it through the chain REST API before linking | The EVM hash alone opens 'Transaction Not Found'. | **Implemented**, mapping unverified on QoreChain; falls back to the plain hash |
| D26 | Dark theme is the default; light theme is one tap away and remembered on the device | Matches the approved design while keeping the light option. | **Implemented** (v2.10.0) |
| D25 | Launches use the v3 factory only; v2 tokens stay as records and cannot be traded | Only v3 tokens have pools. | **Implemented** (v2.9.0) |
| D24 | Explorer links use `https://dashboard.qorechain.io/explorer/tx/` with the hash in uppercase and without `0x` | Matches the explorer's own transaction URL format. | **Implemented** (v2.8.1) |
| D23 | Trades are verified from the chain by the browser, reading the RPC directly and decoding the pool's `Swapped` event | A transaction hash can be checked without trusting our server. | **Implemented** (v2.8.0), pending live test |
| D22 | Public traders receive a 5 WQOR allowance from the relayer account, capped at 5 WQOR per address | Traders can trade without a window or gas. Cap limits how much relayer WQOR one address can take. | **Implemented** (v2.7.0), pending live test |
| D21 | Swaps are signed off chain and relayed; the pool checks the intent's minimum output, deadline, nonce, and signer | Traders need no window and no gas. The owner relayer cannot change amount or minimum. | **Implemented and verified** (v3 swap test on Diana, 8/8) |
| D20 | A finished launch dims the Launch button and returns to the Board; a failed or expired queued launch re-enables it | Prevents duplicate launches and shows the result in the token list. | **Implemented** (v2.3.2) |
| D19 | Image bytes are read when the file is chosen, not at submit time | Prevents the browser from releasing the file before launch and failing with a read error. | **Implemented** (v2.3.1) |
| D15 | Board and Launch as the main UI, in a mobile layout. Features not built show as coming soon. | Judges see only live features. Roadmap items stay visible without implying they work. | **Implemented** (v2.3.0) |

## 9. Open Questions

| # | Question | Resolution path |
|---|---|---|
| Q1 | Does a relayed `createToken` work when the user has no window? | **Resolved: yes**, with a throwaway signer and with a real wallet. |
| Q2 | Can the relayer window be renewed automatically? | Partly addressed by D10. Automatic renewal still needs QoreChain docs or Discord confirmation. |
| Q3 | How does the native QoreChain wallet sign, and does it need a window? | Test with a second account. |
| Q4 | Can the Dashboard open windows for accounts other than the owner's? | Test with a second account. |
| Q5 | Is there a sponsored or reusable window option for apps? | Ask QoreChain on Discord. |
| Q6 | Does Brave's wallet connect to the Diana account that holds the window? | **Resolved for signing:** the real wallet signed through Brave's wallet. |
| Q7 | What rate limits and gas budget should the relayer enforce? | Measure gas per creation from receipts, then set `max_value` for each session. |
| Q8 | Can a signed request be replayed on another chain or factory? | Domain includes chainId and verifyingContract, so no. Confirm with a second factory deploy. |
| Q13 | Can a window be opened from a server-side function with an ML-DSA-87 signature? | Unverified. Needed for automatic opening. Check the SDK signing path and whether it runs in Node. |
| Q9 | Which account should be the relayer for judging sessions? | Decision pending (D11). Requires a new qor1 address, a faucet top-up, and its own window if changed. |
| Q11 | How do public traders get WQOR for a trade? | **Resolved: relayer-funded allowance** (D22). Earlier options: the relayer wraps a capped amount per address, or traders wrap their own QOR (needs their own window). | Closed |
| Q11-old | How do public traders get WQOR for a trade? | Options: the relayer wraps a capped amount per address and sends it, or traders wrap their own QOR (needs their own window). | Decision needed before the Trade view ships |
| Q10 | Where should token images be stored? | **Resolved: Vercel Blob** (D14). Requires a Blob store connected to reqo. |
| Q11 | Does the Vercel KV environment variable set appear after the Upstash connection? | Check at `https://vercel.com/collinxweb1/reqo/settings/environment-variables`. |
| Q12 | Is the billing address warning on the Vercel account blocking any features? | Shown on the Vercel dashboard. Free plan use is unaffected so far. |

## 10. Changelog

Newest first.

| Version | Date | Commit | Change |
|---|---|---|---|
| v4.15.1 | 2026-11-25 | (pending) | v4 tests: 14 of 14 pass against the documented `pqcKeyStatus` ABI ([`test/ReqoV4.t.sol`](https://github.com/Collinxweb/Reqo/blob/main/test/ReqoV4.t.sol)). The earlier 13-test pass used the placeholder interface and does not count. Mock precompiles only; live checks are the `cast` results recorded below. Local precompile fork tests removed from the repo: a local fork cannot run QoreChain's built-in precompiles. |
| v4.15.0 | 2026-11-25 | (pending) | Launch gate v4 ([`src/ReqoV4.sol`](https://github.com/Collinxweb/Reqo/blob/main/src/ReqoV4.sol)): pqcVerify at 0x…0A01, key status from pqcKeyStatus at 0x…0A02 (registered, algorithmId 1, possessionProven, and the submitted key must equal the registered key), fail-closed staticcall, ASCII names and A-Z/0-9 tickers, relayed path removed. Tests: [`test/ReqoV4.t.sol`](https://github.com/Collinxweb/Reqo/blob/main/test/ReqoV4.t.sol) (14 mock tests, all passing against the documented ABI). Diana checks with cast: unregistered pqcKeyStatus returns false/0/0x/false; official vector 0 verifies true; tampered message returns false; one pqcVerify call estimates at 311,540 gas. |
| v4.14.0 | 2026-11-24 | (pending) | Reqo AI check, step 2. Reqo AI turns an idea into a draft and never generates images. The check runs on the draft and in the review: name and ticker format, supply, the 280-byte limit including the image link, ticker and name clashes against Reqo tokens, and picture status. Without a picture the check warns that the token launches without one, and signing needs an explicit no-picture confirmation. Agent v3.2 forbids offering to create pictures. |
| v4.13.0 | 2026-11-23 | (pending) | QoreX confirmations applied: EIP-6963 discovery (`isQoreX`, rdns `network.qore.qorex`); network switch returns null on testnet, 4100 on mainnet, 4902 for an unknown chain; qor1 read from `window.qorex.native.getKey("qorechain-diana")`; the window endpoint takes qor1 only; QoreX opens a one-transaction window inside each approval, so the window pre-check is skipped for QoreX and kept for MetaMask; registration status read from `/api/account`; api-testnet sends no CORS headers, so the browser reads chain data only through server proxies. |
| v4.12.2 | 2026-11-23 | (pending) | Fixed an unclosed Launch `div` that nested every later section and blanked the page. |
| v4.12.1 | 2026-11-23 | (pending) | Fixed `poolC is not defined` in the trade checks; a refused QoreX network switch no longer stops connect, and the trade still checks the chain before sending. |
| v4.12.0 | 2026-11-23 | (pending) | Trade signature checks: the local trade hash is compared with the pool's `hashIntent`, the signer is recovered and compared with the trader, and the pool's on-chain domain is compared with the signed one. Each failure names its cause. |
| v4.11.0 | 2026-11-22 | (pending) | Reqo AI: one prompt produces a full coin (name, ticker, supply, description) via the agent's meme-idea rule; suggestion chips send immediately; a buy or sell request, given a ticker or 0x address and an amount, opens Trade prefilled after the app checks the token exists in the factory, and the user still confirms the wallet prompt. Images: the chat model cannot see images (no vision model on the key), so the agent is told an image is attached and the app confirms it will be the token image. Agent model: `openai/gpt-oss-120b` (GROQ_MODEL). |
| v4.10.2 | 2026-11-22 | (pending) | Network switch: if the wallet refuses or fails to switch to Diana, the page adds the network and switches again, then checks that the wallet is on chain 9800. Errors name the step. Reqo AI still returns 404 until `api/agent.js` is pushed to the repo. |
| v4.10.1 | 2026-11-22 | (pending) | Connect reports the step that failed (asking for access, switching to Diana, reading the account) and the wallet's own error, instead of 'Connection was not approved' for every failure. Reqo AI shows HTTP 404 because `api/agent.js` is not in the repo; the file is `reqo-v3.0-api-agent.js`. |
| v4.10.0 | 2026-11-22 | (pending) | Reqo AI wired to `/api/agent` (Groq, server-side key): chat history sent each turn, reply shown, image uploaded through `/api/upload` and used as the token image, and a returned draft fills the Launch form with a button to open the review. The agent never signs. Activity wired: launches, trades, and sends made in Reqo are recorded per wallet on this device, with All, Sent, Trades and Launches filters. Chain-wide history from other devices is not yet read. |
| v4.9.0 | 2026-11-22 | (pending) | Wallet picker: wallets are discovered with EIP-6963, so QoreX and MetaMask appear as separate choices when both are installed. The choice is remembered. Every wallet call goes through the chosen provider. Source confirmed: QoreX Chrome Web Store listing (v0.4.3, QoreChain Team): on connect, a dApp sees the user's public qor1 address after approval. Mises browser support for Chrome Web Store extensions on Android is unverified. |
| v4.8.0 | 2026-11-22 | (pending) | Trade uses native QOR as the base currency. Pools stay on WQOR (no contract change). Buying wraps only the shortfall into WQOR first (one wallet confirmation). Selling swaps into WQOR, then converts the proceeds back to QOR (one more confirmation). Balances, labels, and MAX use QOR and keep 0.2 QOR for gas. Quotes and minimums are unchanged, since 1 WQOR = 1 QOR. |
| v4.7.5 | 2026-11-22 | (pending) | Root cause of 'no open window' with an open QoreX window: the browser calls the chain REST API directly, and that call is blocked by CORS, so the page could not read the window. The readiness check caught that error and reported 'no open window'. Fix: window lookup moved to `api/window.js`, a server function that returns the window status (no keys, input validated as qor1). Launch, Trade, and Send now show the real error instead of 'closed'. |
| v4.7.4 | 2026-11-22 | (pending) | Window checks show the `qor1` account they are checking (Launch readiness, Trade, Send), so a QoreX window on a different account can be found. Diagnosis for 'window closed' with an open window: the connected address does not match the QoreX account (Q3 unresolved). |
| v4.7.3 | 2026-11-22 | (pending) | Build badge removed from the header. Every token shows an avatar: its image when its description has an `img:` link, otherwise a colored letter tile, in Dashboard, Trade, and Wallet. Image link match accepts http and https. Note: the Claude preview blocks network requests from pages (its frame copies request headers, which cannot be cloned). Test the app only on reqo-seven.vercel.app. |
| v4.7.2 | 2026-11-22 | (pending) | Fix: tab switching calls `history.replaceState`, which sandboxed previews (for example a chat preview iframe) block. That threw and stopped the page script before the Dashboard loaded. The call is now guarded; the tab still switches. Tested with history changes blocked. |
| v4.7.1 | 2026-11-22 | (pending) | Fix: a wallet provider wrapped by Brave threw when its `on` property was read, which stopped the page script before the Dashboard refresh handler was attached. Provider listeners are now guarded. Tested against a Brave-style provider: no script error, Refresh attached. |
| v4.7.0 | 2026-11-21 | (pending) | Dashboard wired: live token list from the factory (newest first) with logos from the description image link, supply, creator, pool size; tap opens the token in Trade; your launch shows as In progress while signing. Trade pool card shows the token logo. Trade and Wallet load tokens in parallel. Page shows a build badge that reads 'loading' until the script finishes, and an error banner for script errors. Placeholder handlers now say 'reload' instead of 'wired in the next step'. |
| v4.6.0 | 2026-11-21 | (pending) | Trade wired: token list from the factory, live pool reserves, price, quote, slippage 1/3/5%, balance check, window check, and a user-submitted swap (permit and trade request signed in the wallet, then `swap` sent by the user). Token images from the description link now show in the Wallet token list. Launch description limit now subtracts the image link so a full-length description no longer fails review. |
| v4.5.0 | 2026-11-20 | (pending) | Restart on the agreed scope: Dashboard, Launch, Trade, Wallet, Reqo AI as five tabs; no relayer. Design is now the home page ([`index.html`](https://github.com/Collinxweb/Reqo/blob/main/index.html)); the previous launch page is at `launch.html`. Wired so far: Connect (Diana switch), live balances for QOR, WQOR and all Reqo tokens, Receive, Send (checks the window first), and Launch (image upload, review, three user-signed transactions: wrap, approve, create). Trade, Dashboard, activity history, and Reqo AI are still placeholders. Fixed a 404 at the root caused by a missing [`index.html`](https://github.com/Collinxweb/Reqo/blob/main/index.html) after the move. |
| v2.17.1 | 2026-11-20 | (pending) | Onboarding: 'Got it' and 'Continue with the relayer' close the guide with inline handlers (independent of script order); backdrop click closes it. Step 3 explains the first transaction: request test QOR from the QoreChain dashboard Faucet for the qor1 address, then send from QoreX. Step 4 wording fixed. |
| v2.17.0 | 2026-11-20 | (pending) | Wallet: passphrase key card removed. Replaced with 'Your quantum-safe account': qor1 address derived from the connected 0x address (bech32, verified against the owner account), registration response, and live window status. Direct sends check the window first and stop with a message if it is closed. Swap and launch unchanged. Linking is address-based (option 1). |
| v2.16.1 | 2026-11-20 | (pending) | Onboarding step 1 lists the App Store link (`apps.apple.com`, store home, app page ID not yet known), Google Play (`network.qore.qorex`), and the Firefox desktop add-on. Store logos are simplified SVG drawings, to be replaced with official Apple and Google badges. Chrome desktop link pending. |
| v2.16.0 | 2026-11-20 | (pending) | Wallet: first-visit onboarding popup. Step 1 install QoreX (Firefox add-on verified; Android, iOS, and Chrome links pending QoreChain confirmation). Step 2 create or import the account. Step 3 first transaction registers the ML-DSA-87 key. Step 4 return and check status. Below it, the relayer path. Shown once on first touch; reopened by the setup button. |
| v2.15.5 | 2026-11-20 | (pending) | Wallet: two registration paths shown (QoreX for QoreX-derived accounts; native CLI/SDK `pqc register-key` for developers). Chain registration status read from `/qorechain/pqc/v1/account/{address}` and shown raw until its fields are confirmed. Send note and explainer state that direct sends need a registered key, and relayed trades and launches do not need the user's key. |
| v2.15.4 | 2026-11-20 | (pending) | Wallet: 'How wallets work here' explainer (connect wallet, relayer, post-quantum key) and a link to the official QoreX wallet (Firefox add-on listing by QoreChain Team, addons.mozilla.org/firefox/addon/qorex/). QoreX is a Firefox add-on, so it is not installable in Brave. |
| v2.15.3 | 2026-11-20 | (pending) | Key library loads from jsDelivr's bundled build (`ml-dsa.js/+esm`). The unbundled file imports `@noble/curves/utils.js` by bare name, which browsers cannot resolve. |
| v2.15.2 | 2026-11-20 | (pending) | Post-quantum card: the key library loads separately, so a failed library import no longer stops the card's buttons. A library load failure or a missing export is shown on the card. Likely cause of 'nothing changes': the static import of `@noble/post-quantum@0.5.2` failed and the whole module stopped. |
| v2.15.1 | 2026-11-20 | (pending) | Post-quantum card: a Connect wallet button inside the card, and the card refreshes after connecting, switching accounts, or the header Connect. Previously the card stayed on 'Connect your wallet' because nothing triggered a refresh after connecting. |
| v2.15.0 | 2026-11-20 | (pending) | Wallet: post-quantum key card (Phase 1). ML-DSA-87 keypair generated in the browser (`@noble/post-quantum` 0.5.2 via jsDelivr, unverified until checked), private key encrypted with AES-GCM under a PBKDF2 (SHA-256, 600,000 iterations) key from a passphrase of 12+ characters, stored per wallet. Signature test, encrypted backup download, restore, and delete. Nothing is registered on chain yet. |
| v2.14.2 | 2026-11-20 | (pending) | Wallet shows token images from the description's `img:` link (Vercel Blob) with a letter fallback. Tapping a token row, or its Swap button, opens Trade for that token. WQOR and QOR are not swappable from their rows. |
| v2.14.1 | 2026-11-20 | (pending) | Wallet page restyled to the agreed layout: wallet card with native QOR balance, Send and Receive actions, Your Tokens list with a chevron to send, History, Trades, and Activity tabs, and the bottom bar arrangement. USD values are not shown until a price feed exists. |
| v2.14.0 | 2026-11-20 | (pending) | Wallet page (`wallet.html`) unlocked from the bottom bar on Home and Trade. Shows native QOR, WQOR, and every Reqo token balance; Send (native QOR, WQOR, tokens) and Receive (address with copy); history of launches, trades, WQOR allowances, and token transfers, cached per wallet. Native QOR transfers are not listed in history yet (no logs). |
| v2.13.1 | 2026-11-20 | (pending) | Relayer records the chain's real error for failed launches (queue record and relay response) instead of ethers' generic 'could not coalesce error'. |
| v2.13.0 | 2026-11-18 | (pending) | Transaction hash links open the explorer directly with the EVM hash (`0x`, lowercase) on Testnet. The Cosmos lookup was removed. Notes on History say links open the Testnet explorer. |
| v2.12.1 | 2026-11-18 | (pending) | Hash links that the explorer has not resolved no longer navigate back to the page; they show a notice. Explorer format request drafted for QoreChain Discord. |
| v2.12.0 | 2026-11-18 | (pending) | Trade page: swap blocked with a warning when the amount exceeds the wallet balance (the pool previously reverted with 'unknown custom error'). Amount clears and a success popup shows the trade and its hash after each swap. Pool fee (0.3%, stays in the pool) shown on the card. History scans in parallel and caches results per wallet, so later visits only scan new blocks. Lookback reduced to 100,000 blocks for the first scan. |
| v2.11.2 | 2026-11-18 | (pending) | History chunks sized to 9,000 blocks to fit the RPC cap of 10,000 blocks per log query (measured from the RPC: 'maximum [from, to] blocks distance: 10000'). |
| v2.11.1 | 2026-11-18 | (pending) | History reads the chain in chunks that shrink on RPC error (log range limit), and shows the RPC's own error message. |
| v2.11.0 | 2026-11-18 | (pending) | Verify block removed from the Trade page. Every transaction hash is a link that opens the explorer automatically. History tab lists the wallet's launches, trades, and WQOR allowances read from the chain (last 200,000 blocks). |
| v2.10.0 | 2026-11-18 | (pending) | Visual redesign to the new Reqo design: dark (default) and light themes with a toggle, lime accent, rounded cards, bottom navigation (Home, Trade, Launch, Wallet, More). Trade page rebuilt as a swap card with From and To panels, flip control, rate, price impact, minimum received, slippage, and Swap Now. Liquidity, History, Analytics, and Wallet show as coming soon. |
| v2.9.0 | 2026-11-18 | (pending) | Launches move to MemeFactoryV3 (`0x65353…Ed8f`) with EIP-712 domain version 3, so every new token gets a pool. Relayer tops up and approves 10 WQOR before each launch. Board lists v3 tokens. Trade page picks any v3 token when opened without one. Transaction hashes in status messages are clickable links to the explorer. |
| v2.8.1 | 2026-11-18 | (pending) | Trade page shows an explorer link for every checked hash, using `https://dashboard.qorechain.io/explorer/tx/<hash without 0x, uppercase>`. |
| v2.8.0 | 2026-11-18 | (pending) | Trade page (`trade.html`): buy and sell on a token's pool, 1/3/5% slippage, WQOR allowance button, signed permit and trade request, relayed swap (`/api/swap`), and an on-chain verifier that reads the RPC directly. Board cards link to the Trade page. More tab shows Trade as available. |
| v2.7.0 | 2026-11-18 | (pending) | WQOR faucet endpoint (`/api/faucet`): sends up to 5 WQOR per address from the relayer account, requires the window to be live, rate limited per network. Public docs page added at `docs.html`. |
| v2.6.0 (docs) | 2026-11-18 | (pending) | Signed swap verified on Diana: 8 of 8 checks. Pool reserves and trader balance match the quote. Trade view and public WQOR source are next. |
| v2.5.1 (docs) | 2026-11-18 | (pending) | Launch button dims after a launch is submitted or queued, and the page returns to the Board. Re-enabled if a queued launch expires or fails. Image storage (Vercel Blob) connected by the project owner. |
| v2.3.2 | 2026-11-18 | (pending) | Launch button dims after a successful or queued launch, then the page goes to the Board tab and refreshes the list. |
| v2.5.0 (docs and v3) | 2026-11-18 | (pending) | Progress doc covers the v3 launch path (WQOR, MemeFactoryV3, pool seeding, quote check) and the v2.3.1 image fix. |
| v2.3.1 | 2026-11-18 | (pending) | Launch reads the image on selection and caches it. Shows the browser's exact read error. |
| v3 contracts | 2026-11-18 | n/a | WQOR, MemeFactoryV3 deployed to Diana. Test launch: pool seeded with 1000 tokens and 10 WQOR. Quote verified. |
| v2.4.0 | 2026-11-17 | (pending) | Scheduled relayer windows at 01:00 and 13:00 UTC, each planned for five hours. The next planned opening is calculated automatically; a KV override still works for one-off changes. Window opening remains manual. |
| v2.3.0 | 2026-11-17 | (pending) | Nearly-style mobile layout: Board (live token list with search and newest-first sorting), Launch (live creation with image upload and queued submission), More. Reqo logo added. Feed, Portfolio, Swap, Market cap, Hot, Volume, and Holders show as coming soon. |
| v2.2.0 | 2026-11-17 | f77457d | Token image upload through `/api/upload` (Vercel Blob). Image link stored in the on-chain description. Token cards show the image for Blob links only. |
| v2.1.0 | 2026-11-17 | (pending) | Queue for signed requests when the window is closed. Scheduled opening time banner. Automatic submission through `/api/process`. Status endpoint. `$` ticker display. Upstash Redis `reqo-queue` connected to reqo. |
| v2.0.1 (docs) | 2026-11-17 | (pending) | Progress doc rewritten in neutral project voice. |
| v2.0.0 (contracts) | 2026-11-17 | (pending) | MemeFactoryV2 deployed to diana (0xbEe5...d356). Relayed EIP-712 creation, nonces, deadlines, 18-decimal supply. 10/10 tests passed. Relayer endpoint added. Source and test script committed. |
| v2.0.0 (frontend) | 2026-11-17 | (pending) | v2 page signs EIP-712 requests and posts to the relayer. First real wallet creation confirmed. |
| v1.1.1 | 2026-11-17 | (pending push) | Restores the Reqo page after v1.1 committed another project's index.html. |
| v1.1 | 2026-11-17 | cc0dc34 | Wallet prompt to switch to chain 9800. Committed the wrong index.html. Fixed in v1.1.1. |
| v1.0 | 2026-11-17 | aec59c7 | First frontend. Lists tokens from the v1 factory. |
| v1 contracts | 2026-11-17 | n/a | MemeFactory deployed to diana, test token created. |
| v1 contracts (Remix VM) | 2026-11-17 | n/a | Factory tested locally. |

## 11. Known Issues

| # | Issue | Impact | Fix | Status |
|---|---|---|---|---|
| I1 | Create worked only for the window's account (v1) | Other users could not create tokens | v2 relayer | **Fixed** (v2.0.0 frontend and relayer) |
| I2 | Expired window gave "could not coalesce error" | Unclear failure | Status banner and queued path | **Addressed** (v2.1.0), pending live test |
| I3 | Supply had no decimals (v1) | Wallets show tiny balances | v2 scaling | **Fixed** (v2.0.0) |
| I4 | Same-name files across projects in Downloads | Wrong file committed | Unique filenames per release | Resolved, process rule |
| I5 | Brave wallet account not confirmed to match the window account | Transactions may fail | Confirmed by signing with the real wallet | Resolved for signing |
| I6 | Pasted key input can include extra text | Script fails with invalid BytesLike value | Validate key format in deploy and test scripts | Open |
| I7 | Relayer endpoint not built | Users cannot submit signed requests | Vercel serverless relayer | **Fixed** (v2.0.0), extended in v2.1.0 |
| I8 | Queued requests expire if the window does not open before their deadline | Late openings lose requests | Deadline set to planned opening plus one hour; users re-sign | Accepted limit |
| I9 | Queued submissions go out one after another; nonce races are possible | One request may show error and need re-signing | Sequential submission; add nonce management later | Open |
| I10 | Rate limit is held in memory | Resets when a serverless instance restarts | Move to KV counters | Open |
| I11 | Vercel account billing address missing or incomplete | Possible restriction on paid features | Update in Vercel account settings | Open |
| I12 | Token images | Upload path built in v2.2.0 | Vercel Blob (D14) | **Built**, pending Blob store and live test |
| I13 | Board sorting by market cap, hot, volume, and holders has no data source | Those chips are placeholders | Needs a price or trading source (swap work) | Open |
| I15 | Launch failed with "could not read the image" when the file was read after wallet and status calls | Launch blocked | Read the file on selection and cache it (D19) | **Fixed** in v2.3.1, pending live test |
| I17 | Image upload returned "image storage not configured" until the Vercel Blob store was connected | Images could not be saved | Connect a Blob store to the project and redeploy | Resolved by the project owner, pending live test |
| I16 | Signed swap execution not yet tested on Diana | Trading unverified | Test with a throwaway trader and the owner relayer | **Resolved**: swap test 8/8 on Diana |
| I20 | Tokens launched on v2 (for example Proofkick) have no pool and cannot be traded | Those tokens show no pool; they remain as records | Relaunch on v3 | Open |
| I36 | Option 1 assumes one seed gives the same 0x and qor1 account in QoreX and MetaMask | If not, linking is to a different account and direct sends show 'closed' | Ask QoreChain; confirm with a test seed before launch | Open, question to QoreChain |
| I48 | Connect reported 'Connection was not approved' for every failure, hiding the step that failed | Users could not tell whether the approval or the network switch failed | Step-specific error (v4.10.1); test with QoreX | Built, pending test |
| I51 | Chat model cannot read images; the key's model list has no vision model | Users expect the AI to see uploads | Describe the image in text; add a vision model when one is on the key | Open |
| I50 | QoreX refused the chain switch with an error the page did not handle, so connect stopped | Connect blocked | Add-then-switch fallback and chain verification (v4.10.2) | Built, pending test |
| I49 | `api/agent.js` missing from the repo: Reqo AI returns HTTP 404 | Reqo AI unusable | Push `reqo-v3.0-api-agent.js` as `api/agent.js` | Open |
| I47 | Reqo AI depends on GROQ_API_KEY being set and deployed | Chat shows an error until the variable is live | Check with the curl test in the deploy steps | Open |
| I46 | Mises browser on Android may not load Chrome Web Store extensions | QoreX may not appear on the user's phone | Test on Mises; fall back to desktop Chrome or Brave | Open |
| I45 | Browser cannot call the chain REST API (CORS); page reported 'no open window' whenever the call failed | Launch, Trade, and Send blocked with an open window | Server-side `api/window.js`; errors shown (v4.7.5) | Built, pending live test |
| I44 | 'Window closed' while the QoreX window is open: connected wallet address differs from the QoreX account, or the account mapping (Q3) is not confirmed | Launch and Trade blocked | Show the checked account; compare with QoreX; confirm Q3 | Open |
| I43 | Preview shows 'Headers object could not be cloned' on every network call | Dashboard and Wallet cannot load inside the Claude preview | Not a Reqo code path. Test on the live site only | Closed for the app; preview not supported |
| I42 | `history.replaceState` blocked in sandboxed previews, stopping the script before the Dashboard loads | Dashboard stuck on 'Loading tokens' in previews | Guarded (v4.7.2) | Built, pending live check |
| I41 | Wallet provider's `on` property throws under Brave's proxy, stopping the script and leaving Refresh unattached | Dashboard stuck on 'Loading tokens' | Guarded provider listeners (v4.7.1) | Built, pending live test |
| I40 | Live page showed v4.6 markup but the old Launch placeholder message; cause not reproduced (script attaches handlers in a simulated run, no missing element ids). Likely a stale tab or a script error in the real browser. | Launch and Trade appeared unwired | Build badge and error banner added (v4.7.0) to expose the cause | Open, pending live check |
| I39 | Description plus image link exceeded 280 bytes for a full-length description | Launch review rejected the launch | Counter and limit now account for the link (v4.6.0) | Built, pending live test |
| I38 | Onboarding close buttons did not dismiss the guide | Users could not leave the guide | Inline handlers (v2.17.1); pending live test | Built |
| I37 | Account endpoint takes a qor1 address (assumed); response fields unknown | Registration shows raw text only | Confirm format on docs.qorechain.io | Open |
| I33 | Browser-generated key is not the key QoreChain registers. QoreX registers its own key. | Users may think the card's key is registered | Onboarding and the card say so; decide whether the card stays as backup-only or is removed | Open, decision needed |
| I32 | Account endpoint takes which address format, and what are its response fields? | Card shows raw response only | Confirm on docs.qorechain.io; map fields to Registered / Not registered | Open |
| I34 | QoreX App Store page URL not confirmed (link goes to the store home) and Chrome desktop link unverified | App Store button opens the store home, not QoreX | Replace with the QoreX app page URL once confirmed; add Chrome link when available | Open |
| I35 | Store logos are simplified SVG drawings | Not official brand artwork | Replace with official Apple and Google badges from their marketing guidelines | Open |
| I31 | ML-DSA-87 library version and export names not yet checked against the package | Key generation could fail or be wrong; a bad import stopped the card's buttons (v2.15.1) | Bundled build `ml-dsa.js/+esm` in use (v2.15.3); the card reports load failures | Open, pending live test |
| I30 | ML-DSA-87 key for users: native registration is `MsgRegisterPQCKeyV2`, a Cosmos transaction signed with the account's secp256k1 key. MetaMask cannot sign it. The EVM lane status is unclear: our earlier notes say EVM transactions need a registered key and window; QoreChain says the EVM lane verifies classical signatures today. | Users depend on the relayer for launches and trades | Confirm the EVM requirement and the registration path with QoreChain before building key generation | Open, question sent |
| I29 | Native QOR wallet model not yet documented (address, signing, and send path for qor1 addresses) | Native QOR send and history depend on it | Research the native wallet and its transfer history source | Open, next item |
| I28 | Queued launch processed with the window live failed with 'could not coalesce error' (signature passed; failure on chain, cause unknown) | Queued launch lost; relaunch needed | Error detail now recorded (v2.13.1); check window max_value and relayer WQOR/approval before relaunch | Open, pending error detail |
| I21 | Relayer needs WQOR and an approval for every v3 launch | Launch fails if the relayer runs out of WQOR or QOR | Relayer tops up and approves before each launch (`ensureSeed`) | Built in v2.9.0, pending live test |
| I27 | Explorer link for EVM hashes not resolved | Resolved by QoreChain: use the 0x hash on the Testnet explorer (D30) | **Resolved** |
| I27-old | Explorer link for EVM hashes not resolved; links returned to the page | Clicks reloaded History | Notice instead of navigation (v2.12.1); waiting on QoreChain for the hash mapping | Open, Discord request sent |
| I25 | History first load was slow (sequential scan over 200,000 blocks) | Waiting time on History | Parallel scan, per-wallet cache, 100,000-block first lookback (v2.12.0) | Built, pending live test |
| I26 | Swap with an amount above balance reverted with 'execution reverted (unknown custom error)' | Confusing error | Client-side balance check (D29) | Built, pending live test |
| I24 | RPC rejects log queries over 10,000 blocks (measured) | History fails without chunking | Chunks of 9,000 blocks (v2.11.2) | Built, pending live test |
| I23 | History query over 200,000 blocks failed with 'could not coalesce error' (RPC log range limit) | History tab empty | Chunked log queries (v2.11.1) | Built, pending live test |
| I22 | EVM transaction hashes return 'Transaction Not Found' on the explorer | Links opened the wrong page | Map each EVM hash to its Cosmos hash via `ethereum_tx.ethereumTxHash` event search (D28) | Built in v2.11.0, pending live test |
| I19 | No public block explorer link was set | Judges need an explorer link to check hashes | Explorer link added from the confirmed URL format (D24) | **Fixed** in v2.8.1, pending live test |
| I18 | Public traders have no WQOR source | Trade view cannot be used by testers yet | Relayer-funded allowance (D22) | **Built** in v2.7.0, pending live test |
| I14 | First push was rejected because the remote had a commit not in the local copy | Push blocked until pulled | `git pull --rebase origin main`, then push | Resolved for v2.2.0 by pull and push; confirm on each release |

## 12. Release Format

Each update follows this block, and each release adds an entry to the changelog in the same commit.

- **Version:** vX.Y.Z (patch for fixes, minor for features, major for contract changes)
- **File:** `reqo-vX.Y.Z.html` for the page, or `reqo-vX.Y.Z-contracts.md` for contract notes
- **Change:** one line
- **Commit:** `vX.Y.Z: short description`
- **Checks before push:** version string present in the file, diff size matches the change, no content from other projects
- **Checks after deploy:** version string present on the live page, `/api/status` responds
- **Docs:** this file is updated in the same commit, sections 2, 4, 5, 6, 8, 9, 10, and 11 as relevant

## 13. Next Steps

1. Deploy v4.7.0 and confirm the build badge reads v4.7.0, not 'loading'. If it stays on 'loading', read the error banner.
2. Live test Launch: Review launch, readiness line, then Sign and create. Confirm the token appears on the Dashboard with its logo.
3. Live test Trade: buy and sell with the user-signed swap.
4. Wire Reqo AI to the agent endpoint (needs `GROQ_API_KEY` in Vercel).
5. Wallet activity history.
6. Rubric items: scoped window, pqcVerify, QCAI audit, Foundry or Hardhat tests (blocked on QoreChain answers).
7. Rewrite the README for the no-relayer design; add AI_USAGE.md.

## 14. Swap Design (route A in use)

Swap is the next major feature. Two routes are possible:

| Route | Description | Trade-off |
|---|---|---|
| A. Factory-created pool | Each token gets a constant-product pool deployed by the factory, with liquidity from the creator. | Fully on EVM, testable with Remix and the existing scripts. Needs contract work and liquidity seeding. |
| B. Chain AMM module | Use QoreChain's native `amm` module, which the SDK exposes. | Possibly less contract work, but requires native transaction signing and a different frontend path. Unverified on testnet. |

Route A is in use: a constant-product pool created per token by the v3 factory. Route B was not pursued.

## v4 launch gate and Diana verification (25 November 2026)

### Built
- `MemeFactoryV4` ([`src/ReqoV4.sol`](https://github.com/Collinxweb/Reqo/blob/main/src/ReqoV4.sol)): a token launches only when the caller's ML-DSA-87 key signs the exact request. The gate calls `pqcVerify` at `0x…0A01`. The key comes from `pqcKeyStatus` at `0x…0A02`, which must return `registered`, `algorithmId == 1` and `possessionProven`. The submitted public key must equal the registered one.
- Signed message: `"qorechain-msg-v1|qorechain-diana|" || abi.encode(DOMAIN_TAG, chainid, factory, creator, nonce, deadline, name, symbol, supply, keccak256(description))`. The contract builds it, so the caller can't choose a different message.
- Fail closed: a failed staticcall, or a result that isn't a 32-byte bool, reverts. No default passes.
- F1 fix: names are printable ASCII, tickers are A-Z or 0-9.
- F2 fix: the relayed path is removed, so only the creator can launch.
- Pool and token unchanged from v3.

### Tests
- [`test/ReqoV4.t.sol`](https://github.com/Collinxweb/Reqo/blob/main/test/ReqoV4.t.sol): 14 mock-based tests, covering the gate, possession, key ownership, expiry, nonce replay, the message, and the ASCII rules. **Status: all 14 pass against the documented interface.** The earlier 13-test version passed against the placeholder interface, so it doesn't count.
- Foundry fork tests for the precompiles fail locally. A local fork doesn't include the node's built-in precompiles, so calls to `0x…0A01` and `0x…0A02` return nothing. Precompile behaviour is verified with `cast` against the live node.

### Verified on Diana (`qorechain-diana`, chain 9800), with `cast`
| Check | Result | Expected | Status |
|---|---|---|---|
| `pqcKeyStatus(0x…0001)` (unregistered) | `false`, `0`, `0x`, `false` | Documented result | Verified |
| `pqcVerify` on official vector 0 | `true` | Valid signature | Verified |
| `pqcVerify` with last message byte changed to `ff` | `false`, no revert | Documented behaviour | Verified |
| `cast estimate` for one `pqcVerify` call | 311,540 gas | Documented precompile charge is about 85k; the estimate includes transaction base and calldata | Verified, Diana |

Still to measure: the full `createToken` gas, once v4 is deployed.

### Vector
- Source: `qorechain/qorechain-pqc`, `vectors/ml-dsa-87.json`, Apache-2.0, copied unmodified to [`test/vectors/ml-dsa-87.json`](https://github.com/Collinxweb/Reqo/blob/main/test/vectors/ml-dsa-87.json) (122,454 bytes).
- Five cases, public keys 2,592 bytes and signatures 4,627 bytes. Messages are `qorechain-pqc/vector/N`.
- The requested message `qorechain-msg-v1|qorechain-diana|hello qorechain` is not in any official vector. The Reqo prefix still needs an end-to-end test once QoreX signing is confirmed.

### Corrections to earlier claims
- **Front-running a permit does not break a swap.** The pool skips its own permit when the allowance is already set. The README must not say otherwise.
- **The chain accepts deterministic and hedged ML-DSA-87 signatures.** The earlier "deterministic only" claim was wrong.
- **QoreX `signArbitrary` availability is unconfirmed** in the live extension. The `QOREX_NOT_SUPPORTED_YET` message came from a mock wallet profile, per QoreChain.

### Open
1. Confirm `lib/` is untracked: `git ls-files | grep -c "^lib/"` should print `0`.
2. ~~Run the 14 v4 mock tests and record the result.~~ Done: 14 of 14 pass.
3. Measure the full `createToken` gas after deployment.
4. Confirm QoreX `signArbitrary` against the live extension, including the Base64 PQ signature decoding.
5. Ticker uniqueness: a product decision, still open.
6. Decide whether the fork-test file keeps only the file-size check.

## Diana live verification (26 November 2026)

Run: `scripts/verify-diana.sh` from the repo root, against https://evm-testnet.qore.host (chain 9800).

| Check | Result |
|---|---|
| Chain ID | 9800 (PASS) |
| pqcKeyStatus, unregistered account | false, 0, 0x, false (PASS) |
| pqcVerify, official vectors 0 to 4 (test/vectors/ml-dsa-87.json) | all true (PASS) |
| pqcVerify, vector 0 with last byte flipped | false, no revert (PASS) |
| pqcVerify gas, one call (node estimate) | 311,540 |
| Failures | 0 |

Note: each vector call took 9 to 25 seconds on the node.

## v4 deployed to Diana (26 November 2026)

| Item | Value |
|---|---|
| Contract | MemeFactoryV4 ([`src/ReqoV4.sol`](https://github.com/Collinxweb/Reqo/blob/main/src/ReqoV4.sol)) |
| Address | `0xcD9eAC95a40FC237a634BB792bE44e899B9d0F57` |
| Deploy tx | `0x50eb68cebfe7d6cde603043a5ff70666c55ae9de5d1450002e53b182b13a07ae` |
| Deployer | `0x421d780796E900f415fEAe2D12169dfdC6Cf31FA` (account with an open window at deploy time) |
| Constructor | WQOR `0xF78c2cC7dc1B9ae52403868dD2097732Abfca665` |
| Checks | bytecode present; tokenCount 0; wqor matches; SEED_WQOR 10 WQOR |

Not yet done on this deployment: a live `createToken` (needs a QoreX-produced ML-DSA signature over the request), and gas for the full `createToken`.

## v4 deployed to Diana (26 November 2026)

| Item | Value |
|---|---|
| Contract | MemeFactoryV4 ([`src/ReqoV4.sol`](https://github.com/Collinxweb/Reqo/blob/main/src/ReqoV4.sol)) |
| Address | `0xcD9eAC95a40FC237a634BB792bE44e899B9d0F57` |
| Deploy tx | `0x50eb68cebfe7d6cde603043a5ff70666c55ae9de5d1450002e53b182b13a07ae` |
| Deployer | `0x421d780796E900f415fEAe2D12169dfdC6Cf31FA` (account with an open window at deploy time) |
| Constructor | WQOR `0xF78c2cC7dc1B9ae52403868dD2097732Abfca665` |
| Checks | bytecode present; tokenCount 0; wqor matches; SEED_WQOR 10 WQOR |

Not yet done on this deployment: a live `createToken` (needs a QoreX-produced ML-DSA signature over the request), and gas for the full `createToken`.

## QoreX signing verified on Diana (26 November 2026)

- QoreX `signArbitrary` on qorechain-diana, account 0x421d…31fa (registered, possession proven), message `hello qorechain`.
- Signature: 4,627 bytes, ML-DSA-87, decoded from QoreX's base64 `pq.signature`.
- `pqcVerify` on Diana with the registered public key and prefixed message: `true`.
- Downloads must be checked by size (9,254 hex characters) before use.

## First live launch on V4 with QoreX signing (26 November 2026)

- Factory: MemeFactoryV4 `0xcD9eAC95a40FC237a634BB792bE44e899B9d0F57`
- Token: `0xb23E095B1EA613048B257247D6A6BDf1583CED3D`, pool `0x9cfcC62597078cD284F6adc32D0A221fa74BB86B`
- Creator: `0x421d780796E900f415fEAe2D12169dfdC6Cf31FA`, signing with QoreX
- Transactions: approve `0x91656b25d3243483823980bda59bbaaaec3f47907895d416b12f27303e69042b`, create `0x1b009044057f5ae3359ec2230614a3f03199c93b2b977b2d6d2984bb261ef928`
- Launched without a picture (the review's no-picture confirmation was used).
- Fixes that made it work: the approval targeted the V3 factory, now V4; trade and launch typed data are sent in the format QoreX accepts (ethers' payload is not accepted).

## v4.16.0: legacy labels, settings and docs (26 November 2026)

- Build: `design/reqo-design-v4.16.0.html`, served as [`index.html`](https://github.com/Collinxweb/Reqo/blob/main/index.html).
- Dashboard: a three-line menu button opens Settings. Settings links to the README, the QCAI stage 1 audit, the security review and this progress log. More settings will be added there later.
- Legacy labels: tokens from MemeFactoryV3 are marked "Legacy, no PQC check" in the Dashboard, the Trade picker and the Wallet.
- QCAI stage 1: [`docs/QCAI-stage1.md`](https://github.com/Collinxweb/Reqo/blob/main/docs/QCAI-stage1.md). Verdict: high-severity architectural bypass through the V3 factory (F-01). Low: symbol uniqueness (F-02). Informational: donations (F-03). No critical reserve-drain issue in the reviewed pool source.
- Status of F-01: open in the contracts, since deployed bytecode can't change. Mitigated in the app by the legacy labels. The README must state that PQC authorization applies to launches through MemeFactoryV4.
- Earlier this session: the trade signs with the accepted payload format; the launch approves the V4 factory; the first live V4 launch with QoreX signing succeeded.

## v4.16.0: legacy labels, settings and docs (26 November 2026)

- Build: `design/reqo-design-v4.16.0.html`, served as [`index.html`](https://github.com/Collinxweb/Reqo/blob/main/index.html).
- Dashboard: a three-line menu button opens Settings. Settings links to the README, the QCAI stage 1 audit, the security review and this progress log. More settings will be added there later.
- Legacy labels: tokens from MemeFactoryV3 are marked "Legacy, no PQC check" in the Dashboard, the Trade picker and the Wallet.
- QCAI stage 1: [`docs/QCAI-stage1.md`](https://github.com/Collinxweb/Reqo/blob/main/docs/QCAI-stage1.md). Verdict: high-severity architectural bypass through the V3 factory (F-01). Low: symbol uniqueness (F-02). Informational: donations (F-03). No critical reserve-drain issue in the reviewed pool source.
- Status of F-01: open in the contracts, since deployed bytecode can't change. Mitigated in the app by the legacy labels. The README must state that PQC authorization applies to launches through MemeFactoryV4.
- Earlier this session: the trade signs with the accepted payload format; the launch approves the V4 factory; the first live V4 launch with QoreX signing succeeded.

## QCAI chapter closed (26 November 2026)

- Stage 1 close-out: [`docs/QCAI-stage1.md`](https://github.com/Collinxweb/Reqo/blob/main/docs/QCAI-stage1.md), with test evidence labelled by source.
- Stage 2 remediation status: [`docs/QCAI-stage2.md`](https://github.com/Collinxweb/Reqo/blob/main/docs/QCAI-stage2.md).
- Chapter close: [`docs/CHAPTER-CLOSE.md`](https://github.com/Collinxweb/Reqo/blob/main/docs/CHAPTER-CLOSE.md).
- Test counts are user-supplied terminal output, not run by the agent: ReqoV4Test 14 of 14, MlDsaVectorsTest 4 of 4.

## QCAI chapter closed (26 November 2026)

- Stage 1 close-out: [`docs/QCAI-stage1.md`](https://github.com/Collinxweb/Reqo/blob/main/docs/QCAI-stage1.md), with test evidence labelled by source.
- Stage 2 remediation status: [`docs/QCAI-stage2.md`](https://github.com/Collinxweb/Reqo/blob/main/docs/QCAI-stage2.md).
- Chapter close: [`docs/CHAPTER-CLOSE.md`](https://github.com/Collinxweb/Reqo/blob/main/docs/CHAPTER-CLOSE.md).
- Test counts are user-supplied terminal output, not run by the agent: ReqoV4Test 14 of 14, MlDsaVectorsTest 4 of 4.
