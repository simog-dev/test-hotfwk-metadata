## Review — coverage — tentativo 1

**Decisione**: APPROVED
**Reviewer**: agent (claude-opus-5-6)
**Data**: 2026-12-25T11:32:12.152370+00:00

## Esito della revisione

La suite dell'autore è verde e i numeri dichiarati sono confermati. Ho aggiunto 17 casi per coprire alcune lacune negli unit test. Il codice applicativo non è stato toccato, né dall'autore né da me.

### Comandi eseguiti

Ambiente virtuale e file temporanei stanno in `/tmp`. Le librerie di sistema di Chromium mancavano: le ho estratte in `/tmp`, senza installarle nel sistema.

| Comando | Esito |
|---|---|
| `pytest tests`, senza le librerie di Chromium | 783 passati, 1 fallito, 33 errori, 3 saltati: fallimento ed errori sono tutti nei test di interfaccia (il browser non parte), come descritto dall'autore |
| Suite completa sul lavoro dell'autore, con le librerie, in 5 parti | **817 passati, 0 falliti, 3 saltati** |
| `pytest -o testpaths=e2e`, in 2 parti | **120 passati** (non rieseguiti dopo le mie aggiunte, che toccano solo `tests/unit/`) |
| `pytest tests/unit`, dopo le mie aggiunte | **339 passati** (erano 322), 1,4 s |
| Suite completa dopo le mie aggiunte, in 2 parti da un core ciascuna | **833 passati, 1 fallito, 3 saltati** (vedi sotto) |

- **Test fallito nell'ultima esecuzione:** è `tests/test_task_018.py::test_dopo_il_logout_tornando_indietro_i_dati_non_sono_visibili`, preesistente e instabile.
  - **Causa:** una corsa nel test. `page.evaluate("history.back()")` può perdere il contesto mentre la pagina naviga. Non è un bug applicativo e non dipende dagli unit test.
  - **Verifica:** rieseguito da solo passa 8 volte su 8 in condizioni normali e 3 su 8 se vincolato a un solo core, come nella mia ultima esecuzione. Era passato anche in tutte le esecuzioni complete precedenti con il browser funzionante.
- **Esecuzioni interrotte:** due riesecuzioni in 5 parti sono andate in timeout, perché il container ha una quota di 2 CPU. Le ho sostituite con quella in 2 parti.
- **Test saltati:** i 3 test `docker` non sono verificati, perché Compose non è disponibile.

### Coverage (righe e rami)

| Ambito | Coverage |
|---|---|
| `domain/` + `services/`, solo unit test | **99%** (modulo più basso: `catalogo.py`, 98%) |
| `app/`, solo unit test | 93% |
| `app/`, suite completa | 99% (misurata prima delle mie aggiunte) |

### Correzioni apportate

Ho introdotto 287 errori voluti nel codice, in copie temporanee: gli unit test ne intercettavano 238. Molti dei 49 sfuggiti non cambiano la logica o riguardano le query SQL, ma alcuni indicavano comportamenti mai verificati. Ho aggiunto test per questi casi:

- **Persone:** la disattivazione rende davvero la persona non attiva.
- **Prestiti:** il rinnovo imposta `rinnovato`; la restituzione registra data ed esito e riporta `bloccata_fino_al`.
- **Riserve:** stato finale della prenotazione chiusa, ritorno in attesa, vecchia riserva `SOSTITUITA`, esito `RIASSEGNATA`.
- **Importazione:** 5.000 righe esatte accettate; conteggio delle riserve assegnate.
- **Valori limite:** report di un solo giorno, prestito iniziato il primo giorno, quinto login fallito a 5 minuti esatti, durata minima della sessione, posizione 1 in coda.

I 22 errori voluti sulle righe interessate ora vengono tutti intercettati.

### Altri criteri

- I test sono isolati, con sessione e collaboratori simulati.
- I nomi seguono in larga parte lo schema richiesto.
- `ESITO: OK` è coerente con quanto misurato.
- Alcuni casi limite sono coperti anche dai test di accettazione (per esempio il limite di 5.000 righe), ma qui sono verificati a livello di funzione.

### Problemi residui, non bloccanti

- Il test instabile di `test_task_018.py` si può correggere con `page.evaluate("setTimeout(() => history.back())")`. Non l'ho modificato perché è un test di accettazione, fuori da questa fase.
- `output/coverage.md` riporta ancora 322 unit test e 817 totali: con le mie aggiunte sono 339 e 834.

VERDICT: APPROVED
Suite dell'autore verde (817 passati, 3 saltati per Docker, 120 e2e), coverage del 99% sulla business logic ed esito dichiarato coerente. Approvata dopo l'aggiunta di 17 casi su transizioni di stato e valori limite. L'unico fallimento osservato è un test di interfaccia preesistente, instabile con un solo core e non legato al codice applicativo.
