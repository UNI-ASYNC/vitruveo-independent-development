# 04 — VIBE is an NFT revenue-sharing system; staking is separate

## Directly rechecked December 11

Vitruveo Chain Tools read the public mainnet VIBE contract (chain ID 1490): [0x8e7C7f0DF435Be6773641f8cf62C590d7Dde5a8a](https://explorer.vitruveo.ai/address/0x8e7C7f0DF435Be6773641f8cf62C590d7Dde5a8a).

| Read-only function | Returned value |
|---|---|
| name() | Vitruveo Income Building Engine |
| symbol() | VIBE |
| supportsInterface(0x80ac58cd) | true (ERC-721 NFT interface) |
| totalSupply() | 33,453 |

These calls were latest-state views, not pinned to a single block. The supply getter is not a reconciliation of maximum authorized supply, lifetime minting, burned assets, reserved units, outstanding sale allocation or individual entitlements.

The [Foundation VIBE description](https://www.verticalfoundation.net/#vibe) and [ecosystem page](https://www.vitruveo.ai/ecosystem) describe income sharing and on-chain payouts. VIBE NFTs are therefore not ordinary artwork collectibles. The stated program routes ecosystem income through a distribution mechanism; the [Scope VIBE interface](https://scope.vitruveo.ai/assets/vibe) is the holder-facing entry point. The program's full current contribution terms (including third-party voluntary contributions), allocation schedule, funding, legal issuer and enforceability still need authoritative records. A voluntary donation is not necessarily a binding obligation.

## Historical source review

Earlier research of published VIBE and ValidatorRegistry code identified a 13%/87% split of native currency received by that particular VIBE source version, with 13% routed to the validator registry and the remainder allocated to community sharing. **Do not treat these percentages as a verified current payout rule.** The legacy [contracts repository](https://github.com/Vitruveo/vtru-contracts) returned 404 in the December 11 review; deployed bytecode/source and current configuration require confirmation. The historical observation is not evidence of incorrect payout.

## Staking

[Scope publishes a VTRU staking page](https://scope.vitruveo.ai/staking/vtru). Staking is an existing smart-contract program; it is not a hypothetical proposal or the same thing as validator block signing. Chain Tools lists CoreStake and other staking-related contracts in its registry. Existing terms, deposited balances, withdrawal rights, accrued rewards and contract permissions need to be preserved, not reinvented.

This report does not assert a staking fault, unfunded reward pool or missing reserve. Confirm current deployed contract addresses and rules from the live page and chain before calculating entitlements.

## Regulatory distinction

The [SEC/CFTC March 17 interpretive release](https://www.sec.gov/rule-release/33-11412), effective March 23, 2026, distinguishes digital collectibles from assets providing passive yield or rights to future business income. [Securities Act definition](https://www.law.cornell.edu/uscode/text/15/77b) includes participation in profit-sharing arrangements and investment contracts. VIBE presents a significant securities-classification question because of the stated economic rights. This is not a conclusive legal classification. The NFT standard and on-chain automation do not determine compliance.

Independent validator operation, protocol staking and commercial reward contracts must be analyzed separately. Identify the accountable issuer, original offering terms, continuing obligations and applicable registrations or exemptions. A transfer of blockchain governance alone does not solve them.

**Reproduction:** use read-only ERC-721 interface, name, symbol and totalSupply calls against the address above via [RPC](https://rpc.vitruveo.ai). Record the block for any future financial reconciliation. No wallet connection or transaction is required.

## Regulatory reference and verification

[Official Federal Register text of SEC/CFTC Release 33-11412](https://www.govinfo.gov/content/pkg/FR-2026-03-23/html/2026-05635.htm) · [CFTC publication](https://www.cftc.gov/LawRegulation/FederalRegister/finalrules/2026-05635.html) · [Evidence and regulatory source guide](../reports/EVIDENCE-GUIDE.md). General authorities do not determine the legal status of a specific offering.
