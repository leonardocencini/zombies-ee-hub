# Terminus Intel Archive — Design Review 01
2026-12-09 — PROPOSTA / in attesa di approvazione. Baseline Liberty Falls V1.6.0 approvata; nessuna modifica al sito.
## Censimento (ID interni proposti, ordine categorie del menu)
| ID | Tipo | Titolo | Zona | Prerequisito |
|---|---|---|---|---|
| TM-INT-01 | Audio | Code Words | Bio Lab | Post-Nathan |
| TM-INT-02 | Audio | Pleasing Results | Security Overlook | Apertura area |
| TM-INT-03 | Audio | Working Theory | Living Quarters | Accesso area |
| TM-INT-04 | Audio | Ship Manifest Destiny | Control Center | Accesso area |
| TM-INT-05 | Audio | Food for Thought | Mess Hall | Accesso area |
| TM-INT-06 | Audio | Tougher Than She Looks | Holding Cells / Maglev | AMP e Pack-a-Punch |
| TM-INT-07 | Audio | The Hard Way | Interrogation Rooms | Accesso area |
| TM-INT-08 | Audio | Surveyor Says | Temple Island | Barca |
| TM-INT-09 | Audio | Red Tape | Sea Caves | Accesso area |
| TM-INT-10 | Audio | Noble Purpose | Mining Tunnels | Accesso area |
| TM-INT-11 | Audio | Listen… | Sea Tower | Accesso area |
| TM-INT-12 | Audio | Numbers and Faces | Shipwreck | Barca |
| TM-INT-13 | Audio | Doctor’s Orders | Communications | Accesso area |
| TM-INT-14 | Audio | Damning Evidence | Shipwreck / area Node Connectors | Post-Nathan |
| TM-INT-15 | Audio | I Hope You’re Watching | Seaside Path | Accesso area |
| TM-INT-16 | Audio | Onboarding | Bio Lab | Accesso area |
| TM-INT-17 | Document | On the Horizon | Gun Platform | Attivare Void Cannon Trap |
| TM-INT-18 | Document | What Have You Done? | Docks sotto Sea Tower | Post-Nathan; pesci, circa 10; verificare soglia |
| TM-INT-19 | Document | Subject File #398 | Castle Rock Island (preferita); Crab Island (fonte discordante) | Shovel; posizione da verificare |
| TM-INT-20 | Document | Subject File #511 | Crab Island | Shovel |
| TM-INT-21 | Document | Subject File #272 | Crab Island (preferita); Temple Island (fonte discordante) | Shovel; posizione da verificare |
| TM-INT-22 | Document | Subject File #704 | Temple Island (preferita); Castle Rock Island (fonte discordante) | Shovel; posizione da verificare |
| TM-INT-23 | Document | Uniquely Qualified | Security Overlook / Watchtower | Esplosivo |
| TM-INT-24 | Document | Last Minute Transfer | Mess Hall | Esplosivo nel cestino blu |
| TM-INT-25 | Document | Innovative Technology | Sea Tower | Energia; colpire documenti |
| TM-INT-26 | Artifact | Hard Drive | Tentacle Trap corretta, variabile | Beamsmasher nella run; TM-05 |
| TM-INT-27 | Artifact | Keycard | Bio Lab / fondale | Post-Nathan; TM-06 |
| TM-INT-28 | Artifact | DRI-11 Beamsmasher | Research Office o ottenimento alternativo | Ottenere arma; TM-02–04 |
| TM-INT-29 | Artifact | Limb Regrowth Specimen | Bio Lab / piano sopra Melee Macchiato | Accesso area |
| TM-INT-30 | Artifact | Talisman | Crab Island / forziere | Treasure Hunter TM-SE-13 |
## Recovery Route (proposta; percorsi combinabili)
1. Apertura superficie (8): TM-INT-02, TM-INT-03, TM-INT-04, TM-INT-05, TM-INT-07, TM-INT-13, TM-INT-23, TM-INT-24
2. Energia e sotterranei (9): TM-INT-06, TM-INT-09, TM-INT-10, TM-INT-11, TM-INT-15, TM-INT-16, TM-INT-17, TM-INT-25, TM-INT-29
3. Isole, scavi e relitto (6): TM-INT-08, TM-INT-12, TM-INT-19, TM-INT-20, TM-INT-21, TM-INT-22
4. Beamsmasher e Hard Drive (2): TM-INT-28, TM-INT-26
5. Nathan e Bio Lab (2): TM-INT-01, TM-INT-27
6. Recuperi post-Nathan (2): TM-INT-18, TM-INT-14
7. Treasure Hunter (1): TM-INT-30
Combinare scavi e isole con Beamsmasher e Treasure Hunter quando utile. Il percorso deve includere prerequisiti della run anche quando l'Intel corrispondente è già registrato; nessun completamento automatico della collezione. Il boss finale Patient 13 non è richiesto per i 30 Intel censiti.
## Integrazione
DOC 03, 16 audio / 9 documenti / 5 reperti; filtri e note, data facoltativa, import iniziale additivo, reset indipendente, export/import JSON. Namespace proposto zombies-ee-hub:terminus:intel:v1; schema zcf-terminus-intel/v1. Route #terminus-intel e #terminus-intel/01–30.
Riutilizzare cartina superficie/sotterranei e filtro subacqueo; marker A/D/R quadrati, marker per area variabile distinti da posizioni fisse; selezione per Intel, categoria, mancanti, livello e punti supplementari. Nessun numero definitivo di marker supplementari prima della verifica.
Collegamenti Main Quest TM-01, TM-02–04, TM-05, TM-06, TM-07. Side Operations TM-SE-06 (Void Cannon Meteor, metodo opzionale per Beamsmasher), TM-SE-08 (Oxygen Tank), TM-SE-11 (Fish Perkaholic: non confondere con il documento), TM-SE-13 (Treasure Hunter).
## Roadmap proposta
V1.6.1 framework; V1.6.2 audio 01–08; V1.6.3 audio 09–16; V1.6.4 documents; V1.6.5 artifacts; V1.6.6 route/map; V1.7.0 final release. Ogni blocco UAT separato.
## Open points
Tre Subject Files hanno assegnazioni di isola discordanti tra Gameranx e Dark Aether Archive/Zombies Codex. Le assegnazioni preferite non costituiscono coordinate validate; verificare con screenshot/video in-game. Code Words: usare post-Nathan come prerequisito conservativo. What Have You Done?: Sea Tower dopo Nathan, verificare soglia e punto esatto. Confermare disponibilità per modalità Directed prima di prometterla. Screenshot reali e coordinate da validare nello sviluppo, non ancora inseriti.
## Fonti
- https://gameranx.com/features/id/516782/article/black-ops-6-zombies-all-terminus-intel-locations/
- https://darkaetherarchive.com/maps/terminus
- https://www.zombiescodex.com/black-ops-6/terminus/
- https://callofduty.fandom.com/wiki/Terminus_(Zombies)/Intel
- https://www.youtube.com/watch?v=DdYko67CjbY
