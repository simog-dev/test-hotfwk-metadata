# Documento dei requisiti — Prestito attrezzature

I riferimenti del tipo **[A-xx]** rimandano alle assunzioni della sezione 4: sono scelte non presenti nel brief, da confermare con il committente.

Salvo diversa indicazione:

- "oggi" è la data corrente nel fuso orario dell'applicazione;
- tutti i conteggi sono in giorni di calendario;
- un'operazione rifiutata non modifica alcun dato e mostra un messaggio che indica il motivo.

## 1. Requisiti funzionali

### Accesso

#### RF-001 — Autenticazione dell'amministratore
**Descrizione:** l'amministratore accede con username e password. Ogni pagina e ogni endpoint, esclusi la pagina di login, le relative risorse statiche e l'endpoint di login, richiedono una sessione valida. Senza sessione le pagine reindirizzano al login e le API rispondono HTTP 401. Con credenziali errate il messaggio non rivela quale dei due campi è sbagliato.

**Attori:** Amministratore.

**Precondizioni:** le credenziali sono configurate dall'esterno (RNF-013).

**Postcondizioni:** con credenziali corrette è creata una sessione; con credenziali errate non è creata alcuna sessione.

#### RF-002 — Chiusura della sessione
**Descrizione:** l'amministratore può effettuare il logout da qualsiasi pagina. La sessione scade inoltre dopo 30 minuti di inattività **[A-02]**.

**Attori:** Amministratore.

**Precondizioni:** sessione attiva.

**Postcondizioni:** la sessione è invalidata; una richiesta che la riusa è rifiutata.

### Catalogo

#### RF-003 — Gestione delle attrezzature
**Descrizione:** creazione, consultazione, modifica ed eliminazione di un'attrezzatura, con codice (obbligatorio, univoco), nome (obbligatorio) e descrizione (facoltativa) **[A-03]**. L'elenco è ricercabile per codice o nome (sottostringa, senza distinzione tra maiuscole e minuscole). L'eliminazione è consentita solo se l'attrezzatura non ha copie, né prestiti o prenotazioni, anche passati.

**Attori:** Amministratore.

**Precondizioni:** sessione attiva.

**Postcondizioni:** il catalogo riflette la modifica. La creazione con codice duplicato o senza campi obbligatori è rifiutata.

#### RF-004 — Gestione delle copie
**Descrizione:** aggiunta di copie a un'attrezzatura, ciascuna con un codice inventario univoco in tutto il catalogo. Una copia può essere messa fuori servizio e riattivata. Una copia mai prestata né riservata può essere eliminata. Un'attrezzatura è utilizzabile quando ha almeno una copia in servizio **[A-04]**.

**Attori:** Amministratore.

**Precondizioni:** l'attrezzatura esiste. Per mettere fuori servizio, la copia non deve essere in prestito.

**Postcondizioni:**
- Una copia nuova o riattivata è disponibile; se esiste una coda per l'attrezzatura, è subito riservata al primo in attesa (RF-012).
- Una copia fuori servizio non è prestabile. Se era riservata, la prenotazione riceve un'altra copia disponibile, se c'è, mantenendo la scadenza; altrimenti torna in attesa nella posizione originaria.
- Di ogni copia sono conservate le date dei periodi di servizio (usate da RF-015).

#### RF-005 — Importazione del catalogo da CSV
**Descrizione:** importazione di attrezzature e copie da un file con queste caratteristiche **[A-05]**:
- codifica UTF-8 (BOM ammesso), separatore virgola, quoting secondo RFC 4180;
- intestazione obbligatoria `codice_attrezzatura,nome,descrizione,codice_inventario`;
- una riga per copia; `descrizione` può essere vuota, gli altri campi sono obbligatori;
- al massimo 5.000 righe di dati e 5 MB.

Se `codice_attrezzatura` esiste già, la copia è aggiunta a quell'attrezzatura e i dati anagrafici esistenti non sono modificati. L'importazione è atomica. Sono errori: intestazione errata, campo obbligatorio mancante, `codice_inventario` già presente o ripetuto nel file, valori diversi di `nome` o `descrizione` per lo stesso nuovo codice, limiti superati.

**Attori:** Amministratore.

