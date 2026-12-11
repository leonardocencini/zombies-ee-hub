# Zombies Case Files — Registro standard di progetto
Versione registro: 1.0 — 10/12/2026
Stato: baseline consolidata da UAT e decisioni approvate. Repository: leonardocencini/zombies-ee-hub.
Questo registro è la fonte di continuità tra chat. Leggerlo prima di ogni sviluppo; non reinterpretare gli standard approvati. In caso di conflitto prevale l'ultima decisione esplicita di Leonardo. Aggiornare questo registro dopo ogni nuovo standard approvato (non a ogni semplice patch).

## 1. Navigazione e identità — ZCF-STD-01
- Identità Intelligence Desk / archivio noir: Home, archivio titoli, cartelle delle mappe, fascicolo aperto e documenti di guida. Livelli visivi distinti ma coerenti.
- Home: soltanto Esplora titoli e Archivio Wonder Weapons; niente scorciatoie a mappe/guide specifiche.
- Archivio titolo: ricerca, cartelle individuali, nessun raggruppamento DLC nel Black Ops originale; foto e graffetta coerenti, senza doppia cornice.
- Dossier mappa: sezioni pertinenti al gioco, stato reale (pianificato/UAT/pubblicato), navigazione di ritorno. Non inventare una Main Quest per mappe che non ne hanno una; Dead Ops Arcade trattato separatamente.
- Non cambiare estetica o struttura consolidata senza esplicita approvazione. Riutilizzare componenti e pattern esistenti.

## 2. Main Quest / Survival — ZCF-STD-02
- Liberty Falls V1.0.0, Terminus V1.0.11, Citadelle: baseline procedurali di riferimento.
- Macrostep e sottopassaggi ordinati, checklist, prerequisiti, strategie Solo/Co-op e solver/tracker specifici quando pertinenti.
- Modalità Supporto Main Quest per operazioni collegate; non duplicare strumenti o imporre side quest facoltative.
- Per mappe survival senza Main Quest usare Survival Operations (corrente, perk, teletrasporto/Pack-a-Punch, trappole, preparazione), come Kino V1.9.1b1.

## 3. Side Operations — ZCF-STD-03
- Baseline Liberty Falls V1.3.0, Terminus V1.4.0, Citadelle V1.5.0; Kino V1.9.1c3.
- Fascicoli numerati indipendenti, categorie, dashboard con avanzamento e contatori, ricerca, filtri, prossimo fascicolo incompleto.
- Apertura a tendina nella stessa pagina, non nuova pagina per ogni side quest. Procedura, condizioni, ricompensa, screenshot pertinenti, checklist e appunti; solver o tracker solo se utili.
- Collegamenti con Main Quest/Survival e Tactical Map condivisa; progressi separati e reset/backup circoscritti.

## 4. Intel Archive — ZCF-STD-04
- Baseline Liberty Falls V1.6.0, Terminus V1.7.0, Citadelle V1.8.0, Kino V1.9.1d5 (Intel Archive completo, 23/23 UAT approvati; standard visuale V1.9.1d1a).
- Riferimento tecnico obbligatorio: docs/INTEL_ARCHIVE_STANDARD.md. Componenti BO6 lfi-board, lfi-icon, lfi-top, lfi-file, lfi-type-strip, lfi-found, lfi-box, lfside-procedure.
- Audio Logs verde #657e60: onda sonora SVG e Signal File; Documents blu #587b9a: foglio SVG e Archive Copy; Artifacts ocra #9b7840: diamante SVG ed Evidence Tag con barcode. Riutilizzare gli SVG originali, non emoji o nuove icone per gli stessi tipi.
- Estensioni BO1 approvate: Film Reels #555a48, pellicola e fotogrammi; Classified Locations #4e6670, planimetria. Environmental Intel è raggruppamento editoriale: usare identità Documents/Artifacts quando pertinente.
- Dashboard, categorie e contatori, ricerca nome/codice/zona, filtri stato e categoria, azzera filtri, prossimo Intel mancante, registrazione iniziale multipla e backup a tendina.
- Griglia di fascicoli con ID, icona, fascia identificativa, stato, titolo, zona, spunta visibile e data, apertura a tendina, note. Procedure con requisiti, screenshot reali, passi, contesto narrativo/spoiler, collegamenti pertinenti e Tactical Map.
- Distinguere collezione ufficiale da archivio personale editoriale; BO1 non ha la collezione ufficiale BO6. Progressi permanenti indipendenti dalle singole run; niente attribuzione automatica del ritrovamento permanente da tracker run.
- Recovery Route dinamica, Support Tools e integrazioni quando pertinenti e pubblicati. Non far passare funzioni pianificate per disponibili.

