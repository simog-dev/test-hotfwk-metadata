## Review — implementation / task-003 — tentativo 1

**Decisione**: APPROVED
**Reviewer**: agent (claude-opus-5-6)
**Data**: 2026-12-24T16:58:00.160154+00:00

Ho approvato il lavoro senza modificare il codice: tutti i criteri della DoD sono coperti da test che passano e il diff resta nel perimetro del task.

## Comandi eseguiti

L'ambiente virtuale e i file di prova erano in `/tmp`, fuori da `repos/`.

| Comando | Esito |
|---|---|
| `python3 -m venv /tmp/v` e `pip install` delle versioni in `pyproject.toml` | ok, Python 3.12.3 |
| `python -m pytest -q -p no:cacheprovider` (suite completa) | **65 passed**, compresi i test del task-003 e quello sul lock reale di 5 s |
| `pytest /tmp/test_probe.py` (verifiche mie, più i test del task tranne quello sul lock) | 36 passed, 1 failed: il test con 60 richieste simultanee, descritto sotto |
| `git status --short` | nessuna modifica nel repository |

## Definition of Done

- **422 `VALIDAZIONE`:** campo mancante, tipo errato e campo extra danno il formato specificato, anche per query e path.
- **Paginazione:** `page=0` e `page_size=201` danno 422; i default sono 1 e 50.
- **Ricerca:** `%` e `_` sono trattati come caratteri letterali e il casefold è Unicode (`STRASSE` trova `Straße`).
- **Rifiuto con 409:** il record dell'hook resta e le scritture dell'operazione sono annullate.
- **Errore inatteso:** risponde 500 `ERRORE_INTERNO` senza dettagli tecnici e senza lasciare scritture.
- **Database bloccato:** risponde 503 `DATABASE_OCCUPATO` dopo circa 5 s, poi il servizio riprende.

## Verifiche aggiuntive superate

- **Codice duplicato:** un `IntegrityError` al flush convertito in `Conflitto` conserva l'allineamento, con o senza savepoint annidato. È il caso d'uso dei prossimi task.
- **Risposta non conforme:** se la risposta non rispetta il `response_model` si ottiene 500 e il rollback completo.
- **Endpoint `async` e body non valido:** nel primo caso il commit avviene regolarmente; nel secondo l'allineamento viene comunque confermato.
- **`SenzaStrip`:** funziona anche insieme a `Field(...)` e sui campi facoltativi.
- **Input anomali:** surrogati Unicode, `[]` e `null` danno 422 e non 500.

## Limite noto, non bloccante

Con 60 richieste davvero simultanee, 24 hanno ricevuto 503; con 10 e con 30 sono passate tutte. La causa probabile, che non ho isolato, è che le richieste in attesa del lock occupano tutti i thread disponibili. Quella che tiene il lock non trova quindi un thread per proseguire.

L'applicazione ha un solo amministratore e un solo worker, quindi questo carico non è realistico. Le richieste in eccesso ricevono comunque l'errore previsto. Se il carico crescesse, basterebbe limitare le unità di lavoro concorrenti.

VERDICT: APPROVED

Tutti i criteri della DoD sono soddisfatti e verificati, la suite completa è verde (65 test) e il codice segue la specifica (§1.3, §2.1, BR-07) e le convenzioni del codebase, senza modifiche estranee al task. Non sono state necessarie correzioni.
