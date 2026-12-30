# Zombies Case Files — Intel Archive UI standard

Status: BO6 baseline and BO1 extension approved 10/12/2026; V1.9.1d1a UAT 13/13; Kino final integration V1.9.1d5 UAT 23/23, approved 10/12/2026; Kino map integration V1.9.1f4a UAT 21/21 approved 11/12/2026. Apply to all future titles and maps. Do not redesign common Intel components per title.

## Reference implementation
- Liberty Falls and Terminus: `lfi-board`, `lfi-icon`, `lfi-top`, `lfi-file`, `lfi-type-strip`, `lfi-found`, `lfi-box`, `lfside-procedure`.
- Citadelle: same collection dashboard and archive layout.
- Kino: `uat-v191d1a.html`, `kdtIntelVisuals`, `kdtIntelGraphic`, `kdtIntelVisual`; uses exact Liberty Falls SVG assets and type strips for common categories. CSS copied from BO6 and scoped to Kino. Complete Kino reference: `uat-v191d5.html`, `kdtRecoveryPhases`, `kdtRecoveryPlan`, `renderKdtIntel`.

## Visual taxonomy
| Type | Accent | Icon | Evidence strip |
|---|---|---|---|
| Audio Logs | #657e60 | Original BO6 waveform SVG | SIGNAL FILE, waveform |
| Documents | #587b9a | Original BO6 document SVG | ARCHIVE COPY, paper lines |
| Artifacts | #9b7840 | Original BO6 diamond SVG | EVIDENCE TAG, barcode |
| Film Reels | #555a48 | Film strip SVG | FILM RECORD, frames |
| Classified Locations | #4e6670 | Floor plan SVG | LOCATION FILE, plan motif |

Environmental Intel is an editorial grouping in BO1: documents and object evidence use their corresponding existing visual type. Do not imply official game categories where none exist. New categories must extend the same icon container, type strip and dossier card pattern.

## Page structure
1. Map dossier and Intel archive heading; official collection or editorial archive identified explicitly.
2. Collection dashboard: total progress, category tiles with live counters, search, category/status filters, next missing Intel, clear filters.
3. Initial bulk registration and independent backup (JSON export/import/reset), inside expandable sections.
4. Responsive grid of case files: ID and SVG icon, evidence strip, status, title, zone, visible registration checkbox and date, expandable procedure and personal notes. Opening a dossier stays on the same page.
5. Published procedures: requirements, relevant real gameplay screenshots only, operational steps, spoiler-controlled narrative, related operations and Tactical Map where available. Do not add video links or missing-image placeholders to new content. Do not reuse irrelevant screenshots.
6. Support tools and Recovery Route when applicable; separate personal permanent archive from match progress. No automatic permanent collection credit from run checklists. Approved Kino implementation: recovery phases cover all archive IDs once, show missing files by default with an optional all-files view, open case files inline, display match tracker/prerequisite status without requiring it to register permanent Intel, and distinguish random destinations or non-identifying reel slots from fixed locations. Phase count and ordering are map-specific; cross-map observations may be collected throughout a match. Tactical Map integration is explicitly planned until the shared map is available. Kino final reference: V1.9.1 (index.html at release commit 3b446d4ebacb9897017504715e4a9ecee07460db; approved UAT uat-v191f5.html). The 30 square Intel references cover all 13 files; A/D/R reuse BO6 and F/L extend the approved Film Reels/Classified Locations taxonomy. Shared random reel spots link to all three film files; permanent archive completion and match trackers remain independent. Calibrated positions are consolidated in source and no calibrator is included in the final release.

## Narrative context / spoiler — existing BO6 and Kino pattern

- Reuse the original `details.lfi-lore` with `summary`, then a nested `div.lfi-paper` or `div.lfi-exhibit` containing the existing small evidence heading and paragraph. Do not substitute generic `lfi-box` for narrative context.
- Documents and classified-location observations use `lfi-paper` (lined paper, blue left border); artifacts use `lfi-exhibit` (ochre evidence backing, dashed border). Keep the approved audio/film variants in the Kino reference. Reuse existing CSS and bilingual labels; do not redesign the background.
- Reference: approved `uat-v191f5.html`, `renderKdtIntel`, scoped selectors `#kinodoc .kdt-intel-standard .lfi-lore`, `.lfi-paper`, `.lfi-exhibit`. FIVE V1.9.2a2 user UAT 11/12/2026 identified the generic spoiler background as the only KO; correction a3 reuses these classes and was approved by Leonardo on 14/12/2026 (Complete Operations 20/20). FIVE V1.9.2c final UAT 18/18 approved on 14/12/2026, preserving the 13 editorial Intel files, independent permanent archive and Tactical Map integration. FIVE uses the existing taxonomy; musical telephones are Side Operations, not narrative audio logs. Final reference: uat-v192c.html, blob c611f03a4819ee2bf032ff8305429edb40556a38; release index.html commit 1766bdfc68a564130fa3cf55c8198b8df0bbd4c8.

## Compatibility
Preserve map-specific storage keys, item IDs, schema and prior approvals. IT/EN, mobile and desktop, accessibility, scoped styles, and regression UAT required. Use only categories that actually apply to the map. Any future deviations require explicit design review.


