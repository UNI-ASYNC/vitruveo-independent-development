# Vitruveo independent development — public evidence and repair inventory

**Baseline: 11 December 2026.** A living factual inventory, not an audit, allegation, or official assignment. Statuses: **observed** (reproducible result at a stated date); **verification gap** (required evidence not established); **historical / retest** (older observation, not current outage); **proposal** (not deployed). No unpublished security details or private correspondence.

| ID | Status | Finding or work required | Evidence / closure |
|---|---|---|---|
| VTR-001 | Observed | Both legacy source repositories returned GitHub 404 on 11 Dec through the review connection. | [V1-era dev](https://github.com/Vitruveo/vitruveo-protocol-dev), [old](https://github.com/Vitruveo/vitruveo-protocol-old). Repeat unauthenticated check; supply accessible licensed archive or document limits. 404 does not prove deletion. |
| VTR-002 | Observed + verification gap | V2 block 0 and first block are accessible; historic V1 provenance and migration reconciliation not established. | [V1/V2 review](https://github.com/UNI-ASYNC/vitruveo-v1-v2-history). Supply V1 cutoff, snapshot, canonical V2 genesis, manifest, tooling and asset reconciliation. |
| VTR-003 | Verification gap | Public V2 version 1.13.15-stable at pinned commit; deployed build identity and patch coverage unverified. | [Pinned source](https://github.com/Vitruveo/vitruveo-protocol/blob/ba0ef28d9844b84cd114b638b541c241af33e345/params/version.go). Supply release manifests, build checksums, independent reproduction and patch inventory. |
| VTR-004 | Verification gap | Current validator roster, independent operators and consensus/update authority are not established by the baseline. | [Validator report](https://github.com/UNI-ASYNC/vitruveo-validator-report). Publish current authorized signer set, participation rules, and independent verification method. |
| VTR-005 | Verification gap | Ownership, license, control and liabilities of transfer perimeter not documented in reviewed public evidence. | [Ownership report](../reports/2026-12-11-ownership-and-control.pdf). Obtain legal records, asset/IP schedule, transfer authority, funding and liability allocation. |
| VTR-006 | Verification gap | VIBE issuer and economic obligations, staking continuity, stablecoin and bridge responsibilities require documented assignment. | [Ecosystem](https://www.vitruveo.ai/ecosystem), [Scope staking](https://scope.vitruveo.ai/staking/vtru). Preserve published terms; verify issuer, admin authority, balances, reserves and legal basis. No deficit or contract fault asserted. |
| VTR-007 | Verification gap | Historical artwork and NFT accessibility and V1/V2 asset reconciliation. | [Historical review](https://github.com/UNI-ASYNC/vitruveo-v1-v2-history), [Creator Vault description](https://vitruveochain.medium.com/vitruveos-creator-vault-smart-contract-feature-dfb480dcb2be). Reconcile token IDs, licenses, metadata and accessible files; quantify actual omissions. |
| VTR-008 | Historical / retest | Website links, redirects, navigation and developer entry points require a current reproducible audit. | Retest each endpoint with date, URL, expected destination, HTTP/browser result and public source. No current broken-link count asserted. |
| VTR-009 | Proposal | Repeatable node installation, update, recovery and independent RPC documentation. | [Validator report](https://github.com/UNI-ASYNC/vitruveo-validator-report). Produce tested runbooks and maintainer-reviewed patches. |
| VTR-010 | Verification gap | HOST, precompiles and feature compatibility against actual deployment. | [V2 source](https://github.com/Vitruveo/vitruveo-protocol). Use safe read-only calls and pinned expected results; distinguish absent UI from missing protocol capability. Sensitive findings privately disclosed. |

## Fresh read-only receipt — 11 December 2026

- Chain ID: 1490; reported head: 5,942,868.
- Genesis hash: `0xac64a02522c4da1c7641bce90ecd6af7ddf97445367d345ff0988764f288e442`.
- Genesis state root: `0x80123df67c2ebb103dbd10bff86c0e118a5949b7a516751d6b026de23d798ec2`.
- Block 1 hash: `0xe55d0e6c6d05aac815f51f6a44e5ac8f5b200c2dcf4ff3e35df017f902e72a11`; timestamp 1767265130 (2026-01-01 10:58:50 UTC).
- Reproduce via `eth_chainId`, `eth_blockNumber`, `eth_getBlockByNumber("0x0",false)`, `eth_getBlockByNumber("0x1",false)` at https://rpc.vitruveo.ai. A moving head is normal; historical hashes should match.
- GitHub repository metadata checks for both legacy locations returned 404; the pinned V2 version file was fetched successfully.

## Intake and closure

One record per independently reproducible issue. Include affected surface, source URL or commit/block, date, expected/actual behavior, safe reproduction, proposed repair, accountable maintainer (only if confirmed), and acceptance test. Distinguish evidence gaps and proposals from proven defects. No unverified issue total, debt amount, personal allegations, keys or confidential reports. Use private disclosure for security-sensitive findings. Close only after current retest and documented evidence.

See [publication standards](../PUBLICATION-STANDARDS.md).

## December 11 follow-up — research library

See [the consolidated public research library](../research/README.md). VTR-003 and VTR-010: [November source updates](../research/02-protocol-and-releases.md) are now confirmed, but deployment parity and regression closure remain unverified. VTR-006: [VIBE ERC-721 identity confirmed](../research/04-vibe-and-staking.md); existing staking and distributions must be treated as operating contract programs, not assumed missing functionality. VTR-008: [Scope public source observations](../research/05-supply-bridges-scope.md) include the supply constant, address response handling and disclosed Reflect transfer. Historical website defects require fresh retest. The ten initial workstreams are not a comprehensive issue count.