**Precondizioni:** sessione attiva.

**Postcondizioni:** senza errori, tutti i dati sono creati ed è mostrato il numero di attrezzature e copie aggiunte; le copie seguono le postcondizioni di RF-004. Con almeno un errore, nulla è importato ed è mostrato l'elenco degli errori con numero di riga e motivo.

### Persone

#### RF-006 — Gestione dell'anagrafica
**Descrizione:** creazione, consultazione, ricerca, modifica, disattivazione, riattivazione ed eliminazione delle persone, con nome, cognome ed email (tutti obbligatori; email univoca senza distinzione tra maiuscole e minuscole) **[A-06]**. L'eliminazione è consentita solo per persone senza prestiti né prenotazioni, anche passati.

**Attori:** Amministratore; Persona (solo come soggetto dei dati).

**Precondizioni:** sessione attiva. Per disattivare, la persona non deve avere prestiti attivi.

**Postcondizioni:** una persona disattivata non può ricevere prestiti né prenotazioni; le sue prenotazioni aperte sono annullate (con gli effetti di RF-012) e lo storico è conservato.

#### RF-007 — Scheda della persona
**Descrizione:** per ogni persona sono mostrati prestiti attivi con scadenza, storico dei prestiti, prenotazioni aperte e stato di idoneità: idonea, disattivata, limite raggiunto, con prestito scaduto, bloccata fino al giorno indicato. Se ricorrono più motivi, sono mostrati tutti.

**Attori:** Amministratore.

**Precondizioni:** la persona esiste.

**Postcondizioni:** nessuna modifica ai dati.

### Prestiti

#### RF-008 — Registrazione di un prestito
**Descrizione:** l'amministratore presta a una persona una copia specifica. Data di inizio = oggi **[A-07]**; scadenza = inizio + 14 giorni.

**Attori:** Amministratore; Persona.

**Precondizioni**, tutte necessarie:
1. la persona è attiva;
2. ha meno di 3 prestiti attivi (inclusi quelli scaduti);
3. non ha prestiti scaduti;
4. non è in un periodo di blocco (RF-010);
5. la copia è disponibile, oppure è riservata a quella persona.

**Postcondizioni:** il prestito è attivo e la copia risulta in prestito. Se la persona aveva una prenotazione aperta per quell'attrezzatura, la prenotazione è chiusa come evasa; un'eventuale copia riservata diversa da quella prestata è liberata (RF-012).

#### RF-009 — Rinnovo di un prestito
**Descrizione:** il rinnovo porta la scadenza alla **scadenza corrente** + 7 giorni (non a oggi + 7) **[A-08]**.

**Attori:** Amministratore; Persona.

**Precondizioni**, tutte necessarie:
1. il prestito è attivo;
2. non è mai stato rinnovato;
3. non è scaduto (il rinnovo il giorno della scadenza è ammesso);
4. l'attrezzatura non ha prenotazioni aperte, in attesa o con copia riservata.

Lo stato di idoneità della persona per altri prestiti non impedisce il rinnovo **[A-09]**.

**Postcondizioni:** la scadenza è aggiornata e il prestito risulta rinnovato.

#### RF-010 — Restituzione e blocco per ritardo
**Descrizione:** l'amministratore registra la restituzione con data = oggi. Il ritardo è N = max(0, data di restituzione − scadenza). Se N > 0, la persona è bloccata dal momento della restituzione fino a tutto il giorno (data di restituzione + N) e torna idonea il giorno successivo. Più blocchi non si sommano: vale la data di fine più lontana **[A-10]**. All'atto della restituzione l'amministratore può indicare che la copia è smarrita o danneggiata **[A-11]**.

Esempio: scadenza 10 marzo, restituzione 13 marzo → N = 3, blocco fino al 16 marzo incluso, nuovo prestito possibile dal 17 marzo.

**Attori:** Amministratore; Persona.

**Precondizioni:** il prestito è attivo.

**Postcondizioni:** il prestito è chiuso e non conta più nel limite di 3. La copia diventa disponibile o è riservata al primo in attesa (RF-012); se indicata come smarrita o danneggiata, è invece messa fuori servizio.

### Prenotazioni

