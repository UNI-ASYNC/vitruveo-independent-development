# 03 — Validators, commercial node packages and independent operation

**[Read the dedicated node-operator progress and practical operating requirements page](13-node-operators.md).** The November ARM64 and Linode experiments represent positive independent operating progress within their tested limits.

## Dated published program

The [November 24 independent validator report](https://github.com/UNI-ASYNC/vitruveo-validator-report) records public terms and citations. The [November 3 review of the validator page](https://www.verticalfoundation.net/validators/) recorded a commercial grid of 100 slots: 25 claimed/active, 10 reserved and 65 open. These numbers are historical. The page's commercial active status means fully paid, not proven online or signing.

| Published tier at that time | Price | Published per-block reward | Other terms |
|---|---:|---:|---|
| Basic | 100 USDT | 1 VTRU | 10 VIBE; five-year maximum 315,360 VTRU |
| Super | 200 USDT | 2 VTRU | 10 VIBE; maximum 630,720; HOST and bridge notary eligibility |
| Hyper | 3,000 USDT | 2 VTRU | 10 VIBE; maximum 630,720; also PreTrend notary eligibility |
| Legacy | Separate category | Separate terms | Advertised staged 10,000 VTRU and 131,500 PreTrend VIP units |

These are historical published offers, **not audited payments, guaranteed earnings or present prices**. Earlier V1 node-purchase prices varied; there is no verified uniform sale price or aggregate proceeds in this review. The terms and purchase records of each generation must be reconciled rather than assumed identical.

## Distinct roles

- Block signers participate in consensus.
- A non-signing full node can synchronize and serve read-only queries.
- A public RPC/API service is a distinct operator role.
- HOST processing, bridge notary work, PreTrend oracle and notary work are separate capabilities or services. Commercial eligibility does not prove actual appointment or operation.

The reviewed Clique source and the sales reward schedule are distinct evidence. A commercial reward schedule does not establish an automatic block subsidy or actual payouts. Published reward funding, disbursements and entitlements need reconciliation. VIBE distribution and CoreStake staking are separate programs.

## Current governance evidence

Vertical Foundation's [public site](https://www.verticalfoundation.net/) describes itself as managing network operations and validator onboarding. That describes claimed responsibility; it does not establish independently controlled operators, current signer membership or the legal rights of individual purchasers.

V2 genesis carries one initial Clique signer address; later sampled blocks in October research showed additional signer addresses. The full current signer set, independent key custody and operator/host mapping remain unverified. Counting claimed slots, machines or sampled signer addresses as if interchangeable is incorrect.

## Independent node development — recommendations

Publish a supported node role matrix, hardware and operating-system baseline, guided setup with prechecks, synchronization and health verification, software update and rollback process, backups, recovery drills, independent RPC configuration and a node-owner handbook. Test on appropriately sized independent infrastructure. Multiple services running on one small host are not proof of independent operators or sufficient capacity.

These are proposals, not new official requirements. Existing technical assistance, deployments and participant identities remain private. No signing credentials or access to live operator systems is requested.

**Sources:** [Validator and hardware review](https://github.com/UNI-ASYNC/vitruveo-validator-report) · [Foundation validators](https://www.verticalfoundation.net/validators/) · [Clique source](https://github.com/Vitruveo/vitruveo-protocol/blob/670a2a1edaaa6e83e845947cc96ac564fca39f0e/consensus/clique/clique.go) · [Historical 2023 validator/DAO description](https://vitruveochain.medium.com/nearing-the-launch-of-mainnet-rc-1-vitruveos-testament-to-trust-and-transparency-20c31ec58061).

**Further verification:** [Evidence and independent verification guide](../reports/EVIDENCE-GUIDE.md) · [Numbered public source register](../reports/SOURCES-2026-12-11.md). Sources retain their original observation dates and limitations; private historical records are not a complete public evidence export.
