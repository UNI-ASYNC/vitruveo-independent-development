# LEGACY — Vitruveo V1 → V2 Chain History and Migration Evidence

**Archived public edition — December 11, 2026.** Historical dates and original observations are retained. References to the former public tracker now point to the independent public evidence tracker. Read the [six-month review](../../../research/SIX-MONTH-REVIEW.md) for later corrections and current evidence boundaries.


**Later evidence:** December 11 rechecks confirmed the V2 genesis; November operator-supplied V1 observations suggest surviving historical infrastructure. The original V1 access limitation is historical, not proof no V1 archive survives. See [chain history](../../../research/01-chain-history.md).
**Status:** Historical evidence request / unresolved migration documentation  
**Classification:** LEGACY · Blockchain history · Asset provenance  
**Date:** November 9, 2026  
**Maintained by:** Oldjug — independent research

> This document distinguishes observed V2 chain behavior from missing V1 provenance. It is not an allegation that anyone deleted records, misappropriated assets, or deliberately concealed a migration. The historical records were not available through the endpoints and public sources examined.

## The central finding

The current Vitruveo network reports **chain ID 1490**, but its accessible blockchain history starts with a **new genesis (block 0)** and its first subsequent block dated **January 1, 2026 at 10:58:50 UTC**. V2 genesis was **not empty**: it already contained established accounts, deployed contracts, balances, and nonzero transaction nonces. The V1-era transactions explaining how that state arose were not available through the V2 RPC.

That makes the most defensible classification a **partially verified state-carrying restart**, rather than a continuous carry-forward of the original transaction ledger. The state can be inspected; its complete historical provenance cannot presently be independently reconstructed from V2 alone.

## Evidence summary

| Question | Finding | Evidence level |
| --- | --- | --- |
| Did V2 keep the same chain ID? | Mainnet identifies as **1490** | Observable via `eth_chainId` |
| Did V2 continue the old block sequence? | No; the accessible V2 block sequence starts at genesis/block 0 | Observable via `eth_getBlockByNumber` |
| Was V2 genesis empty? | No; proof-checked samples of deployed contract code, account balances and nonzero nonces existed at V2 genesis | Supported by prior bounded read-only verification |
| Were all V1 transactions and receipts retained? | Sampled V1-era transaction hashes were not returned by the V2 endpoint | Negative sample; not proof that no separate V1 archive survives |
| Was every V1 holder, NFT, token, and allocation accurately carried forward? | Not established without V1 source-state and migration records | **Unverified** |
| Are the V1 cutoff block, snapshot manifest, migration tools, and supply reconciliation publicly verifiable? | Not located in the bounded investigation | **Unverified** |

**Reproduction starting points:** [Vitruveo V2 RPC](https://rpc.vitruveo.ai) (JSON-RPC endpoint; not an ordinary webpage), [Vitruveo explorer](https://explorer.vitruveo.ai/), [published current protocol source](https://github.com/Vitruveo/vitruveo-protocol), [published older protocol source](https://github.com/Vitruveo/vitruveo-protocol-old), and [VTRU contracts source](https://github.com/Vitruveo/vtru-contracts). These links are public reference locations, not a substitute for the missing migration artifacts.

### Why historical provenance matters

A current account balance, NFT holding, or token supply figure does **not** by itself reveal when an asset was issued, whether it was sold, or what consideration, if any, was paid. Without accessible pre-restart issuance events and migration records, lifetime paid issuance and original allocation history cannot be independently reconstructed from the V2 ledger alone.

This is a network-wide provenance question, independent of any particular project or requester.

## Specific historical records requested

1. **V1 archive access:** a working V1 RPC/archive, independently usable explorer export, or a verifiable full-node database, with historical blocks, receipts and logs.
2. **V1 cutoff identity:** final V1 block number/hash, time, network parameters and a named snapshot checkpoint.
3. **V2 genesis and manifest:** canonical genesis JSON/state root, state allocation inventory, source artifact hashes and a reproducible description of how it was assembled.
4. **Migration procedure:** scripts/tools and versions, operator-verified steps, transformations or balance-conversion rules, and handling of contract storage, NFTs, staking, vesting and proxy contracts.
5. **Asset reconciliation:** V1 ending state versus V2 opening state, including native VTRU, ERC-20 assets, bridge/wrapped supplies, NFT ownership, reserves, contract balances and known exclusions.
6. **Independent verification:** publication location, responsible technical contact, signatures/checksums if available, and a method for an outside operator to independently repeat checks.

If a complete V1 archive no longer exists, publish that limitation explicitly and provide the surviving snapshot, migration inputs, and reconciliation evidence. A statement alone is not a substitute for independently inspectable artifacts.

## Suggested read-only verification

- Query `eth_chainId` and `eth_getBlockByNumber("0x0", false)` at the official V2 RPC.
- Compare V2 genesis `stateRoot` against account/storage proofs returned by `eth_getProof` for published historical account and contract addresses.
- Query a documented set of V1-era transaction hashes using `eth_getTransactionByHash` on both an authentic V1 archive (if supplied) and V2.
- Reconcile account/contract state and native/token supply between the verified V1 cutoff and V2 genesis.
- Publish reproducible checks with block hashes, expected results and data provenance.

**Caution:** An unavailable RPC or absent historical transaction from V2 is evidence of an *accessibility/provenance gap*, not evidence that it was intentionally destroyed. An imported balance is not proof of an original purchase.

## Closure standard

This LEGACY request can be marked resolved only when verifiable V1 historical provenance and a V1→V2 migration manifest/reconciliation are made accessible **or** the maintainers formally document what was lost or never retained, with a bounded accounting of what can and cannot still be independently established.

**Public discussion:** See the linked LEGACY issue in the [Director's Office issue tracker](https://github.com/UNI-ASYNC/vitruveo-independent-development/issues/2). This public edition does not require access to a private repository.