#### RF-011 — Creazione e annullamento di una prenotazione
**Descrizione:** la prenotazione riguarda un'attrezzatura, non una copia specifica. La coda è ordinata per istante di registrazione. L'amministratore può annullare qualsiasi prenotazione aperta. Il limite di 3 prestiti e i blocchi non impediscono di prenotare, ma si applicano al momento del prestito **[A-12]**.

**Attori:** Amministratore; Persona.

**Precondizioni per la creazione:** la persona è attiva; l'attrezzatura ha almeno una copia in servizio e nessuna copia disponibile; la persona non ha già una prenotazione aperta né un prestito attivo per quell'attrezzatura **[A-13]**.

**Postcondizioni:** alla creazione la prenotazione è in coda, in ultima posizione. All'annullamento esce dalla coda; le altre mantengono l'ordine relativo e un'eventuale copia riservata è liberata (RF-012).

#### RF-012 — Riserva della copia e scorrimento della coda
**Descrizione:** quando una copia si libera (restituzione, nuova copia, riattivazione, annullamento o scadenza di una riserva), è riservata alla prima prenotazione in attesa. La riserva assegnata il giorno G vale fino a tutto il giorno G + 2 **[A-14]**. Se entro tale termine non è registrato il prestito, la prenotazione è chiusa come scaduta, senza rientro in coda, e dal giorno G + 3 la copia è riservata al successivo (con nuovo G = G + 3). Se la coda è vuota, la copia torna disponibile. La riserva è assegnata anche a una persona in quel momento non idonea al prestito **[A-12]**.

Lo scorrimento deve risultare corretto a qualsiasi lettura o operazione, anche se l'applicazione è rimasta ferma o inutilizzata per più giorni: le date sono calcolate dalle scadenze teoriche, non dal momento del ricalcolo.

**Attori:** Sistema; Amministratore.

**Precondizioni:** si è verificato uno degli eventi elencati.

**Postcondizioni:** ogni copia è riservata al massimo a una prenotazione e viceversa; non esistono contemporaneamente copie disponibili e prenotazioni in attesa per la stessa attrezzatura.

### Consultazione e report

#### RF-013 — Disponibilità, prestiti in corso e code
**Descrizione:** la UI mostra:
- per ogni attrezzatura, il numero di copie in servizio, disponibili, in prestito e riservate, e il numero di persone in attesa;
- nel dettaglio, per ogni copia lo stato e, se in prestito o riservata, la persona e la data di scadenza;
- la coda ordinata delle prenotazioni;
- l'elenco dei prestiti attivi con persona, attrezzatura, codice inventario, data di inizio, scadenza e indicazione di rinnovo;
- l'elenco delle riserve in corso con persona e ultimo giorno utile (non essendoci notifiche, serve all'amministratore per avvisare l'interessato).

**Attori:** Amministratore.

**Precondizioni:** sessione attiva.

**Postcondizioni:** nessuna modifica volontaria ai dati, salvo l'allineamento previsto da RF-012.

#### RF-014 — Prestiti scaduti
**Descrizione:** elenco dei prestiti attivi con scadenza precedente a oggi, con persona, email, attrezzatura, codice inventario, scadenza e giorni di ritardo, ordinato per ritardo decrescente. Un prestito in scadenza oggi non compare.

**Attori:** Amministratore.

**Precondizioni:** sessione attiva.

**Postcondizioni:** nessuna modifica ai dati.

#### RF-015 — Utilizzo delle attrezzature in un periodo
**Descrizione:** dato un intervallo [dal, al], estremi inclusi, per ogni attrezzatura con almeno un giorno-copia in servizio o in prestito nel periodo sono mostrati **[A-15]**:
- numero di prestiti iniziati nel periodo;
- giorni-copia in prestito: coppie distinte (copia, giorno) in cui la copia è stata in prestito, contando sia il giorno di inizio sia quello di restituzione;
- giorni-copia in servizio: coppie (copia, giorno) in cui la copia era in servizio o in prestito;
- tasso di utilizzo = giorni-copia in prestito / giorni-copia in servizio, in percentuale con una cifra decimale.

L'elenco è ordinato per tasso di utilizzo decrescente.

**Attori:** Amministratore.

**Precondizioni:** dal ≤ al ≤ oggi.