## 5. Tactical Map — ZCF-STD-05
- Una Tactical Map condivisa per mappa, non cartine duplicate per ogni archivio. Planimetrie reali, livelli superficie/sotterranei se pertinenti.
- Zoom, fullscreen, filtri zone/tipo (perk, Mystery Box, Pack-a-Punch ecc.), categoria e fascicolo, nascondi completati; filtro subacqueo ove necessario.
- Marker coerenti; Intel quadrati, posizioni calibrate, riferimenti variabili/alternativi dichiarati. Distinguere zona indicativa da coordinata precisa.
- Navigazione bidirezionale fascicolo ↔ marker, evidenziazione e sincronizzazione checklist. Non alterare marker già calibrati senza motivazione.

## 6. Wonder Weapons / Armory — ZCF-STD-06
- Archivio Classified Armory con identità propria: terminale di ricerca, Blueprint, fascicolo arma, procedure e strumenti dedicati.
- Navigazione Generale e titoli a tendina con mappe; accessibile anche dal dossier della mappa.
- Armi condivise (Ray Gun, Ray Gun Mark II, Thundergun) come fascicolo unico, visibile nei titoli/mappe in cui presente. Informazioni generali e sezioni a tendina per titolo con specificità; non creare duplicati.
- Equipaggiamento speciale condiviso: Monkey Bomb WW-COM-04, gruppo e filtro Special Equipment nell'Armory esistente, fascicolo unico per titolo/mappa, registro scorte manuale non persistente separato dai progressi permanenti (UAT V1.9.1e3 19/19).
- Armi esclusive nel contesto corretto; per Citadelle Bastard Sword padre e quattro spade figlie, Knight Tracker condiviso e sincronizzazione con quest quando previsto.
- Riepilogo Armory per mappa: contatori editoriali distinti dal possesso in partita, collegamenti agli strumenti esistenti senza duplicazione e prerequisiti Survival in sola lettura quando pertinenti (Kino V1.9.1e4, UAT 21/21).
- Blueprint editoriali solo come elementi estetici concordati e basati su riferimenti forniti; distinguere da screenshot e dati ufficiali. Guide operative con screenshot reali. Non inventare statistiche o procedure.

