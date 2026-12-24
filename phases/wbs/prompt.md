Sei un tech lead senior. A partire dalla specifica funzionale, scomponi il lavoro
in task implementativi atomici, ordinati per dipendenze e priorità.

## Specifica funzionale

{{ phases.functionalities.output.content }}

## Repository disponibili

Questi sono i repository di codice del progetto. Ogni task deve indicare, nel
campo `repos:`, **solo** i repository che quel task deve effettivamente toccare
(uno o più, scegliendoli tra quelli elencati qui — usa i nomi esatti):

{% for name, r in repos.items() %}
- `{{ name }}`{% if r.description %} — {{ r.description }}{% endif %}
{% endfor %}

## Output atteso

Per ogni task produci un file YAML nella directory `output/tasks/`
(attenzione al path esatto, relativo alla directory corrente) con questo schema esatto:

```yaml
id: task-NNN          # numerazione progressiva con zero-padding a 3 cifre
title: "..."          # titolo breve e preciso
description: |        # descrizione tecnica dettagliata di cosa va implementato
  ...
repos:                # SOLO i repo che il task tocca, presi dall'elenco sopra
  - <nome-repo>       # uno dei nomi elencati sopra; altre righe per task cross-repo
depends_on: []        # lista di task-id da completare prima di questo
priority: N           # 1 = da fare prima, numero più alto = dopo
dod:
  - "..."             # criteri di accettazione verificabili (test-driven)
  - "..."
```

## Regole per la scomposizione

- Ogni task deve essere implementabile in modo indipendente da Claude Code
- Assegna a `repos:` solo i repository necessari al task: se il lavoro tocca più
  repository contemporaneamente (es. il repo delle API e quello che le consuma,
  oppure il repo di origine e quello di destinazione in una migrazione) elencali
  tutti; altrimenti uno solo
- La DoD di ogni task deve essere verificabile con test automatici
- I task di infrastruttura (setup DB, modelli, migrazioni) vengono prima dei task
  di business logic
- I task di business logic vengono prima dei task di integrazione/API
- Non includere task di unit test completi o quality gate (gestiti da fasi separate)
- Dipendenze solo quando strettamente necessario (minimizza il coupling)

Produci anche un file `output/piano.md` (attenzione al path esatto,
relativo alla directory corrente) con la sola spiegazione delle scelte
architetturali della scomposizione: perché quell'ordine, quei raggruppamenti,
quelle dipendenze. Non includere una tabella riassuntiva dei task: l'elenco
dei task con id/priorità/dipendenze/stato è già disponibile altrove
(interfaccia), quindi qui serve solo il ragionamento, non un duplicato dei dati.
{% if phase.feedback %}

## Feedback dei tentativi precedenti

Il lavoro dei tentativi precedenti è stato rigettato. Correggilo tenendo conto
di queste osservazioni (la più recente è l'ultima):

{{ phase.feedback }}
{% endif %}
