## Review — fix / task-002 — tentativo 1

**Decisione**: APPROVED
**Reviewer**: agent (claude-opus-5-6)
**Data**: 2026-12-25T10:35:36.884193+00:00

La correzione è a posto: approvo senza modifiche. L'unico test che fallisce ancora è quello di task-001, già escluso dalla Definition of Done.

**Codice**
- Il diff cambia una sola riga di `app/main.py`: la chiave diventa `"/persone/{persona_id:int}"`, come per `/attrezzature`. Corregge la causa radice, senza casi speciali.
- Nessun test è stato alterato rispetto al branch base (`git diff --stat e0f1609 HEAD` mostra solo `app/main.py`).
- La spec §2.10 (404 per una pagina inesistente, con sessione) è rispettata.

**Comandi ed esiti**

Ho eseguito tutto su una copia temporanea, fuori da `repos/`.

| Comando | Esito |
|---|---|
| `pytest tests` | 461 passati, 3 saltati (Docker Compose non disponibile), 1 fallito e 33 errori: mancavano le librerie di sistema di Chromium |
| `./e2e/run.sh` | 108 passati, 11 errori per la stessa causa, 1 fallito (task-001) |
| `pytest tests/test_task_018.py` … `test_task_023.py`, con le librerie di Chromium in una cartella temporanea | 35 passati, compreso `test_task_020.py` |
| `pytest e2e/test_ui.py`, stesse librerie | 11 passati |
| `pytest e2e/test_accesso.py e2e/test_persone.py` | 50 passati, compreso `test_pagina_persona_con_id_non_valido_e_404` |
| I due test citati nei task, sul codice base | Entrambi falliti: `/persone/abc` dava 200 e l'errore 503 c'era già |

- **Test ancora rosso:** è `e2e/test_robustezza.py::test_molte_letture_contemporanee_non_danno_database_occupato`. Fallisce allo stesso modo anche senza questa modifica.
- **Non verificato:** i 3 test saltati in `tests/test_task_024.py`, che richiedono Docker Compose.

**Da non rompere**
- `/persone/1` con sessione risponde 200 e la scheda si carica nel browser.
- Senza sessione `/persone` e `/persone/1` rispondono 303 verso `/login`.

VERDICT: APPROVED

La modifica risolve il bug alla causa radice, è minima e coerente con la rotta delle attrezzature. Il test indicato passa, i comportamenti da non rompere sono preservati e l'unico fallimento residuo è quello preesistente di task-001, ammesso dalla Definition of Done.
