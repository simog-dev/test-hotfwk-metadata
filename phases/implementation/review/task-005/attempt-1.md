## Review — implementation / task-005 — tentativo 1

**Decisione**: APPROVED
**Reviewer**: agent (claude-opus-5-6)
**Data**: 2026-12-24T16:56:16.185690+00:00

Il lavoro dell'autore rispetta la specifica e la DoD. Ho trovato e corretto un solo difetto, nell'espressione SQL dello stato copia.

**Problema corretto** (`app/domain/copie.py`)
- **Difetto:** `stato_copia_sql()` andava in errore se la query chiamante univa già insieme `Prestito`, `Riserva` e `PeriodoServizio`. SQLAlchemy segnalava `InvalidRequestError: ... returned no FROM clauses due to auto-correlation`.
- **Perché conta:** l'espressione serve a filtrare e paginare in tutti i servizi, e gli elenchi di copie con prestito o riserva useranno proprio questi join.
- **Correzione:** le sottoquery ora sono collegate solo a `Copia`, con `.correlate(Copia)`.
- **Test aggiunto:** `test_lo_stato_in_sql_convive_con_join_sulle_stesse_tabelle` falliva prima della correzione e ora passa. Verifica anche che un prestito già chiuso non influisca sullo stato.

**Verifica della DoD**

| Criterio | Esito |
|---|---|
| Quattro stati copia e precedenze | OK, tutte le 8 combinazioni |
| Blocco fino al 16/03 incluso, idonea dal 17/03; la resa in scadenza non blocca | OK |
| Con più ritardi vale il massimo, non la somma | OK |
| Tutti i motivi di non idoneità | OK, con `fino_al` |
| Coda per `(creata_il, id)`, anche a parità di istante | OK |
| Numero di query dei conteggi costante | OK, 2 query sia per 1 sia per 13 attrezzature |

La data odierna è sempre un parametro: fuori da `app/clock.py` non ci sono chiamate a `date.today()` o `datetime.now()`. Nessuno stato derivato è memorizzato e non ci sono modifiche estranee al task.

**Comandi eseguiti** (ambiente virtuale in `/tmp/v`, fuori dal repository)
- `pytest -q` sul lavoro originale: 41 passati.
- `pytest -q tests/test_task_005.py` con il nuovo test, prima della correzione: 1 fallito e 16 passati.
- `pytest -q` dopo la correzione: 42 passati. Resta un avviso di deprecazione di Starlette su `httpx`, estraneo al task.
- `git status --short`: modificati solo `app/domain/copie.py` e `tests/test_task_005.py`.

VERDICT: APPROVED

La DoD è soddisfatta e l'intera suite è verde. Ho corretto l'errore di `stato_copia_sql()` nelle query con join su prestiti, riserve e periodi di servizio, e ho aggiunto il relativo test di regressione.
