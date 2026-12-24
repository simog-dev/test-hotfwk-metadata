## Review — implementation / task-024 — tentativo 1

**Decisione**: APPROVED
**Reviewer**: agent (claude-opus-5-6)
**Data**: 2026-12-24T18:09:45.570420+00:00

Il lavoro soddisfa la DoD e l'ho approvato senza modifiche. I tre test `docker`, però, qui vengono saltati perché non c'è Docker Compose. Ho verificato gli stessi scenari a mano, senza Compose.

## Comandi eseguiti

| Verifica | Esito |
|---|---|
| Suite completa: `pytest`, un processo per file, 6 in parallelo | 437 passati, 3 saltati, 0 falliti |
| `pytest tests/test_task_024.py` | 1 passato (un solo worker), 3 saltati: "Docker con Compose non è disponibile" |
| `docker-compose config` (v5.8.1 scaricato in `/tmp`), con e senza `docker-compose.secrets.yml` | configurazioni valide; volume esterno e secret risolti correttamente |
| `docker build` (Podman) | riuscita |

Il primo lancio della suite, in un unico processo, superava i 2 minuti. L'ho interrotto e rilanciato diviso per file.

## Scenari `docker` provati a mano

Il wrapper `docker` di questo ambiente non permette di pubblicare porte. Ho quindi usato `docker run` sulla rete dell'executor, con variabili, volume e percorsi dei secret presi da `compose config`:

- **Avvio:** `GET /api/auth/session` senza cookie risponde 401 `NON_AUTENTICATO`. Il processo gira con UID 10001 e i file statici sono serviti.
- **Persistenza:** con le credenziali da `_FILE`, `app.db` sta sul volume. Un'attrezzatura creata prima della ricreazione del container è ancora presente dopo, mentre la vecchia sessione risponde 401, come scritto nel README.
- **Senza credenziali:** il container esce con codice 1 e il messaggio "ADMIN_USERNAME (o ADMIN_USERNAME_FILE) è obbligatoria e non può essere vuota."
- **Backup e ripristino:** i comandi `docker run` del README funzionano; i permessi sono conservati e i dati tornano leggibili.

## Revisione del codice

- **Credenziali:** non ce ne sono nel repository, a parte la password fittizia dei test, né nell'immagine. `.dockerignore` esclude tutto tranne `app` e `pyproject.toml`.
- **Un solo worker:** `--workers 1` è esplicito nel comando di avvio. Il test statico controlla anche che i file Compose non sostituiscano il comando e non replichino il servizio.
- **Specifica e README:** le variabili e i default di §1.5 sono rispettati. Il README copre avvio, configurazione, riavvio, backup e HTTPS.
- **Ambito:** non ci sono modifiche estranee al task.

**Da fare:** eseguire `pytest -m docker` su una macchina con Docker Compose, perché `compose up`/`down` e la pubblicazione della porta non sono stati provati qui.

VERDICT: APPROVED

Motivazione: il test statico e la suite passano, e i tre scenari `docker` della DoD danno l'esito atteso nella verifica manuale equivalente. L'implementazione segue la specifica e non richiede correzioni. Resta da eseguire `pytest -m docker` in un ambiente con Compose.
