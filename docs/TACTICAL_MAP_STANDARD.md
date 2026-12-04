# Zombies Case Files — Tactical Map Standard

Approved 2026-12-04; applies to all future guides, starting with Guide 003 (Citadelle des Morts).

## Required release checklist

- Use actual game Tac-Maps, with source attribution and all relevant floor/layer selectors; no schematic substituted for the actual map.
- Include independent toggle categories: named zones; each physical perk machine and Der Wunderfizz where applicable; every documented Mystery Box spawn; Pack-a-Punch (distinguish moving machine positions); Arsenal and Crafting Tables; main-quest objectives and components. Additional categories when relevant.
- Distinct colours and symbols; legible legend, accessible marker names, selectable POI details, linked guide steps, search, zoom, fullscreen where supported, and area filters.
- Identify fixed versus conditional/spawn-dependent locations, including round thresholds. Never imply active Mystery Box detection.
- Source each location. Never invent undocumented spawns or claim exhaustive coverage when evidence is incomplete. Record the missing locations explicitly and link a reference map when available.
- Treat coordinates as approximate until calibrated against gameplay or a reliable map. Offer manual calibration; preserve stable pin IDs and previous saved coordinates when expanding a map. Store map calibration separately from run state, with independent reset.
- Maintain IT/EN parity, mobile legibility, and map usability without changing an approved visual baseline.
- UAT: verify imagery, levels, each category, marker selection/details/step links, search, zoom, fullscreen, calibration persistence and regression of existing guide features. Record remaining limitations before release.

## Terminus V1.0.13 status

74 pins: 19 zones, 9 perk machines including Der Wunderfizz, 3 documented Mystery Box spawn positions (partial), 2 positions of the same Pack-a-Punch machine, 6 documented Arsenal/Crafting Table locations (not proven exhaustive), 35 quest POIs including the 3 buoys. Initial coordinates are approximate. Existing 22 pin IDs and local calibrations are preserved. User acceptance of added categories pending.

## Unified visual grammar (V1.0.14)

Use the existing Liberty Falls style consistently across maps: circular markers with dark outline and dark, bold glyph; highlighted outline on selection. Zone names use dark olive rectangular labels with light text. Individual perk glyph and fill are invariant across maps:

| Perk | Glyph | Fill |
|---|---|---|
| Juggernog | J | #e65a54 |
| Quick Revive | QR | #58a9ed |
| Stamin-Up | SU | #ebaf46 |
| Speed Cola | SC | #49b66d |
| PhD Flopper | P | #a174e6 |
| Melee Macchiato | MM | #a85bce |
| Deadshot Daiquiri | DD | #d2c5a9 |
| Elemental Pop | EP | #e88dbd |
| Der Wunderfizz | W | #dce2e5 |

Mystery Box: ? / #e8c66c; Pack-a-Punch: ↑ / #b593e5; Arsenal/Crafting Table: A / #79bd84; main-quest POI: E / #83c9e6. Display individual perk symbols in the legend. Keep existing calibration IDs and coordinates stable when restyling. Where zone labels are dense, default their category to hidden; keep user-accessible toggle. V1.0.14 is a visual harmonisation, not a location-coverage expansion; existing location limitations remain.

## Production interface (approved 2026-12-04)

Marker calibration is a development/UAT feature only. Keep it available until the map is explicitly approved. On release, remove the public calibration controls from both guides and future guides, but keep rendering saved coordinate corrections and approved baseline coordinates. Do not clear calibration storage or change existing IDs. Before release, export/incorporate any user-corrected coordinates that should become the shared baseline; browser-local edits cannot be retrieved by the repository. V1.0.15 adds one approximate Pack-a-Punch marker at Holy Falls Church, with the same purple arrow as Terminus; it requires positional confirmation in UAT.

## V1.1.0 release — 2026-12-04

Both maps approved by the user. Public calibration controls removed; existing local corrections are rendered read-only and baseline coordinates and marker IDs are preserved. Terminus and Liberty Falls are now published. Remaining coordinate/coverage limitations still apply: no claim of pixel-verified placement or exhaustive Mystery Box / Arsenal coverage. Browser-local corrections are not automatically incorporated into the shared baseline.
