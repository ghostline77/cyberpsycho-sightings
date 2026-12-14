# Cyberpsycho Sightings agent guide

- Work from this repository root. Use the standalone ghostline77 tools.
- `characters/*.character.json` are the authoritative editable character inputs.
  Preserve existing revisions and appearances when importing; use Character
  Builder's revision checks for subsequent saves.
- Keep character backstories and encounter concepts in their matching Markdown briefs.
  Treat visual direction as intent, not proof that every accessory is implemented.
- Keep district and arena decisions in `planning/locations.md`. Use Game Scout
  to validate exact locations before authoring world placements.
- Outdoor arenas are acceptable; interiors are optional. Vanilla quest sites may
  use completion gates, but reject sites with aggressive NPC reactions during
  scouting. Keep rejected sites separate from the preferred shortlist.
- Keep generated previews, exports, extracted resources and local captures in
  ignored output directories. Do not commit native game binaries.
- Changes to the builder, renderer, refitter or scout belong in their own repos.
- Offline preview, serialization and package checks do not establish in-game
  appearance, navigation, combat, streaming or save/load behaviour.
- This is a conventional Cyberpsycho series, independent of the adult Goth Baddie
  test quest. Do not import its narrative or interactions.
- Respect the user's GPU reservation. Do not launch or control the game, run GPU
  previews, or playtest until the user explicitly says the GPU is free. Offline
  text authoring, saved-resource inspection and CPU-only repository checks can continue.
