## Review — implementation / task-004 — tentativo 1

**Decisione**: APPROVED
**Reviewer**: agent (claude-opus-5-6)
**Data**: 2026-12-24T17:08:23.940445+00:00

Il lavoro sul task-004 è valido e lo approvo dopo tre correzioni mie. La suite completa ora passa: 140 test su 140, di cui 62 del task-004.

### Correzioni apportate
1. **`app/main.py`, conflitto di merge irrisolto.** Il branch era a metà di un merge con `origin/main` e il file conteneva ancora i marcatori `<<<<<<<`, quindi l'app non era importabile. Ho tenuto le parti del task-004 e importo `allinea` da `app.services.riserve`, perché il task-006 ha rimosso `allineamento.py`.
2. **`tests/test_task_006.py`, 401 al posto del 409 atteso.** Un test arrivato da `main` chiamava una rotta `/api` senza sessione, che ora è protetta. Ho autenticato il client con l'helper `autentica`.
3. **`tests/test_task_004.py`, test sui log instabile.** Falliva a caso con `Connection reset by peer` (3 volte su 16 sotto carico). Dopo l'errore 500 uvicorn chiude la connessione, e il client a volte la riusava. Ora quella richiesta usa `Connection: close` e il test è passato 32 volte su 32 sotto lo stesso carico. Era un difetto del test, non dell'app.

Ho messo i file in stage senza fare commit: resta da concludere il merge, che tocca al framework.

### Comandi eseguiti
L'ambiente virtuale è in `/tmp/rev`, fuori dal repository.

| Comando | Esito |
|---|---|
| `pytest tests/test_task_004.py`, dopo il solo conflitto | 61 passati, 1 fallito (test sui log) |
| `pytest`, dopo il solo conflitto | 139 passati, 1 fallito (task-006) |
| `pytest` su ogni file, dopo le correzioni | tutti verdi |
| `pytest`, suite completa finale | 140 passati |
| `git diff --check HEAD` | nessun problema, nessun file in conflitto |

Ho anche avviato l'app con `uvicorn` e l'ho provata con `curl`:
- **Accesso pubblico:** `/login` e `login.js` rispondono 200.
- **Senza sessione:** le pagine e i percorsi con `..` rispondono 303 verso `/login`, le API 401.
- **Con sessione:** una pagina inesistente risponde 404; logout e PATCH senza token CSRF rispondono 403.
- **Blocco dei tentativi:** cinque login errati danno 401, il sesto 429.
- **Log del server:** non contengono password né token.

### Verifica rispetto al task
- **Definition of Done:** ogni criterio è coperto da un test che passa.
- **Specifica:** l'implementazione rispetta §2.2, §2.10 e BR-01..BR-04.
- **Modifiche estranee:** nel lavoro dell'autore non ne ho trovate.

VERDICT: APPROVED
L'implementazione soddisfa la DoD e la specifica. Ho risolto il conflitto di merge in `app/main.py`, adeguato un test del task-006 alla nuova protezione delle API e reso stabile il test sui log. La suite completa è verde (140 test su 140).
