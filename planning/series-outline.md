# Series outline and shared encounter rules

Status: first review draft, 2026-12-14. These documents describe intended player
experience, not implemented quest graphs or confirmed runtime behaviour.

These drafts were prepared offline. Game launches, Game Scout sessions, GPU
previews and playtests require GPU availability; respect the user's active
reservations and wait for an explicit release when the GPU is reserved.

## Walkthroughs

| ID | Encounter | Player experience | Required follow-up before reporting |
| --- | --- | --- | --- |
| `cps001` | [Graveyard Shift](../encounters/cps001_graveyard_shift.md) | Direct heavy-gunner fight | None; no authored clue or pickup stage |
| `cps002` | [Friendly Fire](../encounters/cps002_friendly_fire.md) | Defended checkpoint | Recover the combat recorder |
| `cps003` | [Dead Air](../encounters/cps003_dead_air.md) | Netrunner fight amid interrupted calls | Restore the relay uplink; logs accompany the action |
| `cps004` | [Last Delivery](../encounters/cps004_last_delivery.md) | Courier confrontation and knife pursuit | None; inspecting the parcel is optional |
| `cps005` | [House Rules](../encounters/cps005_house_rules.md) | Explore an abandoned residence and encounter its superintendent | Recover the relocation ledger |
| `cps006` | [Discharge Papers](../encounters/cps006_discharge_papers.md) | Holdout in a closed treatment annex | Copy the case archive |

Investigation, item recovery and environmental storytelling are separate design
choices. Do not add a scanner checklist, shard or conversation to every encounter
just to make their stage lists match. The [vanilla audit](vanilla-reference.md)
explains the precedents and the limits of the available evidence.

## Series structure

The first five sightings can be completed in any order. The table gives a useful
presentation order, not a required route across the city. Completing a case means
resolving its boss, fulfilling that case's required follow-up, and sending Regina
the report. Merely entering an area or picking up a document is not completion.

The [location shortlist](scouting-2026-12-14.md) proposes completion gates for
reused vanilla quest sites. Those gates can delay an individual case's availability;
the first five still have no required order relative to one another. The exact
sites and native completion conditions remain unimplemented and unverified.

After the five reports, Regina identifies the closed annex and sends the lead
for Elias. Optional discoveries add report detail but do not lock the finale.
There is no requirement to spare a particular person to preserve the story.
This is a separate six-case series; do not silently change the base game's
17-sighting completion count or the original Psycho Killer reward requirements.

The provider is deliberately unnamed in this draft. `CR-17` is a provisional
contract/reference code, not a clinic name or a chosen world location. It links
employment referrals, service complaints and relocation records. Its repeated
appearance suggests a common contractor; the annex archive establishes what the
records actually have in common.

| Case | What its core route establishes | Optional detail |
| --- | --- | --- |
| Mateo | Regina's case-file follow-up explains implant financing and the cancellation of treatment, with a CR-17 referral. | Shift markings and abandoned equipment provide untracked environmental context. |
| Mara | The recorder preserves her civilian evacuation warning and a later incident reclassification. A treatment referral bears CR-17. | A longer audio fragment gives the voices of her missing squad. |
| Imani | Restoring the relay recovers a diagnostic fault log and the contractor's rejected service ticket. | Call fragments convey the human cost without being extra objectives. |
| Leon | Regina knows he was carrying medical supplies on a route connected to the provider. | The parcel and receipts show the dead recipient, spoiled medicine and continuing penalties. |
| Ruth | The relocation ledger names the treatment programme and residents who never signed a return record. | House notices and belongings show her relationship to the tenants. |
| Elias | The archive connects referrals and records adverse outcomes being reclassified as administrative failures. | An intake account adds his testimony, which remains distinct from documentary proof. |

The contractor exploited and concealed failures. The archive does not reveal a
single switch that caused six identical breakdowns. Each person's work, losses,
injuries and treatment history remain important. Nor does it establish that every
accusation Elias makes is true.

## Contact, discovery and combat

Regina handles briefing and reporting. Her brief can arrive on approach; receiving
or reading it must not be a prerequisite for the boss to react to V. If V enters
early, the quest should reconcile the already-reached stage rather than require
leaving and re-entering an invisible boundary.

Most targets have approach barks rather than formal conversation scenes. Leon
and Elias have short optional exchanges with an explicit leave choice. V may
attack early, interrupt or ignore those exchanges. Conversation is not a cure,
a combat-start button that must be pressed, or a reason to protect an otherwise
visible target from damage. The walkthroughs specify where leaving defers a fight.

Combat roles are intentions to test with native AI. Hacking, reflex bursts,
weapon switching, cover use and movement are not certified by a character loadout.
No mandatory health-threshold phases, supporting enemy waves, player-defeat scene
or custom nonstandard death continuation are required by this draft.

## Evidence and player knowledge

Only the required follow-up in the table gates a report. An optional shard must
never leave a hidden required objective unfinished. Reading a document is optional
for progress in this draft: recovery/copying lets Regina analyse the data. Picking
it up does not mean the player has read it or unlock dialogue that presumes they
understood its contents. Gate such commentary on inspection/read state separately.

Mandatory information must remain accessible if the target dies, is unconscious,
falls somewhere awkward, or was attacked before the intended reveal. Prefer a
fixed recorder, ledger or terminal over the boss's inventory. Confirm an accessible
fallback when selecting the site. No cyberdeck, hacking minigame or attribute
check is required to complete these follow-ups.

## Outcomes, reports and rewards

Use actual lethal versus defeated/incapacitated state, not weapon labels or a
single generic fight-finished flag. Enable the appropriate report after the
required follow-up. A target killed after incapacitation but before reporting
changes the report to the dead branch. Once a report is sent, it records the
outcome at handover; later world events do not pay or complete the case again.

The player-facing reporting choices are **Send report** and **Not now**. The
message body is supplied by the case and its actual outcome; this draft does not
offer a false "alive" report for a dead target. Not now preserves progress and
allows later reporting. Optional evidence can add the explicitly listed detail.

Both outcomes complete the case and advance the series. Regina wants survivors
and responds differently to deaths, but death does not erase recovered evidence.
Survivors are not promised an instant recovery. Do not require an unconscious
actor to speak or complete a post-fight conversation.

Provisional reward proposal: €$5,000 per reported case and €$10,000 once for
closing the series after Elias. The total is €$40,000. Both outcomes receive
the same contractual payment in this first draft; no unique weapon or exclusive
progression reward requires killing or sparing someone. These are review values,
not implemented balance. Ordinary loot and any additional rewards remain open.

After a report, complete the journal entry and award payment once. Defer world
cleanup until V has left a safe distance, preserving any still-available optional
material. Do not respawn a fresh living boss on return. Save/load, retreat and
re-entry must preserve completion, evidence and reward state.

## Review and production handoff

Review the dialogue, evidence text, outcome tone, finale unlock and reward proposal
before recording final voice work. Site selection still owns exact triggers,
routes, patrols, cover, evidence positions, boundaries and cleanup distances.
The first playable implementation should prove one complete case through reward
and cleanup before expanding all six. Character in-game checks are also pending.

For each implemented case, test direct arrival, early attack, interrupted speech,
retreat/return, both outcomes, delayed reporting, evidence recovered early,
incapacitation followed by death, and save/load before and after completion. These
are future acceptance scenarios, not tests performed during the GPU reservation.
