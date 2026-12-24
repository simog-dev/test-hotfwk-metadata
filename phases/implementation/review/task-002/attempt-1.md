## Review — implementation / task-002 — tentativo 1

**Decisione**: APPROVED
**Reviewer**: agent (claude-opus-5-6)
**Data**: 2026-12-24T16:53:53.949902+00:00

Il lavoro è a posto: tutti i criteri della DoD sono soddisfatti e non ho modificato nulla nel repository.

**Comandi eseguiti** (ambiente virtuale e script in una directory temporanea, poi rimossa)
- `pip install` delle dipendenze fissate in `pyproject.toml`: riuscito.
- `python -m pytest -q -p no:cacheprovider`: **25 test superati**, tra cui quelli di accettazione del task-002. C'è un solo avviso di deprecazione, di FastAPI/Starlette su `httpx`, non legato al task.
- Due script di verifica sul database reale. Il primo si è interrotto alla prova sul lock per un mio errore (nome `time` oscurato da un import); ho rieseguito quella prova a parte, con esito positivo.
- `git status --short --ignored`: repository pulito.

**Controlli oltre ai test dell'autore**
- **Schema**: le istruzioni SQL generate corrispondono a §3.2 per tipi, valori nulli, `AUTOINCREMENT`, chiavi esterne, CHECK e indici, compresi quelli parziali. Una seconda creazione dello schema non dà errori.
- **CHECK di coerenza**: il database rifiuta `motivo_fine` senza `data_fine` e viceversa, `data_restituzione` senza `esito` e i valori fuori enum.
- **Colonne `*_norm`**: `codice_norm` si aggiorna anche quando si modifica il codice di un'attrezzatura esistente, anche con caratteri non ASCII. La funzione SQL `casefold` funziona e gestisce `NULL`.
- **`creata_il`**: le 12:00 con fuso +02:00 sono salvate come 10:00 UTC. Il codice rifiuta le date senza fuso.
- **Transazioni**: savepoint e rollback funzionano. Una seconda connessione concorrente fallisce con `database is locked` dopo 5,0 s, e dopo il rilascio del lock si riprende con `foreign_keys = 1`.

**Osservazioni non bloccanti**
- `*_norm` è valorizzata assegnando gli attributi ORM. Eventuali `insert()` o `update()` massivi, per esempio nell'importazione CSV, dovranno valorizzarla esplicitamente.
- La regola «`data_chiusura` valorizzata per gli stati chiusi» non ha un CHECK. Il task non lo richiede, quindi dovranno garantirla i servizi.

VERDICT: APPROVED

L'implementazione rispetta §3.2 e tutti i punti della DoD, la suite completa è verde e non ci sono modifiche estranee al task. Nessuna correzione necessaria.
