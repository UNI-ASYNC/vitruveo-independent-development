# Vitruveo public remediation status — September 19, 2026

**Public edition prepared December 11, 2026 from the historical September 19 report and November 3 source cross-check.** This is a non-sensitive account of the original assessment, with later corrections. It is not a release of the original PDF or a current security certification.

## Historical assessment

The July 15 protocol review and July 26 Scope/bridge supplement identified development and verification requirements. The September 19 follow-up reviewed public source and service descriptions. No production exploitation, destructive testing or asset movement was performed. At that time the public protocol head was ba0ef28d9844b84cd114b638b541c241af33e345 (January 25), and the Scope head was e89a125016be7bb20331039b0671bf1c5d30bc60 (August 7). The reviewer found no sufficient public finding-by-finding closure record for the original items. This was not proof that private development did not exist.

## Workstream record and December update

| Historical workstream | September assessment | December interpretation |
|---|---|---|
| Protocol custom functionality and precompile correctness | Source-level concerns; public remediation not established | November Surge changes include removal of some precompiles and fixes to others; perform safe regression verification against actual deployment. |
| HOST behavior, operational security and resources | Design and operational review required | November source revisions changed webhook delivery; check deployment and closure separately. |
| Randomness and state-changing execution boundaries | Independent verification and testing required | November changes are documented; no present vulnerability is inferred from the old report alone. |
| Release and CI | Public release/verification evidence incomplete | December recheck found public workflow branch mismatch and empty GitHub releases list; other release mechanisms may exist. |
| Scope/bridge custody, authorization and accounting | Source-level concerns and incomplete assurance | Verify current deployments, authorized controls, custody and reserves. No loss, exploitation or deficit is asserted. |
| Scope supply and indexing | Hard-coded supply and address response handling questioned | December pinned source still contains the 500-million constant and item mapping; these are source observations, not independently quantified UI errors. |
| Scope Reflect | 1 VTRU transfer intended to trigger indexing | December source explicitly discloses the transfer to the user. It is not evidence of a hidden fee. |
| Staking and contract registry | Historical status and disclosures require reconciliation | Existing smart-contract staking is recognized; no staking failure is inferred. |
| Explorer observability | Historical display discrepancy | December RPC evidence shows an active network; current explorer/browser retest remains separate. |
| Ownership and governance | Public stewardship claims not sufficient to prove legal title or control | Legal and financial perimeter, independent technical control and transfer instruments remain required. |
| PreTrend | Meaningful product development, not proof of protocol remediation | November exploratory tests produced positive results; see dedicated public report. |

## Correction and acceptance standard

The earlier claim that protocol source remained unchanged since January is superseded by the November 11 and 12 public commits. The earlier July interpretation of an in-place migration is superseded by October proof-checked V2 genesis observations. The historical finding statuses cannot be used as a current defect count.

For each remaining concern, identify the affected revision, responsible maintainer if established, patch, regression test, deployed binary/contract identity and independent closure evidence. Detailed unresolved security findings remain in appropriate private disclosure channels. No unauthorized testing is requested.

Public sources: [protocol and comparison](../../research/02-protocol-and-releases.md) · [Scope observations](../../research/05-supply-bridges-scope.md) · [PreTrend test](../../research/14-pretrend-test-report.md) · [public repair inventory](../../evidence/public-issue-inventory.md).
