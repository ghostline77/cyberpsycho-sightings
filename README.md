# Cyberpsycho Sightings

Six conventional Cyberpunk 2077 Cyberpsycho encounters, authored with the
standalone ghostline77 tools. This series is separate from the Goth Baddie test
quest in `ghostline77/test-quests`.

## Cast

| Character | Encounter | Combat direction | Rough location |
| --- | --- | --- | --- |
| [Mateo “Double” Rivas](characters/mateo_rivas.md) | Graveyard Shift | Heavy gunner and close-range strength | Freight yard, Northside |
| [Mara Voss](characters/mara_voss.md) | Friendly Fire | Rifle fire, cover and short relocations | Depot checkpoint, Arroyo |
| [Imani “Hush” Bell](characters/imani_bell.md) | Dead Air | Netrunning and pistol defence | Communications relay, Kabuki |
| [Leon “Receipt” Navarro](characters/leon_navarro.md) | Last Delivery | Fast knife pursuit | Delivery garage and ramps, Japantown |
| [Ruth Okonkwo](characters/ruth_okonkwo.md) | House Rules | Shotgun pressure at doorways | Condemned apartment block, Vista del Rey |
| [Elias “Orderly” Mercer](characters/elias_mercer.md) | Discharge Papers | Rifle and melee pressure | Closed treatment annex, Rancho Coronado fringe |

## Authoring sources

- `characters/*.character.json` are the current editable Character Builder projects.
- `characters/*.md` hold backstories, human details, visual direction and encounter concepts.
- `encounters/*.md` contain the six draft player walkthroughs, including dialogue,
  follow-up interactions and alive/dead reporting.
- [Series outline](planning/series-outline.md) defines the shared flow, case connections,
  proposed rewards, finale unlock and future acceptance scenarios.
- [Vanilla reference audit](planning/vanilla-reference.md) distinguishes investigation-led
  reveals from information follow-up after combat.
- [Location plan](planning/locations.md) contains the arena briefs and scouting policy.
- [Scouting shortlist](planning/scouting-2026-12-14.md) records six preferred sites,
  alternatives, rejected hostile sites and the checks still needed.
- [Candidate manifest](planning/scouting-candidates.json) preserves Game Scout IDs
  and saved camera coordinates.
- [Latest export receipt](planning/character-exports.json) identifies the reviewed source revisions and export jobs.

The character JSON is authoritative for the actual authored appearance and
equipment. The prose describes design intent; details such as keys, badges and
special implants are not necessarily implemented. Exact tactics and encounter
phases still need quest authoring and in-game checks.

## Current state

All six character projects have been authored and re-exported. Exported project
snapshots were checked against the saved inputs on 2026-12-11. Native resource
readback passed; in-game appearance, animation and combat remain unverified.

The first live scouting pass has a preferred candidate for each character, with
saved coordinates and views. Final site selection, ground placements, scene
graphs, playable quest manifests and an installable series package remain open.
The first walkthrough and dialogue drafts are ready for review; they are not
implemented quests. Coordinate GPU availability with the user before game access,
scouting, GPU previews or playtesting; respect any active GPU reservation.
Outdoor arenas are acceptable, and existing vanilla quest sites may use completion
gates. Reject locations with aggressive NPC reactions during scouting. Review the
preferred sites and resolve access, activity and AI checks before world authoring.

## Edit the characters

Use [Character Builder](https://github.com/ghostline77/character-builder) with this
repository's `characters` directory as its project store. With sibling tool and
catalogue checkouts, run from this repository:

```powershell
../character-builder/target/release/ghostline-character-builder.exe serve --catalogue ../items/dist/catalogue --projects ./characters --work ./work/character-builder --game 'path/to/Cyberpunk 2077'
```

Only one server can use the default port at a time. Configure the game path for
the local installation. Save changes through the builder, then review and commit
the changed character JSON here.

Generated archives, TweakXL YAML, previews, packing output and local Game Scout
captures belong under ignored `work/` or other ignored output directories.
Commit selected scouting findings and references in `planning/` after review.
Do not commit extracted game resources or generated install files.

## Tooling

Character authoring uses Character Builder and its Renderer/Refitter dependencies.
Location scouting uses [Game Scout](https://github.com/ghostline77/game-scout).
Quest production will use the standalone Quest Builder and Quest Core once a
suitable playable site is established. Keep tooling fixes in their owning repos.
