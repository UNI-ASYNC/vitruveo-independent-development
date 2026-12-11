# Vitruveo blockchain — technology and operating evidence

**December 11, 2026 | Independent six-month review**

## What works

- The public RPC identifies the EVM-compatible network as chain ID 1490. On December 11, read-only queries returned head 5,942,868 and accessible genesis and block-one headers. This is direct evidence of network activity at the time of testing.
- The Geth-derived public client is available. Its current main revision at review time, [670a2a1e](https://github.com/Vitruveo/vitruveo-protocol/commit/670a2a1edaaa6e83e845947cc96ac564fca39f0e), identifies version 1.13.15-stable.
- Two November Surge commits document meaningful engineering work: HOST delivery changes, randomness rework, precompile output and error handling, write protection, file storage, protobuf and content-credential capabilities. A public source comparison confirms these changes; individual deployed capabilities still require testing.
- Historical application receipts are retrievable. [PreTrend forward-swap receipt](https://explorer.vitruveo.ai/tx/0x8def3475c876785b33990132a2fb9facaf093b7e2c63a072d31a605755f2d6d6) and [AI Wars settlement sample](https://explorer.vitruveo.ai/tx/0xeb5af39ef87a6ad45da5862b8f362a0709728d9a508aeea8f40dbd8b78d7b0d8) were successfully retrieved on December 11.
- The VIBE contract directly reported ERC-721 support, and identifies itself as the Vitruveo Income Building Engine. Existing smart-contract applications are part of the technology assessment, not merely future plans.

## What requires verification or development

The historical V1-to-V2 state import is partly established; full transaction history and asset provenance are not reconciled. Exact live production versions, signer independence, upgrade authority, resource requirements, backup recovery, full advertised capability compatibility and security regression closure require further evidence. Working application transactions do not prove that every underlying function is ready or that governance is decentralized.

## Author's development assessment

Vitruveo's protocol-level computational capabilities and programmable application services are worth developing. Prioritize stable, reproducible infrastructure and independently tested developer interfaces over simply expanding the product list. This is an independent recommendation, not an official roadmap or a claim of completed work.

**Evidence:** [Chain history](01-chain-history.md) · [Protocol and releases](02-protocol-and-releases.md) · [Read-only receipt](../evidence/public-issue-inventory.md) · [VIBE and staking](04-vibe-and-staking.md) · [PreTrend](14-pretrend-test-report.md) · [Node operators](13-node-operators.md).

**Further verification:** [Evidence and independent verification guide](../reports/EVIDENCE-GUIDE.md) · [Numbered public source register](../reports/SOURCES-2026-12-11.md). Sources retain their original observation dates and limitations; private historical records are not a complete public evidence export.
