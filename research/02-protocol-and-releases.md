# 02 — Protocol, public source and release engineering

## Important December 11 correction: public development has occurred

The public [protocol repository](https://github.com/Vitruveo/vitruveo-protocol) default branch is main. The older reviewed commit [ba0ef28d](https://github.com/Vitruveo/vitruveo-protocol/commit/ba0ef28d9844b84cd114b638b541c241af33e345) was the baseline of the July–September review. On December 11 the main ref was independently read as **670a2a1edaaa6e83e845947cc96ac564fca39f0e**. [Compare both revisions](https://github.com/Vitruveo/vitruveo-protocol/compare/ba0ef28d9844b84cd114b638b541c241af33e345...670a2a1edaaa6e83e845947cc96ac564fca39f0e).

Two intervening public commits were identified:

| Date (UTC) | Published change description |
|---|---|
| Nov. 11, 2026 | [79306d56 — Surge release](https://github.com/Vitruveo/vitruveo-protocol/commit/79306d56df802b154e8d949fe32d970f9d8896ab): removal of IBC and Batch Send precompiles, state-changing precompile write protection, call-target handling, new protobuf and other protocol capabilities |
| Nov. 12, 2026 | [670a2a1e — Surge fixes](https://github.com/Vitruveo/vitruveo-protocol/commit/670a2a1edaaa6e83e845947cc96ac564fca39f0e): log-driven HOST delivery, RNG/Shuffle rework, ABI output and error handling fixes, passkey/multisig signature checks, content-credential certificates |

The comparison and changed-file list were retrieved. These are **source changes and commit descriptions**, not proof that every reported concern is fully resolved or that all production nodes run the revised code. The earlier statement that the protocol had not changed since January is **superseded**.

The [current version file](https://github.com/Vitruveo/vitruveo-protocol/blob/670a2a1edaaa6e83e845947cc96ac564fca39f0e/params/version.go) still identifies Geth 1.13.15-stable. Version text alone cannot distinguish these revisions.

## Rechecked source-level issue

The [public Go workflow](https://github.com/Vitruveo/vitruveo-protocol/blob/670a2a1edaaa6e83e845947cc96ac564fca39f0e/.github/workflows/go.yml) targets master for push and pull-request triggers, whereas the default branch is main. The fetched workflow also uses checkout@v2 and setup-go@v2. The public GitHub releases API returned an empty list on December 11. Other distribution or CI mechanisms may exist; neither observation proves no builds or production updates occur.

## Historical July–September review and remediation follow-up

Earlier research identified source-level concerns in Batch Send, HOST execution and resource controls, randomness, state-changing precompile boundaries, bridge authorization and release engineering. September 19 and November 3 follow-ups could not then identify public closure. **The November changes materially alter that assessment.** Recheck against the latest code, deployed binary and safe regression tests rather than repeating stale findings as current vulnerabilities.

Public-facing closure should identify affected revisions, repair commits, reproducible tests, release identity, activation evidence and independent retest. Security-sensitive details belong in responsible private disclosure, not in this library. This review has not performed live exploitation or deployment certification.

## Documented developer capabilities

The [developer hub](https://www.vitruveo.ai/developers) describes HOST, protocol smart contracts and MCP tools. The newer source includes file storage, protobuf, content credentials, passkeys and multisig work. See [HOST primer](https://www.vitruveo.ai/host-primer) and [current contract interfaces](https://github.com/Vitruveo/vitruveo-protocol/tree/670a2a1edaaa6e83e845947cc96ac564fca39f0e/contracts). A source interface or marketing description is not a guarantee of availability at a given deployed block.

### Development requirement

Publish a canonical versioned client, release notes, checksums, supported build/installation directions, dependency and security patch inventory, and compatibility/activation evidence. Independently test each advertised capability and migration-sensitive change. Keep source history and actual production identity separate.

**Further verification:** [Evidence and independent verification guide](../reports/EVIDENCE-GUIDE.md) · [Numbered public source register](../reports/SOURCES-2026-12-11.md). Sources retain their original observation dates and limitations; private historical records are not a complete public evidence export.
