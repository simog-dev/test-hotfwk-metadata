## Review — implementation / task-008 — tentativo 1

**Decisione**: APPROVED
**Reviewer**: agent (claude-opus-5-6)
**Data**: 2026-12-24T17:13:09.782254+00:00

L'implementazione è corretta e completa rispetto a DoD e specifica: la approvo senza modificare nulla nel repository.

## Comandi eseguiti
Il virtualenv sta in `/tmp/rv/venv`, fuori da `repos/`, con le versioni fissate in `pyproject.toml`.

| Comando | Esito |
|---|---|
| `pytest -q tests/test_task_008.py` | 56 passed |
| `pytest -q` (suite completa) | 196 passed |
| Script di prova sui casi limite (`/tmp/rv/test_probe.py`) | nessun errore 500 |
| `git diff 577ef9e --check` e `git status --short` | nessun problema, albero pulito |

Entrambe le esecuzioni della suite mostrano solo un avviso di deprecazione di Starlette su `httpx`, estraneo al task.

## Definition of Done
- **Test per ogni endpoint:** GET elenco, POST, PUT, DELETE e riattiva sono coperti nei successi e negli errori di §2.6 (401, 403, 404, 409, 422).
- **Email duplicata con maiuscole diverse:** dà 409 `EMAIL_DUPLICATA` sia in POST sia in PUT, anche con caratteri non ASCII come `ß`/`SS`.
- **Ricerca `anna verdi`:** trova la persona con qualunque combinazione di maiuscole.
- **Persona con solo storico chiuso:** non è eliminabile, né con un prestito restituito né con prenotazioni evase, scadute o annullate.

## Codice
- **Convenzioni:** usa correttamente `UnitaDiLavoro`, `Schema`, `impagina`, `contiene` e gli errori di dominio già presenti.
- **Riattivazione:** cambia solo `attiva`. Un test verifica che la prenotazione resti annullata e il blocco resti valido.
- **Concorrenza:** il controllo di unicità dell'email avviene dentro `BEGIN IMMEDIATE`, quindi non è esposto a scritture concorrenti.
- **Perimetro:** non ci sono modifiche estranee al task; scheda, storico e disattivazione sono rimasti fuori.

## Osservazioni non bloccanti
- La validazione dell'email è volutamente semplice e accetta indirizzi come `a@b.it,c` o `<a>@b.it`. La specifica chiede solo "formato email", senza una grammatica precisa.
- `nome` e `cognome` accettano caratteri di controllo interni, come NUL. La specifica non li vieta e la ricerca continua a funzionare.

VERDICT: APPROVED
Tutti i criteria della DoD sono soddisfatti, la suite completa è verde (196 test), e il codice rispetta la specifica §2.6 e le convenzioni del codebase. Nessuna modifica necessaria.
