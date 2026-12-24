## Review — implementation / task-006 — tentativo 1

**Decisione**: APPROVED
**Reviewer**: agent (claude-opus-5-6)
**Data**: 2026-12-24T17:02:02.948498+00:00

## Esito della revisione

Il lavoro è a posto: il codice applicativo non è stato toccato. Ho solo aggiunto due test e corretto una formattazione.

**Conformità alla specifica**
- **`allinea`** segue §4.5: ordine di scadenza, date teoriche, `data_chiusura = ultimo_giorno + 1`. Il ciclo termina e una seconda esecuzione non cambia nulla. È collegato all'hook in `app/main.py`; il vecchio segnaposto `allineamento.py` è stato rimosso e nulla lo usa più.
- **`assegna_copia_libera`** rispetta BR-18 e l'ordine della coda `(creata_il, id)`.
- **`chiudi_prenotazione`** rispetta BR-21 e BR-23. Il parametro aggiuntivo `copia_prestata` serve a distinguere EVASA da SOSTITUITA.
- **`ritira_copia_riservata`** rispetta BR-22 in entrambi i rami e rifiuta la chiamata se il periodo di servizio è ancora aperto.
- **Indici univoci**: le riserve vengono chiuse e salvate prima di crearne di nuove, quindi non ci sono violazioni.

**DoD**: ognuno dei sei criteri ha un test che lo verifica e che passa. Gli invarianti 1, 2, 3 e 6 sono controllati dopo ogni operazione del motore.

**Modifiche fatte** (solo in `tests/test_task_006.py`)
- Test per la parità di scadenza (§4.5): precede la prenotazione più vecchia.
- Test per BR-18: la copia è riservata anche a una persona non idonea.
- Formattazione dell'helper `chiudi` secondo `ruff format`.

**Comandi eseguiti** (ambiente virtuale in `/tmp`)

| Comando | Esito |
|---|---|
| `pytest tests/test_task_006.py`, prima delle modifiche | 11 passati |
| `pytest`, suite intera prima delle modifiche | 76 passati |
| `pytest` per singolo file in parallelo, dopo le modifiche | 78 passati (14 + 11 + 23 + 17 + 13) |
| `ruff check app tests`, prima delle modifiche | 2 segnalazioni in `app/clock.py` e `app/config.py`, file estranei al task |
| `ruff check` e `ruff format --diff` su `app/services` e `tests/test_task_006.py`, dopo le modifiche | puliti |

VERDICT: APPROVED
Il motore delle riserve è conforme a §4.5 e alle BR da 18 a 23, tutti i criteri della DoD sono coperti da test e l'intera suite è verde (78 test). In revisione ho aggiunto due test (parità di scadenza e persona non idonea) e corretto una formattazione, senza modifiche al codice applicativo.
