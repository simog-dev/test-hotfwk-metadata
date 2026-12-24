## Review — implementation / task-001 — tentativo 1

**Decisione**: APPROVED
**Reviewer**: agent (claude-opus-5-6)
**Data**: 2026-12-24T16:51:10.492426+00:00

Il lavoro dell'autore soddisfa la DoD e la specifica (§1.3 e §1.5). L'ho approvato dopo due piccole correzioni.

## Comandi eseguiti

| Comando | Esito |
|---|---|
| `python3.12 -m venv /tmp/v` e `pip install` del progetto con extra `test`, da una copia in `/tmp` | Le versioni bloccate si installano |
| `pytest` dalla radice, codice originale | 13 test passati |
| `pytest` dalla radice, dopo le correzioni | 14 test passati, 1 warning |
| `uvicorn --factory app.main:create_app` senza username | Avvio fallito, il messaggio nomina `ADMIN_USERNAME` |
| Come sopra, con `ADMIN_PASSWORD` vuota | Avvio fallito, il messaggio nomina `ADMIN_PASSWORD` |
| Come sopra, con file password non UTF-8 | Avvio fallito, il messaggio nomina `ADMIN_PASSWORD_FILE` e la password non compare nell'output |
| Come sopra, con `APP_TIMEZONE=X/Y` | Avvio fallito con messaggio esplicito, senza password nell'output |
| Come sopra, con configurazione valida, più `curl` | Avvio riuscito; `/docs`, `/redoc`, `/openapi.json` e `/docs/oauth2-redirect` rispondono 404 |
| `grep` di `today()`, `now()` e `utcnow()` in `app/` | L'unica chiamata è in `app/clock.py` |
| Stampa di `repr(settings)` e `adesso()` | Password mascherata; istante con offset `+01:00` |

## Correzioni

- **`app/config.py`**: la docstring diceva che nessun messaggio d'errore riporta il valore della variabile, ma quello su `APP_TIMEZONE` lo riporta. Ora la regola è limitata alle credenziali; il comportamento non cambia.
- **`tests/test_task_001.py`**: ho aggiunto `test_password_assente_da_repr_ed_errori`, perché il requisito di non divulgare la password non era coperto. Controlla `repr`, `str` e il traceback completo, sia con la password messa al posto del percorso sia con un file non UTF-8.

## Osservazioni non bloccanti

- Sono bloccate solo le dipendenze dirette; quelle transitive (per esempio Starlette) non lo sono. Il task elenca solo le prime.
- Il warning dei test segnala che l'uso di `httpx` con il `TestClient` di Starlette è deprecato. `httpx` è però richiesto dal task, quindi l'ho lasciato.

VERDICT: APPROVED
Tutti i criteri della DoD sono soddisfatti e la suite è verde (14 test). Ho corretto una docstring imprecisa in `app/config.py` e aggiunto il test mancante sulla non divulgazione della password.
