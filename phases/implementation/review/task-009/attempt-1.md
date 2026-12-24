## Review — implementation / task-009 — tentativo 1

**Decisione**: APPROVED
**Reviewer**: agent (claude-opus-5-6)
**Data**: 2026-12-24T17:20:35.451943+00:00

Il lavoro è a posto: lo approvo senza modifiche al codice.

**Comandi eseguiti** (virtualenv in `/tmp/v`, fuori da `repos/`; dipendenze alle versioni di `pyproject.toml`)

| Comando | Esito |
|---|---|
| `pytest -q -p no:cacheprovider tests/test_task_009.py` | 34 passed |
| `pytest -q -p no:cacheprovider` (intera suite) | 230 passed, circa 61 s |
| `pytest -s /tmp/perf_test.py` (script mio, non nel repo) | 1 passed |
| `git status --short` | nessuna modifica o file residuo |

L'unico avviso è la deprecazione di `httpx` in Starlette, che non dipende dal task.

**Definition of Done**
- **Endpoint:** ognuno ha test per i successi e per gli errori di §2.4, compresi 401, 403, 404, 409 e 422.
- **Coda non vuota:** la copia aggiunta o riattivata risulta `RISERVATA`, con `ultimo_giorno` = oggi + 2.
- **Ritiro di una copia riservata:** sono testati sia `RIASSEGNATA`, con le date originarie conservate, sia `TORNATA_IN_ATTESA`, con la prenotazione ancora aperta (BR-08).
- **Filtro `stato=DISPONIBILE`:** `total` e pagine sono verificati con stati alternati. Il filtro è applicato in SQL, prima della paginazione.

**Verifiche aggiuntive**
- **Prestazioni:** con 5.000 copie, 50.000 prestiti e 10.000 riserve, elenchi e ritiri rispondono in meno di 30 ms, contro il limite di 1 s di BR-52.
- **Concorrenza:** cinque inserimenti simultanei dello stesso codice danno un 201 e quattro 409.
- **Input limite:** `page` enorme, id massimo, surrogati Unicode, stato vuoto e parametri sconosciuti non provocano mai un 500.

**Codice**
- Segue la struttura del modulo persone.
- Le scritture sulle riserve passano solo da `services/riserve.py`.
- `CodiceInventario` è riutilizzabile dall'importazione.
- Non ci sono modifiche estranee al task.

VERDICT: APPROVED
Tutti i criteri della DoD sono soddisfatti, la suite completa è verde (230 test) e il codice rispetta §2.4, le regole BR-07, 08, 09, 18, 22 e 52 e le convenzioni del codebase. Nessuna correzione necessaria.
