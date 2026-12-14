# Rough location plan

These are provisional district and arena briefs. The
[2026-12-14 scouting pass](scouting-2026-12-14.md) records one preferred candidate
per character, weaker alternatives and rejected hostile sites, with saved camera
poses in [the manifest](scouting-candidates.json). They are not final world placements.
Compare further alternatives where the preferred site's remaining checks fail.
Use the [encounter walkthroughs and shared flow](series-outline.md) to understand
what each candidate must support. Confirm GPU availability before using Game Scout
and respect any active reservation.

Outdoor arenas are sufficient: enterable buildings are optional. Existing vanilla
quest sites are eligible, with our encounter gated on completion of the relevant
quest. Check post-quest world state and remaining activity before final selection.
Reject sites where NPCs react aggressively during scouting; a hypothetical future
completion gate does not rescue them for this shortlist.

| Character | District | Setting | Arena shape |
| --- | --- | --- | --- |
| Mateo | Northside, Watson | Freight depot or container yard | Long lanes with side passages |
| Mara | Arroyo, Santo Domingo | Fenced vehicle depot and checkpoint | Defended gate with two flanking approaches |
| Imani | Kabuki, Watson | Emergency relay or utility compound | Machinery maze and connected maintenance spaces |
| Leon | Japantown, Westbrook | Delivery garage or loading ramps | Compact pursuit loop with short elevation changes |
| Ruth | Vista del Rey, Heywood | Condemned residential block | Courtyard, doorways, stairs and covered corridors |
| Elias | Rancho Coronado fringe, Santo Domingo | Closed clinic or rehabilitation annex | Approach courtyard leading into tighter spaces |

## Mateo — Northside, Watson

Seek a freight depot or container-loading yard with room for sustained HMG fire.
Freight stacks should provide substantial cover and side routes that let V close
the distance. Mateo needs space to reposition without every route becoming a
straight charge. The loading accident happened here, so loading equipment and
an interrupted work shift should read naturally in the environment.

## Mara — Arroyo, Santo Domingo

Seek a fenced vehicle depot with a security checkpoint. Barricades and parked
vehicles should support disciplined rifle fire and short relocations. Provide
two viable flanking approaches. The gate and route through the compound must
read as the evacuation checkpoint Mara believes she is still defending.

## Imani — Kabuki, Watson

Seek an emergency communications relay or utility compound. Machinery and
equipment cabinets should break sightlines, with connected maintenance spaces
for retreats. A small upper platform is useful only if NPC navigation supports
it. Ground-level plant space is a good starting point; do not require a
non-enterable decorative building to become an interior.

## Leon — Japantown, Westbrook

Seek a delivery garage, loading ramps or service passage beneath commercial
buildings. Pillars, bends and short elevation changes should form a compact
pursuit loop. Avoid relying on long exposed lanes that let V resolve the whole
fight at range. The route should feel like a delivery circuit Leon cannot finish.

## Ruth — Vista del Rey, Heywood

Seek a condemned apartment block around a shared courtyard. Doorways, stairs
and covered corridors should let Ruth hold positions with the shotgun. Usable
ground-floor rooms are a bonus; the encounter may remain entirely outdoors.
The environment needs room for abandoned belongings and demolition notices.

## Elias — Rancho Coronado fringe, Santo Domingo

Seek a clinic or rehabilitation site with a courtyard and tighter service lanes,
supporting rifle pressure followed by close combat. Treatment rooms are optional;
an outdoor intake station and secured records case can support the same flow.
An existing vanilla facility may be reused after its quest completes. Its role in
CR-17 remains fictional to this series and should not rewrite the vanilla quest.

### Elias candidate A — Sequoia Street psychiatric ward service yard

Scouted at street height on 2026-12-14. Keep for comparison; not a final selection.
This is the site of **Gig: Cuckoo's Nest**. Require completion of that gig before
activating our encounter; resolve its actual runtime completion condition during
implementation (`quests/street_stories/santo_domingo/rancho_coronado/sts_std_rcr_02`
is the reference quest path, not a verified gate expression).

- Service yard: medical cases, carts and a van break the lane into cover positions.
  The street-facing opening provides an apparent approach and withdrawal route.
- Adjacent forecourt: steps, planters and benches offer a tighter second position.
  The camera traversed the yard at street height with collision enabled. Neither
  normal walking access nor NPC combat navigation has been validated.
- Civilians were visible at the entrance. Check their post-gig presence, other
  activity and potential combat spillover before choosing spawn boundaries.
- Place the proposed archive interaction in a secured outdoor records case and
  intake paperwork at a field desk. These are authoring proposals, not observed props.
  No interior access is required; visible doors have not been tested.

Game Scout location: `location_5891c18c729c455f97eacae55c6613fc`.
Saved camera positions (not NPC spawn or feet coordinates):

| View | Camera x, y, z | Viewpoint | Image |
| --- | --- | --- | --- |
| Service approach | 663.125, -1388.836, 29.290 | `viewpoint_61be77e9b8364f9d8929e872643462cc` | `image_f24220214b0b479992a3a1b73eae6888` |
| Combat lane | 643.125, -1388.812, 29.219 | `viewpoint_f50e198a80844ac0aa82b748c1cf92fe` | `image_2f5204c6572c4dc383fb3ef6c0bdd9ea` |
| Entrance forecourt | 643.113, -1398.812, 29.219 | `viewpoint_c8b59685e48b4cc190a8cc4e086bf6f8` | `image_4ade7de0133b46aba8ee8847e84c2840` |

The earlier Game Scout notes calling this reference-only due to the vanilla gig
are superseded by the user's approval to reuse quest sites with completion gates.

## Scouting handoff

Begin with Ruth and Elias. Evaluate outdoor layouts as well as usable interiors.
For each candidate, record:

- Game Scout viewpoint/capture identifiers and observed coordinates.
- Player approach, departure routes and visible encounter boundaries.
- Accessible geometry, cover, flanks and escape routes for the actor.
- NPC navigation and animation checks still required; flight access is not proof of walkable access.
- Existing quests, world activity, civilians, traffic and streaming concerns.
- Evidence-placement opportunities and the reason to keep or reject the site.

Keep local capture databases and bulk images under ignored `work/`. Commit the
chosen findings and durable references after review. Exact locations, encounter
ordering and any custom environment work remain undecided.
