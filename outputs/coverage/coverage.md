ESITO: OK

## Suite eseguita

| Comando (da `repos/gestionale-FE-BE`) | Risultato |
|---|---|
| `pytest` (suite completa: accettazione + unit) | **817 passati, 0 falliti, 0 errori, 3 saltati** (test `docker`: Docker non disponibile) |
| `pytest tests/unit` (solo unit test nuovi) | **322 passati**, circa 2 s |
| `pytest -o testpaths=e2e` (end-to-end, a parte) | **120 passati** |

La suite end-to-end è stata eseguita prima dell'ultima modifica, che tocca solo file in `tests/unit/`.

**Ambiente necessario per i test di interfaccia.** Sulla macchina mancavano le librerie
di sistema di Chromium (`libatk-1.0.so.0` e altre). La prima esecuzione della suite
esistente ha dato 461 passati, 1 fallito e 33 errori per questo motivo. Ho estratto le
librerie in `/tmp/libs/root`, senza installare nulla nel sistema, e ho usato
`LD_LIBRARY_PATH=/tmp/libs/root/usr/lib/x86_64-linux-gnu`. Con questa impostazione la
suite esistente era verde (495 passati, 3 saltati). Su un'altra macchina serve
`playwright install --with-deps chromium`.

I 3 test `docker` (immagine e Compose) **non sono stati verificati**.

## Coverage

Misurata **con i soli unit test** (`coverage.py`, righe e rami).

| Modulo di business logic | Coverage |
|---|---|
| `domain/coda.py`, `conteggi.py`, `copie.py`, `errors.py`, `idoneita.py`, `prestiti.py`, `utilizzo.py` | 100% |
| `services/autenticazione.py` | 100% |
| `services/catalogo.py` | 98% |
| `services/copie.py` | 100% |
| `services/importazione.py` | 100% |
| `services/persone.py` | 99% |
| `services/prenotazioni.py` | 99% |
| `services/prestiti.py` | 100% |
| `services/report.py` | 100% |
| `services/riserve.py` | 100% |
| **Totale `domain/` + `services/`** | **99%** |

| Modulo di supporto | Coverage |
|---|---|
| `clock.py`, `config.py`, `pagination.py`, `schemas.py`, `protezione.py`, `uow.py` | 100% |
| `errors.py` | 79% |
| `db.py` | 73% |

Il totale di `app/` è 93% con i soli unit test e 99% con la suite completa. Le righe non
coperte dagli unit test sono soprattutto il cablaggio (`main.py`, router, creazione
dell'engine, registrazione dei gestori di errore), già esercitato dai test di accettazione.

## Test aggiunti

322 casi in `tests/unit/`. Nessun file esistente, di test o applicativo, è stato
modificato. Le modifiche non sono state committate.

| File | Casi | Contenuto |
|---|---|---|
| `test_domain.py` | 39 | ritardo, blocco, rinnovabilità, idoneità, conteggi, unione di intervalli, arrotondamento del tasso |
| `test_schemas_pagination.py` | 29 | validazioni degli input, date ISO, email, paginazione |
| `test_prestiti.py` | 26 | registrazione, rinnovo, restituzione, motivi di rifiuto |
| `test_riserve.py` | 25 | assegnazione, chiusura, ritiro di copia riservata, allineamento con date teoriche |
| `test_persone.py` | 24 | anagrafica, scheda, disattivazione, eliminazione |
| `test_importazione.py` | 21 | formato CSV, errori per riga e campo, atomicità, assegnazione alle code |
| `test_autenticazione.py` | 20 | limite dei tentativi, scadenza delle sessioni |
| `test_config.py` | 19 | default, file di credenziali, valori non validi, segreti nei messaggi |
| `test_copie.py` | 17 | aggiunta, ritiro, riattivazione, eliminazione |
| `test_protezione.py` | 17 | rotte pubbliche, 401/303, CSRF |
| `test_catalogo.py` | 16 | codici duplicati, vincoli di eliminazione, dettaglio |
| `test_errors.py` | 16 | mappatura HTTP, messaggi di validazione |
| `test_prenotazioni.py` | 15 | ordine delle precondizioni, annullamento |
| `test_uow.py` | 12 | commit, savepoint, rollback, database occupato, turno |
| `test_importazioni_upload.py` | 8 | tipo, campi e dimensione del file caricato |
| `test_report.py` | 8 | intervallo, giorni in prestito e in servizio, ordinamento |
| `test_db.py` | 6 | casefold, `BEGIN IMMEDIATE`, chiavi esterne |
| `test_clock.py` | 4 | fuso orario, ora legale |

**Isolamento.** Nessun unit test apre un database o una connessione di rete. La sessione
SQLAlchemy e i collaboratori sono mock, e Argon2 è sostituito nei test di autenticazione.
I test su configurazione usano file temporanei.

**Limite di questa scelta.** Con la sessione simulata gli unit test verificano la logica
Python, non la correttezza delle query SQL (filtri, ordinamenti, join). Quella resta
affidata ai test di accettazione ed end-to-end. Alcuni test leggono la struttura interna
della query, quindi possono richiedere un aggiornamento dopo un refactoring o un cambio
di versione di SQLAlchemy.

**Controllo di efficacia.** In una copia del codice ho introdotto 13 errori voluti
(confini di date, limiti, blocco dei login, CSRF, savepoint): gli unit test li hanno
intercettati tutti.

## Problemi fuori perimetro

Nessuno: nessun bug trovato nel codice applicativo e nessun test fallito per cause
applicative.
