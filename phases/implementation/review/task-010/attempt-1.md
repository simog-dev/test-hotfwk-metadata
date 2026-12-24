## Review — implementation / task-010 — tentativo 1

**Decisione**: APPROVED
**Reviewer**: agent (claude-opus-5-6)
**Data**: 2026-12-24T17:22:59.573353+00:00

## Esito della review

L'implementazione del task-010 è corretta. L'unico intervento necessario è stato risolvere un conflitto di merge che ho trovato nel repository.

### Modifica apportata
Il merge di `origin/main` (task-009) nel branch era rimasto a metà, con i marcatori di conflitto in `app/main.py`: in quello stato l'applicazione non si avviava. Ho mantenuto entrambi i router, `copie` e `prestiti`, e ho segnato il file come risolto con `git add`. Non ho fatto commit né toccato il codice dell'autore. Gli altri file risultanti in staging (`copie.py`, `schemas.py`, `test_task_009.py`) arrivano da `main`.

### Verifica della DoD

| Criterio | Esito |
|---|---|
| Risposta di §2.7; scadenze 07/01/2027 e 05/03/2028 | OK |
| Ogni motivo di non idoneità, anche tutti insieme, e di copia non disponibile | OK |
| Il titolare ritira la copia riservata o un'altra; la copia liberata va al successivo | OK |
| Richieste concorrenti: un 201 e un 409 in entrambi gli scenari | OK |
| `data_inizio` o `scadenza` in input: 422 | OK |

- **Specifica:** l'ordine dei controlli segue §4.2: 404, poi idoneità, poi disponibilità.
- **Riserve:** cambiano solo tramite il motore. Il prestito viene salvato prima di chiudere la prenotazione, quindi la copia prestata non può risultare libera.
- **Transazione:** verifiche e modifiche stanno nella stessa transazione (BR-50).

### Comandi eseguiti
L'ambiente virtuale era in una directory temporanea, poi rimossa.

| Comando | Esito |
|---|---|
| `pytest tests/test_task_010.py` | 20 superati |
| `pytest` (suite completa, dopo la risoluzione del conflitto) | 250 superati |
| `pytest tests/test_task_010.py -k concorrenti`, 3 volte in parallelo | sempre 2 superati |
| Stessi test su una copia con `BEGIN` al posto di `BEGIN IMMEDIATE` | 2 falliti, come atteso: rilevano davvero la gara |
| `ruff check app tests` (regole predefinite; il progetto non ha una configurazione ruff) | 3 segnalazioni, nessuna nei file del task |
| `git diff --check HEAD` e ricerca dei marcatori di conflitto | nessun problema |

Le segnalazioni di ruff riguardano `app/clock.py`, `app/config.py` e un import inutilizzato in `tests/test_task_009.py`. Non le ho corrette perché estranee al task.

VERDICT: APPROVED
Tutti i criteri della DoD sono soddisfatti, l'intera suite è verde (250 test) e il codice segue la specifica e le convenzioni del progetto. L'unica correzione è la risoluzione del conflitto di merge in `app/main.py`, dove ora sono registrati sia il router `copie` sia il router `prestiti`.
