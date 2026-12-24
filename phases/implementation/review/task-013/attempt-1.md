## Review — implementation / task-013 — tentativo 1

**Decisione**: APPROVED
**Reviewer**: agent (claude-opus-5-6)
**Data**: 2026-12-24T17:27:51.748424+00:00

Il lavoro è a posto: tutti i criteri della DoD sono soddisfatti e non ho modificato nulla nel repository.

## Comandi eseguiti

L'ambiente virtuale e i file di prova sono in `/tmp`, fuori da `repos/` e `output/`.

| Comando | Esito |
|---|---|
| `pytest tests/test_task_013.py` | 5 passati |
| `pytest` (intera suite) | 255 passati in 74 s, solo un avviso di deprecazione di `httpx` in Starlette |
| `pytest /tmp/probe/test_probe.py` (casi limite scritti per la revisione) | 2 passati |
| `git status --short --ignored` | albero pulito |

## Definition of Done

- **Scenario §2.6:** il test confronta l'intera risposta, con `PRESTITO_SCADUTO` e `BLOCCATA` con `fino_al` 2026-12-29. I campi corrispondono a quelli della specifica.
- **`posizione` e `ultimo_giorno`:** sono valorizzati secondo lo stato della prenotazione. Il test copre anche le riserve sostituite e le prenotazioni chiuse, che non contano.
- **Storico:** esclude i prestiti attivi e quelli di altre persone. È ordinato per data di restituzione decrescente, con criteri di spareggio stabili, e paginato.
- **Persona inesistente:** entrambi gli endpoint rispondono 404 `PERSONA_NON_TROVATA`.

## Altre verifiche

- **Casi limite:** una persona senza dati riceve elenchi vuoti. Un numero di pagina enorme non causa errori.
- **Errori comuni:** parametri o id non validi danno 422, l'assenza di sessione dà 401.
- **Riserve oltre termine:** vengono chiuse prima della lettura, come richiede BR-20.
- **Numero di query:** è lo stesso con 1 o 3 elementi per tipo su entrambi gli endpoint, quindi non c'è N+1 (BR-52).
- **Modifiche a codice esistente:** `posizione_in_coda` ora usa la versione a più elementi e `Motivo.come_dict` sostituisce il codice che era in `prestiti.py`. Servono al task, evitano duplicazioni e non cambiano il comportamento.

VERDICT: APPROVED

L'implementazione soddisfa tutti i criteri della DoD e rispetta la specifica §2.6 e le convenzioni del codebase. La suite completa è verde (255 test) e non sono state necessarie correzioni.
