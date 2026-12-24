# Piano di fix: fase end-to-end

**Esito della suite: KO.** 116 test e2e: 114 passati, 2 falliti, 0 errori.

## Problemi per causa

| Task | Causa radice | Gravità | Test fallito |
|---|---|---|---|
| task-001 | L'attesa del lock occupa i thread del pool (`app/uow.py`), quindi chi ha il lock non può proseguire | Media | `test_robustezza.py::test_molte_letture_contemporanee_non_danno_database_occupato` |
| task-002 | Rotta `/persone/{persona_id}` senza `:int` (`app/main.py`) | Bassa | `test_accesso.py::test_pagina_persona_con_id_non_valido_e_404` |

Ho controllato entrambe le cause leggendo il codice. Non ho eseguito test.

## Strategia

1. **task-001** per primo: è il più grave e tocca l'unità di lavoro usata da tutte le richieste di dominio.
2. **task-002** dopo: è una correzione di una riga.

I due task non dipendono l'uno dall'altro (`depends_on: []`) e si possono svolgere in parallelo. Entrambi possono toccare `app/main.py`, in punti diversi (`lifespan` e `_PAGINE`).

## Da sapere prima di eseguire i task

- **La suite `e2e/` non è committata** (lo dice il report). Chi lavora su un clone o un worktree pulito non trova i test citati nelle DoD: va committata o copiata prima.
- L'impatto reale di task-001 è limitato: c'è un solo amministratore e la UI fa poche richieste parallele. Resta comunque una violazione di §2.1.

## Esclusi (nessun task)

- **Fallimento in `pytest tests`** (`test_task_018.py`): mancava la libreria di sistema `libcups`. Secondo il report, con la libreria il file passa. È un problema dell'ambiente.
- **3 test saltati** e Docker Compose non verificato: Compose non è installato.
- **Dipendenze:** il report non segnala incompatibilità e in `pyproject.toml` le versioni sono fissate.
- **BR-32, descrizione vuota nel CSV:** BR-32 rimanda a RF-005 (non disponibile), mentre §2.3 rende la descrizione facoltativa. Da chiarire sui requisiti.
- **Ricerca `GET /api/prestiti?q=` che non cerca il codice attrezzatura:** la specifica (§2.7) elenca persona, attrezzatura e codice inventario, senza chiedere il codice attrezzatura.
- **Id numerico inesistente che risponde 200** sulle pagine di dettaglio: il report lo considera accettabile e l'errore arriva dall'API. Una lettura stretta di §2.10 potrebbe chiedere 404.
- **Non verificati:** HTTPS dietro reverse proxy, p95 sul volume di riferimento (BR-52), browser diversi da Chromium, passaggio all'ora legale.
