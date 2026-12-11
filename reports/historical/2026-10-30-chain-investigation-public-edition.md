# VTRU liquidity, supply and V1/V2 continuity — public investigation report

**Historical inquiry: October 29–30, 2026 · Public text edition: December 11, 2026**

Adapted from the consolidated 16-page October 30 executive report and its five archived investigation phases. This is a bounded technical record, not a finding of misconduct, an investment recommendation or a complete monetary audit.

## Executive findings

The historical investigation reproduced successful BNB Smart Chain liquidity payouts, subsequent trading and native-chain NFT transfers within defined collection windows. It did not establish the human identities behind the addresses, common control of the principal trading accounts, unauthorized issuance or a complete historical supply reconciliation.

The chain-lineage phase also verified sampled state carried into the V2 genesis. That positive result is important: absence of accessible historical transactions does not mean that all V1 state was lost.

## Five investigation phases

| Phase | Historical evidence | Limit |
|---|---|---|
| Initial BNB collection | 54 VTRU Transfer events in 18 transactions; six successful supplied receipts; 20 pool events within blocks 129,935,000–129,943,000 | Bounded 8,001-block window, not all trading or issuance |
| Liquidity and forward tracing | 76 filtered transfer events, 35 successful receipts and five paired liquidity payouts in blocks 129,915,000–130,524,894 | Incomplete opening balances, funding and final native-coin routes |
| Historical supply inquiry | Current token getter results, contract history and archival availability checks | February–June historical state and logs unavailable in required scope |
| NFT investigation | 271 ERC-721 event rows in 20 native-chain transactions; four transactions transferring 50 NFTs | Bounded sample, not a complete lifetime mint or holdings registry |
| V1/V2 lineage | 354 recorded verification checks; cryptographic genesis-state proof checks and sampled balances | No complete V1 final-state or independently reproducible migration manifest |

These counts describe different collection filters and must not be added together. They are dated results from archived runs, not fresh December execution.

## Liquidity observations

Five verified October 26 position-manager payouts from a BNB-chain VTRU/USDC pool totaled approximately 204,397.75 VTRU and 639.27 USDC. The subsequent documented trading included sales of VTRU and forwarding of USDC. A separate purchase-and-disposal route was also observed.

A liquidity-position payout is not the same as a market-value decline, nor does it by itself establish the beneficial owner of a position, a treasury withdrawal or improper trading. No verified direct token route linked the two principal investigated accounts within the tested scope. That does not prove independence beyond that scope.

Historical archive limitations included unavailable block headers, missing trie state and incomplete native-coin history. Shared exchanges, routing contracts and pools do not establish common control or wrongdoing.

## NFT observations

The native-chain study documented a historical transfer of 50 NFTs in four successful transactions: 34 hatchlings, 12 DEX-position NFTs and four permits. Separate ownership checks identified additional assets at the sampled native and BNB-chain blocks. A transfer is evidence of movement; a snapshot is evidence of ownership at a specified block. Neither identifies the original minter, payer, legal owner or purpose of a transaction.

Matching address strings or token IDs across two networks do not independently establish cross-chain redemption or the same human controller. Native-chain DEX-position NFTs were not established as the same positions involved in BNB liquidity payouts.

Personal wallet directories, individually linked holdings, token-ID inventories and transaction-path appendices remain private. No holder is identified or accused.

## Supply and monetary accounting

| Accounting object | Historical finding |
|---|---|
| VTRU token representation on BNB chain | Both supply getters returned 3,500,454.03000025 at block 130,532,665 on October 29, 2026 |
| Native-chain VTRU contract getter | 60,000,000 at genesis and sampled February–June boundaries; later zero after a July upgrade |
| V2 genesis native balances | Approximately 35.19 million VTRU across 44 sampled accounts, not the total native supply |
| Wrapped native VTRU | Separate representation requiring collateral and supply reconciliation |
| Complete V1 and V2 monetary supply | Not independently reconciled |

The native contract getter is not a measure of all native currency. The two BNB getters and native/wrapped/bridged assets must not be summed as if they were independent issuance. A purchase, reward, treasury distribution, migration, bridge representation or newly issued currency is a different accounting event.

The original inquiry into alleged additional issuance and small-denomination selling remained **not determined**. No standard zero-address Transfer indicator occurred within the initial bounded window; this does not establish absence elsewhere. Historical BNB archive probes failed, and the native log positive control was unavailable. No unsupported allegation is adopted as a conclusion.

See [supply reconciliation](../../research/05-supply-bridges-scope.md).

## V1/V2 continuity

The October proof checks established that V2 began producing blocks on January 1, 2026 from nonempty genesis state containing sampled historical contract code, account nonces and balances. The appropriate classification is a **partially verified state-carrying restart (re-genesis with imported state)**.

The historical V1 access gap must not be represented as a current permanent loss: later operator observations indicate surviving V1 data may be accessible. A complete independent comparison still needs the V1 final block, snapshot, conversion rules, migration tooling, holder/contract reconciliation and authoritative supply records.

See [chain history and December corrections](../../research/01-chain-history.md).

## What the investigation did and did not prove

The dated financial and NFT movements and sampled genesis proofs are evidence. They do not establish criminal conduct, manipulation, insider trading, a common human controller, unauthorized issuance, a reserve deficit or the current completeness of migration. The separate September protocol/security review cannot be used to infer that October trades resulted from exploitation.

The appropriate next step is to obtain archival coverage and precise transaction evidence for specific unanswered questions, reconcile bridge and native-chain ledgers, and establish migration provenance. Do not blacklist accounts on suspicion alone.

## Reproduction and source boundaries

Start from the published token and pool registry; verify chain IDs, canonical blocks, receipt success and event uniqueness. Use known-receipt positive controls, correct token decimals and explicitly record missing historical data. Recheck deployed contract identities and state at specified blocks. For native genesis use verifiable account proofs rather than explorer totals.

- [Historical trading methodology and scope](../../research/09-historical-trading.md)
- [Supply, bridge and Scope accounting](../../research/05-supply-bridges-scope.md)
- [V1/V2 technical history](../../research/01-chain-history.md)
- [Artwork and NFT continuity](../../research/06-artwork-and-nfts.md)
- [BNB Smart Chain explorer](https://bscscan.com)
- [Vitruveo explorer](https://explorer.vitruveo.ai/)
- [Corrections and coverage](../../research/11-corrections-and-coverage.md)

Original evidence and private executive report remain preserved. The public edition is an edited narrative, not a release of private transaction-level evidence or a claim that every observation has been independently replayed for this release. No valuation or price forecast is included.
