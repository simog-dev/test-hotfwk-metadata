## Review — implementation / task-015 — tentativo 1

**Decisione**: APPROVED
**Reviewer**: agent (claude-opus-5-6)
**Data**: 2026-12-24T17:41:06.561677+00:00

Il lavoro è corretto e completo: lo approvo senza modifiche al codice.

**Comandi eseguiti** (virtualenv in `/tmp/v`, Python 3.12, dipendenze alle versioni di `pyproject.toml`)

| Comando | Esito |
|---|---|
| `pytest -q tests/test_task_015.py` | 5 passed |
| `pytest -q` (intera suite) | 383 passed, 1 warning di deprecazione di Starlette su `httpx`, non legato al task |
| `git status --short` | working tree pulito |

**Definition of Done**
- **Errori senza modifiche ai dati:** `test_errori_senza_modifiche` confronta tutte le tabelle prima e dopo i due 409. Il caso con prestito attivo include anche una prenotazione riservata. È coperto anche il 404.
- **Annullamento e riassegnazione:** il test copre prenotazioni `IN_ATTESA` e `RISERVATA`, con e senza coda. Verifica l'ordine per `creata_il`, G = oggi e `ultimo_giorno` = G + 2 (BR-19, BR-21).
- **Invariante 5 di §3.4:** dopo la disattivazione il test controlla che non restino prestiti attivi, prenotazioni aperte o riserve attive.

**Codice**
- L'annullamento passa solo da `riserve.chiudi_prenotazione`, quindi rispetta il vincolo che le riserve si scrivono in un unico modulo.
- Le verifiche precedono ogni modifica, nella stessa transazione (BR-50). L'allineamento (BR-20) lo esegue già `UnitaDiLavoro`.
- La persona non può ricevere di nuovo una copia che ha appena liberato: `PRENOTAZIONE_GIA_APERTA` esclude due sue prenotazioni aperte sulla stessa attrezzatura.
- La risposta ha la forma prevista da §2.6 e lo storico non viene toccato.
- Lo stile è coerente con il resto del codebase e non ci sono modifiche estranee al task.

VERDICT: APPROVED

L'implementazione rispetta §2.6, §4.8, BR-06 e BR-21. Tutti i criteri della DoD sono coperti da test e l'intera suite è verde (383 passed). Non sono state necessarie correzioni.
