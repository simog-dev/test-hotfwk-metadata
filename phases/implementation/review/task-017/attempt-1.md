## Review — implementation / task-017 — tentativo 1

**Decisione**: APPROVED
**Reviewer**: agent (claude-opus-5-6)
**Data**: 2026-12-24T17:49:30.883887+00:00

Il lavoro è a posto: rispetta la specifica e la DoD e non ho modificato nulla nel repository.

## Comandi eseguiti

L'ambiente virtuale e lo script di controllo stanno in `/tmp`, fuori da `repos/` e `output/`.

| Comando | Esito |
|---|---|
| `python3 -m venv /tmp/venv` e `pip install` delle versioni fissate in `pyproject.toml` | ok |
| `pytest -q tests/test_task_017.py` | 20 superati |
| `pytest -q` (intera suite) | 436 superati in 113 s |
| `pytest /tmp/chk/test_chk.py` (controlli miei) | 3 superati |
| `git status --short` | nessuna modifica |

## Definition of Done

- **Esempio di §5.6:** il test verifica l'intera risposta (8 giorni in prestito, 24 in servizio, 33.3).
- **Intervalli:** sono coperti estremi inclusi, prestito aperto, periodo aperto e copia ritirata e riattivata lo stesso giorno.
- **Arrotondamento:** il caso 6,25 dà 6.3, che `round()` sbaglierebbe.
- **Ordinamento ed esclusione:** l'ordine è provato con due tassi diversi che si arrotondano entrambi a 33.4. È coperta anche l'esclusione con servizio = 0.
- **Intervallo non valido:** `dal > al` e `al` futura danno 422 `INTERVALLO_NON_VALIDO`.

## Controlli aggiuntivi

- **Correttezza (BR-41..BR-45):** ho confrontato il servizio con un calcolo indipendente giorno per giorno su 400 insiemi di dati casuali. Le 1.091 righe coincidono per valori, arrotondamento e ordine.
- **Prestazioni (BR-52):** il report esegue tre query, senza N+1 e senza una riga per giorno. Su 365 giorni, con 1.000 attrezzature, 5.000 copie e 50.000 prestiti, impiega 0,23 s contro i 3 s ammessi. La misura è sul solo servizio, con SQLite in memoria.
- **Casi limite via HTTP:** le date estreme (`0001-01-01`, `9999-12-31`), vuote o con cifre non ASCII non causano errori 500. Senza sessione la risposta è 401.

## Codice

- La struttura segue quella esistente (router, servizio, dominio), con `UnitaDiLavoro` e il clock iniettato.
- L'ordine sul codice usa `codice_norm`, coerente con gli altri confronti senza distinzione tra maiuscole e minuscole.
- `DataISO` in `app/schemas.py` serve a questo endpoint e fa rispettare il formato `AAAA-MM-GG`. Non ci sono modifiche estranee al task.

VERDICT: APPROVED

Implementazione conforme a §2.9 e BR-40..BR-45, DoD coperta dai test, suite completa verde (436 superati), nessuna correzione necessaria.
