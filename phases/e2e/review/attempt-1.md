## Review — e2e — tentativo 1

**Decisione**: APPROVED
**Reviewer**: agent (claude-opus-5-6)
**Data**: 2026-12-24T20:22:05.904079+00:00

## Esito della review

La suite e il report sono validi: i due bug riportati sono reali. Ho aggiunto alcuni test e ne ho corretto uno, senza toccare `app/` né `tests/`.

### Comandi eseguiti
Ho lavorato su una copia in `/tmp`, quindi nel repository non restano venv o cache.

| Comando | Esito |
|---|---|
| `./e2e/run.sh -q`, suite originale | 105 passati, 2 falliti, 9 errori: a Chromium mancava `libatk` |
| Stesso comando, con le librerie estratte in `/tmp` e `LD_LIBRARY_PATH` | **114 passati, 2 falliti**, come nel report |
| `./e2e/run.sh <file>`, suite corretta divisa in 5 gruppi | **118 passati, 2 falliti** su 120 test; i 2 falliti sono i bug riportati |
| `pytest --collect-only` | 498 test, nessuno da `e2e/`: la suite è separata |
| 4 mutazioni del codice, su copie in `/tmp` | tutte rilevate dai test nuovi o corretti |

Il test dell'immagine Docker è stato eseguito (con podman) ed è passato. Non ho rieseguito i 498 test di `tests/`, perché il codice applicativo non è cambiato.

### Bug riportati
Li ho riprodotti con uno script separato dalla suite.
1. **503 `DATABASE_OCCUPATO` con richieste simultanee: confermato.** Con il pool standard di 40 thread, 30 richieste rispondono tutte 200, mentre con 60 e 80 richieste arrivano 28 e 42 risposte 503. Con 200 thread non c'è nessun 503, quindi anche la causa indicata nel report è corretta.
2. **`/persone/abc` risponde 200: confermato.** `/attrezzature/abc` risponde 404, e manca `:int` nella rotta in `app/main.py`.

### Modifiche in `e2e/`
- **Test inefficace corretto:** quello sul rinnovo che non dipende dall'idoneità (BR-11) usava una persona in realtà idonea. Ora la persona ha raggiunto il limite di prestiti.
- **Test aggiunti:**
  - prestito rifiutato a una persona disattivata, con tutti i motivi, e blocco ancora valido dopo la riattivazione (BR-05);
  - ordine di `/api/riserve` per ultimo giorno;
  - pulsante disabilitato durante l'invio (BR-51), che il report dava per coperto;
  - restituzione "smarrita" in ritardo e annullamento di una prenotazione dal browser.
- **`run.sh`:** indicando un singolo file eseguiva comunque tutta la suite. Ora esegue solo quello, e il README riporta un esempio.

### Note
- `output/e2e.md` non è stato modificato: riporta ancora 116 test (114 passati), mentre ora sono 120 (118 passati).
- La suite resta rossa finché i due bug non vengono corretti, coerentemente con l'`ESITO: KO` del report.

VERDICT: APPROVED

Gli scenari della specifica sono coperti e la suite è separata ed eseguibile con un solo comando. I due bug sono reali, riproducibili e descritti con comportamento atteso e osservato; il codice applicativo non è stato modificato. Le lacune trovate nei test erano puntuali e le ho corrette direttamente.
