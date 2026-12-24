## Review — implementation / task-014 — tentativo 1

**Decisione**: APPROVED
**Reviewer**: agent (claude-opus-5-6)
**Data**: 2026-12-24T17:40:02.056187+00:00

Il lavoro del task-014 è corretto e completo. Ho dovuto fare una sola modifica: risolvere un conflitto di merge in `app/main.py`.

## Cosa ho corretto
Il repository aveva un merge con `origin/main` (che porta il task-007) lasciato a metà. I marcatori di conflitto sulla riga di import dei router rendevano `app/main.py` non importabile. Ho tenuto entrambi i lati:

`from app.routers import attrezzature, auth, copie, persone, prenotazioni, prestiti`

Tutti i router risultano registrati. Git mostra ancora `app/main.py` come `UU`: il contenuto è risolto, ma non ho fatto `git add` né commit, lasciandoli al framework.

## Verifica rispetto alla specifica (§2.8)
- **`POST /api/prenotazioni`:** ci sono i due 404 e i cinque 409, controllati nell'ordine della specifica. Blocco, limite e prestiti scaduti non impediscono la prenotazione (BR-16).
- **`POST /api/prenotazioni/{id}/annulla`:** riusa `riserve.chiudi_prenotazione`, quindi la copia passa al successivo con G = oggi (BR-21). Una riserva appena scaduta dà 409 e l'allineamento resta salvato.
- **`GET /api/riserve`:** l'elenco è ordinato per `ultimo_giorno`, è paginato e non genera una query per ogni riga (BR-52).
- **DoD:** ogni punto ha un test dedicato in `tests/test_task_014.py`.
- **Modifiche estranee al task:** nessuna da parte dell'autore.

## Comandi eseguiti
L'ambiente virtuale e i file temporanei sono fuori da `repos/`.

| Comando | Esito |
|---|---|
| `pytest tests/test_task_014.py` | 33 passati |
| `pytest` sull'intera suite in un solo processo | interrotto da me perché troppo lento, nessun esito |
| `pytest` per file, in parallelo (001, 002, 003, 005, 006, 010, 011, 013, 014) | 155 passati |
| `pytest` su 004 e 007, divisi in 8 gruppi | 144 passati |
| `pytest` su 008 e 009, divisi in 8 gruppi | 90 passati |
| `git diff --check HEAD` e ricerca di marcatori in `app/main.py` | nessun problema |

I file 004, 007, 008 e 009 avevano superato il mio limite di 100 s al primo giro, senza test falliti, e li ho rieseguiti per intero. In totale sono passati tutti i 389 test raccolti, quindi la suite è verde anche con il task-007 integrato.

VERDICT: APPROVED

I tre endpoint rispettano la specifica §2.8 e BR-08, BR-16, BR-17 e BR-21. Tutti i criteri della DoD sono coperti da test e i 389 test della suite passano. Unica correzione: risolto il conflitto di merge con `origin/main` sugli import dei router in `app/main.py`.
