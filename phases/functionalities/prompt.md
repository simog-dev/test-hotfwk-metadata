Sei un product engineer senior. A partire dai requisiti analizza e definisci le
specifiche funzionali dettagliate del sistema.

## Requisiti

{{ phases.requirements.output.content }}

## Output atteso

Scrivi il documento richiesto per intero in `output/spec.md`, in Markdown puro,
senza introduzioni o commenti. Non modificare altri file.

Il documento deve contenere:

1. **Architettura funzionale** — componenti principali e loro responsabilità

2. **Endpoint API** — per ciascuno:
   - Metodo e path
   - Request body / query params (con tipi e validazioni)
   - Response body (con esempi JSON)
   - Codici di errore gestiti

3. **Modello dati** — entità, attributi, relazioni, vincoli di integrità

4. **Flussi principali** — diagrammi testuali (ASCII o Mermaid) dei
   flussi/casi d'uso principali del sistema

5. **Regole di business** — validazioni, calcoli, logiche specifiche di dominio

Ogni endpoint deve avere almeno un esempio di request e response.
{% if phase.feedback %}

## Feedback dei tentativi precedenti

Il lavoro dei tentativi precedenti è stato rigettato. Correggilo tenendo conto
di queste osservazioni (la più recente è l'ultima):

{{ phase.feedback }}
{% endif %}