## 7. Immagini e fonti — ZCF-STD-07
- Screenshot reali della versione di gioco corretta e pertinenti all'oggetto/passaggio. Evitare immagini generate nelle procedure, riuso di immagini non pertinenti o duplicati decorativi.
- Immagine ambientale solo se utile e descritta come tale. Se non disponibile, omettere il riferimento, senza avvisi o segnaposto di screenshot mancanti. Se fallisce il caricamento, nascondere la figura in modo pulito.
- Conservare crediti e provenienza nel codice/didascalia; ritagli approvati senza perdere il soggetto (es. Kino Uagna, anche nell'ingrandimento). Non riempire il testo di elenchi di fonti inutili.
- Nuovi contenuti: niente link video, secondo decisione Kino 10/12/2026; non rimuovere retroattivamente link BO6 approvati senza richiesta.
- Foto di testata/mappe e Blueprint estetici seguono le scelte approvate, separate dalle evidenze operative.

## 8. Persistenza, lingue e compatibilità — ZCF-STD-08
- IT/EN per navigazione, guide, tracker, filtri, messaggi, etichette; lingua persistente, stessi progressi tra lingue.
- PC/mobile responsive, leggibilità, navigazione e controlli accessibili.
- Conservare chiavi localStorage, ID stabili e schema dei salvataggi; separare mappe, Main Quest/Survival, Side, Intel permanente, note Armory. Nessun reset globale involontario.
- Backup JSON esportabile/importabile con validazione e conferma; reset circoscritto, protezione da dati non validi; nessuna regressione su contenuti approvati.

## 9. Workflow, versioni e handoff — ZCF-STD-09
- Design Review per nuovo blocco/estetica; sviluppo effettivo sul repository; versione UAT identificabile; checklist formale con OK/KO/Da validare e feedback; approvazione prima del blocco successivo.
- Correzioni con suffisso progressivo; partire dall'ultimo file UAT approvato, non da index.html obsoleto. Non dichiarare deploy o test browser verificati se non lo sono.
- Verificare codice, sintassi, salvataggi e regressioni pertinenti; fornire link UAT e commit reale. Segnalare blocchi e cosa resta da verificare.
- Dopo approvazione di un nuovo standard aggiornare questo registro, il changelog e lo standard tecnico specifico. Dopo approvazione di una release aggiornare l'handoff qui sotto. Non sovrascrivere decisioni precedenti senza traccia.

## 10. Changelog standard
| Data | Riferimento | Decisione consolidata |
|---|---|---|
| 04/12/2026 | Liberty Falls V1.0.0 | Template master, estetica e IT/EN |
| 07–09/12/2026 | V1.3.0, V1.4.0, V1.5.0 | Side Operations, Supporto Main Quest, mappe condivise e salvataggi |
| 09/12/2026 | V1.6.0, V1.7.0, V1.8.0 | Intel Archive permanente, identità visuali e Recovery Route |
| 09–10/12/2026 | V1.8.1–V1.8.4 / Armory | Archivio armi, titoli a tendina, fascicoli condivisi |
| 10/12/2026 | V1.9.0b | Black Ops Map Archive, undici cartelle |
| 10/12/2026 | V1.9.1c3 | Side Operations inline, screenshot pertinenti, nessun avviso mancante o link video nuovi |
| 10/12/2026 | V1.9.1d1a | Intel Standard Alignment 13/13, standard cross-title approvato |
| 10/12/2026 | V1.9.1d2 | UAT 20/20: radio e pellicole, tracker run condivisi con Rocket Launch, collezione permanente indipendente |
| 10/12/2026 | V1.9.1d3 | UAT 21/21: quattro stanze, dodici posizioni pellicole, registro visite condiviso con Survival Operations |
| 10/12/2026 | V1.9.1d4 | UAT 21/21: quattro fascicoli ambientali, 11 osservazioni, tracker indipendente, distinzione evidenze/interpretazioni; 13/13 procedure e 4/4 strumenti approvati |
| 10/12/2026 | V1.9.1d5 | UAT 23/23: Recovery Route a cinque macrofasi, tutti i 13 fascicoli, quattro tracker, prerequisiti Survival, indipendenza archivio e predisposizione Tactical Map |
| 11/12/2026 | V1.9.1e1 | Approvazione utente del fascicolo Thundergun condiviso WW-COM-03, tavola editoriale e Budget Planner; asset presente nel repository |
| 11/12/2026 | V1.9.1e2 | UAT 21/21: Ray Gun BO1 ampliata nel fascicolo condiviso, statistiche, matrice mappe, riserva Pack-a-Punch nel Budget Planner, BO6 invariato |
| 11/12/2026 | V1.9.1e3 | UAT 19/19: Monkey Bomb condiviso, categoria Special Equipment, filtro dedicato, Blueprint, registro scorte Solo/Co-op e indipendenza dai progressi permanenti |
| 11/12/2026 | V1.9.1e4 | UAT 21/21: Armory Kino 3/3, tre strumenti, prerequisiti Survival in sola lettura, navigazione bidirezionale, 4/5 documenti disponibili |

## 11. Handoff attuale — 11/12/2026
- Ultimo UAT approvato: V1.9.1e4 — Armory Final Integration, 21/21, feedback nessuno, approvazione utente del 11/12/2026. File: uat-v191e4.html, commit 00745ea2658fb08f8b6692ce1c97fc46b90548d4.
- Base approvata: Survival V1.9.1b1, Side V1.9.1c3, Intel Foundation V1.9.1d1a, Audio Logs & Film Reels V1.9.1d2, Classified Locations V1.9.1d3, Environmental Intel V1.9.1d4, Final Integration V1.9.1d5, Thundergun Complete Dossier V1.9.1e1, Ray Gun Black Ops Expansion V1.9.1e2, Monkey Bomb Dossier V1.9.1e3, Armory Final Integration V1.9.1e4.
- Intel: 13/13 procedure approvate (KDT-INT-01–13). Radio Tracker e Film Reel Tracker condivisi con Rocket Launch; Teleporter Room Tracker condiviso con Survival Operations attraverso chiave/schema esistenti. Registro visite separato da viaggi e collezione permanente; nessun accredito permanente automatico. Dodici possibili posizioni delle pellicole e tre immagini delle stanze; Destroyed Bedroom senza immagine, come approvato, senza segnaposto.
- Rilascio approvato: V1.9.1d4 — Environmental Intel, file uat-v191d4.html, commit db29c00d23a315c199b00c724987af78e7f94366. Quattro fascicoli KDT-INT-06, 11, 12, 13; 11 osservazioni ambientali, Environmental Investigation Tracker con salvataggio e backup/reset indipendenti (zombies-ee-hub:bo1:kino:environment-run:v1). 13/13 procedure e 4/4 strumenti approvati in UAT. Tre immagini inserite nei fascicoli Book e Wall Messages (libro, monito Lobby, lavagna Mystery Box indicata come riferimento orientativo); nessuno screenshot specifico verificato per Pods e Eye, omessi senza segnaposto. Fonti documentate nel codice, interpretazioni distinte dai riscontri; nessuna ricompensa o quest ufficiale inventata. Sintassi di entrambi gli script e test del registro ambientale verificati, Survival/Side e standard visuale invariati. Browser e deploy non verificati autonomamente; compatibilità e assenza di regressioni approvate dall'utente in UAT. Integrazione finale approvata nella V1.9.1d5.
- Rilascio approvato: V1.9.1d5 — Final Integration, file uat-v191d5.html, commit 155be911084234959b92c7a0e7d8e1a6cde948a7. Recovery Route dinamica: cinque macrofasi editoriali, 13/13 ID univoci, filtro mancanti/tutti, apertura inline e prossimo fascicolo, indicatori prerequisiti Survival e progressi partita dai quattro tracker esistenti, collegamenti Survival/Side, nota Tactical Map pianificata V1.9.1f. Nessuna nuova chiave di persistenza, nessun accredito automatico, procedure e schermate d4 conservate. Sintassi di entrambi gli script, quattro test logici della route (vuoto, parziale, tutti visibili, completo), copertura ID e quattro chiavi verificate; browser e deploy non verificati autonomamente; UAT utente 23/23 approvato. Le cinque macrofasi sono approvate per Kino, non un vincolo numerico per altre mappe.
- Wonder Weapons V1.9.1e: il 10/12/2026 l'utente ha risposto OK alla proposta di partire dal Thundergun e ha fornito l'immagine laterale dell'arma come riferimento estetico. V1.9.1e1: tavola editoriale e fascicolo approvati il 11/12/2026. Roadmap proposta: e2 Ray Gun Black Ops (fascicolo condiviso), e3 Monkey Bomb (equipaggiamento speciale), e4 integrazione; classificazione Monkey Bomb approvata con UAT V1.9.1e3. Poi Tactical Map V1.9.1f.
- V1.9.1e1 — Thundergun Complete Dossier approvato: l'11/12/2026 l'utente ha fornito la tavola definitiva e ha autorizzato di proseguire. File uat-v191e1.html, commit 04b8654b310827542c062f81c92e889d8bc17b0e. ID canonico ww-com-03, condiviso BO1 Kino, Ascension e Nacht der Untoten (BO1); guida operativa dettagliata solo Kino, espansioni di altri titoli future. Profilo, Mystery Box, ZeusCannon, munizioni di gioco, Budget Planner non persistente, due immagini di gioco ZFRR in formato thumbnail, collegamenti Survival/Side/Intel e note Armory esistenti. Asset della tavola fornito dall'utente, verificato presente in assets/armory/ww-com-03-blueprint.webp il 11/12/2026 (blob e5cf49d10db64e3b80c065bc828e6b66bd9c32eb); dipendenza upload risolta. Tavola non modificata; quote e annotazioni illustrative, non dati ufficiali. Sintassi di entrambi gli script e cinque chiavi preesistenti verificate; browser e deploy non verificati autonomamente; approvazione utente esplicita, nessun esito analitico dei singoli test. Stato visualizzato allineato ad approvato nella e2; Ray Gun BO1 ampliata e approvata nella V1.9.1e2.
- V1.9.1e2 — Ray Gun Black Ops Expansion approvato: file uat-v191e2.html, commit f664efdf3926ae66166766cccfaa454f510ef52b. WW-COM-01 e Blueprint preesistenti, guida BO1 ampliata nella tendina titolo: munizioni 20+160 / 40+200, Mystery Box e Fire Sale Kino, Pack-a-Punch 5.000 e Bonfire Sale Five 1.000, matrice 10 mappe (7 con Pack-a-Punch, 3 senza), Dead Ops Arcade distinto, PhD Flopper assente in Kino, collegamenti Survival/Side/Intel e Thundergun. Budget Planner con riserva opzionale 5.000 punti, non persistente, screenshot ambientale Mystery Box ZFRR verificato tramite web, nessun link video nuovo. Allineato Thundergun allo stato approvato; 10 fascicoli approvati e aggiornamento della sola sezione BO1 Ray Gun in UAT. Sintassi di entrambi gli script, 6 controlli logici su matrice/calcolatore, confronto byte-per-byte dei blocchi Ray BO6, Thundergun BO1 e Intel Kino, cinque chiavi preesistenti verificate. Browser e deploy non verificati autonomamente; UAT utente 21/21 approvato, nessun feedback. Monkey Bomb e allineamento stato Ray Gun BO1 approvati nella e3.
- V1.9.1e3 — Monkey Bomb Dossier approvato: file uat-v191e3.html, commit bb339f24f65ac7c4d3b7f7df36bf78561e0f40da. L'11/12/2026 l'utente ha fornito una tavola alternativa come riferimento; conservata senza modifiche, codice decorativo distinto da ID WW-COM-04. Special Equipment condiviso approvato, gruppo e filtro dedicati nell'Armory esistente, sette mappe BO1 (Kino, Five, Shangri-La, Nacht, Verrückt, Shi No Numa, Der Riese), tre escluse (Ascension, Call of the Dead, Moon); dati di gioco 3 unità per giocatore, Max Ammo, Mystery Box, nessun Pack-a-Punch. Registro manuale non persistente Solo/Co-op 1–4, note Armory per contesto, link a Survival/Side/Intel e altri fascicoli; riferimento ambientale Mystery Box riutilizzato con didascalia esplicita, senza nuovo screenshot specifico non verificato. Ray Gun BO1 allineata ad approvato. Sintassi dei due script, cinque test logici del registro, cinque chiavi preesistenti e blocco Ray Gun BO6 verificati; browser e deploy non verificati autonomamente; UAT utente 19/19 approvato. Asset verificato presente in assets/armory/ww-com-04-blueprint.webp (blob 39c04c1ea051a048e81f9bc81f231a61512fd159); dipendenza upload risolta. Armory Final Integration approvata nella V1.9.1e4.
- V1.9.1e4 — Armory Final Integration approvato: file uat-v191e4.html, commit 00745ea2658fb08f8b6692ce1c97fc46b90548d4. Tre fascicoli Kino già approvati (Ray Gun WW-COM-01, Thundergun WW-COM-03, Monkey Bomb WW-COM-04), 2 Wonder Weapons e 1 Special Equipment; registro globale 11 fascicoli approvati. Stato Monkey Bomb allineato, registro riepilogativo Kino con accesso ai tre strumenti esistenti, prerequisiti Survival in sola lettura (corrente, collegamento, viaggio), navigazione Armory ↔ Survival/Side/Intel e indice Tactical Map esplicitamente pianificato; documento mappa aggiornato senza avviso obsoleto e contatore 4/5 documenti disponibili (integrazione Armory approvata dall'utente). Nessun tracker o dato di partita duplicato; nessun nuovo Blueprint. Tutti e tre gli asset verificati presenti. Sintassi di due script, confronto dei cinque blocchi Ray BO6, Ray BO1, Thundergun BO1, Monkey Bomb e Intel Kino (ignorato solo whitespace esterno), sette dichiarazioni di chiavi immutate, disponibilità esatta dei tre ID e collegamenti strutturali verificati. Il primo confronto Intel aveva segnalato una differenza di whitespace al confine della nuova funzione; risolto prima del commit con confronto del contenuto. Browser e deploy non verificati autonomamente; UAT utente 21/21 approvato, nessun feedback. Riepilogo prerequisiti in sola lettura e accesso diretto ai singoli fascicoli approvati. Prossimo step: Design Review V1.9.1f Tactical Map, ultimo macroblocco Kino; planimetria BO1 verificata e calibrazione marker, livelli/stanze separate ove pertinenti, integrazione bidirezionale con Survival, Side, Intel e Armory. Nessuna coordinata non verificata. Allineare stato visivo Armory ad approvato nel prossimo rilascio, senza alterare la baseline storica.
- I 13 fascicoli Kino costituiscono un archivio editoriale, non una collezione ufficiale in-game. 13/13 procedure e 4/4 strumenti approvati, Intel Archive chiuso funzionalmente con V1.9.1d5; integrazione cartografica ancora pianificata per V1.9.1f.
- All'apertura di una nuova chat: leggere questo file e docs/INTEL_ARCHIVE_STANDARD.md dal repository; verificare l'ultimo UAT e proseguire da lì, senza chiedere nuovamente standard già approvati.
