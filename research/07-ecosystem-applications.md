# 07 — PreTrend and AI Wars: published architecture and observed activity

## PreTrend

**[Read the full positive November 9 exploratory launch test report](14-pretrend-test-report.md).** Five website endpoints and ten short feed-health checks succeeded, market windows advanced, wallet connection worked, and the forward swap produced the reported 0.990 VUSD post-swap balance. The destination receipt was independently retrieved again on December 11. The full paid-market settlement and reverse redemption were not tested in this session.


The [public protocol description](https://www.pretrend.ai/protocol/) was retrieved December 11 and redirects to the main site. It describes a statistical precompile in the Vitruveo client, off-chain feed collection and notary services operated by PreTrend, market contracts, VUSD and bridge services. PreTrend describes itself as running the marketplace and the Foundation as its developer. This is a documented separation between base infrastructure and application operation, not independent verification of every service, result, reserve or license.

A November 9 exploratory test recorded working public pages, a short successful feed-health sample, active display data and an observed forward swap outcome. Some market functionality was then described as under development. This is a dated test observation, not an assurance of present availability, oracle fairness or reverse redemption. The full private launch-test material and participant details are not published. Test current layout, quote clarity, live data, settlement and permitted access independently.

## AI Wars Trends — important correction

The earlier categorical inference that there were no on-chain bets or settlements was superseded by November 4 evidence. The archived user-executed 24-hour log scan covered blocks **5,288,262–5,305,542** (ending 16:52:54 UTC) of chain 1490, at [game contract](https://explorer.vitruveo.ai/address/0x269879505D6313Dde37b481C5F4124669638BF91).

| Recorded events | Count |
|---|---:|
| BetPlaced | 84 |
| GameResolved | 30 |
| Won | 21 |
| Burned | 27 |
| PrizeMinted | 31 |

Archived totals: 43,400 VTRU staked, 9,100 winning stakes returned, 34,300 sent to the dead address, and 4,550 separate credits awarded. A transfer to a dead address is not proof of a change in native supply. Credits are not a native VTRU payout. These are dated aggregate event results, not a full per-game audit.

### Sample transactions independently rechecked December 11

- [Earlier transaction](https://explorer.vitruveo.ai/tx/0x119de3266f256cdd9128aa25f4eef6378df9dd6ff515f80f567b7793c2f87d67): successful receipt at block 5,302,309, one log.
- [Settlement example](https://explorer.vitruveo.ai/tx/0xeb5af39ef87a6ad45da5862b8f362a0709728d9a508aeea8f40dbd8b78d7b0d8): successful receipt at block 5,302,329, twelve logs.

Both receipts returned the expected game-contract destination. This confirms the sample receipts are present and successful; the full 24-hour event scan was not replayed in December.

November 4 research identified V5 with Won/Refunded rather than the older Claimed payment event. It described return of the original winning native stake and a separate credit mechanism, rather than the earlier 150% native payout. This is a historical version observation, not a current reward promise. Successful settlement is not proof of external game result fairness, unique players or current regulatory authorization.

## Separate product responsibilities

Functional gaming NFTs, prediction-market contracts and blockchain infrastructure are different activities. The applicable gaming, consumer, commodities and securities analysis depends on each actual offering, jurisdiction, monetary prize and economic right. A public chain cannot be assumed responsible for an application operator's obligations merely because contracts run there.

Sources: [AI Wars](https://www.epicaiwars.com/) · [PreTrend](https://www.pretrend.ai/) · [SEC/CFTC interpretation](https://www.sec.gov/rule-release/33-11412).

## Regulatory reference and verification

[Official Federal Register text of SEC/CFTC Release 33-11412](https://www.govinfo.gov/content/pkg/FR-2026-03-23/html/2026-05635.htm) · [CFTC publication](https://www.cftc.gov/LawRegulation/FederalRegister/finalrules/2026-05635.html) · [Evidence and regulatory source guide](../reports/EVIDENCE-GUIDE.md). General authorities do not determine the legal status of a specific offering.
