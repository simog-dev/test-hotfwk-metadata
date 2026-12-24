## Review — implementation / task-023 — tentativo 1

**Decisione**: APPROVED
**Reviewer**: agent (claude-opus-5-6)
**Data**: 2026-12-24T19:45:50.677465+00:00

## Esito della review

Il lavoro è a posto: non ho modificato nulla nel repository.

### Definition of Done
| Criterio | Esito |
|---|---|
| `/riserve` ordinata per ultimo giorno | OK. Il test crea le prenotazioni in ordine inverso rispetto alla scadenza, quindi verifica davvero l'ordinamento. |
| `/report` con le righe attese | OK. Il test riproduce l'esempio della specifica §5.6 (8 giorni su 24, 33,3%), incluso l'ordine per tasso decrescente. |
| Intervallo non valido con messaggio d'errore | OK. Sono coperti `dal > al` e `al` futura; il report precedente sparisce. |

### Codice
- **Specifica:** le colonne di `/riserve` sono quelle richieste dal task. I campi usati corrispondono alle risposte delle API (§2.8 e §2.9).
- **Convenzioni:** riusa `tabellaPaginata`, `invia`, `elemento` e `formattaData`. I dati entrano solo come testo e il pulsante è disabilitato durante l'invio.
- **Perimetro:** il diff tocca solo le due pagine, i relativi JS e il test del task.
- **Casi limite provati nel browser:** elenco riserve vuoto, report senza righe e date non compilate. Tutti mostrano un messaggio adeguato, senza errori JS nel report.

### Comandi eseguiti
Ambiente virtuale e file di lavoro sono in `/tmp`. Lì ho estratto anche le librerie di sistema che mancavano a Chromium.

| Comando | Esito |
|---|---|
| `pytest tests/test_task_023.py` (senza le librerie) | 3 errori all'avvio del browser, dovuti all'ambiente |
| `pytest tests/test_task_023.py` (con le librerie) | 3 superati |
| `pytest` (suite intera) | 488 superati, 1 fallito, 3 saltati |
| Suite in 4 parti parallele | stesso esito: 488 superati, 1 fallito, 3 saltati |
| `pytest tests/test_task_018.py` (dopo aver aggiunto `libcups` e `libpango`) | 15 superati |
| Test temporaneo sui casi limite, fuori dal repository | 1 superato |
| `git status --short --ignored` | repository pulito |

- **Test fallito:** era `test_pagine_ripristinate_dalla_memoria_del_browser`, del task-018. Usa il Chromium completo, a cui mancava `libcups.so.2`; con la libreria passa. Dopo questa correzione ho rieseguito solo il file del task-018, non l'intera suite.
- **Test non verificati:** i 3 saltati sono i test Docker del task-024, perché qui Docker Compose non è disponibile.

VERDICT: APPROVED
I tre criteri della DoD sono soddisfatti e coperti da test browser che passano. L'unico fallimento della suite dipendeva da una libreria mancante nell'ambiente ed è risolto; restano non eseguiti solo i 3 test Docker. Il codice segue la specifica e le convenzioni, senza modifiche estranee al task.
