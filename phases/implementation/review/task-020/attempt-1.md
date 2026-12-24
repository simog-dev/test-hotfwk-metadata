## Review — implementation / task-020 — tentativo 1

**Decisione**: APPROVED
**Reviewer**: agent (claude-opus-5-6)
**Data**: 2026-12-24T18:57:03.520866+00:00

Il task-020 è a posto: ho corretto un solo difetto, coperto ora da un test, e la Definition of Done è soddisfatta.

## Difetto corretto
Dopo una ricerca su `/persone`, aprendo una scheda e tornando indietro, il browser ripristinava i filtri ma l'elenco veniva caricato senza. Con "anna" e "Attive" nei campi, la tabella mostrava anche le persone disattivate.

- **`app/static/pagine/persone.html`**: ho messo `autocomplete="off"` sul form dei filtri. Tornando indietro i filtri ora ripartono vuoti e coincidono con l'elenco; la ricerca precedente non viene conservata.
- **`tests/test_task_020.py`**: ho aggiunto `test_tornando_indietro_filtri_ed_elenco_coincidono`. Il test fallisce con la pagina originale e passa con la correzione.

## Comandi eseguiti

| Comando | Esito |
|---|---|
| Creazione di un venv in `/tmp` con le versioni di `pyproject.toml` | ok |
| Prima esecuzione di `pytest` (suite intera) | 461 passati, 3 saltati, 1 fallito e 16 errori: Chromium non partiva perché mancavano librerie di sistema |
| `apt-get download` ed estrazione delle librerie in `/tmp/libs` | Chromium funzionante |
| `pytest` su tutta la suite, in 4 processi, **prima** della correzione | 478 passati, 3 saltati, 0 falliti |
| `pytest tests/test_task_020.py` **dopo** la correzione | 4 passati |
| `pytest tests/test_task_018.py` **dopo** la correzione | 15 passati |

- **Test saltati:** sono i 3 di `test_task_024.py` che richiedono Docker, non disponibile qui.
- **Dopo la correzione** non ho rieseguito il resto della suite, perché la modifica riguarda solo l'HTML di `/persone` e il file di test.

## Altre verifiche
- **DoD:** i tre test browser richiesti ci sono e verificano davvero i comportamenti, compresi errori, conferme, paginazione dello storico e modifiche fatte altrove.
- **Specifica:** endpoint, campi e messaggi corrispondono ai §1.4 e §2.6.
- **Casi limite provati a parte:**
  - gli ID non validi o inesistenti danno un errore leggibile;
  - l'HTML nei nomi è mostrato come testo;
  - il testo non salvato nel form resta dopo un errore 409;
  - una persona già eliminata altrove è gestita.
- **Convenzioni:** il codice riusa i moduli condivisi e non contiene modifiche estranee al task.

VERDICT: APPROVED
La Definition of Done è soddisfatta e il codice segue specifica e convenzioni. Ho corretto un difetto puntuale (filtri ed elenco incoerenti tornando indietro su `/persone`) e aggiunto il relativo test. La suite completa era verde prima della correzione, con 3 test Docker saltati; dopo la correzione ho rieseguito con successo i test browser dei task 018 e 020.
