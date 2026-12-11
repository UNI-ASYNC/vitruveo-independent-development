# 05 — Supply accounting, bridges and Scope

## Scope: rechecked public source on December 11

The former vtru-scope repository redirects to [Vitruveo/vitruveo-scope](https://github.com/Vitruveo/vitruveo-scope). Main was read at **d75b01ea64f9fa241d02a5347c7fd568736853e0**. The Foundation describes Scope as its asset-management application.

| Observed code behavior | What it establishes / what is needed |
|---|---|
| [Tokenomics page](https://github.com/Vitruveo/vitruveo-scope/blob/d75b01ea64f9fa241d02a5347c7fd568736853e0/src/app/(pages)/tokenomics/page.jsx) sets TOTAL_SUPPLY to 500,000,000 | A UI constant, not independently verified native monetary supply. Document the basis and reconcile it to authoritative accounting. |
| Same page reads address API data.items | The examined path maps a returned item set without demonstrated traversal of the full address population. Reproduce pagination and reconcile displayed totals. No global holder-count error quantified. |
| [Reflect page](https://github.com/Vitruveo/vitruveo-scope/blob/d75b01ea64f9fa241d02a5347c7fd568736853e0/src/app/(pages)/reflect/page.jsx) explicitly requests a 1 VTRU transfer to VIBE | Intended indexing transfer disclosed to the user; **not evidence of a hidden charge**. Evaluate whether indexing can be achieved without a transfer. |

These are source observations. The exact deployed frontend revision, live display totals and deployment parity were not established.

## Historical supply reconciliation — October 29–30

Do not add native VTRU, its wrapped representation and bridged BNB-chain VTRU as if they were independent issuance.

| Ledger | Dated research finding |
|---|---|
| V1 final native supply | Unavailable in the examined archive |
| V2 genesis native sample | 35,185,459.20 VTRU across 44 sampled addresses; not full supply |
| VTRU contract getter | 60,000,000 at genesis and examined Feb–Jun boundaries; returned zero after July upgrades in the later snapshot |
| wVTRU contract | Archived sample 1,053,514.98 at genesis, approximately 1,085,401.92 later |
| BNB-chain representation | Both totalSupply and tokenSupply returned 3,500,454.03000025 at block 130,532,665 on Oct. 29, 19:54:51 UTC |
| Full native supply / bridge backing | Not independently reconciled |

The archived VTRU contract getter is not a measure of all native VTRU. A zero value is not evidence the native chain has zero coins. Historical BNB archive requests for Feb–Jun failed; unavailable data must not be entered as zero. No conclusion about a claimed additional issuance amount is supported.

## Bridge and stablecoin responsibility

A bridge has source and destination representations, custody or lock/release accounting, operational authority, reserves where applicable and a recovery procedure. [PreTrend](https://www.pretrend.ai/) describes VUSD backed by USDT.b and settlement on Vitruveo; that is a published backing representation, not an independent reserve attestation. Identify the actual issuer, deployed token addresses, bridge obligations and backing/redemption terms. Distinguish payment stablecoin issuance from ordinary wrapped tokens.

September source-level concerns about bridge controls and accounting were not all independently retested in December. No exploited vulnerability, loss or reserve deficit is asserted. Sensitive details are retained for appropriate disclosure. Require matched deployed source, current authority and reserve statements, independent reconciliation, and safe retest.

**Reproduction:** compare the pinned Scope files above, query native balances and ERC-20 getters separately at specified blocks on chain 1490 and BNB chain 56, and obtain archive coverage for historical mint/burn and lock/release events. Use [Vitruveo RPC](https://rpc.vitruveo.ai), [explorer](https://explorer.vitruveo.ai) and [BscScan](https://bscscan.com). Historical private receipts are not a published complete supply audit.

**Further verification:** [Evidence and independent verification guide](../reports/EVIDENCE-GUIDE.md) · [Numbered public source register](../reports/SOURCES-2026-12-11.md). Sources retain their original observation dates and limitations; private historical records are not a complete public evidence export.
