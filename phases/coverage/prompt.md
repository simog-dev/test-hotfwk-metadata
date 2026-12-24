Sei un senior software engineer specializzato in testing. Scrivi la suite completa
di unit test per il codebase, ora che i bug trovati dai test end-to-end sono stati
corretti e il codice è stabile.

## Repository

{% for name, r in repos.items() %}
- `{{ name }}`{% if r.description %} — {{ r.description }}{% endif %} (in `repos/{{ name }}/`)
{% endfor %}

## Specifica funzionale

{{ phases.functionalities.output.content }}

## Istruzioni

1. Analizza il codice prodotto nelle fasi di implementazione e di fix
2. Scrivi unit test che coprano:
   - Tutti i percorsi happy path delle funzioni di business logic
   - I casi limite e gli errori attesi
   - Le validazioni dei dati in ingresso
3. I test devono essere isolati (mock delle dipendenze esterne: DB, API)
4. Naming convention: `test_<cosa_testa>_<condizione>_<risultato_atteso>`
5. Ogni test deve avere un solo assertion principale
6. Target di coverage: >= 80% sul codice di business logic

Non duplicare i test di accettazione e i test end-to-end già presenti. Complementali con test unitari
che verificano i dettagli implementativi.

## Esito (obbligatorio)

Lavori in modalità non interattiva: **non fare domande** e non chiedere
conferme, nessuno può risponderti. Decidi tu entro il perimetro della fase e
riporta.

Se la suite di unit test era già completa e non c'è nulla da aggiungere, non
inventare modifiche: dichiaralo nel report.

Al termine scrivi il report finale in `output/coverage.md`, in questo formato:

```
ESITO: OK | KO

## Suite eseguita
<comando lanciato e risultato: test passati / falliti / in errore>

## Coverage
<coverage misurata per modulo di business logic>

## Test aggiunti
<file e casi aggiunti, oppure "nessuno: la suite era già completa">

## Problemi fuori perimetro
<per ogni test fallito o bug trovato nel codice applicativo, che questa fase
non deve correggere: test/modulo, errore osservato, causa probabile e
correzione suggerita. "Nessuno" se non ce ne sono>
```

`ESITO: OK` solo se la coverage è >= 80% e l'intera suite è verde; altrimenti
`KO`. Questa è l'ultima fase del flusso: i problemi fuori perimetro elencati qui
restano aperti e vanno gestiti fuori dal flusso.
{% if phase.feedback %}

## Feedback dei tentativi precedenti

Il lavoro dei tentativi precedenti è stato rigettato. Correggilo tenendo conto
di queste osservazioni (la più recente è l'ultima):

{{ phase.feedback }}
{% endif %}
