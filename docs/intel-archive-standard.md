# Intel Archive — reusable standard (V1.6.0)
Approved baseline: Liberty Falls UAT V1.5.4, 2026-12-09; official integration commit 15e9752020a1c084135cc0e36519a356930ee0cc.
## Structure
- Separate map dossier attachment DOC 03 / Intelligence Archive, with permanent collection independent of Main Quest and Side Operations runs.
- Catalogue stable map-prefixed Intel IDs; validate names, category, count, actual prerequisites, in-game confirmation, individual screenshots, source links, optional narrative/spoilers.
- Three distinct category identities: Audio Logs (wave, green), Documents (paper, blue), Artifacts (inventory, ochre). Keep bilingual IT/EN and responsive PC/mobile.
- Permanent per-item found/date/note, unknown dates permitted; additive initial registration; explicit reset confirmations; validated independent JSON import/export. Keep storage keys and schema stable across releases. No automatic synchronization with game.
- Recovery Route: ordered map-specific phases, links to missing cases and prerequisite guides, distinguish permanent collection from current-run prerequisites.
- Shared Tactical Map: square A/D/R markers, collected checkmark, filters by category, case, missing, supplemental points; bidirectional case/map links. Respect validated map layers and positions, label approximate or variable locations; no calibration UI in official builds.
- Publication gate: census, procedures and visuals, route and map, final UAT, update homepage and dossier status only after validation. Preserve earlier guide data and backups.
## Liberty Falls baseline
18 Intel: 9 Audio Logs, 4 Documents, 5 Artifacts. Six recovery phases; 18 primary and seven supplemental map markers.
Storage: zombies-ee-hub:liberty-falls:intel:v1; backup schema: zcf-liberty-falls-intel/v1.
For Terminus and Citadelle des Morts, reuse the pattern but independently research counts, procedures, prerequisites, map coordinates, storage namespaces and schemas; do not copy Liberty Falls data or assume the same counts.
