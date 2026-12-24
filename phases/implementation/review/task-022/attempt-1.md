## Review — implementation / task-022 — tentativo 1

**Decisione**: APPROVED
**Reviewer**: agent (claude-opus-5-6)
**Data**: 2026-12-24T19:28:10.639981+00:00

## Esito della review: task-022

Il lavoro è a posto e tutti i criteri della DoD sono coperti da test browser che passano. Ho trovato e corretto un solo difetto.

### Problema corretto
Dopo un 413 il file restava selezionato. Se l'utente lo riduceva sul disco e premeva di nuovo «Importa», il browser rifiutava di inviarlo. Compariva allora il messaggio fuorviante «Server non raggiungibile. Riprovare.» (riprodotto con un file reale). L'autore gestiva già questo caso per il 422, ma non per il 413.

- **`app/static/js/importa.js`**: il form si azzera anche dopo un 413.
- **`tests/test_task_022.py`**: il test del file troppo grande verifica anche che la selezione venga svuotata.

### Verifiche

| Controllo | Esito |
|---|---|
| Test del task, dopo la correzione (`pytest tests/test_task_022.py`) | 3 passati |
| Suite completa, 485 test | 482 passati, 3 saltati, nessun fallimento aperto |
| Script temporaneo: 415, e 413 con risposta HTML di un proxy | messaggi corretti, header CSRF presente |
| Script temporaneo: 422 dal server reale | elenco con riga, campo e motivo |
| Stabilità del test da 20 MB, 4 ripetizioni | messaggio sempre entro circa 0,1 s |

- **Test saltati:** sono i 3 test `docker` di `test_task_024.py`, perché qui Docker Compose non è disponibile. Il task non tocca quei file.
- **Come ho eseguito la suite:** l'ho divisa in gruppi paralleli, non in un unico comando. La correzione è arrivata mentre girava; dopo ho rieseguito i test del task-022 e del task-018 (interfaccia di base).
- **Fallimento dovuto all'ambiente:** `test_pagine_ripristinate_dalla_memoria_del_browser` (task-018) è fallito per la libreria di sistema `libcups` mancante. Una volta fornita, è passato.
- **Librerie di Chromium:** le ho estratte in `/tmp`, senza installarle nel sistema.

Il codice riusa i componenti condivisi (`richiesta`, `invia`, `elemento`), inserisce i dati solo come testo e non contiene modifiche estranee al task. In `repos/` restano solo le due modifiche descritte.

VERDICT: APPROVED

La DoD è soddisfatta e l'implementazione rispetta specifica e convenzioni. Ho corretto un caso limite, il nuovo invio di un file modificato dopo un 413, e l'ho coperto con un'asserzione. Nessun test eseguito resta fallito; i 3 test `docker` non sono eseguibili in questo ambiente.
