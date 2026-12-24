## Review — implementation / task-018 — tentativo 1

**Decisione**: APPROVED
**Reviewer**: agent (claude-opus-5-6)
**Data**: 2026-12-24T18:34:40.488549+00:00

Il lavoro rispetta tutti i punti della DoD. Ho corretto un conflitto di merge, due difetti dell'interfaccia e due fragilità nei test. La suite completa è verde: 452 test passati e 3 saltati.

## Problemi trovati e corretti

1. **Conflitto di merge in `README.md`**: il branch era a metà del merge di `origin/main` (task-024), con i marcatori di conflitto nel file. Ho tenuto i contenuti di entrambe le parti. Il file risulta ancora "unmerged" (`UU`) nell'indice: serve un `git add`, che lascio al framework.
2. **Dati visibili dopo il logout** (`app/static/js/layout.js`): nei browser reali il tasto «indietro» ripristina la pagina dalla memoria (bfcache). Mostrava quindi ancora i dati personali e non tornava al login. Il test esistente non se ne accorgeva perché Playwright disattiva la bfcache. Ora la pagina ripristinata si ricarica.
3. **Pulsante «Entra» bloccato** (`app/static/login/login.js`): tornando alla pagina di login dopo un accesso riuscito, il pulsante restava disabilitato. Ora si riattiva.
4. **Fixture `server`** (`tests/conftest.py`): modificava i log globali di uvicorn. Un test del task-004 falliva se eseguito dopo quelli di interfaccia. Ora usa `log_config=None`.
5. **Test instabile** (`tests/test_task_018.py`): quello sul ritorno indietro dopo il logout è andato in timeout una volta sotto carico. Attendeva una chiamata che non parte se la pagina non è più in cache. Ho riprodotto lo stesso errore disattivando la cache e ho corretto l'attesa. Il test rileva ancora la mancanza di `no-store`.

Ho aggiunto un test di regressione con la bfcache attiva per i punti 2 e 3. Fallisce se si toglie una delle due correzioni.

## Comandi eseguiti

| Comando | Esito |
|---|---|
| `pytest`, suite completa, prima esecuzione | 438 passati, 3 saltati, 13 errori: Chromium non partiva per librerie di sistema mancanti |
| `pytest`, suite completa sul codice ricevuto, con le librerie estratte in `/tmp` | 451 passati, 3 saltati |
| `pytest` in 4 processi, dopo le correzioni 1-3 | 1 fallito: il test instabile del punto 5 |
| `pytest tests/test_task_018.py`, dopo le correzioni 1-3 | 15 passati |
| `pytest` in 2 processi, dopo la correzione 5 | 1 fallito: il test del task-004 del punto 4 |
| `pytest` in 2 processi, versione finale | **452 passati, 3 saltati** |

- **Test saltati:** sono quelli del task-024 che richiedono Docker, assente in questo ambiente, quindi non li ho verificati.
- **File di lavoro:** ambiente virtuale e file temporanei sono rimasti fuori da `repos/` e `output/`.

## Osservazione non bloccante

Le pagine `/attrezzature/{id}` e `/persone/{id}` non esistono ancora. La prima è assegnata al task-019; per la seconda non ho verificato a quale task spetti.

VERDICT: APPROVED

Tutti i criteri della DoD sono coperti da test che passano e la suite completa è verde (452 passati, 3 saltati per assenza di Docker). I problemi trovati erano puntuali e li ho corretti direttamente: conflitto nel README, dati visibili e pulsante bloccato tornando indietro, fixture che alterava i log globali e un test instabile.
