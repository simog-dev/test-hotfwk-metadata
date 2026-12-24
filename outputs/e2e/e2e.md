ESITO: KO

## Avvio del sistema
Repository `repos/gestionale-FE-BE`, Python 3.12.

- Build: `python3 -m venv .venv && .venv/bin/pip install -e ".[test]" && .venv/bin/playwright install chromium`.
- Avvio di produzione: `ADMIN_USERNAME=… ADMIN_PASSWORD=… DATABASE_PATH=… uvicorn --factory app.main:create_app`.
- Immagine Docker: costruita ed eseguita (il `docker` dell'ambiente è podman 4.9.3); parte con l'utente 10001 e scrive su `/data`.
- Dipendenze: solo SQLite, reale, con un database temporaneo per ogni test. Nessun mock.
- Orologio: nei test sulle date il server è avviato con `e2e/avvio.py`, che usa la stessa `create_app` con un `Clock` letto da file (RNF-014/019).
- Ambiente: a Chromium mancavano librerie di sistema e non c'è root. Le ho estratte in `/tmp/apt/root` e ho usato `LD_LIBRARY_PATH=/tmp/apt/root/usr/lib/x86_64-linux-gnu`. Su una macchina normale basta `playwright install --with-deps chromium`.

## Suite eseguita
Comando: `./e2e/run.sh` (in `repos/gestionale-FE-BE`, documentato in `e2e/README.md`).

Risultato: **116 test: 114 passati, 2 falliti, 0 errori**. I due fallimenti sono i bug descritti sotto.

La suite è in `e2e/`, separata da `tests/`, e non è ancora committata. Il codice applicativo non è stato modificato.

Come riferimento, i test del progetto (`pytest tests`) hanno dato 494 passati, 1 fallito e 3 saltati. Il fallito era dovuto a una libreria di Chromium mancante (`libcups`); aggiunta quella, il suo file (`test_task_018.py`) passa per intero. I 3 saltati richiedono `docker compose`.

## Scenari coperti
| Scenario | File in `e2e/` |
|---|---|
| Login, logout, sessioni (30 min / 8 h), CSRF, blocco dei tentativi, protezione di API e pagine, cookie, log senza segreti, riavvio (RF-001/002, BR-01–04, §2.10) | `test_accesso.py` |
| Catalogo, copie, ricerca, paginazione, unicità con casefold, eliminazioni (RF-003/004, BR-07–09) | `test_catalogo.py` |
| Importazione CSV: formato, errori per riga, atomicità, limiti, riserve alle code (RF-005, BR-30–33) | `test_importazione.py` |
| Persone, scheda, storico, disattivazione (RF-006/007, BR-06) | `test_persone.py` |
| Prestito, rinnovo, restituzione, blocco, smarrita/danneggiata, attivi e scaduti, casi limite sulle date (RF-008–010, RF-013/014, BR-05, BR-10–15) | `test_prestiti.py` |
| Coda, riserve, scadenza e allineamento, annullamento, ritiro di una copia riservata (RF-011/012, BR-16–23, §4.5) | `test_prenotazioni.py` |
| Report di utilizzo (RF-015, BR-40–45) | `test_report.py` |
| Concorrenza, 503, 500, input anomali, tempi con 5.000 copie (BR-50, BR-52, §2.1) | `test_robustezza.py` |
| Flussi nel browser, logout, sessione scaduta, ricarica dopo 409, dati mostrati come testo (§1.4, BR-51) | `test_ui.py` |
| Comando di produzione, `_FILE`, errori di avvio, immagine Docker (§1.5) | `test_distribuzione.py` |

## Bug trovati

### 1. Richieste contemporanee ricevono 503 `DATABASE_OCCUPATO` anche se nessuna operazione è lenta (gravità media)
- **Test:** `test_robustezza.py::test_molte_letture_contemporanee_non_danno_database_occupato`
- **Scenario violato:** §2.1 (503 solo se il lock non si ottiene in 5 s), §1.3 (un solo scrittore alla volta, le altre richieste attendono).
- **Atteso:** 80 `GET /api/attrezzature` simultanee su un database vuoto rispondono tutte 200.
- **Osservato:** 38 risposte 200 e 42 risposte 503, identico in 3 ripetizioni. In prove manuali: con 30 nessun errore; con 45 errori in una prova e non in un'altra; con 60 sempre; con 100, 70 risposte 503 e circa 25 s in totale. Ogni richiesta isolata dura millisecondi.
- **Causa probabile:** esaurimento del thread pool. In `app/uow.py:30-58`, `_unita_di_lavoro` è una dipendenza sincrona: apre `BEGIN IMMEDIATE` in un thread del pool di AnyIO (40 thread), mentre endpoint e commit richiedono un altro passaggio dal pool. Le richieste in attesa del lock (o di una connessione, pool SQLAlchemy predefinito in `app/db.py:14`) occupano tutti i thread. Chi detiene il lock non può proseguire finché le altre non vanno in timeout.
- **Verifica della causa:** alzando il pool a 200 thread solo nel processo di prova, 60 richieste simultanee rispondono tutte 200 (con 40 thread: 14 risposte 503).
- **Da correggere:** `app/uow.py`. Per esempio, serializzare le unità di lavoro con un lock asincrono acquisito *prima* di occupare un thread, oppure eseguire transazione, operazione e commit in un unico passaggio nel pool. Aumentare i thread sposterebbe solo la soglia.
- **Impatto reale:** l'applicazione ha un solo amministratore e la UI fa poche richieste parallele, quindi nell'uso normale la soglia è difficile da raggiungere.

### 2. La pagina `/persone/{id}` risponde 200 con un id non valido (gravità bassa)
- **Test:** `test_accesso.py::test_pagina_persona_con_id_non_valido_e_404`
- **Scenario violato:** §2.10, con sessione una pagina inesistente risponde 404.
- **Atteso:** `GET /persone/abc` → 404, come `GET /attrezzature/abc`.
- **Osservato:** 200 con la scheda persona.
- **Causa:** in `app/main.py:41` la rotta è `"/persone/{persona_id}"`, senza il convertitore `:int` usato alla riga 37 per le attrezzature.
- **Da correggere:** `"/persone/{persona_id:int}"`.
- **Nota:** un id numerico inesistente (es. `/persone/999999`) risponde 200 sia per le persone sia per le attrezzature, e l'errore arriva dall'API. L'ho considerato accettabile per una UI statica; il test non lo richiede.

## Punti ambigui (non contati come bug)
- **BR-32:** dice che `nome` e `descrizione` del CSV "restano obbligatori secondo RF-005", ma §2.3 rende la descrizione facoltativa. Il sistema accetta la descrizione vuota. Il documento RF-005 non è disponibile.
- **`GET /api/prestiti?q=`:** cerca nel nome dell'attrezzatura ma non nel suo codice. La specifica dice solo "attrezzatura", mentre per `/api/copie` cita "codice o nome".

## Scenari non verificabili
- **Docker Compose** (`docker-compose.yml`, secret, volume esterno, backup e ripristino del README): Compose non è installato. Sono stati provati solo build e avvio dell'immagine.
- **HTTPS dietro reverse proxy:** non allestito; verificato solo l'attributo `Secure` del cookie.
- **Volume di riferimento e p95 di BR-52:** il documento dei requisiti non è disponibile. La suite misura singole chiamate con 5.000 copie. Una prova manuale con anche 20.000 prestiti e 20.000 riserve storiche è rimasta sotto 0,1 s per chiamata.
- **Browser diversi da Chromium** e **passaggio dell'ora legale:** non provati.
