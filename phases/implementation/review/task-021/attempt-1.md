## Review — implementation / task-021 — tentativo 1

**Decisione**: APPROVED
**Reviewer**: agent (claude-opus-5-6)
**Data**: 2026-12-24T19:22:48.722268+00:00

## Esito della review: task-021

Il lavoro soddisfa la DoD e non ho modificato nulla nel repository. Nella suite resta un test intermittente, di task-018, che non dipende da questo branch.

### Definition of Done
| Criterio | Esito |
|---|---|
| Registrazione di un prestito, anche su copia riservata | OK |
| Tutti i motivi per una persona non idonea | OK, sia alla scelta della persona sia nel rifiuto |
| Rinnovo e restituzione aggiornano l'elenco; esito con blocco e riserva | OK |
| `/scaduti` nell'ordine previsto | OK |

### Codice
- **Specifica:** l'implementazione usa correttamente gli endpoint di §2.7 e §2.8. Il pulsante resta disabilitato durante l'invio e dopo un 409 i dati si ricaricano (BR-51). I dati entrano nella pagina solo come testo.
- **Convenzioni:** riusa i moduli comuni e non contiene modifiche estranee al task.
- **Casi limite:** ho provato questi casi con un test temporaneo, tenuto fuori dal repo e superato:
  - copia prestata da altri nel frattempo;
  - rinnovo impedito da una prenotazione appena creata;
  - restituzione già registrata altrove;
  - cambio di persona dopo aver scelto una copia riservata.
- **Aspetto:** ho controllato le due pagine anche con screenshot.

### Comandi eseguiti
Dipendenze Python e librerie di Chromium sono in `/tmp`. All'inizio i test browser non partivano perché quelle librerie mancavano nell'ambiente.

| Comando | Esito |
|---|---|
| `pytest tests/test_task_021.py` | 4 superati |
| `pytest` sui file senza browser, in 4 gruppi | 460 superati, 3 saltati (Docker non disponibile) |
| `pytest tests/test_task_020.py tests/test_task_021.py` | 8 superati |
| `pytest tests/test_task_018.py` | 14 superati, 1 fallito (intermittente) |

### Test intermittente di task-018
`test_dopo_il_logout_tornando_indietro_i_dati_non_sono_visibili` a volte fallisce con «Execution context was destroyed». Probabilmente `page.evaluate("history.back()")` va in gara con la navigazione che esso stesso provoca.

- **Sul branch:** è fallito in entrambe le esecuzioni complete del file e in 1 ripetizione su 15. È passato in altre 16 esecuzioni.
- **Sul commit base:** non è mai fallito in 79 esecuzioni, quindi non l'ho riprodotto lì. Le esecuzioni dell'intero file sulla base non sono terminate nel tempo limite.
- **Perché non lo attribuisco al branch:** il test usa una propria pagina di prova, che non carica nessuno dei file modificati.

Non l'ho corretto perché è estraneo al task. Conviene farlo a parte, per esempio con `setTimeout(() => history.back())`.

### Osservazione minore, non bloccante
Se la richiesta di idoneità fallisce dopo un cambio di persona, resta visibile l'idoneità della persona precedente accanto all'errore. Il server verifica comunque l'idoneità alla registrazione.

VERDICT: APPROVED

I quattro criteri della DoD sono coperti da test browser superati, e il codice segue la specifica e le convenzioni senza modifiche estranee. L'unico fallimento rimasto è il test intermittente di task-018, che non carica file modificati dal branch. I 3 test Docker non sono stati eseguiti perché Docker non è disponibile.