**Postcondizioni:** nessuna modifica ai dati; con un intervallo non valido il report non è prodotto.

## 2. Requisiti non funzionali

I valori numerici di prestazioni e volumi non sono nel brief: sono soglie proposte **[A-16]**.

### Prestazioni
- **RNF-001:** con il volume di riferimento (500 attrezzature, 2.000 copie, 1.000 persone, 20.000 prestiti storici) e un utente, il 95° percentile del tempo di risposta di consultazioni e operazioni singole è ≤ 1 s, misurato in locale.
- **RNF-002:** con lo stesso volume, il report di utilizzo su 365 giorni risponde in ≤ 3 s.
- **RNF-003:** l'importazione di un CSV di 5.000 righe termina in ≤ 30 s.

### Sicurezza
- **RNF-004:** la password non è salvata né registrata nei log in chiaro; la verifica usa un hash con sale (Argon2 o bcrypt).
- **RNF-005:** il cookie di sessione è `HttpOnly` e `SameSite=Strict`; l'attributo `Secure` è attivabile da configurazione per l'esposizione in HTTPS.
- **RNF-006:** le richieste che modificano dati sono protette da CSRF.
- **RNF-007:** i dati inseriti o importati sono mostrati come testo (nessuna esecuzione di HTML o script); l'accesso al database usa solo query parametrizzate o l'ORM.
- **RNF-008:** dopo 5 login falliti consecutivi in 5 minuti, ulteriori tentativi sono rifiutati per 5 minuti.

### Affidabilità e integrità
- **RNF-009:** ogni operazione che modifica dati è transazionale. Richieste concorrenti (per esempio da due schede) non possono prestare due volte la stessa copia, superare il limite di 3 prestiti o rinnovare due volte.
- **RNF-010:** i dati sopravvivono al riavvio e alla ricreazione del container, grazie a un volume esterno che contiene il database SQLite.

### Scalabilità
- **RNF-011:** è richiesta una sola istanza in un solo container, con un solo amministratore; la scalabilità orizzontale non è richiesta. Il volume di riferimento è quello di RNF-001.

### Distribuzione e configurazione
- **RNF-012:** `docker compose up` avvia l'intera applicazione (API e UI) con un solo container.
- **RNF-013:** username e password sono forniti dall'esterno (variabili d'ambiente o secret), senza valori predefiniti; se mancano, l'avvio fallisce con un messaggio esplicito. Cambiandoli e riavviando, valgono le nuove credenziali.
- **RNF-014:** il fuso orario è configurabile; il predefinito è `Europe/Rome` **[A-17]**.

### Compatibilità e usabilità
- **RNF-015:** la UI funziona nelle ultime due versioni stabili di Chrome, Firefox, Edge e Safari, ed è utilizzabile da 1.024 px di larghezza in su **[A-18]**.
- **RNF-016:** tutte le funzioni RF-001 – RF-015 sono eseguibili dalla UI (per RF-012: se ne vedono gli effetti). La UI è in italiano **[A-19]**.

### Manutenibilità e verificabilità
- **RNF-017:** stack: Python 3.12, FastAPI, SQLAlchemy, SQLite; UI in HTML, CSS e JavaScript senza framework, servita dal backend.
- **RNF-018:** i test pytest coprono ogni regola di prestito, rinnovo, blocco e prenotazione, inclusi i casi limite sulle date, e si eseguono con un solo comando.
- **RNF-019:** la data corrente è sostituibile nei test, così da verificare le regole temporali senza attese.

## 3. Glossario

| Termine | Definizione |
|---|---|
| Amministratore | Unico utente che accede all'applicazione. |
| Persona | Chi prende in prestito o prenota; è un'anagrafica, senza accesso. |
| Attrezzatura | Voce di catalogo che descrive un tipo di oggetto. |
| Copia | Singolo esemplare fisico di un'attrezzatura, identificato dal codice inventario. |
| Fuori servizio | Copia non prestabile (ritirata, smarrita o danneggiata). |
| Copia disponibile | Copia in servizio, non in prestito e non riservata. |
| Prestito attivo | Prestito non ancora restituito, scaduto o no. |
| Scadenza | Ultimo giorno utile per restituire senza ritardo. |
| Prestito scaduto | Prestito attivo con scadenza precedente a oggi. |
| Rinnovo | Unica proroga di 7 giorni della scadenza. |
| Ritardo | Giorni tra la scadenza e la restituzione, se positivi. |
| Blocco | Periodo successivo a una restituzione tardiva in cui la persona non può ricevere prestiti. |
| Idoneità | Possibilità per una persona di ricevere un nuovo prestito (RF-008, condizioni 1–4). |
| Prenotazione aperta | Prenotazione in attesa o con copia riservata. |
| Coda | Prenotazioni in attesa per un'attrezzatura, in ordine di arrivo. |
| Riserva | Assegnazione temporanea di una copia libera a una prenotazione. |

