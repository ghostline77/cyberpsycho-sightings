# Vanilla Cyberpsycho structure: offline audit

Reviewed 2026-12-14 using saved journal exports, structural reports and decoded
quest resources. No game or GPU session was used. This is a design reference;
it does not certify current runtime behaviour or replace later playtesting.

## Findings that affect this series

The saved journal inventory covers 17 vanilla sightings. All 17 include an
information-search objective and shard/read follow-up markers. That does not mean
each one is a scanner investigation, that each marker means a physical shard,
or that investigating is required before combat. Journal listing order alone is
not runtime order.

| Example | Evidence in the saved resources | Design implication |
| --- | --- | --- |
| Lt. Mower (`ma_wat_kab_08`) | The sampled encounter supports direct scan/vision/attack/hit reveal. Its graph completes the neutralize objective before entering the search/read/report chain. | A direct fight can have post-fight information follow-up without a pre-fight clue puzzle. |
| Bloody Ritual (`ma_wat_nid_15`) | A dedicated investigation scene contains survivor/body searches, shard decryption, reveal and later report objectives. | Investigation-led presentation is a bespoke encounter structure. |
| Lex Talionis (`ma_pac_cvi_15`) | The saved reference describes a mixed community with the psycho, goons, droids and device interactions, plus follow-up. | Arena composition and devices can distinguish an encounter independently of clue hunting. |

Lt. Mower provides a particularly clear structural check: the fight-resolution
condition at node 26 feeds world manager 218, then journal node 60 succeeds the
neutralize objective. Its output enters condition 112. The false branch activates
the search objective at 115; subsequent paths reach the shard/read and report
objectives at 120/122/123. This supports the post-fight placement of those steps;
it does not prove every branch of the encounter was exercised in game.

Evidence, phone reporting, rewards and cleanup are surrounding quest composition,
not an automatic requirement of the named-boss combat block. Our decision to
omit a pickup stage for Mateo and make Leon's parcel optional is an authored variation; it is
not a claim that the audited vanilla journals have no information follow-up.

## Coverage

Journal entries inspected: Bloody Ritual; Demons of War; Discount Doc; House on
a Hill; Letter of the Law; Lex Talionis; Lt. Mower; On Deaf Ears; Phantom of Night
City; Seaside Cafe; Second Chances; Six Feet Under; Smoke on the Water; The Wasteland;
Ticket to the Major Leagues; Under the Bridge; Where the Bodies Hit the Floor.

The detailed lifecycle comparison comes from the existing three-encounter
reference, with an additional direct node inspection of Lt. Mower. This pass
does not claim a fresh complete graph trace of all 17 sightings.

## Audit inputs

Existing Ghostline workspace references, read without modifying them:

- `docs/reference/vanilla-cyberpsycho-encounters.md`
- `docs/reference/vanilla-quests/gigs.md`
- `docs/reference/vanilla-quests/deep-dives/all-quests/base-ma_wat_kab_08.md`
- `docs/reference/vanilla-quests/deep-dives/all-quests/base-ma_wat_nid_15.md`

The directly inspected Lt. Mower graph is the decoded copy under the sibling
workspace dataset `datasets/quest-test-entrypoints-20261211/raw/`, with game depot
path `base/open_world/minor_activities/watson/kabuki/ma_wat_kab_08/ma_wat_kab_08_phase.questphase`.
The Bloody Ritual phase and investigation scene are identified in the saved
structural reports. Do not copy native game resources into this repository.
