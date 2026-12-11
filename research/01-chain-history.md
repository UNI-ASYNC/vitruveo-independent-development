# 01 — V1 and V2: continuity, provenance and preservation

## Rechecked on December 11, 2026

The published RPC reports chain ID **1490**. The December 11 read-only observation returned head **5,942,868**. V2 block zero hash is `0xac64a02522c4da1c7641bce90ecd6af7ddf97445367d345ff0988764f288e442`; its state root is `0x80123df67c2ebb103dbd10bff86c0e118a5949b7a516751d6b026de23d798ec2`. Block 1 has timestamp **January 1, 2026, 10:58:50 UTC**. The head is a dated observation, not a live status guarantee.

Both [legacy source location A](https://github.com/Vitruveo/vitruveo-protocol-dev) and [legacy source location B](https://github.com/Vitruveo/vitruveo-protocol-old) returned 404 in the connected GitHub review. That establishes an access gap for this review, not deletion or permanent loss.

## Historical October 29–30 research

The archived Phase 5 run reported 354 independent verification checks passed. Its proof-checked samples found:

| Dimension | Archived finding |
|---|---|
| Chain identifier | 1490 reused |
| Block history | V2 starts again at block zero |
| Earlier account state | Genesis contains contract code, balances and nonzero nonces; sample nonce as high as 149,616 |
| Contract inventory | 18 of 18 sampled manifest proxies and 80 of 80 sampled implementation code accounts present |
| Native balance sample | 35,185,459.20 VTRU across 44 sampled genesis accounts; **not total supply** |
| Earlier transaction lookup | 10 of 10 sampled V1-era hashes not returned by V2 |
| Registry exceptions | 14 sampled known/registry addresses absent at genesis; registry may span networks |
| V1 mainnet genesis and cutoff | Not independently established by that run |
| Complete holder/asset migration | Not established |

These are historical research results, not a newly replayed complete proof bundle. The numbers describe the stated samples only. The most defensible interpretation is **a partially verified state-carrying restart**, not a continuous transaction ledger or an empty clean-slate chain. The original July interpretation of an in-place upgrade is superseded.

## November 18–19 operator-supplied evidence

An older V1 client was reported to remain accessible on operator-managed equipment, with a different genesis and advancing local block height. The supplied observations identify the older client as Geth 1.13.0-based. This is an encouraging preservation lead, not independently replayed V1 RPC evidence in this publication. The reported signer-set size and recent signer observations were inconsistent with ordinary Clique recency expectations and need a same-height independent check. No operator identity, host address, credentials or private screenshots are published.

## Required preservation and reconciliation

1. Preserve retained V1 blocks, receipts, logs and available historical state using authorized non-destructive backups; verify restoration to a non-signing isolated node.
2. Publish the V1 cutoff block/hash, state root and snapshot date, canonical V2 genesis, migration tooling, artifact hashes and transformation rules.
3. Compare V1 final and V2 opening balances, token and NFT ownership, vault contents, staking, vesting, contract state and bridge assets. Record exceptions; distinguish missing UI from missing data.
4. Document the exact limitations of any surviving archive. A pruned database is not a complete historical-state archive.

Without those records, neither complete preservation nor deliberate removal is established.

## Reproduce the fresh checks

Use [RPC](https://rpc.vitruveo.ai), chain ID via `eth_chainId`, block zero and one via `eth_getBlockByNumber`, and `eth_blockNumber`. See [the December evidence receipt](../evidence/public-issue-inventory.md) and [the separate historical review](https://github.com/UNI-ASYNC/vitruveo-v1-v2-history). For old state, use verified archive access and Merkle-proof checking against the correct genesis state root. Standard consensus reference: [EIP-225](https://eips.ethereum.org/EIPS/eip-225).

**Further verification:** [Evidence and independent verification guide](../reports/EVIDENCE-GUIDE.md) · [Numbered public source register](../reports/SOURCES-2026-12-11.md). Sources retain their original observation dates and limitations; private historical records are not a complete public evidence export.
