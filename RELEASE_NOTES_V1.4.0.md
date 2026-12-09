# Zombies Case Files — V1.4.0
## Terminus Side Operations — Final Release (Approved)

**Release status:** APPROVED / RELEASED on December 9, 2026 (Europe/Rome).

**Baseline:** V1.3.6, UAT approved (7/7, no findings), December 8, 2026.

### Content retained and consolidated
- 20/20 complete Terminus Side Operations dossiers across Loot & Resources (7), Upgrades (5), Challenges (5), Secrets (2), and Music (1).
- 156 walkthrough/tracker checkbox elements and 52 original-source gameplay image references.
- Independent checklists, notes, counters, and case reset; existing Main Quest, Liberty Falls and Citadelle flows preserved.
- Existing Tactical Map base markers, two levels (surface and underground), and optional 20-pin Side Operations overlay preserved.

### V1.4.0 integration changes
1. The Terminus map dossier/archives now show DOC 02 as **Published**, not *Preview / In validation*.
2. Main Quest now links directly to the Side Operations support filter and to selected useful optional cases.
3. Side Operations has live category-level progress (7 / 5 / 5 / 2 / 1) and a Next Incomplete Case shortcut.
4. Every side dossier offers **Show on Tactical Map**; this selects its approximate zone marker, activates the overlay, and chooses the relevant map level.
5. The Side Operations backup feature exports a JSON snapshot and imports only on explicit user confirmation. Validation filters imported checkboxes, notes, and counters. The existing `zombies-ee-hub:terminus:side:v1` localStorage key is unchanged.
6. IT/EN labels are provided for new controls; all external gameplay image credits and links remain in place.

### QA status
- Static source checks passed: 20 unique dossiers, 52 gameplay screenshot refs, 156 checklist inputs, zero duplicate HTML IDs, valid JavaScript.
- Previous UAT stages V1.3.1 through V1.3.6 are approved.
- **V1.4.0 Final Acceptance Test APPROVED: 8/8 checks, no findings — December 9, 2026.**
- Verified in user acceptance: Terminus DOC 02 published status; Main Quest support flow; per-category dashboard; Next Incomplete Case; dossier-to-Tactical Map marker; underwater and two map levels; backup export/restore without progress loss; independent saves, real screenshots, IT/EN, desktop and mobile.
- The acceptance baseline is V1.4.0 as published at https://leonardocencini.github.io/zombies-ee-hub/uat-v140.html#terminus-side.
- Further changes require a new version and separate UAT; the V1.4.0 acceptance is closed.

### Guardrails
- Side quests remain optional; progress in the Main Quest and Liberty Falls is intentionally independent.
- Sea/Island Tactical Map pins represent approximate zones rather than exact variable spawn coordinates.
- Backup restore overwrites only Terminus Side Operations state and requires confirmation.
- Screenshot URLs refer to original third-party sources and use a visual fallback/link when loading is blocked.