## Moon — final editorial reference (BO1-06, V1.9.6)

Accepted by Leonardo on 28/12/2026, following Complete Operations V1.9.6a1, Tactical Map V1.9.6b1 and Classified Armory V1.9.6c. Production reference: `index.html` at commit d9bed40d032ab85c0547d80791c2f2626199ecf4; approved UAT `uat-v196c.html`. Moon has 11 approved editorial Intel case files; keep the existing map-specific archive, IDs, permanence, recovery route, contextual spoiler styling and Tactical Map cross-references. The shared map contains 84 calibrated markers across four plans (all categories); Intel-specific references are an existing subset, not an additional marker count. The final release did not change Intel data or storage. Existing screenshot coverage was accepted by the user; no claim of exhaustive visual evidence or independent full mobile/EN/regression re-test. Refer to the current Project Standards Log handoff for verification evidence and continuation.


## Nacht der Untoten — Complete Operations (BO1-07, V1.9.7a)
Approved in full by Leonardo on 28/12/2026. Approved candidate: `uat-v197a.html`, blob ab4e09f30c1120111b38e1c00a50683fdc29b169, application commit cb6b8ec950552606b38384736076a1cd3072c0ec; GitHub Pages run 52277014362 success. Five editorial files (L01, D01, L02, L03, A01) use the existing location/document/artifact taxonomy, room-by-room Recovery Route and independent permanent registry. Musical interactions are Side Operations, not narrative audio or official collectibles. The approved IDs and storage keys are preserved. Tactical Map linkage remains planned in macro-UAT V1.9.7b; no coordinates or plan assets approved yet. User approval includes the UAT checklist, not unattended retesting.


## Nacht der Untoten — calibrated Tactical Map (BO1-07, V1.9.7b1)
Leonardo supplied the calibration JSON and requested removal of wall-buy/grenade and Undone barrel markers on 29/12/2026. Candidate `uat-v197b1.html`, blob 31fbbaee10a6aca695f6d70dbd646425e9ac8f4c, commit 8e8b4e1144c396474de826978e249c62a155552d. All five editorial Intel files retain their Tactical Map references; L02 shares radio/Box references, A01 shares the physical cabinet with Side 03, and L03 retains its near-coincident upper-floor reference. Exact user-calibrated positions preserved; the two upper-floor references can be selected independently via list/filter. 16 total map markers (all categories), two approved plans; no NDU calibrator or storage reset. Intel data and permanent registry unchanged. Undone procedure remains available without the removed map markers. This supersedes the earlier planned-link status, and is awaiting Tactical Map acceptance; not a production release.

## Nacht der Untoten — Armory integration UAT (BO1-07, V1.9.7c)
On 30/12/2026 Leonardo authorized continuing from V1.9.7b1 with “Procedi”; no separate numbered UAT verdict for b1 was supplied. Candidate `uat-v197c.html`, blob 13ce243d0641b373092daf5452f396bc74084864, commit b160fb5944f4d17a1a8e4450b974f42c6470f9ab. Armory reuses the already existing fixed-box marker (also linked to Intel L02), preserving all 16 calibrated markers and both approved plans. Five editorial Intel file IDs, content, Recovery Route, storage keys, independent permanent collection and prior links are unchanged. GitHub Pages live candidate verified HTTP 200 and same blob, no production promotion. Final Acceptance pending; see Project Standards Log for test evidence and limits.

## Nacht der Untoten — Final Release (BO1-07, V1.9.7)
Leonardo approved the complete final UAT V1.9.7c on 30/12/2026 («Approvo tutto»). Production `index.html` at commit acffac1d813418969942d4f0165f6bed97337ef4, blob df8be204ed0f926dc4149c604f067a7947eaae64, promoted from the approved `uat-v197c.html`. GitHub Pages live verified identical blob and browser dossier V1.9.7. All five editorial Intel case IDs, original archive and route logic, storage and independence are unchanged; exact 16 calibrated total map references (all categories) and two approved plans remain intact, including shared L02 and A01 references. No new Intel taxonomy, duplicate markers or calibrator. Targeted desktop verification completed; full mobile, backup/import/export and cross-map regression not repeated. See Project Standards Log for final evidence and handoff.

## Verrückt — Complete Operations UAT (BO1-08, V1.9.8a)
Candidate `uat-v198a.html`, commit cd6bcc6b4ba931f5e530223a54d2ab102128f499, blob 05a1a1397bc9196c48f472c38ff54d84c95d8038. 14 editorial environmental records: Classified Locations L01–L09, Documents D01–D04, Artifact A01. No official collectible system or Audio Logs claimed; ambient audio treated as location observations, intentional interactions in Side Operations. Eight-zone Recovery Route covers each ID once, excludes investigated by default, links to Survival power and related Side entries without dependencies. Permanent registry key `zombies-ee-hub:bo1:vct:intel:v1` segregated from Survival/Side and other maps; original icons/strips and backup normalization reused. Browser checked progress registration/date, route disappearance, undo, language and oven reference enlarged; static route/backup identity verified. Three BO1 screenshots verified, only relevant available references shown. Awaiting Leonardo's UAT; no Tactical Map linking yet. Production V1.9.7 retained.
