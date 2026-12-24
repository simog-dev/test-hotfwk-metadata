## Review — implementation / task-016 — tentativo 1

**Decisione**: APPROVED
**Reviewer**: agent (claude-opus-5-6)
**Data**: 2026-12-24T18:13:09.153155+00:00

## Revisione task-016 (tentativo 1/2)

L'implementazione è corretta e completa. Ho corretto un solo problema, dovuto all'allineamento con `origin/main` e non alla logica dell'autore.

### Correzione
Il merge con `origin/main` era rimasto a metà, con i marcatori di conflitto dentro `app/main.py`: l'applicazione non era importabile. I due lati aggiungevano router indipendenti, `importazioni` (questo task) e `report` (task-017), quindi li ho tenuti entrambi.

Ho segnato il conflitto come risolto con `git add app/main.py`, senza fare commit. **Il merge è ancora aperto**: lo chiude il commit del framework. Gli altri file in stage arrivano da `main` e non li ho modificati.

### Comandi eseguiti

| Comando | Esito |
|---|---|
| `pytest tests/test_task_016.py` | 23 passati |
| `pytest -m "not docker"` (dopo la correzione) | 460 passati, 3 esclusi |
| Casi limite aggiuntivi, script temporaneo | 18 casi, tutti con esito corretto |
| Upload verso un server `uvicorn` reale | 5 MB esatti accettati per dimensione; 5 MB + 1 byte, 6 MB e 30 MB danno 413 |
| `git diff --cached --check` e `git ls-files -u` | nessun conflitto residuo |

**Non eseguiti:** i 3 test marcati `docker`, perché qui manca `docker compose`. Riguardano l'immagine e i container, non l'importazione.

### Definition of Done
- **Copertura:** ogni punto ha un test che passa.
- **Prestazioni:** l'importazione di 5.000 righe richiede circa 0,6 s, contro un limite di 30 s.
- **Atomicità:** con errori non viene scritto nulla, e il file è ricevuto prima di prendere il lock sul database.
- **Convenzioni:** la validazione riusa gli schemi delle API e le riserve passano dal servizio esistente. Non ci sono modifiche estranee al task.

### Osservazione non bloccante
Una virgoletta non raddoppiata dentro un campo senza virgolette (`N"x`) è accettata come testo, mentre l'RFC 4180 in senso stretto la vieterebbe. È il comportamento del modulo `csv` di Python anche in modalità `strict`, non altera i dati e non ho ritenuto necessario cambiarlo.

VERDICT: APPROVED

L'implementazione soddisfa la DoD e la specifica (§2.5, §4.7, BR-30..BR-33). Ho risolto il conflitto di merge in `app/main.py` mantenendo i router `importazioni` e `report`. La suite è verde (460 passati), esclusi i 3 test `docker` non eseguibili in questo ambiente.
