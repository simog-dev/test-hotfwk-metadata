## Review — fix / task-001 — tentativo 1

**Decisione**: APPROVED
**Reviewer**: agent (claude-opus-5-6)
**Data**: 2026-12-25T10:30:18.812713+00:00

## Esito della review

La correzione è giusta e risolve la causa del bug: non ho modificato nulla.

**Cosa ho controllato nel codice**
- **Turno:** le richieste si mettono in coda su un `asyncio.Lock` creato nel `lifespan`, uno per applicazione. L'attesa avviene nell'event loop, senza occupare thread né connessioni. Il numero di thread e di connessioni non è stato aumentato.
- **Rilascio:** le due dipendenze hanno `scope="function"`. Ho verificato nel sorgente di FastAPI che si chiudono in ordine inverso: prima commit o rollback, poi rilascio del turno, poi invio della risposta.
- **Scadenza:** allo scadere dei 5 s il lock non resta preso, e `finally` lo rilascia anche in caso di errore.
- **Parti invariate:** `BEGIN IMMEDIATE`, busy timeout, savepoint, rifiuti, router e test non sono stati toccati.
- **Upload CSV:** FastAPI risolve le dipendenze nell'ordine dei parametri, quindi il file viene ricevuto prima di prendere il turno.

**Comandi eseguiti**

Ho lavorato su una copia in `/tmp`, con le suite divise in gruppi paralleli invece di lanciare `./e2e/run.sh`.

| Comando | Esito |
|---|---|
| `test_molte_letture_contemporanee…` sul branch base | Fallisce come descritto nel task: 38 risposte 200 e 42 risposte 503 |
| `pytest e2e/test_robustezza.py` | 7 passati; il 503 con lock esterno arriva in circa 5 s |
| `pytest tests` (tutti i file) | Tutti passati, tranne 3 test Docker saltati |
| `pytest` sugli altri file e2e | Tutti passati, tranne `test_pagina_persona_con_id_non_valido_e_404`, che è il bug di task-002 (ammesso dalla DoD) |

- **Test UI:** all'inizio fallivano perché a Chromium mancavano librerie di sistema. Le ho estratte in `/tmp` e i test falliti sono poi passati tutti.
- **Test saltati:** i 3 test di `tests/test_task_024.py` richiedono Docker Compose, che qui non è disponibile.

**Prove aggiuntive su un server reale**

| Prova | Esito |
|---|---|
| 80 letture contemporanee, ripetute 3 volte | Tutte 200, in circa 0,5 s |
| 200 letture contemporanee | Tutte 200, in 1,5 s |
| 40 scritture e 40 letture insieme | 40 risposte 201 e 40 risposte 200 |
| Lettura durante un upload CSV lasciato a metà | 200 in 0,01 s; l'upload poi si completa con 200 |
| Lock esterno, 60 richieste in coda e 20 client disconnessi | 60 risposte 503, attesa massima 9,7 s (entro i 10 s previsti); poi il servizio riprende subito |

Nel repository non restano file di lavoro.

VERDICT: APPROVED

Il bug è risolto alla radice, con la soluzione richiesta dal task e senza casi speciali. Il test indicato passa e i comportamenti da non rompere sono preservati. L'unico fallimento rimasto è quello di task-002, ammesso dalla DoD; i 3 test con Docker Compose non sono stati eseguiti perché qui non è disponibile. Nessuna modifica apportata in review.
