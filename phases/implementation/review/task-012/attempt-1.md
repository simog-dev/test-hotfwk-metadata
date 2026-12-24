## Review — implementation / task-012 — tentativo 1

**Decisione**: APPROVED
**Reviewer**: agent (claude-opus-5-6)
**Data**: 2026-12-24T17:35:36.911745+00:00

Il lavoro è a posto: lo approvo senza modifiche.

**Comandi eseguiti**

| Comando | Esito |
|---|---|
| `pytest -q tests/test_task_012.py` | 22 passati |
| `pytest -q` (suite completa) | 378 passati |
| `ruff check .` (regole predefinite, il progetto non ne configura) | 3 segnalazioni, tutte in file che il task non tocca (`app/clock.py`, `app/config.py`, `tests/test_task_009.py`) |
| `ruff format --diff .` | 23 file da riformattare, tra cui `tests/test_task_012.py`; il progetto non adotta il formatter, quindi non sono intervenuto |
| 3 mutazioni su copie temporanee: `<=` al posto di `<` sulla scadenza, ordine senza cognome, attivi senza ordine per scadenza | Tutte rilevate: 1 test fallito ciascuna |
| Misura con 5.000 prestiti attivi e pagine da 200 | 15-18 ms per la ricerca con `q` e per gli scaduti, contro il limite di 1 s di BR-52; il tempo dell'elenco attivi senza `q` non è comparso nell'output |
| `git status --short` | Nessun file modificato o aggiunto |

**Definition of Done**
- **Corpo e ordinamento (§2.7):** i test confrontano il corpo completo di una voce per ciascun endpoint. L'ordine degli scaduti è verificato anche a parità di ritardo e senza distinzione tra maiuscole e minuscole.
- **`motivo_non_rinnovabile`:** elenco e rinnovo usano la stessa funzione di dominio e la stessa query sulle prenotazioni. Il test li confronta in 9 casi, compresi quelli con più impedimenti. `PRESTITO_NON_ATTIVO` non può comparire in un elenco di soli prestiti attivi.
- **Scadenza oggi:** il prestito non compare tra gli scaduti e resta rinnovabile.
- **Numero di query:** è uguale con 1 e con 20 prestiti su entrambi gli endpoint.

**Specifica e convenzioni**
- La ricerca segue BR-07: usa il casefold Unicode e tratta `%` e `_` come caratteri letterali.
- L'allineamento delle riserve (BR-20) avviene già nell'unità di lavoro usata dai due endpoint.
- Struttura, paginazione e nomi seguono quelli di `persone` e `copie`.
- La modifica a `_prenotazioni_aperte` serve a condividere la regola con il rinnovo, quindi non è estranea al task.

VERDICT: APPROVED

Tutti i criteri della DoD sono soddisfatti e verificati, la suite completa è verde (378 test), il codice rispetta la specifica e le convenzioni del codebase. Nessuna correzione necessaria.
