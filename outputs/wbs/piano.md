# Piano di scomposizione: scelte architetturali

## Punto di partenza
La directory di lavoro di `gestionale-FE-BE` non contiene file, quindi il piano parte da zero, con un unico applicativo (FastAPI, UI statica, SQLite). Per questo ogni task tocca lo stesso repository.

## Ordine
1. **Fondamenta**: progetto e Clock, poi schema dati, poi convenzioni API e unità di lavoro. Il Clock nasce per primo perché molte regole dipendono da "oggi". La transazione (`BEGIN IMMEDIATE`, allineamento, savepoint) è fissata prima di qualsiasi endpoint: aggiungerla dopo vorrebbe dire ritoccarli tutti.
2. **Sicurezza** subito dopo, con protezione predefinita: ogni rotta nuova nasce protetta e i test dei task successivi usano già sessione e CSRF.
3. **Regole derivate e motore delle riserve**: sono tra le parti più delicate e stanno in un solo punto, prima dei servizi che le usano.
4. **Funzionalità API**, poi le **UI** corrispondenti. Il confezionamento Docker richiede solo l'autenticazione e può procedere in parallelo.

La priorità corrisponde al livello nel grafo delle dipendenze: i task con la stessa priorità possono essere svolti in parallelo. Lavorando sullo stesso repository conviene integrare spesso: i punti di contatto probabili sono la registrazione dei router e le risorse comuni della UI.

## Raggruppamenti
- **Un solo task per lo schema**: le entità sono legate da chiavi esterne e vincoli; dividerle creerebbe dipendenze artificiali.
- **Un motore delle riserve unico**: aggiunta e riattivazione di copie, restituzione, annullamento, disattivazione, prestito e importazione liberano o assegnano copie. Se ciascuno gestisse le riserve per conto proprio, gli invarianti divergerebbero.
- **Servizio e router insieme**: l'ordine "business prima delle API" è applicato alle regole condivise (regole derivate, riserve). I router sono sottili, e separarli dal loro servizio darebbe task poco verificabili da soli.
- **Prestito distinto da rinnovo e restituzione**, e scritture distinte dalle consultazioni: hanno precondizioni e casi limite diversi.
- **UI separata dalle API**, per area d'uso, così le regole si verificano senza browser.

## Dipendenze
Sono indicate solo quelle necessarie. Prestiti, prenotazioni e copie non dipendono dalle API di anagrafica, perché i test possono preparare i dati direttamente sul database. I legami meno ovvi:
- l'elenco prestiti riusa la regola di rinnovabilità, per non duplicarla;
- l'importazione riusa le validazioni di attrezzature e copie (BR-31);
- le pagine UI richiedono gli endpoint che chiamano.

## Test
La specifica chiede che i test girino con `pytest` (BR-53). Per la UI si propone pytest-playwright con Chromium, una dipendenza non prevista dalla specifica. I test Docker sono marcati, così si possono escludere dove Docker non c'è.

## Punti aperti
- **Documento dei requisiti assente**: RF, RNF e A-xx sono richiamati ma non disponibili. I task si basano sulla sola specifica; vanno ricontrollati in particolare il formato CSV (RF-005) e i requisiti non funzionali.
- **Descrizione nel CSV**: BR-32 dice che `nome` e `descrizione` restano obbligatori, mentre §2.3 rende la descrizione facoltativa e BR-31 chiede le stesse validazioni delle API. Il task di importazione assume colonna obbligatoria e valore facoltativo.
- **Prestazioni (BR-52)**: il volume di riferimento non è nella specifica. I task controllano l'assenza di N+1 e il tempo di importazione; la misura dei p95 e del report va fatta nella fase di quality gate, quando il volume sarà noto.
- **PA-01…PA-08**: si adottano le scelte della specifica. Con PA-07 (blocco dei login globale) chiunque raggiunga la pagina di login può bloccare temporaneamente l'amministratore.