## 4. Assunzioni e vincoli

### Assunzioni (da confermare)

| ID | Assunzione |
|---|---|
| A-01 | Esiste un solo account amministratore. |
| A-02 | La sessione scade dopo 30 minuti di inattività. |
| A-03 | I dati di un'attrezzatura sono codice, nome e descrizione; non sono richieste categorie. |
| A-04 | Le copie possono essere messe fuori servizio, per conservare lo storico senza eliminarle. |
| A-05 | Formato, limiti, atomicità e gestione dei duplicati del CSV sono quelli di RF-005. L'importazione non aggiorna record esistenti. |
| A-06 | I dati di una persona sono nome, cognome ed email. |
| A-07 | Prestiti e restituzioni si registrano con la data odierna; non è ammessa la retrodatazione. Una restituzione registrata in ritardo dall'amministratore produce quindi un ritardo e un blocco maggiori. |
| A-08 | I 7 giorni di rinnovo si aggiungono alla scadenza corrente. |
| A-09 | Si può rinnovare un prestito non scaduto anche se la persona ha un altro prestito scaduto o è bloccata: il brief vieta solo di prenderne altri. |
| A-10 | I blocchi derivanti da più ritardi non si sommano. Il giorno della restituzione è bloccato, a cui seguono N giorni. |
| A-11 | Una copia smarrita o danneggiata si chiude con una restituzione, con le normali regole di ritardo e blocco. |
| A-12 | Si può prenotare anche se bloccati o al limite. La riserva spetta comunque al primo in coda; se non diventa idoneo entro il termine, la perde. |
| A-13 | Non si può prenotare un'attrezzatura che si ha già in prestito, né averne due prenotazioni aperte. È invece ammesso avere in prestito più copie della stessa attrezzatura, se disponibili. |
| A-14 | I "2 giorni" di riserva sono i due giorni successivi a quello di assegnazione, che è anch'esso utile. |
| A-15 | L'"utilizzo" è misurato come in RF-015. Per i periodi precedenti l'inserimento delle copie nel sistema non esistono dati. |
| A-16 | Le soglie di prestazioni e il volume di riferimento sono proposte. |
| A-17 | Tutti gli utilizzi avvengono con riferimento a un unico fuso orario. |
| A-18 | L'uso è da computer desktop o portatile; l'ottimizzazione per smartphone non è richiesta. |
| A-19 | La sola lingua è l'italiano. |

### Vincoli
- **V-01:** stack tecnologico come in RNF-017; test con pytest.
- **V-02:** deployment con Docker, un solo container avviabile tramite Docker Compose.
- **V-03:** persistenza dei dati tra i riavvii e credenziali configurate dall'esterno.
- **V-04:** regole di dominio: prestito di 14 giorni; un solo rinnovo di 7 giorni; massimo 3 prestiti attivi; prenotazioni in ordine di arrivo con riserva di 2 giorni; blocco pari ai giorni di ritardo.

### Fuori ambito
Indicati dal brief:
- altri ruoli utente, incluso l'accesso delle persone che prendono in prestito;
- registrazione di utenti;
- notifiche (email, SMS, push o altro);
- integrazioni con sistemi esterni.

Esclusioni ulteriori proposte:
- recupero o modifica della password dalla UI;
- esportazione dei dati e importazione CSV delle persone;
- backup automatici;
- multe o pagamenti;
- prenotazioni per date future scelte;
- rimozione manuale o deroga dei blocchi;
- gestione interna di HTTPS (demandata a un eventuale reverse proxy).
