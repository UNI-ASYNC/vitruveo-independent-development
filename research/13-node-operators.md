# Node operators — practical progress and development requirements

**Independent review | November–December 2026 observations**

The purpose of this page is to recognize practical work by independent operators and identify what they need to operate, maintain and recover their own infrastructure. Commercial node purchases, technical node roles and actual consensus participation are separate questions.

## Positive operating evidence

| Pilot | Recorded result | Evidence boundary |
|---|---|---|
| ARM64 read-only V2, November 18–19 | Operator reported successful Geth 1.13.15-stable build at commit 670a2a1e, verified snapshot checksum, matching V2 genesis, active service and two peers | Operator-supplied observations; sustained synchronization, signing and entitlement not independently established |
| Linode read-only pilot, November 24 report | Local Geth build completed, snapshot extracted, chain ID verified and local block database loaded | Peer discovery and sustained synchronization not yet proven in that dated report; not an accepted validator |
| Existing V1 infrastructure, November 18–19 | Older client and advancing local block height reported | Preservation lead; independent replay and consistent signer-set verification required |

The Linode pilot used 4 shared vCPU, 8 GB RAM and 160 GB SSD, with a roughly 4.5 GB imported snapshot. That was an experiment, not a production sizing recommendation. Snapshot size is not eventual archive size.

Independent operators have demonstrated useful progress. Their efforts should not be discounted merely because the broader governance and commercial questions remain unresolved. No names, private infrastructure addresses, credentials or private screenshots are published here.

## Distinguish the roles

- A read-only full node follows the ledger without signing blocks.
- A validator requires authorized signing rights and secure key custody.
- RPC/API, archive, seed and sentry roles have different resource and service requirements.
- HOST processing, bridge notary and PreTrend services are separate from consensus. Eligibility in a node package does not prove appointment, live operation or payment.

## What would make independent operation sustainable?

1. One supported, reproducible installation process, including verified artifacts, sync, health checks and recovery.
2. Hardware targets validated under actual workloads, with RAM, storage growth, network and uptime measurements; avoid assuming densely packed processes equal independent infrastructure.
3. Non-signing read-only pilots before live validator activation; independent endpoint and backup testing.
4. Transparent authorized signer inventory and published admission, maintenance, update and governance procedures.
5. Clear separation of original V1 and V2 node entitlements and reward accounting.
6. A practical operator handbook and independent RPC capability.

These are development recommendations, not commitments by individual operators or a claim that these functions are entirely absent.

**Sources:** [November 24 validator and node review](https://github.com/UNI-ASYNC/vitruveo-validator-report) · [Published hardware and pilot comparison](https://github.com/UNI-ASYNC/vitruveo-validator-report/blob/main/hardware-comparison.md) · [Current protocol source](https://github.com/Vitruveo/vitruveo-protocol) · [Published validator terms](https://www.verticalfoundation.net/validators/). See also [commercial terms and roles](03-validators-and-nodes.md) and [V1 preservation](01-chain-history.md).

**Further verification:** [Evidence and independent verification guide](../reports/EVIDENCE-GUIDE.md) · [Numbered public source register](../reports/SOURCES-2026-12-11.md). Sources retain their original observation dates and limitations; private historical records are not a complete public evidence export.
